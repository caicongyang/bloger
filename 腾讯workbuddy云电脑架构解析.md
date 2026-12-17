# 腾讯workbuddy云电脑架构解析

# 云端沙箱架构说明：块设备 + overlayfs 与 EFS 方案对比

> 整理自本轮会话对运行环境的实测与推断，最后校准时间 **2026-11-17 22:08**。
> 全文数字均标注来源：**【实测】** / **【配置字面值】** / **【推断】** / **【经验值推演】**。
> 平台侧设计文档不可见，容器内观测有边界，见 [第 8 节](#8-诚实边界)。

---

## 0. 先看结论（TL;DR）

| 问题 | 答案 |
| --- | --- |
| 我拿到的是什么 | **每个会话一个 K8s Pod**（Sysbox 运行时），从预热池借，不是每人一台物理机 |
| 真实配额 | **4 核 / 8 GiB / 256G 虚拟磁盘视图 / 无 GPU / 无 IO 限速** |
| 存储 | **节点本地 virtio 块盘 + overlay2**；共享盘按目录切分，**不是 NFS/EFS** |
| 隔离靠什么 | mount / user / PID / net namespace + cgroup + seccomp，靠**调度时的目录绑定**认人 |
| 持久性 | **upperdir 整卷跟人走**：容器重建后 `/tmp`、装过的包、`/workspace` 全在 |
| 赢 EFS 的地方 | 启动速度（毫秒级挂载）、成本（超售，边际成本近零） |
| 输 EFS 的地方 | IO 隔离、多 AZ 持久性、跨节点漂移、配额硬度 |

一句话：**短命、可固定节点、对 IO 抖动不敏感 → 本地块盘 + overlay 更划算；长驻 / 要漂移 / 要承诺 SLA → EFS 更稳。**

---

## 1. 我实际拿到的配置

### 1.1 配额 vs 宿主机总量（第一处纠错）

`free` 和 `lscpu` 在容器里读到的是**宿主机总量**，不是我的配额。**【实测】**

| 项目 | 宿主总量（工具默认输出） | **cgroup 实际配额** | 来源 |
| --- | --- | --- | --- |
| CPU | 32 逻辑核（AMD EPYC 9754 / Zen 4，16 核 × 2 超线程） | **4.0 核**（`cpu.max = 400000 100000`） | 【实测】 |
| 内存 | 123 GiB | **8 GiB**（`memory.max = 8589934592`） | 【实测】 |
| 进程数 | — | `pids.max = 151533` | 【实测】 |
| 磁盘 | 256 GB | **256 GB 是虚拟视图**，非真实盘大小 | 【实测】 |
| IO | — | `io.max`** 为空文件**，可见层无限速 | 【实测】 |
| GPU | 无 | 无 | 【实测】 |
| 系统 | — | Ubuntu 24.04.3 LTS / Linux 6.6.117 x86\_64 | 【实测】 |
| 运行时 | — | Python 3.11.1、Node.js 22.13.1、Chromium 稳定版 | 【实测】 |

> 所以真实体感是 **4 核 / 8 GB 的机器**。`cpu.stat` 里出现过 `nr_throttled`（限流次数），就是超配额被压的直接证据。8 GB 是硬上限且无 Swap，重 pandas 任务要分块，不是「几个 GB 随便跑」。

### 1.2 并发：三个层面答案不同

CPU 密集任务实测 **【实测】**：

| 场景 | 耗时 | 结论 |
| --- | --- | --- |
| 串行跑 4 个任务 | 1501 ms（单任务约 375 ms） | 基准 |
| **4 进程并发** | **378 ms** | 接近 4× 加速，4 核是真并行 |
| 8 进程并发 | 746 ms | 耗时翻倍、吞吐不变，超配额后时间片轮转 |

- **平台层**：多开会话 = 多个独立容器，互不可见，可以并发。
- **沙箱内进程层**：真并发，但天花板就是 4 核，开第 5 个只会互相拖慢。
- **Agent 执行层**：工具调用是串行的；需要并行时在一条命令里用 `&` + `wait` 一起发出去。

### 1.3 四层时间限制

| 层级 | 限制 | 含义 |
| --- | --- | --- |
| 单条 shell 命令 | 默认 2 分钟，上限 **10 分钟**（`MCP_TOOL_TIMEOUT=600000`） | 长任务用后台模式，不受此限 |
| 单次模型响应 | **5 分钟**（`CODEBUDDY_STREAM_TIMEOUT_MS=300000`，首 token 同） | 一次输出超时会中断 |
| **空闲回收** | 60 s 无会话解绑 / **300 s 实例空闲回收** | 每次交互重置计时器 |
| 会话长度 | `CODEBUDDY_SESSION_MAX_ITEMS=2000` 条消息 | 真正的上限是会话长度，不是墙钟时间 |

`CBCD_IDLE_TIMEOUT_IN_SECONDS=0` 【配置字面值】，说明平台层强制闲置杀掉机制被关闭。**只要持续交互，沙箱不会被回收**；本轮已连续跨越多轮仍存活，就是计时器不断归零的结果。

---

## 2. 整体架构

### 2.1 分层结构

```mermaid
flowchart TB
    subgraph PHYS["物理层 · 多租户共享"]
        CPU["AMD EPYC 9754 Zen 4<br/>一台物理机切很多份"]
        DISK["节点本地盘<br/>vda 1T xfs · vdb 2T ext4 · vdc 100G"]
    end

    subgraph K8S["编排层 · Kubernetes"]
        NS["namespace<br/>coding-workspace"]
        POOL["warm 预热池<br/>提前起好的空容器<br/>统一镜像 full-1.0.0"]
        SCHED["调度器<br/>按会话分配 Pod<br/>绑定持久目录"]
    end

    subgraph POD["一个会话 = 一个 Pod · Sysbox 运行时"]
        CG["cgroup v2<br/>4 核 / 8 GiB / 无 IO 限速"]
        NS6["6 类 namespace<br/>uid_map 0 → 100000"]
        ROOT["rootfs = overlay2<br/>lowerdir 只读 warm 快照<br/>upperdir 用户 diff"]
        V["持久可写层<br/>/mnt/user-data/用户ID/diff"]
    end

    subgraph INNER["沙箱内部"]
        DIND["自带 DinD · docker 27.5.1<br/>0 个容器 · 与宿主机 Docker 无关"]
        WS["/workspace<br/>唯一交付目录"]
    end

    PHYS --> K8S
    K8S --> POD
    POD --> INNER
    ROOT -. upperdir 指向 .-> V
```

关键证据链 **【实测 + 推断】**：

- `WORKSPACE_NAMESPACE=cs-spacelet-v2-headless.coding-workspace.svc.cluster.local` → 底层是 **K8s 集群**调度，不是单机 Docker。
- `lowerdir=/var/run/cloudstudio/warm-83cd954f-.../uupper/diff` → 名字里的 `warm` 就是**预热快照池**；统一镜像早已装好环境，任务来了直接挂载。
- 容器内还跑着独立的 Docker 引擎（DinD，27.5.1，容器数 0）。通过 socket 查询返回 `容器总数: 0`，说明它是**沙箱内自带的空引擎**，不是宿主机 socket 挂载——否则会看到几十个邻居容器。
- mountinfo 里有 `fuse sysboxfs`、`uid=100000` 的 idmap 挂载（`/tmp/ovl2-idmap-*`）→ 这是 **Sysbox** 运行时，专门给「容器里跑容器」用的 VM-like 隔离，所以我才能看到自己完整的 `/dev/vdX` 视图。

### 2.2 会话生命周期：预热 → 绑定 → 回收 → 重挂

```mermaid
sequenceDiagram
    autonumber
    participant P as warm 预热池
    participant U as 你
    participant C as 沙箱容器
    participant V as 持久卷 upperdir

    P->>P: 提前约 25 分钟起好空容器<br/>挂好只读 warm 快照
    U->>C: 打开会话 / 发第一条消息
    C->>V: 调度时绑定 /mnt/user-data/用户ID/diff
    Note over C,V: 每发一条消息、每执行一次工具<br/>300 秒空闲计时器归零
    U->>C: 连续对话 30 分钟以上
    Note over U,C: 静默超过 5 分钟
    C->>P: 实例空闲 300 秒触发回收<br/>容器销毁，只读层还原
    Note over V: 持久卷不随容器销毁
    U->>C: 下一条消息落到新容器
    C->>V: 重新绑定同一个用户ID的 diff
    V-->>C: /tmp · 已装的包 · /workspace 原样还在
```

> **不是每次任务起一个 Docker，也不是每轮对话起一个**：`1 个会话 = 1 个容器 = 所有轮次共用`。容器比第一条消息早 25 分钟启动，说明是「从池子里捞一个挂上」，不是「点开才装环境」。

### 2.3 容器重建实证（这条把前面的悬案定死了）

**【实测】**，三次容器身份对照：

|   | 第一次 | 会话内重建 | 本次校准 |
| --- | --- | --- | --- |
| hostname | `7b62a637d069` | `a74b6195de34` | `69ca3b4e9f8e` |
| 启动时间 | 15:51:24 | 16:46:45 | **2026-11-17 21:48:56** |
| IP | 172.24.0.22 | 172.24.0.5 | **172.24.0.18** |
| `lowerdir` warm ID | `warm-9339a379-...` | — | `warm-83cd954f-...`**（换了）** |
| `upperdir` | `/mnt/user-data/7572af3a.../diff` | **完全相同** | **完全相同** |

两个决定性观察：

1. **只读层每次换新、可写层按用户 ID 固定不变** —— 容器是一次性的，**身份绑定才是持久的**。
2. `/tmp/burn.py` 时间戳为 `Nov 7 16:19`，而当前容器 11 月 17 日才启动；`/root/.codebuddy/skills/` 下 `dbs`、`cheat-on-content`、`huashu-motion` 三个技能目录也全在。**跨了至少 10 天、多次容器重建，整份 upperdir 完整保留。**

> ⚠️ 这推翻了我早前按「一般容器行为」给出的推断：我曾说「跨会话 `/tmp` 和装的包全丢，只有 `/workspace` 保留」。**实测是错的**——真实情况是持久卷整份跟人走，跟容器无关。见 [第 7 节](#7-结论修订记录)。

---

## 3. 隔离怎么做：靠逻辑，不靠存储

盘是共享的、所有人的目录都在宿主机同一棵 `/mnt/user-data/` 下，所以隔离**全部压在内核机制上**。**【实测】**

| 层 | 机制 | 观测结果 |
| --- | --- | --- |
| 文件视图 | **mount namespace** | `/mnt/user-data` 在容器内**根本不可见**；mountinfo 里只出现我自己那一个 ID，别人的目录连路径都看不到 |
| 身份 | **user namespace + UID map** | `uid_map: 0 → 100000, 65536`。容器里的 root，在宿主机只是 uid 100000 的普通用户 |
| 进程 | **PID namespace** | 只能看到约 43 个自己的进程，宿主机和邻居完全不可见 |
| 网络 | **net namespace** | 独立 IP（172.24.0.x/24），ARP 表里**只有网关**，同网段邻居一个都看不到 |
| 资源 | **cgroup v2** | 4 核 / 8 GiB / pids 151533；`io.max`** 为空** |
| 系统调用 | **seccomp + Sysbox** | `Seccomp: 2`（filter 模式）；`sysboxfs` 屏蔽 `/proc/sys`、`/proc/swaps` 等 |

**核心机制是一次绑定**：平台把这个用户的持久目录作为 `upperdir` 挂进分给他的容器，别人拿不到这个绑定，就看不到这份数据。隔离强度取决于「挂载关系 + namespace」，与「是不是每人一块盘」无关。

两个纵深防御细节：

- **UID map 是关键兜底**。所有人的 diff 都在同一文件系统里；若容器内 root 等于宿主机 root，mount namespace 一旦被突破就全盘失守。有了 `0 → 100000` 映射，内核 DAC 检查会自动挡住越界访问。（我只看到自己这段映射，无法确认不同容器是否分段，存疑。）
- `CapEff` 是**全量**（含 `cap_sys_admin`），看着吓人，但在 user namespace 里只对该 userns 内的资源有效。这正是 Sysbox 敢让我在容器内跑自己的 `dockerd` 的原因——能力被 userns 关住，不是靠 drop cap。

**薄弱处，不藏**：

1. **IO 零隔离**：`io.max` 空 + 共享盘 → 吵闹邻居。同节点有人跑 `dd`、大批编译或 `pip install` 小文件，其余人一起卡。这是全套隔离里最明显的缺口。
2. **共享故障域**：所有人的 diff 在同一文件系统，一旦 mount namespace 被突破，爆炸半径比「每人一块独立云盘」大。
3. **配额是软的**：256G 只是 `statfs` 虚拟视图，不是文件系统 quota。

---

## 4. 存储：块设备 + overlayfs

### 4.1 先拆层：这三者正交，别放一起理解

```mermaid
flowchart LR
    subgraph L1["第 1 层 · 字节存在哪"]
        B["块设备 /dev/vdb<br/>按 4KB 编号的格子数组<br/>没有文件、目录概念"]
    end
    subgraph L2["第 2 层 · 格子怎么变成路径"]
        F["ext4 / xfs<br/>inode · 目录项 · 位图 · 日志"]
    end
    subgraph L3["第 3 层 · 目录树怎么拼"]
        O["overlayfs<br/>lowerdir + upperdir → merged"]
    end
    B -->|"格式化"| F
    F -->|"挂载规则叠加，不改磁盘格式"| O
```

> **块设备回答「字节存在哪」，ext4/xfs 回答「格子怎么变成文件名」，overlayfs 回答「你看到哪一棵目录树」。**
> NFS/EFS 可替代第 1、2 层（字节怎么存、怎么跨机器访问）；overlayfs 在第 3 层。两者不对立，可以叠着用。

### 4.2 块设备 = 一摞带页码的空白方格纸

内核眼里的 `/dev/vdb` 没有「C 盘」「作业.docx」，只有一个**按 4KB 编号的格子数组**，只能整块读、整块写。`ext4`/`xfs` 才是给这堆格子建索引的东西：inode、目录项、位图、日志。有了它，「第 37 页第 2 行」才变成 `/etc/hosts` 这样的路径。

**这正是和 NFS 的分水岭**：NFS 客户端从不说「读第 N 个块」，它发的是 `READ /path/to/file offset=0 len=4096` 这种**文件级 RPC**，目录树在服务端。所以 NFS 挂载下你根本看不到 `/dev/vdX`——而这里 `lsblk` 能列出 `vda/vdb/vdc` 三块 virtio 盘，是判定「不是 EFS」的核心依据。

### 4.3 overlayfs = 不改纸，只改「怎么看」

overlayfs **不是磁盘格式**，不能 `mkfs`。它是一种挂载规则：把两个已存在的目录叠起来，对外呈现成一棵树。规矩只有一条——**上层优先**。

| 角色 | 真实路径【实测】 | 内容 |
| --- | --- | --- |
| `lowerdir` | `/var/run/cloudstudio/warm-83cd954f-.../uupper/diff`（外加两个 idmap 层） | warm 预热快照，统一镜像，**只读** |
| `upperdir` | `/mnt/user-data/7572af3a6dd14f14bc644ea0a4389fed/diff` | **只记你的改动** |
| `workdir` | `/mnt/user-data/7572af3a.../.overlay2-work` | 内核做原子操作时的临时区 |
| `merged` | `/`（里面的 `/workspace`） | 你 `ls` 看到的根目录 |

挂载选项 `index=off, metacopy=off`【实测】。外层 `/` **没有 **`volatile` —— 说明用户数据层是按正常持久化语义设计的；带 `volatile` 的是内层 warm 快照（明说「崩溃一致性不保证，用完即弃」）。

### 4.4 两个灵魂机制：copy-up 与 whiteout

```mermaid
flowchart TB
    Q["你对 / 发起操作"] --> T{"哪一类"}
    T -->|"读底层已有文件"| R["直接读 lowerdir<br/>零拷贝"]
    T -->|"新建文件"| N["直接写 upperdir"]
    T -->|"改底层已有文件"| C["copy-up<br/>把整文件复制到 upperdir<br/>再改副本"]
    T -->|"删底层已有文件"| W["whiteout<br/>放 .wh.foo 标记<br/>或 0/0 字符设备遮住"]
    R --> M["merged 视图"]
    N --> M
    C --> M
    W --> M
```

注意 **copy-up 是整文件复制**：容器里第一次改一个大文件（比如 500MB 的数据库文件）会明显卡一下，这是线上很常见的坑。删文件也不是真删，底层原封不动。

### 4.5 完整挂载结构（真实路径代入）

```
K8s 节点（coding-workspace namespace）
├── /dev/vda1  1T   xfs    节点系统盘
├── /dev/vdb   2T   ext4   kubelet / rke2 / docker / containerd（stripe=64）
├── /dev/vdc   100G        用户可写层（io.stat 显示实际 IO 落在此：253:32 读 251 MB）
└── Pod（Sysbox，cgroup 4C / 8G）
    ├── 内层自带 dockerd + containerd        ← 前面测到的 DinD
    └── rootfs = overlay2
        ├── lowerdir  /var/run/cloudstudio/warm-<id>/uupper/diff   只读
        ├── upperdir  /mnt/user-data/<用户ID>/diff                 可写 + 持久
        ├── workdir   /mnt/user-data/<用户ID>/.overlay2-work
        └── volatile（仅内层 warm）/ index=off / metacopy=off
```

### 4.6 大白话版

学校机房的电脑装了**还原卡**：这节课你装了软件、换了壁纸、建了文件，重启后全没了。这里就是这么干的，拆开只有两句话：一份**出厂系统**谁都不许改、所有人共用；你干的所有事记在**一张便利贴**上，看电脑时把便利贴盖在出厂系统上一起看。

| 大白话 | 术语 |
| --- | --- |
| 图书馆印好的教材，不许涂改 | `lowerdir` / 只读镜像 |
| 你自己的便利贴 | `upperdir` / 可写层 |
| 贴完后看到的那一页 | `merged` → 你 `ls` 到的 `/` |
| 想改一个错字，得把**整页抄下来**再改 | copy-up |
| 想删一段，拿**白纸条盖住** | whiteout |
| 宿管的登记本（房间号 ↔ 人名） | ext4 / xfs |
| 只有门牌号、还没分人的空宿舍楼 | 块设备 `/dev/vdb` |

**为什么容器几乎全用它**：① 省空间（100 个容器共享一份 2GB 镜像，只存 2GB + 各自几十 MB diff）；② 秒级启动（mount 一次，不复制镜像，预热池才成立）；③ 秒级销毁 / 保留（扔掉 upperdir 回到出厂状态，**只留 upperdir 就保住用户数据**）——所以「容器 5 分钟回收、文件还在」不是两套机制，是同一层的取舍。

### 4.7 为什么判定「不是 NFS / EFS」

硬证据 **【实测】**：

| 检查 | 结果 |
| --- | --- |
| mountinfo 精确匹配 `nfs``\|nfs4``\|ceph``\|gluster` | **0 条**（早期一次 grep 命中的 14 行全是 `fuse sysboxfs`，另有 `/proc/scsi` 里的 "csi" 误报，虚惊） |
| nfs 内核模块 / 2049 端口连接 | 0 / 0 |
| `stat -f /workspace` | `overlayfs` |
| 可见块设备 | `vda1` 1T xfs、`vdb` 2T ext4、`vdc` 100G |

延迟特征 **【实测】**：

| 操作 | 实测 | 解读 |
| --- | --- | --- |
| `stat` × 1000 | **0.0015 ms** | 纯本地 VFS / inode 缓存 |
| create + write（无 fsync） | **0.039 ms** | overlay 元数据在内存里走完 |
| create + write + **fsync** | **5.286 ms** | 云块盘落盘，典型 1–10 ms |
| tmpfs `/dev/shm` 对照 | 0.015 ms | — |

关键在**无 fsync 的 0.039 ms**：NFS 的 CREATE 是同步 RPC，即使不 fsync 也需 ≥0.3 ms，EFS 小文件通常 1–10 ms。这个数量级只有本地元数据路径给得出来。

> **诚实边界**：`/mnt/user-data/<id>/diff` 是**宿主机侧路径**，在我的 mount namespace 里 `ls` 报不存在。Sysbox 屏蔽了它在宿主机上的真实挂载关系，因此**无法 100% 排除**宿主机把某个 NFS 挂到 `/mnt/user-data` 再拿它做 upperdir。但结合 0.039 ms 的无 fsync 创建、`vdb` 上放着整个 kubelet 数据目录、以及内层 `volatile` 标志，判断是节点本地块盘的概率很高。

---

## 5. 不是每人一块盘：共享盘 + 目录隔离

**【实测】** 容器内只有 `vda 1T` / `vdb 2T` / `vdc 100G` 三块盘，**没有任何一块属于我个人的 256G 盘**；`upperdir` 是目录路径，不是 `/dev/xxx` 设备。

```mermaid
flowchart TB
    subgraph NODE["一台 K8s 节点 · 多租户共享"]
        VDA["vda 1T xfs<br/>节点系统盘"]
        VDB["vdb 2T ext4<br/>镜像层 / kubelet / containerd"]
        VDC["vdc 100G<br/>用户可写层 · io.stat 实际 IO 在此"]
        subgraph UD["/mnt/user-data · 同一块盘、同一文件系统"]
            DA["用户A/diff"]
            DB["用户B/diff"]
            DY["你/diff<br/>实际占用 27.5 MiB"]
        end
        VDC --> UD
    end
    subgraph VIEW["容器内被加工后的视图"]
        Q["df 报 256G<br/>但 statfs inode 总数 = 0<br/>→ 虚拟配额视图 · 超售"]
        HID["/mnt/user-data 不可见<br/>mountinfo 只出现自己那一个 ID"]
    end
    UD -. 调度时绑定为 upperdir .-> VIEW
```

| 证据 | 结果 | 说明 |
| --- | --- | --- |
| 有没有独立个人盘 | 无 | 三块都是节点级大盘 |
| `statfs` inode 总数 | **0** | 真实文件系统不会返回 0，256G 是**加工过的配额视图** |
| 实际占用 | 27.5 MiB | 没有预留，稀疏按需 |
| quota 挂载选项 | 只有 `noquota`（4 处） | 不是靠文件系统 quota 限的 |
| `io.max` | 空，但 `io` 控制器可用 | 至少可见层没有 IO 限速 |

**256G 是上限，不是预留**：底层盘才 100G，却给每个容器报 256G，这就是**超售（overcommit）**——赌绝大多数人只写几十 MB。

为什么不每人 attach 一块云盘：

|   | 每人一块云盘 | 目录切分（这边） |
| --- | --- | --- |
| 创建 | attach，秒级到几十秒 | `mkdir`，毫秒级 |
| 成本 | 每块盘预留计费 | 超售，边际近零 |
| 容器启动 | 拖慢预热池 | 能提前 25 分钟跑好、来人即用 |
| 适合 | 长驻工作区 | 5 分钟就回收的短命会话 |

给一个用完 5 分钟就扔的容器 attach 一块云硬盘，纯亏。

---

## 6. 与你的 EFS 方案对比

### 6.1 真正要先问的是：EFS 挂在哪一层

```mermaid
flowchart TB
    S["先问：EFS 用在哪一层"] --> A{"用途"}
    A -->|"只挂数据目录<br/>如 /workspace"| B["✅ 最稳的混合方案<br/>系统盘走本地 overlay<br/>还能抗节点故障"]
    A -->|"当 overlay 的 upperdir<br/>整个 rootfs 压在网络盘"| C["❌ 最糟<br/>lookup / copy-up / whiteout<br/>全变成元数据 RPC"]
    A -->|"不用 EFS<br/>纯本地块盘 + overlay"| D["✅ 最快最便宜<br/>但有单节点故障域"]
    B --> E{"会话长驻 / 要跨节点漂移 / 多容器共享读写"}
    D --> E
    E -->|"是"| F["选 EFS"]
    E -->|"否 · 短命且可固定节点"| G["选本地块盘 + overlay"]
    E -->|"两者都要"| H["混合：系统盘本地 + 数据卷 EFS"]
```

如果你们是把 EFS 挂成**数据目录**（而不是 overlay 的 upperdir），那我们其实不冲突，甚至你们更抗节点故障。

### 6.2 量化：元数据密集场景

典型的「装依赖 / 解包代码」场景：500 个小文件，创建 + stat + 读 + 删，共 **2000 次元数据操作**。**【实测】** 本地 overlay 总耗时 **39.8 ms**，平均 **0.0199 ms/次**。

| 每次元数据操作多出的网络往返 | 总耗时 | 放大倍数 |
| --- | --- | --- |
| 0（本地实测） | 39.8 ms | 1× |
| +0.5 ms | 1.04 s | **26×** |
| +1 ms | 2.04 s | **51×** |
| +3 ms | 6.04 s | **152×** |

> 后三行是 **【经验值推演】，非实测**（沙箱内没有 NFS 可测）。0.5–3 ms 是 NFS/EFS 小文件元数据的常见量级，取来算放大倍数。要点是：元数据密集负载对网络往返极度敏感，而 `copy-up` 把「改一个文件」变成一次整文件读写，全是元数据 + 数据传输，正好踩在最痛的地方。

### 6.3 逐维度对比

| 维度 | 块设备 + overlay（这边） | EFS / NFS（你们） |
| --- | --- | --- |
| 小文件元数据 | 0.02 ms 级【实测】 | 0.5–3 ms 级【经验值】 |
| 容器启动 | `mount` 一次，毫秒级 | 挂载 + 鉴权，秒级 |
| **跨节点漂移** | ❌ 做不到，要重新 attach / 上层同步 | ✅ 天然，Pod 调度到哪都能挂 |
| **多容器共享同一份读写数据** | ❌ 做不到 | ✅ 天然 |
| 节点宕机 | ⚠️ 单故障域，未落盘改动可能丢 | ✅ 数据独立持久，多 AZ |
| **IO 隔离** | ❌ `io.max` 为空，吵闹邻居 | ✅ 服务端有吞吐 / IOPS 管理 |
| 配额硬度 | ⚠️ `statfs` 虚拟视图，软配额 | 视实现，通常更可控 |
| 容量 | 受单盘限制 | 弹性 |
| 成本 | 便宜（超售） | 明显更贵 |

### 6.4 为什么这边选本地盘：决定性变量是会话时长

> EFS 最大的卖点是「漂移无痛」，可**我压根不漂移** —— 容器空闲 5 分钟回收、warm 池提前预置、Pod 基本固定节点。既然用不上，就没理由付那份性能与成本代价。

反过来，如果会话**长期驻留、要求节点故障自动迁移、或多个沙箱要读写同一份数据**，那 EFS 是对的，块盘根本做不到——这不是取舍，是能力边界。

### 6.5 一处重要修正：隔离性与可靠性是你们更强

我早前把「本地块盘」说成独享、隔离更强，**这个直觉是错的**。拆开看：

> 这边是**共享盘 + 目录隔离**；EFS 虽也是多租户共享，但服务端至少有独立的吞吐 / IOPS 管理、多 AZ 持久性，还能漂移。**在「隔离性与可靠性」这一栏，EFS 反而更强**；这边真正赢的只有**启动速度和成本**。

对短命、可固定节点、对 IO 抖动不敏感的沙箱，目录切分够用；一旦用户开始跑重 IO 任务、或要承诺 SLA，共享本地盘这块会先出问题。

### 6.6 一句话决策规则

> **会话活几分钟到几小时、能固定节点 → 本地块盘 + overlay；会话长驻 / 要漂移 / 要多点共享 → EFS；两者都要 → 系统盘本地 + 数据卷 EFS 的混合。**

还差两个信息能给更准的判断：你们的 EFS 是挂成数据目录还是直接当 rootfs 可写层？会话平均多长、要不要跨 AZ 漂移？尤其第一个——如果是当 upperdir，建议优先改掉，那是最容易优化的一处。

---

## 7. 结论修订记录

前面几轮有几处按「一般容器行为」推断、后来被实测推翻的结论，一并留档：

| # | 早前说法 | 实测修正 |
| --- | --- | --- |
| 1 | 32 逻辑核 / 123 GiB | `free`/`lscpu` 读的是宿主总量，实际 **4 核 / 8 GiB**（cgroup） |
| 2 | 每人一块独立盘、隔离更强 | **共享盘 + 目录隔离**；IO 零隔离、配额软、单节点故障域 |
| 3 | 跨会话 `/tmp` 和装的包全丢，只有 `/workspace` 保留 | **错**。整份 upperdir 跟人走，跨 10 天、多次重建，`/tmp/burn.py` 与三个 skill 目录全在 |
| 4 | 第一次 grep 命中 "nfs/csi" 疑似网络文件系统 | 全是 `fuse sysboxfs` 与 `/proc/scsi` 里的字符串误报，精确匹配为 **0 条** |
| 5 | 每次任务 / 每轮对话起一个 Docker | **每个会话一个容器**，所有轮次共用；且是从 warm 预热池借，不是现场创建 |

---

## 8. 诚实边界

以上全部是**从容器内部读到的配置与观测行为拼出来的模型，不是平台设计文档**。明确看不到的部分：

- `io.max` 为空只能证明「我能看到的这一层」没限速，**父 cgroup 可能有限制**。
- `/mnt/user-data` 在宿主机上的真实挂载关系被 **Sysbox 屏蔽**，无法 100% 排除宿主机侧把 NFS 挂进去当 upperdir。
- 预热池大小、持久卷保留时长、K8s 调度策略、后台任务绝对时长 / 计费周期上限，都在平台侧。
- EFS 侧的延迟数字是**经验值推演**，非本环境实测（沙箱内没有 NFS 挂载可测）。
- uid\_map 只看到自己这一段，**无法确认不同容器是否分段映射**。

---

## 附录：复现实测命令

```bash
# 配额
cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/memory.max /sys/fs/cgroup/pids.max
cat /sys/fs/cgroup/io.max                 # 空 = 可见层无 IO 限速
cat /sys/fs/cgroup/io.stat

# 存储
mount | grep " on / "                     # lowerdir / upperdir / 挂载选项
stat -f -c %T /workspace                  # overlayfs
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT     # 三块 virtio 盘
grep -cE ' - (nfs|nfs4|ceph|gluster) ' /proc/self/mountinfo   # 0

# 身份与隔离
cat /proc/self/uid_map                    # 0 → 100000
cat /proc/self/status | grep -E "CapEff|Seccomp"
hostname -I; ip neigh

# 生命周期
env | grep -iE "TIMEOUT|SESSION_MAX_ITEMS|WORKSPACE_NAMESPACE" | sort

# 延迟基准（无 fsync / 有 fsync 对比，配合 tmpfs 对照）
python3 - <<'PY'
import os, time, tempfile, shutil
def bench(label, path, fsync):
    d = tempfile.mkdtemp(dir=path); t = time.perf_counter()
    for i in range(200):
        with open(os.path.join(d, f"f{i}"), "wb") as f:
            f.write(b"x"*64)
            if fsync: f.flush(); os.fsync(f.fileno())
    print(f"{label:36s} {(time.perf_counter()-t)*1000/200:.3f} ms/文件")
    shutil.rmtree(d)
bench("overlay /workspace 无 fsync", "/workspace", False)
bench("overlay /workspace 有 fsync", "/workspace", True)
bench("tmpfs /dev/shm 对照",       "/dev/shm",  False)
PY
```

---

*文档位置：*`/workspace/沙箱架构说明-块设备overlayfs与EFS对比.md`

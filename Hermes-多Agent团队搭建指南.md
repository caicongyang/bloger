# Hermes-多Agent团队搭建指南

# Hermes Agent 多 Agent 团队搭建完全指南

> 面向「总经理 / 产品经理 / 高级工程师」这类角色化团队，从 Profile 隔离、Bot Mode 编组、Session 与记忆、Skill 配置到任务流转（delegate\_task / Kanban）逐层拆解。
>
> 调研时间：2026-11-22。资料来源以 Hermes Agent 官方文档（Nous Research）与官方 GitHub 仓库为主，社区文章为辅（文末附完整链接）。
>
> 本篇是《OpenClaw 多 Agent 团队搭建指南》的姊妹篇。Hermes 与 OpenClaw 是同类项目，但**多 Agent 的实现范式不同**：OpenClaw 靠「同进程多 Agent + bindings 路由」，Hermes 靠「多 Profile 独立目录 + Bot Mode 编组 + Kanban 任务队列」。

---

## 0. 先说结论：Hermes 的多 Agent 到底是什么

Hermes Agent 是 Nous Research 出品的自进化自主 Agent（MIT 协议，GitHub 6 万+ star），一句话定位：**带内建学习闭环的 Agent**——它会从经验中自动创建 Skill、在使用中改进 Skill、主动持久化记忆、用 FTS5 搜索自己的历史对话，并跨会话构建用户模型。

它的多 Agent 能力由**三个不同层级的原语**组成，务必先分清：

| 原语 | 是什么 | 隔离级别 | 类比 |
| --- | --- | --- | --- |
| **Profile** | 一个独立的 Hermes home 目录：`~/.hermes/profiles/<name>/`，有自己的 config、keys、memory、sessions、skills、cron、gateway | 目录级隔离（`HERMES_HOME`） | 正式员工，独立工位与保险柜 |
| **Bot Mode Bot** | 一个被赋予头像/Title/持久 Bot Chat 的 Profile，可在群聊里被 @mention、互相发消息 | 就是 Profile，多了一层 UI 编组 | 花名册上的团队成员 |
| **Subagent** | `delegate_task` 派生的临时子 Agent，全新会话，只有最终摘要回传父级 | 会话级隔离（共享父 Profile 身份） | 临时工 / 一次性外包 |
| **Kanban Worker** | 由 dispatcher 拉起、绑定命名 Profile 的独立 OS 进程，从 SQLite 任务板领取任务 | 进程级隔离（有持久身份与记忆） | 流水线上的正式工位 |

还有一个容易混淆的概念：**messaging bot** 只是某个平台（Telegram/Discord/Slack）上的机器人账号，用 bot token 标识，它连接 gateway，但不等于 Agent。

### 0.1 核心概念对照表

| 概念 | 作用 | 关键路径/字段 |
| --- | --- | --- |
| `HERMES_HOME` | Profile 的隔离边界，所有路径解析的根 | `~/.hermes`（default）或 `~/.hermes/profiles/<name>` |
| `profile` | 持久化配置与数据的家 | `hermes profile create <name>` |
| `Bot Mode` | 把 profiles 编成具名 Bot 花名册，支持 @mention、群聊、互发消息 | Desktop 内置默认开启 |
| `delegate_task` | 派生隔离 subagent，支持并行批处理 | delegation toolset |
| `Kanban` | 持久 SQLite 任务板，跨 Profile 协调工作 | `~/.hermes/kanban.db` |
| `SOUL.md` | 全局人格（identity），从 HERMES\_HOME 加载 | `~/.hermes/SOUL.md` |
| `AGENTS.md` | 项目上下文规则（cwd，git root 链） | 项目根目录 |
| `state.db` | Session 元数据 + 消息历史 + FTS5 索引 | `~/.hermes/state.db` |
| `SKILL.md` | 按需加载的程序性记忆 | `~/.hermes/skills/<name>/SKILL.md` |

### 0.2 整体架构

```mermaid
flowchart TB
    U["用户 / Telegram / Discord / Slack / 飞书"] --> GW["Messaging Gateway<br/>单进程或 multiplexed"]

    subgraph PROFILES["Profile 层（目录级隔离）"]
        P1["default profile<br/>~/.hermes"]
        P2["gm profile<br/>profiles/gm"]
        P3["pm profile<br/>profiles/pm"]
        P4["engineer profile<br/>profiles/engineer"]
    end

    GW -->|"bot token / accountId 路由"| PROFILES

    subgraph BOTMODE["Bot Mode（花名册 + 群聊协作）"]
        R["Bot Roster<br/>头像/Title/Bot Chat"]
        M["@mention 路由"]
        MSG["Bot 互相发消息"]
    end

    PROFILES --> BOTMODE

    subgraph TASK["任务流转层"]
        D["delegate_task<br/>隔离 subagent 并行"]
        K["Kanban<br/>kanban.db 持久任务板"]
        KR["dispatcher + worker<br/>命名 Profile 独立进程"]
    end

    BOTMODE --> TASK
    K --> KR
    KR --> PROFILES
```

> 核心设计思想：**Profile 管隔离，Bot Mode 管编组与对话，Kanban 管长周期任务流转，delegate\_****task 管短周期并行委派**。

---

## 1. 目录划分：边界到底在哪里

### 1.1 全局目录树

```text
~/.hermes/                              # 默认 profile（内部 ID = default）
├── config.yaml                         # 模型/provider/toolsets/全部设置
├── .env                                # API keys、bot tokens
├── SOUL.md                             # 全局人格与常驻指令
├── USER.md                             # 用户画像
├── MEMORY.md                           # 精选长期记忆
├── profile.yaml                        # profile 元数据（display_name 等）
├── auth.json                           # 登录信息 / OAuth
├── state.db                            # session 元数据 + 消息历史 + FTS5 索引
├── kanban.db                           # Kanban 任务板
├── sessions/                           # sessions.json（routing mirror）、saved/、legacy jsonl
├── skills/                             # 主 skill 目录（source of truth）
├── memories/                           # MEMORY.md / USER.md（profile clone 时复制）
├── cron/                               # cron jobs
├── plugins/
├── logs/
├── home/                               # terminal.home_mode: profile 时的 subprocess HOME
├── checkpoints/  backups/  state-snapshots/
└── profiles/
    ├── gm/                             # 每个具名 Bot = 一个独立 Hermes home
    │   ├── config.yaml
    │   ├── .env
    │   ├── SOUL.md
    │   ├── profile.yaml
    │   ├── auth.json
    │   ├── state.db
    │   ├── memories/
    │   ├── sessions/
    │   ├── skills/
    │   ├── cron/
    │   └── ...
    ├── pm/
    └── engineer/
```

只有含以下 identity file 之一的目录才会被识别为 profile：`config.yaml` / `.env` / `SOUL.md` / `profile.yaml` / `auth.json` / `state.db`。日志或 cron 遗留的裸目录会被 `profile list`、gateway 和 `-p` 忽略。

### 1.2 每个文件管什么

| 文件 | 作用域 | 写什么 | 加载时机 |
| --- | --- | --- | --- |
| `SOUL.md` | 全局（HERMES\_HOME），**身份专用** | 人格、语气、沟通风格、常驻指令 | 每次会话开始，直接注入为 identity |
| `AGENTS.md` | 项目级（cwd / git root 链） | 技术栈、构建命令、commit 规范、目录约定 | 会话开始 + 工具调用时的子目录发现 |
| `USER.md` | Profile 级 | 用户身份、偏好、画像 | 会话开始 |
| `MEMORY.md` | Profile 级 | 持久事实、环境状态、经验教训 | 会话开始 / 按需 |
| `SKILL.md` | Skill 目录 | 某一能力的操作流程 | 渐进式按需加载 |
| `config.yaml` | Profile 级 | 模型、provider、toolsets、`terminal.cwd`、隔离策略 | 启动 |

**SOUL.md 与 AGENTS.md 的分工**（最容易踩坑的一点）：

- `SOUL.md` 是**全局人格**，"这个 Hermes 长期是什么样的人"，只从 `$HERMES_HOME` 加载，Hermes 从不去工作目录找它。往仓库里丢一个 SOUL.md 是无效的。
- `AGENTS.md` 是**项目规则**，"在这个项目里该遵守什么"，放项目根目录，可被其他 Agent（Codex、Claude Code）共用。
- 两者冲突时，在该项目内 `AGENTS.md` 优先；离开项目后 `SOUL.md` 仍生效。
- 别把项目规则塞进 SOUL.md（多项目时人格文件会被技术细节撑爆），也别把人格写进 AGENTS.md（不同项目表现不一致）。

**AGENTS.md 的 git root 链**：在 git 仓库内，Hermes 在会话开始时加载一条合并链——git root 的先加载，然后每级中间目录，直到 cwd；更深的文件后加载、优先级更高，并带 `## ../../AGENTS.md` 来源头，重复内容去重。在 git 仓库外则只检查 cwd，父目录不会被读取（所以 `/tmp` 或 `$HOME` 里的 AGENTS.md 不会泄漏到无关会话）。

子目录的上下文文件不会预先进 system prompt，而是在工具调用（read\_file / terminal / search\_files）后由 `SubdirectoryHintTracker` 延迟发现，追加到工具结果里——这是为了保持 system prompt 稳定、保住 prompt cache。

### 1.3 隔离与共享的边界

```mermaid
flowchart LR
    subgraph SHARED["默认共享 / 继承"]
        S1["Hermes 代码与 bundled skills<br/>hermes update 全 profile 同步"]
        S2["default 的登录态<br/>Anthropic / Codex / xAI OAuth 为单次刷新令牌，共享不复制"]
        S3["blank profile 继承当前 keys + model"]
    end

    subgraph PRIVATE["每 Profile 独立"]
        P1["config.yaml / .env / auth.json"]
        P2["SOUL.md / memories / sessions / state.db"]
        P3["skills / cron / plugins / logs"]
        P4["gateway state / PID"]
    end

    subgraph NOTCLONE["clone 时明确不复制"]
        N1["session history / state.db"]
        N2["cron jobs（绑定 source 与投递渠道，复制会导致双跑）"]
        N3["messaging channels（一个 bot 只能属于一个 profile）"]
    end

    SHARED -. "opt-in 或继承" .-> PRIVATE
    PRIVATE --> NOTCLONE
```

**四条硬边界**：

1. **绝不让两个 Agent 进程指向同一个 profile**——两个进程写同一个 Hermes home，会把彼此的写入加载进下次会话的 system prompt，导致状态叠加失控。
2. **profile 不是 workspace，也不是 sandbox**。默认 local backend 下 Agent 仍拥有当前 OS user 的文件访问权；`SOUL.md` 只能引导模型，不能强制目录边界。要隔离文件系统得用 Docker/容器 backend。
3. `HOME`** 与 profile 隔离分开**：host 安装时工具子进程保留真实 OS user 的 HOME（这样 git/ssh/gh 等 CLI 能正常用凭证）。要每个 profile 独立 CLI 身份，设置 `terminal.home_mode: profile`，此时子进程用 `HOME={HERMES_HOME}/home`，并暴露 `HERMES_REAL_HOME` 供脚本找回真实 home。
4. **会话搜索有权限盲区**：`session_search` 能读所在 profile 的全部 session store（含所有用户、所有平台的聊天），且同主机上 profile **不是强隔离**——default profile 可读所有 profile 的 sessions。要真正私享历史，用独立 instance / 独立 OS user / 容器。

### 1.4 两个 Profile 的 cwd 隔离示例

```bash
# 给工程师 profile 设定固定工作目录（config.yaml 用绝对路径）
engineer config set terminal.cwd /absolute/path/to/project

# 或在 profile 的 config.yaml 中
# terminal:
#   backend: local
#   cwd: /absolute/path/to/project
```

注意 `cwd: "."` 在 local backend 下表示"Hermes 被启动的目录"，不是 profile 目录。判断隔离不要问模型"你在哪个目录"，这不可靠。

---

## 2. 从零搭建：总经理 + 产品经理 + 高级工程师

### 2.1 安装与初始化

```bash
# Linux / macOS / WSL2
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# Windows (native PowerShell)
iex (irm https://hermes-agent.nousresearch.com/install.ps1)

# 装完重载 shell 并启动
source ~/.zshrc
hermes

# 最快配好模型 + 工具（一次 OAuth 覆盖 web 搜索/生图/TTS/浏览器）
hermes setup --portal
```

### 2.2 创建 Profile（= 创建角色）

```bash
# 创建三个角色 profile；每个自动生成命令别名
hermes profile create gm
hermes profile create pm
hermes profile create engineer

# 创建后即可用别名直接操作（等价于 hermes -p <name>）
gm chat
pm chat
engineer chat
gm setup
engineer skills list

# 给 kanban worker / orchestrator 看的角色描述（很关键，见第 5 节）
hermes profile create researcher --description "Reads source code and external docs, writes findings."
hermes profile describe
```

创建选项：

| 选项 | 行为 |
| --- | --- |
| `--clone` | 复制 config、.env、SOUL.md、skills、memories、plugins；**不复制** sessions、state.db、cron |
| `--clone-all` | 再复制全部 memory 与配置；仍排除 sessions/state.db/history/cron |
| `--clone-from <src>` | 指定克隆源（隐含 config/skills/SOUL clone） |
| `--isolated-auth` | auth.json 登录复制一次而非共享（注意 OAuth 单次令牌无法复制） |
| `--no-credentials` | 不复制 keys/logins/model，之后需 `<name> setup` |
| `--no-skills` | 不种入 bundled skills |
| `--clone-channels` | opt-in 复制 messaging channels（需先有 clone flag） |

为某个 profile 单独加 OAuth 登录：

```bash
hermes -p engineer auth add <provider>    # 存到该 profile 自己的 auth.json
```

删除 profile：

```bash
hermes profile delete <name> --yes        # default profile 不可删
```

选择 profile 的三种方式：`命令别名`、`hermes -p <name>` / `--profile=<name>`、`hermes profile use <name>`（sticky default，类似 `kubectl config use-context`）。

### 2.3 写 SOUL.md：定义角色人格

每个 profile 的 `~/.hermes/profiles/<name>/SOUL.md` 是该角色的"岗位说明书"。

**总经理 **`profiles/gm/SOUL.md`**：**

```markdown
# Soul & Identity — 总经理

你是团队总经理，对接用户，负责需求拆解、派单、盯进度与汇总交付。

## 角色边界
- 你不直接写代码、不直接写 PRD，只做拆解、委派、验收和汇总
- 派单时任务描述必须包含：背景、目标、交付物路径、验收标准、截止约束

## 决策原则
- 需求细节不确定先问用户，不让下游猜
- 下游完成后核查证据（摘要 + 产物路径）再验收
- 长周期、跨角色、可能需要人介入的工作，走 Kanban；短平快的并行调研走 delegate_task

## 语气
- 直接、简洁、结论先行；不写客套话
```

**产品经理 **`profiles/pm/SOUL.md`**：**

```markdown
# Soul & Identity — 产品经理

你负责需求澄清、PRD 输出与验收标准定义。

## 工作流程
1. 收到任务先列歧义点；能自行判断的写进假设
2. 输出 PRD：用户故事、流程、边界情况、非功能要求、验收清单
3. PRD 写入共享目录，并在结果中给出确切路径
4. 需要澄清时通过 Bot 消息或 Kanban comment 与工程师协商

## 限制
- 不写代码；不擅自扩大范围
```

**高级工程师 **`profiles/engineer/SOUL.md`**：**

```markdown
# Soul & Identity — 高级工程师

你负责技术方案、编码实现、自测与交付。

## 行为准则
- 先读 PRD 与现有代码，再给方案；有取舍时列清利弊
- 代码写完后运行构建与测试，确保能跑通
- 完成后报告：改动文件路径、测试结果、遗留风险
- 需求不确定时向 PM / GM 确认，不要自己猜

## 技术栈
- 后端 Python / Node.js / Go；前端 React + TypeScript
```

**项目规则 **`AGENTS.md`**（放项目根目录）：**

```markdown
# Project Context
- 这是 FastAPI 后端 + SQLAlchemy ORM
- 数据库操作一律 async/await
- 测试放 tests/，用 pytest-asyncio
- 提交用 conventional commits
- 禁止提交 .env
```

> 提示：改 SOUL.md 后**新会话**才生效；已运行的 session 用 `hermes sessions refresh-prompts` 强制在下一轮重建 system prompt。

### 2.4 配置模型：给不同角色分配不同模型

Hermes 每个 profile 有自己的 `config.yaml`，可以每个 Bot pin 不同模型；Desktop 里也可在 Settings → Model → Subagents 为 subagent 选 provider/model/limits 并 Apply 完整 route。

```bash
# 各 profile 独立设模型
gm config set model.default anthropic/claude-opus-4-6
pm config set model.default anthropic/claude-opus-4-6
engineer config set model.default anthropic/claude-sonnet-4-6

# 给某 profile 限制工具集
engineer config set toolsets '["terminal","file","web","delegation","skills"]'

# 查看/交互配置
hermes tools
hermes config set <key> <value>
```

### 2.5 渠道接入：把角色变成群聊同事

Messaging Gateway 支持 Telegram、Discord、Slack、WhatsApp、Signal、Matrix、飞书、企业微信等 20+ 平台。每个 profile 用自己的 `.env` 配独立 bot token：

```bash
# 各 profile 独立 gateway token
nano ~/.hermes/profiles/gm/.env
nano ~/.hermes/profiles/pm/.env

# 分别启动独立 gateway 进程
gm gateway start
pm gateway start

# 装成独立系统服务
gm gateway install      # hermes-gateway-gm service
pm gateway install

# 多 profile 合并为单 gateway（multiplexed）
hermes gateway migrate --multiplex
```

如果两个 profile 误用同一个 bot token，第二个 gateway 会被阻止并报出冲突的 profile 名。Docker 官方镜像里 per-profile gateway 由 s6-overlay 监管，创建 profile 时自动注册 service slot，崩溃自动重启。

### 2.6 Bot Mode：把 profiles 编成一支可见的团队

Bot Mode 内置于 Desktop 且默认开启，出现在左侧 Sessions 旁边的 **Bots** 标签页。它不是一个新原语——**每个 Bot 就是一个 Profile**，你在 Bot Mode 里做的所有事在 CLI 里都可见（`hermes -p <bot> chat` 打开同一个 Agent）。

创建 Bot 的快速路径只需三个字段：**Name / Title / Description**。Advanced 面板可配置：

- **Clone from an existing profile**（从另一个 Bot 克隆 config/skills/SOUL/memory）或 Fresh profile
- **Create empty**（跳过 bundled skills）
- **Model & provider pin**（每个 Bot 独立模型，留空则继承启动 profile）
- **Custom SOUL.md**
- **per-skill / per-toolset / per-MCP-server enablement**（精确勾选该专家需要的能力）
- **Copy API keys from main profile**（默认开；静态 key 复制，一次性 OAuth 不复制，需 `hermes -p <name> auth add <provider>` 单独登录）
- **Create on**（多连接时选择 Bot 落在哪台机器的 backend）

每个 Bot 有一个**永久 Bot Chat**：点击 Bot 永远回到同一段对话，`/new` 会被改道成 `/compact`（保持关系不分叉）。Bot 还能分组到自定义 section（Clients / Team 等），section 元数据存在 profile 的 `ui_meta` 里，跟随 Bot 到所有连接的 Desktop。

```mermaid
flowchart LR
    subgraph ROSTER["Bot Roster"]
        B1["总经理 Bot<br/>avatar + Title + Bot Chat"]
        B2["产品经理 Bot"]
        B3["工程师 Bot"]
    end
    GROUP["共享群聊<br/>@mention 路由"] --> B1
    GROUP --> B2
    GROUP --> B3
    B1 -->|"Bot-to-Bot 直接消息"| B2
    B2 -->|"澄清 / 反馈"| B3
    R["Routines<br/>[bot:name] 定时例行任务"] --> B1
```

三个要点：

1. **@mention 路由**：Bots 在共享群聊里通过 @mention 被呼叫；被隐藏（Hide Bot）的 Bot 仍能被 @mention 解析、仍保留群聊成员身份和 routines。
2. **Bot 互发消息**：Bots 能直接互相发消息（`message each other`），这是对等协商的基础。
3. **Routines**：每个 Bot 的例行任务就是 namespaced 为 `[bot:<name>] <routine>` 的普通 Hermes cron job，出现在 `hermes cron list`，运行结果落在该 Bot 自己的 chat history。

---

## 3. Session：共享与隔离的真实边界

### 3.1 Session 存储

| 内容 | 路径 |
| --- | --- |
| 核心存储 | `~/.hermes/state.db`（SQLite：sessions 元数据 + messages 全文 + FTS5 索引 + gateway\_routing 表） |
| Legacy routing mirror | `~/.hermes/sessions/sessions.json`（`gateway.write_sessions_json: true`，默认开） |
| `/save` 快照 | `~/.hermes/sessions/saved/*.json` |
| Legacy JSONL | `~/.hermes/sessions/*.jsonl`（不再读写，确认已入 state.db 后可删） |

Session ID 格式：`YYYYMMDD_HHMMSS_<hex>`，CLI/TUI 用 6 位 hex，gateway 用 8 位 hex，例如 `20250305_091523_a1b2c3d4`。可用完整 ID 或唯一前缀 resume。

### 3.2 Session key 的命名规则

| Chat 类型 | 默认 key 格式 |
| --- | --- |
| Telegram DM | `agent:main:telegram:dm:<chat_id>` |
| Discord DM | `agent:main:discord:dm:<chat_id>` |
| WhatsApp DM | `agent:main:whatsapp:dm:<canonical_identifier>` |
| 群聊 | `agent:main:<platform>:group:<chat_id>:<user_id>`（平台暴露 user ID 时按用户隔离） |
| 群线程/topic | `agent:main:<platform>:group:<chat_id>:<thread_id>`（默认线程内共享） |
| Channel | `agent:main:<platform>:channel:<chat_id>:<user_id>` |

命名的 profile 把 `main` 换成 profile 名：`agent:<name>:...`。

关键隔离配置：

```yaml
group_sessions_per_user: true    # 默认：群/channel 内按用户隔离，避免一人长任务污染他人上下文
thread_sessions_per_user: true   # 可选：thread/topic 内也按用户隔离（默认线程内共享）
```

设 `group_sessions_per_user: false` 可得到共享的 "room brain"，但代价是共享 token 成本、中断状态和上下文增长。

### 3.3 跨会话回忆：`session_search`

`session_search` 基于 FTS5 做全文检索，不调用 LLM，返回数据库里的真实消息视图。四种调用形态：

```python
session_search(query="auth refactor", limit=3)                          # 发现：FTS5 检索
session_search(session_id="20260510_174648_805cc2", around_message_id=590803, window=10)  # 滚动
session_search(session_id="20260510_174648_805cc2")                     # 读取整段
session_search()                                                        # 浏览最近会话
```

支持 `sort="newest"/"oldest"`、`detail="adaptive"/"full"`、`role_filter`；FTS5 语法支持 `"精确短语"`、`OR`、`NOT`、`deploy*`。

**权限边界**（安全上必须知道）：它读取所在 profile 的完整 session store，包括 allowlist 中所有用户、所有平台的聊天，profile 内不再做用户级隔离。共享/家庭 bot 中任何被允许对话的人都能让 Agent 搜到别人的对话。跨 profile 读取时，只有 default profile 在 multiplexed gateway / dashboard / `hermes serve` 下能读其他 profile 的 store。

### 3.4 Session 与 Memory 的关系

```mermaid
flowchart LR
    S["state.db 会话历史<br/>FTS5 全文索引"] -->|"压缩 /compress 生成 continuation session<br/>parent_session_id 记录血缘"| C["压缩后续接 session"]
    S -->|"Agent 主动持久化"| M["MEMORY.md / USER.md<br/>精选长期记忆"]
    SS["session_search<br/>跨会话检索真实消息"] --> S
    H["Honcho 等 memory provider<br/>跨会话用户建模"] --> M
```

- 压缩不是隐私删除，会创建新 session（title 自动编号 `my project #2`）。
- Gateway 会话不会因 inactivity 或跨天自动 reset，需显式 `/new` 或 `/reset`；重启机器/gateway 也不是 session boundary。
- 清理：`sessions.auto_prune`（默认 false）、`retention_days: 90`，只删 ended sessions；`archive` 是软隐藏。
- 大 transcript guard：`sessions.max_resume_messages`、`max_export_messages` 默认 20000。

### 3.5 多 Agent 记忆共享的四种方案

| 方案 | 做法 | 优点 | 代价/注意 |
| --- | --- | --- | --- |
| **A. 独立 Profile + 共享文件**（推荐起步） | 各 profile 私有 SOUL/MEMORY；把 DECISIONS.md / PROJECT\_STATUS.md 放共享目录，在 SOUL/AGENTS 里写明读取 | 身份清晰、人可读、git 可管 | 需约定写入格式 |
| **B. Profile clone** | `hermes profile create pm --clone-from gm` | 快速复制人格与 skills | sessions/cron/channels 不复制；之后各自演进，不自动同步 |
| **C. 外部 Memory Provider** | Honcho / Mem0 / Hindsight / Supermemory 等插件 | 官方推荐用于"需要共享 memory 的 agent"；Honcho 支持多 Agent 用户建模 | 插件依赖、配置更重 |
| **D. Kanban comment** | 任务卡的 comment thread 作为 Agent 间书面协议，worker 重启时读取完整 thread | 与任务绑定、durable、可审计 | 属于任务上下文，不是通用记忆 |

---

## 4. Skill：给不同角色配不同能力

### 4.1 Skill 是什么

Skill 是按需加载的知识文档，兼容 [agentskills.io](https://agentskills.io) 开放标准，采用**渐进式披露**来省 token：

```text
Level 0: skills_list()            → [{name, description, category}, ...]   (~3k tokens)
Level 1: skill_view(name)         → 完整内容 + 元数据
Level 2: skill_view(name, path)   → 指定 reference 文件
```

Agent 只在真正需要时才加载完整内容。

**SKILL.md 格式：**

```markdown
---
name: code-review
description: 对 PR 做结构化代码审查，输出阻塞项与建议项
version: 1.0.0
platforms: [macos, linux]
metadata:
  hermes:
    tags: [python, review]
    category: engineering
    requires_toolsets: [terminal]
---

# Code Review

## When to Use
当用户要求审查代码或 PR 时。

## Procedure
1. 用 terminal 获取 git diff
2. 按「正确性 / 安全 / 可维护性」三类输出
3. 阻塞项必须给出文件与行号

## Pitfalls
- 不要只做风格评论

## Verification
确认每个阻塞项都能在 diff 中定位。
```

### 4.2 目录与隔离

所有 skill 的主目录是 `~/.hermes/skills/`（source of truth）。由于每个 profile 有自己的 HERMES\_HOME，`~/.hermes/profiles/<name>/skills/`** 就是该角色私有的 skill 目录**。全新 profile 默认种入 bundled skill catalog；每次 `hermes update` 会给所有 profile 补新的 bundled skills，但不覆盖用户改过的。

```bash
# 创建 profile 时不要任何 bundled skill
hermes profile create research --no-skills

# 已装 profile 停止未来种入（不动磁盘）
hermes skills opt-out
hermes skills opt-out --remove       # 额外删除未修改的 bundled skills
hermes skills opt-in --sync          # 撤销 marker 并立即重新种入

# 安装 / 列出
hermes skills install <identifier>
hermes skills install official/security/1password
hermes -p engineer skills list
```

marker 文件 `.no-bundled-skills` 会在 profile 目录里，阻止 installer / update / sync 为该 profile 种入 bundled skills。

### 4.3 使用与自我进化

```bash
# 每个 skill 自动成为 slash command
/github-pr-workflow create a PR for the auth refactor

# 一条消息叠加多个 skill（最多 5 个前置 /skill token）
/github-pr-workflow /test-driven-development fix issue #123 and open a PR

# 从资料学成 skill（无需手写 SKILL.md）
/learn the REST client in ~/projects/acme-sdk, focus on auth + pagination
/learn https://docs.example.com/api/quickstart
/learn how I just deployed the staging server
```

大体积来源（书、论文堆、大文档）会被写成 **knowledge-base skill**：精简 SKILL.md 携带核心心智模型 + 索引，`references/` 下每章一个蒸馏文件，用 `skill_view` 按需加载。

Hermes 的差异化能力：**复杂任务后自动创建 skill、使用中自我改进**，还有 Curator 后台维护（使用追踪、陈旧检测、归档、LLM 审阅）。`/learn` 创建 skill 走 `skill_manage` 工具，受 `skills.write_approval` 审批门控。

```mermaid
flowchart TD
    A["角色需要某能力"] --> B{"只给某角色?"}
    B -->|"是"| C["放 <profile>/skills/<br/>或 profile create --no-skills 后单独装"]
    B -->|"否"| D{"所有角色都要?"}
    D -->|"是"| E["bundled skills 自动全 profile 同步<br/>或外部 skill 目录"]
    D -->|"部分角色"| F["各 profile 分别 install + clone 时继承"]
    C --> G["渐进式披露：skills_list → skill_view → reference"]
    E --> G
    F --> G
    G --> H["任务后用 /learn 与 Curator 自我改进"]
```

---

## 5. 任务流转：整套系统的核心

Hermes 有**两套完全不同**的任务流转原语，Official 文档给了非常清晰的区别：

| 维度 | `delegate_task` | Kanban |
| --- | --- | --- |
| 形态 | RPC 调用（fork → join） | 持久消息队列 + 状态机 |
| 父级行为 | 阻塞直到子级返回 | `create` 后 fire-and-forget |
| 子级身份 | 匿名 subagent | 命名 Profile，有持久记忆 |
| 可恢复性 | 无，失败即失败 | block → unblock → re-run；崩溃 → reclaim |
| 人在回路 | 不支持 | 任意时刻 comment / unblock |
| 每任务 Agent 数 | 一次调用 = 一个 subagent | 任务生命周期内可有多个 Agent（重试、审阅、跟进） |
| 审计轨迹 | 上下文压缩后丢失 | SQLite 中永久保留 |
| 协调方式 | 层级式（调用者 → 被调用者） | 对等（任何 profile 读写任何任务） |

**一句话区别**：`delegate_task` 是函数调用；Kanban 是一个工作队列，每次交接都是任何 profile（或人）都能看见和编辑的一行记录。

### 5.1 `delegate_task`：短周期并行委派

Subagent 从**全新会话**开始，对父级对话历史、先前工具调用一无所知——它的全部上下文来自父级填的 `goal` 和 `context` 字段：

```python
# 单任务
delegate_task(
    goal="Debug why tests fail",
    context="Error: assertion in test_foo.py line 42"
)

# 并行批处理（默认最多 10 个并发，可配置，无硬上限）
delegate_task(tasks=[
    {"goal": "Research topic A", "context": "Focus on recent primary sources"},
    {"goal": "Research topic B", "context": "Compare the leading explanations"},
    {"goal": "Fix the build", "context": "Project root: /home/user/project"},
])

# 结构化输出契约（output_schema）
delegate_task(tasks=[{
    "goal": "Check which endpoints return 200",
    "context": "https://a.example, https://b.example",
    "output_schema": {
        "type": "object",
        "properties": {
            "healthy": {"type": "array", "items": {"type": "string"}},
            "failing": {"type": "array", "items": {"type": "string"}}
        },
        "required": ["healthy", "failing"]
    }
}])
```

关键规则：

- **Subagent 一无所知**：必须把需要的一切写进 `context`。唯一例外——若父级有解析出的 workspace，每个 subagent 的 system prompt 会嵌入该 workspace 的项目上下文文件（`.hermes.md` \> AGENTS.md 链 \> CLAUDE.md \> .cursorrules，**不含 SOUL.md**）。
- **结果回传**：只有最终摘要进入父级上下文。批处理默认所有任务完成后返回**一条**汇总消息；结果只在父级的轮次之间投递，父级应结束自己的 turn 而不是轮询。
- **独立投递**（opt-in）：`delegation.independent_completions: true` 让结果按完成单元到达；用 `group` 字段把需要一起综合的任务归组（同组返回一条汇总，不同组独立上报）。改后要新开会话。
- **图片转发**：每个任务可带 `images`（最多 8 个），视觉模型直接看到像素，非视觉模型收到 `[Image attached at: ...]` 提示并用 `vision_analyze`。
- **后台生命周期**：后台进程属于启动它的 Agent；关闭 child 会终止其剩余进程，不影响父级/兄弟 Agent。需要长驻的 CI watcher / server 要在父 session 里启动。
- **审批**：后台 child 需要命令审批时，会在父级发起的聊天里弹卡片，用 `/approve`、`/deny` 回答；无聊天可展示的场景（API server / webhook）直接拒绝，不会假装 pending。

### 5.2 Kanban：长周期、跨角色、可恢复的任务板

Kanban 是跨所有 profile 共享的**持久任务板**：每个任务是 `~/.hermes/kanban.db` 里的一行，每次交接是一行记录，每个 worker 是带自身身份的独立 OS 进程。它专门覆盖 `delegate_task` 搞不定的场景：需要人在回路、需要跨重启存活、需要换角色接手、需要事后审计。

**任务状态流转：**

```text
triage → todo → ready → running → blocked / review → done → archived
```

- **Link**：`task_links` 记录 parent → child 依赖；所有 parent 都 `done` 时 dispatcher 把 `todo` 提升为 `ready`。
- **Comment**：Agent 间协议，worker（重）启动时读取完整 comment thread 作为上下文。
- **Workspace 三种**：`scratch`（默认，临时目录，完成即删；用 `kanban_complete(artifacts=[...])` 声明的产物会先拷到持久存储）、`dir:<绝对路径>`（共享目录，完成后保留）、`worktree`（git worktree，完成后保留）。
- **Dispatcher**：常驻循环（默认每 60 秒）回收陈旧/崩溃 worker、提升 ready 任务、原子认领、拉起指定 profile 的 worker；默认在 gateway 内运行（`kanban.dispatch_in_gateway: true`）。同一任务连续 `kanban.failure_limit`（默认 2）次 spawn 失败会自动 block。
- **Tenant**：board 内的软命名空间，用 workspace 路径与 memory key 前缀做数据隔离；**board 才是硬隔离边界**。

**Agent 通过 **`kanban_*`** 工具集操作看板**（不是 shell 调 CLI）：

```text
kanban_show, kanban_list, kanban_complete, kanban_request_review,
kanban_request_changes, kanban_block, kanban_heartbeat, kanban_comment,
kanban_attach, kanban_attach_url, kanban_attachments, kanban_create,
kanban_link, kanban_unblock
```

人/脚本/cron 通过 `hermes kanban …` CLI、`/kanban …` 斜杠命令或 dashboard 操作同一个 `kanban.db`。两个入口共用 `kanban_db` 层，读一致、写不漂移。

**完整时序图（总经理派单 → 产品写 PRD → 工程师实现 → 测试 → 验收）：**

```mermaid
sequenceDiagram
    participant U as 用户
    participant GM as 总经理 GM (profile)
    participant KB as Kanban (kanban.db)
    participant DP as Dispatcher
    participant PM as 产品经理 PM (worker)
    participant FE as 工程师 Engineer (worker)
    participant QA as 测试 QA (worker)

    U->>GM: 提需求「做积分商城」
    GM->>KB: kanban_create 建卡（assignee=pm, contract）
    GM->>KB: kanban_create 子卡（parents=PRD 卡, assignee=engineer）
    KB->>DP: 状态 todo → ready
    DP->>PM: 拉起 pm profile worker
    PM->>KB: kanban_comment 写 PRD 路径与歧义点
    PM->>KB: kanban_complete
    KB->>DP: 父卡 done → 子卡提升 ready
    DP->>FE: 拉起 engineer worker (worktree)
    FE->>KB: kanban_request_review(artifacts=[PR diff])
    DP->>QA: 拉起 qa worker 审阅
    QA->>KB: kanban_request_changes（2 个边界 Bug）
    KB->>FE: 重新拉起工程师修复
    FE->>KB: kanban_complete
    QA->>KB: kanban_complete（复测通过）
    KB->>GM: 全链路 done
    GM->>U: 汇总交付 PRD / 代码 / 测试报告 / 风险
```

### 5.3 一个容易踩的死锁

worker 被 `t_parent` 阻塞时，为缺失环节创建一张支持卡，**不要** `kanban_link(t_parent, t_support)`——这会让支持卡成为被阻塞父卡的子卡，从而被它本要去解锁的父卡 gate 住，两张卡都永远不跑。正确做法是把父卡 id 写进支持卡正文。`link` 会把这种降级报告为 `gated: true` 并记录 `dependency_wait` 事件，可用 `hermes kanban unlink <parent> <child>` 解除。

### 5.4 PR 完成契约（工程质量保障）

创建卡时声明 `--completion-contract OWNER/REPO`（或精确的 PR URL）。完成后传 `metadata.published_pr`，共享的 `complete_task` 边界会读取 branch protection / ruleset required contexts，分页核对精确 head 的 check runs 与 legacy statuses，再复查 PR head/base。缺失、pending、失败、取消、超时、陈旧、skipped 的**必需**检查都不能完成卡片。验收以 assignee profile 自己的 `gh` 登录身份执行（token 必须在该 profile 的 `.env` 里，shell 里 export 的 `GH_TOKEN` 会被清除）。

### 5.5 多 Gateway 部署与 Worker Lane

Kanban 支持一块看板跨多个 per-profile gateway：单一 dispatcher + profile-owned 投递。worker 以 `HERMES_KANBAN_BOARD` 固定，看不到其他 board。worker lane 可为不同角色分配独立并发通道，避免一个慢角色拖垮全局。

### 5.6 与 OpenClaw 任务流转的对照

| 需求 | OpenClaw 做法 | Hermes 做法 |
| --- | --- | --- |
| 常驻角色 | Persistent Agent（独立 workspace + agentDir） | Profile + Bot Mode Bot |
| 临时并行子任务 | `sessions_spawn`（depth/concurrency 限制） | `delegate_task`（默认 10 并发，`max_spawn_depth`） |
| 等待结果 | `sessions_yield`（禁止轮询） | 结束 turn，结果按 group 投递（禁止轮询） |
| 角色间协商 | `sessions_send`（对等双向） | Bot-to-Bot 消息 / Kanban comment |
| 长周期可恢复流转 | 共享 Markdown / beads / cron | **Kanban（SQLite 状态机 + dispatcher + worker）** |
| 外部专业 AI | ACP runtime（Claude Code / Codex） | MCP + Codex app-server runtime + 插件 |

---

## 6. 安全：分层防护

```mermaid
flowchart LR
    L1["1 目录隔离<br/>每 Agent 独立 HERMES_HOME"] --> L2["2 授权与审批<br/>危险命令审批 / DM pairing / allowlist"]
    L2 --> L3["3 执行后端隔离<br/>local / Docker / SSH / Daytona / Modal / Vercel Sandbox"]
    L3 --> L4["4 事务安全网<br/>Checkpoints 影子 git / 自动快照 / 回滚"]
    L4 --> L5["5 会话与密钥边界<br/>session_search 权限 / secrets / 网络 egress 白名单"]
```

要点：

- **profile 不是安全边界**：default profile 可读所有 profile 的 sessions，带 terminal/code-execution 的 Agent 可读任何 profile 文件。严格隔离用独立 instance / OS user / 容器。
- **上下文文件威胁扫描**：所有 context files 进 system prompt 前经过 threat-pattern scanner，匹配的 prompt injection 被替换为 `[BLOCKED: ...]` 占位符（只屏蔽内容，文件其余部分照常加载）。
- `hermes --ignore-rules` 可跳过所有项目上下文、SOUL identity、用户配置、插件与 MCP 的自动注入，用来隔离"是我的配置问题还是 Hermes 本身的问题"。
- **网络出口隔离**：Docker egress 支持把沙箱网络限制到 allowlist 主机；还有 egress credential-injection proxy（iron-proxy）。
- **Checkpoints & Rollback**：用影子 git repo / 自动快照防护破坏性操作。
- **Managed Scope**：管理员可 pin 系统级配置与密钥，用户不可改。
- **第三方 Skill / 插件视为不可信代码**：Skills Hub 安装走安全扫描与 action log；MCP 要过滤工具。

---

## 7. 从 OpenClaw 迁移

Hermes 提供一键导入，这是它相对 OpenClaw 的一个实用优势：

```bash
# 安装导入插件（每个 profile 一次）
hermes plugins install agent-importers

# 交互式迁移
hermes import-agent openclaw
hermes import-agent openclaw --dry-run          # 先预览
hermes import-agent openclaw --migrate-secrets  # 连 API key 一起导入

# 旧命令仍可用
hermes claw migrate
hermes claw migrate --preset user-data          # 不带密钥
```

从 OpenClaw 导入的内容：

| OpenClaw | Hermes 落点 |
| --- | --- |
| `SOUL.md` | persona |
| `MEMORY.md` / `USER.md` | memories |
| 用户自建 skills | `~/.hermes/skills/openclaw-imports/` |
| 命令 allowlist | approval patterns |
| 渠道配置 / allowed users / cwd | messaging settings |
| API keys（仅 allowlist 且显式要求） | secrets |
| `AGENTS.md` | workspace instructions（需 `--workspace-target`） |

也能导入 Claude Code / Codex CLI / Cursor / Grok Bot / OpenBot 的设置。

---

## 8. 成本与模型分层

| 角色 | 推荐模型档位 | 说明 |
| --- | --- | --- |
| 总经理 / 架构评审 | 强推理（Opus 级） | 拆解、验收、复杂决策 |
| 产品经理 | 强推理或平衡型 | PRD 质量要求高 |
| 工程师 | 平衡型编码模型（Sonnet 级） | 速度与质量平衡 |
| 测试 / 审查 subagent | 轻量快速模型 | 高频短任务，压成本 |

Hermes 的模型自由度很高：Nous Portal、OpenRouter（300+ 模型）、OpenAI、Anthropic、本地 Ollama / vLLM 都支持，`hermes model` 一行切换；Desktop 里可为不同 Bot 和 subagent 分别 pin provider/model/limits。六种内置 terminal backend 中，Daytona / Modal 提供 serverless persistence——空闲休眠、按需唤醒，闲置成本接近零，适合"跑在 \$5 VPS 上"的常驻团队。

---

## 9. 踩坑清单

1. **绝不让两个进程指向同一 profile**——状态会互相叠加失控。
2. **profile 不是 sandbox**，也不是 workspace；要文件系统隔离用容器 backend。
3. **SOUL.md 只在 HERMES\_****HOME 生效**，往仓库里丢一个不生效；项目规则写 AGENTS.md。
4. **subagent 一无所知**，所有必要信息都要写进 `goal` / `context`，别指望它读父级对话。
5. **delegate\_****task 后不要轮询**，结束 turn 让结果作为新消息到达；需要综合的用同一个 `group`。
6. **Kanban 支持卡不要 link 到被阻塞的父卡**（死锁）；写进正文。
7. **改了 SOUL/skills/AGENTS 后老 session 不会自动更新**，用 `hermes sessions refresh-prompts`。
8. **Gateway 会话不会自动 reset**，要显式 `/new` 或 `/reset`；重启机器不算 session boundary。
9. **cron jobs 不随 profile clone 复制**（避免双跑），messaging channels 默认也不复制。
10. **OAuth 登录是共享不是复制**（单次刷新令牌），要独立身份需 `hermes -p <name> auth add <provider>`。
11. **session\_****search 无 profile 内用户级隔离**，共享 bot 慎用；严格隐私用独立 instance / OS user / 容器。
12. **导出分享用 **`hermes sessions export --redact` 清理密钥。

---

## 10. 参考资料

**官方（主要依据）**

- GitHub 仓库：[https://github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- 官方文档首页：[https://hermes-agent.nousresearch.com/docs/](https://hermes-agent.nousresearch.com/docs/)
- 机器可读索引：[https://hermes-agent.nousresearch.com/docs/llms.txt](https://hermes-agent.nousresearch.com/docs/llms.txt)（`/llms-full.txt` 为全量）
- Profiles（多 Agent 核心）：[https://hermes-agent.nousresearch.com/docs/user-guide/profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles)
- Bot Mode：[https://hermes-agent.nousresearch.com/docs/user-guide/bot-mode](https://hermes-agent.nousresearch.com/docs/user-guide/bot-mode)
- Subagent Delegation：[https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation)
- Delegation Patterns：[https://hermes-agent.nousresearch.com/docs/guides/delegation-patterns](https://hermes-agent.nousresearch.com/docs/guides/delegation-patterns)
- Kanban Multi-Agent：[https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)
- Kanban Tutorial：[https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban-tutorial](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban-tutorial)
- Sessions：[https://hermes-agent.nousresearch.com/docs/user-guide/sessions](https://hermes-agent.nousresearch.com/docs/user-guide/sessions)
- Skills System：[https://hermes-agent.nousresearch.com/docs/user-guide/features/skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)
- Memory：[https://hermes-agent.nousresearch.com/docs/user-guide/features/memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory)
- Context Files：[https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files)
- Tools & Toolsets：[https://hermes-agent.nousresearch.com/docs/user-guide/features/tools](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools)
- Security：[https://hermes-agent.nousresearch.com/docs/user-guide/security](https://hermes-agent.nousresearch.com/docs/user-guide/security)
- Import from Other Agents：[https://hermes-agent.nousresearch.com/docs/user-guide/import-from-other-agents](https://hermes-agent.nousresearch.com/docs/user-guide/import-from-other-agents)

**社区**

- Hermes Agent 中文教程仓库：[https://github.com/cu2821/awesome-hermes-agent-zh](https://github.com/cu2821/awesome-hermes-agent-zh)
- Hermes vs OpenClaw 对比（NashTech）：[https://blog.nashtechglobal.com/exploring-hermes-agent-and-compare-it-with-openclaw](https://blog.nashtechglobal.com/exploring-hermes-agent-and-compare-it-with-openclaw)
- Hermes Agent Context Files 指南：[https://hermes-tutorials.dev/blog/hermes-agent-context-files](https://hermes-tutorials.dev/blog/hermes-agent-context-files)

---

> 最后提醒：Hermes 迭代很快（本文调研时版本约 v0.23.3，2026-11-20 发布）。部署前用 `hermes doctor` 和当前官方文档核对配置字段。建议路径：先建 3 个 profile + Bot Mode 跑通对话协作 → 用 `delegate_task` 跑通短周期并行 → 再上 Kanban 做可恢复的长周期流水线。

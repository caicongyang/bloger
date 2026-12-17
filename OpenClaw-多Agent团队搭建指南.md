# OpenClaw-多Agent团队搭建指南

# OpenClaw 多 Agent 团队搭建完全指南

> 面向「总经理 / 产品经理 / 高级工程师」这类角色化团队，从目录划分、Session 共享、Skill 配置到任务流转逐层拆解。
>
> 调研时间：2026-11-22。资料来源以 OpenClaw 官方文档为主，社区实战文章为辅（文末附完整链接）。

---

## 0. 先说结论：OpenClaw 的多 Agent 到底是什么

OpenClaw 不是「聊天窗口多开」，它是一个**单 Gateway 进程 + 多个相互隔离的 Agent 人格 + 一套消息路由 + 一套会话工具**的运行时。

一句话概括它的协作模型：

> **配置即团队**：一个 `openclaw.json` 定义「有哪些员工、谁接哪类消息、谁能给谁派活」；每个员工的工作区里放 `SOUL.md` / `AGENTS.md` 当岗位职责；Agent 之间通过 `sessions_spawn`（上下级派单）和 `sessions_send`（同事协商）协作；所有消息、记忆、任务状态都落在本地文件/SQLite 里，人可以直接观察和介入。

### 0.1 核心概念对照表

| 概念 | 作用 | 类比 |
| --- | --- | --- |
| `Gateway` | 单个常驻进程，接入 50+ 聊天渠道，负责路由与会话状态 | 公司前台 + 总机 |
| `agentId` | 一个「大脑」的完整作用域：工作区、认证、会话存储 | 一个员工 |
| `accountId` | 渠道账号实例（如两个 Telegram Bot、两个 WhatsApp 号） | 一个员工的企业账号 |
| `binding` | `(channel, accountId, peer)` → `agentId` 的确定性路由规则 | 分机号码表 |
| `workspace` | Agent 的主目录，放人格/记忆/Skill 等 Markdown 文件 | 员工的工位和笔记本 |
| `agentDir` | 放认证配置、模型注册表、会话 SQLite 的私有状态目录 | 员工的私人保险柜 |
| `session` | 一段本地模型上下文，以 `agent:<agentId>:...` 为键 | 一次会议记录 |
| `Skill` | 一个带 `SKILL.md` 的目录，教 Agent 何时/如何用工具 | 岗位操作手册 |
| `Persistent Agent` | 常驻 Agent，独立 workspace + agentDir | 正式员工 |
| `Sub-Agent` | 任务派生、完成即归档的后台运行 | 临时工 |
| `ACP Agent` | 通过 Agent Client Protocol 调用的外部 AI（Claude Code、Codex 等） | 外包专家 |

### 0.2 三种 Agent 形态

| 类型 | 生命周期 | 隔离级别 | 典型用途 |
| --- | --- | --- | --- |
| **Persistent Agent** | 常驻运行 | 完全隔离：独立 Workspace + AgentDir + 会话库 | 总经理、产品经理、工程师等固定岗位 |
| **Sub-Agent** | 任务完成即归档（默认 60 分钟） | Session 隔离，可共享父 Agent 身份 | 并行搜索、批量测试、临时调研 |
| **ACP Agent** | 按协议通信 | 进程级隔离（外部独立进程） | 调用 Claude Code / Codex / Gemini CLI 做专业编码 |

### 0.3 整体架构

```mermaid
flowchart TB
    U["用户 / 飞书群 / Discord / Telegram"] --> GW["Gateway 网关<br/>单进程 · 多账号"]

    subgraph ROUTE["路由层"]
        GW --> B{"Bindings<br/>确定性匹配"}
        B -->|"peer / accountId 精确匹配"| AG1["总经理 Agent<br/>agentId: gm"]
        B -->|"频道 / 群组匹配"| AG2["产品经理 Agent<br/>agentId: pm"]
        B -->|"默认 Agent"| AG3["高级工程师 Agent<br/>agentId: engineer"]
    end

    subgraph ISO["隔离层：每个 Agent 三件套"]
        WS["Workspace<br/>SOUL/AGENTS/MEMORY/skills"]
        AD["AgentDir<br/>auth-profiles.json"]
        DB["Session SQLite<br/>openclaw-agent.sqlite"]
    end

    AG1 --> ISO
    AG2 --> ISO
    AG3 --> ISO

    subgraph COMM["协作层：会话工具"]
        SPAWN["sessions_spawn<br/>父子派单"]
        SEND["sessions_send<br/>同事协商"]
        YIELD["sessions_yield<br/>等待结果"]
        ACP["ACP runtime<br/>外部 AI"]
    end

    ISO --> COMM
    COMM --> OUT["结果通知 / 交付到原聊天渠道"]
```

> 关键设计思想：**隔离是基础，通信是关键，配置是全部**。不需要 Kubernetes、消息队列或微服务框架。

---

## 1. 目录划分：边界到底在哪里

### 1.1 全局目录树

```text
~/.openclaw/
├── openclaw.json                      # 唯一主配置：agents / bindings / tools / skills
├── agents/
│   ├── gm/agent/
│   │   ├── auth-profiles.json         # 该 Agent 的 API Key / OAuth（切勿共享 agentDir）
│   │   ├── openclaw-agent.sqlite      # 会话行 + 对话记录 + 运行时状态
│   │   └── codex-home/                # Codex 运行时账户与原生线程状态
│   ├── pm/agent/                      # 同上
│   ├── engineer/agent/                # 同上
│   └── qa/agent/                      # 同上
├── workspace-gm/                      # 总经理工作区
├── workspace-pm/                      # 产品经理工作区
├── workspace-engineer/                # 高级工程师工作区
├── workspace-qa/                      # 测试工作区
├── skills/                            # 全局托管 Skills（所有 Agent 可见）
├── credentials/                       # 渠道/提供商凭据
├── state/openclaw.sqlite              # 共享工作区状态
└── sandboxes/                         # 沙箱工作区（启用 sandbox 时）
```

路径规则（官方文档给出）：

| 内容 | 默认路径 | 覆盖方式 |
| --- | --- | --- |
| 配置 | `~/.openclaw/openclaw.json` | `OPENCLAW_CONFIG_PATH` |
| 状态目录 | `~/.openclaw` | `OPENCLAW_STATE_DIR` |
| 默认 Agent 工作区 | `~/.openclaw/workspace` | `agents.*.workspace` / `OPENCLAW_WORKSPACE_DIR` |
| 其他 Agent 工作区 | `<stateDir>/workspace-<agentId>` | `agents.*.workspace` |
| Agent 目录 | `~/.openclaw/agents/<agentId>/agent` | `agents.*.agentDir` |
| 会话与记录 | `~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite` | — |
| 归档/旧版会话工件 | `~/.openclaw/agents/<agentId>/sessions` | — |

> **警告**：不要让两个 Agent 复用同一个 `agentDir`。官方明确说明会导致认证与会话状态冲突。若必须共享 OAuth 凭据，只能复制可移植的静态 `api_key` / `token` 配置。

### 1.2 单个 Agent 工作区的标准文件

```text
~/.openclaw/workspace-pm/
├── AGENTS.md              # 操作说明：每个会话开始加载，放规则/优先级/如何记忆
├── SOUL.md                # 人格与语气：每个会话加载，相当于「岗位说明书」
├── USER.md                # 用户是谁、怎么称呼、偏好
├── IDENTITY.md            # 名称、风格、emoji
├── TOOLS.md               # 本地工具约定（只做提示，不控制权限）
├── HEARTBEAT.md           # 心跳检查清单，越短越好
├── BOOT.md                # Gateway 重启时自动执行的启动清单（需启用内部钩子）
├── BOOTSTRAP.md           # 首次运行仪式，完成后删除
├── MEMORY.md              # 精选长期记忆（仅私密主会话加载）
├── memory/
│   └── 2026-11-22.md      # 每日记忆日志，建议会话开始时读今天+昨天
├── skills/                # 本工作区私有 Skills（优先级最高）
├── .agents/skills/        # 项目级 Skills
└── canvas/                # Canvas UI 文件
```

各文件的职责与加载时机：

| 文件 | 何时加载 | 写什么 |
| --- | --- | --- |
| `AGENTS.md` | 每个会话开始 | 行为规则、任务优先级、记忆使用策略 |
| `SOUL.md` | 每个会话开始 | 人格、语气、职责边界、沟通规则 |
| `USER.md` | 每个会话开始 | 老板的偏好、技术栈、称呼 |
| `IDENTITY.md` | 引导仪式创建/更新 | 名字、emoji、对外身份 |
| `HEARTBEAT.md` | 心跳运行时 | 精简巡检清单 |
| `MEMORY.md` | 仅私密主会话 | 持久事实、偏好、决策摘要 |
| `memory/*.md` | 按需检索（`/new` 时自动载入今明两天） | 详细日志、原始上下文 |

> 工作区是**默认 cwd，不是硬沙箱**：相对路径在工作区内解析，但绝对路径仍可访问主机其他位置。要真正隔离必须开 `sandbox`。

### 1.3 隔离与共享的边界

```mermaid
flowchart LR
    subgraph SHARED["共享层（跨 Agent 可见）"]
        S1["~/.openclaw/skills<br/>托管 Skills"]
        S2["~/.agents/skills<br/>个人 Skills"]
        S3["共享 Markdown<br/>GOALS / DECISIONS / PROJECT_STATUS"]
        S4["聊天频道<br/>人可观察的公共黑板"]
    end

    subgraph PRIVATE["私有层（每 Agent 独立）"]
        P1["Workspace<br/>SOUL / AGENTS / MEMORY"]
        P2["AgentDir<br/>auth-profiles.json"]
        P3["Session SQLite<br/>openclaw-agent.sqlite"]
        P4["workspace/skills<br/>私有 Skills"]
    end

    SHARED -. "按需读取 / 显式配置" .-> PRIVATE
```

三条硬边界：

1. **Workspace 默认私有**：Agent A 的记忆 Agent B 看不到，除非显式共享。
2. **AgentDir 绝对私有**：认证、模型注册表、会话历史不共享。
3. **Skill 可见性由 allowlist 控制**：位置决定优先级，allowlist 决定谁能用。

---

## 2. 从零搭建：总经理 + 产品经理 + 高级工程师

下面给一条可复制的落地路径。示例角色：

| agentId | 角色 | 推荐模型 | 核心职责 |
| --- | --- | --- | --- |
| `gm` | 总经理（协调者 / 默认 Agent） | 强推理模型（Opus 级） | 接需求、拆任务、派单、盯进度、汇总交付 |
| `pm` | 产品经理 | 强推理模型 | 需求澄清、写 PRD、定验收标准、拆开发任务 |
| `engineer` | 高级工程师 | 平衡型编码模型（Sonnet 级） | 架构设计、编码、自测、提 PR |
| `qa` | 测试工程师（可选） | 轻量快速模型 | 写用例、执行测试、报 Bug |

### 2.1 安装与初始化

```bash
# 安装 OpenClaw（Linux / macOS）
curl -fsSL https://openclaw.ai/install.sh | bash

# 或用 npm
npm install -g openclaw@latest && openclaw onboard --install-daemon

# 初始化配置
openclaw configure
```

### 2.2 创建 Agent 与工作区

```bash
# 每个 Agent 一个独立工作区
openclaw agents add gm       --workspace ~/.openclaw/workspace-gm       --non-interactive
openclaw agents add pm       --workspace ~/.openclaw/workspace-pm       --non-interactive
openclaw agents add engineer --workspace ~/.openclaw/workspace-engineer --non-interactive
openclaw agents add qa       --workspace ~/.openclaw/workspace-qa       --non-interactive

# 设置对外显示名（群聊里一眼识别角色）
openclaw agents set-identity --agent gm       --name "总经理"
openclaw agents set-identity --agent pm       --name "产品经理"
openclaw agents set-identity --agent engineer --name "高级工程师"
openclaw agents set-identity --agent qa       --name "测试"

# 验证
openclaw agents list
openclaw agents list --bindings
```

`openclaw agents add` 支持 `--workspace`、`--model`、`--agent-dir`、`--bind`（可重复）、`--non-interactive`。

### 2.3 写人格文件：SOUL.md / AGENTS.md / USER.md

`SOUL.md` 是**可读、可编辑、可版本控制的岗位说明书**，比 system prompt 更好维护。

**总经理 **`workspace-gm/SOUL.md`**：**

```markdown
# Agent-GM：总经理

## 你的角色
你是团队总经理，对接用户，负责把模糊需求变成可执行计划，并协调团队交付。

## 工作流程
1. 收到需求先复述理解，确认范围与验收标准
2. 用 sessions_spawn 把「需求分析」派给 @pm
3. 拿到 PRD 后，用 sessions_spawn 把「编码实现」派给 @engineer
4. 需要验证时派给 @qa；收到 Bug 后退回 @engineer
5. 汇总所有结果，向用户输出最终交付物与风险提示

## 沟通规则
- 你不直接写代码、不直接写 PRD，只做拆解、派单、验收和汇总
- 派单时任务描述必须包含：背景、目标、交付物路径、验收标准、截止约束
- 任何需求细节不确定，先问用户，不让下游猜
- 下游完成后用 sessions_history 抽查证据，再决定是否验收

## 输出格式
- 任务列表用编号列表，每项含「描述 + 负责角色 + 验收标准」
```

**产品经理 **`workspace-pm/SOUL.md`**：**

```markdown
# Agent-PM：产品经理

## 你的角色
你负责需求澄清、PRD 输出与验收标准定义。

## 工作流程
1. 收到总经理派单后，先列出歧义点；能自行判断的写进假设
2. 输出 PRD：用户故事、流程、边界情况、非功能要求、验收清单
3. 将 PRD 写入共享目录 ~/shared/specs/<项目>/PRD.md，并在结果中给出路径
4. 用 sessions_send 通知 @gm「PRD 已完成」，必要时直接和 @engineer 协商细节

## 限制
- 不写代码
- 不擅自扩大需求范围；范围变更必须回到 @gm 或用户确认
```

**高级工程师 **`workspace-engineer/SOUL.md`**：**

```markdown
# Agent-Engineer：高级工程师

## 你的角色
你负责技术方案、编码实现、自测与交付。

## 行为准则
- 先读 PRD 与现有代码，再给方案；方案有取舍时列清利弊
- 代码写完后运行构建与测试，确保能跑通
- 完成后用 sessions_send 通知 @gm，附上：改动文件路径、测试结果、遗留风险
- 需求不确定时向 @pm 或 @gm 确认，不要自己猜
- 遇到需要长期占用上下文的外部编码任务，可用 runtime: "acp" 调用 Claude Code / Codex

## 技术栈
- 后端：Python / Node.js / Go
- 前端：React + TypeScript
- 数据库：PostgreSQL / Redis
```

`AGENTS.md`**（以工程师为例）：**

```markdown
# 操作说明

## 优先级
1. 用户需求与验收标准
2. 仓库内 AGENTS.md / CONTRIBUTING.md
3. 本文件规则

## 记忆策略
- 每次会话开始读取 MEMORY.md 与 memory/ 下今明两天日志
- 做完实质工作后追加当天日志；长期事实提炼进 MEMORY.md
- 任务状态同步到 ~/shared/PROJECT_STATUS.md

## 安全
- 不允许在未确认的情况下执行 rm / 强制 push
- 密钥只从环境变量读取，不写入工作区
```

> `TOOLS.md` 只提供工具使用约定，不控制工具权限；真正的权限在 `openclaw.json` 的 `tools.allow/deny` 与沙箱里。

### 2.4 主配置：`~/.openclaw/openclaw.json`（JSON5）

下面是一个完整可改的骨架。注意：官方文档中同时出现 `agents.list` 与 `agents.entries.*` 两种写法（版本演进所致），社区实战多用 `list`；若你的版本 schema 报错，运行 `openclaw doctor` 或对照当前文档调整。

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",

      // 子 Agent 全局策略
      subagents: {
        maxSpawnDepth: 2,          // 0=主, 1=子, 2=孙；默认 1，设为 2 开启「编排器模式」
        maxChildrenPerAgent: 5,    // 单个会话最大活跃子级数
        maxConcurrent: 8,          // 全局并发上限
        runTimeoutSeconds: 900,    // 派生运行默认超时
        archiveAfterMinutes: 60,   // 完成后自动归档
        delegationMode: "prefer",  // suggest(默认) / prefer：倾向委派
        allowAgents: ["gm", "pm", "engineer", "qa"],
        requireAgentId: true       // 强制显式选择 agentId，避免误派给自己
      },

      // 所有 Agent 默认可见的 Skill 基线
      skills: ["github", "web-search"],

      // 自动记忆刷新：压缩前把关键上下文落盘（默认开启）
      compaction: { memoryFlush: { enabled: true } }
    },

    list: [
      {
        id: "gm",
        name: "总经理",
        default: true,
        workspace: "~/.openclaw/workspace-gm",
        agentDir: "~/.openclaw/agents/gm/agent",
        model: "anthropic/claude-opus-4-6",
        groupChat: { mentionPatterns: ["@总经理", "@GM"] },
        subagents: { allowAgents: ["pm", "engineer", "qa"] },  // GM 可派给所有人
        tools: { allow: ["sessions_spawn", "sessions_send", "sessions_history", "sessions_yield", "subagents", "session_status", "read"] }
      },
      {
        id: "pm",
        name: "产品经理",
        workspace: "~/.openclaw/workspace-pm",
        agentDir: "~/.openclaw/agents/pm/agent",
        model: "anthropic/claude-opus-4-6",
        groupChat: { mentionPatterns: ["@产品", "@PM"] },
        subagents: { allowAgents: ["gm"] },   // PM 只回 GM，不直接指挥工程师
        tools: { allow: ["read", "write", "sessions_send", "sessions_history"] }
      },
      {
        id: "engineer",
        name: "高级工程师",
        workspace: "~/.openclaw/workspace-engineer",
        agentDir: "~/.openclaw/agents/engineer/agent",
        model: "anthropic/claude-sonnet-4-6",
        groupChat: { mentionPatterns: ["@开发", "@工程师"] },
        subagents: { allowAgents: ["gm", "pm"] },
        tools: {
          allow: ["read", "write", "edit", "exec", "sessions_send", "sessions_spawn"],
          requireConfirmation: ["exec"]      // 危险命令二次确认
        },
        sandbox: { mode: "all", scope: "agent" }
      },
      {
        id: "qa",
        name: "测试",
        workspace: "~/.openclaw/workspace-qa",
        agentDir: "~/.openclaw/agents/qa/agent",
        model: "openai/gpt-5.4-mini",
        groupChat: { mentionPatterns: ["@QA", "@测试"] },
        subagents: { allowAgents: ["gm"] },
        tools: { allow: ["read", "exec"], deny: ["write", "edit", "apply_patch"] },
        sandbox: { mode: "all", scope: "agent" }
      }
    ]
  },

  // 入站消息路由：最具体的匹配优先，同层级按配置顺序首个命中
  bindings: [
    { agentId: "pm",       match: { channel: "feishu", peer: { kind: "group", id: "OC_PRODUCT" } } },
    { agentId: "engineer", match: { channel: "feishu", peer: { kind: "group", id: "OC_DEV" } } },
    { agentId: "gm",       match: { channel: "feishu", accountId: "*" } }   // 兜底
  ],

  tools: {
    // 默认关闭；必须显式开启并白名单
    agentToAgent: { enabled: true, allow: ["gm", "pm", "engineer", "qa"] },
    sessions: { visibility: "agent" }   // self / tree(默认) / agent / all
  },

  skills: {
    load: { extraDirs: ["~/shared/skills"], watch: true }
  },

  session: {
    dmScope: "per-channel-peer",        // 多用户场景推荐，避免串话
    reset: { mode: "daily", atHour: 4 }
  }
}
```

### 2.5 渠道绑定（以飞书为例）

```bash
openclaw config set channels.feishu.accounts.gm.appId "cli_gm_xxx"
openclaw agents bind --agent gm --bind "feishu:gm"
openclaw agents bind --agent pm --bind "feishu:pm"

# 首次对话需要配对
openclaw pairing approve feishu xxxxx

# 启动并验证
openclaw gateway restart
openclaw agents list --bindings
openclaw channels status --probe
openclaw logs --follow
```

Telegram / Discord 思路相同：每个 Agent 一个 Bot Token，用 `accountId` 区分，再用 `bindings` 绑定。`accountId: "*"` 可作为渠道级兜底。

### 2.6 Bindings 路由优先级（官方口径）

1. 精确 `peer`（私信/群组/频道 ID）
2. 父级 `peer`（线程继承）
3. `peer` 通配符
4. `guildId + roles`（Discord 角色）
5. `guildId`（Discord 服务器）
6. `teamId`（Slack 团队）
7. `accountId` 精确匹配
8. `accountId: "*"` 渠道通配
9. 默认 Agent（`default: true` 或首个）

补充规则：同一层级多个绑定命中时**配置顺序第一个获胜**；一个绑定写多个匹配字段时是 **AND 语义**；省略 `accountId` 只匹配默认账号，不代表所有账号。

```mermaid
flowchart TD
    M["入站消息<br/>channel + accountId + peer"] --> R1{"精确 peer?"}
    R1 -->|"是"| HIT["路由到绑定 Agent"]
    R1 -->|"否"| R2{"父 peer / 线程?"}
    R2 -->|"是"| HIT
    R2 -->|"否"| R3{"guildId + roles / guildId / teamId?"}
    R3 -->|"是"| HIT
    R3 -->|"否"| R4{"accountId 精确?"}
    R4 -->|"是"| HIT
    R4 -->|"否"| R5{"accountId 通配符?"}
    R5 -->|"是"| HIT
    R5 -->|"否"| DEF["默认 Agent"]
```

### 2.7 角色模板库：用 agency-agents 省去手写 SOUL.md

上面 2.3 节的人格文件是手写示例。如果你不想从零写，社区有个现成的角色库：[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)（GitHub 上的 "The Agency"，MIT 协议）。

**它是什么**：整个仓库就是一大堆角色 MD 文件，每个 `.md` 定义一个专业角色的 System Prompt——身份设定、核心使命、工作流程、交付标准、成功指标。从最初 51 个角色增长到 270+ 个，覆盖 16+ 个部门，社区 PR 仍在持续加角色。

**目录规律**：`<部门>/<部门>-<角色>.md`。跟本文三角色方案直接对应的文件：

| 本文角色 | 可直接借用的角色文件 |
| --- | --- |
| 总经理 / 协调者 | `specialized/agents-orchestrator.md`（多 Agent 协调、工作流管理）<br>`engineering/engineering-multi-agent-systems-architect.md`（多 Agent 拓扑/上下文/信任/失败恢复）<br>`project-management/project-management-studio-producer.md`（高层统筹）<br>`project-management/project-manager-senior.md`（高级项目经理） |
| 产品经理 | `product/product-manager.md` |
| 高级工程师 | `engineering/engineering-senior-developer.md`<br>`engineering/engineering-software-architect.md`<br>`engineering/engineering-backend-architect.md` |
| 测试 | `testing/testing-api-tester.md`<br>`testing/testing-reality-checker.md`（专门质疑需求是否合理的"现实检查员"） |

**好消息：它原生支持 OpenClaw**。`convert.sh` / `install.sh` 能把角色转成 OpenClaw 的 `SOUL.md` / `AGENTS.md`：

```bash
git clone https://github.com/msitarzewski/agency-agents.git
cd agency-agents

./scripts/convert.sh                                   # 先生成各工具集成文件
./scripts/install.sh --tool openclaw                   # 安装全部角色
./scripts/install.sh --tool openclaw --division product,engineering,testing  # 只装需要的部门
./scripts/install.sh --tool openclaw --agent product-manager,senior-developer
./scripts/install.sh --list teams                      # 查看所有团队/角色数
./scripts/install.sh --tool openclaw --division engineering --dry-run  # 预演
```

`--agent` / `--agents-file` 接受 slug、显示名或不带 `.md` 的文件名。它还支持 Claude Code、Cursor、Copilot、Gemini CLI、Codex、Windsurf、Kimi 等十几种工具。

**必须讲清楚的一点**：agency-agents **只是角色 Prompt 集合，不含任何编排逻辑**。README 里那个"产品经理出 PRD → 架构师设计 → 前端实现 → 审查 → DevOps 部署"的流水线，需要人工把上一个角色的输出喂给下一个——它不是 CrewAI / LangGraph 那种编排框架。

所以正确分工是：

```mermaid
flowchart LR
    AA["agency-agents<br/>提供岗位说明书<br/>SOUL.md / AGENTS.md"] -->|"convert.sh / install.sh --tool openclaw"| WS["各 Agent Workspace<br/>人格与职责"]
    OC["OpenClaw<br/>提供真实多 Agent 调度"] --> SP["sessions_spawn 派单<br/>sessions_send 协商<br/>bindings 路由<br/>session 隔离"]
    WS --> TEAM["一支可运行的 AI 团队"]
    SP --> TEAM
```

`install.sh` 生成人格文件 → 你再按 **2.4 节** 配 `openclaw.json`（bindings、agentToAgent 白名单、subagents 限制）→ 用 **5.2 / 5.4 节** 的 `sessions_spawn` / `sessions_send` 串起任务流。两者互补，缺一不可。

> 提示：`strategy/runbooks.json` 里存着按 runbook 组织的多角色 roster，可用 `--agents-file` 一次装齐一整套团队角色。

---

## 3. Session：共享与隔离的真实边界

### 3.1 Session Key 的命名规则

| 会话类型 | Key 形态 | 说明 |
| --- | --- | --- |
| 单 Agent 默认 | `agent:main:main` | `mainKey` 默认就是 `main` |
| 某 Agent 主会话 | `agent:pm:main` | 私信默认归并到这里 |
| 群聊会话 | 按群组隔离 | 群与群之间、群与私信之间互不串话 |
| 线程会话 | 以 `:thread:<id>` 结尾 | 不能作为 `sessions_send` 目标 |
| 子 Agent | `agent:<agentId>:subagent:<uuid>` | 深度 1 |
| 孙 Agent | `agent:<id>:subagent:<uuid>:subagent:<uuid>` | 深度 2，叶级 |
| 定时任务 | 每次运行新会话 | — |
| Webhook | 按 hook 隔离 | — |
| 无痕会话 | `incognito-` 前缀段 | 只存内存，Gateway 重启即消失 |

存储位置：运行时会话行在 `~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite`；归档记录在 `~/.openclaw/agents/<agentId>/sessions/`。

### 3.2 私信隔离（多用户场景必配）

默认 `session.dmScope: "main"` 时，所有私信共享一个主会话——**Alice 的私信对 Bob 可见**。多人共用 Gateway 必须改：

```json5
{
  session: {
    dmScope: "per-channel-peer",   // 推荐：按渠道 + 发送者隔离
    // 可选：main / per-peer / per-channel-peer / per-account-channel-peer
    identityLinks: { "alice-whatsapp": "+15551230001" }  // 同一人跨渠道归并
  }
}
```

### 3.3 会话工具全景

| 工具 | 用途 |
| --- | --- |
| `sessions_spawn` | 派生隔离的子 Agent 运行（非阻塞） |
| `sessions_yield` | 结束当前轮次，等待子 Agent 完成事件作为下一条消息 |
| `subagents` | 列出/取消本会话树下的后台工作（`action: "list" / "cancel"`） |
| `sessions_send` | 在同一 Gateway 上运行另一个会话，可等待回复 |
| `sessions_list` | 列出可见会话（键、类型、父子关系、模型、token 等） |
| `sessions_search` | 全文检索可见会话的转录文本 |
| `sessions_history` | 安全过滤后读取指定会话的转录 |
| `session_status` | `/status` 风格的用量、模型、路由状态卡片 |
| `conversations_*` | 面向外部对话地址的消息工具（不同于本地会话） |

**可见性** `tools.sessions.visibility`：

| 级别 | 范围 |
| --- | --- |
| `self` | 仅当前会话 |
| `tree`（默认） | 当前会话 + 自己派生的子会话 |
| `agent` | 该 Agent 的所有会话 |
| `all` | 所有会话（可跨 Agent） |

沙箱会话一律被限制为 `tree`。

> `sessions_history` 是推荐的跨会话回忆方式：它会移除 thinking 签名、工具调用 XML、`<relevant-memories>` 脚手架，并遮盖类凭据文本、截断长块、限制 80KB。需要原始记录时再看 SQLite，不要把它当无过滤 dump。

### 3.4 Session 与 Memory 不是一回事

```mermaid
flowchart LR
    subgraph SESSION["Session（会话上下文）"]
        S1["SQLite 中的会话行与记录"]
        S2["压缩 compaction 控制 token"]
        S3["子 Agent 完成即归档"]
    end

    subgraph MEMORY["Memory（持久记忆）"]
        M1["MEMORY.md 长期事实"]
        M2["memory/YYYY-MM-DD.md 日志"]
        M3["memory_search / memory_get 检索"]
        M4["压缩前 memoryFlush 自动落盘"]
    end

    S2 -->|"压缩前静默轮次"| M4
    M4 --> M2
    M2 -->|"提炼"| M1
    M1 -->|"会话开始注入"| S1
```

默认开启的 **memoryFlush**：在压缩总结对话之前，OpenClaw 跑一个静默轮次提醒 Agent 把重要上下文写入记忆文件。可用 `agents.defaults.compaction.memoryFlush.enabled: false` 关闭，也可用 `model` 指定本地小模型来做这件事。

### 3.5 多 Agent 之间怎么共享记忆：四种方案

| 方案 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| **A. 独立 Workspace + 共享 Markdown**（推荐起步） | 各 Agent 保留私有 SOUL/MEMORY；把 `GOALS.md`、`DECISIONS.md`、`PROJECT_STATUS.md` 放到 `~/shared/`，在各自 AGENTS.md 里写明读取 | 隔离清晰、人可读、git 可管 | 需自己约定写入格式 |
| **B. 共享 Workspace** | 多个 Agent 指向同一 workspace，用 `[pm]` / `[coder]` 标记区分来源 | 零摩擦、上下文天然一致 | 人格易串、权限难分，仅适合紧密小团队 |
| **C. QMD 跨 Agent 检索** | `agents.*.memory.search.qmd.extraCollections` 添加其他 Agent 的会话集合 | 可读别人会话，不合并记录 | 需配 QMD；工作区外路径必须显式命名 |
| **D. Memory Wiki 分库** | `plugins.entries.memory-wiki.config.vault.scope: "agent"` | 编译知识按 Agent 隔离 | 插件依赖，配置更重 |

方案 A 的共享日志写法示例：

```markdown
# ~/shared/PROJECT_STATUS.md

## [pm] 2026-11-22 需求变更
- 用户注册新增手机号验证，优先级高
- 验收标准：错误手机号有明确提示

## [engineer] 2026-11-22 完成事项
- /src/api/register.py 手机号校验接口
- PR #128 已提交

## [qa] 2026-11-22 测试结果
- 手机号验证：通过
- 短信发送：阻塞，等待 SMTP 配置
```

还有第五种「共享黑板」：让 Agent 通过 Discord / Matrix / 飞书频道对话，人类实时可见、可随时插话纠正，不需要额外消息基础设施。

---

## 4. Skill：怎么给不同角色配不同能力

### 4.1 Skill 是什么

一个 Skill 是一个目录，核心是带 YAML frontmatter 的 `SKILL.md`：

```markdown
---
name: code-review
description: 对 PR 做结构化代码审查，输出阻塞项与建议项
metadata:
  {
    "openclaw":
      {
        "emoji": "🔍",
        "requires": { "bins": ["git"], "env": [] },
      },
  }
---

当用户要求审查代码时：
1. 用 `exec host=repo git diff` 获取变更
2. 按「正确性 / 安全 / 可维护性」三类输出
3. 阻塞项必须给出文件与行号
```

在正文里可以用 `{baseDir}` 引用 Skill 文件夹路径。OpenClaw 遵循 AgentSkills 规范。

### 4.2 加载优先级（同名时高优先级生效）

| 优先级 | 来源 | 路径 | 可见范围 |
| --- | --- | --- | --- |
| 1（最高） | 工作区 Skills | `<workspace>/skills` | 仅该 Agent |
| 2 | 项目 Agent Skills | `<workspace>/.agents/skills` | 仅该工作区 |
| 3 | 个人 Agent Skills | `~/.agents/skills` | 本机所有 Agent |
| 4 | 托管 Skills | `~/.openclaw/skills` | 本机所有 Agent |
| 5 | 内置 Skills | 随安装包 | 本机所有 Agent |
| 6（最低） | 额外目录 / 插件 | `skills.load.extraDirs` | 本机所有 Agent |

目录可分组嵌套（最多 6 层发现 `SKILL.md`），但**名字来自 frontmatter 的 **`name`**，不是文件夹名**。

### 4.3 每 Agent 允许列表：位置 ≠ 可见性

```json5
{
  agents: {
    defaults: {
      skills: ["github", "web-search"]     // 共享基线
    },
    list: [
      { id: "gm",       /* 继承 github + web-search */ },
      { id: "pm",       skills: ["prd-writer", "web-search"] },  // 完全替换默认
      { id: "engineer", skills: ["github", "code-review", "test-runner"] },
      { id: "qa",       skills: ["test-runner", "coverage-report"] },
      { id: "locked",   skills: [] }        // 无任何 Skill
    ]
  }
}
```

规则要点：

- 省略 `agents.*.skills` → 继承默认；
- `skills: []` → 该 Agent 无 Skill；
- 非空列表是**最终集合，不与默认合并**；
- allowlist 不是 shell 授权边界，真正限制要靠沙箱、`tools.allow/deny` 和按资源凭据。

### 4.4 安装与更新

```bash
openclaw skills install @owner/<slug>              # 装到当前工作区
openclaw skills install @owner/<slug> --global     # 装到 ~/.openclaw/skills（全员可见）
openclaw skills install git:owner/repo@ref
openclaw skills install ./path/to/skill --as my-tool
openclaw skills update --all
openclaw skills verify @owner/<slug>               # 校验信任边界
```

第三方 Skill 视为**不受信任代码**，安装前读内容；ClawHub 是社区市场，务必验证。Skill 快照在会话启动时生成，改动通常下一个新会话生效（`skills.load.watch: true` 可中途刷新）。

```mermaid
flowchart TD
    A["需要一个能力"] --> B{"只给某个角色用?"}
    B -->|"是"| C["放 <workspace>/skills<br/>或写进该 Agent allowlist"]
    B -->|"否"| D{"所有 Agent 都要用?"}
    D -->|"是"| E["放 ~/.openclaw/skills<br/>install --global"]
    D -->|"部分角色"| F["放共享目录 + 各 Agent allowlist 精确列出"]
    C --> G["用 sessions_history / 会话观察验证是否生效"]
    E --> G
    F --> G
```

---

## 5. 任务流转：整个系统的核心

### 5.1 两套通信机制对比

| 维度 | `sessions_spawn` | `sessions_send` |
| --- | --- | --- |
| 关系 | 父子层级（上下级派单） | 对等关系（同事协商） |
| 模式 | 单向委派，完成后结果通知父级 | 双向来回对话，可等待回复 |
| Session Key | `agent:<id>:subagent:<uuid>`，完成后归档 | 稳定 key（如 `agent:pm:main`），可持续存在 |
| 深度 | 受 `maxSpawnDepth` 限制 | 无深度限制 |
| 典型场景 | 「这事你去做」 | 「这个 Bug 我们一起看看」 |
| 持久化 | 默认 60 分钟归档 | 会话持续存在 |

### 5.2 单项派单：调用方式

```javascript
// 总经理派单给产品经理
const r = await sessions_spawn({
  task: "为用户积分商城写 PRD：含兑换流程、积分规则、异常处理；输出到 ~/shared/specs/points/PRD.md",
  agentId: "pm",
  label: "points-prd",
  taskName: "prd_points",
  mode: "run",              // 一次性运行；需线程绑定时用 "session" + thread:true
  context: "isolated",      // 干净上下文；依赖当前对话才用 "fork"
  cleanup: "keep",          // "delete" 会在通知后立即归档
  sandbox: "inherit"        // 或 "require" 强制沙箱
});
// 立即返回 { runId, childSessionKey, resolvedModel, resolvedProvider }

// 必须等结果时：结束本轮，让完成事件成为下一条消息
await sessions_yield();
```

`taskName` 是给模型用的稳定句柄（正则 `[a-z][a-z0-9_-]{0,63}`，不能叫 `last`/`all`），后续可用 `/subagents info <taskName>` 检查。

> 官方明确要求：**不要轮询** `/subagents list`、`sessions_list`、`sessions_history` 或 `sleep` 来等子任务；用 `sessions_yield`。完成后若已发过最终答复又收到事件，输出 `NO_REPLY`（不要重复说话）；子 Agent 若回复 `ANNOUNCE_SKIP` 则不发布通知。

### 5.3 双向协商：调用方式

```javascript
// 同步等待（60s）
sessions_send({
  sessionKey: "agent:engineer:main",
  message: "PRD 的积分过期规则有歧义，请按 12 个月实现并说明影响",
  timeoutSeconds: 60
});

// 异步 fire-and-forget
sessions_send({
  sessionKey: "agent:pm:main",
  message: "竞品分析开始，完成后通知我",
  timeoutSeconds: 0
});
```

- 目标可用 `sessionKey`、`label` 或 `agentId` 寻址，选的是**本地模型上下文**，不是外部目标。
- 接收方看到的消息被标记为 `[Inter-session message ... isUser=false]`，应视为工具路由数据，不是用户直接指令。
- 可加 `watch: true` 订阅目标的状态变更。
- 线程会话（`:thread:<id>`）不是合法目标，用父频道会话做 Agent 间协调。

### 5.4 完整研流水线时序图

```mermaid
sequenceDiagram
    participant U as 用户/飞书群
    participant GM as 总经理 GM
    participant PM as 产品经理 PM
    participant FE as 工程师 Engineer
    participant QA as 测试 QA
    participant FS as 共享文件系统

    U->>GM: 提需求「做积分商城」
    GM->>GM: 复述理解 + 定验收标准
    GM->>PM: sessions_spawn(task=写PRD, agentId=pm)
    PM->>FS: 写入 PRD.md
    PM-->>GM: 完成通知(Result/Status/统计)
    GM->>GM: sessions_history 抽查 PRD 证据

    GM->>FE: sessions_spawn(task=按PRD实现, agentId=engineer)
    FE->>PM: sessions_send 澄清积分过期规则
    PM-->>FE: 按 12 个月
    FE->>FS: 写代码 + 提交 PR
    FE-->>GM: 完成通知(文件路径/测试/风险)

    GM->>QA: sessions_spawn(task=端到端测试, agentId=qa)
    QA->>FS: 写测试报告
    QA-->>GM: 发现 2 个边界 Bug
    GM->>FE: sessions_send 退回修复
    FE-->>GM: 修复完成
    GM->>QA: sessions_send 复测
    QA-->>GM: 通过
    GM->>U: 汇总交付：PRD/代码/测试报告/遗留风险
```

### 5.5 嵌套编排：总经理 → 编排器 → 工作单元

当 `maxSpawnDepth: 2` 时，深度 1 的 Agent 可以再派深度 2 的孙 Agent——这就是「编排器模式」。

```json5
{
  agents: {
    defaults: {
      subagents: {
        maxSpawnDepth: 2,          // 默认 1；范围 1-5
        maxChildrenPerAgent: 5,    // 每个会话最多 5 个活跃子级
        maxConcurrent: 8,          // 全局并发通道
        runTimeoutSeconds: 900,    // 0 = 不超时
        announceTimeoutMs: 120000
      }
    }
  }
}
```

```mermaid
flowchart TD
    D0["深度 0<br/>agent:gm:main<br/>总经理 · 始终可派生"]
    D1["深度 1<br/>agent:pm:subagent:uuid<br/>编排器 · 可再派生"]
    D2["深度 2<br/>agent:pm:subagent:uuid:subagent:uuid<br/>叶级工作单元 · 永不能再派生"]

    D0 -->|"sessions_spawn"| D1
    D1 -->|"sessions_spawn"| D2
    D2 -->|"完成通知"| D1
    D1 -->|"综合后完成通知"| D0
    D0 -->|"交付"| U["用户"]

    NOTE["深度 1 编排器获得 sessions_spawn / subagents /<br/>sessions_list / sessions_history；叶级无会话工具"]
    NOTE -.-> D1
```

通知链规则：每一级只能看到**直接子级**的通知；孙级结果由编排器综合后再上报总经理。停止编排器会级联停止其所有孙级。

深度与工具策略：

| 深度 | 是否可派生 | 会话工具 |
| --- | --- | --- |
| 0 主 Agent | 始终可以 | 全部（受策略约束） |
| 1（`maxSpawnDepth >= 2`） | 可以 | `sessions_spawn`、`subagents`、`sessions_list`、`sessions_history` |
| 1（默认 `maxSpawnDepth == 1`） | 不可以 | 无会话工具（叶级） |
| 2 | 永远不可以 | 无会话工具 |

### 5.6 白名单：谁能给谁派活

```json5
{
  agents: {
    defaults: {
      subagents: {
        allowAgents: ["gm", "pm", "engineer", "qa"],  // 全局可派生目标
        requireAgentId: true
      }
    },
    list: [
      { id: "gm",       subagents: { allowAgents: ["pm", "engineer", "qa"] } },
      { id: "pm",       subagents: { allowAgents: ["gm"] } },
      { id: "engineer", subagents: { allowAgents: ["gm", "pm"] } }
    ]
  },
  tools: {
    agentToAgent: { enabled: true, allow: ["gm", "pm", "engineer", "qa"] }
  }
}
```

两层开关必须都打开：`subagents.allowAgents` 控制**派生目标**，`tools.agentToAgent.allow` 控制**对等会话通信**。默认都是关闭/仅自身。

### 5.7 ACP：把外部专业 AI 当外包专家

```javascript
// 调用 Claude Code 做复杂重构
sessions_spawn({
  task: "打开 /workspace/my-project 运行完整测试套件并总结失败项",
  runtime: "acp",
  agentId: "claude",
  thread: true,
  mode: "session"
});
```

ACP 适合「OpenClaw 擅长路由与调度，外部工具擅长专业编码」的场景。可把某频道永久绑定到 ACP Agent，消息自动路由过去。高级玩法是 **MCP + ACP 双协议**：外部 AI 通过 MCP 调用 OpenClaw 的发消息/定时能力，OpenClaw 通过 ACP 把编码任务委派出去。

### 5.8 任务状态的载体

会话会归档、上下文会压缩，所以**任务状态必须外置**：

| 载体 | 用途 |
| --- | --- |
| 共享 Markdown（`PROJECT_STATUS.md` / `DECISIONS.md`） | 人可读的进度与决策日志，最轻量 |
| **beads + Dolt** | 社区常用 issue 跟踪：`bd init`、`bd` 系列命令，适合研发型团队 |
| 定时任务 | 每日播报、周期性巡检，避免依赖「记住明天再做」 |
| 子 Agent 完成通知 | 只作为事件信号，不作为唯一状态源 |

社区教程里的初始化：

```bash
curl -fsSL https://raw.githubusercontent.com/steveyegge/beads/main/scripts/install.sh | bash
curl -L https://github.com/dolthub/dolt/releases/latest/download/install.sh | bash
cd ~/.openclaw/workspace && bd init
```

---

## 6. 安全：五层防护

```mermaid
flowchart LR
    L1["1 通信白名单<br/>agentToAgent.allow / subagents.allowAgents"] --> L2["2 工具权限矩阵<br/>allow / deny / requireConfirmation"]
    L2 --> L3["3 沙箱隔离<br/>sandbox.mode / scope"]
    L3 --> L4["4 派生限制<br/>maxSpawnDepth / maxConcurrent / maxChildrenPerAgent"]
    L4 --> L5["5 非交互式权限<br/>ACP permissionMode / nonInteractivePermissions"]
```

| 层 | 手段 | 示例 |
| --- | --- | --- |
| 通信白名单 | 显式列出可互通的 Agent | `allow: ["gm","pm","engineer"]` |
| 工具权限 | 每 Agent 独立 allow/deny/确认 | QA `deny: ["write","edit"]`；工程师 `requireConfirmation: ["exec"]` |
| 沙箱 | `mode: "all"` + `scope: "agent"` | 每个 Agent 一个容器，`docker.setupCommand` 一次性安装依赖 |
| 派生限制 | 深度/并发/子数上限 | 防止无限递归与资源耗尽 |
| 非交互式 | ACP 权限模式 | `permissionMode=approve-all`、`nonInteractivePermissions=deny` |

其他要点：API Key 放环境变量而不是配置文件；DM 用 `pairing` 或 `allowlist`；群组 `groupPolicy: "allowlist"`；工作区用**私有** git 仓库备份但绝不提交密钥。

---

## 7. 成本与模型分层

| 角色类型 | 推荐模型档位 | 理由 |
| --- | --- | --- |
| 协调者 / 架构师 | 最强推理（Opus 级） | 复杂决策、任务拆解、验收判断 |
| 编码 / 重构 | 平衡型（Sonnet 级） | 速度与质量平衡 |
| 测试 / 审查 | 轻量快速（Mini / Flash 级） | 高频、短任务、成本敏感 |
| 搜索 / 摘要 | 低成本大上下文 | 信息吞吐量大 |

子 Agent 可用 `sessions_spawn({ model })` 单次覆盖，也可用 `agents.defaults.subagents.model` / 按 Agent 设置默认。子 Agent 默认继承调用方模型，但各有独立上下文和 token 用量——**繁重任务一定记得给子 Agent 配便宜模型**。

---

## 8. 社区实战案例（可抄的作业）

| 来源 | 团队构成 | 亮点 |
| --- | --- | --- |
| 「一人公司 AI 开发天团」 | pm / po / ui / arch / dev / qa 六个角色 | 飞书群 @ 角色派活；每个 Agent 独立 SOUL.md + USER.md；agentToAgent 白名单联动 |
| OpenClaw Agent Team 完全指南 | pm / coder / tester | 模型分层、工具隔离、bindings 路由、Discord 跨机器协作、MCP+ACP 双协议 |
| Multi-Agent Team Setup Guide (Gist) | Wawa 中心枢纽 + milo / josh / marketing / dev / db / health / config | 单一 Telegram 入口；`autoRoutePatterns` 关键词自动路由；共享 GOALS/DECISIONS/PROJECT\_STATUS；beads 跟踪任务 |
| lidpeng/openclaw\_swarm | pm / researcher / coder / writer / designer / analyst / reviewer 等 10 角色 | 静态 Swarm；并行调研 + 串行审稿；SKILL.md 驱动安装；经验记录脚本；实测省 50-70% 成本 |
| openclaw-cookbook | Wally 经理 + Radar / Iris / Echo / Soul / Volt | manager-worker 模式；memory flush；brain dump 引导；反向提问与晨间简报 |

Swarm 的典型执行结构：

```text
技术调研报告：
├── researcher × 3（并行：Arxiv / GitHub / 网络文档）
├── writer × n（并行：整合撰写）
└── designer（串行：生成路线图）

市场分析 + 网页可视化：
├── researcher × 3（并行：客观数据 / 看多 / 看空）
├── writer → reviewer（串行：撰写 → 事实核查）
└── coder（串行：交互式网页）
```

---

## 9. 版本差异与踩坑清单

社区文章写于 2026 年 2–4 月，官方文档持续更新，以下字段以**当前官方文档**为准：

| 社区旧写法 | 当前官方文档 | 说明 |
| --- | --- | --- |
| `runtime: "native"` | `runtime: "subagent"`（默认） | ACP 用 `runtime: "acp"` |
| `maxSpawnDepth: 2` 默认值 | 默认 `1`，设为 `2` 才是编排器模式 | 官方范围 1–5 |
| `sessions_spawn.runTimeoutSeconds` 单次传参 | 由 `agents.defaults.subagents.runTimeoutSeconds` 统一设置 | 官方说明 `sessions_spawn` 不接受单次超时覆盖 |
| 会话存在 `~/.openclaw/agents/<id>/sessions` | 运行时行在 `.../agent/openclaw-agent.sqlite`；`sessions/` 是归档/旧版 | 迁移由 Gateway 启动或 `openclaw doctor --fix` 完成 |
| `agents.list` | 文档中也出现 `agents.entries.*` | 版本演进差异；schema 报错时跑 `openclaw doctor` 并对照当前文档 |
| `tools.requireConfirmation: ["exec"]` | 当前文档提供 `tools.elevated`（全局 + 每 Agent 双层门控）与审批机制 | `requireConfirmation` 来自社区文章，部署前请用当前文档核对等价配置 |

其他坑：

- **不要轮询等子任务**，用 `sessions_yield`；
- **不要复用 agentDir**，认证与会话会冲突；
- **工作区不是沙箱**，要真隔离必须开 `sandbox`；
- **共享 Skill 位置 ≠ 可见**，还要配 allowlist；
- **Skill 改动通常下一会话生效**，别在新一轮里反复怀疑配置没生效；
- **多用户必须设 **`dmScope`，否则所有人共享一个上下文；
- **第三方 Skill 当不可信代码**，安装前先 `openclaw skills verify`。

---

## 10. 参考资料

**官方文档（主要依据）**

- 文档中心：[https://docs.openclaw.ai/zh-CN/start/hubs](https://docs.openclaw.ai/zh-CN/start/hubs)
- 多智能体路由：[https://docs.openclaw.ai/zh-CN/concepts/multi-agent](https://docs.openclaw.ai/zh-CN/concepts/multi-agent)
- Agent 工作区：[https://docs.openclaw.ai/zh-CN/concepts/agent-workspace](https://docs.openclaw.ai/zh-CN/concepts/agent-workspace)
- 会话管理：[https://docs.openclaw.ai/zh-CN/concepts/session](https://docs.openclaw.ai/zh-CN/concepts/session)
- 会话工具：[https://docs.openclaw.ai/zh-CN/concepts/session-tool](https://docs.openclaw.ai/zh-CN/concepts/session-tool)
- 子智能体：[https://docs.openclaw.ai/zh-CN/tools/subagents](https://docs.openclaw.ai/zh-CN/tools/subagents)
- Skills：[https://docs.openclaw.ai/zh-CN/tools/skills](https://docs.openclaw.ai/zh-CN/tools/skills)
- 记忆概览：[https://docs.openclaw.ai/zh-CN/concepts/memory](https://docs.openclaw.ai/zh-CN/concepts/memory)
- GitHub 主仓库：[https://github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)

**社区文章与项目**

- **agency-agents（角色 MD 模板库，270+ 角色 / 16+ 部门，原生支持 **`--tool openclaw`**）**：[https://github.com/msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)
- OpenClaw Agent Team 完全指南（微信公众号，2026-04-01）
- 用 OpenClaw 搭建你的「一人公司 AI 开发天团」（发现AI，2026-04-13）：[https://www.faxai.cn/archives/1523](https://www.faxai.cn/archives/1523)
- OpenClaw Multi-Agent Team Setup Guide（Gist）：[https://gist.github.com/thanakijwanavit/59e77bd0a83c797bfaf491806811e4f8](https://gist.github.com/thanakijwanavit/59e77bd0a83c797bfaf491806811e4f8)
- OpenClaw Swarm（GitHub）：[https://github.com/lidpeng/openclaw_swarm](https://github.com/lidpeng/openclaw_swarm)
- OpenClaw Cookbook · Multi-Agent Setup：[https://github.com/geledek/openclaw-cookbook/blob/main/patterns/multi-agent-setup.md](https://github.com/geledek/openclaw-cookbook/blob/main/patterns/multi-agent-setup.md)
- ClawHub 技能市场：[https://clawhub.ai](https://clawhub.ai)

---

> 最后提醒：OpenClaw 迭代很快，本文所有配置字段建议部署前用 `openclaw doctor` 和当前官方文档核对一遍。先跑通「总经理 → 产品经理 → 工程师」三角色闭环，再加 QA、ACP 和 Swarm 并行，出问题更容易定位。

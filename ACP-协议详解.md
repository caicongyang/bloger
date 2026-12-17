# ACP-协议详解

# ACP 协议详解：Agent Client Protocol 是什么、怎么跑、和 A2A / MCP 到底什么关系

> **资料核对时间：2026 年 11 月 23 日**
> **本文的 ACP 特指 Zed 发起的 Agent Client Protocol（编辑器 ↔ 编码 Agent），不是 IBM 的 Agent Communication Protocol，也不是 OpenAI / Stripe 的 Agentic Commerce Protocol。**
> 规范基线：ACP **protocolVersion = 1**（当前稳定版）；仓库中已有 v2 草案文档与 `schema/v2`，但稳定线仍是 v1。

---

## 0. 一分钟速读

| 问题 | 答案 |
| --- | --- |
| 解决什么问题 | 让「任意编辑器」和「任意编码 Agent」不用为每一对组合写一次适配，把 **N × M** 个集成降成 **N + M** |
| 一句话定位 | **「AI 编码 Agent 时代的 LSP」**，标准化的是「人 / 编辑器如何驱动一个 Agent」这一段 |
| 谁发起 | Zed Industries，2025 年 8 月 27 日随 Gemini CLI 首个集成一起发布；Apache-2.0，社区治理于 `github.com/agentclientprotocol` |
| 线协议 | JSON-RPC 2.0，双向；方法（有响应）+ 通知（无响应） |
| 正式传输 | **只有 stdio**：编辑器把 Agent 拉起为子进程，UTF-8、换行分隔的单行 JSON；远程 HTTP / WebSocket 仍在 RFD 阶段 |
| 核心对象 | `initialize` → `session/new` → `session/prompt` ↔ `session/update` → `stopReason`；外加 `session/request_permission` 人在回路 |
| 和 A2A 的关系 | **不是竞品，是正交的两层**：ACP 管「用户 ↔ Agent」，A2A 管「Agent ↔ Agent」。同一条编码流水线可以同时用三个协议 |
| 最大优势 | 已有真实落地：Zed、JetBrains、VS Code 插件、Neovim、Emacs、Obsidian、Devin Desktop 等客户端，以及 50 款左右 Agent / 适配器 |
| 最大短板 | 场景被限定在编码助手；正式规范不含远程传输、身份体系、Agent 发现与审计；权限请求是「建议性」的，协议不提供沙箱 |

---

## 1. 先分清三个「ACP」

这是读任何 ACP 资料前必须做的一步。三个协议名字一样，解决的问题毫不相干，而且 2025 年前后的文章经常混用：

| 缩写全称 | 发起方 / 时间 | 连接对象 | 状态（2026-11） | 与 A2A 的关系 |
| --- | --- | --- | --- | --- |
| **Agent Client Protocol**（本文主角） | Zed Industries，2025-08 | 代码编辑器 / IDE ↔ 编码 Agent | **活跃**，稳定协议版本 1，v2 草案已公开 | 互补：不同层，可叠加 |
| **Agent Communication Protocol** | IBM Research / BeeAI，2025-03 | Agent ↔ Agent（REST-first，多模态 Message） | **已退场**：2025 年 8 月并入 A2A，仓库 8 月 27 日归档只读，BeeAI 迁到 A2A | 被 A2A 吸收，是同层替代关系 |
| **Agentic Commerce Protocol** | OpenAI + Stripe，2025-09-29 | 买家 Agent ↔ 商家结账 / 商品目录 | 活跃但方向调整，2026 年更偏商品发现与商户侧结账；Apache-2.0 | 基本无关，另有 AP2 管支付授权 |

> 判别口诀：看到 `session/prompt`、`session/update`、编辑器名 → Zed ACP；看到 `GET /agents`、`POST /runs`、BeeAI → IBM ACP；看到 checkout、cart、Shared Payment Token → 商务 ACP。
>
> 顺带一提：很多 2025 年上半年写的「MCP vs A2A vs ACP」对比文，里面的 ACP 是 IBM 那个，且把它当成活着的协议——这类内容需要按上面的时间线重新校准。

---

## 2. 为什么需要 ACP：从 N × M 到 N + M

2024—2025 年编码 Agent 爆发，但每个 Agent 都自带一套 UI：Claude Code 有自己的终端和扩展，Gemini CLI 有自己的交互，Goose、Cline、OpenHands 各来一套。编辑器想接？得为每个 Agent 写一份插件。反过来，Agent 想进更多编辑器？得实现每家的私有 API。

结果是一个典型的组合爆炸：

```
N 个编辑器 × M 个 Agent = N × M 套定制集成
有 ACP 之后：N + M 套实现（每侧只实现一次协议）
```

官方文档把痛点归纳为三条：**集成开销**（每对组合都要写胶水）、**兼容性受限**（Agent 只能在部分编辑器里用）、**开发者被锁定**（选了某个 Agent 就得接受它给定的界面）。

最贴切的类比是 **LSP（Language Server Protocol）**：在 LSP 之前，每个编辑器要自己实现一套语言分析；LSP 把「编辑器 ↔ 语言服务器」标准化后，一个语言服务器就能服务所有编辑器。ACP 想做的是同一件事，只不过对面从「不会自主行动的语言服务器」换成了「会调模型、会改文件、会跑命令的自主 Agent」。

差别也很关键：LSP 的 server 是被动应答的，ACP 的 Agent 会**主动发起**权限请求、文件读写、终端操作，还会流式吐出计划、思考、diff、子 Agent 会话。所以 ACP 比 LSP 多了会话状态、人在回路授权、以及一整套 UX 语义。

---

## 3. 协议栈定位：ACP 在哪一层

```mermaid
flowchart TB
    U["开发者 / 用户"]
    subgraph FRONT["用户侧界面"]
        ED["编辑器 / IDE<br/>Zed · JetBrains · VS Code · Neovim · Emacs"]
        WEB["Web / App 前端"]
    end
    subgraph CORE["Agent 与能力侧"]
        AG["编码 Agent<br/>Claude Code · Codex · Gemini CLI · Goose"]
        RA["远端 / 外部 Agent<br/>跨团队 · 跨厂商"]
        TOOLS["工具与数据源<br/>DB · Git · 浏览器 · CI · API"]
    end
    LS["语言服务器<br/>（LSP，仅作参照）"]

    U --> ED
    U --> WEB
    ED -->|"ACP：请求、会话、流式更新"| AG
    AG -->|"ACP：反向调用权限 / fs / terminal"| ED
    WEB -->|"AG-UI：事件流"| AG
    AG -->|"A2A：任务委派、Agent Card"| RA
    AG -->|"MCP：工具 / 资源 / 提示"| TOOLS
    ED -.->|"LSP：补全、跳转、诊断"| LS
```

一句话记住四个方位：

- **ACP 在前**：用户从编辑器里驱动 Agent；
- **MCP 在后**：Agent 伸手拿工具和数据；
- **A2A 在侧**：Agent 把任务交给自己管不到的另一个 Agent；
- **AG-UI 在另一个前**：如果界面不是 IDE 而是网页 / App，用事件流协议。

它们连「竞争」都算不上，因为连接的根本不是同一对角色。一个典型会话可以同时跑三种：

```
Editor --ACP--> Coding Agent --MCP--> 数据库 / Git / 浏览器
                     |
                     +--A2A--> 供应商的采购 Agent / 安全审计 Agent
```

---

## 4. 核心概念

| 概念 | 含义 |
| --- | --- |
| **Client** | 通常是代码编辑器 / IDE，也可以是任何与用户交互的 UI。负责启动连接、渲染输出、管理环境与资源访问、把权限决策交给用户 |
| **Agent** | 用生成式 AI 自主修改代码的程序，通常作为 Client 的子进程运行。负责调 LLM、执行工具、汇报进度 |
| **连接 / Connection** | 一条双向 JSON-RPC 通道。Client 发起，之后**双方都能发请求**（这是 ACP 与典型 C/S 协议的重要差别） |
| **Session** | 一段独立对话上下文，有 `sessionId`、历史与状态。一个 Agent 可同时承载多个 session |
| **Prompt Turn** | 从用户发一条消息，到 Agent 完成本轮响应（中间可能多轮 LLM 调用 + 多次工具执行）的完整回合 |
| **Capabilities** | 在 `initialize` 时双方互相声明的可选能力；**未声明即视为不支持**。新增能力不算破坏性变更，所以 v1 能持续长出新特性 |
| **ContentBlock** | 消息内容单元。基线必须支持 `text` 与 `resource_link`，可选 `image`、`audio`、`resource`。用户可读文本默认 Markdown |
| **ToolCall** | 模型请求的一次工具动作。有 `kind`（read / edit / delete / move / search / execute / think / fetch / switch\_mode / other）、`status`、内容（文本、**diff**、terminal、子会话引用）和 `locations` |
| **StopReason** | 回合结束原因：`end_turn` / `max_tokens` / `max_turn_requests` / `refusal` / `cancelled` |

### 4.1 双方的方法清单（v1）

**Agent 侧（Client 调用）**

| 类型 | 方法 | 说明 |
| --- | --- | --- |
| 基线 | `initialize` | 协商协议版本 + 能力 |
| 基线 | `authenticate` | 按 Agent 声明的 `authMethods` 完成认证 |
| 基线 | `session/new` | 新建会话 |
| 基线 | `session/prompt` | 发送用户消息 |
| 可选 | `session/load` | 载入历史（需 `loadSession`），Agent 回放全部历史 |
| 可选 | `session/resume` `session/list` `session/close` `session/delete` | 会话恢复 / 列表 / 关闭 / 删除（按 capability） |
| 可选 | `session/set_mode` `session/set_config_option` | 切换模式、修改会话配置 |
| 通知 | `session/cancel` | 中断当前回合，**无响应** |

**Client 侧（Agent 反向调用）**

| 类型 | 方法 | 说明 |
| --- | --- | --- |
| 基线 | `session/request_permission` | 请求用户授权工具 / 命令 |
| 可选 | `fs/read_text_file` `fs/write_text_file` | 让编辑器代执行文件读写（需 `fs.*` capability） |
| 可选 | `terminal/create` `terminal/output` `terminal/wait_for_exit` `terminal/kill` `terminal/release` | 让编辑器代管终端（需 `terminal` capability） |
| 可选 | `elicitation/create` | 向用户要结构化输入（表单 / URL 模式） |
| 通知 | `session/update` | **流式输出主通道** |

`session/update` 的 `sessionUpdate` 字段在 v1 中约 19 种变体：`user_message_chunk`、`agent_message_chunk`、`agent_thought_chunk`、`plan` / `plan_update` / `plan_removed`、`tool_call` / `tool_call_update`、`available_commands_update`、`current_mode_update`、`config_option_update`、`session_info_update`、`usage_update`、`notice`、`compaction_update` / `compaction_summary_chunk`、`subagent_update` / `session_message` / `session_message_chunk`。这也是 ACP 相比「一个 HTTP 流式响应」真正值钱的地方：它把编码 Agent 的**全部 UI 语义**标准化了。

---

## 5. 通信模型与传输层

### 5.1 JSON-RPC 2.0，双向，无批量

- 消息分两类：**方法**（request/response，成功带 `result`，失败带 `error`）、**通知**（单向，永远不回响应）。
- 规范中的 MUST / SHOULD 按 RFC 2119 / RFC 8174 解释。
- 属性名用 `camelCase`，判别字段的字符串值用 `snake_case`，JSON-RPC 信封沿用标准字段。
- **所有文件路径必须是绝对路径**，行号从 1 开始。
- 扩展方式：`_meta` 携带自定义数据、`_` 前缀的自定义方法、`initialize` 时声明自定义能力。

### 5.2 v1 唯一正式传输：stdio

```
编辑器 spawn Agent 子进程
Agent 从 stdin 读 JSON-RPC，向 stdout 写 JSON-RPC
```

硬约束（都会在联调时踩到）：

1. 消息必须 UTF-8 编码，用 `\n` 分隔，**单条消息内不得有换行**；
2. `stdout` 只能出现合法 ACP 消息，日志走 `stderr`（Client 可捕获 / 转发 / 忽略）；
3. `stdin` 同理，Client 不得写入非 ACP 内容；
4. 一条连接可以承载多个 session；
5. 协议允许自定义传输，但必须保持 JSON-RPC 消息格式与生命周期语义。

**为什么是 stdio 而不是 HTTP？** 本地优先带来三个直接好处：无需端口 / 证书 / 服务发现；Agent 天然继承用户机器的工作环境与凭据；进程边界由操作系统提供，Zed 也据此强调「第三方 Agent 场景下代码不经过我们的服务器」。代价见第 10 章。

**远程传输现状**：官方 `Transports` 页明确写着「目前只定义 stdio 一种传输」，基于 Streamable HTTP 的远程传输正在 RFD（`streamable-http-websocket-transport`）中制定；介绍页也说对云端 / 远程 Agent 的完整支持是 work in progress。所以「ACP 支持 HTTP / WebSocket」这句话在 2026 年底仍应表述为**设计目标与提案，而非稳定规范**。

### 5.3 版本与能力协商

`protocolVersion` 是**单个整数，代表 MAJOR 版本**，只有破坏性变更才递增。Client 在 `initialize` 里报自己支持的最高版本；Agent 支持就回相同版本，否则回自己支持的最高版本；Client 若不认这个版本，应关闭连接并告知用户。

新特性不靠升版本，靠 capability 开关。省略 = 不支持，双方必须能处理对面任意能力组合。这就是 v1 在 2026 年还能不断长出 subagents、compaction、notices、plan operations 的原因，也埋下了「实现碎片化」的隐患（见优缺点）。

---

## 6. 完整流程（Mermaid 图解）

### 6.1 总体三阶段

```mermaid
flowchart LR
    P1["① 初始化<br/>initialize / authenticate"] --> P2["② 会话建立<br/>session/new 或 session/load"]
    P2 --> P3["③ Prompt Turn<br/>session/prompt ↔ session/update"]
    P3 -->|"stopReason"| P3
    P3 -.->|"session/cancel"| P3
    P1 -.->|"版本不兼容则断开"| X["关闭连接"]
```

### 6.2 阶段一：握手与会话建立

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant C as 编辑器 Client
    participant A as Agent 子进程
    participant M as MCP Server

    U->>C: 选择并启动某个 Agent
    C->>A: spawn 子进程，建立 stdio 双向管道
    C->>A: initialize { protocolVersion: 1, clientCapabilities, clientInfo }
    A-->>C: result { protocolVersion, agentCapabilities, agentInfo, authMethods }
    alt 协议版本不兼容
        C->>A: 关闭连接并提示用户
    else Agent 要求认证
        C->>A: authenticate（或 terminal 认证流程）
        A-->>C: 认证结果
    end
    C->>A: session/new { cwd, mcpServers }
    A->>M: 按配置连接 MCP servers（stdio / HTTP）
    M-->>A: 工具与资源清单
    A-->>C: result { sessionId }
    Note over C,A: 此后进入 Prompt Turn 循环
```

`initialize` 请求 / 响应示例（官方规范原文结构）：

```json
// Client → Agent
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "protocolVersion": 1,
    "clientCapabilities": {
      "fs": { "readTextFile": true, "writeTextFile": true },
      "terminal": true
    },
    "clientInfo": { "name": "my-client", "title": "My Client", "version": "1.0.0" }
  }
}
// Agent → Client
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "loadSession": true,
      "promptCapabilities": { "image": true, "audio": true, "embeddedContext": true },
      "mcpCapabilities": { "http": true, "sse": true }
    },
    "agentInfo": { "name": "my-agent", "version": "1.0.0" },
    "authMethods": []
  }
}
```

`session/new` 示例——注意 `cwd` 必须是绝对路径，`mcpServers` 由**编辑器注入**：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/new",
  "params": {
    "cwd": "/home/user/project",
    "mcpServers": [
      { "name": "filesystem", "command": "/path/to/mcp-server", "args": ["--stdio"], "env": [] }
    ]
  }
}
// 响应：{ "jsonrpc": "2.0", "id": 1, "result": { "sessionId": "sess_abc123def456" } }
```

Agent **必须**支持 stdio 型 MCP server；HTTP、SSE 是可选能力（SSE 已被 MCP 规范弃用，新实现应优先 HTTP）。`session/load` 会把历史以 `session/update` 通知**完整回放**后才返回；`session/resume` 则只恢复上下文、不回放。

### 6.3 阶段二：Prompt Turn 主循环

```mermaid
flowchart TD
    S["Client: session/prompt<br/>prompt = ContentBlock 数组"] --> P["Agent 调用 LLM"]
    P --> N["Agent: session/update<br/>计划 · 文本块 · 思考块 · tool_call"]
    N --> Q{"是否还有待执行的<br/>tool call ?"}
    Q -->|"否"| R["Agent 返回 session/prompt<br/>result.stopReason"]
    Q -->|"是"| T{"该操作需要授权 ?"}
    T -->|"是"| PR["Agent: session/request_permission<br/>Client 向用户展示完整命令与路径"]
    PR --> OK{"用户批准 ?"}
    OK -->|"否"| SKIP["拒绝 / 跳过该操作"]
    OK -->|"是"| EXEC
    T -->|"否"| EXEC["执行工具<br/>可反向调用 fs/* 与 terminal/*"]
    SKIP --> REP
    EXEC --> REP["Agent: session/update<br/>tool_call_update: in_progress → completed / failed"]
    REP -->|"把工具结果交回 LLM，循环"| P
    R --> E["本回合结束，等待下一条 prompt"]
```

这是 ACP 与「普通聊天流式 API」最本质的区别：**回合不因一次模型响应而结束**，模型 → 工具 → 模型可以反复多轮，直到模型不再请求工具，Agent 才用 `stopReason` 关闭这一回合。期间所有中间状态都用通知推给编辑器渲染。

一条 `session/update` 长这样：

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_abc123def456",
    "update": {
      "sessionUpdate": "agent_message_chunk",
      "messageId": "msg_agent_c42b9",
      "content": { "type": "text", "text": "我先看一下这段代码的异常处理……" }
    }
  }
}
```

工具调用可以携带 `diff` 内容，让编辑器直接内联展示改动：

```json
{
  "sessionUpdate": "tool_call_update",
  "toolCallId": "call_001",
  "status": "completed",
  "content": [
    {
      "type": "diff",
      "path": "/home/user/project/src/config.json",
      "oldText": "{\"debug\": false}",
      "newText": "{\"debug\": true}"
    }
  ]
}
```

结束响应：

```json
{ "jsonrpc": "2.0", "id": 2, "result": { "stopReason": "end_turn" } }
```

### 6.4 人在回路：权限请求与取消

```mermaid
sequenceDiagram
    autonumber
    participant C as 编辑器 Client
    participant A as Agent
    participant U as 用户

    C->>A: session/prompt（发起回合）
    A->>C: session/update: tool_call { kind: execute, status: pending }
    A->>C: session/request_permission { options: [allow_once, allow_always, reject_once, reject_always] }
    C->>U: 展示完整命令、路径与影响范围
    alt 用户批准
        U-->>C: 选择 Allow once
        C-->>A: outcome = selected, optionId = allow-once
        A->>C: tool_call_update { status: in_progress }
        A->>C: tool_call_update { status: completed, content: diff / terminal }
    else 用户拒绝
        U-->>C: 选择 Reject
        C-->>A: outcome = selected, optionId = reject-once
        A->>C: tool_call_update { status: failed }
    else 用户取消整个回合
        U-->>C: 点击取消 / Ctrl+C
        C->>A: session/cancel（通知，无响应）
        C-->>A: 所有挂起权限请求一律返回 outcome = cancelled
        A-->>C: session/prompt 响应 stopReason = cancelled
    end
```

几个容易忽略的规则：

- 权限选项的 `kind` 只是 **UI 提示**，`allow_always` 的记忆与作用域由 **Agent** 自己存储和解释，选项 `name` 必须写清范围；
- Client 可以按用户设置自动批准 / 拒绝，但不应只依赖 `title` 或选项名做自动批准；
- 取消时，Client **必须**把所有挂起的权限请求回成 `cancelled`；Agent 必须捕获底层 SDK 抛出的中断异常，把它翻译成 `cancelled` 这个 stopReason，而不是一个吓人的错误弹窗；
- Agent 只应执行「被批准的那一个操作」，命令或目标变了要重新请求。

### 6.5 工具调用状态机

```mermaid
stateDiagram-v2
    [*] --> Pending : 模型请求工具调用 / 等待授权
    Pending --> InProgress : 获得授权并开始执行
    Pending --> Failed : 用户拒绝或参数无效
    InProgress --> Completed : 执行成功
    InProgress --> Failed : 执行报错或被取消
    InProgress --> Pending : 命令或目标变化，需重新授权
    Completed --> [*]
    Failed --> [*]
```

> `locations` 只是展示元数据，**不授予文件访问权**；Client 不应自动打开会话 root set 之外的位置。

### 6.6 MCP 是怎样被「接进来」的

```mermaid
flowchart LR
    ED["编辑器 Client"] -->|"① session/new 附带 mcpServers 配置"| AG["编码 Agent"]
    ED -->|"② ACP 反向调用：权限 / fs / terminal"| AG
    ED -->|"③ 客户端自己也可作为 MCP server 暴露工具"| AG
    AG -->|"④ MCP over stdio"| M1["本地 MCP Server<br/>文件系统 · Git"]
    AG -->|"⑤ MCP over HTTP"| M2["远端 MCP Server<br/>数据库 · SaaS · API"]
    AG -->|"⑥ ACP session/update"| ED
```

两条关键事实：**MCP 连接信息由编辑器在 **`session/new`** 时注入**，Agent 主动连；编辑器也可以把自己实现成一个 MCP server，从而把「编辑器内的能力」（打开 diff、读取选区）反向交给模型。所以 ACP 与 MCP 是上下游叠加，不是二选一。

⚠️ 安全性上，`mcpServers` 里的 `command` / `args` / `env` / `headers` 等同于**凭据 + 任意进程启动能力**。官方要求：Agent 不得用 shell 拼命令、不得把 env / headers 的值写进日志、会话更新、错误信息或模型上下文；Client 不应在用户明确批准之前，把工作区文件或 Agent 输出里的 stdio server 配置直接发出去。

---

## 7. 安全与信任模型（这一节别跳过）

ACP 官方 `Security Considerations` 页写得相当直白，核心是四条：

1. **ACP 不做沙箱**。Agent 拥有其进程被赋予的全部权限，协议本身不隔离它。
2. **权限请求是建议性（advisory）的**。Agent 自己执行操作、自己负责遵守用户决定；只有 `fs/*` 和 `terminal/*` 是由 Client 代为执行的。恶意 Agent 二进制、OS 级沙箱、提示注入检测都在协议范围之外。
3. **一切 Agent 产出的字符串都是不可信输入**：消息、思考、计划、工具标题、diff、命令、通知、回放历史。Client 渲染 Markdown 时应禁用 / 清洗原始 HTML，不自动执行图渲染器，不自动打开链接，不自动加载 Agent 给的远程 URI，并中和终端控制序列、双向 / 零宽字符。
4. `clientInfo`** / **`agentInfo`** 是自报的**，不能用于安全决策；Client 应从自己的启动配置来识别 Agent。

由此推出的落地红线：

- 别把 ACP 当成权限边界，真正的边界是 OS 沙箱 / 容器 / 工作区 root set（`cwd` + `additionalDirectories`）；
- 中间代理（proxy / 网关）能读写并篡改全部消息，只接用户信任的中间人；多用户 Agent 必须按用户隔离 `session/list`、会话恢复、权限请求；
- `systemPrompt` 权重高于用户回合，Client 只应发送可信内容；
- 残留风险官方也承认：用户可能批准有害操作、提示注入可能操纵已获授权的动作、Agent 可能根本不询问就直接执行。

---

## 8. 版本、治理与生态

| 时间 | 事件 |
| --- | --- |
| 2025-08-27 | Zed 发布 ACP，首个外部集成是 Google Gemini CLI |
| 2025-09 / 10 | Claude Code 进入 Zed；JetBrains 与 Zed 宣布合作共建，把 ACP 带到 JetBrains IDE；Codex 上线 |
| 2026-01 | ACP Registry 上线（Agent 目录 / 一键安装）；GitHub Copilot CLI 的 ACP 支持进入公开预览 |
| 2026 年内 | 官方 SDK 覆盖 Rust、TypeScript、Python、Java、Kotlin；提供 Test Compatibility Kit（TCK）与版本化 JSON Schema 产物 |
| 2026 年 11 月现状 | 稳定协议版本 **1**；文档站同时提供 **v1 (Latest)** 与 **v2 (Draft)**，仓库含 `schema/v1`、`schema/v2` 与迁移指南；远程传输 RFD 仍在推进 |

治理：Apache-2.0，**不需要 CLA**（贡献即按 Apache-2.0 授权），通过 RFD（Request for Dialog）流程、工作组、OpenAPI / JSON Schema 产物开放演进；社区站点把 Zed Industries 与 JetBrains 并列，已不是单一厂商项目。

生态（官方目录，仍在增长）：

- **Agent 侧**约 50 个条目：Gemini CLI、Codex CLI、Claude Agent（经 Zed 适配器）、Cursor、GitHub Copilot（preview）、Goose、Cline、OpenCode、OpenHands、Kiro CLI、Qwen Code、Kimi CLI、Junie、Factory Droid、Docker cagent、Mistral Vibe 等，很多通过 `*-acp` 适配器接入。
- **Client 侧**：Zed、JetBrains IDE、VS Code 系列扩展、Visual Studio、Neovim（多个插件）、Emacs、Obsidian、Sublime Text、Qt Creator、Pulsar、Unity、Devin Desktop，以及大量 CLI / TUI / 桌面 / Web 客户端（Toad、ACP UI、AionUi、DeepChat、Intelligent Terminal 等）。

> 一个有意思的扩散：协议虽然叫「code editor ↔ coding agent」，但 Client 目录里已经出现 Obsidian、Zotero、LaTeX 编辑器、Unity、会议笔记应用，甚至用 ACP 让 Agent 读论文 / 改二进制。这说明它可能正在长成更通用的「本地 Agent 宿主协议」——不过规范文本目前仍明确以编码场景为写作前提。

---

## 9. 优缺点

### 9.1 优点

| # | 优点 | 为什么重要 |
| --- | --- | --- |
| 1 | **真正消除了 N × M 集成** | Agent 实现一次即可进入所有兼容编辑器，编辑器实现一次即可接入整个 Agent 生态；用户不再因选 Agent 而被绑定界面 |
| 2 | **交互语义被完整标准化** | 不只是传文本：计划、思考流、工具调用、diff、终端、斜杠命令、模式切换、上下文压缩、子 Agent、用量与成本、通知，共约 19 类 `session/update`。这是自研「SSE + 自定义 JSON」最难补齐的部分 |
| 3 | **双向 + 人在回路是一等公民** | Agent 能主动请求授权、读写文件、开终端；`allow_always` / `reject_always`、取消时强制 `cancelled` 等细节都进了规范 |
| 4 | **本地优先、隐私友好、部署极简** | stdio 子进程无需端口、证书、服务发现；代码不必经过编辑器厂商的服务器 |
| 5 | **与 MCP 天然叠合** | 复用 MCP 的 JSON 表示，由 Client 在 `session/new` 注入 MCP 配置，Agent 直连工具；编辑器自身也能当 MCP server |
| 6 | **能力协商让 v1 可持续演进** | 新特性以 capability 增量引入，不用升 MAJOR 版本；自定义扩展有 `_meta` / `_` 前缀的正规通道 |
| 7 | **不是 PPT 标准** | 多语言 SDK、TCK、Registry、多家主流编辑器与几十款 Agent 的实际接入，落地程度在新协议里属于第一梯队 |

### 9.2 缺点与风险

| # | 缺点 | 具体表现 / 影响 |
| --- | --- | --- |
| 1 | **正式传输只有 stdio** | 云端 Agent、共享 Agent 集群、Web IDE、远程开发、移动端都缺乏稳定规范；远程 HTTP / WebSocket 仍是 RFD 提案，「支持远程」目前主要靠各家自定义传输，互操作性打折 |
| 2 | **权限不是强制边界** | 协议不做沙箱，权限请求只是建议，靠 Agent 自觉；`agentInfo` 自报、中间人可篡改，安全责任大量落在 Client 实现上 |
| 3 | **能力组合导致实现碎片化** | 大量 capability 可选、很多更新类型带前置 capability，不同 Client 支持度不一。「兼容 ACP」不等于「体验一致」，TCK 只能覆盖基线 |
| 4 | **场景窄** | 规范以编码 Agent 为前提，没有 Agent 发现、身份、跨组织信任、任务市场、结算、审计等企业级要素；拿它做通用多智能体系统会很快撞墙 |
| 5 | **无内建认证与身份体系** | `authMethods` 只是让 Client 走 Agent 声明的认证流程，安全强度由各家自己定；A2A 有 Agent Card 签名与卡内声明的认证方案 |
| 6 | **v1 / v2 并存带来迁移成本** | v2 草案重构了 prompt 生命周期（`session/prompt` 先返回、再推更新、以 idle `state_update` + stop reason 收尾）、`session/resume`、幂等重试分类、`$/cancel_request` 等。今天按 v1 写的实现，未来要再做一次迁移 |
| 7 | **stdio 的工程约束偏硬** | 单行 JSON、stdout 禁止任何非协议输出、不支持批量、stderr 只能做日志；调试体验和日志埋点都要额外设计（v2 明确禁止 batch） |
| 8 | **缩写冲突严重** | 三个互不相干的 ACP 共存，IBM ACP 又曾被大量文章写成「A2A 的竞品」，检索、选型、写文档都极易搞错 |
| 9 | **表达力仍有边界** | 用户可读文本默认 Markdown，富交互（自定义组件、生成式 UI）不是协议内能力；需要更丰富前端时，通常得叠加 AG-UI 或自研扩展 |

### 9.3 一句话判断

> 当你的问题是「**怎么让用户在他自己的编辑器里安全地驱动一个会改代码的 Agent**」，ACP 是目前最合适、也最有落地基础的答案。
> 当你的问题是「**怎么让两个属于不同组织的 Agent 互相发现并委派长任务**」，ACP 根本不在这个层，答案是 A2A。

---

## 10. 与 A2A、MCP 等协议的横向对比

### 10.1 总表

| 维度 | **ACP（Zed）** | **A2A** | **MCP** | **LSP** | **AG-UI** | **ANP** |
| --- | --- | --- | --- | --- | --- | --- |
| 全称 | Agent Client Protocol | Agent2Agent | Model Context Protocol | Language Server Protocol | Agent-User Interaction Protocol | Agent Network Protocol |
| 连接对象 | 编辑器 / 客户端 ↔ 编码 Agent | Agent ↔ Agent（跨厂商、不透明） | AI 应用 ↔ 工具 / 数据 / 提示 | 编辑器 ↔ 语言服务器 | Agent ↔ 前端 / App | 开放网络中的 Agent ↔ Agent |
| 回答的问题 | 用户怎么驱动 Agent | Agent 和谁协作 | Agent 能用什么 | 编辑器怎么获得语言智能 | 前端怎么渲染 Agent 事件 | 陌生 Agent 怎么建立身份与信任 |
| 发起 / 治理 | Zed（2025-08）→ 社区，Apache-2.0，RFD | Google（2025-04）→ Linux Foundation → AAIF（2026-08-17） | Anthropic（2024-11）→ AAIF（2025-12-09） | Microsoft（2016 起） | CopilotKit，MIT | 开源社区 |
| 稳定版本 | protocolVersion **1**；v2 草案 | **v1.0.0（2026-03-12）** | spec **2026-07-28** | 3.17（长期稳定） | **1.0（2026-09 冻结）** | 早期，无统一稳定版本 |
| 线协议 / 传输 | JSON-RPC 2.0 / **stdio**（远程 RFD 中） | JSON-RPC 2.0、gRPC、HTTP+JSON 绑定；SSE 流式、push 通知 | JSON-RPC 2.0 / stdio、Streamable HTTP | JSON-RPC / stdio 等 | 双向事件流（HTTP / SSE），1.0 以 JSON Schema 冻结事件类型 | HTTP + W3C DID |
| 核心抽象 | Session、Prompt Turn、ContentBlock、ToolCall、Permission | Agent Card、Task、Message、Part、Artifact、Extension | Tools / Resources / Prompts（+ Elicitation） | Document、Position、Diagnostic、Completion | RUN / TEXT\_MESSAGE / TOOL\_CALL / STATE 等事件 | DID、元协议协商、语义层 |
| 发现机制 | 无协议内发现；靠 Client 启动配置 + **ACP Registry**（外部服务）+ `initialize` 能力协商 | `/.well-known/agent-card.json` Agent Card，含 skills / endpoint / 认证，支持签名 | `server/discover` + `*/list`；官方 MCP Registry | Client 配置 | 无需发现，端点即事件源 | DID 文档 |
| 状态模型 | **有长会话**：sessionId、历史回放 / 恢复、多 session 复用连接 | 有长任务：Task 状态机、流式更新、异步回调 | 2026-07-28 起核心**无状态**（显式句柄表达状态） | 文档同步状态 | run 内事件序列 | — |
| 人在回路 | **一等公民**：`session/request_permission` | 通过任务状态 / 输入协商，非协议主特性 | `elicitation/create` | 无 | 有 human-in-the-loop interrupts | — |
| 不透明性 | Agent 对用户**高度可见**（流式思考、工具、diff） | Agent 对彼此**刻意不透明**（不暴露内部记忆 / 工具） | 工具对被调方可见 | — | 事件对前端可见 | 强调去中心化身份 |
| 典型场景 | Zed 里跑 Claude Code / Codex，编辑器展示 diff 与审批弹窗 | 采购 Agent 委托供应商的物流 Agent | Agent 查数据库、读 GitHub、调内部 API | VS Code 里的跳转定义 / 补全 | React 应用实时渲染 Agent 进度 | 跨组织「Agent 互联网」实验 |
| 与 ACP 的关系 | — | **互补，可叠加**（Agent 侧向委派） | **互补，必叠加**（Agent 后向取工具） | 精神前身 / 类比 | 可替代「前端侧」的交互层 | 不同层，几乎不冲突 |

### 10.2 最容易搞混的三组

**① ACP vs A2A：不是「谁取代谁」，而是「谁连谁」**

|   | ACP | A2A |
| --- | --- | --- |
| 对面是谁 | 一个**人正在用的编辑器 / 客户端** | 一个**独立、有自主决策的 Agent** |
| 谁掌握节奏 | 用户发 prompt，Agent 在本回合内循环执行 | 调用方委派 Task，被调方自己决定怎么完成 |
| 能看到什么 | 全过程可见：思考、计划、工具、diff、成本 | 只看 Agent Card 上声明的 skills 和返回的 artifact |
| 信任前提 | 本地可信 Agent + 用户逐项授权 | 跨组织边界，靠 Card 声明的认证方案 / 签名 |
| 长任务 | 一个 Prompt Turn，用户可随时 `session/cancel` | Task 可跑数小时，用 SSE 或 push 回调 |

顺带把历史账结清：**IBM 的 ACP 才是 A2A 的同层竞品**，2025-08 已并入 A2A、仓库归档；2026 年再写「ACP vs A2A」时，如果指的是 IBM 那个，结论只能是「别再实现它，迁移到 A2A」。而 Zed ACP 与 A2A 从未构成竞争。

**② ACP vs MCP：同一条流水线的两端**

```
用户 → [ACP] → 编码 Agent → [MCP] → 工具 / 数据
```

两者都用 JSON-RPC 2.0、都可能走 stdio，所以最容易被误当成同类。但 MCP 的 server 是**被调用的能力**，ACP 的 Agent 是**会主动行动、会向用户要权限的主体**。ACP 明确复用 MCP 的 JSON 表示，并在 `session/new` 里把 MCP server 配置交给 Agent。注意 2026-07-28 之后的 MCP 核心已改为无状态、`initialize` 握手被 `server/discover` 取代；而 ACP 的 `initialize` + 长会话模型依然健在——这正是「不同层各自演进」的实证。

**③ ACP vs AG-UI：两个「前端协议」，边界在哪**

AG-UI 标准化的是**任意用户侧应用**（Web / App / Slack / 终端）与 Agent 之间的双向事件流；ACP 标准化的是**代码编辑器**这个特殊客户端，并且额外包含文件 / 终端代理执行、权限、diff、工作区 root set 等 IDE 特有语义。简单说：做通用 Agent Web 前端看 AG-UI，做 IDE 集成看 ACP；两者在「流式事件」的设计思路上是近亲。

### 10.3 选型决策图

```mermaid
flowchart TD
    Start["要标准化的是哪一段连接 ?"] --> Q{"连接的对端是什么 ?"}
    Q -->|"工具 / 数据库 / API / 文件"| M["MCP"]
    Q -->|"另一个独立 Agent，跨团队或跨厂商"| A2["A2A"]
    Q -->|"代码编辑器 / IDE ↔ 编码 Agent"| AC["ACP（Zed）"]
    Q -->|"Web / App / 聊天前端"| GU["AG-UI"]
    Q -->|"开放互联网上的去中心化身份与发现"| AN["ANP"]
    Q -->|"代理购物 / 支付授权"| PAY["商务 ACP / UCP + AP2"]
    AC --> TIP["通常与 MCP 一起用；<br/>需要跨厂商委派时再叠加 A2A"]
    A2 --> TIP2["通常与 MCP 一起用；<br/>与 ACP 不冲突"]
```

### 10.4 组合示例：一条会话里三个协议

```mermaid
sequenceDiagram
    autonumber
    participant U as 开发者
    participant ED as Zed / JetBrains（Client）
    participant AG as 编码 Agent
    participant MCP as MCP Server（DB / Git）
    participant EXT as 外部审计 Agent

    U->>ED: 重构这个模块，并做一次安全审查
    ED->>AG: ACP session/prompt
    AG->>ED: ACP session/update：plan + 工具调用 + diff
    AG->>MCP: MCP tools/call：读 schema / 跑测试
    MCP-->>AG: 工具结果
    AG->>ED: ACP session/request_permission：是否执行迁移命令
    ED->>U: 弹窗展示完整命令
    U-->>ED: 批准
    ED-->>AG: outcome = selected
    AG->>EXT: A2A：委派安全审查 Task（读 Agent Card 发现能力）
    EXT-->>AG: A2A：Artifact / 审查结论
    AG->>ED: ACP session/update：合并结论与最终 diff
    AG-->>ED: ACP session/prompt 响应：stopReason = end_turn
    ED->>U: 展示可逐块接受 / 撤销的改动
```

---

## 11. 常见误区

1. **「ACP 是 A2A 的竞品 / 已被 A2A 合并」** → 合并的是 IBM 的 Agent Communication Protocol，不是 Zed 的 Agent Client Protocol。
2. **「ACP 已经支持远程 HTTP / WebSocket」** → 介绍页说「适用于本地与远程」，但 v1 `Transports` 页明确只定义 stdio；远程是 RFD / WIP，生产上多为自定义传输。
3. **「用了 ACP 就安全了」** → 协议不沙箱、不强制授权，安全主要在 Client 与部署侧实现。
4. **「ACP 会替代 MCP」** → 恰恰相反，`session/new` 里就要传 `mcpServers`。
5. **「ACP 的协议版本是 1.24.1 / 0.11.3」** → 那些是 SDK / schema 产物版本，线兼容只看 `initialize` 协商的 `protocolVersion`（当前稳定值 `1`）。
6. **「兼容 ACP 就等于体验一致」** → 大量能力可选，Client 支持的更新类型不同，展示效果会有明显差异。

---

## 12. 落地建议（Checklist）

**如果你在做一个编码 Agent**

- [ ] 选官方 SDK（Rust / TypeScript / Python / Java / Kotlin 任选）；别手写 JSON-RPC 帧解析
- [ ] 先跑通基线四件套：`initialize` / `session/new` / `session/prompt` / `session/update`，再用 TCK 验一致性
- [ ] stdout 只输出单行合法 JSON-RPC，日志全部走 stderr；路径一律绝对、行号 1-based
- [ ] 把 capability 当作「能力合同」：声明了的都要实现，没声明的绝不发送对应更新
- [ ] 认真实现权限与取消：取消时必须把挂起权限回成 `cancelled`，把底层中断异常翻译成 `stopReason = cancelled`
- [ ] 工具内容优先用 `diff` / `terminal` / `locations` 类型，让编辑器能原生渲染
- [ ] 别把 `mcpServers` 的 env / headers 写进日志、错误信息、会话回放或模型上下文

**如果你在做一个编辑器 / Client**

- [ ] 用子进程 + stdio 启动 Agent，实现权限 UI 时展示完整命令、路径、影响范围（不要只显示 `title`）
- [ ] 渲染 Agent 文本时禁用原始 HTML / 脚本、清洗双向与零宽字符、不自动抓取远程 URI
- [ ] 自己代管 `fs/*` 与 `terminal/*`，并把 `cwd` + `additionalDirectories` 当作工作区边界
- [ ] 明确声明你支持哪些 capability，避免 Agent 发送你不认识的更新类型
- [ ] 持久化 MCP 配置时，凭据放进系统密钥存储

**架构选型**

- 单 Agent + 若干工具 → **MCP 就够**，别急着上 A2A / ACP
- 要做 IDE 集成或让自有 Agent 进别人的编辑器 → **ACP**
- 多团队 / 跨厂商 Agent 互相委派长任务 → **A2A**
- 通用 Web / App 前端 → **AG-UI**（或叠加在 ACP 之上）
- 涉及 Agent 付款 / 结账 → 商务 ACP / UCP + **AP2**，与本文 ACP 无关

---

## 13. 参考链接

**ACP 一手资料**

- 介绍：[https://agentclientprotocol.com/get-started/introduction](https://agentclientprotocol.com/get-started/introduction)
- v1 规范总览：[https://agentclientprotocol.com/protocol/v1/overview](https://agentclientprotocol.com/protocol/v1/overview)
- 初始化 / 能力协商：[https://agentclientprotocol.com/protocol/v1/initialization](https://agentclientprotocol.com/protocol/v1/initialization)
- 会话建立：[https://agentclientprotocol.com/protocol/v1/session-setup](https://agentclientprotocol.com/protocol/v1/session-setup)
- Prompt Turn：[https://agentclientprotocol.com/protocol/v1/prompt-turn](https://agentclientprotocol.com/protocol/v1/prompt-turn)
- 工具调用与权限：[https://agentclientprotocol.com/protocol/v1/tool-calls](https://agentclientprotocol.com/protocol/v1/tool-calls)
- 传输层：[https://agentclientprotocol.com/protocol/v1/transports](https://agentclientprotocol.com/protocol/v1/transports)
- 安全考虑：[https://agentclientprotocol.com/protocol/v1/security](https://agentclientprotocol.com/protocol/v1/security)
- v2 草案总览：[https://agentclientprotocol.com/protocol/v2/overview](https://agentclientprotocol.com/protocol/v2/overview)
- 规范仓库与 SDK：[https://github.com/agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol)
- Agent / Client 生态目录：[https://agentclientprotocol.com/get-started/agents](https://agentclientprotocol.com/get-started/agents) 、[https://agentclientprotocol.com/get-started/clients](https://agentclientprotocol.com/get-started/clients)
- Zed 官方 ACP 页与时间线：[https://zed.dev/acp](https://zed.dev/acp)

**对比协议**

- A2A 官网与规范：[https://a2a-protocol.org/](https://a2a-protocol.org/) 、[https://github.com/a2aproject/A2A](https://github.com/a2aproject/A2A)
- MCP 架构（2026-07-28）：[https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- LSP：[https://microsoft.github.io/language-server-protocol/](https://microsoft.github.io/language-server-protocol/)
- AG-UI 1.0：[https://www.copilotkit.ai/blog/ag-ui-1.0](https://www.copilotkit.ai/blog/ag-ui-1.0)
- Agentic Commerce Protocol：[https://www.agenticcommerce.dev/](https://www.agenticcommerce.dev/)
- MCP / A2A / ACP 分层对比（2026-11 核对）：[https://www.getlockstep.dev/blog/mcp-vs-a2a-vs-acp](https://www.getlockstep.dev/blog/mcp-vs-a2a-vs-acp)
- 缩写辨义与 IBM ACP 归档说明：[https://agentprotocol.ai/agent-communication-protocol](https://agentprotocol.ai/agent-communication-protocol)

---

> **时效性提示**：这一层协议在 2025—2026 年变化极快（MCP 改无状态核心、A2A 出 v1.0 并入 AAIF、ACP 出 v2 草案、远程传输 RFD）。文中版本号与状态均以 2026-11-23 核对为准；落地前请以各项目仓库与官方规范页的当前状态复核一次。

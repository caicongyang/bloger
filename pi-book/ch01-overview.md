# 第 1 章 Pi 的定位与架构边界

> 本章目标：建立一张不会把当前产品、公开库和实验性架构混在一起的地图。

## 1.1 “minimal terminal coding harness”是什么意思

Pi 把自己描述为 minimal terminal coding harness。

- **terminal**：主要交互界面是终端，而不是 IDE 插件。
- **coding**：默认系统提示和工具面向代码仓库工作流。
- **harness**：可译为“运行支架”。它负责把模型、工具、状态和用户界面接起来，但不规定团队必须采用哪一种工作流。
- **minimal**：核心不内置 MCP、Subagent、Plan Mode、待办列表、后台 Bash 或权限弹窗。这些能力可以由扩展实现。

“极简”不表示代码量很少，也不表示缺少工程细节；它表示产品层刻意减少强制工作流。

## 1.2 四种 CLI 入口，加一个 SDK 入口

| 入口 | 命令或 API | 数据接口 | 适用场景 |
|---|---|---|---|
| Interactive | `pi` | TUI | 日常对话与编码 |
| Print | `pi -p "..."` | 最终文本 | Shell 脚本、一次性任务 |
| JSON | `pi --mode json "..."` | stdout JSONL 事件 | 日志消费、自动化 |
| RPC | `pi --mode rpc` | stdin/stdout JSONL 命令与事件 | 子进程集成、外部 UI |
| SDK | `createAgentSession()` | TypeScript 对象和事件 | 同进程嵌入 |

SDK 是库入口，不是 CLI 模式。Print、JSON 和 RPC 也并非只改变输出格式：RPC 是长驻双工协议，Print/JSON 通常处理初始请求后退出。

## 1.3 包依赖：主线与并行演进线

根据各包 `package.json` 的真实依赖，可以画出下图（实线表示运行时 `dependencies`，虚线表示仅开发/测试阶段使用的 `devDependencies`）：

```mermaid
flowchart BT
  tel["pi-telemetry"]
  tui["pi-tui"]
  chord["chord"]
  ai["pi-ai"]
  agent["pi-agent-core"]
  sqlite["pi-session-backend-sqlite-node"]
  protocol["pi-protocol"]
  client["pi-client"]
  server["pi-server (experimental)"]
  coding["pi-coding-agent"]
  evals["pi-evals (private/eval)"]

  ai --> tel
  agent --> ai
  agent --> tel
  agent --> chord
  sqlite --> agent
  sqlite --> ai
  protocol --> chord
  client --> protocol
  client --> chord
  server --> agent
  server --> protocol
  server --> chord
  coding --> agent
  coding --> ai
  coding --> tui
  coding --> chord
  coding -. "devDep" .-> client
  coding -. "devDep" .-> protocol
  coding -. "devDep" .-> server
  evals -. "devDep" .-> coding
  evals -. "devDep" .-> ai
```

这里有几个关键结构点：

- **`packages/chord`**：不依赖任何其他 Pi 包，是被 5 个包（`coding-agent`、`agent`、`protocol`、`client`、`server`）复用的底层组合框架。它提供 **plugin**（插件声明）、**facet**（按进程或运行环境拆分插件的子单元）、**service**（强类型服务令牌与依赖注入）、**delta**（JSON 状态的增量同步）以及类似 Go 的显式 **context**（取消信号与调用作用域传值）。
- **`pi-coding-agent` 的运行时边界**：正式发布时的运行时依赖只包含 `chord`、`pi-agent-core`、`pi-ai`、`pi-tui`。`pi-client`、`pi-protocol`、`pi-server` 仅位于它的 `devDependencies` 中，供仓库内的实验性子命令和集成测试使用。
- **`pi-server` 的依赖**：它依赖 `chord`、`pi-agent-core`、`pi-protocol`，不直接依赖 `pi-ai`；模型调用由 `pi-agent-core` 承载。它要求宿主应用提供 `ServerHost`，不是 `pi` CLI 背后的现成守护进程。
- **`packages/evals`**：仓库内的私有评测包（`private: true`），通过 `vitest-evals` 对 `coding-agent` 和 `pi-ai` 做端到端效果回归，不随 npm 发布。
- **两套并行能力**：coding-agent 的 `--mode rpc` 使用 JSONL 子进程协议，不使用 `pi-protocol` 的 CBOR framing；`pi-agent-core` 同时包含当前 CLI 使用的 `Agent` 循环，以及面向持久化与崩溃恢复的 `AgentHarness`。

## 1.4 一次完整对话的 5 秒鸟瞰

在进入具体源码前，先用一个真实场景看清各包是如何接力配合的。假设你在终端里输入：`"读取 package.json 并告诉我项目名称"`。

1. **输入采集（`pi-tui`）**：终端把按键字节流交给 `pi-tui` 的编辑器组件；按下回车后，`pi-tui` 把字符串提交给上层。
2. **会话装配（`pi-coding-agent`）**：`AgentSession` 把用户输入记入当前 JSONL 会话文件，补齐系统提示词、项目 `AGENTS.md` 和已启用的内置工具列表（`read`、`bash`、`edit`、`write`），然后调用 `Agent.prompt()`。
3. **第一轮模型请求（`pi-agent-core` → `pi-ai`）**：`Agent` 把消息列表转为标准 LLM 消息，经 `pi-ai` 的 `streamSimple()` 发往所选 Provider（例如 Anthropic）。模型没有直接回答，而是流式返回一个 `read` 工具调用（参数 `{ "path": "package.json" }`）。
4. **本地执行工具（`pi-agent-core` → `pi-coding-agent`）**：`Agent` 校验参数并执行 `read` 工具，读出 `package.json` 内容，包装成 `toolResult` 消息写回上下文，同时通过事件通知 `pi-tui` 在屏幕上展示工具输出。
5. **第二轮模型请求与落盘（`pi-agent-core` → `pi-ai` → `pi-tui`）**：`Agent` 带着 `toolResult` 再次请求模型。模型这次流式输出最终文本 `"项目名称是 pi-monorepo"`，`pi-tui` 逐帧把增量文字渲染到终端；结束后 `AgentSession` 把完整消息追加到 JSONL 文件，一轮交互完成。

## 1.5 一次工具调用的主路径

```mermaid
sequenceDiagram
  participant U as 用户或 SDK
  participant S as AgentSession
  participant A as Agent
  participant M as pi-ai Models
  participant P as Provider API
  participant T as Tool

  U->>S: prompt(text)
  S->>A: prompt(AgentMessage)
  A->>M: streamSimple(model, context)
  M->>P: 流式请求
  P-->>M: text/tool-call deltas
  M-->>A: AssistantMessageEvent
  A-->>S: message_update
  alt 助手消息包含工具调用
    A->>T: validate → beforeToolCall → execute
    T-->>A: ToolResult
    A->>M: 下一轮请求（含 toolResult）
  end
  A-->>S: agent_end
  S-->>U: 完成或持续事件
```

这里的 **turn** 指“一次模型响应及它触发的工具执行”；一次 `prompt()` 可能包含多个 turn。**run** 或 agent processing 则从用户输入开始，直到模型不再要求工具、被中止，或命中停止条件。

## 1.6 扩展位于哪里

扩展不是直接修改 Provider，也不是继承 Agent 类。coding-agent 载入一个工厂函数，工厂通过 `ExtensionAPI` 注册：

- 事件处理器，例如 `tool_call`、`before_agent_start`、`context`；
- 自定义工具、Slash 命令、快捷键和 CLI flag；
- Provider；
- 自定义消息和工具渲染器。

低层 `Agent.beforeToolCall` 与高层 Extension 的 `tool_call` 事件相关，但不是同一个 API。后面的章节会始终区分这两层。

## 1.7 本章小结

- Pi 是可扩展的终端编码代理支架，不是功能全集。
- 当前产品主线是 `pi-coding-agent → pi-agent-core → pi-ai`，TUI 位于产品侧。
- CLI RPC 是 JSONL；`pi-protocol` 是独立的实验性 CBOR 协议。
- coding-agent 当前默认保存 JSONL 会话；SQLite 属于新 Harness 的独立后端。
- 阅读后续章节时，先判断讨论的是产品行为、公开库，还是实验性设计。

## 1.8 本章小结与阅读打卡

**本章要点**
- Pi 定位为极简终端编码运行支架（minimal terminal coding harness），核心聚焦模型、工具、状态与 UI 的装配，而非预置复杂工作流。
- 当前产品主线是 `pi-coding-agent -> pi-agent-core -> pi-ai`（配 `pi-tui`），与实验性的 `pi-protocol`/`pi-server` 和 `AgentHarness` 保持清晰边界。
- 一次对话由 `AgentSession`、`Agent`、`pi-ai` 与工具按 turn 循环协作完成，扩展通过 `ExtensionAPI` 在约定事件点介入。

**源码阅读打卡**
- `packages/coding-agent/package.json`：对照查看运行时 `dependencies` 与 `devDependencies` 的真实边界。
- `packages/coding-agent/src/index.ts`：浏览产品层对外暴露的 SDK 入口与核心类型。

**下一章预告**：下一章《第 2 章 环境搭建与工程结构》将带你配好本地开发环境，理清 monorepo 的目录分层、构建顺序和日常检查脚本。

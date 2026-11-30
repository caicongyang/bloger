# 前言：怎样阅读一个正在演进的 Agent 项目

Pi 值得阅读，不是因为它包含所有流行功能，而是因为它把模型调用、工具循环、终端界面、会话和扩展边界拆得足够清楚。一个较小但真实的系统，比一张抽象的“智能体架构图”更能回答工程问题：流式消息怎样变成 UI 更新？工具参数何时校验？中断如何传到底层请求？会话为什么能分支？扩展在哪里改变主流程？

## 本书面向谁

- 使用者：希望理解命令、会话和配置背后的行为。
- SDK 开发者：希望复用 `pi-ai`、`pi-agent-core` 或 coding-agent SDK。
- 扩展作者：希望编写工具、命令、权限门、Plan Mode 或 Subagent。
- 平台工程师：希望接入私有模型、做审计并把 Pi 放进容器或沙箱。

读者需要了解 TypeScript、Node.js Promise、异步迭代器和基本终端概念。遇到首次出现的专业词，本书会先给出直白定义，再说明它在 Pi 中的具体落点。

## 三类事实必须分开

阅读快速演进的源码时，最容易犯的错误是把不同层次的事实混为一谈：

1. **产品行为**：用户实际运行 `pi` 时发生什么。以 coding-agent 文档、CLI 参数和集成测试为准。
2. **公开库契约**：npm 包向调用方导出了什么。以 `package.json#exports`、入口文件和类型为准。
3. **内部设计方向**：实验性包或尚在迁移中的架构。它可以解释未来，但不能反推当前 CLI 已经采用它。

本仓库正好存在一个重要例子：coding-agent 的会话仍以 JSONL 保存，而 `pi-agent-core` 的新 `AgentHarness` 已有独立会话抽象和 SQLite 后端。两者同时存在，不能合写成“Pi 默认使用 SQLite”。

## 本书怎样引用源码

- 路径比行号稳定，因此正文以文件和导出名作为主要锚点。
- 代码片段分为“源码节选”和“概念伪代码”；伪代码会明确标注，避免读者复制后发现无法运行。
- 公开示例优先取自 `packages/coding-agent/examples/`，因为这些示例与仓库检查共同演进。
- 标有“experimental”的协议、服务端和 Harness API，会明确提示兼容性风险。

## 全局心智模型

```mermaid
flowchart TB
  User["用户 / 宿主程序"] --> Product["pi-coding-agent (CLI / SDK / Extensions)"]
  Product --> Agent["pi-agent-core (Agent Loop)"]
  Product --> TUI["pi-tui (终端渲染与输入)"]
  Product --> Chord["chord (插件 / 服务 / 状态组合框架)"]
  Agent --> AI["pi-ai (Provider / Auth / Stream)"]
  Agent --> Chord
  AI --> LLM["模型服务"]

  Product -. "JSONL session" .-> Files[("~/.pi/agent/sessions")]
  Agent -. "显式遥测上下文" .-> Tel["pi-telemetry"]
  AI -. "显式遥测上下文" .-> Tel

  Remote["experimental: protocol / client / server"] -. "独立远程会话栈" .-> Product
  Harness["experimental/evolving: AgentHarness"] --> Backends["memory / JSONL / SQLite"]
```

图中的实线表示当前主调用链；虚线表示横切能力或并行演进的模块。其中 `chord` 是 5 个工作区包共享的轻量组合框架（提供插件、服务和状态同步原语）；`pi-telemetry` 负责把请求和工具执行的可观测性（日志与耗时追踪）以显式上下文串起来。右侧的远程协议栈（`pi-protocol` / `pi-client` / `pi-server`）使用二进制 CBOR 字节协议，与 `pi --mode rpc` 使用的 JSONL 子进程协议属于两套不同协议。

## 阅读方法

每章尽量回答四个问题：

1. 这个模块解决什么问题？
2. 它的输入、输出和边界是什么？
3. 源码中的关键控制流在哪里？
4. 哪些能力明确不属于它？

第四个问题尤其重要。理解一个软件的边界，往往比记住它的 API 更接近真正的源码阅读。

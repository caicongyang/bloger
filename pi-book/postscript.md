# 后记

本书采用“公开契约 -> 核心循环 -> 产品装配 -> 定制与部署”的顺序组织，帮助读者先建立稳定的模块边界，再深入具体实现与工程定制。

## 关于版本基线

本版对齐仓库 commit `9767ba275f3e9a5ee0f5c5342249b629ab1b2282`、工作区包版本 `0.85.1`，基线日期为 2026-09-06。以下区域演进较快，升级后建议优先核对对应源码与类型定义：

- 实验性 `pi-protocol`（当前 v8 Chord RPC）、`pi-client`、`pi-server`；
- `pi-agent-core` 中的 `AgentHarness` 与 session backend；
- `pi-ai` 内置 Provider 模型目录与 `compat` 字段；
- `pi-coding-agent` Extension 事件与 `pi-tui` 组件 API。

## 继续阅读源码的路径

选择一个真实任务，沿以下主链路单步追踪是最快的上手方式：

```text
CLI / SDK 输入
-> DefaultResourceLoader & ModelRuntime
-> AgentSession & ExtensionRunner
-> Agent Loop 与工具执行
-> pi-ai Provider 流式事件
-> JSONL SessionManager
-> TUI / Print / JSON / RPC 输出
```

阅读或定制时，优先以包根导出的公开类型、仓库内 `docs/` 与 `examples/extensions/` 为准，并用 `pi --verbose`、`fauxProvider` 和单元测试持续验证自己的假设。

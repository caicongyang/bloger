# 《Pi 源码剖析与扩展实战》

> 以源码为依据，理解终端编码代理的模型抽象、Agent Loop、TUI、会话、扩展与工程化测试

## 源码基线

本书对应以下仓库快照：

- commit：`9767ba275f3e9a5ee0f5c5342249b629ab1b2282`
- package version：`0.85.1`
- snapshot date：2026-09-06

Pi 仍在快速演进。书中的命令、类型和文件路径均按上述快照核对；阅读其他版本时，应先比较对应包的 `README.md`、公开导出和 `CHANGELOG.md`，不要把示例中的内部 API 当成长期稳定契约。

## 全书结构

### 第一部分 入门篇：先会用，再读源码

- [前言：怎样阅读一个正在演进的 Agent 项目](preface.md)
- [第 1 章 Pi 的定位与架构边界](ch01-overview.md)
- [第 2 章 环境搭建与工程结构](ch02-setup.md)
- [第 3 章 快速上手：对话、工具与会话](ch03-quickstart.md)

### 第二部分 源码剖析篇：沿核心主线追踪一次请求

- [第 4 章 pi-ai：统一多 Provider 的 LLM 抽象](ch04-pi-ai.md)
- [第 5 章 pi-agent-core：Agent Loop、事件与 Harness](ch05-agent-core.md)
- [第 6 章 pi-tui：终端中的组件、布局与差分渲染](ch06-pi-tui.md)
- [第 7 章 pi-coding-agent：产品层如何完成装配](ch07-coding-agent.md)
- [第 8 章 Interactive、Print、JSON 与 RPC](ch08-cli-modes.md)
- [第 9 章 会话持久化：JSONL 树结构与 SQLite Harness 后端](ch09-session-persistence.md)
- [第 10 章 Context：从会话树到一次模型请求](ch10-context.md)
- [第 11 章 “记忆”的工程拆解：资源、会话与压缩](ch11-memory.md)
- [第 12 章 Tool 与 Skill：原子能力和渐进披露](ch12-skills-and-tools.md)
- [第 13 章 安全边界：Pi 没有内置权限系统](ch13-security-permission.md)
- [第 14 章 扩展事件：观察、拦截与生命周期](ch14-hooks.md)

### 第三部分 演进与横切篇：底座框架、远程协议与可观测性

- [第 15 章 chord：插件、服务与增量状态框架](ch15-chord.md)
- [第 16 章 protocol / client / server：实验性远程会话协议](ch16-protocol.md)
- [第 17 章 pi-telemetry：显式上下文的可观测性契约](ch17-telemetry.md)

### 第四部分 实战篇：从扩展开发到工程落地

- [第 18 章 轻量扩展：Prompt Template、Skill、Theme 与包管理](ch18-light-extensions.md)
- [第 19 章 Extension 开发：从工厂函数到工具拦截](ch19-extensions.md)
- [第 20 章 Plan Mode：工具收敛、状态持久化与审批](ch20-plan-mode.md)
- [第 21 章 Subagent：用独立 Pi 进程隔离上下文](ch21-subagent.md)
- [第 22 章 自定义 Provider 与私有模型](ch22-custom-provider.md)
- [第 23 章 SDK 嵌入：把 Pi 集成进自己的应用与后端服务](ch23-sdk-embedding.md)
- [第 24 章 测试、调试与 Evals：零费用验证与回归评测](ch24-testing-and-evals.md)
- [第 25 章 企业部署：容器、沙箱和非交互运行](ch25-deployment.md)
- [第 26 章 综合实战：构建可审计的 team-review 套件](ch26-capstone.md)

### 附录

- [附录 A 当前公开 API 索引](appendix-a-api.md)
- [附录 B 术语表](appendix-b-glossary.md)
- [附录 C 常见问题与排障](appendix-c-faq.md)
- [后记](postscript.md)

## 推荐阅读路径

- 第一次使用 Pi：第 1～3 章，再查附录 C。
- 理解一次完整请求：第 4 → 5 → 6 → 7 → 8 → 9 → 10 章。
- 编写与测试扩展：第 12 → 13 → 14 → 18 → 19 → 20 → 24 章。
- 把 Pi 嵌入业务系统：第 7 → 8 → 22 → 23 → 24 章。
- 理解演进与持久化新架构：第 5 章（`AgentHarness`）→ 第 9 章（SQLite Backend）→ 第 15～17 章（`chord` / 远程协议 / Telemetry）。
- 企业落地：第 13、22、25、26 章。安全负责人应特别注意第 13 章列出的“未提供能力”。

## 阅读约定

- “CLI RPC”特指 `pi --mode rpc` 的 stdin/stdout JSONL 协议（第 8 章）。
- “远程会话协议”特指 `pi-protocol` / `pi-client` / `pi-server` 的长度前缀 CBOR + Chord RPC 协议（第 15～16 章）。两者不是同一协议。
- “coding-agent 会话”默认指 `~/.pi/agent/sessions/` 下的 JSONL v3 文件（第 9 章）。
- SQLite 后端属于 `pi-agent-core` 新 Harness 会话抽象（Format 4），不是当前 coding-agent CLI 的默认会话存储。
- `packages/*/README.md` 和 `packages/coding-agent/docs/` 是运行行为的第一手说明；源码负责解释“为什么”。

# 附录 B 术语表

**Agent**  
持有消息、模型、工具和运行状态，并驱动 Agent Loop 的核心对象。

**AgentHarness**  
`pi-agent-core` 中的耐久操作与 session backend 抽象层，独立于 `pi-coding-agent` 的 `AgentSession`。

**Agent Loop**  
模型请求、assistant message、tool calls、tool results 与下一轮模型请求组成的循环。

**AgentMessage**  
Agent 层消息联合类型；`pi-coding-agent` 可通过 TypeScript module augmentation 扩展自定义 role。它对应运行期消息，不等于持久化的 session entry。

**API**  
`pi-ai` 中的模型线协议实现类别（如 `openai-completions`、`openai-responses`、`anthropic-messages`）。Provider 与 API 是两个正交维度。

**Backpressure（背压）**  
消费者处理变慢时，发送方暂停写入或限制排队上限，防止内存无限增长。

**Bracketed Paste**  
终端在粘贴内容前后包裹起止转义序列，使 TUI 能区分一次粘贴与逐键输入。

**CBOR**  
RFC 8949 定义的紧凑二进制数据格式；实验性远程协议 `pi-protocol` 使用其严格子集。

**Chord**  
`@earendil-works/chord` 是 Pi 工作区内置的远程服务与状态同步框架，为 `pi-protocol`、`pi-client`、`pi-server` 和 `pi-agent-core` 提供服务调用、增量状态编码和事件订阅原语。

**Compaction（压缩）**  
把较早的对话历史摘要成 checkpoint，与保留的尾部消息拼成更短的模型上下文。原 JSONL 会话文件中的历史记录保持完整不被删除。

**Context**  
`pi-ai` 中单次模型调用可见的 `systemPrompt?`、`messages` 和 `tools?`。不包含 model 或 thinking level。

**Context file**  
`AGENTS.override.md`、`AGENTS.md`、`CLAUDE.md` 等项目或用户级指令文件，默认随会话进入系统提示，不受 project trust 门控。

**Differential rendering（差分渲染）**  
比较前后两帧的终端输出行，只重绘发生变化的行与区域。

**Extension**  
由 `pi-coding-agent` 加载的 TypeScript 模块（默认导出注册函数），可订阅生命周期事件并注册工具、斜杠命令、快捷键、Provider 和自定义 UI。

**Faux Provider**  
`@earendil-works/pi-ai/providers/faux` 提供的内存级假模型 Provider（`fauxProvider()`），允许测试按顺序预设回复和工具调用，无需真实 API Key 或网络请求。

**Framing（分帧）**  
在连续字节流中界定单条消息边界。实验性 `pi-protocol` 使用 4 字节大端长度前缀（`uint32-be`）；CLI JSON/RPC 模式使用 LF 换行的 JSONL。

**JSONL**  
JSON Lines，每行一个独立 JSON 对象。用于 session 存储、`--mode json` 事件流和 `--mode rpc` 命令协议。

**Model**  
具体模型的 ID、Provider、API 类型、能力标记（如 `reasoning`、`input`）、上下文窗口、最大输出限制和费率元数据。

**OS sandbox**  
由容器（Plain Docker / Docker Sandboxes）、微 VM（Gondolin）或策略沙箱（OpenShell）建立的操作系统级隔离边界。

**Progressive disclosure（渐进披露）**  
Skill 启动时只把名称、描述和路径放进系统提示，模型判断需要时再用 `read` 读取完整 `SKILL.md`。

**Project trust**  
项目级 `.pi` 配置、Extension、Skill、Prompt、Theme 等启动资源的加载确认门控。它决定是否加载项目资源，不限制 Agent 启动后的进程或文件权限。

**Prompt Template**  
支持位置参数、默认值与切片展开的 Markdown 模板文件，文件名直接成为斜杠命令。

**Provider**  
提供模型目录、凭据解析和流式调用的服务适配器。一个 Provider 可同时提供多种 API 和多个模型。

**RPC mode**  
`pi --mode rpc` 提供的 stdin/stdout 双向 JSONL 协议，支持通过 `extension_ui_request` 代理对话框交互（因此 `ctx.hasUI` 为 `true`）。它独立于基于 CBOR 的实验性 `pi-protocol`。

**RpcTarget Fencing（目标围栏）**  
`pi-protocol` v8 中每个请求和取消信封必须携带的路由围栏：服务端调用携带 `{ serverId }`，会话调用携带 `{ serverId, sessionId, attachmentId }`。服务端校验不匹配即拒绝执行，防止旧连接或重连后的过期请求误操作错误会话。

**Session entry**  
JSONL 会话树中带 `id`/`parentId` 的持久化节点，包括消息、模型切换、摘要、标签和扩展写入的 `CustomEntry`。

**SessionManager**  
`pi-coding-agent` 的 JSONL 会话树管理器，支持分支导航（`/tree`）、分叉（`/fork`）和克隆（`/clone`）。

**SGR / CSI 2026**  
- **SGR（Select Graphic Rendition）**：形如 `\x1b[...m` 的 ANSI 转义序列，用于设置终端文字颜色、粗体、背景色和样式重置（`\x1b[0m`）。  
- **CSI 2026**：终端同步输出模式（Synchronized Output，`\x1b[?2026h` / `\x1b[?2026l`），让终端把一帧内的多次写入合并后原子刷新，减少画面撕裂和闪烁。

**Skill**  
符合 Agent Skills 约定的 Markdown 流程说明及附带脚本/参考文档。模型通过 `read` 按需读取，或由用户以 `/skill:<name>` 显式展开。

**Split-turn Compaction（回合内切分压缩）**  
当单个超长回合（例如包含大量工具调用）本身就超出保留 token 预算时，压缩器从该回合中间切开：把回合前缀部分单独摘要为 `turnPrefixSummary`，同时完整保留末尾工具调用与结果，避免破坏 toolCall/toolResult 配对。

**Steering vs Follow-up**  
两种在 Agent 运行中排队发送用户消息的机制：  
- **Steering（转向消息）**：在当前 assistant 正在执行的工具批次结束后立即送达，适合中途纠偏或补充约束；  
- **Follow-up（后续消息）**：等到整个 Agent Loop 原本准备结束时才送达，适合串联下一步任务。

**Telemetry span**  
带有开始时间、结束时间、属性、事件和状态的诊断追踪单元；Pi 通过显式 context 传递父子层级。

**Tool**  
由名称、描述、TypeBox 参数 schema 和本地 `execute()` 函数组成的模型可调用能力。

**Tool result**  
与 `toolCallId` 配对返回给模型的执行结果消息，包含文本/图片内容、`isError` 标志以及可选的 `details` 和 `usage`。

**TTY（Teletypewriter）**  
交互式终端设备（在 Node.js 中表现为 `process.stdin.isTTY` / `process.stdout.isTTY` 为 `true`）。连接 TTY 时 Pi 可进入 TUI 交互界面；重定向到管道或 CI 非交互环境时通常没有 TTY，需使用 `-p`、`--mode json` 或 `--mode rpc`。

**TUI**  
Terminal User Interface。`@earendil-works/pi-tui` 提供主屏和备用屏两种差分渲染模式。

**TypeBox**  
用 TypeScript 同时构造静态类型与 JSON Schema 的库，用于工具参数和协议消息校验。

**Usage**  
模型调用消耗的 input / output / cacheRead / cacheWrite token 数量及对应费用统计。

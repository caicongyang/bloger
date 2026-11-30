# 第 8 章 CLI 模式：Interactive、Text、JSON 与 RPC

> `cli/args.ts` 中显式可传的 `--mode` 值为 `"text" | "json" | "rpc"`。`interactive` 并不是 `--mode` 的第四个枚举值，而是由 `resolveAppMode()` 结合 TTY 条件自动推导出的应用运行模式。

## 8.1 模式选择规则与 `resolveAppMode`

先解释一个基础术语：**TTY（Teletypewriter，交互式终端设备）**指当前标准输入（`stdin`）或标准输出（`stdout`）是否直接连接到用户的终端窗口。如果命令被放进管道（例如 `git diff | pi`）或输出被重定向到文件（`pi > out.txt`），对应的流就不再是 TTY（`isTTY` 为假）。

常用启动方式：

```bash
pi                              # stdin 和 stdout 都是 TTY -> interactive
pi -p "Explain this diff"      # 一次性文本输出 -> print (text)
pi --mode json "Run checks"    # 单向 JSONL 事件流 -> json
pi --mode rpc                   # 双向 JSONL 协议 -> rpc
```

`src/main.ts` 中的 `resolveAppMode(parsed, stdinIsTTY, stdoutIsTTY)` 判定逻辑非常精确：

```mermaid
flowchart TD
  A["解析 argv"] --> B{"--mode rpc?"}
  B -- "是" --> R["rpc"]
  B -- "否" --> C{"--mode json?"}
  C -- "是" --> J["json"]
  C -- "否" --> D{"传了 -p，或 stdin/stdout 任一非 TTY?"}
  D -- "是" --> T["print (text)"]
  D -- "否" --> I["interactive TUI"]
```

需要注意一个容易忽略的细节：**在交互式终端（TTY）上单独传入 `--mode text` 而不传 `-p`，依然会进入 `interactive` 模式，而不是 `print` 模式**。`--mode text` 只在已经进入非交互路径（传了 `-p` 或存在管道/重定向）时决定输出格式为纯文本。此外，如果标准输入有管道数据且此前判定为 `interactive`，`main.ts` 在读完管道内容后也会自动切回 `print` 模式。

### `@file` 参数与管道 `stdin` 的拼接规则

在非交互模式（以及带初始提示的交互模式）下，`prepareInitialMessage()` 与 `buildInitialMessage()` 按固定顺序拼接第一条消息：

1. 管道 `stdin` 的文本内容（非 RPC 模式且 `stdin` 非 TTY 时读取）；
2. 所有 `@file` 参数展开后的文件内容（文本拼入提示词，受支持的图片自动缩放并作为 `initialImages` 附件）；
3. 命令行上的第一个位置消息参数。

但在 **RPC 模式**下，`stdin` 专用于接收 JSONL 命令流，既不会读取管道初始提示词，也**不允许传入 `@file` 参数**——若同时传了 `--mode rpc` 和 `@file`，`main.ts` 会直接报错退出（exit code 1）。

## 8.2 保护标准输出通道：`output-guard.ts`

**问题**：在 `print`、`json` 和 `rpc` 模式下，`stdout` 是给下游程序解析的结构化通道。如果某个第三方扩展或依赖库不小心调用了 `console.log("debug...")`，这行杂乱文本就会混进 JSONL 流里，立刻把下游的 `JSON.parse` 搞崩。

**方案**：`src/core/output-guard.ts` 提供了 stdout 接管机制：

1. 在 `main.ts` 确定进入非交互模式（且不是 `--help` / `--list-models`）后，立即调用 `takeOverStdout()`。
2. `takeOverStdout()` 保存原始的 `process.stdout.write` 句柄，然后把全局 `process.stdout.write` 重定向到 `stderr`。这样任何第三方代码误调 `console.log()` 都只会写到 `stderr`，不会污染协议通道。
3. 只有 Pi 自己的输出层通过 `writeRawStdout()` 才能写入真正的 `stdout`。`writeRawStdout()` 还内置了串行写入队列、遇到 `ENOBUFS`/`EAGAIN`/`EWOULDBLOCK` 时的重试逻辑以及 `waitForRawStdoutBackpressure()` / `flushRawStdout()` 背压同步。

## 8.3 Interactive：长期运行的 TUI 前端

Interactive 模式创建常规（regular）或全屏（fullscreen）渲染器，挂载对话记录、输入框、状态栏、页脚、widget 和弹窗层。用户输入提交后，前端会依次识别：

- 内置 slash command（如 `/model`、`/resume`）；
- Extension 注册的自定义命令；
- Skill 命令（`/skill:name`）或 prompt template；
- `!` / `!!` 本地 shell 执行；
- 普通用户 prompt。

会话切换时，由 `AgentSessionRuntime` 先清理旧扩展挂载的 UI，再重建 session 并重新绑定事件监听。

## 8.4 Text（Print）：脚本友好的单次执行

`-p`（print text 模式）适合在 shell 脚本中直接捕获最终回答：

```bash
summary=$(pi -p "Summarize the current diff")
```

运行完成后，Pi 把最后一条 assistant 消息中的文本块通过 `writeRawStdout()` 写到 `stdout`。注意非交互并不代表只读：Text 模式同样会执行默认工具、写入会话文件并加载扩展，在自动化环境应按需使用 `--tools` 或容器隔离。

### 信号处理与退出码（Exit Codes）

`runPrintMode()` 在 `src/modes/print-mode.ts` 中对退出码和系统信号做了明确规范：

- **正常完成**：退出码 `0`。
- **执行出错或被中止**：若最后一条 assistant 消息的 `stopReason` 为 `"error"` 或 `"aborted"`，或执行过程抛出异常，将错误信息写到 `stderr` 并返回退出码 `1`。
- **收到 `SIGTERM`**：先清理追踪到的后台子进程（`killTrackedDetachedChildren()`）并释放 runtime，再以 `143`（`128 + 15`）退出。
- **收到 `SIGHUP`**（非 Windows 平台）：同样先清理子进程与 runtime，再以 `129`（`128 + 1`）退出。

## 8.5 JSON：单向事件流

`--mode json` 先向 `stdout` 输出一行 session header，随后每行输出一个 `JsonAgentSessionEvent`（JSONL 格式）：

```json
{"type":"session","version":3,"id":"...","timestamp":"...","cwd":"..."}
{"type":"agent_start"}
{"type":"turn_start"}
{"type":"message_update","usage":{"input":120,"output":4,"cacheRead":0,"cacheWrite":0,"totalTokens":124,"cost":{"input":0,"output":0,"cacheRead":0,"cacheWrite":0,"total":0}},"assistantMessageEvent":{"type":"text_delta","contentIndex":0,"delta":"Hi"}}
{"type":"message_end","message":{"role":"assistant","content":[{"type":"text","text":"Hi"}]}}
{"type":"agent_end","messages":[...]}
```

`src/modes/json-event.ts` 中的 `toJsonEvent()` 对流式 `message_update` 做了两项关键裁剪与增强：

1. **去除累计快照，避免 O(N^2) 膨胀**：删除 `message` 整包对象以及 `assistantMessageEvent.partial`，只保留增量 `delta` 和体积恒定的累计 `usage`。消费者用 `delta` 渲染实时进度，并以 `message_end` 中的完整消息作为最终权威结果。
2. **`toolcall_start` 注入 `id` 与 `toolName`**：由于 `partial` 被移除，模型刚发起工具调用时下游会丢失工具名和调用 ID；`toJsonEvent()` 会在 `toolcall_start` 事件上显式补充 `id` 和 `toolName` 字段。

```bash
pi --mode json "List risks" 2>/dev/null |
  jq -c 'select(.type == "message_end")'
```

## 8.6 RPC：stdin/stdout 双向本地子进程协议

除了 `pi --mode rpc`，包内还提供了专用入口 `src/rpc-entry.ts`（将进程名设为 `pi-rpc` 并自动前置 `--mode rpc` 参数）。

RPC 模式下：
- **`stdin`**：调用方写入 JSONL 命令（`RpcCommand`）或扩展 UI 回复（`RpcExtensionUIResponse`）。
- **`stdout`**：Pi 输出命令响应（`RpcResponse`）、异步事件（`JsonAgentSessionEvent`）和扩展 UI 请求（`RpcExtensionUIRequest`）。

```json
{"id":"1","type":"prompt","message":"Inspect this repository"}
{"id":"1","type":"response","command":"prompt","success":true}
{"type":"message_update","usage":{...},"assistantMessageEvent":{"type":"text_delta","contentIndex":0,"delta":"I"}}
```

`prompt` 的 `response` 仅表示命令已被接收，不代表模型已回答完毕；真正的完成时机由事件流（如 `agent_end` / `agent_settled`）通知。

### `steer` 与 `follow_up` 的四步时间线对比

当 Agent 正在执行长任务时，调用方可以通过 `steer`（中途纠偏）或 `follow_up`（完成后追加）继续发消息。两者生效时机完全不同：

```text
t1: Agent 正在 Turn 1 中执行工具 bash("npm test")
t2: 调用方发送 steer("先别改源码，只总结失败原因")
    调用方同时发送 follow_up("总结完后再检查 lint 配置")
t3: bash 工具执行结束 -> 在进入 Turn 2 请求模型前，steer 立刻被注入上下文并改变后续行为
t4: Turn 2 回答完毕，Agent 原本准备结束 -> follow_up 此时才被取出并开启新的一轮执行
```

### Extension UI 的双向往返（Round-Trip）

当某个扩展在 RPC 模式下需要用户确认或选择时（例如调用 `ctx.ui.confirm(...)`），Pi 不会阻塞在终端，而是通过 `stdout` 发出 `extension_ui_request`，挂起等待调用方从 `stdin` 回传同 `id` 的 `extension_ui_response`：

```json
// 1. Pi -> stdout：扩展请求用户确认
{"type":"extension_ui_request","id":"ui-1","method":"confirm","title":"Delete files","message":"Proceed with cleanup?"}

// 2. 调用方 -> stdin：回传确认结果（也支持 value 或 cancelled: true）
{"type":"extension_ui_response","id":"ui-1","confirmed":true}
```

对于 `notify`、`setStatus`、`setWidget`、`setTitle`、`set_editor_text` 这类单向通知型 `extension_ui_request`，调用方无需回传 response。

### 严格 JSONL 分帧、背压与 `U+2028/U+2029`

- **只认 LF（`\n`）分帧**：Unicode 字符 **`U+2028`（行分隔符）和 `U+2029`（段分隔符）**在标准 JSON 字符串里可以不经转义直接出现。Node.js 内置的 `readline` 会把它们当成换行符强行切开，导致一条合法 JSON 被劈成两段非法片段。因此 Pi 的 `jsonl.ts` 自己实现了严格按 `\n`（兼容行末 `\r\n`）切分的流式行读取器。
- **背压（Backpressure）**：子进程写 `stdout` 管道的速度如果快过父进程读取的速度，操作系统管道缓冲区会被填满，导致子进程写入阻塞。RPC 客户端必须持续消费 `stdout`。
- **EOF（End of File，流结束）**：当子进程关闭 `stdout` 或退出时，读取端会收到 EOF，客户端必须立即拒绝所有仍在等待响应的请求，避免调用方永久挂起。

### 内置类型化客户端：`RpcClient`

如果你在 Node.js / TypeScript 中需要通过子进程方式控制 `pi`，无需手写 `spawn` 和 JSONL 解析，可以直接使用 `@earendil-works/pi-coding-agent` 导出的 `RpcClient`（`src/modes/rpc/rpc-client.ts`）：

```ts
import { RpcClient } from "@earendil-works/pi-coding-agent";

const client = new RpcClient({
  cwd: process.cwd(),
  provider: "anthropic",
  model: "claude-sonnet-4-5",
});

await client.start();

const unsubscribe = client.onEvent((event) => {
  if (
    event.type === "message_update" &&
    event.assistantMessageEvent.type === "text_delta"
  ) {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

// 发送 prompt 并等待直到 agent_settled，返回期间全部事件
await client.promptAndWait("Inspect this repository");
const state = await client.getState();
console.error("Message count:", state.messageCount);

unsubscribe();
await client.stop();
```

## 8.7 进程内 SDK：TypeScript 应用的首选

如果宿主本身就是 Node.js / TypeScript 进程，且不需要进程隔离，直接调用 SDK 比启 RPC 子进程更轻量：

```ts
import {
  ModelRuntime,
  SessionManager,
  createAgentSession,
} from "@earendil-works/pi-coding-agent";

const modelRuntime = await ModelRuntime.create();
const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
  modelRuntime,
});

const unsubscribe = session.subscribe((event) => {
  if (
    event.type === "message_update" &&
    event.assistantMessageEvent.type === "text_delta"
  ) {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

await session.prompt("Inspect this project");
unsubscribe();
session.dispose();
```

`session.prompt()` 返回 `Promise<void>`，回复内容通过事件流或 `session.messages` 获取。

## 8.8 模式与集成方式选择表

| 使用场景 | 推荐入口 |
|---|---|
| 开发者在终端持续交互协作 | Interactive（直接运行 `pi`） |
| Shell 脚本获取最终文本 | Print Text（`pi -p "..."`） |
| 日志采集、CI 审计或单向事件转发 | JSON（`pi --mode json "..."`） |
| 跨语言或隔离进程双向控制单个 CLI | RPC（`pi --mode rpc` 或 `RpcClient`） |
| Node.js / TypeScript 进程内嵌入 | SDK（`createAgentSession()`） |
| 自建多客户端远程会话服务 | 第 16 章实验性 `pi-protocol` / `pi-client` / `pi-server` |

选择模式的核心依据不是“想要文本还是 JSON”，而是**进程边界、控制权归属与交互生命周期**。

## 8.9 本章小结与阅读打卡

**本章要点**
- `resolveAppMode()` 结合 `--mode`、`-p` 与 TTY 状态决定运行模式；非交互模式下由 `output-guard.ts` 接管 `stdout`，防止第三方 `console.log` 污染输出流。
- Print 模式负责脚本化的单次文本输出与规范退出码；JSON 模式通过裁剪 `partial` 避免 O(N^2) 膨胀并推送单向 JSONL 事件流。
- RPC 模式基于严格按 `\n` 分帧的双向 JSONL 协议支持 `steer`/`follow_up` 与 Extension UI 往返；Node/TS 同进程嵌入则优先使用 SDK 或 `RpcClient`。

**源码阅读打卡**
- `packages/coding-agent/src/modes/print-mode.ts`：查看非交互执行的事件消费、错误退出码与 `SIGTERM`/`SIGHUP` 清理逻辑。
- `packages/coding-agent/src/modes/rpc/rpc-mode.ts`：跟踪 `stdin` 命令分发、`extension_ui_request` 挂起等待与 `stdout` 响应写回。

**下一章预告**：下一章《第 9 章 会话持久化：JSONL 树结构与 SQLite Harness 后端》将拆解会话文件如何以只追加树结构落盘、支持分支切换与压缩，并对比新一代 SQLite 后端设计。

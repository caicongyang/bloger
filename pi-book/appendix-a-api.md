# 附录 A 关键 API 索引

> 本附录是本书源码基线（`v0.85.1`）的公开 API 导航，具体签名以各包导出的 `.d.ts` 为准。

## A.1 包依赖关系

实线箭头表示运行时 `dependencies`，虚线箭头表示 `devDependencies`：

```mermaid
flowchart TD
  TUI["pi-tui"]
  Chord["chord"]
  TEL["pi-telemetry"]
  AI["pi-ai"] --> TEL
  AG["pi-agent-core"] --> AI
  AG --> TEL
  AG --> Chord
  PROTO["pi-protocol"] --> Chord
  CLIENT["pi-client"] --> PROTO
  CLIENT --> Chord
  SERVER["pi-server"] --> PROTO
  SERVER --> AG
  SERVER --> Chord
  CA["pi-coding-agent"] --> AG
  CA --> AI
  CA --> TUI
  CA --> Chord
  CA -. dev .-> CLIENT
  CA -. dev .-> PROTO
  CA -. dev .-> SERVER
  EVALS["pi-evals (private)"] -. dev .-> CA
  EVALS -. dev .-> AI
```

`pi-coding-agent` 的运行时依赖不包含 `pi-client`、`pi-protocol` 或 `pi-server`（三者仅作为 `devDependencies` 参与实验性远程路径与测试）；`pi-server` 在运行时直接依赖 `pi-agent-core`、`pi-protocol` 与 `chord`。

## A.2 `@earendil-works/pi-ai`

核心用法：

```ts
const models = createModels(options);
const model = models.getModel(providerId, modelId);
const events = models.streamSimple(model, context, options);
const finalMessage = await events.result();
```

- `Context`：`systemPrompt?`、`messages`、`tools?`；
- `Provider`：模型目录、认证与流实现；
- `Api`：Anthropic Messages、OpenAI Responses 等协议实现类别；
- `Model`：具体模型元数据、能力与费率；
- `AssistantMessageEventStream`：异步事件流与 `result()` 最终结果；
- 子路径导出：
  - `@earendil-works/pi-ai/api/openai-completions.lazy`（及各协议懒加载 API 工厂）；
  - `@earendil-works/pi-ai/providers/faux`（离线测试用 `fauxProvider`、`fauxAssistantMessage`、`fauxToolCall`）；
  - `@earendil-works/pi-ai/compat`（兼容层全局注册与 `registerFauxProvider`）。

生成文件 `packages/ai/src/models.generated.ts` 由 `packages/ai/scripts/generate-models.ts` 生成，不应手工修改。

## A.3 `@earendil-works/pi-agent-core`

```ts
const agent = new Agent({ initialState, streamFn });
const unsubscribe = agent.subscribe((event) => consume(event));

await agent.prompt("Inspect this repository"); // Promise<void>
await agent.waitForIdle();
unsubscribe();
```

核心成员：

- `state`：`messages`、`model`、`thinkingLevel`、`systemPrompt`、`tools`；
- 控制：`prompt()`、`continue()`、`abort()`、`waitForIdle()`；
- 队列：`steer()`、`followUp()` 与 queue mode；
- Hook：`beforeToolCall`、`afterToolCall`、`prepareNextTurn`、`prepareNextTurnWithContext`、`shouldStopAfterTurn`。

底层函数 `agentLoop()` / `agentLoopContinue()` 返回事件流，通常由 `Agent` 封装。`AgentHarness` 是 `pi-agent-core` 的耐久操作与后端抽象，独立于 `pi-coding-agent` 的 `AgentSession`。

## A.4 `@earendil-works/pi-tui`

```ts
interface Component {
  render(width: number): string[];
  handleInput?(data: string): void;
  wantsKeyRelease?: boolean;
  invalidate(): void;
}
```

主要导出：

- 终端与渲染器：`ProcessTerminal`、`TuiMainScreen`、`TuiAltScreen`、`TUI`；
- 组件：`Text`、`Editor`、`Markdown`、`Container`、`VStack`、`HStack`、`ScrollView`；
- 焦点与光标：`CURSOR_MARKER`、`Focusable`；
- 按键与文本：`matchesKey`、`Key`、keybinding managers、ANSI 宽度/截断/换行工具。

## A.5 实验性远程协议：`pi-protocol` / `pi-client` / `pi-server`（v8 Chord RPC）

### `@earendil-works/pi-protocol`

当前协议版本 `PROTOCOL_VERSION = 8`，在长度前缀 CBOR 帧（`[uint32-be length][CBOR]`）上承载 Chord 服务调用与事件：

```ts
import {
  ClientMessageDecoder,
  encodeClientMessage,
  encodeServerMessage,
  PROTOCOL_VERSION,
  ServerMessageDecoder,
} from "@earendil-works/pi-protocol";
```

- 握手首帧为 `ClientHello`（`{ type: "hello", version: 8 }`），服务端回 `ServerHello`（含 `serverId`）或 `ServerHelloError`；
- 请求与取消信封均携带 `RpcTarget` 做隔离围栏（fencing）：服务端级调用为 `{ serverId }`，会话级调用为 `SessionTarget`（`{ serverId, sessionId, attachmentId }`）；
- 增量解码器为类形式：`new ClientMessageDecoder(options?)` 与 `new ServerMessageDecoder(options?)`，提供 `push(chunk)` 和 `end()`。

### `@earendil-works/pi-client`

```ts
import { Client, createClientServiceTransport } from "@earendil-works/pi-client";
import { createUnixTransportFactory, discoverUnixServers } from "@earendil-works/pi-client/unix";

const client = new Client({
  serverId,
  transportFactory: createUnixTransportFactory({ path: "/tmp/pi.sock" }),
});
await client.connect();
// 通过 createClientServiceTransport(client, target) 驱动 Chord 远程服务调用与订阅
await client.dispose();
```

### `@earendil-works/pi-server`

```ts
import { Server, type ServerHost } from "@earendil-works/pi-server";
import { createUnixServer } from "@earendil-works/pi-server/unix";

const server = createUnixServer(host, { path: "/tmp/pi.sock", serverId });
await server.start();
```

宿主应用实现 `ServerHost` 接口，由 `Server` 管理连接握手、会话路由、attachment 围栏与 Chord 服务分发。

## A.6 `@earendil-works/pi-telemetry`

```ts
await telemetry.startSpan({ name, attributes }, async (span) => {
  span.addEvent(eventName, attributes);
  span.setAttributes(attributes);
  span.setStatus({ status: "ok" });
});
```

包根导出 `NOOP_TELEMETRY_CONTEXT` 与 `InMemoryTelemetryContext`；`@earendil-works/pi-telemetry/testing` 导出 adapter conformance suite。类型化 schema 提供编译期约束与字段元数据，脱敏由具体 adapter 实现。

## A.7 `@earendil-works/pi-coding-agent`

最小 SDK 嵌入：

```ts
const modelRuntime = await ModelRuntime.create();
const { session } = await createAgentSession({
  modelRuntime,
  sessionManager: SessionManager.inMemory(),
});
await session.prompt("Inspect this project");
session.dispose();
```

主要工厂与类型：

- `createAgentSession()`、`createAgentSessionServices()`、`createAgentSessionFromServices()`、`createAgentSessionRuntime()` / `AgentSessionRuntime`；
- `DefaultResourceLoader`、`SessionManager.create()` / `inMemory()` / `open()`、`SettingsManager`、`ModelRuntime.create()`；
- 工具工厂：`createCodingTools(cwd)`、`createReadOnlyTools(cwd)`、`defineTool()`、`isToolCallEventType()`；
- Extension 注册函数与内联扩展类型：

```ts
// 文件扩展：默认导出 ExtensionFactory
export default function register(pi: ExtensionAPI) {
  pi.on("tool_call", handler);
  pi.registerTool(tool);
  pi.registerCommand("name", options);
}

// SDK 内联扩展类型（传给 DefaultResourceLoader 的 extensionFactories）
type InlineExtension =
  | ExtensionFactory
  | { name: string; factory: ExtensionFactory; hidden?: boolean };
```

## A.8 CLI 速查

| 命令 | 含义 |
|---|---|
| `pi` | 交互 TUI 模式 |
| `pi -p "..."` | 一次性纯文本输出（`print` 模式） |
| `pi --mode json "..."` | 单向 JSONL 事件流 |
| `pi --mode rpc` | stdin/stdout 双向 JSONL RPC |
| `pi -c` / `pi -r` | 继续最近会话 / 浏览并恢复历史会话 |
| `pi --no-session` | 不写入会话文件 |
| `pi --session <path\|id>` / `pi --fork <path\|id>` | 打开或分叉指定会话 |
| `pi --tools read,bash` / `pi --exclude-tools bash` / `pi --no-tools` | 控制暴露给模型的工具集合 |
| `pi -e <path\|npm:...\|git:...>` / `pi --no-extensions` | 显式加载扩展或禁用扩展自动发现 |
| `pi --use-theme <name>` | 指定启动主题（如 `light`、`dark`） |
| `pi --list-models` | 列出可用模型 |
| `pi --verbose` | 输出详细启动与资源加载诊断 |
| `pi install / remove / list / update / config` | Pi Package 与资源配置管理 |

精确参数与别名以 `pi --help` 和 `packages/coding-agent/src/cli/args.ts` 为准。

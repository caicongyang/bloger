# 第 16 章 实验性远程协议：protocol、client 与 server

> 本章对应 `packages/protocol/`、`packages/client/` 和 `packages/server/`。这三个包目前处于实验阶段，用于在客户端与服务端进程之间承载基于 Chord 的远程服务 RPC，面向自建远程会话宿主与多进程架构。

## 16.1 与 CLI JSONL RPC 的定位区分

Pi 仓库中有两套面向不同场景的进程通信接口：

| 接口 | 编码与帧边界 | 入口 | 适用场景 |
|---|---|---|---|
| coding-agent RPC 模式 | 每行一个 JSON 对象（JSONL），stdin/stdout | `pi --mode rpc` | 脚本或外部程序控制单个本地 CLI 进程（见第 8 章） |
| 远程会话协议 | `uint32-be` 长度前缀 + 严格 CBOR 子集 | `@earendil-works/pi-protocol`、`@earendil-works/pi-client`、`@earendil-works/pi-server` | 构建多客户端、多会话的远程服务端与独立客户端 |

其中，JSONL（JSON Lines）指每行一个完整 JSON 对象、以换行符分隔；CBOR（Concise Binary Object Representation，RFC 8949）是一种紧凑的二进制数据编码格式，解析开销比文本 JSON 更低，也更容易施加严格的体积和嵌套限制。

`@earendil-works/pi-server` 提供的是协议服务端骨架与会话路由器（`SessionRouter`），而不是内置业务逻辑的守护进程。宿主应用需要实现 `ServerHost<TMetadata>`，由宿主决定如何暴露服务端服务、解析持久化会话以及打开会话句柄。

## 16.2 四层协议栈

```mermaid
flowchart TB
  A["Chord RPC 协议信封（protocol.ts）"]
  B["严格 CBOR 子集编解码（cbor/）"]
  C["uint32-be 长度分帧（framing.ts）"]
  D["有序字节流传输（Unix socket 等）"]
  A --> B --> C --> D
```

四层各自承担单一职责：

1. **协议信封层（Schema）**：使用 TypeBox 严格校验消息字段，通过 `additionalProperties: false` 拒绝任何未知属性，并在信封内携带路由目标 `target` 和不透明的 Chord `ServiceCall` 载荷。
2. **CBOR 编解码层（Codec）**：把通过校验的值编码为严格的 RFC 8949 子集，拒绝一切可能带来歧义或资源耗尽的语法特性。
3. **分帧层（Framing）**：TCP 或 Unix socket 是连续的字节流，操作系统可能把两条消息合并在一次 `data` 回调里（粘包），也可能把一条消息拆成多次回调（拆包）。分帧层在每条消息前加 4 字节长度头，明确消息边界。
4. **传输层（Transport）**：负责连接建立、认证、按序发送、背压控制与优雅关闭。背压（backpressure）指接收方处理速度慢于发送方时，发送方必须暂停写入或限制待发送队列大小，防止内存无限增长。

## 16.3 线格式、严格 CBOR 子集与增量解码

协议版本 `PROTOCOL_VERSION = 8` 的线格式如下：

```text
┌────────────────────────────────────┬─────────────────────────────┐
│ 4-byte unsigned big-endian length  │ definite-length CBOR bytes  │
└────────────────────────────────────┴─────────────────────────────┘
```

大端序（big-endian）表示高位字节排在前面，例如长度为 258（`0x00000102`）时，4 个字节依次为 `00 00 01 02`。

### 为什么限制为“严格 CBOR 子集”

**问题**：完整版 CBOR 允许不定长数组/字符串（indefinite-length）、自定义语义标签（tags）、非字符串 Map 键以及重复键。面对不可信的远端输入，不定长项会让解码器难以提前预判内存占用，重复键则可能导致安全校验与业务读取看到不同字段值。

**方案**：`packages/protocol/src/cbor/decoder.ts` 在解码阶段强制执行以下约束：

- **必须定长（definite-length）**：遇到附加信息为 `31` 的不定长字节串、文本串、数组、Map 或 `break` 标记时，直接抛出 `CborError`。
- **禁止标签（Major Type 6）**：不支持 CBOR tags，避免隐式类型转换。
- **Map 键必须是唯一字符串**：非字符串键或重复键都会触发错误，防止字段覆盖歧义。
- **数值安全边界**：只接受有限浮点数（拒绝 `NaN`/`Infinity`）和 JavaScript 安全整数范围（`Number.isSafeInteger`）内的整数。
- **默认资源上限**：单帧与 CBOR 载荷上限 `16 MiB`（`DEFAULT_MAX_FRAME_LENGTH`），单个数组或 Map 最多 `1,000,000` 项，递归嵌套最多 `64` 层；帧尾如果有多余字节也会报错。

### 64 KiB 分块增量解码

**问题**：如果对端恶意声称帧长为 `16 MiB`，但实际只发了 10 个字节就挂起，解码器若在读完 4 字节帧头后立刻 `new Uint8Array(16 * 1024 * 1024)`，攻击者只需建立少量连接就能耗尽服务端内存。

**方案**：`FrameDecoder`（`packages/protocol/src/framing.ts`）按 `64 KiB`（`PAYLOAD_BLOCK_SIZE = 64 * 1024`）的块按需分配内存。数据到达多少才分配多少块，直到收齐完整帧后才合并成最终 `Uint8Array` 返回。客户端与服务端分别使用 `new ServerMessageDecoder(options)` 和 `new ClientMessageDecoder(options)`：

```ts
import {
  ClientMessageDecoder,
  PROTOCOL_VERSION,
  ServerMessageDecoder,
  encodeClientMessage,
  type ClientHello,
} from "@earendil-works/pi-protocol";

const hello: ClientHello = { type: "hello", version: PROTOCOL_VERSION };
const frame = encodeClientMessage(hello); // 已校验并附带 4 字节长度头
await transport.send(frame);

// 客户端解码服务端消息；服务端对称使用 new ClientMessageDecoder(...)
const decoder = new ServerMessageDecoder({ maxFrameLength: 1024 * 1024 });
for (const message of decoder.push(chunk)) {
  handleServerMessage(message);
}
// 字节流正常关闭时必须调用 end()，用于检测半帧截断
decoder.end();
```

`encodeClientMessage()` 和 `encodeServerMessage()` 会先通过 TypeBox 与 JSON 值校验，再编码为带 4 字节帧头的完整字节数组。一旦 `push()` 或 `end()` 抛出 `ProtocolValidationError`，该解码器即进入永久失败状态，连接应当关闭。

## 16.4 Chord RPC 协议信封与目标围栏（Fencing）

v8 协议本身不硬编码具体的会话业务命令（如 `prompt`、`listSessions`），而是作为 `@earendil-works/chord` 服务调用的传输信封。所有客户端消息与服务端消息都定义在 `packages/protocol/src/protocol.ts` 中：

**客户端 -> 服务端（`ClientMessage`）**：
- `hello`：`{ type: "hello", version: number }`，必须是连接建立后的第一条消息。
- `request`：`{ type: "request", id: string, target: RpcTarget, call: JsonValue }`，向指定目标发起一次 Chord 服务调用（普通 RPC、查询目录、订阅或退订）。
- `cancel`：`{ type: "cancel", id: string, target: RpcTarget }`，请求取消正在执行中的指定 `id` 调用，服务端会触发对应的 `AbortController`。

**服务端 -> 客户端（`ServerMessage`）**：
- `hello`：`{ type: "hello", version: 8, serverId: ServerId }`，握手成功，返回服务端规范小写 UUIDv4 标识。
- `hello_error`：`{ type: "hello_error", error: { code, message } }`，握手失败或协议违规时发送的终结错误帧，随后关闭连接。
- `response`：`{ type: "response", id, ok: true, result? }` 或 `{ type: "response", id, ok: false, error }`，对应某条 `request` 的响应。
- `service_update`：`{ type: "service_update", subscriptionId, update }`，订阅建立后由服务端推送的增量状态更新。
- `attachment`：`{ type: "attachment", attachment: SessionTarget | null }`，带外通知客户端当前连接所附加（attach）的会话路由变化。

### `RpcTarget` 围栏（Fencing）如何防止过期请求

`RpcTarget` 分为两类：

```ts
// 1. 服务端级目标：路由到 serverServices
type ServerTarget = { serverId: string };

// 2. 会话级目标：路由到特定会话的某次附加实例
type SessionTarget = {
  serverId: string;
  sessionId: string;
  attachmentId: string;
};
```

**问题**：假设服务端进程崩溃后在同一 Unix socket 路径上重启，或者客户端刚刚从会话 A 切换到会话 B，此时网络缓冲区里还滞留着一条发往旧服务端或旧会话的请求。如果没有身份围栏，新服务端或新会话可能会误执行这条过期请求。

**具体追踪**：
1. 服务端每次启动或配置都有唯一的 `serverId`（规范小写 UUIDv4）；客户端在连接时就声明期望连接的 `serverId`，握手响应若不匹配直接断连。
2. 当客户端通过服务端服务请求附加到某个会话时，`SessionRouter` 会为这次附加生成一个全新的随机 UUID 作为 `attachmentId`，并通过 `attachment` 信封下发 `{ serverId, sessionId, attachmentId }`。
3. 之后所有会话级 `request` 和 `cancel` 都必须携带这个三元组。服务端在 `handleRequest` 中先校验 `target.serverId === this.serverId`，再由 `SessionRouter.requireAttachment()` 核对当前连接的 `sessionId` 与 `attachmentId` 是否完全一致。

**方案**：通过“逻辑服务端 ID + 持久化会话 ID + 瞬时附加 ID”的三重围栏（fencing），任何跨重启、跨切换的滞留请求都会立即被拒绝（返回 `WrongServerError` 或 `SessionNotAttachedError`），不会污染当前状态。

### 完整交互追踪：`hello -> subscribeService -> service_update -> cancel`

下面是一次包含握手、服务订阅、推送更新和取消长请求的完整消息序列：

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: hello { version: 8 }
  S-->>C: hello { version: 8, serverId: "uuid-v4" }
  C->>S: request { id: "request-1", target: { serverId }, call: subscribe("service-1", "sessions") }
  Note over S: 执行订阅并缓存期间产生的更新，先编码初始快照
  S-->>C: response { id: "request-1", ok: true, result: snapshot }
  S-->>C: service_update { subscriptionId: "service-1", update: delta1 }
  C->>S: request { id: "request-2", target: { serverId, sessionId, attachmentId }, call: runTurn(...) }
  C->>S: cancel { id: "request-2", target: { serverId, sessionId, attachmentId } }
  Note over S: 校验 target 匹配后触发 AbortController.abort()
  S-->>C: response { id: "request-2", ok: false, error: { code: "cancelled", message: "RPC request cancelled" } }
```

注意订阅响应与 `service_update` 的衔接细节：服务端在发送 `subscribe` 的 `response` 快照前，会先暂存期间到达的更新；客户端在收到快照后也先排队暂存后续 `service_update`，直到调用方安装完初始快照并调用 `subscription.start()` 才按序投递，从而保证不会丢更新也不会乱序。

## 16.5 Client 的生命周期与服务调用

`@earendil-works/pi-client` 导出运行时中立的 `Client` 类，Node/Bun 环境的 Unix socket 传输和本地服务发现位于 `@earendil-works/pi-client/unix` 子路径。

构造 `Client` 需要提供 `ClientOptions`，其中 `serverId` 和 `transportFactory` 为必填项：

```ts
import { Client, createClientServiceTransport } from "@earendil-works/pi-client";
import { createUnixTransportFactory, discoverUnixServers } from "@earendil-works/pi-client/unix";

// 1. 可选：扫描目录中的 <serverId>.sock 并通过 hello 探测存活服务端
const routes = await discoverUnixServers({ directory: "/tmp/pi-servers", timeoutMs: 1000 });
const route = routes[0];
if (!route) throw new Error("No local server found");

// 2. 建立连接：支持静态快捷方式 Client.connect(options)
//    也支持先 new Client(options) 注册监听后再调用 await client.connect()
const client = await Client.connect({
  serverId: route.serverId,
  transportFactory: createUnixTransportFactory({ path: route.path }),
  onListenerError: (error) => console.error("Listener failed:", error),
});

const stopStateWatch = client.onConnectionStateChange((change) => {
  console.log("Connection state:", change.state);
});
const stopAttachmentWatch = client.onAttachmentChange((attachment) => {
  console.log("Current session attachment:", attachment);
});

// 3. 查询服务端级服务目录
const serverTarget = { serverId: client.serverId };
const catalogue = await client.serviceCatalogue(serverTarget);

// 4. 订阅某个服务端服务（先拿到 snapshot，再调用 start() 开始接收增量更新）
const subscription = await client.subscribeService(
  serverTarget,
  "sessions",
  "read",
  (update) => {
    applyUpdate(update);
  },
);
installInitialState(subscription.snapshot);
subscription.start();

// 5. 也可直接适配为 Chord 的 RemoteServiceTransport
const transport = createClientServiceTransport(client, () => client.attachment);

await subscription.dispose();
stopAttachmentWatch();
stopStateWatch();
await client.dispose();
```

`Client` 的关键设计细节：

- **两种连接方式**：需要提前挂载 `onConnectionStateChange` 时，先 `new Client(options)` 再 `await client.connect()`；否则直接用 `await Client.connect(options)`（连接失败时会自动 `dispose()`）。
- **显式重连**：`Client` 不会在后台自动重连。断线后所有挂起请求立即以 `DisconnectedError` 拒绝、订阅表清空，由上层决定何时调用 `client.reconnect()`。
- **单次底层调用**：`client.request(target, call, signal?)` 用于直接发送一条 `ServiceCall`；当传入的 `AbortSignal` 触发时，客户端会自动发送 `cancel` 信封。
- **本地发现**：`discoverUnixServers({ directory, timeoutMs })` 会扫描目录中以 `<uuid-v4>.sock` 命名的 Unix socket，最多并发 16 个探测任务，逐一完成 `hello` 握手并过滤掉残留死 socket 或版本不匹配的服务端。

## 16.6 Server 骨架、SessionRouter 与测试套件

`@earendil-works/pi-server` 的核心由三部分组成：`Server<TMetadata>` 管理连接和协议状态机，`SessionRouter<TMetadata>` 管理会话打开与客户端附加，具体传输层（如 `@earendil-works/pi-server/unix`）负责监听字节连接。

宿主应用只需要实现 `ServerHost<TMetadata>` 接口：

```ts
import type { SessionMetadata } from "@earendil-works/pi-agent-core";
import type { ServerHost } from "@earendil-works/pi-server";
import { createUnixServer } from "@earendil-works/pi-server/unix";

const host: ServerHost<SessionMetadata> = {
  // 服务端级服务：客户端握手成功后调用 attachClient，获得附加/分离会话的路由能力
  serverServices: {
    attachClient(presentation, context) {
      return createServerServiceAttachment(presentation, context);
    },
  },
  // 将持久化 sessionId 解析为元数据，不存在时抛出受控错误
  async resolveSession(sessionId, context) {
    return sessionStore.getMetadata(sessionId, context);
  },
  // 打开或复用底层会话运行实例，返回进程安全的 RoutedSessionHandle
  async openSession(metadata, context) {
    return sessionPool.open(metadata, context);
  },
};

const server = createUnixServer(host, {
  serverId: "550e8400-e29b-41d4-a716-446655440000",
  path: "/tmp/pi-servers/550e8400-e29b-41d4-a716-446655440000.sock",
  handshakeTimeoutMs: 5_000, // 默认值即为 5000ms
});

await server.start();
```

### Server 与 SessionRouter 的核心机制

- **握手超时（默认 5000ms）**：`Server.accept()` 接管新连接后立即启动 `handshakeTimeout`（`DEFAULT_HANDSHAKE_TIMEOUT_MS = 5_000`）。如果客户端在 5 秒内未完成 `hello` 握手，服务端发送 `hello_error` 并关闭连接，防止慢速连接占满资源。
- **按客户端串行化路由操作**：`SessionRouter` 通过 `runForClient()` 为每个连接维护一条异步操作链，确保同一连接的 `attachSession`、`detachSession`、`executeServiceCall` 和 `disconnect` 不会交错竞争。
- **会话去重打开与异常回收**：多个客户端同时附加同一 `sessionId` 时，`openingSessions` 表保证 `host.openSession()` 只执行一次；如果会话句柄的 `terminated` Promise 触发，`SessionRouter.invalidate()` 会自动释放所有关联的客户端附加状态，并下发 `{ type: "attachment", attachment: null }` 通知客户端。
- **内置测试工具包（`@earendil-works/pi-server/testing`）**：`packages/server/src/testing/` 导出了 `createTestServer`、`TestServerHost`、`TestHarness`、`ProtocolTestClient` 和 `connectUnixTestClient`，可以直接在内存或临时 Unix socket 上编写确定性的协议级集成测试，无需启动完整的 coding-agent。

## 16.7 传输边界与安全模型

协议层本身不包含用户认证和加密逻辑，安全边界位于传输层：

```mermaid
sequenceDiagram
  participant C as Client
  participant T as Transport
  participant S as Server
  C->>T: 建立连接并完成传输层认证（文件权限 / TLS / Token）
  T->>S: 交付已接受的 ByteConnection
  C->>S: hello { version: 8 }
  S-->>C: hello { version: 8, serverId } 或 hello_error
```

- 在本机场景下，Unix socket 通过目录和 socket 文件的 POSIX 权限（`mode` 选项）控制访问，且 `UnixByteTransport` 默认限制 `maxPendingBytes = DEFAULT_MAX_FRAME_LENGTH * 4`（64 MiB）来实施发送端背压。
- 若扩展到网络传输（如 WebSocket 或 TLS socket），应在握手升级阶段完成认证与授权，再把已认证的字节连接交给 `server.accept(connection)`。
- 无论采用何种传输，客户端与服务端都应配置匹配的 `maxFrameLength`，并将对端传入的任何字节视为不可信输入。

## 16.8 本章结论

`pi-protocol`、`pi-client` 和 `pi-server` 将远程通信清晰地拆为四层：面向 Chord 的 v8 协议信封（带 `RpcTarget` 三重围栏）、严格 CBOR 子集编解码、64 KiB 分块增量分帧以及可插拔的字节传输层。

如果需求只是通过子进程标准输入输出控制单个本地 `pi` CLI，请直接使用第 8 章介绍的 JSONL RPC 模式；当你需要构建多客户端并发接入、独立生命周期管理的远程会话服务时，才应选用本章的三包体系。

## 16.9 本章小结与阅读打卡

**本章要点**
- **四层职责清晰拆分**：远程会话协议由 v8 Chord RPC 信封、严格 CBOR 子集（定长、禁 tag、唯一字符串键）、64 KiB 分块增量分帧与可插拔字节传输层组成，既防粘包拆包也防大帧内存耗尽。
- **三重围栏防过期请求**：通过 `serverId + sessionId + attachmentId` 校验，拦截进程重启或会话切换后滞留的旧请求，避免状态污染。
- **显式连接生命周期与传输安全边界**：`Client` 不后台静默重连，认证与背压由传输层（Unix socket 权限或 TLS/WebSocket 握手）负责，`Server` 与 `SessionRouter` 专注握手超时、按连接串行路由和会话去重打开。

**源码阅读打卡**
- `packages/protocol/src/protocol.ts`：通读 v8 `ClientMessage`、`ServerMessage` 与 `RpcTarget` 的 TypeBox Schema 定义。
- `packages/server/src/session-router.ts`：查看 `runForClient()` 串行链、`openingSessions` 去重与 `requireAttachment()` 围栏校验。

**下一章预告**
当会话和请求跨进程、跨客户端流转之后，如何追踪每一次模型调用、工具执行与路由耗时而不绑定特定监控厂商？**第 17 章（pi-telemetry：显式上下文的可观测性契约）**将拆解 Pi 的厂商中立遥测接口、显式父子 Span 传递与编译期类型化 Schema。

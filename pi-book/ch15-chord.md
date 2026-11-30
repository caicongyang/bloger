# 第 15 章 chord：插件、服务与增量状态框架

> 本章对应 `packages/chord/`（`@earendil-works/chord` v0.85.1）。虽然它位于 Pi 的 monorepo 中，但本身不依赖任何其他 Pi 工作区包，仅依赖 `esbuild`；反过来，Pi 中有 5 个核心包直接依赖它：`@earendil-works/pi-coding-agent`、`@earendil-works/pi-agent-core`、`@earendil-works/pi-protocol`、`@earendil-works/pi-client` 和 `@earendil-works/pi-server`。

---

## 15.1 为什么 Pi 需要 `@earendil-works/chord`

### 问题

当一个 AI 编码代理从“单进程本地 CLI”演进到“可插拔、多端协同、支持远程会话宿主”的架构时，会同时遇到四类耦合难题：

1. **同一功能跨环境拆分**：一个插件往往既要在后台 Session Worker 中执行工具和读写状态，又要在终端 TUI 或远程 WebUI 中注册命令和渲染界面。如果把两部分硬塞在同一个模块里，UI 进程会拖入后端依赖，跨进程部署也无从谈起。
2. **初始化顺序与热重载脆弱**：多个插件互相依赖彼此提供的能力时，手写事件总线或全局单例容易出现启动顺序错乱、循环依赖、清理遗漏；重载一个插件时，所有持有旧引用的消费者还会全部失效。
3. **取消信号与请求元信息隐式漂移**：在异步调用链里，如果靠全局变量或隐式上下文传递取消信号、权限或追踪信息，一旦跨越进程边界或进入清理逻辑，就很难判断“谁取消了谁”。
4. **高频流式状态同步带宽爆炸**：Agent 的输出文本和消息列表每秒可能更新几十次。如果每次状态变化都把整个 JSON 对象重新序列化发送给客户端，网络和渲染开销会迅速失控。

### 具体场景：5 个工作区包的分工

在 Pi 仓库中，5 个包各自使用了 Chord 的不同子模块（对应 `packages/chord/package.json` 的 5 个导出入口）：

| 工作区包 | 使用的 Chord 能力 | 解决的具体问题 |
|---|---|---|
| `packages/agent` | `Context`、`ContextKey`、`JsonValue`、`JsonRepresentation` | 在 Agent Harness 中显式传递取消信号与会话元信息 |
| `packages/protocol` | `JsonValue`、`isJsonValue` | 在 CBOR 协议边界校验严格 JSON 载荷 |
| `packages/client` | `RemoteServiceTransport`、`ServiceStateDecoder`、`$chord.service` 控制调用 | 把远端服务订阅和增量状态解码接入客户端连接 |
| `packages/server` | `ServiceCall`、`decodeServiceControlCall`、`ServiceStateEncoder`、`RemoteServiceErrorCode` | 在服务端路由服务调用并将状态更新编码后推送给客户端 |
| `packages/coding-agent` | `FacetHost`、`defineFacet`、`defineService`、`replicatedState`、`@earendil-works/chord/bundler`、`@earendil-works/chord/node` | 组织实验性插件的 Session/TUI 切面、打包隔离加载与热重载 |

### 解决方案

`@earendil-works/chord` 把上述四类问题收敛为一套互相关联的通用运行时原语：

- **Facet 与 FacetHost**：同步声明依赖图，拓扑排序激活，逆序释放资源，并支持按切面打包和热重载。
- **Service（singleton / keyed）**：用类型安全的令牌解耦提供者与消费者，通过稳定代理句柄屏蔽重载与断连。
- **显式 Context（`@earendil-works/chord/context`）**：Go 风格不可变上下文链，统一承载取消信号与类型安全键值对。
- **Delta 与 ReplicatedState（`@earendil-works/chord/delta`）**：基于 Proxy 的 flush-time 差分追踪与路径压缩编码，把高频 JSON 状态变更压缩为紧凑补丁。
- **传输无关的远程服务边界**：只定义服务调用、订阅快照和错误码的严格 JSON 语法，把分帧、编码和网络传输完全留给上层协议（即第 16 章的 `pi-protocol` / `pi-client` / `pi-server`）。

---

## 15.2 核心原语：Plugin、Facet 与 Service

### 1. 用 Facet 把插件切分到不同进程

**问题**：以仓库内置示例 `packages/coding-agent/examples/plugins/pi-example-plugin/` 为例，这个插件需要做两件事——在后台会话工作进程中维护激活计数并提供 `greet` 方法，同时在终端界面中注册 `/hello` 斜杠命令。如果只有一个入口文件，TUI 进程和 Session Worker 就无法分别加载各自需要的代码。

**方案**：Chord 将一个插件按运行环境拆分为多个 **Facet（切面）**。每个切面通过 `defineFacet({ id, setup(env) })` 定义：

- `src/contract.ts`：定义共享的服务令牌 `ExampleFacetService`（纯类型与 ID，不含实现）。
- `src/session.ts`：会话侧切面，调用 `env.provide(ExampleFacetService, ...)` 提供服务实现。
- `src/tui.ts`：终端侧切面，调用 `env.use(ExampleFacetService)` 和 `env.use(SlashCommands)` 消费服务。

**为什么 `setup(env)` 必须是同步的？**

`FacetKernel.#setupFacet()`（位于 `packages/chord/src/facets/host.ts`）会检查 `setup` 的返回值，只要检测到 `isPromiseLike(result)` 就会立即抛出 `Facet <id> setup must be synchronous`。这是刻意为之的约束：

1. 所有切面在 `setup` 阶段只做声明（`provide` / `provideMany` / `use` / `observe` / `onActivate` / `own`），不做任何异步 I/O。
2. `FacetHost` 一次性收集完所有切面的“提供清单”和“依赖清单”，在真正执行任何业务初始化前，用 `validateFacets()` 和 `topologicalOrder()` 验证整个依赖图：
   - 检测空 ID、重复 Facet ID、重复提供同一服务；
   - 检测 singleton 与 keyed 模式冲突；
   - 检测循环依赖（报错 `Facet dependency cycle: ...`）；
   - 计算拓扑排序，确保**提供者先于消费者激活**。
3. 真正的异步初始化放进 `env.onActivate(async () => ...)`；清理逻辑放进 `env.own(cleanup)` 或 `env.onDeactivate(cleanup)`（两者在 `FacetKernel` 内部都注册到 `lifecycle.own`），销毁时按**激活的严格逆序**执行。

### 2. 切面打包与无缓存隔离加载

在 Node 环境下，Chord 提供了两个专用子入口：

- `@earendil-works/chord/bundler`：`bundleFacetPackage()` 读取插件的 `package.json`（包括 `chord.facets` 映射和 `peerDependencies`），调用 `esbuild` 把每个切面打成独立的 CommonJS 文件（`.cjs`），将 `peerDependencies` 外部化，并输出带 SHA-256 完整性校验的 `chord-facets.json` 清单。构建过程先写入临时目录再整体替换，避免加载器读到半成品。
- `@earendil-works/chord/node`：`createFacetBundleLoader()` 在 `load()` 时先校验 SHA-256，再用 `node:vm` 的 `compileFunction` 直接编译执行 CommonJS 代码，**不把插件塞进 Node 的 `require.cache` 或 ESM 模块缓存**。配合 `FacetHost.reload(newFacets)`：
  1. 宿主在后台同步 `setup` 新切面，并校验新旧切面的 `requires`/`provides` 形状一致（`sameFacetShape`）；
  2. 先激活新切面，再把单例槽位（`ServiceSlot`）原子切换到新实现（远程服务则调用 `RemoteServiceProvider.replace()`）；
  3. 停用旧切面并释放其 `LoadedFacets`，旧代码即可被垃圾回收，整个过程消费者持有的句柄不会断开。

### 3. Service：类型安全令牌、单例与键控实例

**问题**：如果插件之间直接互相传递普通对象引用，一旦提供者重载、断连或需要跨进程通信，消费者手里拿到的就是过期的死对象，或者不小心传入了无法序列化的函数与类实例。

**方案**：Chord 用 `defineService<T>(id, options?)` 创建服务令牌 `Service<T>`：

```ts
import { type Context, defineService, type ReplicatedState } from "@earendil-works/chord";

export interface CounterService {
	readonly count: ReplicatedState<{ value: number }>;
	increment(delta: number, context: Context): Promise<number>;
}

// 1. 默认 local: false（可远程暴露），编译期受 RemoteServiceContract<T> 约束
export const CounterService = defineService<CounterService>("demo.counter");

// 2. 仅限进程内使用的本地服务，允许任意 JS 契约（如回调、类实例）
export const LocalBus = defineService<{ emit(fn: () => void): void }>("demo.local-bus", {
	local: true,
});
```

这里有三个关键设计点：

1. **命名空间保护**：`defineService` 禁止空 ID，也禁止以 `$chord.` 开头（留给 Chord 内部控制协议 `$chord.service`）。
2. **编译期 + 运行期契约检查**：当 `local` 为 `false`（默认）时，`RemoteServiceContract<T>` 会在 TypeScript 编译期检查每个成员——只允许两种成员：
   - `ReplicatedState<TValue>`（值必须是严格 JSON）；
   - `(...args: [...JsonArgs, Context]) => Promise<JsonResult | void>`（最后一个参数必须是 `Context`，入参和返回值必须是严格 JSON）。
   运行期 `classifyRemoteServiceImplementation()` 会再次校验实现对象的所有自身数据属性，不合法直接抛出 `TypeError`。
3. **Singleton（单例）vs Keyed（键控多实例）**：

| 维度 | Singleton（单例服务） | Keyed（键控多实例服务） |
|---|---|---|
| 提供方式 | `env.provide(Service, impl)` | `const spawner = env.provideMany(Service); const close = spawner.spawn(key, impl);` |
| 消费方式 | `const svc = env.use(Service)` | `env.observe(Service, (instance, ctx) => ...)` |
| 典型用途 | 全局配置、模型列表、斜杠命令注册表 | 动态创建和销毁的会话、工作节点、子任务 |
| 实例寻址 | 无地址（唯一提供者） | `ServiceInstanceAddress = { key: string, generation: number }` |
| 生命周期表现 | 消费者拿到由 `ServiceSlot` 包装的稳定代理句柄，重载时无感切换 | 每次 `spawn` 递增 `generation`；调用 `close()` 时，消费者回调收到的 `ctx.abortSignal` 自动触发中止 |

注意 `generation` 的作用：如果 key 为 `"session-1"` 的旧实例关闭后，又新创建了同名 `"session-1"` 实例，新实例的 `generation` 会从 `1` 变成 `2`。如果消费者迟发了一个指向旧实例的调用，服务端 `RemoteServiceProvider.#resolveInstance()` 会比对 `generation`，直接返回 `RemoteServiceError("service_stale_instance")`，避免误操作新实例。

---

## 15.3 Go 风格显式 Context（`@earendil-works/chord/context`）

### 问题

在 Node.js 中，很多人习惯用 `AsyncLocalStorage` 隐式传递请求上下文。但在 Chord 面对的场景中，隐式上下文有三个痛点：

1. **取消边界模糊**：当一个 keyed 服务实例关闭，或用户按下中断键取消一次 RPC 调用时，底层清理逻辑（如关闭文件、发送取消回报）往往仍需要执行，不能被同一个隐式取消信号一起杀死。
2. **跨进程无法隐式延续**：一旦调用跨过 RPC 边界进入另一个进程，调用方的 `AsyncLocalStorage` 不会自动带过去，必须显式提取并重新构造。
3. **类型不安全与命名污染**：全局共享的 Map 容易出现键名冲突或类型断言错误。

### 具体追踪：一次带取消与清理的调用链

假设顶层收到一个用户输入请求，要求最多执行 5 秒，并且携带当前调用方标识；如果超时取消，仍然要执行收尾清理：

```ts
import {
	awaitWithContext,
	BACKGROUND_CONTEXT,
	createContextKey,
	withAbortSignal,
	withCancel,
	withContextValue,
	withoutAbortSignal,
} from "@earendil-works/chord/context";

// 1. 创建类型安全的 ContextKey（底层是唯一 Symbol，不会碰撞）
const CallerKey = createContextKey<string>("demo.caller");

// 2. 从根上下文派生，挂载值与超时信号（原上下文不可变）
const baseCtx = withContextValue(CallerKey, "tui-client-1", BACKGROUND_CONTEXT);
const timeoutCtx = withAbortSignal(AbortSignal.timeout(5_000), baseCtx);

// 3. 再派生一个可手动取消的子上下文，父子信号通过 AbortSignal.any() 自动联动
const { context: callCtx, cancel } = withCancel(timeoutCtx);

try {
	// awaitWithContext 在取消时立刻 reject 等待者，不强行中断底层 promise
	await awaitWithContext(runRemoteWork(callCtx), callCtx);
} finally {
	cancel();
	// 4. 剥离取消信号但保留 CallerKey 等元信息，供必须完成的清理操作使用
	const cleanupCtx = withoutAbortSignal(callCtx);
	await flushAuditLog(cleanupCtx);
}
```

### 解决方案与实现要点

`packages/chord/src/context/index.ts` 的实现非常克制，只有 121 行，核心设计如下：

- **两个空根上下文**：`BACKGROUND_CONTEXT` 用于顶层真实起点；`TODO_CONTEXT` 用于占位，提醒后续替换为调用方传入的上下文。
- **不可变链表**：每次调用 `withContextValue(key, value, parent)` 都创建一个新的 `ContextValue` 节点指向 `parent`。读取 `ctx.value(key)` 时沿链向上比对 `key.token`（`Symbol`），找到即返回，不影响父节点或兄弟节点。
- **组合取消信号**：`abortSignal` 本质上也是一个内部私有键 `ABORT_SIGNAL_CONTEXT_KEY`。`withAbortSignal(signal, ctx)` 会用标准的 `AbortSignal.any([parentSignal, signal])` 把父信号和新信号合并，因此父上下文取消会自动级联到所有子上下文，而子上下文取消不会波及父上下文。
- **独立子入口**：`context` 的 API 放在 `@earendil-works/chord/context` 而不是包根路径，避免 `withCancel`、`BACKGROUND_CONTEXT` 等通用名称污染主入口命名空间。

---

## 15.4 副本状态与 JSON Delta（`@earendil-works/chord/delta`）

### 问题

假设 Agent 正在流式生成一段 50 KB 的终端日志，每收到 20 字节就刷新一次状态。如果直接把整个 `{ output: "...50KB...", count: 42 }` 发给远端消费者：

- 每次更新都要传输 50 KB，100 次更新就是 5 MB；
- 如果用常规 JSON Patch（RFC 6902），它没有原生的“字符串追加”和“头部截断”操作，依然要把整个 50 KB 字符串放进 `replace` 载荷里；
- 如果消费端直接原地修改状态对象，UI 框架（如需要不可变快照比对的视图）就无法安全地保留历史版本。

### 具体追踪：从 JSON 快照到 `Op` 再到 `WireOp`

下面用一段真实的执行轨迹，看 `track()`、`encoder()`、`decoder()` 和 `applyImmutable()` 如何协作。

**第 1 步：初始化并产出基线快照（Base Batch）**

```ts
import { applyImmutable, decoder, encoder, track } from "@earendil-works/chord/delta";

const tracker = track({ output: "", count: 0, logs: [] as string[] });
const enc = encoder();
const dec = decoder();

// 首次 flush 永远返回单个 ["r", value] 完整替换操作
const batch1 = tracker.flush();
// batch1:
// [["r", { output: "", count: 0, logs: [] }]]

const wire1 = enc.encode(batch1);
// wire1 与 batch1 相同，且 ["r", ...] 会重置编解码器的路径字典
let replica = applyImmutable(undefined, dec.decode(wire1));
```

**第 2 步：增量修改与首次路径传输**

```ts
tracker.state.output += "hello ";
tracker.state.count += 1;
tracker.state.logs.push("init");

const batch2 = tracker.flush();
// batch2 (Decoded Op[]):
// [
//   ["a", ["output"], "hello "],
//   ["s", ["count"], 1],
//   ["p", ["logs"], 0, 0, ["init"]]
// ]

const wire2 = enc.encode(batch2);
// 路径首次出现时直接内联，避免为只写一次的路径浪费字典定义：
// [
//   ["a", ["output"], "hello "],
//   ["s", ["count"], 1],
//   ["p", ["logs"], 0, 0, ["init"]]
// ]

const nextReplica = applyImmutable(replica, dec.decode(wire2));
// replica 仍然保持 { output: "", count: 0, logs: [] } 不变；
// nextReplica 为 { output: "hello ", count: 1, logs: ["init"] }
replica = nextReplica;
```

**第 3 步：滚动窗口截断 + 第二次使用路径触发字典驻留**

```ts
// 模拟有界日志窗口：裁掉前 6 个字符，再追加新内容
tracker.state.output = tracker.state.output.slice(6) + "world\n";

const batch3 = tracker.flush();
// diffString() 通过 overlap() 检测到旧后缀与新前缀重叠，生成 t + a：
// [
//   ["t", ["output"], 6],
//   ["a", ["output"], "world\n"]
// ]

const wire3 = enc.encode(batch3);
// 1. ["output"] 第二次被显式引用，encoder 发射 ["#", 0, ["output"]] 定义路径 ID 0；
// 2. 紧接着的 "a" 与前一条 "t" 路径相同，直接省略路径变成短元组 ["a", "world\n"]：
// [
//   ["#", 0, ["output"]],
//   ["t", 0, 6],
//   ["a", "world\n"]
// ]

replica = applyImmutable(replica, dec.decode(wire3));
// replica 现在为 { output: "world\n", count: 1, logs: ["init"] }
```

### 解决方案与设计细节

1. **6 种解码操作 `Op`**：
   - `["r", value]`：整值替换（基线恢复点，也是重置路径字典的边界）。
   - `["s", path, value]`：设置属性或数组元素。
   - `["d", path]`：删除对象属性（在 Proxy 上赋值 `undefined` 等价于 `delete`）。
   - `["a", path, text]`：向字符串末尾追加文本。
   - `["t", path, count]`：从字符串头部移除 `count` 个 UTF-16 码元。
   - `["p", path, index, remove, items]`：对数组执行 splice。
2. **Flush-time 差分，不留历史日志**：`track()` 的 Proxy 只在脏树（`DirtyNode`）里标记被改过的路径，直到调用 `flush()` 时才拿当前值与 `baseline` 做差分。如果在一次 `flush()` 前对同一字段写了 10 次，最终只产出 1 条操作。
3. **针对 V8 的细节优化**：在 `diffString()` 中，判断是否纯追加用的是 `after.slice(0, before.length) === before` 而不是 `after.startsWith(before)`。源码注释明确说明了原因：连续 `s += chunk` 会产生 V8 的 cons string，`startsWith` 会逐字符遍历，而 `slice ===` 会一次性扁平化并走 `memcmp`（实测 200 KB 字符串每次追加 8 字节，耗时从 845 us 降到 42 us）。
4. **结构共享的不可变应用**：`applyImmutable()` 只沿变更路径浅拷贝沿途容器（`copyContainers`），未变更的子树直接复用引用，既保护了旧版本快照，又避免了整树深拷贝。
5. **面向不可信输入的安全防线**：
   - `RESERVED_SEGMENTS` 拦截 `__proto__`、`constructor`、`prototype`，写入属性时使用 `Object.defineProperty` 而不是普通赋值，防止原型链污染或触发继承的 setter；
   - `assertIndexInRange()` 禁止稀疏数组越界写入（例如拒绝 `["s", ["xs", 4294967290], 1]` 这种内存耗尽攻击）。
6. **`ReplicatedState` 与序号一致性**：
   - 提供端通过 `env.replicatedState(initial)`（底层为 `MutableReplicatedStateImpl`）修改 `.state` 后调用 `.publish(context)`，每次有变更时内部 `#sequence` 严格加 1；
   - 消费端（`ReplicatedStateReplica`）要求更新序号必须严格等于 `previous + 1`。一旦发现序号断层，立即清空本地状态并抛错，等待重新全量水合（`hydrate`）；
   - 网络传输时，每个订阅由 `createServiceStateEncoder()` / `createServiceStateDecoder()` 为**每个实例的每个状态成员**维护独立的 Delta 路径字典，并在 `replaced` / `unavailable` / `closed` 时自动重置或清理。

---

## 15.5 远程服务传输解耦：衔接 `pi-protocol` / `pi-client` / `pi-server`

### 问题

如果 Chord 直接把 WebSocket、Unix Socket 或 CBOR 写死在框架内部，那么：

- 同进程测试、Worker 线程通信、本地 Unix Socket 和远端浏览器 WebSocket 都要各自魔改框架；
- 协议版本演进、认证握手、会话路由和背压策略会和插件模型纠缠在一起。

### 解决方案：契约归 Chord，传输归协议层

Chord 把远程服务拆成“**逻辑语义层**”与“**传输适配层**”，两者之间只通过严格 JSON 契约交接：

1. **固定控制协议 `$chord.service`**：
   - `createServiceCatalogueCall()`：查询远端暴露了哪些服务及其模式（`singleton` / `keyed`）。
   - `createServiceSubscribeCall(subscriptionId, serviceId, mode)`：建立订阅，返回初始 `ServiceSubscriptionSnapshot`（所有状态成员的初始 `["r", value]` 快照）。
   - `createServiceUnsubscribeCall(subscriptionId)`：取消订阅并释放资源。
2. **消费端接口 `RemoteServiceTransport`**：
   只需要实现 `invoke(call, context)` 和 `subscribe(serviceId, mode, listener, context)` 两个方法。
   - 在单进程内部，`FacetKernel` 使用内置的 `createLoopbackServiceTransport(provider)` 直接回环，保证本地远程服务与真正跨进程服务语义一致；
   - 在跨进程场景下，`@earendil-works/pi-client` 的 `Client` 实现这套传输：发出 `$chord.service` 控制调用，收到服务端事件后用 `parseWireServiceProviderUpdate()` 校验，再交给每个订阅专属的 `ServiceStateDecoder` 还原成解码后的 `ServiceProviderUpdate`。
3. **提供端入口 `createRemoteServiceEndpoint(provider)`**：
   封装了 `$chord.service` 控制调用的分发、订阅激活与清理。`@earendil-works/pi-server` 的 `Server` 与 `SessionRouter` 收到客户端的 `RequestEnvelope` 后，调用 `parseServiceCall()` 校验载荷，用 `decodeServiceControlCall()` 识别控制调用，路由到对应服务端或会话提供者，并用 `createServiceStateEncoder()` 把状态更新编码后通过 `ServiceEventEnvelope` 推回客户端。
4. **跨边界错误码 `REMOTE_SERVICE_ERROR_CODES`**：
   定义了 8 个标准错误码（`service_not_allowed`、`service_not_found`、`service_mode_mismatch`、`service_member_not_found`、`service_member_mismatch`、`service_instance_not_found`、`service_stale_instance`、`service_invalid_value`），协议层可以无损透传这些错误而不泄露内部堆栈。

至于这些严格 JSON 消息如何封装进 CBOR 信封、如何做 4 字节长度分帧、如何处理握手与多会话路由，正是下一章（第 16 章）要解决的问题。

---

## 15.6 架构总览与最小可运行示例

### 架构总览

```mermaid
flowchart LR
  subgraph HostA["提供者宿主 (如 Session Worker / Server)"]
    FA["Facet A (setup / provide)"]
    MS["MutableReplicatedState"]
    DT["Delta Tracker (flush -> Op[])"]
    RP["RemoteServiceProvider"]
    EP["RemoteServiceEndpoint"]
    SE["ServiceStateEncoder (Op[] -> WireOp[])"]
    FA --> MS
    MS --> DT
    FA --> RP
    DT --> RP
    RP --> EP
    EP --> SE
  end

  subgraph Wire["传输适配层 (如 pi-protocol / pi-client / pi-server)"]
    TR["CBOR / 分帧 / Unix Socket 或 Loopback"]
  end

  subgraph HostB["消费者宿主 (如 TUI / WebUI / Client)"]
    SD["ServiceStateDecoder (WireOp[] -> Op[])"]
    RT["RemoteServiceTransport"]
    RB["RemoteServiceBinding"]
    RS["ReplicatedStateReplica (applyImmutable)"]
    FB["Facet B (use / observe)"]
    SD --> RT
    RT --> RB
    RB --> RS
    RB --> FB
  end

  SE --> TR
  TR --> SD
```

### 最小可运行 TypeScript 示例

以下示例全部使用 `@earendil-works/chord`、`@earendil-works/chord/context` 的真实导出，演示在同一个 `FacetHost` 中定义服务、发布 `ReplicatedState`、消费服务与热重载的完整闭环：

```ts
import {
	type Context,
	createFacetHost,
	defineFacet,
	defineService,
	type ReplicatedState,
} from "@earendil-works/chord";
import { BACKGROUND_CONTEXT, withCancel } from "@earendil-works/chord/context";

// 1. 定义跨切面共享的服务契约
interface ProgressService {
	readonly status: ReplicatedState<{ step: string; done: number }>;
	advance(step: string, context: Context): Promise<number>;
}

const ProgressService = defineService<ProgressService>("demo.progress");

// 2. 提供者切面：维护可复制状态并暴露方法
const workerFacet = defineFacet({
	id: "demo/worker",
	setup(env) {
		const status = env.replicatedState({ step: "idle", done: 0 });
		env.provide(ProgressService, {
			status,
			async advance(step, context) {
				if (context.abortSignal?.aborted) {
					throw new Error("cancelled");
				}
				status.state.step = step;
				status.state.done += 1;
				status.publish(context);
				return status.value.done;
			},
		});
	},
});

// 3. 消费者切面：通过稳定句柄订阅状态并调用方法
const uiFacet = defineFacet({
	id: "demo/ui",
	setup(env) {
		const progress = env.use(ProgressService);
		env.onActivate(async () => {
			// 注册到 env.own，切面停用时自动取消订阅
			env.own(
				progress.status.subscribe((value, _ctx, delivery) => {
					console.log(`[${delivery.kind} #${delivery.sequence}]`, value);
				}),
			);

			const { context, cancel } = withCancel(BACKGROUND_CONTEXT);
			try {
				await progress.advance("indexing", context);
				await progress.advance("ready", context);
			} finally {
				cancel();
			}
		});
	},
});

// 4. 启动宿主：自动校验依赖图，先激活 demo/worker，再激活 demo/ui
const host = await createFacetHost({
	facets: [uiFacet, workerFacet],
});

// 5. 退出时按逆序停用（先 demo/ui，再 demo/worker）
await host.dispose();
```

---

## 15.7 本章小结与阅读打卡

### 核心要点

1. **同步声明 + 拓扑装配**：`defineFacet` 强制 `setup(env)` 同步执行，让 `FacetHost` 在激活前就能完成依赖图校验、循环检测、拓扑激活与逆序清理，并支持保持服务句柄不断开的原子热重载。
2. **显式上下文与不可变增量状态**：`@earendil-works/chord/context` 用不可变链与 `AbortSignal.any()` 显式管理取消和元信息；`@earendil-works/chord/delta` 用 Proxy 脏树与路径字典压缩把高频 JSON 变更（含字符串追加/头部截断与数组 splice）变成紧凑、安全的补丁流。
3. **协议无关的远程边界**：Chord 只定义严格 JSON 契约、`$chord.service` 控制调用和 8 个标准错误码，将分帧、序列化和连接管理完全解耦给外层传输适配器。

### 推荐打开的两份源码

- `packages/chord/src/facets/host.ts`：重点阅读 `FacetKernel.activate()`、`reload()` 和 `topologicalOrder()`，看宿主如何在一次启动或热重载中保证原子性与逆序清理。
- `packages/chord/src/delta/index.ts`：重点阅读 `diffString()`、`walkDirty()`、`applyImmutable()` 和 `encoder()`/`decoder()`，看如何兼顾字符串滚动窗口性能与路径防注入安全。

### 下一章预告

本章中，Chord 已经把远程服务抽象成了严格 JSON 的 `ServiceCall`、`ServiceSubscriptionSnapshot` 和 `ServiceProviderUpdate`，但它刻意不关心“这些 JSON 怎样变成字节流在 socket 上可靠传输”。**第 16 章**将深入 `@earendil-works/pi-protocol`、`@earendil-works/pi-client` 和 `@earendil-works/pi-server`，看 Pi 如何用四层协议栈（v8 协议信封、严格 CBOR 子集、64 KiB 增量分帧与可插拔字节传输）把 Chord 服务真正跑在多客户端、多会话的远程进程之间。

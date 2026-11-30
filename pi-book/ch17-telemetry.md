# 第 17 章 pi-telemetry：显式、厂商中立的可观测性契约

> 本章对应 `packages/telemetry/`（`@earendil-works/pi-telemetry`）。它只定义遥测契约、类型化 schema、no-op 实现、内存参考实现和适配器一致性测试套件，不内置 exporter，也不绑定 OpenTelemetry、Sentry 或任何特定后端。

## 17.1 五个基础术语

| 术语 | 含义 |
|---|---|
| Span（跨度） | 一段有明确开始与结束的操作记录，例如一次模型请求或一次工具执行 |
| Attribute（属性） | 附着在 span 上的键值事实，例如 `provider`、模型名或 token 数量 |
| Event（事件） | span 执行期间发生的瞬时节点，例如缓存命中或开始重试 |
| Status（状态） | 操作结果，当前契约使用 `{ status: "ok" }` 或 `{ status: "error", error?: { name, message } }` |
| Context（上下文） | 决定新创建的 span 挂载到调用树中哪个父节点下面 |

核心设计原则：**遥测是被动诊断数据，不是业务状态**。即使遥测后端抛错、丢数据或收到不可读取的属性对象，也不能阻止或改变业务代码本身的执行结果。

## 17.2 两个核心接口

```ts
export interface TelemetryContext {
  startSpan<T>(
    options: SpanOptions,
    callback: (span: TelemetrySpan) => T | Promise<T>,
  ): Promise<T>;
}

export interface TelemetrySpan extends TelemetryContext {
  addEvent(name: string, attributes?: SpanAttributes): void;
  setAttributes(attributes: SpanAttributes): void;
  setStatus(status: SpanStatus): void;
}
```

`startSpan` 采用**回调包裹生命周期**的设计，而不是把 `span.end()` 暴露给调用方。这样做可以避免业务代码提前 `return` 或抛异常时忘记关闭 span。

适配器在实现 `startSpan` 时必须满足**同步进入回调、再返回 Promise**（即在 `startSpan` 返回前就同步调用一次 `callback(span)`，且只调用一次），并让 span 一直保持打开，直到返回值或 Promise settled（成功兑现或失败拒绝）：

```ts
return telemetry.startSpan(
  { name: "example.account.load", attributes: { accountId } },
  async (span) => {
    const account = await readAccount(accountId);
    span.setAttributes({ found: account !== undefined });
    return account;
  },
);
```

状态判定规则：
- 回调正常完成且未显式调用 `setStatus()`：自动记录为 `{ status: "ok" }`。
- 回调同步抛错或返回 rejected Promise：若未显式设置状态，自动记录为 `{ status: "error", error: { name, message } }`，并**原样**把同一个错误对象拒绝给调用方。
- 业务上用普通返回值表示的“可预期失败”（例如返回 `{ ok: false }`），契约不会自动推断为错误，需显式调用 `span.setStatus({ status: "error" })`。

## 17.3 显式父子传递，而非隐式全局上下文

`TelemetrySpan` 继承自 `TelemetryContext`，因此子操作直接通过父 `span.startSpan(...)` 创建：

```ts
return telemetry.startSpan({ name: "parent" }, async (parent) => {
  return parent.startSpan({ name: "child" }, async (child) => {
    child.addEvent("cache.lookup", { hit: false });
    return performWork();
  });
});
```

```mermaid
flowchart TD
  R["根 TelemetryContext"] --> P["parent span"]
  P --> C1["child span: cache lookup"]
  P --> C2["child span: provider request"]
```

许多传统遥测库依赖**隐式环境上下文（ambient context）**——例如 Node.js 的 `AsyncLocalStorage` 或全局“当前 span”变量——让深层函数不用传参就能自动挂到父 span 下。但隐式上下文在跨运行时（浏览器、Worker、不同调度器）或复杂并发流中容易串线或失效。因此 Pi 的公共契约选择**显式传递父 context**；第三方适配器仍可在内部同步激活自己后端的隐式上下文，但 Pi 各个包之间始终只依赖显式参数。

## 17.4 原子失败与被动性保证

**问题**：业务代码传入的 `attributes` 可能在极端情况下不可读取（例如带有抛错 getter 的 `Proxy` 对象），或者某个后台任务在父 span 已经结束后才延迟调用 `parent.startSpan(...)`。如果遥测层因此抛出异常，或者记录出残缺数据，就会破坏业务执行或污染调用树。

**方案**：以 `packages/telemetry/src/memory.ts` 为参考，适配器必须满足以下被动性与容错规则：

1. **已结束父 span 自动降级**：如果父 span 已经 `settled`，再调用 `parent.startSpan(...)` 不会报错，而是直接委托给 `NOOP_TELEMETRY_CONTEXT.startSpan(options, callback)`，让业务回调照常运行且不产生孤儿 span。
2. **启动期拷贝失败自动降级**：创建 span 时若读取 `options.attributes` 抛错（例如遇到异常 `Proxy`），同样直接降级到 `NOOP_TELEMETRY_CONTEXT` 执行业务回调，绝不中断业务。
3. **记录方法严格被动且原子**：`addEvent()`、`setAttributes()`、`setStatus()` 均为同步、无返回值且绝不抛错的方法；`setAttributes()` 会先拷贝合并再一次性替换，若读取传入属性中途失败，原有属性保持不变（原子失败）；span 一旦 `settled`，后续的记录调用全部静默忽略。
4. **保持返回值与错误身份**：回调抛出的错误对象或返回值必须原样透传，不能被包装或替换。

### 一致性测试套件（Conformance Suite）

**一致性测试套件（conformance suite）**是一组与测试框架无关的契约测试用例，专门用来验证某个第三方适配器是否真的遵守了上述全部语义（同步进入回调、并发父子关系、事件顺序、异常透传、不可读属性容错等）。

`@earendil-works/pi-telemetry/testing` 导出 `createTelemetryAdapterConformance(createFixture)`：

```ts
import { createTelemetryAdapterConformance } from "@earendil-works/pi-telemetry/testing";

const cases = createTelemetryAdapterConformance(async () => {
  const adapter = createMyAdapter();
  return {
    context: adapter.context,
    getSpans: () => adapter.readRecordedSpans(),
    [Symbol.asyncDispose]: () => adapter.close(),
  };
});

for (const testCase of cases) {
  test(`[${testCase.group}] ${testCase.name}`, () => testCase.run());
}
```

它验证的是**遥测契约语义**，不替应用检查采样率、网络上报队列或后端凭证配置。

## 17.5 No-op 与内存参考实现

关闭遥测时使用共享的空实现：

```ts
import { NOOP_TELEMETRY_CONTEXT } from "@earendil-works/pi-telemetry";
```

`NOOP_TELEMETRY_CONTEXT` 会按契约同步执行回调并原样传递返回值和异常，但不保留任何数据，几乎零开销。

在单元测试或本地诊断中，可以直接使用从包根导出的 `InMemoryTelemetryContext`：

```ts
import { InMemoryTelemetryContext } from "@earendil-works/pi-telemetry";

const telemetry = new InMemoryTelemetryContext();
await telemetry.startSpan({ name: "demo.parent" }, async (parent) => {
  await parent.startSpan({ name: "demo.child", attributes: { attempt: 1 } }, async (child) => {
    child.addEvent("started");
    child.setAttributes({ itemCount: 3 });
  });
});

console.log(telemetry.getSpans());
```

`telemetry.getSpans()` 按 span 开始顺序返回脱离内部状态的快照数组（`readonly RecordedTelemetrySpan[]`）。上面代码的典型输出如下：

```json
[
  {
    "id": 1,
    "parentId": null,
    "name": "demo.parent",
    "attributes": {},
    "events": [],
    "status": { "status": "ok" },
    "settled": true,
    "endSequence": 2
  },
  {
    "id": 2,
    "parentId": 1,
    "name": "demo.child",
    "attributes": { "attempt": 1, "itemCount": 3 },
    "events": [{ "name": "started", "attributes": {} }],
    "status": { "status": "ok" },
    "settled": true,
    "endSequence": 1
  }
]
```

注意它记录的是确定性的数字 `id`、`parentId` 和 `endSequence`（子 span 先结束所以 `endSequence: 1`，父 span 后结束所以 `endSequence: 2`），**刻意不记录墙钟时间戳**，从而让单元测试断言完全稳定。由于内存实现没有容量上限且仅存于当前进程，它只适合测试与本地诊断，不适合直接当作生产 exporter。

## 17.6 类型化 Schema 与编译期检查

底层 `startSpan` 接口接受任意字符串名称和开放的**属性包（attribute bag，即任意键值映射 `Record<string, AttributeValue | undefined>`）**，方便适配任意后端。但直接在业务代码里手写字符串键名容易拼错。

领域包可以用 `defineTelemetrySchema()` 声明闭合词汇，再通过 `createTypedSpanStarter()` 绑定到具体的 `TelemetryContext`，获得编译期的 span 名、必填属性、枚举值与事件校验：

```ts
import {
  InMemoryTelemetryContext,
  createTypedSpanStarter,
  defineTelemetrySchema,
} from "@earendil-works/pi-telemetry";

const exampleSchema = defineTelemetrySchema({
  version: 1,
  spans: {
    "example.read": {
      description: "Read one resource",
      parents: { kind: "any" },
      startAttributes: {
        "example.resource": {
          type: "string",
          required: true,
          values: ["session", "settings"],
          cardinality: "low",
          description: "Resource kind",
        },
        "example.token": {
          type: "string",
          required: false,
          sensitive: true,
          cardinality: "high",
          description: "Optional credential identifier",
        },
      },
      endAttributes: {
        "example.found": {
          type: "boolean",
          description: "Whether the resource exists",
        },
      },
      events: {
        "cache.hit": {
          description: "Served from local cache",
          attributes: {},
        },
      },
      status: {
        default: "ok",
        errorWhen: "Reading the resource throws an I/O or validation error",
      },
    },
  },
} as const);

const telemetry = new InMemoryTelemetryContext();
const startSpan = createTypedSpanStarter(telemetry, [exampleSchema] as const);

await startSpan("example.read", { "example.resource": "session" }, async (span) => {
  span.addEvent("cache.hit");
  span.setAttributes({ "example.found": true });
});
// 编译期会报错：缺少必填属性、传入未声明属性、或 "example.resource" 不在 ["session", "settings"] 内
```

Schema 还支持丰富的元数据，供文档生成、脱敏策略和指标聚合参考：

- `values` / `elementValues`：限定字符串/数字/布尔值或其数组元素的合法字面量集合，TypeScript 会直接将其推导为联合类型。
- `cardinality: "low" | "high"`：提示后端该属性基数高低（如错误类别是低基数、适合作为指标标签；`sessionId` 是高基数、只适合作为 trace 属性）。
- `sensitive: true`：标记敏感字段，提示自定义适配器或导出管线在落盘/上报前做脱敏或过滤。
- `parents`：声明允许的父级关系，可选 `{ kind: "any" }`、`{ kind: "root_or_external" }` 或 `{ kind: "spans", spans: [...] }`。
- `UniqueTelemetrySchemas`：当向 `createTypedSpanStarter(telemetry, [schemaA, schemaB] as const)` 传入多个 schema 时，类型系统会自动检测是否存在重名的 span，若有重复则在编译期直接报错。

需要牢记：**schema 仅用于编译期类型推导与可序列化元数据描述，运行时不会自动做值校验、脱敏或导出**，数据合规策略仍由适配器与宿主应用负责。

## 17.7 在 Pi 中的实际集成（以及与 `PI_TELEMETRY` 的区别）

### Pi 内部如何使用 `pi-telemetry`

在 `packages/agent/src/harness/` 中，遥测上下文通过 Chord 的 `Context` 显式透传：

- `packages/agent/src/harness/context.ts` 定义了 `TELEMETRY_CONTEXT_KEY`，并提供 `getTelemetryContext(context)`（未配置时自动返回 `NOOP_TELEMETRY_CONTEXT`）和 `withTelemetryContext(telemetryContext, context)`。
- `packages/agent/src/harness/telemetry.ts` 声明了两套完整的类型化 schema：
  - `AI_TELEMETRY_SCHEMA`：定义 `pi.ai.request` span，记录 provider、模型、流式首包耗时、token 用量与费用等。
  - `HARNESS_TELEMETRY_SCHEMA`：定义 `pi.harness.run`、`pi.harness.turn`、`pi.harness.step`、`pi.harness.tool`、`pi.harness.hook`、`pi.harness.compaction`、`pi.harness.navigation`、`pi.harness.checkpoint`、`pi.harness.sleep`、`pi.harness.event_handler` 和 `pi.session.write` 等 span，两者合并为 `AGENT_TELEMETRY_SCHEMAS`。
- 内部调用 `startAiSpan(...)` 或 `startHarnessSpan(...)` 时，会自动从 `context` 取出父 `TelemetryContext` 启动 span，并把新 span 通过 `withTelemetryContext(span, context)` 写入子 `context` 传给下游回调，从而自然构建出完整的调用树。

### 不要与 `PI_TELEMETRY` 安装统计混淆

在 `packages/coding-agent/src/core/telemetry.ts` 中，还有一个名为 `isInstallTelemetryEnabled(settingsManager, process.env.PI_TELEMETRY)` 的函数。它控制的是 **CLI 安装统计开关**（读取环境变量 `PI_TELEMETRY` 或设置项 `enableInstallTelemetry`），与本章的 `@earendil-works/pi-telemetry` 结构化 span 追踪契约完全是两回事，阅读源码或排查配置时不要混淆。

## 17.8 本章结论

`pi-telemetry` 的设计重点是清晰划界：公共契约包规定 span 生命周期、显式父子传递与被动容错语义，领域包（如 `pi-agent-core`）通过 schema 声明词汇，宿主应用和适配器决定存储与导出策略。显式 context 让调用树一目了然，conformance suite 则把“厂商中立”落成了可自动验证的行为保证。

## 17.9 本章小结与阅读打卡

**本章要点**
- **回调托管与显式父子链**：`startSpan(options, callback)` 同步进入回调并在 settle 时自动收尾，`TelemetrySpan` 继承 `TelemetryContext`，通过显式传递父 context 避免隐式全局上下文跨运行时串线。
- **被动容错与一致性验证**：遥测是诊断数据而非业务状态，父 span 已结束或属性读取异常时自动降级到 `NOOP_TELEMETRY_CONTEXT`，并可通过 `createTelemetryAdapterConformance()` 自动校验第三方适配器。
- **编译期 Schema 与开关区分**：`defineTelemetrySchema()` 与 `createTypedSpanStarter()` 在编译期约束 span 名与属性类型（运行时不自动脱敏）；注意区分本包与 CLI 安装统计开关 `PI_TELEMETRY`。

**源码阅读打卡**
- `packages/telemetry/src/memory.ts`：阅读 `InMemoryTelemetryContext` 如何实现原子属性合并、异常降级与无时间戳的确定性快照。
- `packages/agent/src/harness/telemetry.ts`：查看 `AI_TELEMETRY_SCHEMA` 与 `HARNESS_TELEMETRY_SCHEMA` 如何为 Agent 主链路建模。

**下一章预告**
至此，Pi 底层架构与扩展基础设施已全部铺开。从下一章开始进入定制与扩展实战，**第 18 章（轻量扩展：Prompt Template、Skill、Theme 与包管理）**将介绍如何不写一行 TypeScript，先用静态模板、按需 Skill、主题配置和 Pi Package 解决大多数团队定制需求。

# 第 4 章 pi-ai：统一多 Provider 的 LLM 抽象

> 本章聚焦 `packages/ai/`。它只负责“怎样调用模型”，不执行工具，也不管理 coding-agent 会话。

## 4.1 先区分 Provider 与 API

这两个术语在多模型系统中很容易混用：

- **Provider** 是运行时服务单元，例如 Anthropic、OpenAI、OpenRouter。它拥有模型目录、鉴权方式和调用行为。
- **API** 是线上协议族，例如 `anthropic-messages`、`openai-responses`、`openai-completions`。多个 Provider 可以共用同一种 API。

例如 Groq、xAI 和不少私有网关都可以复用 OpenAI-compatible 协议，但它们仍是不同 Provider。Pi 因此把“服务商配置”和“协议转换”分开。

```mermaid
flowchart LR
  Caller["Agent 或 SDK"] --> Models["Models collection"]
  Models --> Provider["Provider (catalog / auth / dispatch)"]
  Provider --> API["API implementation (wire conversion)"]
  API --> HTTP["SDK / fetch / stream"]
  HTTP --> Remote["模型服务"]
```

## 4.2 最小可运行例子

```ts
import { createModels, type Context } from "@earendil-works/pi-ai";
import { anthropicProvider } from "@earendil-works/pi-ai/providers/anthropic";

const models = createModels();
models.setProvider(anthropicProvider());

const model = models.getModel("anthropic", "claude-sonnet-4-6");
if (!model) throw new Error("Model not found");

const context: Context = {
  systemPrompt: "Answer concisely.",
  messages: [{ role: "user", content: "Hello", timestamp: Date.now() }],
};

const stream = models.streamSimple(model, context);
for await (const event of stream) {
  if (event.type === "text_delta") process.stdout.write(event.delta);
}

const message = await stream.result();
```

`AssistantMessageEventStream` 同时是异步可迭代对象和最终结果容器。调用方可以逐增量更新 UI，最后再取得权威的完整 `AssistantMessage`。

## 4.3 Context 的真实边界

当前 `Context` 只有三个字段：

```ts
interface Context {
  systemPrompt?: string;
  messages: Message[];
  tools?: Tool[];
}
```

`thinkingLevel` 不在 `Context` 中。`SimpleStreamOptions` 的对应字段名是 `reasoning`；Agent 会把自身状态中的 `thinkingLevel` 映射成这个调用选项再传给 `streamSimple()`。这个区别很重要：Context 是可序列化的对话材料，调用选项是本次请求策略。

`Message` 是三种 LLM 可识别消息的判别联合：

- `UserMessage`
- `AssistantMessage`
- `ToolResultMessage`

coding-agent 的 `bashExecution`、`custom`、`branchSummary` 等消息不属于 pi-ai。它们必须先在上层转换为这三种消息，或被过滤掉。

## 4.4 事件协议

一次成功流会先发 `start`，中间按内容块依次发送增量事件，最后以 `done` 结束；如果在真正开始生成前就发生请求装配或鉴权失败，流也可以在没有 `start` 的情况下直接以 `error` 终止。进入流式生成后的异常或中止同样以 `error` 结束。

```text
[请求装配失败] ──► error (reason: "error" | "aborted")

start
├─ text_start → text_delta* → text_end
├─ thinking_start → thinking_delta* → thinking_end
├─ toolcall_start → toolcall_delta* → toolcall_end
└─ done (reason: "stop" | "length" | "toolUse" | "deferred") | error
```

其中 `done.reason` 共有四种：`stop`（正常结束）、`length`（触达输出 token 上限被截断）、`toolUse`（模型发起了工具调用）以及 `deferred`（服务端返回了异步延迟句柄，需稍后拉取最终结果）。

增量事件携带 `contentIndex`，因为一条助手消息可以含多个文本、思考或工具调用块。不要只把所有 `delta` 拼到一个字符串中；工具参数和思考内容需要按块分别组装。最终持久化应以 `done.message` 或 `error.error` 为准，而不是以本地拼接结果为准。

## 4.5 Models collection 做什么

`createModels()` 返回 `MutableModels`。它负责：

1. 以 Provider ID 注册、替换和查询 Provider；
2. 同步读取最近一次已知的模型目录；
3. 显式刷新动态模型目录；
4. 通过 Provider 解析鉴权；
5. 合并 headers 后把请求分派给拥有该模型的 Provider；
6. 提供 `stream/complete`、`streamSimple/completeSimple` 以及延迟响应的 `streamDeferred/fetchDeferred/cancelDeferred`。

`Models` 本身不内置所有 Provider。需要“全家桶”时使用：

```ts
import { builtinModels } from "@earendil-works/pi-ai/providers/all";

const models = builtinModels();
```

按 Provider 单独导入更利于 tree shaking 和按需加载。

### 一次 `streamSimple()` 的具体轨迹

把上面的抽象连起来看，调用 `models.streamSimple(model, context, { reasoning: "medium", headers: { "x-trace": "1" } })` 时，内部会依次经过 5 步：

1. **创建延迟流（`lazyStream`）**：立即返回一个 `AssistantMessageEventStream` 对象，不会阻塞调用方。
2. **解析鉴权与合并 Headers（`applyAuth`）**：按 `model.provider` 找到对应 Provider，调用 `getAuth()` 解析凭据（例如读取内存/磁盘存储或环境变量 `ANTHROPIC_API_KEY`），再按“模型默认 headers → 鉴权 headers → 本次调用 `options.headers` → `transformHeaders` 钩子”的顺序合并请求头。
3. **映射统一选项并懒加载 API 实现**：Provider 的 `streamSimple` 通过 `api/simple-options.ts` 把统一的 `reasoning: "medium"` 映射到目标协议字段（例如 Anthropic 的 thinking 配置或 OpenAI 的 `reasoning_effort`），再动态加载对应的 `src/api/*.lazy.ts` 模块。
4. **消息规范化与发起 SSE 请求**：API 适配器调用 `transformMessages()` 处理跨模型兼容问题，构造 HTTP 请求体并发起流式连接（SSE 或 WebSocket）。
5. **把原始分片翻译成 `AssistantMessageEvent`**：每收到一个服务端分片（如文本增量或工具参数 JSON 片段），适配器更新共享的 `partial` 消息并向流推送 `text_delta` / `toolcall_delta`；流结束时推送 `done` 并计算 `Usage` 与估算成本。

## 4.6 `stream` 与 `streamSimple`

- `stream()` 暴露对应 API 的具体 options 类型，适合需要 Provider 特有能力的调用方。
- `streamSimple()` 接受统一的 `SimpleStreamOptions`，由适配层把思考等级等统一配置映射到各家协议。

Agent 依赖的是后者，因为 Agent Loop 不应知道 Anthropic thinking budget、OpenAI reasoning effort 或 Google 的具体字段名。

```mermaid
flowchart TD
  Simple["SimpleStreamOptions (reasoning 等)"] --> Map["api/simple-options.ts"]
  Map --> A["Anthropic options"]
  Map --> O["OpenAI options"]
  Map --> G["Google options"]
```

## 4.7 鉴权是 Provider 所有的策略

每个 Provider 都必须声明 `auth`，即使它依赖本机 AWS profile、Google ADC 或无密钥本地服务。以 Anthropic 为例，API-key resolver 依次考虑：

- 显式保存的 credential；
- `ANTHROPIC_AUTH_TOKEN`；
- `ANTHROPIC_OAUTH_TOKEN`；
- `ANTHROPIC_API_KEY`。

订阅登录则由 Provider 的 OAuth 方法实现。`Models` 只负责调度 `login`、`logout`、`checkAuth`、`getAuth`，不硬编码每家环境变量。

默认 `createModels()` 使用内存 `InMemoryCredentialStore`；将凭据持久化到 `~/.pi/agent/auth.json` 是上层 `coding-agent`（`ModelRuntime`）通过自定义 `CredentialStore` 注入的能力。

## 4.8 Provider 工厂与动态目录

`createProvider()` 接收：

- ID、名称、base URL 和 headers；
- `ProviderAuth`；
- 静态模型列表；
- 单一 API 实现或按 `model.api` 分派的实现表；
- 可选 `fetchModels()` 与 `filterModels()`。

动态 Provider 的读取仍是同步的：`getModels()` 返回最近一次已知列表；网络更新必须显式调用 `refresh()`。这避免“读取模型列表”在 UI 渲染路径中偷偷产生网络 I/O。

## 4.9 跨 Provider 适配：消息规范化与 `compat` 矩阵

在实际编码会话中，用户经常在中途切换模型（例如从 OpenAI Responses 切到 Anthropic，或从视觉模型切到纯文本模型），也会接入大量“声称兼容 OpenAI”的第三方网关或本地推理服务（vLLM、llama.cpp、OpenRouter 等）。`pi-ai` 用两套机制解决这些协议差异：

1. **跨模型消息规范化（`packages/ai/src/api/transform-messages.ts`）**：
   - **图片降级**：当目标模型 `model.input` 不包含 `"image"` 时，自动把历史用户消息或工具结果中的图片块替换为占位文本（如 `(image omitted: model does not support images)`），避免上游报 400 错误。
   - **思考块转换**：同一模型的加密/带签名 `thinking` 块原样保留以支持回放；切到其他模型时，丢弃不透明的 `redacted` 思考块，并将普通思考内容降级为纯文本。
   - **工具调用 ID 规范化**：例如 OpenAI Responses 生成的 tool call ID 可能长达 450+ 字符且包含 `|`，而 Anthropic 限制 ID 必须匹配 `^[a-zA-Z0-9_-]+$` 且不超过 64 字符；`transformMessages()` 会统一重映射助手消息与对应 `toolResult` 中的 `toolCallId`。
2. **OpenAI 兼容层矩阵（`OpenAICompletionsCompat`）**：
   不同 OpenAI-compatible 后端在细节上差异极大：有的用 `max_tokens` 而非 `max_completion_tokens`，有的不支持 `developer` 角色，有的用 `chat_template_kwargs` 或 `enable_thinking` 控制思考模式。`Model.compat` 允许按模型覆盖这些开关（例如 `thinkingFormat`、`maxTokensField`、`supportsDeveloperRole`、`supportsUsageInStreaming`、`thinkingTokenBudgetField` 等）；未显式配置时，适配器会根据 `baseUrl` 自动推断默认策略。

## 4.10 图像生成与异步延迟响应

除标准流式文本对话外，`pi-ai` 还内置了两项重要能力：

- **图像生成栈（`ImagesModels` 与 `generateImages`）**：`packages/ai/src/images-models.ts` 提供与 `Models` 对称的 `ImagesModels` 集合与 `ImagesProvider` 接口，用于管理图像生成模型的目录、鉴权与调用；`generateImages(model, context, options)` 返回 `AssistantImages`（包含输出图片/文本块、用量和 `stopReason`），失败时不抛异常而是返回 `stopReason: "error"`。
- **异步延迟响应（`DeferredHandle` 与 `streamDeferred`）**：某些批量或长时间推理接口不会在单次 HTTP 连接里立刻返回结果，而是先返回 `stopReason: "deferred"` 并附带一个可序列化的 `DeferredHandle`（记录 `provider`、`modelId`、`api`、`id` 和建议轮询间隔 `pollAfterMs`）。调用方可以持久化该句柄，随后通过 `models.streamDeferred(model, handle)` / `fetchDeferred()` 恢复拉取结果，或用 `cancelDeferred()` 尽力取消。

## 4.11 Usage 与成本

每条助手消息带 `Usage`：输入、输出、缓存读写、总 token 和成本。`reasoning` 若存在，是 `output` 的子集，不应再次相加。成本按模型目录中的每百万 token 单价计算（支持按输入量分阶梯的 `ModelCostTier`）。

模型目录只是估算依据，不是 Provider 账单。自定义模型价格填错、上游改价或 Provider 未报告缓存 token，都会使 UI 成本与实际账单不同。

## 4.12 Lazy API、取消与确定性测试工具

- **Lazy API 与取消**：`src/api/*.lazy.ts` 延迟加载体积较大的官方 SDK（如 Anthropic、OpenAI、Google、Bedrock SDK），减少启动开销；流式路径统一通过 `AbortSignal` 传播取消。
- **确定性测试 Provider（`faux`）**：`@earendil-works/pi-ai/providers/faux` 提供零网络、零费用的脚本化模型 Provider（`fauxText`、`fauxThinking`、`fauxToolCall`、`fauxAssistantMessage`），可精确模拟流式分片、工具调用、错误和 `deferred` 响应，是编写上层 Agent 与 CLI 回归测试的标准工具。
- **三个高频底层工具（`packages/ai/src/utils/`）**：
  - `json-parse.ts`：包含 `repairJson()` 与基于 `partial-json` 的流式 JSON 解析器，能在模型流式输出不完整工具参数时安全容错，并修复未转义的控制字符。
  - `overflow.ts`：汇总了各主流 Provider（Anthropic、OpenAI、Google、Bedrock、OpenRouter、vLLM、Ollama 等）上下文超限错误的识别模式，供上层决定何时触发自动压缩（compaction）。
  - `validation.ts`：基于 TypeBox 编译并缓存工具参数的 JSON Schema 校验器（`validateToolArguments`），在工具实际执行前拦截类型错误并做必要的基础类型强制转换。

## 4.13 本章小结

- Provider 是服务运行单元，API 是可复用的线上协议。
- `Context` 只有 system prompt、messages 和 tools；思考等级属于请求 options。
- `Models` 负责注册、鉴权、目录、请求装配与分派，不执行工具；`ImagesModels` 承担对应的图像生成职责。
- `streamSimple()` 是 Agent 与多 Provider 解耦的关键边界；`transformMessages()` 与 `OpenAICompletionsCompat` 负责抹平跨模型与兼容网关的细节差异。
- `DeferredHandle` 支持异步长任务恢复，`faux` Provider 与 `utils/` 工具链为上层提供了可靠的校验、超限检测与离线测试基础。

## 4.14 本章小结与阅读打卡

**本章要点**
- `pi-ai` 将 Provider（目录、鉴权、分派）与 API（线上协议转换）解耦，`Context` 仅含 `systemPrompt`、`messages`、`tools`，思考等级归入调用选项。
- `streamSimple()` 是屏蔽各家协议差异的核心入口，流式事件按 `contentIndex` 分块推送，最终落盘以 `done.message` 或 `error.error` 为准。
- `transformMessages()` 与 `OpenAICompletionsCompat` 解决跨模型切换与兼容网关差异，`faux` Provider 支撑零费用的确定性离线测试。

**源码阅读打卡**
- `packages/ai/src/models.ts`：跟踪 `streamSimple()` 如何解析鉴权、合并 headers 并分派给目标 Provider。
- `packages/ai/src/api/transform-messages.ts`：查看跨模型切换时图片降级、思考块处理与 toolCallId 规范化的实现。

**下一章预告**：下一章《第 5 章 pi-agent-core：Agent Loop、事件与 Harness》将在此基础上讲解多轮工具调用循环如何驱动模型、管理消息队列，以及面向崩溃恢复的 `AgentHarness`。

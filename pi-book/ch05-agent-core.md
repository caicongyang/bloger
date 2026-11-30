# 第 5 章 pi-agent-core：Agent Loop、事件与 Harness

> 本章先讲成熟的 `Agent`，再讲正在演进的 durable `AgentHarness`。两者不是同一个类，也不能混用 API。

## 5.1 Agent Loop 是什么

Agent Loop 是一个反复执行的控制循环：

1. 把 AgentMessage 转成 LLM Message；
2. 请求模型并流式接收助手消息；
3. 若消息包含工具调用，校验并执行工具；
4. 把工具结果加入上下文；
5. 再请求模型，直到自然结束、中止或命中停止条件。

一个 **turn** 包含一次模型响应及该响应触发的整批工具执行。一次 `prompt()` 可以跨越多个 turn。

## 5.2 最小 Agent

```ts
import { Agent } from "@earendil-works/pi-agent-core";
import { createModels } from "@earendil-works/pi-ai";
import { anthropicProvider } from "@earendil-works/pi-ai/providers/anthropic";

const models = createModels();
models.setProvider(anthropicProvider());
const model = models.getModel("anthropic", "claude-sonnet-4-6");
if (!model) throw new Error("Model not found");

const agent = new Agent({
  initialState: { systemPrompt: "Answer concisely.", model },
  streamFn: models.streamSimple.bind(models),
});

agent.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

await agent.prompt("Hello");
```

当前 `Agent.prompt()` 返回 `Promise<void>`。消息结果写入 `agent.state.messages`，并通过事件流发布；它不返回 `AgentMessage[]`。

## 5.3 AgentMessage 与 Message

`AgentMessage` 可以通过 TypeScript declaration merging 扩展。LLM 只理解 pi-ai 的 `user`、`assistant`、`toolResult`，所以每次请求前有两步转换：

```mermaid
flowchart LR
  A["AgentMessage[]"] --> T["transformContext (裁剪或注入)"]
  T --> C["convertToLlm (过滤或映射)"]
  C --> M["Message[]"]
  M --> LLM["Provider"]
```

- `transformContext` 在 AgentMessage 层工作，适合裁剪或压缩。
- `convertToLlm` 是类型边界，必须决定每一种自定义消息怎样映射。

默认转换只保留三种标准角色。coding-agent 会提供自己的转换函数，处理 Bash、扩展消息和摘要。

## 5.4 事件顺序就是 UI 契约

无工具调用时：

```text
agent_start
turn_start
message_start(user) → message_end(user)
message_start(assistant) → message_update* → message_end(assistant)
turn_end
agent_end
```

有工具调用时，在助手 `message_end` 之后追加：

```text
tool_execution_start
tool_execution_update*
tool_execution_end
message_start(toolResult) → message_end(toolResult)
turn_end
```

随后开始下一个 `turn_start`。`Agent.subscribe()` 的 listener 按注册顺序等待；即使 `agent_end` 已发出，`prompt()` 也要等所有 `agent_end` listener 完成才 settle。这允许持久化层把最终事件当作 barrier（屏障）。

## 5.5 工具执行的准确顺序与安全护栏

`toolExecution` 默认为 `parallel`，也可设为 `sequential`。单个工具还可声明 `executionMode`；批次里只要有一个工具要求 sequential，整批就串行。

并行批次的顺序不是简单的 `Promise.all`：

1. 按助手消息中的声明顺序做参数准备（`prepareArguments`）、TypeBox 校验（`validateToolArguments`）和 `beforeToolCall`；
2. 允许的工具并发执行；
3. 每个工具完成并经过 `afterToolCall` 后，立即按完成顺序发 `tool_execution_end`；
4. 最终 `toolResult` 消息按原始声明顺序写入上下文。

这样 UI 能及时显示最快完成的任务，同时会话历史保持确定顺序。

此外，循环在工具批次层面内置了两条关键护栏（见 `packages/agent/src/agent-loop.ts`）：

- **截断工具调用保护（`failToolCallsFromTruncatedMessage`）**：如果助手消息的 `stopReason === "length"`（输出触达 token 上限被截断），流式 JSON 容错解析器仍可能拼出看似合法但实际残缺的工具参数。此时循环**不会执行**该消息里的任何工具，而是统一生成错误 `toolResult`，提示模型重新发出完整参数。
- **整批提前终止（`terminate: true`）**：工具结果或 `beforeToolCall` / `afterToolCall` 可以返回 `terminate: true` 来要求结束当前循环（不再继续下一轮模型请求）。但 `shouldTerminateToolBatch()` 要求**本批次所有最终化工具结果都设置了 `terminate: true`** 才会生效；只要批次里还有其他工具需要把结果交回模型，循环就会继续下一轮。

## 5.6 低层函数式循环 API 与三类拦截点

除了有状态的 `Agent` 类，`packages/agent/src/agent-loop.ts` 也直接导出无状态的函数式循环原语：

- `agentLoop(prompts, context, config, signal, streamFn)`：带新用户输入启动一次循环，返回 `EventStream<AgentEvent, AgentMessage[]>`。
- `agentLoopContinue(context, config, signal, streamFn)`：不追加新消息，直接从已有上下文继续（要求最后一条消息不是 `assistant`，常用于错误重试或外部注入 `toolResult` 后恢复）。对应的有状态封装是 `agent.continue()`。

`AgentOptions` 当前包含三类核心拦截点：

- `beforeToolCall`：参数校验后、执行前；可返回 `{ block: true, reason, terminate? }` 拦截调用。
- `afterToolCall`：执行后、最终事件前；可替换 `content` / `details` / `isError` / `usage` / `terminate`。
- `shouldStopAfterTurn`：turn 完整结束后决定是否优雅停止。

还有两种 next-turn 更新形式：

- `prepareNextTurn(signal)`
- `prepareNextTurnWithContext(context, signal)`

它们可更新下一轮的 context、model 或 thinking level。`transformContext` 则在每次 Provider 请求前处理消息数组，职责不同。每个回调的准确参数和错误契约应以 `packages/agent/src/types.ts` 与 `AgentOptions` 为准。

## 5.7 Steering 与 Follow-up：具体时间线对比

假设当前 Agent 正在执行一个耗时 5 秒的 `bash` 工具（`npm test`），用户在第 2 秒输入了一条新消息 `"先别跑全部测试，只看 auth.test.ts"`。这条消息走 `steering` 还是 `followUp`，行为完全不同：

- **走 `steering`（中途纠偏）**：
  1. 第 2 秒：消息进入 steering 队列，`bash` 不会被强行杀掉，而是继续执行到第 5 秒结束。
  2. 第 5 秒：本 turn 的 `toolResult` 写完，`turn_end` 发出。
  3. 下一轮模型请求**之前**：内层循环立刻拉取 steering 队列，把用户的新消息注入上下文，然后才请求模型。模型同时看到测试结果和你的新指示，立刻调整方向。
- **走 `followUp`（任务完成后追加）**：
  1. 第 2 秒：消息进入 follow-up 队列。
  2. 第 5 秒：`bash` 结束，模型继续按原计划进入第 2 轮、第 3 轮工具调用，直到模型不再调用任何工具、原本准备退出循环。
  3. 退出前夕：外层循环检查 follow-up 队列，发现有待处理消息，于是开启新一轮内层循环把该消息发给模型。

两类队列都支持 `"one-at-a-time"`（每次取一条）和 `"all"`（一次取出全部）。它们都不会强行打断正在运行的工具；如果需要立刻中止当前 run，应按 `Escape` 调用 `agent.abort()` 触发 `AbortSignal`。

## 5.8 Abort、代理流与会话搜索契约

- **Abort 与完成语义**：`agent.abort()` 触发当前 run 的 `AbortSignal`，Provider 和工具应向下透传该 signal。`agent.waitForIdle()` 等待当前 run 及所有异步事件监听器执行完毕。判断一次运行是否业务成功，应结合最终助手消息的 `stopReason` 与会话事件，而不能仅凭是否收到 `agent_end`。
- **代理流（`packages/agent/src/proxy.ts`）**：当客户端不能直接持有模型 API Key、需要经由自建服务端转发模型请求时，可以把 `streamProxy()` 作为 `Agent` 的 `streamFn`。服务端在推送增量事件时可省去沉重的 `partial` 字段以节省带宽，`streamProxy()` 会在客户端按增量事件重建完整的 `AssistantMessage`。
- **会话搜索接口（`packages/agent/src/search/index.ts`）**：定义与存储实现解耦的 `SessionSearchService` 契约（`searchSessions`、`searchEntries`、`sync`、`notify`、`remove`、`close`），让上层或不同后端（例如 SQLite FTS）都能接入统一的跨会话检索能力。

## 5.9 AgentHarness：崩溃恢复与内置子系统

`Agent` 管内存状态和单次进程内循环，但崩溃恢复（crash recovery）、多 lane 并行、持久操作日志和可替换 session backend 需要更强的边界。`packages/agent/src/harness/` 引入了 `AgentHarness`：

- 一个 session 可以包含多个 **lane**（同一持久会话里的独立命名执行支线）；每条 lane 同时最多运行一个 operation，不同 lane 可并行；
- prompt、steer、abort、compaction、navigation 都作为 durable operation 记录；
- session repository 可由 memory、JSONL 或独立 SQLite 包实现；
- events 只负责观察，hooks 可以改变执行。

### 一次崩溃与恢复的微轨迹

假设模型在 `lane: main` 上决定执行 `bash` 工具，进程在工具执行中途突然崩溃重启：

1. **写入意图（intent）**：执行工具前，Harness 先把“即将调用 `bash`”的操作意图持久化到 session backend。
2. **执行工具**：运行 `bash` 命令并流式捕获输出。
3. **落盘结果（result）**：如果正常完成，Harness 将工具结果写入持久层并推进到下一轮；如果在第 2 步进程崩溃，重启后 Harness 扫描未闭合的意图日志，即可准确识别哪一条工具调用中断，避免状态丢失或重复提交错乱的历史。

```mermaid
flowchart TD
  App["应用 / UI"] --> H["AgentHarness"]
  H --> L1["lane: main"]
  H --> L2["lane: worker"]
  L1 --> Steps["intent -> request / tool -> result"]
  L2 --> Steps
  H --> Session["session tree + operation logs"]
  Session --> Mem["memory"]
  Session --> Jsonl["JSONL"]
  Session --> Sqlite["SQLite package"]
```

**lane** 不是 coding-agent 当前 `/tree` UI 中 branch 的同义词：branch 是消息树上的历史路径，lane 是可并行运行的命名执行位置。

除核心运行时外，`harness/` 目录还内聚了一组可复用的子系统：

- **`compaction/`**：上下文自动压缩与分支摘要（`compact`、`prepareCompaction`、`generateBranchSummary`）。
- **`skills.ts` 与 `prompt-templates.ts`**：技能定义与提示词模板的解析与加载。
- **`tools/`**：基于抽象 `ExecutionEnv`（文件系统 `FileSystem` + `Shell`）实现的内置工具集合，便于在 Node、容器或虚拟环境中复用。
- **`telemetry.ts`**：基于 `pi-telemetry` 定义的强类型 span schema（`HARNESS_TELEMETRY_SCHEMA`、`AI_TELEMETRY_SCHEMA`）。
- **`result.ts`**：显式结果类型 `Result<T, E>`（`ok` / `err` / `getOrThrow`），用返回值而非隐式抛异常表达可预期的业务错误。

## 5.10 两套层次如何共存

当前仓库中：

- coding-agent 经典产品路径主要围绕 `AgentSession`、`Agent` 和 JSONL `SessionManager`；
- `pi-server`、`pi-protocol` 和 SQLite session backend 面向新的远程/durable `AgentHarness` 架构；
- 旧 coding-agent v3 JSONL 是 Harness 明确支持读取的兼容输入之一。

因此本书将 `Agent` 作为当前 CLI 控制流的主线，将 `AgentHarness` 作为持久化与远程演进线，两者在各自边界内演进。

## 5.11 本章小结

- `Agent` 是带状态、事件、工具和队列的 Agent Loop 包装；无状态场景可直接使用 `agentLoop` / `agentLoopContinue`。
- `prompt()` 返回 `Promise<void>`；结果写入 `state.messages` 并通过事件流发布。
- 并行工具的完成事件按完成顺序，持久消息按声明顺序；`stopReason === "length"` 触发截断工具保护，`terminate: true` 需整批工具达成一致才生效。
- `steering` 在当前 turn 结束后、下次模型调用前注入；`followUp` 在循环原本要退出时触发。
- `AgentHarness` 通过 durable operation（intent → execution → result）、lanes、session backend 抽象以及内置 `compaction`/`skills`/`tools`/`telemetry`/`Result<T, E>` 子系统，构建了可崩溃恢复的新一代运行时。

## 5.12 本章小结与阅读打卡

**本章要点**
- `Agent` 围绕多轮 turn 循环组织模型调用与工具执行，`AgentMessage` 经 `transformContext` 和 `convertToLlm` 投影为标准 `pi-ai` 消息。
- 并行工具按声明顺序做校验与 `beforeToolCall`、并发执行、按完成顺序发 UI 事件、按声明顺序写回 `toolResult`，并内置截断保护与整批终止护栏。
- `steering` 在下轮模型请求前纠偏，`followUp` 在循环准备退出时追加；新一代 `AgentHarness` 通过 intent/result 日志与 lane 支持崩溃恢复。

**源码阅读打卡**
- `packages/agent/src/agent.ts`：浏览有状态 `Agent` 类的订阅机制、`prompt()`、队列和 `abort()` 管理。
- `packages/agent/src/agent-loop.ts`：重点查看工具并行执行、截断保护与 `steering`/`followUp` 的循环控制流。

**下一章预告**：下一章《第 6 章 pi-tui：终端中的组件、布局与差分渲染》将转向终端交互层，拆解 Pi 如何在不依赖 DOM 的情况下实现无闪烁差分渲染与中文输入法光标定位。

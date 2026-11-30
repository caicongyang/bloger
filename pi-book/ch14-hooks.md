# 第 14 章 可编程接缝：Agent Hooks 与 Extension Events

> Pi 提供两层相互关联但定位不同的扩展接缝：`pi-agent-core` 面向嵌入式运行时提供底层 **Agent Loop Hooks**；`coding-agent` 在此之上通过 `pi.on(event, handler)` 提供面向插件生态的 **Extension Events**。

## 14.1 底层 Agent Loop Hooks

`AgentLoopConfig`（`packages/agent/src/types.ts`）暴露了 6 个核心钩子：

| Hook | 触发时机 | 返回值作用 |
|---|---|---|
| `beforeToolCall` | 参数校验后、工具执行前 | 返回 `{ block: true, reason?, terminate? }` 阻断执行并生成错误结果 |
| `afterToolCall` | 工具执行后、`tool_execution_end` 前 | 整字段覆盖 `content`、`details`、`isError`、`usage`、`terminate` |
| `shouldStopAfterTurn` | `turn_end` 之后、轮询消息队列之前 | 返回 `true` 时立刻发出 `agent_end` 并优雅结束本次 run |
| `getSteeringMessages` | `shouldStopAfterTurn` 未停止时，以及 `prepareNextTurn` 之后（若前一次为空） | 注入运行中排队的新指令 |
| `getFollowUpMessages` | 无更多 tool calls 且无 steering、Agent 原本要停止时 | 注入后续任务消息，开启新一轮 |
| `prepareNextTurn` | 确认进入下一轮后、下一轮 `turn_start` 之前 | 返回替换后的 `context`、`model` 或 `thinkingLevel` |

`Agent` 封装层还提供 `prepareNextTurnWithContext` 便利入口，使上层能同时拿到上一轮快照（`lastCompletedTurn`）和 `AbortSignal`。

## 14.2 工具 Hook 与两个关键安全规则

### 1. `beforeToolCall` 与 `afterToolCall`

`beforeToolCall` 接收当前 `assistantMessage`、原始 `toolCall`、已通过 schema 校验的参数和 `AgentContext`。返回 `{ block: true }` 时，loop 不调用 `execute()`，而是生成一个带 `isError: true` 的 `ToolResultMessage`。

`afterToolCall` 可按字段覆盖最终结果（`content`、`details`、`isError`、`usage`、`terminate`），采用**整字段替换**而非深合并（deep merge）。

### 2. `terminate: true` 的全批一致规则

工具结果或 `beforeToolCall` / `afterToolCall` 可以返回 `terminate: true`，提示 Agent Loop 在这一批工具结束后提前终止、不再把结果送回模型继续下一轮。`shouldTerminateToolBatch()`（`packages/agent/src/agent-loop.ts`）执行**全批一致（batch agreement）**规则：

```ts
function shouldTerminateToolBatch(finalizedCalls: FinalizedToolCallOutcome[]): boolean {
  return finalizedCalls.length > 0 && finalizedCalls.every((finalized) => finalized.result.terminate === true);
}
```

只有当这一批里的**每一个**已终结工具结果都设置了 `terminate: true` 时，loop 才会停止；只要还有一个工具没有要求终止，循环就会把所有工具结果带回模型继续执行。

### 3. `stopReason === "length"` 拒绝执行截断工具调用

流式解析工具调用参数时，JSON 补全解析器会尽力恢复不完整的 JSON。如果模型回复因触及输出 token 上限而结束（`message.stopReason === "length"`），其中的工具参数虽然可能“碰巧通过 JSON 解析和 schema 校验”，但实际内容已被截断。

因此 `runLoop()` 会直接拦截这类消息，调用 `failToolCallsFromTruncatedMessage()` 跳过实际执行，为每个 tool call 生成错误结果并提示模型重新发起完整调用，避免用半截参数误写文件或执行残缺命令。

## 14.3 一轮中的真实执行顺序

以下时序严格对应 `packages/agent/src/agent-loop.ts`（`runLoop`）：

```mermaid
sequenceDiagram
  participant L as Agent Loop
  participant P as Provider
  participant H as Hooks
  participant T as Tools

  L->>P: stream assistant
  P-->>L: final assistant + tool calls

  alt message.stopReason === "length"
    L->>L: 拒绝执行全部 tool calls，生成截断错误 ToolResultMessage
  else 正常 tool calls
    loop 每个 tool call 串行 preflight
      L->>H: beforeToolCall
    end
    par 允许并发执行
      L->>T: execute A
      L->>T: execute B
      T-->>L: 各自完成后 finalize
      L->>H: afterToolCall
      L->>L: 按完成顺序发出 tool_execution_end
    end
    L->>L: 按原 toolCall 顺序写入 ToolResultMessage[]
  end

  L->>L: emit turn_end
  L->>H: shouldStopAfterTurn(lastCompletedTurn)
  alt 返回 true
    L->>L: emit agent_end 并退出（不读 steering / followUp）
  else 返回 false
    L->>H: getSteeringMessages()
    opt 无工具结果且无 steering
      L->>H: getFollowUpMessages()
    end
    opt 需要继续下一轮
      L->>H: prepareNextTurn(lastCompletedTurn)
      opt 若先前 steering 为空
        L->>H: 二次检查 getSteeringMessages()（吸收 prepare 期间排队的指令）
      end
      L->>L: emit turn_start -> 进入下一轮
    end
  end
```

请特别留意两个容易记反的顺序：
1. **先 `shouldStopAfterTurn`，后 `prepareNextTurn`**：`shouldStopAfterTurn` 观察的是刚结束那一轮的快照（`lastCompletedTurn`）；如果它决定停止，loop 直接发出 `agent_end` 退出，既不会轮询 steering/follow-up 队列，也不会调用 `prepareNextTurn`。
2. **`prepareNextTurn` 在下一轮顶部运行，随后会做一次补充 steering 检查**：因为 `prepareNextTurn` 可能包含耗时操作（例如触发压缩），若前一次 `getSteeringMessages()` 为空，loop 会在 `turn_start` 前再轮询一次，及时吸收用户在准备期间输入的新指令。

## 14.4 Steering 与 Follow-Up 队列

Steering 和 follow-up 不是普通事件，而是消息队列的 drain（出队）回调：

- **Steering（转向消息）**：用户在 Agent 运行期间输入的新指示，在当前 assistant 的工具批次完成后进入下一轮请求，用于中途纠偏；
- **Follow-up（后续消息）**：只在没有更多工具调用、也没有 steering 消息、Agent 原本准备结束时才出队，用于排队下一个独立任务；
- `QueueMode` 控制每次出队全部消息还是仅出队最老一条。

## 14.5 Extension Event 层与速查表

Extension 在默认导出函数中接收 `pi: ExtensionAPI`，通过 `pi.on(event, handler)` 订阅产品级生命周期事件：

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function register(pi: ExtensionAPI) {
  pi.on("agent_start", (_event, ctx) => {
    ctx.ui.setStatus("audit", "Agent started");
  });

  pi.on("tool_call", (event) => {
    if (event.toolName === "bash" && /\bsudo\b/.test(String(event.input.command ?? ""))) {
      return { block: true, reason: "Denied by audit policy" };
    }
  });
}
```

### 会话切换与分叉事件的准确命名

Pi 中**不存在** `session_switch` 或 `session_fork` 事件：

- 切换或分叉**之前**，触发可取消事件 `session_before_switch`、`session_before_fork`；
- 切换或分叉**完成之后**，统一触发 `session_start`，通过 `event.reason` 区分来源：`"startup" | "reload" | "new" | "resume" | "fork"`。

### 常用 Extension Events 速查表

多扩展注册同一事件时，按加载顺序串行 `await` 执行。下表列出常见事件的触发点与多 handler 组合规则（详见 `packages/coding-agent/src/core/extensions/runner.ts`）：

| 事件 | 触发时机 | 多 Handler 组合规则 |
|---|---|---|
| `project_trust` | 启动阶段解析项目信任 | **short-circuit**：首个返回 `yes`/`no` 生效；`undecided` 继续 |
| `resources_discover` | 启动或 reload 发现资源 | **accumulate**：合并各扩展返回的 `skillPaths`/`promptPaths`/`themePaths` |
| `session_start` | 启动、reload、新建、恢复、fork 后 | **observe**：顺序通知（带 `reason` 字段） |
| `session_before_switch` / `session_before_fork` / `session_before_compact` / `session_before_tree` | 对应会话操作执行前 | **short-circuit**：首个返回 `{ cancel: true }`（或自定义结果）中断默认流程 |
| `session_compact` / `session_compact_failed` / `session_tree` / `session_info_changed` / `session_shutdown` | 会话变更或退出后 | **observe**：顺序通知 |
| `input` | 用户输入提交后、进入 Agent 前 | **pipeline + short-circuit**：`transform` 链式传递文本/图片；返回 `handled` 立即短路 |
| `user_bash` | 用户执行 `!` / `!!` 本地命令 | **short-circuit**：首个返回结果者接管执行 |
| `before_agent_start` | 每次用户 prompt 启动 Agent 前 | **pipeline + accumulate**：`systemPrompt` 链式传递，注入的 `message` 全部累积 |
| `context` | 每次 LLM 请求前（`transformContext`） | **pipeline**：先 `structuredClone(messages)`，再按序链式变换 `AgentMessage[]` |
| `before_provider_request` | 构造 Provider 请求体后 | **pipeline**：链式变换请求 payload |
| `before_provider_headers` / `after_provider_response` | HTTP 请求头准备 / 响应返回后 | **mutate / observe**：前者原地修改 headers，后者观察响应 |
| `tool_call` | 工具参数校验后、执行前 | **short-circuit（异常 fail-safe block）**：可原地改 `event.input`；首个 `block: true` 立即阻断；**任一 handler 抛错也会直接阻断工具执行** |
| `tool_result` | 工具执行后、`tool_execution_end` 前 | **pipeline**：类似中间件，按字段链式覆盖 `content`/`details`/`isError`/`usage` |
| `message_end` | 每条消息完成时 | **pipeline**：链式替换同 `role` 的消息对象 |
| `agent_start` / `agent_end` / `agent_settled` / `turn_*` / `message_start` / `message_update` / `tool_execution_*` / `model_select` / `thinking_level_select` / `ui_prompt_*` | 运行时状态广播 | **observe**：顺序通知（`agent_end` listener 属于 run settlement barrier，完成后 Agent 才回到空闲） |

## 14.6 扩展编写中的关键边界

### 1. 会话替换后的 Stale `ExtensionContext` 保护

当命令或扩展调用 `ctx.newSession()`、`ctx.fork()`、`ctx.switchSession()` 或 `ctx.reload()` 时，底层会话已经替换，原先捕获的旧 `ctx` 会被 `ExtensionRunner` 标记为 **stale（过期）**。继续在旧 `ctx` 上调用方法会直接抛出错误。

正确做法是把会话替换后的逻辑放进 `withSession` 回调中，使用回调传入的新 `ctx`：

```ts
await ctx.newSession({
  withSession: async (nextCtx) => {
    nextCtx.ui.setStatus("my-ext", "Ready in new session");
  },
});
```

对于 `ctx.reload()`，重载完成后不要再使用旧的 `ctx`。

### 2. 错误处理与取消信号

- **普通事件**：`ExtensionRunner` 会捕获 handler 异常并通过 `emitError` 报告，避免单个插件崩溃拖垮主流程；
- **`tool_call` 特例**：`emitToolCall()` 不吞掉异常，handler 抛错会 fail-safe 阻断该次工具调用，防止安全/审计扩展出错后意外放行；
- 编写耗时 handler 时应始终尊重 `AbortSignal`，避免在高频 `message_update` 里做阻塞同步工作，并在修改 `event.input` 后自行保证参数满足工具 schema。

## 14.7 扩展间通信：`pi.events` 与内部模块边界

`ExtensionAPI` 公开了 `pi.events: EventBus` 属性（`packages/coding-agent/src/core/extensions/types.ts`），这是官方支持的**扩展间通信总线**。多个扩展可以通过 `pi.events.emit("channel", payload)` 和 `pi.events.on("channel", handler)` 解耦协作。

应当避免的是直接从内部源码路径导入 `core/event-bus.ts`、`core/extensions/runner.ts` 或 `InteractiveMode` 等未承诺稳定的内部实现——始终通过传入默认导出函数的 `pi: ExtensionAPI` 访问事件总线与运行时能力。

## 14.8 本章结论

底层 Agent Loop Hooks 精确控制了工具预检、结果覆写、终止判定、队列出队与下一轮刷新；上层 Extension Events 则把这些接缝和产品生命周期整理成带明确组合语义的公共 API。掌握真实执行顺序、事件组合规则以及 stale `ctx` 与 `pi.events` 边界，就可以在不修改内核的前提下构建可靠的权限门、工作流模式与多扩展协作方案。

## 14.9 本章小结与阅读打卡

**本章要点**
- **两层接缝分工明确**：`pi-agent-core` 的 6 个 Agent Loop Hooks 面向嵌入式运行时控制单轮与跨轮流转，`coding-agent` 的 Extension Events 通过 `pi.on()` 向插件提供带组合语义（observe / short-circuit / pipeline / accumulate）的生命周期事件。
- **牢记关键执行与安全规则**：一轮结束后先执行 `shouldStopAfterTurn` 再执行 `prepareNextTurn`；`terminate: true` 需同批工具全员同意；`stopReason === "length"` 会拒绝执行截断的 tool call；`tool_call` 抛错会 fail-safe 阻断。
- **守住扩展状态与通信边界**：会话切换与分叉后统一触发 `session_start`（带 `reason`），切换后旧 `ctx` 会变 stale 必须改用 `withSession` 的新 `ctx`，扩展间通信统一走 `pi.events`。

**源码阅读打卡**
- `packages/agent/src/agent-loop.ts`：对照 `runLoop()` 验证 `beforeToolCall`、并发执行、`shouldStopAfterTurn` 与 `prepareNextTurn` 的真实顺序。
- `packages/coding-agent/src/core/extensions/runner.ts`：查看 `emitToolCall()` 的 fail-safe 阻断与各类事件的组合分发逻辑。

**下一章预告**
在理解单进程内的 Hook 与事件系统后，当功能需要模块化热重载、跨边界服务调用与高效状态同步时，仅靠本地事件总线就不够了。**第 15 章（chord：插件、服务与增量状态框架）**将介绍 `@earendil-works/chord` 如何用同步 Facet 拓扑装配、显式上下文与不可变增量补丁流解决多模块与远程服务的架构问题。

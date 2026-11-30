# 第 10 章 Context：从会话树到一次模型请求

> 在 `pi-ai` 层，一次模型请求的核心数据结构 `Context` 只包含三样东西：`systemPrompt`、`messages` 和可选的 `tools`。当前选中的 `model` 和 `thinkingLevel`（思考/推理强度）是调用选项，不属于 `Context` 本身。

## 10.1 `pi-ai` 的真实 `Context` 类型

```ts
interface Context {
  systemPrompt?: string;
  messages: Message[];
  tools?: Tool[];
}

type Message = UserMessage | AssistantMessage | ToolResultMessage;
```

调用 Provider 时，Agent 状态里的 `thinkingLevel` 会映射为 `streamSimple` 的 `reasoning` 选项（`off` 时不传），`model` 则作为独立参数传入。把“对话内容（`Context`）”与“本次用哪个模型、开多大推理预算（options）”分开，使中途切换模型或调整推理档位时不需要重写历史消息。

## 10.2 磁盘是树，模型输入是线

会话文件中的每条 entry 通过 `id` 和 `parentId` 连成一棵树，而当前活动位置由 `leafId` 指定。构造请求时，`SessionManager` 从 `leafId` 沿 `parentId` 一路回溯到根节点（`parentId: null`），再把数组反转为时间正序。

```mermaid
flowchart LR
  R["root"] --> A["assistant"]
  A --> B1["branch A"]
  A --> B2["branch B（active leaf）"]
  B2 --> P["沿 parentId 回溯并反转\nroot -> leaf 线性路径"]
  P --> M["AgentMessage[]"]
```

模型永远只看到活动分支这一条线，不会看到同一文件里的其他分支。用 `/tree` 切离旧分支时，如果生成了分支摘要，它只作为一条 `branch_summary` entry 挂到新路径上，而不是把两条历史拼在一起。

## 10.3 从 SessionEntry 到 AgentMessage

活动路径上的 9 种 entry 并不都变成模型消息（见 `sessionEntryToContextMessages()`，`packages/coding-agent/src/core/session-manager.ts`）：

- `message`：直接产出 `user`、`assistant`、`toolResult` 或 `bashExecution`；
- `compaction`：在最近一次压缩点产出 `compactionSummary`，并跳过 `firstKeptEntryId` 之前的旧 entry；
- `branch_summary`：产出 `branchSummary`；
- `custom_message`：产出 `custom` 消息，明确进入模型上下文；
- `model_change`、`thinking_level_change`：仅用于恢复会话的活动模型和推理档位，不进入 `messages`；
- `custom`、`label`、`session_info`：分别是 Extension 持久化状态、用户书签和会话标题，不发给模型。

这是“磁盘持久化日志”与“模型可见上下文”之间的第一道转换边界。

## 10.4 从 AgentMessage 到 `pi-ai` Message：`convertToLlm`

`pi-ai` 的 Provider 只认识标准的 `user`、`assistant`、`toolResult` 三种角色。`coding-agent` 通过 TypeScript 的 declaration merging（声明合并）扩展了 `CustomAgentMessages`，并在发给 Provider 前由 `convertToLlm()`（`packages/coding-agent/src/core/messages.ts`）把扩展消息显式投影成标准 `Message`：

| `AgentMessage.role` | `convertToLlm()` 转换结果 |
|---|---|
| `user`、`assistant`、`toolResult` | 原样保留 |
| `bashExecution` | 转为 `user` 文本消息；若 `excludeFromContext: true`（`!!`）则丢弃 |
| `custom` | 转为 `user` 消息（保留文本或图片块） |
| `branchSummary` | 用 `BRANCH_SUMMARY_PREFIX` / `SUFFIX` 包裹后转为 `user` 文本消息 |
| `compactionSummary` | 用 `COMPACTION_SUMMARY_PREFIX` / `SUFFIX` 包裹后转为 `user` 文本消息 |

### 转换前后实例

例 1：用户在交互界面输入 `!npm test` 产生一条 `BashExecutionMessage`：

```json
// convertToLlm() 输入（AgentMessage）
{
  "role": "bashExecution",
  "command": "npm test",
  "output": "FAIL test/auth.test.ts\nExpected 200, received 401",
  "exitCode": 1,
  "cancelled": false,
  "truncated": false,
  "timestamp": 1732800000000
}
```

```json
// convertToLlm() 输出（发给 Provider 的 UserMessage）
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "Ran `npm test`\n```\nFAIL test/auth.test.ts\nExpected 200, received 401\n```\n\nCommand exited with code 1"
    }
  ],
  "timestamp": 1732800000000
}
```

例 2：压缩检查点产生的 `CompactionSummaryMessage`：

```json
// convertToLlm() 输入（AgentMessage）
{
  "role": "compactionSummary",
  "summary": "## Goal\nFix 401 in auth middleware\n...",
  "tokensBefore": 148200,
  "timestamp": 1732800100000
}
```

```json
// convertToLlm() 输出（发给 Provider 的 UserMessage）
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "The conversation history before this point was compacted into the following summary:\n\n<summary>\n## Goal\nFix 401 in auth middleware\n...\n</summary>"
    }
  ],
  "timestamp": 1732800100000
}
```

`convertToLlm()` 的 `switch` 末尾带有 `const _exhaustiveCheck: never = m` 穷尽检查：只要新增了一种自定义消息角色，TypeScript 编译器就会强制开发者明确写出它如何投影给 LLM，避免把内部对象直接漏传给 Provider。

## 10.5 System prompt 的组装结构

`buildSystemPrompt()`（`packages/coding-agent/src/core/system-prompt.ts`）按固定顺序拼装系统提示：

1. **基础指令**：默认是 Pi 内置的编码助手提示（包含当前已启用工具的单行简介、使用准则和 Pi 文档路径）。如果存在 `SYSTEM.md` 或 `--system-prompt`，则用自定义内容整体替换基础指令；
2. **追加片段**：如果存在 `APPEND_SYSTEM.md` 或 `--append-system-prompt`，追加在基础指令之后；
3. **项目上下文（`<project_context>`）**：按“全局 -> 祖先目录 -> cwd”的顺序，把发现的 `AGENTS.override.md` / `AGENTS.md` / `CLAUDE.md` 等文件用 XML 标签逐个包裹：
   ```xml
   <project_context>

   Project-specific instructions and guidelines:

   <project_instructions path="/Users/dev/.pi/agent/AGENTS.md">
   ...全局规则内容...
   </project_instructions>

   <project_instructions path="/work/my-repo/AGENTS.md">
   ...项目规则内容...
   </project_instructions>

   </project_context>
   ```
4. **可用 Skills（`<available_skills>`）**：当 `read` 或 `bash` 工具可用、且存在非 `disable-model-invocation` 的 Skill 时，追加 Skill 索引 XML；
5. **当前工作目录**：末尾追加 `Current working directory: <cwd>`。

在这之后，Extension 还能通过 `before_agent_start` 事件动态返回修改后的 `systemPrompt` 或注入额外消息。

## 10.6 工具 Schema 是请求的一部分

`Context.tools` 来自当前 `agent.state.tools`。发送给 Provider 的只有每个工具的 `name`、`description` 和 JSON Schema（由 TypeBox 定义生成），本地 `execute()` 函数不会离开本机。

工具集合可以通过 CLI 参数（`--tools`、`--exclude-tools`、`--no-tools`）或 Extension 的 `pi.setActiveTools()` 动态调整。例如 Plan Mode 可以在规划阶段只激活只读工具，进入实施阶段再重新打开 `edit` 和 `bash`。

## 10.7 Token 估算策略

Pi 需要估算当前上下文占用了多少 token，用来在 UI 显示用量并判断是否触发自动 compaction。`estimateContextTokens()`（`packages/coding-agent/src/core/compaction/compaction.ts`）采用**真实用量 + 尾部启发式估算**的混合策略：

1. **优先采用真实用量**：从消息列表末尾向前找最后一条有效的 `assistant` 回复（排除 `aborted`、`error` 和全零用量），读取 Provider 返回的 `usage.totalTokens`（若为 0 则回退为 `input + output + cacheRead + cacheWrite`）；
2. **补算尾部新增消息**：对于最后一条有效 `assistant` 回复之后新产生的消息（例如刚返回的 `toolResult`、新输入的 `user` 消息），使用保守的 `Math.ceil(chars / 4)` 启发式估算 token；
3. **图片估算**：每张 `image` 内容块按 `ESTIMATED_IMAGE_CHARS = 4800` 字符计，即约 **1200 tokens**。

这种做法不需要在本地引入各家模型的 tokenizer 二进制包，既能紧跟 Provider 的真实计费口径，又能及时反映最新一轮大段工具输出带来的上下文增长。

## 10.8 从用户输入到多轮请求的完整时序

一次包含工具调用和多轮循环的完整上下文流转如下：

```mermaid
sequenceDiagram
  participant S as AgentSession
  participant M as SessionManager
  participant A as Agent / Loop
  participant E as ExtensionRunner
  participant P as Provider

  S->>M: append user entry
  S->>E: emit before_agent_start (可改 systemPrompt / 注入消息)
  S->>A: 启动 prompt / agentLoop

  loop 每一轮（Turn）
    A->>E: transformContext -> emit context 事件 (可裁剪/改写 AgentMessage[])
    E-->>A: 变换后的 AgentMessage[]
    A->>A: convertToLlm(messages) -> pi-ai Message[]
    A->>P: streamSimple(model, { systemPrompt, messages, tools }, options)
    P-->>A: assistant 流式分片与 tool calls
    A-->>S: message_end / tool_execution_* 事件
    S->>M: append assistant & toolResult entries
    A->>A: emit turn_end -> shouldStopAfterTurn?
    opt 继续下一轮（有 toolResults 或 steering/followUp）
      A->>S: prepareNextTurn (刷新 systemPrompt / tools / model / thinkingLevel)
    end
  end
```

在多轮工具循环中，`prepareNextTurn` 会在下一轮开始前把最新的 `systemPrompt`、活动 `tools`、`model` 和 `thinkingLevel` 同步给 Agent Loop（不会无缓存地重扫整个磁盘，而是复用已加载的会话与资源状态）。

## 10.9 排查“模型为什么没看到某条信息”

当模型的回答似乎忽略了某段上下文时，可以按数据管线顺序逐项排查：

1. **分支路径**：该 entry 是否在当前 `leafId` 的祖先链上？
2. **压缩边界**：它是否位于最近一条 `compaction` entry 的 `firstKeptEntryId` 之前？
3. **消息投影**：它的 `role` 是否会被 `convertToLlm()` 保留？（例如 `!!` 命令设置了 `excludeFromContext: true` 会被过滤）
4. **扩展拦截**：是否有 Extension 在 `context` 事件里移除了这条消息？
5. **按需资源**：Skill 是否只在 `<available_skills>` 里列出了描述，模型尚未调用 `read` / `bash` 读取正文？
6. **工具与模型能力**：相关工具当前是否处于 active 状态？目标 Provider 是否支持该图片格式、thinking 或 tool schema？

理清“磁盘 SessionEntry -> 运行时 AgentMessage -> `context` 事件变换 -> `convertToLlm` 投影 -> `pi-ai Context`”这五步，就能定位绝大多数上下文相关问题。

## 10.10 本章小结与阅读打卡

**本章要点**
- `pi-ai` 的 `Context` 只包含 `systemPrompt`、`messages` 和 `tools`；会话树先按 `leafId` 回溯成线性 `AgentMessage[]`，再经 `context` 事件与 `convertToLlm()` 投影为标准消息。
- `buildSystemPrompt()` 按“基础指令 -> 追加片段 -> `<project_context>` -> `<available_skills>` -> 当前工作目录”顺序拼装系统提示。
- Token 估算采用“最近有效 assistant 真实用量 + 尾部新增消息字符启发式估算”的混合策略，无需内置各家 tokenizer 二进制包。

**源码阅读打卡**
- `packages/coding-agent/src/core/messages.ts`：查看 `convertToLlm()` 如何将 `bashExecution`、`compactionSummary` 等扩展消息投影为 `UserMessage`。
- `packages/coding-agent/src/core/system-prompt.ts`：通读 `buildSystemPrompt()` 的各段拼装顺序与 `<available_skills>` 注入条件。

**下一章预告**：下一章《第 11 章 “记忆”的工程拆解：资源、会话与压缩》将把运行时消息、JSONL 会话树、Context files、Skills 与 Compaction 放在一起，拆解 Pi 到底是如何组织长期与短期记忆的。

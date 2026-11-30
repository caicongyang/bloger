# 第 11 章“记忆”拆解：Pi 实际保存了什么

> 在 Pi 里，“记忆”不是一个自动提取用户偏好的黑盒数据库，而是四类来源清晰、可直接检查的数据：运行时消息、JSONL 会话树、Context files 和 Skills。

## 11.1 四类数据来源

| 来源 | 生命周期 | 是否自动持久化 | 主要用途 |
|---|---|---:|---|
| 运行时 `Agent.state.messages` | 当前进程 | 随 session entry 写入 | 当前轮与后续模型上下文 |
| JSONL session tree | 跨进程 | 是（首次收到 assistant 回复后落盘） | 恢复、分支、导出、统计 |
| Context files（指令文件） | 随文件存在 | 由用户或仓库维护 | 全局或项目级长期指令 |
| Skills（技能说明） | 随文件存在 | 由用户或包维护 | 按需读取的工作流程 |

Compaction（上下文压缩）负责把较早的对话折叠成摘要 checkpoint（检查点），从而腾出上下文窗口；Extension（扩展）则可以用 `custom` entry 保存自己的插件状态。这两者都附着在会话树上，保持了单一可追溯的数据来源。

## 11.2 运行时消息：`Agent.state.messages`

`Agent.state.messages` 是当前 Agent Loop 持有的线性消息数组。它除了标准的 `user`、`assistant`、`toolResult` 外，还包含 `coding-agent` 扩展的四类消息：`bashExecution`（用户输入 `!command` 的结果）、`custom`（Extension 注入的消息）、`branchSummary`（分支摘要）和 `compactionSummary`（压缩摘要）。

这份内存数组只是磁盘会话树的一个“活动投影”：

- 会话文件可以包含多条分支，但 `Agent.state.messages` 只加载当前活动 leaf（叶节点）对应的那条从根到叶的线性路径；
- 发生 compaction 后，更早的原始消息依然完整留在磁盘上，只是不再逐条加载进模型上下文。

## 11.3 Context files 与系统提示文件

### 1. Context files 的发现规则

`loadProjectContextFiles()`（`packages/coding-agent/src/core/resource-loader.ts`）会在两个范围查找指令文件，除非启动时传入 `--no-context-files`：

1. 全局目录：`~/.pi/agent/`（即 `agentDir`）；
2. 祖先目录链：从当前工作目录 `cwd` 逐层向上走到文件系统根目录，加载后按“从顶层祖先到 `cwd`”的顺序排列（全局文件排在最前面）。

在每个目录中，Pi 按以下优先级查找候选文件名，**同一目录只取命中的第一个文件**：

1. `AGENTS.override.md`
2. `AGENTS.md`
3. `AGENTS.MD`
4. `CLAUDE.md`
5. `CLAUDE.MD`

#### Git linked worktree 防重复加载（shadowing）

在 Git 中，`git worktree add` 可以在主仓库目录内部创建一个嵌套的 linked worktree（例如主仓库在 `/repo`，worktree 在 `/repo/.worktrees/feat`）。由于主仓库是 worktree 的祖先目录，按常规向上遍历会把主仓库和 worktree 里的 `AGENTS.md` 加载两遍。

Pi 通过 `findShadowedContextFile()` 处理了这个问题：当 `cwd` 位于嵌套的 linked worktree 中、且该 worktree 根目录自己也存在 context file 时，Pi 会自动屏蔽（shadow）主仓库根目录里的同名 context file，避免同一份仓库规则重复注入两次。

### 2. `SYSTEM.md` 与 `APPEND_SYSTEM.md`

除了 context files，Pi 还支持用 `SYSTEM.md` 替换默认系统提示，或用 `APPEND_SYSTEM.md` 在默认系统提示末尾追加内容。两者的发现优先级一致：

1. CLI 显式传入的 `--system-prompt` / `--append-system-prompt`；
2. 已信任项目的 `.pi/SYSTEM.md` / `.pi/APPEND_SYSTEM.md`（仅在 `projectTrusted === true` 时生效）；
3. 全局 `~/.pi/agent/SYSTEM.md` / `~/.pi/agent/APPEND_SYSTEM.md`。

注意区分两者的信任边界：`.pi/SYSTEM.md` 和 `.pi/APPEND_SYSTEM.md` 受 project trust（项目信任机制）保护，而 `AGENTS.md` / `CLAUDE.md` 这类 context files 会直接作为项目内容文本加载进 `<project_context>`，处理陌生仓库时应把其中的文本与源代码一样视为不可信输入。

## 11.4 Skills：渐进披露的流程知识

Skill 是带有 YAML frontmatter 的 Markdown 文档（`SKILL.md`）。启动时，Pi 只把每个可用 Skill 的名称、描述和文件路径放进系统提示的 `<available_skills>` 列表，而不把正文全部塞进上下文。模型判断任务匹配时，再按路径读取完整 `SKILL.md`。这种“先给目录、用时再读全文”的策略叫**渐进披露（progressive disclosure）**。

读取 Skill 所依赖的工具由 `buildSystemPrompt()` 动态决定（`packages/coding-agent/src/core/system-prompt.ts`）：

- 启用了 `read` 工具时，系统提示指引模型用 `read` 读取 `SKILL.md`；
- 若 `read` 被禁用但启用了 `bash`，Skill 列表依然会加载，提示会回退为指引模型用 `bash` 读取文件；
- 只有当 `read` 和 `bash` 都未启用时，`<available_skills>` 才不会注入系统提示。

如果希望确保某个 Skill 立刻生效而不依赖模型自主判断，用户可以直接输入 `/skill:<name> [参数]`，Pi 会把对应的 `SKILL.md` 正文展开并作为用户消息发送。

## 11.5 JSONL 会话日志与延迟落盘

默认情况下，会话保存为 `~/.pi/agent/sessions/--<encoded-cwd>--/<timestamp>_<uuid>.jsonl`。第一行是 `session` header，后续每行是一条 append-only（只追加、不原地修改）的 entry。

```mermaid
flowchart LR
  H["session header"] --> U["user message"]
  U --> A["assistant message"]
  A --> T["tool result"]
  A --> B["另一分支 user message"]
```

### 为什么新会话不会一启动就创建文件？

`SessionManager._persist()`（`packages/coding-agent/src/core/session-manager.ts`）对新会话采用**延迟首次落盘（deferred first flush）**策略：

1. 新建会话时，`header`、初始 `model_change`、第一条 `user` 消息都先留在内存数组 `fileEntries` 中，`flushed` 为 `false`，磁盘上还不创建 `.jsonl` 文件；
2. 直到**第一条 `assistant` 消息**到达，`_persist()` 才以独占创建模式（`wx`）新建文件，把内存中累积的 `header` 和全部既有 entry 一次性写入，并将 `flushed` 置为 `true`；
3. 此后的每一条新 entry 都会通过 `appendFileSync` 实时追加到文件末尾。

这样设计的原因很实际：如果用户打开 Pi 后立刻退出、输错命令取消，或者第一次请求就因网络/鉴权失败中断，磁盘上不会残留大量只有提问、没有回复的空垃圾会话文件。

## 11.6 Compaction：保留语义，释放上下文窗口

当对话变长、接近模型上下文窗口上限时，Pi 会把较早的历史压缩为一条结构化摘要，同时保留最近一段原始消息。

### 1. 三种触发模式与公式

Pi 在 `AgentSession` 中区分三种 compaction 触发原因（`reason`）：

- **`manual`**：用户执行 `/compact [可选指令]` 手动触发；
- **`threshold`**：每轮结束检查上下文用量，当满足下面公式时自动触发（默认 `reserveTokens = 16384`，`keepRecentTokens = 20000`）：
  ```text
  contextTokens > contextWindow - reserveTokens
  ```
- **`overflow`**：Provider 直接返回上下文超限错误，或返回可恢复的 `length` 截断；Pi 自动压缩上下文后尝试一次重试（由 `_overflowRecoveryAttempted` 限制为单次恢复，避免死循环）。

### 2. 一个具体的压缩前后追踪

假设活动分支上已经有 12 条 entry（`e01` 到 `e12`），其中 `e01..e08` 是早期排查过程，`e09..e12` 是最近一轮的修改与测试。执行 compaction 后，Pi 计算出切分点 `firstKeptEntryId = "e09"`，生成摘要并追加新节点 `e13`：

```text
压缩前（磁盘 & 模型都看到）：
  e01(user) -> e02(assistant) -> ... -> e08(toolResult) -> e09(user) -> e10(assistant) -> e11(toolResult) -> e12(assistant)

压缩后（磁盘上只追加了一行 e13，e01..e08 原样保留）：
  e01 -> ... -> e08 -> e09 -> e10 -> e11 -> e12 -> e13(compaction, firstKeptEntryId="e09")

下次请求模型时，buildContextEntries() 重建出的线性序列：
  [ e13(compactionSummary), e09(user), e10(assistant), e11(toolResult), e12(assistant) ]
```

继续对话产生 `e14(user)` 后，它挂在 `e13` 后面，模型看到的序列就变成 `[e13, e09, e10, e11, e12, e14]`。

### 3. 切分点与 Split-Turn 保护

寻找 `firstKeptEntryId` 时，`findCutPoint()`（`packages/coding-agent/src/core/compaction/compaction.ts`）从最新一条 entry 倒序累加估算 token，直到达到 `keepRecentTokens`，然后选择**合法的切分点**：

- 合法切分点只能是 `user`、`assistant`、`bashExecution`、`custom`、`branchSummary`、`compactionSummary` 等消息；
- **绝不在 `toolResult` 上切分**：因为多数 Provider 要求每条 `toolResult` 前面必须有对应的 `assistant` `toolCall`，否则会报协议错误；
- 如果一轮对话本身很长（单个 user 提问后连续执行了十几次工具调用），切分点可能会落在这一轮中间的某条 `assistant` 消息上，这叫 **split-turn compaction**。此时 Pi 会把该轮前半段（从 `turnStartIndex` 到切分点之前）也纳入摘要，同时保留切分点 `assistant` 及其后的 `toolResult`，既避免产生孤立的 `toolResult`，又不会丢失当前轮次的目标背景。

默认摘要还会把读取过和修改过的文件列表（`readFiles`、`modifiedFiles`）记录在 `CompactionEntry.details` 中，并在后续再次压缩时累积传递。

## 11.7 `!` 与 `!!` 对上下文的影响

在交互模式中，用户可以直接在输入框执行本地 shell 命令：

- `!command`：执行命令后写入一条 `bashExecution` 消息，后续发送给模型时会转换成 `user` 文本消息，让模型知道你刚跑过什么命令以及输出了什么；
- `!!command`：同样执行并显示在界面上，但会设置 `excludeFromContext: true`，`convertToLlm()` 会直接跳过它，不占用模型上下文。

这属于用户从编辑器发起的本地命令旁路，不会经过模型的 `bash` 工具调用管线。

## 11.8 完整的数据流

```mermaid
flowchart TD
  CF["Context files\n(AGENTS.md / CLAUDE.md)"] --> SP["System Prompt"]
  SM["SYSTEM.md / APPEND_SYSTEM.md"] --> SP
  SK["Skill 索引\n(<available_skills>)"] --> SP
  J["JSONL 活动分支\n(root -> active leaf)"] --> B["buildContextEntries()\n应用最近 compaction"]
  B --> M["Agent.state.messages"]
  M --> T["convertToLlm()\n投影为 pi-ai Message[]"]
  SP --> C["pi-ai Context"]
  T --> C
  TL["当前 active tools"] --> C
  C --> LLM["Provider / LLM 请求"]
  LLM --> NE["新 session entries"]
  NE --> J
```

## 11.9 本章结论

Pi 的“记忆”完全由四类显式机制构成：内存中的活动消息序列、只追加的 JSONL 会话树、按目录层级加载的 Context files，以及按需读取的 Skills。排查“模型为什么知道或不知道某件事”时，总能在这四层数据里找到确切来源。

## 11.10 本章小结与阅读打卡

**本章要点**
- Pi 的“记忆”由四类显式、可检查的数据组成：运行时 `Agent.state.messages`、JSONL 会话树、按目录层级加载的 Context files 以及渐进披露的 Skills。
- Context files 按全局到 `cwd` 依次加载并自动屏蔽嵌套 Git linked worktree 的重复文件；`SYSTEM.md`/`APPEND_SYSTEM.md` 受 project trust 保护。
- Compaction 分 `manual`/`threshold`/`overflow` 三种触发，切分点绝不落在 `toolResult` 上，并通过 split-turn 保护避免产生孤立工具结果。

**源码阅读打卡**
- `packages/coding-agent/src/core/resource-loader.ts`：查看 `loadProjectContextFiles()` 的目录遍历优先级与 linked worktree 防重复逻辑。
- `packages/coding-agent/src/core/compaction/compaction.ts`：阅读 `findCutPoint()` 如何计算 `firstKeptEntryId` 并处理 split-turn 场景。

**下一章预告**：下一章《第 12 章 Tool 与 Skill：原子能力和渐进披露》将深入内置工具的截断与并发执行细节，厘清可执行函数（Tool）与按需工作流说明书（Skill）的边界。

# 第 12 章 Tool 与 Skill：能力和说明书的边界

> **Tool** 是模型可以调用的运行时函数；**Skill** 是模型按需读取的 Markdown 工作流程说明。Pi 没有内置名为 `Skill` 的特殊工具，Skill 的读取与执行完全复用普通工具。

## 12.1 `AgentTool` 的真实契约

在 `packages/agent/src/types.ts` 中，`AgentTool` 继承自 `pi-ai` 的 `Tool`（包含 `name`、`description`、`parameters`），并补齐了运行时所需的展示标签、参数预处理、执行函数与调度策略：

```ts
interface AgentTool<TParameters extends TSchema = TSchema, TDetails = any> extends Tool<TParameters> {
  /** UI 展示用的可读名称（必填） */
  label: string;
  /** 可选：在 schema 校验前对模型传来的原始参数做兼容整理 */
  prepareArguments?: (args: unknown) => Static<TParameters>;
  /** 实际执行逻辑；失败时直接抛错，由 loop 统一封装为错误结果 */
  execute: (
    toolCallId: string,
    params: Static<TParameters>,
    signal?: AbortSignal,
    onUpdate?: AgentToolUpdateCallback<TDetails>,
  ) => Promise<AgentToolResult<TDetails>>;
  /** 可选：耐久执行恢复策略（"never" 表示不安全重试，"safe" 表示可重放） */
  replay?: "never" | "safe";
  /** 可选：单工具执行模式覆盖，默认为 "parallel" */
  executionMode?: "sequential" | "parallel";
}
```

发送给 Provider 的只有 `name`、`description` 和 TypeBox 生成的 JSON Schema；`label`、`prepareArguments` 和 `execute` 都留在本地。`onUpdate` 用于向 UI 推送流式中间进度（例如 `bash` 实时输出），不会成为模型上下文；只有最终返回的 `AgentToolResult` 会变成 `ToolResultMessage`。

## 12.2 8 个内置工具与工程细节

`packages/coding-agent/src/core/tools/index.ts` 定义了全部 8 个内置工具：

| 工具 | 默认启用 | 核心作用 | 关键工程实现 |
|---|---:|---|---|
| `read` | 是 | 读文本文件或图片 | 头部截断（2000 行 / 50KB）；默认开启图片自动缩放（`autoResizeImages: true`）以控制多模态 token |
| `bash` | 是 | 执行 POSIX shell 命令 | 尾部截断（保留最后 2000 行 / 50KB，方便看到末尾报错）；完整输出写入临时文件并返回路径 |
| `powershell` | 否 | 执行 PowerShell 命令 | 与 `bash` 相同的尾部截断与临时文件保存策略，适配 Windows/跨平台 PowerShell 场景 |
| `edit` | 是 | 精确替换文件文本 | 支持单次调用传入 `edits[]` 多处非重叠替换；通过 `prepareArguments` 兼容单对象/JSON 字符串参数；经 `withFileMutationQueue` 按文件路径串行化写操作，防止并发竞态 |
| `write` | 是 | 创建或覆盖完整文件 | 自动创建父目录；同样经过文件写队列保护 |
| `grep` | 否 | 按正则/关键词搜索内容 | 底层封装 `rg`（ripgrep）；单行匹配最长截断为 500 字符（`GREP_MAX_LINE_LENGTH`） |
| `find` | 否 | 按通配模式查找文件 | 底层封装 `fd`；头部截断 |
| `ls` | 否 | 列出目录项 | 头部截断 |

### 几个容易踩坑的跨平台与截断细节

1. **统一的双阈值截断（`tools/truncate.ts`）**：默认上限为 `DEFAULT_MAX_LINES = 2000` 行和 `DEFAULT_MAX_BYTES = 50KB`，先触发哪个按哪个截断。
   - `read`、`find`、`ls` 使用 `truncateHead`（保留头部），因为读代码和列目录通常需要从头看起，并提示如何用 `offset`/`limit` 继续分页；
   - `bash`、`powershell` 使用 `truncateTail`（保留尾部），因为构建和测试失败的报错信息几乎总在输出末尾，同时把完整输出落盘到临时文件供模型按需 `read`。
2. **macOS NFD 路径回退（`tools/path-utils.ts`）**：macOS 文件系统常把带音标或特殊字符的文件名（例如法语截图名）存成 Unicode NFD 分解形式，而模型或用户输入通常是 NFC 组合形式。路径解析在直接查找失败时会自动尝试 `normalize("NFD")` 变体及弯引号组合，避免“文件明明存在却报 ENOENT”。
3. **工具不是沙箱**：所有内置工具都以启动 Pi 的操作系统用户权限运行，参数校验和截断解决的是正确性与 token 预算，不是权限隔离。

## 12.3 参数校验与错误闭环

一次工具调用在 `agent-loop.ts` 中的真实流水线如下：

```mermaid
flowchart LR
  C["模型 toolCall"] --> P["prepareArguments\n(可选兼容整理)"]
  P --> V["TypeBox Schema 校验"]
  V --> B["beforeToolCall\n(Extension tool_call)"]
  B --> E["tool.execute()"]
  E --> A["afterToolCall\n(Extension tool_result)"]
  A --> R["ToolResultMessage"]
```

无论在哪一步失败（工具不存在、参数校验不通过、被 `beforeToolCall` 阻断，或 `execute` 抛错），Agent Loop 都会生成一个带 `isError: true` 的 `ToolResultMessage`，确保每个 `toolCallId` 都有配对结果，不会因为悬空的 tool call 导致 Provider 拒绝下一轮请求。

## 12.4 并行执行与有序回写

默认情况下，如果一条 `assistant` 消息同时发出多个工具调用，Agent Loop 以 `parallel` 模式执行，同时保持消息历史的严格顺序：

1. **串行 Preflight**：按模型返回的原始顺序，依次为每个工具调用发出 `tool_execution_start`，执行查找、参数校验和 `beforeToolCall`；
2. **并发执行**：通过预检的工具通过 `Promise.all` 并发运行；
3. **按完成顺序通知 UI**：哪个工具先完成，就先跑 `afterToolCall` 并立刻发出 `tool_execution_end`，让 TUI 第一时间更新完成状态；
4. **按调用顺序写入上下文**：全部工具 settle 后，按模型原 `toolCalls` 顺序依次发出并写入 `ToolResultMessage`。

例如，模型在同一轮先后发出 `call_1: bash("npm test")`（耗时 3 秒）和 `call_2: read("README.md")`（耗时 20 毫秒），真实事件时序是：

```text
t=0ms   : tool_execution_start (call_1: bash)  -> preflight 通过
t=1ms   : tool_execution_start (call_2: read)  -> preflight 通过
          [call_1 与 call_2 并发执行]
t=21ms  : tool_execution_end   (call_2: read)  <- 先完成，UI 立刻显示完成
t=3001ms: tool_execution_end   (call_1: bash)  <- 后完成
t=3002ms: message_start/end    (ToolResultMessage for call_1)  <- 严格按调用顺序入上下文
t=3003ms: message_start/end    (ToolResultMessage for call_2)
```

如果这一批里有任何一个目标工具声明了 `executionMode: "sequential"`，整批调用会自动切换为严格串行执行。

## 12.5 Skill 的结构、发现与过滤规则

Skill 是一个包含 `SKILL.md` 的目录，可附带 `scripts/`、`references/`、`assets/` 等辅助文件：

```text
pdf-review/
├── SKILL.md
├── scripts/
├── references/
└── assets/
```

`SKILL.md` 通过 YAML frontmatter 声明元数据：

```md
---
name: pdf-review
description: Review PDF structure and extract tables. Use for PDF tasks.
disable-model-invocation: false
---

# PDF review

Read references/format.md when validating tables.
```

关键校验与发现规则（`packages/coding-agent/src/core/skills.ts`）：

- **名称与描述限制**：`name` 最长 64 字符（仅允许小写字母、数字和单个连字符），`description` 最长 1024 字符。缺少 `description` 的 Skill 不会加载；同名冲突时保留先发现的 Skill 并记录诊断；
- **隐藏自动触发**：设置 `disable-model-invocation: true` 后，该 Skill 不会出现在系统提示的 `<available_skills>` 中，模型无法自主发现它，但用户仍可通过 `/skill:<name>` 手动展开；
- **忽略规则**：扫描目录时自动跳过以 `.` 开头的文件/目录和 `node_modules`，并遵守目录中的 `.gitignore`、`.ignore` 和 `.fdignore` 规则；
- **加载位置**：全局 `~/.pi/agent/skills/` 和 `~/.agents/skills/`；已信任项目的 `.pi/skills/` 与从 `cwd` 向上发现的 `.agents/skills/`；package、settings 及显式 `--skill <path>`（即使开启 `--no-skills`，显式 `--skill` 仍会加载）。

## 12.6 渐进披露与 `/skill:name` 展开格式

### 1. 系统提示中的 `<available_skills>`

只要当前启用了 `read` 或 `bash` 工具，`buildSystemPrompt()` 就会调用 `formatSkillsForPrompt()` 在系统提示中注入如下 XML（启用 `read` 时提示用 `read` 读取，仅启用 `bash` 时回退为提示用 `bash` 读取；两者都禁用则不注入）：

```xml
The following skills provide specialized instructions for specific tasks.
Use the read tool to load a skill's file when the task matches its description.
When a skill file references a relative path, resolve it against the skill directory (parent of SKILL.md / dirname of the path) and use that absolute path in tool commands.

<available_skills>
  <skill>
    <name>pdf-review</name>
    <description>Review PDF structure and extract tables. Use for PDF tasks.</description>
    <location>/Users/dev/.pi/agent/skills/pdf-review/SKILL.md</location>
  </skill>
</available_skills>
```

```mermaid
sequenceDiagram
  participant R as ResourceLoader
  participant M as Model
  participant T as read / bash tool
  R->>M: 系统提示中仅注入 <available_skills> 索引
  M->>T: 读取 /path/to/pdf-review/SKILL.md
  T-->>M: 返回完整操作步骤
  M->>T: 按说明读取 references 或运行 scripts
```

### 2. `/skill:name [args]` 的强制展开格式

当用户输入 `/skill:pdf-review 检查第 3 页表格` 时，`AgentSession._expandSkillCommand()` 会直接读取该 `SKILL.md`、剥离 frontmatter，并把用户消息展开成下面这个固定格式再发给模型：

```xml
<skill name="pdf-review" location="/Users/dev/.pi/agent/skills/pdf-review/SKILL.md">
References are relative to /Users/dev/.pi/agent/skills/pdf-review.

# PDF review

Read references/format.md when validating tables.
</skill>

检查第 3 页表格
```

整个过程只是把 Skill 正文展开成普通用户消息，不涉及任何特殊工具调用。

## 12.7 Extension 注册自定义工具

Extension 通过 `pi.registerTool()` 注册 `ToolDefinition`（除了 `AgentTool` 的字段外，还支持提供 TUI 渲染和 HTML 导出渲染函数），最终由运行时统一包装为 `AgentTool` 交给 Agent Loop。需要做权限审批或审计时，可以在 `tool_call` / `tool_result` 事件中拦截，或者直接用 `--tools` / `pi.setActiveTools()` 缩小可用工具集。

## 12.8 本章结论

Tool 定义“模型能做什么动作”，Skill 定义“模型应按什么流程组合这些动作”。理解内置工具的截断策略、文件写队列、并行乱序完成与有序回写，以及 Skill 的渐进披露与 XML 展开机制，就能准确预测模型的工具行为并编写可靠的自定义工具与 Skill。

## 12.9 本章小结与阅读打卡

**本章要点**
- `AgentTool` 在本地封装 `execute()` 与 `prepareArguments`，仅把名称、描述和 TypeBox Schema 发给模型；任何环节失败都会生成配对的错误 `ToolResultMessage`。
- 内置工具按场景区分头部截断（`read`/`find`/`ls`）与尾部截断（`bash`/`powershell`），通过文件写队列防并发竞态，并做 macOS NFD 路径回退。
- Skill 是带 YAML frontmatter 的 `SKILL.md`，平时仅以 `<available_skills>` 索引暴露给模型按需读取，用户输入 `/skill:name` 时直接展开正文发送。

**源码阅读打卡**
- `packages/coding-agent/src/core/tools/index.ts`：浏览全部 8 个内置工具的装配方式以及默认工具集与只读工具集的组合。
- `packages/coding-agent/src/core/skills.ts`：查看 Skill 的目录发现规则、frontmatter 校验以及 `formatSkillsForPrompt()` 的 XML 生成。

**下一章预告**：下一章《第 13 章 安全边界：Pi 没有内置权限系统》将直面工具直接以本机用户权限运行的风险，系统梳理项目 Trust、工具裁剪、Extension 拦截与容器隔离四道防线。

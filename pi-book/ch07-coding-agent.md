# 第 7 章 pi-coding-agent：从通用内核到可用产品

> 本章对应 `packages/coding-agent/`。前面各章分别介绍了模型层（`pi-ai`）、循环引擎（`pi-agent-core`）、终端界面（`pi-tui`）和可观测性（`pi-telemetry`）；`pi-coding-agent` 是把这些基础设施装配成完整 `pi` CLI、SDK 和扩展宿主的产品层。

## 7.1 装配层架构：Runtime、Session 与 Services

```mermaid
flowchart TB
  CLI["CLI 引导与参数解析（cli.ts / main.ts）"] --> Runtime["AgentSessionRuntime"]
  SDK["createAgentSession() SDK"] --> Session["AgentSession"]
  Runtime --> Services["AgentSessionServices（按 cwd 绑定）"]
  Runtime --> Session
  Session --> Agent["pi-agent-core Agent"]
  Agent --> AI["pi-ai Models / Provider"]
  Session --> Tools["read / bash / edit / write 等工具"]
  Session --> Store["SessionManager JSONL"]
  Session --> Ext["ExtensionRunner"]
  CLI --> Modes["interactive / print / json / rpc 前端"]
```

底层 `Agent` 只关心消息列表、模型、工具定义和执行循环。`AgentSession` 在它之上装配了完整的产品能力：

- 会话树持久化与自动保存（`SessionManager`）；
- 模型与 thinking level 切换；
- 上下文压缩（compaction）与分支摘要（branch summary）；
- Prompt template、Skill 与 Extension 运行时；
- 面向前端的 `AgentSessionEvent` 事件流与工具输出格式化。

`AgentSessionRuntime` 位于 `AgentSession` 外层，负责持有“当前 `AgentSession` + 绑定到其工作目录的 `AgentSessionServices`”，并统一编排会话替换（`/new`、`/resume`、`/fork`、`/clone`、`/import`）。

## 7.2 启动顺序：为什么先解析会话再创建 Services

CLI 启动经过 `cli.ts` -> `cli/setup.ts` -> `main.ts`：

1. **进程引导（`cli.ts` / `cli/setup.ts` / `config.ts`）**：`setupCli()` 设置进程名 `process.title = APP_NAME`、环境变量 `PI_CODING_AGENT=true` 与 `AI_AGENT=pi`、屏蔽 Node 噪声 warning，并在任何请求发出前初始化 `undici` HTTP dispatcher。`config.ts` 集中管理应用名、版本、配置目录（`~/.pi/agent`）及安装方式探测。
2. **短路子命令**：`main.ts` 优先处理不进入会话循环的独立子命令，包括认证命令（`pi auth`）、包管理命令（`pi install/remove/update/list`）与配置命令（`pi config`）。
3. **参数解析与模式判定**：调用 `parseArgs()` 解析参数，调用 `resolveAppMode()` 确定运行模式（`interactive`、`print`、`json` 或 `rpc`）。
4. **一次性迁移与会话解析**：在创建项目级服务**之前**，先执行 `runMigrations(cwd)`（例如把旧版 `oauth.json` 与 `settings.json` 中的 `apiKeys` 迁移到 `auth.json`），再调用 `createSessionManager()` 确定要打开的会话文件及其真实工作目录 `sessionCwd`。
5. **创建按 `sessionCwd` 绑定的服务与会话**：最后才调用 `createAgentSessionServices(sessionCwd)` 解析项目 trust、项目设置、扩展、Skills、模型与主题，并构造 `AgentSessionRuntime`。

```mermaid
flowchart LR
  A["cli.ts -> setupCli()"] --> B["短路子命令: auth / install / config"]
  B --> C["parseArgs() + resolveAppMode()"]
  C --> D["runMigrations(cwd)"]
  D --> E["createSessionManager() 确定 sessionCwd"]
  E --> F["createAgentSessionServices(sessionCwd)"]
  F --> G["createAgentSessionFromServices()"]
  G --> H["启动所选前端"]
```

### 为什么 `/resume` 跨目录恢复必须重建 `AgentSessionServices`

**问题**：用户可能在 `/work/project-a` 启动了 `pi`，但随后执行 `/resume` 选择了之前在 `/work/project-b` 创建的会话（或者启动时直接传了 `--session <id>` 指向另一个项目）。如果仅仅把 `SessionManager` 的消息历史替换掉，模型看到的是 `project-b` 的对话，但手里的工具工作目录、项目设置、扩展和上下文文件却还是 `project-a` 的。

**具体追踪（`AgentSessionRuntime.switchSession()`）**：
1. 触发旧会话的 `session_before_switch` 事件，允许扩展按需取消切换。
2. `SessionManager.open(sessionPath)` 读取目标 JSONL 头部，解析出目标会话的 `sessionCwd`（`/work/project-b`），并校验该目录存在。
3. 执行 `teardownCurrent("resume")`：先中止旧会话正在进行的回复（确保半截工具结果落盘），派发 `session_shutdown`，调用 `beforeSessionInvalidate` 摘除旧扩展挂在 TUI 上的组件，最后 `session.dispose()`。
4. 调用 `createRuntime({ cwd: sessionCwd, ... })`：针对 `/work/project-b` 重新检查项目 trust，重新调用 `createAgentSessionServices(sessionCwd)` 加载 `project-b` 的设置、扩展、Skills、模型与工具，创建新的 `AgentSession`。
5. 调用 `rebindSession(newSession)`，让前端 UI 或 SDK 调用方重新订阅新会话的事件流。

**方案**：把“进程级固定输入”（全局目录、CLI 参数、stdio）与“cwd 绑定状态”（`AgentSessionServices`）清晰拆开，使得跨目录启动或 `/resume` 都能干净地切换整个项目上下文，不会残留上一个项目的扩展或路径状态。

## 7.3 产品层核心子模块一览

除了会话核心外，`packages/coding-agent/src/` 还包含以下支撑日常产品体验的模块：

- **包管理与配置 CLI（`package-manager-cli.ts`）**：提供 `pi install`、`pi remove`、`pi update`、`pi list` 和 `pi config` 子命令，用于安装/卸载扩展与资源包、执行自更新以及交互式开关已安装资源。
- **认证子命令（`cli/auth-command.ts` / `cli/auth-check.ts`）**：提供 `pi auth check`、`pi auth print-api-key` 和 `pi auth print-bearer-token`，供脚本或外部工具在无需启动完整 Agent 的情况下校验登录状态或获取凭据。
- **内置隐藏扩展（`src/extensions/index.ts`）**：通过 `builtInExtensions` 自动装配产品内建扩展，当前包含 `llama.cpp`（本地模型管理与集成支持，`hidden: true`），无需用户手动安装。
- **实验性多进程架构（`src/experimental/`）**：基于第 16 章的远程协议探索 coordinator + `server` + `session-worker` + `client-tui` 的多进程分离架构，支持把会话运行在独立 worker 进程中并通过客户端接入。

## 7.4 内置工具集合

在 `src/core/tools/index.ts` 中，所有内置工具共有 8 个，分为默认启用和按需启用两类：

- **默认编码工具（`createCodingTools`）**：
  - `read`：读取文本文件或受支持的图像；
  - `bash`：在当前工作目录执行 shell 命令；
  - `edit`：按精确文本匹配局部替换文件内容；
  - `write`：写入完整文件。
- **可选内置工具**：`powershell`、`grep`、`find`、`ls`。可以通过 `--tools` 参数或 SDK 选项（如 `createReadOnlyTools` / `createAllTools`）按需组合。

每个工具在 `coding-agent` 层完成路径解析、大输出截断（`truncate.ts`）、图片尺寸适配、流式进度上报和 TUI 渲染，向下统一收敛为 `pi-agent-core` 消费的 `AgentTool`。

## 7.5 Slash Command、模板、Skill 与 Extension

产品层提供四种扩展与交互机制，各自职责明确：

| 机制 | 触发方式 | 作用内容 | 能否运行 TypeScript |
|---|---|---|---|
| 内置 Slash Command | 用户输入 `/命令` | 执行产品内建操作，如 `/model`、`/resume` | 产品内置实现 |
| Prompt Template | 用户输入 `/模板名` | 将 Markdown 模板展开为普通提示词发送给模型 | 否 |
| Skill | 模型按需触发或用户输入 `/skill:name` | 读取工作流说明与附带资源文件 | 可指导模型执行脚本 |
| Extension | 运行时自动加载 | 注册事件钩子、自定义工具、命令、Provider 与 UI 组件 | 是 |

`src/core/slash-commands.ts` 声明了全部 23 个内置 slash command 目录，具体执行逻辑分布在交互模式与 `AgentSessionRuntime` 中：

- **模型与推理**：`/model`、`/thinking`、`/scoped-models`
- **会话生命周期与分支**：`/new`、`/resume`、`/tree`、`/fork`、`/clone`、`/compact`、`/name`、`/session`
- **导入、导出与剪贴板**：`/export`、`/import`、`/share`、`/copy`
- **设置、安全与认证**：`/settings`、`/trust`、`/login`、`/logout`
- **运行维护与帮助**：`/reload`、`/changelog`、`/hotkeys`、`/quit`

## 7.6 资源发现与项目 Trust 边界

`DefaultResourceLoader` 统一汇总全局目录、项目目录、已安装包、配置文件和 CLI 参数传入的扩展、Skills、模板、主题与系统提示词。

**项目 Trust（信任门禁）**用于控制打开一个陌生代码库时，是否自动加载该项目目录下的**可执行或可改变运行时行为的项目资源**——包括项目本地设置、项目扩展、Skills、prompts、themes、system prompt 文件和项目包。

需要注意 trust 的明确边界：`AGENTS.override.md`、`AGENTS.md`、`CLAUDE.md` 等纯文本上下文文件（context files）属于给模型阅读的项目说明，不受项目 trust 开关拦截（除非通过 `--no-context-files` 显式关闭）。项目 trust 是一道“项目资源加载门”，不是 prompt-injection 防火墙，也不是工具执行沙箱。

## 7.7 会话树、Leaf 与 Compaction

`SessionManager` 将每个会话持久化为单个 JSONL 文件：

```text
~/.pi/agent/sessions/--<encoded-cwd>--/<timestamp>_<uuid>.jsonl
```

文件中的每条记录（entry）都带有 `id` 和 `parentId`，共同构成一棵会话树：

- **Leaf（活动叶节点）**：指当前对话停留在会话树中的哪一条 entry 指针。每次追加新消息都会挂在当前 leaf 下并推进 leaf；执行 `/tree` 可以在同一个 JSONL 文件内把 leaf 切换到历史分支继续对话，而 `/fork` 和 `/clone` 会复制出新的会话文件。
- **Compaction（上下文压缩）**：指对话变长接近模型上下文窗口上限时，将较早的一段历史总结为一条紧凑摘要的过程。Pi 执行 compaction 时**不会删除历史 entry**，而是追加一条摘要 entry；构建发送给模型的上下文时，用该摘要加最近保留的消息替代较早历史，原始记录仍保留在文件里以便导航、导出和排查。

## 7.8 工具执行的安全模型

Pi 默认直接以当前操作系统用户和进程权限执行内置工具（例如 `bash`、`edit`、`write`），不内置阻塞式的工具权限弹窗。生产或高风险场景通过三层手段控制边界：

1. **项目 Trust**：阻止未批准仓库中的项目扩展和项目设置自动加载。
2. **工具裁剪与 Extension 拦截**：通过 `--tools` / `--no-tools` 缩小可用工具集，或编写扩展在 `tool_call` 事件中实现自定义审批与阻断逻辑（官方 `examples` 中的 `permission-gate.ts` 展示了这类做法）。
3. **系统级隔离**：需要严格限制文件系统、网络或凭据访问时，在容器、虚拟机或 OS 沙箱中运行 `pi`。

## 7.9 前端只是事件消费者

交互模式（Interactive mode）订阅 `AgentSessionEvent`，把模型流式输出中的 **delta（增量片段，即模型每次吐出的小段新增文本、思考内容或工具参数碎片）**、工具执行进度、compaction 状态和消息队列变化映射为 TUI 组件更新，再触发终端重绘。

Print、JSON 和 RPC 模式消费完全相同的 `AgentSessionEvent` 事件流，只是换了输出和输入方式。正因为核心业务状态完全保留在 `AgentSession` 而非 TUI 组件中，开发者才能直接通过 SDK 构建桌面端、Web 端或自动化流水线，而无需模拟终端。

## 7.10 本章结论

`pi-coding-agent` 通过清晰的分层把底层能力装配为完整产品：`cli.ts`/`setup.ts` 负责进程引导，`main.ts` 先执行迁移并解析会话 `cwd` 再构造 `AgentSessionServices`，`AgentSessionRuntime` 管理跨目录会话替换，而前端模式与扩展则以统一事件接口接入。下一章将详细拆解 CLI 的四种运行模式及其进程通信契约。

## 7.11 本章小结与阅读打卡

**本章要点**
- `pi-coding-agent` 通过 `AgentSessionRuntime`、`AgentSessionServices`（按 `cwd` 绑定）和 `AgentSession` 将底层 `Agent` 装配成完整产品。
- 启动时先执行一次性迁移并解析目标会话的 `sessionCwd`，再构造项目级 Services，从而保证跨目录 `/resume` 不会残留旧项目状态。
- 所有前端模式（Interactive/Print/JSON/RPC）和 SDK 都只是 `AgentSessionEvent` 的消费者，业务状态不耦合在 TUI 中。

**源码阅读打卡**
- `packages/coding-agent/src/main.ts`：按启动顺序通读短路子命令、参数解析、迁移和 `createAgentSessionServices()` 的装配流程。
- `packages/coding-agent/src/core/agent-session-runtime.ts`：查看 `switchSession()` 如何在跨目录切换时拆旧建新并重新绑定事件。

**下一章预告**：下一章《第 8 章 Interactive、Print、JSON 与 RPC》将深入拆解四种 CLI 运行模式的判定规则、stdout 防污染机制以及 RPC 双向协议的工程细节。

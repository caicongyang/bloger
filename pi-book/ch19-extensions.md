# 第 19 章 Extension：真实 API 与生命周期

> Extension 是由 jiti 加载的 TypeScript 模块，以默认导出的注册函数接收 `ExtensionAPI`。

## 19.1 最小扩展

新建 `hello-ext.ts`：

```ts
import { Type } from "@earendil-works/pi-ai";
import {
  defineTool,
  type ExtensionAPI,
} from "@earendil-works/pi-coding-agent";

const helloTool = defineTool({
  name: "hello",
  label: "Hello",
  description: "Greet one person",
  parameters: Type.Object({
    name: Type.String({ description: "Name to greet" }),
  }),
  async execute(_toolCallId, params, _signal, _onUpdate, _ctx) {
    return {
      content: [{ type: "text", text: `Hello, ${params.name}!` }],
      details: { greeted: params.name },
    };
  },
});

export default function register(pi: ExtensionAPI) {
  pi.registerTool(helloTool);
  pi.registerCommand("hello", {
    description: "Show a greeting",
    handler: async (args, ctx) => {
      ctx.ui.notify(`Hello, ${args.trim() || "world"}`, "info");
    },
  });
}
```

Tool 是给模型调用的；command 是给用户输入 `/hello` 调用的。二者可以共存，不会自动互相注册。

## 19.2 加载位置

常见加载来源：

- 全局：`~/.pi/agent/extensions/*.ts` 或 `~/.pi/agent/extensions/<name>/index.ts`；
- 已信任项目：`.pi/extensions/`；
- 已安装的 Pi Package 与 settings 配置；
- CLI 显式加载：`-e <path>` / `--extension <path>`。

带外部 npm 依赖的扩展使用目录结构、`package.json` 和独立的依赖安装。项目级 Extension 受 project trust 保护；全局和 CLI 显式加载的 Extension 可在 project trust 决定前运行，并可通过 `pi.on("project_trust", ...)` 参与信任决策。

## 19.3 核心能力全景：`ExtensionAPI`、`ExtensionUIContext` 与事件

### `ExtensionAPI` 注册与动作

| 类别 | 主要 API | 用途 |
|---|---|---|
| 事件与通信 | `pi.on()`、`pi.events` | 订阅生命周期事件；通过共享 `EventBus` 在扩展间通信 |
| 工具与命令 | `pi.registerTool()`、`pi.registerCommand()`、`pi.registerShortcut()`、`pi.registerFlag()`、`pi.getFlag()` | 扩展模型工具、斜杠命令、快捷键和 CLI flag |
| 渲染与 Provider | `pi.registerMessageRenderer()`、`pi.registerEntryRenderer()`、`pi.registerProvider()`、`pi.unregisterProvider()` | 自定义 `CustomMessage` / `CustomEntry` 渲染，或注册模型 Provider |
| 会话与状态 | `pi.sendMessage()`、`pi.sendUserMessage()`、`pi.appendEntry()`、`pi.setSessionName()`、`pi.setLabel()` | 注入消息、写入持久化状态、维护会话元数据 |
| 运行时控制 | `pi.exec()`、`pi.getActiveTools()`、`pi.setActiveTools()`、`pi.setModel()`、`pi.setThinkingLevel()` | 执行子进程命令、切换当前工具集/模型/思考等级 |

### `ExtensionUIContext` 与 `ctx.hasUI` / `ctx.mode`

在事件和命令回调中，上下文 `ctx` 提供 `ctx.ui`、`ctx.hasUI` 和 `ctx.mode`（`"tui" | "rpc" | "json" | "print"`）：

- **`ctx.hasUI`**：表示是否支持对话式 UI（`confirm`、`select`、`input`、`editor`、`notify`、`setStatus`）。它在 **TUI 模式和 RPC 模式**下都为 `true`（RPC 通过 `extension_ui_request` 协议向外部宿主请求交互）；仅在 **`print` 和 `json` 模式**下为 `false`。
- **`ctx.mode === "tui"`**：用于守卫仅终端交互模式支持的组件级 UI，包括：
  - `ctx.ui.custom()`：弹出带键盘焦点的自定义组件或 overlay；
  - `ctx.ui.setWidget()`：在编辑器上方或下方常驻状态卡片；
  - `ctx.ui.setFooter()` / `ctx.ui.setHeader()`：替换页脚或启动页头；
  - `ctx.ui.setEditorComponent()`：定制输入编辑器（例如 Vim 模式，继承 `CustomEditor`）；
  - `ctx.ui.onTerminalInput()`：拦截原始终端按键输入。

### `ExtensionCommandContext`（仅斜杠命令可用）

`pi.registerCommand()` 的 `handler(args, ctx)` 收到的是 `ExtensionCommandContext`，在 `ExtensionContext` 基础上额外提供会话控制方法：

- `ctx.waitForIdle()`：等待当前流式回合结束；
- `ctx.newSession()`、`ctx.fork()`、`ctx.switchSession()`：创建、分叉或切换会话文件；
- `ctx.navigateTree()`：在会话树中跳转到其他节点；
- `ctx.reload()`：重新加载扩展、Skill、Prompt、Theme 和 Context 文件。

### 高频生命周期事件

除了 `session_start`、`session_tree`、`session_shutdown`、`before_agent_start`、`context`、`agent_end`、`tool_call` 之外，以下三个事件在实战中也很常用：

- `input`：用户输入进入 Agent 前触发，可返回 `{ action: "transform", text }` 改写输入，或 `{ action: "handled" }` 直接拦截处理；
- `user_bash`：用户输入 `!cmd` 或 `!!cmd` 时触发，可替换底层 `BashOperations`（例如把命令路由进沙箱）或直接返回结果；
- `tool_result`：工具执行完成后、送回模型前触发，可修改或脱敏 `content`、`details` 与 `isError`。

## 19.4 阻断工具调用与类型守卫

`ToolCallEvent` 是内置工具与自定义工具的联合类型，直接写 `event.toolName === "bash"` 无法让 TypeScript 收窄 `event.input`。应使用包根导出的 `isToolCallEventType()` 类型守卫：

```ts
import {
  isToolCallEventType,
  type ExtensionAPI,
} from "@earendil-works/pi-coding-agent";

const DESTRUCTIVE_PATTERNS = [
  /\brm\s+(-rf?|--recursive)\b/i,
  /\bsudo\b/i,
  /\bgit\s+reset\s+--hard\b/i,
];

function looksDestructive(command: string): boolean {
  return DESTRUCTIVE_PATTERNS.some((pattern) => pattern.test(command));
}

export default function protect(pi: ExtensionAPI) {
  pi.on("tool_call", async (event, ctx) => {
    if (!isToolCallEventType("bash", event)) return;

    const command = event.input.command; // 自动收窄为 string
    if (!looksDestructive(command)) return;

    if (!ctx.hasUI) {
      return { block: true, reason: "Policy requires interactive approval" };
    }

    const approved = await ctx.ui.confirm("Run command?", command, {
      signal: ctx.signal,
    });
    if (!approved) {
      return { block: true, reason: "Rejected by user" };
    }
  });
}
```

正则匹配只用于降低误操作：shell 引号、变量展开和间接脚本可以绕过字符串黑名单。强安全边界仍应由容器或 VM 提供。

### 区分三种 `AbortSignal`

扩展开发中会遇到三个不同的取消信号，各自作用域不同：

1. `ctx.signal`：当前正在流式运行的 Agent 回合的中断信号；Agent 空闲时为 `undefined`。适合传给事件回调中的 `ctx.ui.confirm(..., { signal: ctx.signal })` 或外部请求。
2. `tool.execute(..., signal, ...)` 的第 3 个参数：本次工具执行的专用 `AbortSignal`，用户按 Esc 中断或会话关闭时会触发，应传给 `fetch` / `pi.exec` / 子进程清理逻辑。
3. `event.signal`：仅出现在可取消的特定事件上（如 `session_before_compact`、`session_before_tree`），用于取消压缩或树导航操作。

## 19.5 保存和恢复状态（跟随会话树分支）

模块级变量在 `/reload`、新进程和会话分支切换后不可依赖。持久状态应通过 `pi.appendEntry()` 写入 `CustomEntry`，并从 `ctx.sessionManager.getBranch()` 恢复，同时监听 `session_start` 和 `session_tree`：

```ts
import {
  isToolCallEventType,
  type CustomEntry,
  type ExtensionAPI,
  type ExtensionContext,
  type SessionEntry,
} from "@earendil-works/pi-coding-agent";

interface AuditState {
  count: number;
}

function isAuditEntry(entry: SessionEntry): entry is CustomEntry<AuditState> {
  return entry.type === "custom" && entry.customType === "audit-state";
}

function readCount(data: unknown): number {
  if (typeof data !== "object" || data === null) return 0;
  const count = (data as { count?: unknown }).count;
  return typeof count === "number" && Number.isInteger(count) && count >= 0
    ? count
    : 0;
}

export default function auditExtension(pi: ExtensionAPI) {
  let count = 0;

  const restore = (ctx: ExtensionContext) => {
    // 使用 getBranch() 而不是 getEntries()，避免读到其他分支的状态
    const last = ctx.sessionManager.getBranch().filter(isAuditEntry).pop();
    // 当前分支没有记录时重置为 0，避免残留上一个分支的内存值
    count = readCount(last?.data);
  };

  pi.on("session_start", (_event, ctx) => restore(ctx));
  pi.on("session_tree", (_event, ctx) => restore(ctx));

  pi.on("tool_call", (event) => {
    if (!isToolCallEventType("bash", event)) return;
    count += 1;
    pi.appendEntry<AuditState>("audit-state", { count });
  });

  pi.registerCommand("audit-count", {
    description: "Show bash call count on current branch",
    handler: async (_args, ctx) => {
      ctx.ui.notify(`Bash calls on this branch: ${count}`, "info");
    },
  });
}
```

`CustomEntry` 只保存在会话树中，不会发给模型。如果需要让模型看到状态，使用 `pi.sendMessage()` 发送 `CustomMessage`，并按需设置 `display` 和 `deliverAs`。

## 19.6 资源清理与导入边界

扩展创建的 watcher、timer、子进程、overlay 和网络连接，都应在 `pi.on("session_shutdown", ...)` 中释放，防止 `/reload` 或切换会话后泄露句柄。

所有类型和辅助函数都应从 `@earendil-works/pi-coding-agent`、`@earendil-works/pi-ai`、`@earendil-works/pi-tui` 包根导入，不要从 `src/core/...` 内部路径导入。

## 19.7 如何测试与调试扩展

### 1. 手动运行与热调试

用 `-e` 单独加载待测扩展，配合 `--verbose` 查看加载和注册诊断：

```bash
pi -e ./hello-ext.ts --verbose
```

启动后在交互界面中：

1. 输入 `/hello world`，底部应弹出提示 `Hello, world`；
2. 修改 `hello-ext.ts` 保存后，输入 `/reload`，Pi 会销毁旧扩展实例（触发 `session_shutdown`）并重新加载新代码，无需重启进程；
3. 验证非交互路径：`pi --no-session -e ./hello-ext.ts -p "Use the hello tool to greet Alice"`。

**为什么扩展里不能用 `console.log()`？**

- 在 TUI 模式下，Pi 接管了整个终端屏幕；直接向 `stdout` 写日志会破坏行列布局和差分渲染；
- 在 `--mode json` 和 `--mode rpc` 模式下，`stdout` 是严格的 JSONL 协议通道；任何非 JSON 文本都会直接导致调用方解析失败。

调试输出应改用：

- 交互提示：`ctx.ui.notify("debug info", "info")`；
- 诊断日志：`process.stderr.write("[my-ext] ...\n")` 或追加写入临时日志文件（如 `/tmp/my-ext.log`）。

### 2. 不花 API 费用的自动化测试（Faux Provider）

使用 `@earendil-works/pi-ai/providers/faux` 提供的 `fauxProvider` 和 `createAgentSession`，可以在本地完全离线地测试工具注册、`tool_call` 拦截和状态持久化：

```ts
import {
  fauxAssistantMessage,
  fauxProvider,
  fauxToolCall,
} from "@earendil-works/pi-ai/providers/faux";
import {
  createAgentSession,
  DefaultResourceLoader,
  SessionManager,
  SettingsManager,
} from "@earendil-works/pi-coding-agent";
import myExtension from "./hello-ext.ts";

async function testHelloExtension() {
  const faux = fauxProvider();
  faux.setResponses([
    fauxAssistantMessage(fauxToolCall("hello", { name: "Alice" })),
    fauxAssistantMessage("Greeted Alice."),
  ]);

  const cwd = process.cwd();
  const settingsManager = SettingsManager.inMemory();
  const resourceLoader = new DefaultResourceLoader({
    cwd,
    settingsManager,
    noExtensions: true,
    noSkills: true,
    noPromptTemplates: true,
    noThemes: true,
    extensionFactories: [
      (pi) => pi.registerProvider(faux.provider),
      myExtension,
    ],
  });
  await resourceLoader.reload();

  const { session } = await createAgentSession({
    cwd,
    model: faux.getModel(),
    resourceLoader,
    sessionManager: SessionManager.inMemory(),
    settingsManager,
  });

  try {
    await session.prompt("Say hello to Alice");
    const toolResult = session.messages.find((m) => m.role === "toolResult");
    console.assert(toolResult !== undefined, "expected hello tool to run");
  } finally {
    session.dispose();
  }
}

await testHelloExtension();
```

如果测试需要注册到全局兼容层 API 表（如仓库内 `packages/coding-agent/test/suite/harness.ts`），也可使用 `@earendil-works/pi-ai/compat` 中的 `registerFauxProvider`。

### 3. 上线前验证清单

1. TUI 有 UI（`ctx.mode === "tui"`）的正常路径；
2. RPC 模式（`ctx.hasUI === true` 但 `ctx.mode === "rpc"`）不调用终端专用 API；
3. `-p` / `--mode json` 无 UI（`ctx.hasUI === false`）时的兜底策略；
4. tool 参数非法、执行失败和 `AbortSignal` 中断；
5. `/reload` 后不重复注册 listener 且旧资源已释放；
6. `/tree` 切换分支后的状态恢复。

仓库中的 `packages/coding-agent/examples/extensions/` 和 `packages/coding-agent/docs/extensions.md` 提供了完整可运行参考。

## 19.8 本章小结与阅读打卡

**本章要点**
- **用 `ExtensionAPI` 与类型守卫安全编程**：通过默认导出函数注册工具、斜杠命令与事件；在 `tool_call` 中用 `isToolCallEventType()` 收窄 `event.input`，并区分 `ctx.signal`、`tool.execute` 的 `signal` 与 `event.signal`。
- **区分模式能力并按分支持久化状态**：对话式 UI 看 `ctx.hasUI`（TUI 与 RPC 均为 `true`），终端组件看 `ctx.mode === "tui"`；扩展状态用 `pi.appendEntry()` 写入 `CustomEntry`，在 `session_start` 和 `session_tree` 中从 `getBranch()` 恢复。
- **守住调试与清理红线**：扩展内严禁 `console.log()`（改用 `ctx.ui.notify` 或 `stderr`），在 `session_shutdown` 释放所有句柄，并用 `fauxProvider` + `createAgentSession` 编写零费用离线测试。

**源码阅读打卡**
- `packages/coding-agent/src/core/extensions/types.ts`：通览 `ExtensionAPI`、`ExtensionUIContext` 与 `ExtensionCommandContext` 的完整公共契约。
- `packages/coding-agent/src/core/extensions/loader.ts`：了解 Pi 如何通过 jiti 加载 TypeScript 扩展并组装工厂函数。

**下一章预告**
掌握了 Extension 的全部积木后，下一步看如何把它们组合成一个完整的真实工作流。**第 20 章（Plan Mode：工具收敛、状态持久化与审批）**将以官方 Plan Mode 扩展为例，演示如何把动态工具集、bash 白名单、上下文过滤和交互审批串联成“先计划、后执行”的闭环。

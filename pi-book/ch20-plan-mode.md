# 第 20 章 Plan Mode：用 Extension 组合只读探索与执行

> Plan Mode 通过组合 active tools、`tool_call` 拦截、上下文注入、custom entry 持久化和交互式 UI 实现（完整参考见 `examples/extensions/plan-mode/`）。

## 20.1 状态机

```mermaid
stateDiagram-v2
  [*] --> Normal
  Normal --> Planning: /plan 或 Ctrl+Alt+P
  Planning --> Normal: /plan 取消
  Planning --> Executing: 用户批准计划
  Executing --> Normal: 全部步骤完成
```

- **Normal**：使用进入 Plan Mode 前保存的原始工具集合。
- **Planning**：移除内置 `edit`/`write`，确保只读工具可用，并限制 `bash` 只能执行只读白名单命令。
- **Executing**：恢复正常工具，把计划步骤注入上下文，并跟踪 `[DONE:n]` 完成标记。

## 20.2 动态工具集合

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

let toolsBeforePlanMode: string[] | undefined;

function enablePlanMode(pi: ExtensionAPI) {
  toolsBeforePlanMode ??= pi.getActiveTools();
  const next = new Set([
    ...toolsBeforePlanMode.filter((name) => name !== "edit" && name !== "write"),
    "read",
    "grep",
    "find",
    "ls",
  ]);
  pi.setActiveTools([...next]);
}

function restoreTools(pi: ExtensionAPI) {
  if (toolsBeforePlanMode) {
    pi.setActiveTools(toolsBeforePlanMode);
  }
  toolsBeforePlanMode = undefined;
}
```

必须保存“进入前”的工具集合，退出时原样恢复，而不是硬编码默认四工具，否则会丢失用户和其他扩展注册的自定义工具。

## 20.3 Bash 仍是写能力

仅移除 `edit`/`write` 并不等于只读模式，`bash` 仍可通过重定向、`rm`、`git` 或包管理器修改文件。在 `tool_call` 中使用 `isToolCallEventType("bash", event)` 配合“黑名单 + 白名单”函数 `isSafeCommand()` 做双层检查：

```ts
import {
  isToolCallEventType,
  type ExtensionAPI,
} from "@earendil-works/pi-coding-agent";

const DESTRUCTIVE_PATTERNS = [
  /\b(rm|rmdir|mv|cp|mkdir|touch|chmod|chown|tee|dd)\b/i,
  /(^|[^<])>(?!>)/,
  />>/,
  /\bgit\s+(add|commit|push|pull|merge|rebase|reset|checkout|stash)\b/i,
  /\b(npm|pnpm|yarn)\s+(install|add|remove|uninstall|publish)\b/i,
  /\bsudo\b/i,
];

const SAFE_PATTERNS = [
  /^\s*(cat|head|tail|grep|rg|find|fd|ls|pwd|wc|diff|stat|tree)\b/,
  /^\s*git\s+(status|log|diff|show|branch|remote|ls-)/i,
  /^\s*(npm|yarn)\s+(list|ls|view|info|outdated|audit)/i,
];

function isSafeCommand(command: string): boolean {
  const isDestructive = DESTRUCTIVE_PATTERNS.some((p) => p.test(command));
  const isSafe = SAFE_PATTERNS.some((p) => p.test(command));
  return !isDestructive && isSafe;
}

export function registerBashGuard(pi: ExtensionAPI, isPlanMode: () => boolean) {
  pi.on("tool_call", (event) => {
    if (!isPlanMode() || !isToolCallEventType("bash", event)) return;
    const command = event.input.command;
    if (!isSafeCommand(command)) {
      return {
        block: true,
        reason: `Plan mode blocked command (not allowlisted): ${command}`,
      };
    }
  });
}
```

命令白名单能显著减少探索阶段的误操作，但 shell 语法复杂且其他自定义工具也可能写盘，它不是 OS 级只读沙箱。

## 20.4 为什么既要 `before_agent_start` 又要 `context` 过滤

很多新手会疑惑：既然进入 Plan Mode 时已经在 `before_agent_start` 里注入了计划指令，退出 Plan Mode 后不再注入不就行了吗？为什么要多写一个 `context` 事件监听器？

看下面这个 2 轮对话的 `messages` 数组演进就能明白：

```text
=== 第 1 轮（Planning 阶段）===
1. 用户提交："重构 auth 模块的锁逻辑"
2. before_agent_start 返回隐藏消息 { customType: "plan-mode-context", content: "[PLAN MODE ACTIVE] Do NOT make changes...", display: false }
3. 实际发给模型的 messages：
   [
     user: "重构 auth 模块的锁逻辑",
     custom(plan-mode-context): "[PLAN MODE ACTIVE] Do NOT make changes..."   <-- 已写入会话历史！
   ]
4. 模型输出："Plan:\n1. 抽取锁重试函数\n2. 补单元测试"

=== 第 2 轮（用户批准，进入 Executing 阶段）===
1. 用户在 select 菜单选择 "Execute the plan"
2. 状态切换：planModeEnabled = false, executionMode = true
3. 如果不写 context 过滤器，第 2 轮发给模型的 messages 会变成：
   [
     user: "重构 auth 模块的锁逻辑",
     custom(plan-mode-context): "[PLAN MODE ACTIVE] Do NOT make changes...",  <-- 残留的旧约束！
     assistant: "Plan:\n1. 抽取锁重试函数\n2. 补单元测试",
     custom(plan-mode-execute): "Execute the plan. Start with step 1..."      <-- 与上面的 Do NOT make changes 冲突！
   ]
4. 加上 context 过滤器后，退出 Plan Mode 时会剔除历史里的 plan-mode-context：
   [
     user: "重构 auth 模块的锁逻辑",
     assistant: "Plan:\n1. 抽取锁重试函数\n2. 补单元测试",
     custom(plan-mode-execute): "Execute the plan. Start with step 1..."      <-- 模型指令干净无冲突
   ]
```

对应实现：

```ts
pi.on("before_agent_start", () => {
  if (!planModeEnabled) return;
  return {
    message: {
      customType: "plan-mode-context",
      content:
        "[PLAN MODE ACTIVE]\nExplore only. Do NOT edit files. Produce a numbered list under a 'Plan:' header.",
      display: false,
    },
  };
});

pi.on("context", (event) => {
  if (planModeEnabled) return;
  return {
    messages: event.messages.filter((m) => {
      const customType = (m as { customType?: string }).customType;
      return customType !== "plan-mode-context";
    }),
  };
});
```

## 20.5 保存与恢复

```ts
pi.appendEntry("plan-mode", {
  enabled: planModeEnabled,
  executing: executionMode,
  todos,
  toolsBeforePlanMode,
});
```

在 `session_start`（以及需要支持分支切换时的 `session_tree`）从当前分支的最后一条同类型 `CustomEntry` 恢复状态，并同步重新应用工具集合、状态栏和 widget，而不是只恢复布尔变量。

`CustomEntry` 用于持久化扩展自身状态，不进入模型上下文；阶段指令使用 `CustomMessage` 注入模型上下文。

## 20.6 从计划到执行

官方示例在 `agent_end` 中完成状态流转：

1. 从最后一条 assistant 消息提取 `Plan:` 下的编号步骤；
2. 当 `ctx.hasUI` 为 `true` 时，调用 `ctx.ui.select()` 让用户选择：执行计划、留在计划模式，或打开编辑器细化计划；
3. 选择执行后，关闭 `planModeEnabled`，开启 `executionMode`，恢复完整工具集合；
4. 用 `pi.sendMessage(..., { triggerTurn: true, deliverAs: "followUp" })` 把计划清单和第一步指令发给 Agent；
5. 在 `turn_end` 解析模型回复中的 `[DONE:n]` 标记，更新 todo 完成状态和顶部进度 widget；
6. 全部步骤完成时发送完成提示并清空执行状态。

`[DONE:n]` 是扩展与模型约定的文本标记，模型可能漏标或误标，因此 UI 进度条适合作为辅助展示，实际验收仍以测试和 `git diff` 为准。

## 20.7 UI 与非交互模式

不同运行模式的 UI 能力需要分开处理：

- **TUI 模式（`ctx.mode === "tui"`，`ctx.hasUI === true`）**：支持 `select`、`confirm`、`editor` 对话框，也支持 `setWidget`、`setStatus` 等终端组件。
- **RPC 模式（`ctx.mode === "rpc"`，`ctx.hasUI === true`）**：支持通过 `extension_ui_request` 协议向外部客户端弹出 `select`/`confirm`/`input`/`editor` 对话框，因此 Plan Mode 的批准菜单在 RPC 宿主中同样可以工作；但终端专属渲染（如 `ctx.ui.custom()`）应以 `ctx.mode === "tui"` 守卫。
- **Print / JSON 模式（`ctx.hasUI === false`）**：没有交互对话框，扩展应保持 Planning 状态或直接结束，绝不默默自动批准执行写入。

## 20.8 动手验证

使用仓库自带的 Plan Mode 扩展直接体验完整流程：

```bash
# 方式 1：启动后手动输入 /plan 切换
pi -e packages/coding-agent/examples/extensions/plan-mode/index.ts

# 方式 2：直接通过扩展注册的 --plan flag 以计划模式启动
pi -e packages/coding-agent/examples/extensions/plan-mode/index.ts --plan
```

验证步骤与预期结果：

1. 启动后页脚出现 `plan` 状态标记；
2. 输入 `Inspect README.md and propose a 2-step plan to add a Contributing section`，模型只能使用只读工具（如果尝试运行写文件的 bash 命令会被 `tool_call` 拦截）；
3. 模型输出 `Plan:` 编号列表后，底部弹出 `Plan mode - what next?` 选择菜单；
4. 选择 `Execute the plan (track progress)` 后，编辑器上方出现 todo 进度 widget，`edit`/`write` 恢复可用，模型每完成一步输出 `[DONE:1]`、`[DONE:2]` 时进度自动勾选；
5. 随时可输入 `/todos` 查看当前进度，或 `/plan` 切换回普通模式。

## 20.9 本章结论

Plan Mode 展示了如何只靠 Extension 机制组合出完整的工作流：活动工具控制粗粒度能力，`tool_call` 补充命令策略，`before_agent_start` + `context` 管理阶段提示词，`CustomEntry` 持久化状态，`ctx.ui.select()` 把关键切换留给人类确认。

## 20.10 本章小结与阅读打卡

**本章要点**
- **工具收敛与命令守卫并用**：进入 Planning 时保存原 `getActiveTools()`、移除 `edit`/`write` 并在退出时原样恢复；同时在 `tool_call` 中用黑名单 + 白名单约束 `bash`，降低探索阶段的误写风险。
- **`before_agent_start` 与 `context` 必须成对出现**：前者在 Planning 阶段注入只读约束消息，后者在退出 Plan Mode 后过滤历史中的 `plan-mode-context`，防止旧约束与执行指令冲突。
- **状态跟随分支且审批尊重模式**：将计划步骤、模式标志与原工具列表写入 `CustomEntry` 并在恢复时同步刷新 UI 与工具集；仅在 `ctx.hasUI === true` 时弹出批准菜单，无 UI 模式下绝不自动放行写入。

**源码阅读打卡**
- `packages/coding-agent/examples/extensions/plan-mode/index.ts`：通读状态机切换、`agent_end` 批准流转与 `turn_end` 进度追踪的完整实现。
- `packages/coding-agent/examples/extensions/plan-mode/utils.ts`：查看 `isSafeCommand()` 规则与 `Plan:` / `[DONE:n]` 文本解析逻辑。

**下一章预告**
Plan Mode 在同一个会话上下文中完成了“探索 -> 计划 -> 执行”，但当探索任务极重或需要多视角并行审查时，单会话的上下文窗口很快会被中间输出塞满。**第 21 章（Subagent：用独立 Pi 进程隔离上下文）**将展示如何通过子进程启动独立 `pi --mode json` 实例，实现上下文隔离、并行审查与流水线编排。

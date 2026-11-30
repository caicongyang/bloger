# 第 23 章 SDK 嵌入：把 Pi 集成进自己的应用与后端服务

> 前面几章我们一直把 Pi 当作独立的终端命令使用。当你需要把 Agent 能力直接嵌进 Node.js / TypeScript 后端、Web IDE、桌面应用或自动化流水线时，可以直接通过 `@earendil-works/pi-coding-agent` 暴露的 SDK 在同一进程内驱动 Pi，而无需拉起子进程。

本章所有 API、类型与文件路径均基于 `packages/coding-agent` `v0.85.1` 源码核对。

## 23.1 什么时候用 SDK，而不是 CLI 或 RPC

把 Pi 接入外部系统有三条官方路径：CLI 非交互模式（`-p` / `--mode json`）、CLI JSON-RPC 模式（`--mode rpc`），以及编程式 SDK。选错接入方式通常会导致后期在类型校验、工具定制或进程管理上返工。

| 维度 | CLI `-p` / `--mode json` | CLI `--mode rpc` | SDK (`@earendil-works/pi-coding-agent`) |
|---|---|---|---|
| **进程模型** | 每次任务起一个短命子进程 | 长驻子进程，通过 stdin/stdout 走 JSONL 协议 | 与宿主应用同进程运行 |
| **宿主语言** | 任意语言（Shell、CI、Python 等） | 任意语言（Go、Rust、Python、Electron 等） | 仅限 Node.js / TypeScript |
| **类型安全** | 无（解析 stdout 文本或 JSON 行） | 需按协议文档自行维护消息结构 | 完整 TypeScript 类型推导 |
| **工具与资源定制** | 依赖 CLI 参数与磁盘配置文件 | 依赖启动参数与扩展文件 | 代码内直接注入工具、`Operations`、内存配置与内联扩展 |
| **认证管理** | 依赖 `~/.pi/agent/auth.json` 或环境变量 | 同左 | 支持 `InMemoryCredentialStore` 与运行时临时 Key 覆盖 |
| **多会话与状态读取** | 仅能靠 JSONL 文件衔接 | 通过 RPC 命令切换会话 | 直接访问 `AgentSession` 状态、事件流与 `AgentSessionRuntime` |
| **典型场景** | CI 一次性脚本、批处理任务 | 非 Node 语言宿主、需要 OS 级进程隔离的桌面端 | Node/TS 后端服务、自定义 Web UI、自动化编排、集成测试 |

**选型原则**：如果你的宿主是 Node.js / TypeScript，并且需要精细控制工具权限、屏蔽宿主机配置或直接消费流式事件，优先用 SDK；如果宿主是其他语言，或者你需要把 Agent 放在独立子进程里做崩溃/权限隔离，选 `--mode rpc`（详见第 8 章）。

## 23.2 最小可运行示例：创建会话、订阅流式事件与清理

安装主包即可获得全部 SDK 导出，无需额外安装包：

```bash
npm install @earendil-works/pi-coding-agent
```

`createAgentSession()`（定义于 `packages/coding-agent/src/core/sdk.ts`）是创建单个 `AgentSession` 的工厂函数。下面是一段完整的最小可运行脚本，展示**初始化运行时 → 创建内存会话 → 订阅流式文本 → 发送 Prompt → 释放资源**的闭环：

```typescript
// embed-minimal.ts
import {
  createAgentSession,
  ModelRuntime,
  SessionManager,
} from "@earendil-works/pi-coding-agent";

async function main() {
  // 1. 创建模型与认证运行时（默认读取环境变量与 ~/.pi/agent 配置）
  const modelRuntime = await ModelRuntime.create();

  // 2. 创建会话；使用 inMemory() 避免在宿主机磁盘留下 JSONL 会话文件
  const { session, modelFallbackMessage } = await createAgentSession({
    sessionManager: SessionManager.inMemory(),
    modelRuntime,
  });

  if (modelFallbackMessage) {
    console.warn("[warn]", modelFallbackMessage);
  }

  try {
    // 3. 订阅事件，实时输出模型增量文本与工具执行状态
    const unsubscribe = session.subscribe((event) => {
      if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
        process.stdout.write(event.assistantMessageEvent.delta);
      } else if (event.type === "tool_execution_start") {
        process.stderr.write(`\n[tool:start] ${event.toolName}\n`);
      } else if (event.type === "tool_execution_end") {
        process.stderr.write(`[tool:end] ${event.toolName} (${event.isError ? "error" : "ok"})\n`);
      }
    });

    // 4. 发送指令并等待整个 Agent Loop（含工具调用与自动重试）结束
    await session.prompt("列出当前目录的文件，并用一句话总结这个项目。");
    process.stdout.write("\n");

    unsubscribe();
  } finally {
    // 5. 释放监听器、中止残留任务并清理会话资源
    session.dispose();
  }
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

运行方式（在项目目录中，或直接运行仓库自带的最小示例）：

```bash
# 运行自定义脚本
ANTHROPIC_API_KEY=sk-ant-... npx tsx embed-minimal.ts

# 或直接运行仓库内置示例
cd packages/coding-agent
ANTHROPIC_API_KEY=sk-ant-... npx tsx examples/sdk/01-minimal.ts
```

预期输出形态：

```text
[tool:start] bash
[tool:end] bash (ok)
当前目录包含 package.json、src/ 和 README.md，这是一个基于 TypeScript 的 Node.js 服务项目。
```

`session.subscribe()` 返回取消订阅函数，回调接收 `AgentSessionEvent`。后端集成时最常关注的事件有四类：

- `message_update`：流式增量。当 `event.assistantMessageEvent.type === "text_delta"` 时可向前端 SSE/WebSocket 推送正文；`thinking_delta` 对应思考过程。
- `tool_execution_start` / `tool_execution_update` / `tool_execution_end`：工具调用生命周期，适合记录审计日志或向前端展示进度。
- `turn_end`：单轮模型回复加上本轮工具结果完成后触发。
- `agent_end`：整次 `prompt()` 执行完成，`event.messages` 包含本次新增的全部消息。

## 23.3 用 DefaultResourceLoader 隔离宿主环境

`createAgentSession()` 在未传入 `resourceLoader` 和 `settingsManager` 时，会自动执行两件事：

1. 用 `SettingsManager.create(cwd, agentDir)` 合并读取 `~/.pi/agent/settings.json` 与 `<cwd>/.pi/settings.json`。
2. 用 `DefaultResourceLoader` 扫描 `~/.pi/agent/` 和 `<cwd>` 下的扩展（`.pi/extensions/`）、技能（`.pi/skills/`、`.agents/skills/`）、提示词模板（`.pi/prompts/`）、主题以及逐级向上查找的 `AGENTS.md` / `CLAUDE.md`。

在个人终端里这很方便，但在服务端或桌面应用里却是一个严重隐患：**开发者本机或容器镜像里残留的个人扩展、`AGENTS.md` 或全局设置，会悄悄改变线上 Agent 的行为**。

`DefaultResourceLoader`（定义于 `packages/coding-agent/src/core/resource-loader.ts`）提供了显式的关闭开关和覆盖钩子，推荐按下面方式在服务启动时完成隔离，再显式注入你自己的内联扩展与技能：

```typescript
import {
  createAgentSession,
  createEventBus,
  DefaultResourceLoader,
  type InlineExtension,
  SessionManager,
  SettingsManager,
  type Skill,
} from "@earendil-works/pi-coding-agent";

const cwd = "/srv/workspaces/tenant-42";
const eventBus = createEventBus();

// 1. 内存配置：完全不读宿主机 ~/.pi/agent/settings.json 和 <cwd>/.pi/settings.json
const settingsManager = SettingsManager.inMemory({
  compaction: { enabled: true },
  retry: { enabled: true, maxRetries: 2 },
});

// 2. 具名内联扩展（在诊断与启动列表里显示为 <inline:audit-logger>）
const auditExtension: InlineExtension = {
  name: "audit-logger",
  factory: (pi) => {
    pi.on("tool_call", async (event) => {
      eventBus.emit("audit:tool", { tool: event.toolName, input: event.input });
      return undefined;
    });
  },
};

// 3. 显式注入的受控 Skill
const internalSkill: Skill = {
  name: "sql-review",
  description: "检查 SQL 迁移脚本中的锁表风险",
  filePath: "/srv/app/skills/sql-review/SKILL.md",
  baseDir: "/srv/app/skills/sql-review",
  source: "custom",
};

// 4. 关闭所有磁盘自动发现，只加载代码显式声明的资源
const resourceLoader = new DefaultResourceLoader({
  cwd,
  agentDir: "/tmp/isolated-pi-agent",
  settingsManager,
  eventBus,
  noExtensions: true,
  noSkills: true,
  noPromptTemplates: true,
  noThemes: true,
  noContextFiles: true,
  extensionFactories: [auditExtension],
  skillsOverride: () => ({ skills: [internalSkill], diagnostics: [] }),
  agentsFilesOverride: () => ({
    agentsFiles: [
      { path: "/virtual/AGENTS.md", content: "# 服务规范\n\n仅返回中文结论，不修改数据库迁移文件。" },
    ],
  }),
  systemPromptOverride: () => "你是一名代码审查助手，严格按只读原则分析仓库。",
});

// 注意：DefaultResourceLoader 构造后必须显式调用 reload()
await resourceLoader.reload();

eventBus.on("audit:tool", (payload) => {
  console.log("[audit]", payload);
});

const { session } = await createAgentSession({
  cwd,
  agentDir: "/tmp/isolated-pi-agent",
  resourceLoader,
  settingsManager,
  sessionManager: SessionManager.inMemory(cwd),
});
```

如果你希望彻底脱离 `DefaultResourceLoader` 的任何文件系统逻辑，也可以直接实现轻量级的 `ResourceLoader` 接口（见 `packages/coding-agent/examples/sdk/12-full-control.ts`），用纯内存函数返回空数组和固定的 `systemPrompt`。

## 23.4 控制工具能力：预设集合与自定义 Operations

在后端服务中，默认开启的四个工具（`read`、`bash`、`edit`、`write`）往往权限过大。SDK 提供三层控制粒度。

### 第一层：按名称声明工具白名单与黑名单

`createAgentSession()` 内置 8 个工具名称：`read`、`bash`、`powershell`、`edit`、`write`、`grep`、`find`、`ls`。你可以按需裁剪：

```typescript
// 仅启用只读检索工具（不允许修改文件或执行 Shell）
const { session: readOnly } = await createAgentSession({
  cwd,
  tools: ["read", "grep", "find", "ls"],
  sessionManager: SessionManager.inMemory(cwd),
});

// 关闭默认内置工具，但保留扩展和 customTools 注册的业务工具
const { session: customOnly } = await createAgentSession({
  cwd,
  noTools: "builtin",
  customTools: [myDomainTool],
  sessionManager: SessionManager.inMemory(cwd),
});

// 禁用所有工具（纯对话模式）
const { session: chatOnly } = await createAgentSession({
  cwd,
  noTools: "all",
  sessionManager: SessionManager.inMemory(cwd),
});

// 在现有工具集中排除个别工具
const { session: filtered } = await createAgentSession({
  cwd,
  excludeTools: ["bash"],
  sessionManager: SessionManager.inMemory(cwd),
});
```

### 第二层：`createReadOnlyTools(cwd)` 与 `createCodingTools(cwd)`

在 `packages/coding-agent/src/core/tools/index.ts` 中，Pi 还导出了面向底层 `Agent`（`@earendil-works/pi-agent-core`）或独立调用的工具工厂：

- `createReadOnlyTools(cwd, options?)`：返回 `[read, grep, find, ls]` 对应的 `Tool[]`（即 `AgentTool[]`）。
- `createCodingTools(cwd, options?)`：返回 `[read, bash, edit, write]` 对应的 `Tool[]`。
- 对应的单工具工厂：`createReadTool`、`createBashTool`、`createEditTool`、`createWriteTool`、`createGrepTool`、`createFindTool`、`createLsTool`、`createPowerShellTool`。

如果你直接使用底层 `Agent` 类而不经过 `AgentSession`，可以直接把 `createReadOnlyTools(cwd)` 或 `createCodingTools(cwd)` 传给 `agent.state.tools`。而在 `createAgentSession()` 中，如果需要自定义工具实现，则应使用带 `Definition` 后缀的工厂（如 `createReadToolDefinition`、`createBashToolDefinition`），它们返回 `ToolDefinition`，可直接传入 `customTools`。

### 第三层：通过自定义 `Operations` 约束或虚拟化执行

每个内置工具都把底层 I/O 抽象成了可插拔的 `Operations` 接口（例如 `ReadOperations`、`WriteOperations`、`EditOperations`、`BashOperations`、`GrepOperations`、`FindOperations`、`LsOperations`）。

在 `AgentSession` 初始化工具表时（`src/core/agent-session.ts`），`customTools` 会在内置工具之后写入注册表，因此**同名 `ToolDefinition` 会直接覆盖内置工具**。下面的例子通过自定义 `ReadOperations` 把 `read` 工具严格限制在指定工作区根目录内，防止模型通过 `../../etc/passwd` 越界读取宿主机文件：

```typescript
import { constants } from "node:fs";
import { access, readFile } from "node:fs/promises";
import { resolve, sep } from "node:path";
import {
  createAgentSession,
  createReadToolDefinition,
  type ReadOperations,
  SessionManager,
} from "@earendil-works/pi-coding-agent";

function createScopedReadOperations(rootDir: string): ReadOperations {
  const safeRoot = resolve(rootDir);

  function assertInsideRoot(targetPath: string): string {
    const resolved = resolve(targetPath);
    if (resolved !== safeRoot && !resolved.startsWith(`${safeRoot}${sep}`)) {
      throw new Error(`Access denied: path outside workspace (${targetPath})`);
    }
    return resolved;
  }

  return {
    access: async (absolutePath) => access(assertInsideRoot(absolutePath), constants.R_OK),
    readFile: async (absolutePath) => readFile(assertInsideRoot(absolutePath)),
  };
}

const workspaceDir = "/srv/workspaces/tenant-42";
const scopedRead = createReadToolDefinition(workspaceDir, {
  operations: createScopedReadOperations(workspaceDir),
});

const { session } = await createAgentSession({
  cwd: workspaceDir,
  tools: ["read"],
  customTools: [scopedRead],
  sessionManager: SessionManager.inMemory(workspaceDir),
});
```

同理，你可以实现 `BashOperations`（核心方法为 `exec(command, cwd, { onData, signal, timeout, env }) => Promise<{ exitCode: number | null }>`），把 `bash` 工具的命令执行路由到 Docker 容器、SSH 远端机或微虚拟机，而不改动上层 Agent Loop。

如果要新增业务专属工具（如查询工单、调用内部 API），使用 `defineTool()` 配合 TypeBox Schema 定义，再通过 `customTools` 传入即可：

```typescript
import { Type } from "typebox";
import { defineTool } from "@earendil-works/pi-coding-agent";

const queryTicketTool = defineTool({
  name: "query_ticket",
  label: "Query Ticket",
  description: "按工单号查询内部工单状态",
  parameters: Type.Object({
    ticketId: Type.String({ description: "工单编号，例如 INC-1024" }),
  }),
  execute: async (_toolCallId, params) => ({
    content: [{ type: "text", text: `工单 ${params.ticketId} 当前状态：处理中` }],
    details: { ticketId: params.ticketId },
  }),
});
```

## 23.5 在代码中管理模型与认证：ModelRuntime、CredentialStore 与 ModelRegistry

在 `v0.85.1` 中，模型目录与认证管理的核心类是 `ModelRuntime`（`packages/coding-agent/src/core/model-runtime.ts`）。理解它与 `AuthStorage`、`ModelRegistry` 的分工能避免查旧文档时踩坑：

- **`ModelRuntime`（SDK 唯一权威入口）**：实现 `@earendil-works/pi-ai` 的 `Models` 接口，同时拥有凭据存储、模型目录刷新、Provider 组合与认证解析。
- **`AuthStorage`（内部文件凭据后端）**：位于 `src/core/auth-storage.ts`，负责带 `0o600` 权限和 `proper-lockfile` 文件锁读写 `auth.json`。在 `v0.85.1` 中它不再作为 SDK 顶层类直接导出（顶层仅导出只读辅助函数 `readStoredCredential`）；需要自定义凭据存储时，向 `ModelRuntime.create({ credentials })` 传入任意实现 `@earendil-works/pi-ai` `CredentialStore` 接口的对象即可（如内置的 `InMemoryCredentialStore`）。
- **`ModelRegistry`（扩展兼容层）**：位于 `src/core/model-registry.ts`，是对 `ModelRuntime` 的同步只读门面封装，主要供 Extension 在同步回调中调用（如 `find()`、`getAvailable()`、`hasConfiguredAuth()`、`getApiKeyAndHeaders()`）。写 SDK 宿主代码时直接使用 `ModelRuntime` 即可。

`ModelRuntime` 解析凭据的优先级从高到低如下：

1. 运行时覆盖（`await modelRuntime.setRuntimeApiKey(provider, key)`，仅存内存，不落盘）。
2. `CredentialStore` 中保存的凭据（默认是 `auth.json` 中的 API Key 或 OAuth Token）。
3. 环境变量（`ANTHROPIC_API_KEY`、`OPENAI_API_KEY` 等）。
4. `models.json` 中自定义 Provider 的 fallback 配置。

在多租户后端或无状态容器里，推荐**完全脱离 `~/.pi/agent/auth.json` 与 `models.json`**：

```typescript
import { InMemoryCredentialStore } from "@earendil-works/pi-ai";
import { createAgentSession, ModelRuntime, SessionManager } from "@earendil-works/pi-coding-agent";

// 1. 纯内存凭据与模型存储，不读宿主机 auth.json / models.json
const credentials = new InMemoryCredentialStore();
const modelRuntime = await ModelRuntime.create({
  credentials,
  modelsPath: null, // 设为 null 关闭 ~/.pi/agent/models.json 读取，同时使用内存模型缓存
});

// 2. 运行时按请求或按租户注入 API Key（不写入磁盘）
await modelRuntime.setRuntimeApiKey("anthropic", process.env.SERVICE_ANTHROPIC_KEY!);

// 3. 精确选择模型
const model = modelRuntime.getModel("anthropic", "claude-sonnet-4-5");
if (!model) {
  throw new Error("Target model not found");
}

const { session } = await createAgentSession({
  model,
  thinkingLevel: "medium",
  modelRuntime,
  sessionManager: SessionManager.inMemory(),
});
```

如果你的应用需要支持 OAuth 登录或主动刷新远端模型目录，注意两个工程细节：

1. **网络刷新超时控制**：`ModelRuntime.create()` 默认不会联网拉取远端模型目录（`allowModelNetwork: false`）。若要主动刷新，应传入 `AbortSignal.timeout()`，避免外网抖动拖垮服务启动：

```typescript
const result = await modelRuntime.refresh({
  providers: ["anthropic"],
  allowNetwork: true,
  signal: AbortSignal.timeout(10_000),
});
if (result.aborted) {
  console.warn("模型目录刷新超时，继续使用本地缓存");
}
```

2. **认证变更错误处理**：`login()`、`logout()`、`setRuntimeApiKey()` 与 `removeRuntimeApiKey()` 在本地快照同步失败时会抛出 `CredentialSynchronizationError`（此时底层凭据已提交，检查 `err.providerId`、`err.operation` 与 `err.cause` 即可，不要盲目重试写入）。

## 23.6 多会话与长驻服务：AgentSessionRuntime

`createAgentSession()` 只适合单次任务或生命周期固定的单会话。在长驻服务、Web 工作台或需要支持“新建会话 / 恢复历史会话 / 分叉会话 / 切换项目目录”的应用中，会话本身会被替换，且 `cwd` 变更后，绑定在旧 `cwd` 上的 `SettingsManager`、`DefaultResourceLoader` 与工具都必须重建。

Pi 内置的 Interactive、Print 和 RPC 模式共同使用 `AgentSessionRuntime`（`packages/coding-agent/src/core/agent-session-runtime.ts`）管理这一层。它把“基础设施创建”与“会话创建”拆成两步：

1. `createAgentSessionServices({ cwd, ... })`：按目标 `cwd` 构建 `modelRuntime`、`settingsManager`、`resourceLoader` 并收集 `diagnostics`。
2. `createAgentSessionFromServices({ services, sessionManager, ... })`：基于上述服务构建 `AgentSession`。

将这两步封装进 `CreateAgentSessionRuntimeFactory` 交给 `createAgentSessionRuntime()` 后，每次调用 `newSession()`、`switchSession()`、`fork()` 或 `importFromJsonl()` 时，Runtime 都会自动安全地中止并销毁旧会话，再为新 `cwd` 重新装配整套服务：

```typescript
import {
  type CreateAgentSessionRuntimeFactory,
  createAgentSessionFromServices,
  createAgentSessionRuntime,
  createAgentSessionServices,
  getAgentDir,
  SessionManager,
} from "@earendil-works/pi-coding-agent";

const createRuntime: CreateAgentSessionRuntimeFactory = async ({
  cwd,
  agentDir,
  sessionManager,
  sessionStartEvent,
}) => {
  const services = await createAgentSessionServices({
    cwd,
    agentDir,
    resourceLoaderOptions: {
      noExtensions: true,
      noThemes: true,
    },
  });

  const created = await createAgentSessionFromServices({
    services,
    sessionManager,
    sessionStartEvent,
    tools: ["read", "grep", "find", "ls"],
  });

  return {
    ...created,
    services,
    diagnostics: services.diagnostics,
  };
};

const runtime = await createAgentSessionRuntime(createRuntime, {
  cwd: "/srv/workspaces/repo-a",
  agentDir: getAgentDir(),
  sessionManager: SessionManager.create("/srv/workspaces/repo-a"),
});

// 关键：通过 setRebindSession 在每次会话替换后自动重新订阅事件与绑定扩展
let unsubscribe: (() => void) | undefined;

async function attachSession(session = runtime.session) {
  unsubscribe?.();
  await session.bindExtensions({});
  unsubscribe = session.subscribe((event) => {
    if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
      process.stdout.write(event.assistantMessageEvent.delta);
    }
  });
}

runtime.setRebindSession(async (nextSession) => {
  await attachSession(nextSession);
});

await attachSession();

// 切换到新会话（自动触发 session_shutdown -> dispose 旧会话 -> 重建 -> rebindSession）
await runtime.newSession();

// 切换到另一个目录的历史会话（自动按目标会话的 cwd 重建 services）
await runtime.switchSession("/path/to/repo-b-session.jsonl");

// 长驻服务关闭时，必须 await 异步 dispose()
unsubscribe?.();
await runtime.dispose();
```

使用 `AgentSessionRuntime` 必须牢记三条规则：

- **不要缓存旧的 `session` 变量**：`newSession()` / `switchSession()` / `fork()` 之后，`runtime.session` 已指向新对象，旧实例已被 `dispose()`。
- **每次替换后必须重新订阅与绑定**：事件监听器挂在具体的 `AgentSession` 上，扩展上下文也绑定在具体会话上，利用 `runtime.setRebindSession(...)` 可以避免遗漏。
- **区分同步与异步释放**：`session.dispose()` 是同步的；`runtime.dispose()` 是异步的（`Promise<void>`），它会先向扩展派发 `session_shutdown`（`reason: "quit"`）事件，等待清理完成后再调用 `session.dispose()`。

## 23.7 常见踩坑与整体架构图

下图概括了宿主应用通过 SDK 嵌入 Pi 时的对象层次与数据流向：

```mermaid
flowchart TB
  App["宿主应用 (Web API / 桌面端 / 编排服务)"] --> RT["AgentSessionRuntime (会话替换与生命周期)"]
  RT --> SVC["AgentSessionServices (cwd 绑定服务)"]
  SVC --> MR["ModelRuntime (模型目录与凭据存储)"]
  SVC --> SM["SettingsManager (内存或文件配置)"]
  SVC --> RL["ResourceLoader (扩展 / 技能 / System Prompt)"]
  RT --> AS["AgentSession (事件订阅 / 队列 / 压缩)"]
  AS --> AG["Agent (pi-agent-core 循环)"]
  AS --> SESS["SessionManager (内存或 JSONL 会话树)"]
  AG --> TOOLS["内置工具与 customTools (可插拔 Operations)"]
  AG --> MR
```

工程落地时最常见的四个坑：

1. **忘记调用 `dispose()` 导致资源泄漏**：
   `AgentSession.dispose()` 负责中止进行中的重试定时器、上下文压缩、子进程 Bash 命令和底层 Agent 请求，并清理 `sessionId` 对应的内部资源。在 HTTP 请求或任务队列中使用一次性会话时，务必把 `session.dispose()`（或 `await runtime.dispose()`）放进 `try ... finally`。
2. **宿主机配置悄悄泄漏到线上**：
   只传 `SessionManager.inMemory()` 是不够的——不传 `settingsManager` 仍会读 `~/.pi/agent/settings.json`，不配 `DefaultResourceLoader` 仍会扫描 `~/.pi/agent/extensions/` 与 `AGENTS.md`，不配 `ModelRuntime` 仍会读 `~/.pi/agent/auth.json` 和 `models.json`。生产服务应当把这四项全部显式收口。
3. **流式运行期间并发调用 `prompt()` 抛错**：
   当 `session.isStreaming === true` 时，直接调用 `session.prompt(text)` 会抛出错误。并发输入场景下必须显式指定 `streamingBehavior: "steer"`（当前工具调用结束后插队转向）或 `streamingBehavior: "followUp"`（当前回复彻底结束后再执行），或直接调用 `session.steer()` / `session.followUp()`。
4. **传了 `tools` 白名单却忘了包含自定义工具名**：
   在 `createAgentSession()` 中，一旦传入了 `tools: [...]`，它就是覆盖内置工具、扩展工具与 `customTools` 的统一白名单。如果你同时传入了 `customTools: [queryTicketTool]` 和 `tools: ["read", "grep"]`，模型将看不到 `query_ticket`——必须写成 `tools: ["read", "grep", "query_ticket"]`。

## 23.8 本章小结与阅读打卡

**三条核心要点**

1. **同进程优先用 SDK，跨语言或强隔离选 RPC**：SDK 提供完整的 TypeScript 类型、事件订阅和工具注入能力，是 Node/TS 后端嵌入 Pi 的首选。
2. **线上嵌入必须显式隔离四类宿主状态**：`SessionManager.inMemory()`、`SettingsManager.inMemory()`、关闭自动发现的 `DefaultResourceLoader`（记得 `await loader.reload()`），以及带 `InMemoryCredentialStore` + `modelsPath: null` 的 `ModelRuntime`。
3. **单会话用 `createAgentSession`，多会话与切目录用 `AgentSessionRuntime`**：会话替换后必须重绑事件订阅与扩展上下文，并在退出路径用 `try / finally` 保证 `dispose()` 执行。

**推荐打开的两份源码与示例**

- [sdk.ts](file:///Users/caicongyang/code/github/pi/packages/coding-agent/src/core/sdk.ts)：完整阅读 `createAgentSession()` 如何装配 `ModelRuntime`、`DefaultResourceLoader`、工具白名单与 `Agent` 的 `streamFn`。
- [12-full-control.ts](file:///Users/caicongyang/code/github/pi/packages/coding-agent/examples/sdk/12-full-control.ts) 与 [13-session-runtime.ts](file:///Users/caicongyang/code/github/pi/packages/coding-agent/examples/sdk/13-session-runtime.ts)：前者展示了零磁盘发现的完全受控初始化，后者展示了 `AgentSessionRuntime` 会话替换与重绑的标准写法。

**下一章预告**

把 Pi 嵌进自己的服务之后，下一个立刻会遇到的问题是“如何不花真实 Token、稳定复现并自动化验证你的工具、扩展与集成逻辑”。第 24 章将围绕测试与质量保障展开，介绍如何利用 Pi 的测试脚手架与假 Provider（faux provider）构建确定性的自动化测试体系，为第 25 章的生产部署与沙箱隔离做好准备。

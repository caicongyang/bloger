# 第 24 章 测试、调试与 Evals：零费用验证与回归评测

> 写完一个工具或扩展后，最贵也最不可靠的验证方式是每次都对着真实大模型手动敲一遍。本章基于 Pi `v0.85.1` 的实际测试基础设施，拆解如何分层验证代码逻辑、如何用 `fauxProvider` 做零费用确定性集成测试、如何排查扩展与 TUI 问题，以及如何用 `packages/evals` 做真实模型的行为回归评测。

---

## 24.1 Pi 的四层测试金字塔

在 Pi 仓库中，验证工作并不是“只有单元测试”或“全靠人工试聊”，而是按成本与确定性分成四层：

```mermaid
flowchart TB
  L4["第 4 层：真实模型行为回归评测 (packages/evals + vitest-evals)"]
  L3["第 3 层：交互式 TUI 终端验证 (tmux + ./pi-test.sh)"]
  L2["第 2 层：确定性集成测试 (test/suite/harness.ts + fauxProvider)"]
  L1["第 1 层：单元与组件测试 (Vitest / node --test / scripts/*.test.mjs)"]

  L4 --> L3 --> L2 --> L1
```

四层各自回答不同的问题，成本与反馈速度逐层递增：

| 层级 | 运行方式 | 是否需要网络/API Key | 核心验证目标 |
|---|---|---|---|
| 第 1 层：单元与组件测试 | Vitest、`packages/tui` 的 `node --test`、`scripts/*.test.mjs` | 否 | 纯函数、协议编解码、TUI 差分渲染、工具脚本正确性 |
| 第 2 层：确定性集成测试 | `packages/coding-agent/test/suite/harness.ts` + `fauxProvider` | 否 | `AgentSession` 状态机、工具调用循环、扩展拦截、会话持久化、重试与压缩 |
| 第 3 层：交互式 TUI 验证 | `tmux` 驱动 `./pi-test.sh` | 视场景而定 | 键盘快捷键、流式渲染布局、终端清屏与无 Key 启动体验 |
| 第 4 层：真实模型行为回归评测 | `npm run eval`（`packages/evals`） | 是 | 修改 System Prompt、工具定义或内置文档后，真实 LLM 的行为是否退化 |

工程原则很直接：**能用第 1、2 层覆盖的逻辑，绝不推迟到第 3、4 层去发现**。前两层在毫秒到秒级完成、零费用、CI 完全可复现；第 3 层用来确认终端真实交互；第 4 层专门衡量真实模型的行为质量。

---

## 24.2 在本仓库安全运行测试

新手在 Pi 仓库里跑测试，最容易踩的两个坑是：混淆“静态检查”与“运行测试”，以及在带有 API Key 的本机直接跑裸 `vitest` 导致意外触发 E2E 收费测试。

### 1. 静态检查：`npm run check`

每次修改代码后，第一步执行：

```bash
npm run check
```

查看根目录 `package.json` 可以看到，`npm run check` 串行执行了以下门禁：

1. `biome check --write --error-on-warnings .`：代码格式与 Lint 检查（警告视为错误）。
2. `check:pinned-deps` / `check:runtime-deps` / `check:ts-imports` / `check:entry-graphs`：校验依赖精确锁版本、运行时依赖边界、相对路径导入规范和入口依赖图。
3. `check:shrinkwrap` 与 `check:install-lock:coding-agent`：校验 `coding-agent` 发布锁文件一致性。
4. `tsgo --noEmit`：全仓 TypeScript 类型检查。
5. `check:browser-smoke`：浏览器侧构建冒烟检查。

注意：`npm run check` **不会运行任何单元测试**，它只做静态与构建期门禁。

### 2. 全量非 E2E 测试：为什么要用 `./test.sh`

当你需要跑全量非 E2E 测试时，不要直接运行 `npm test` 或裸 `vitest`，而是从仓库根目录运行：

```bash
./test.sh
```

原因在于仓库中部分测试会检测宿主机的环境变量（例如 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、AWS/GCP 凭据或本地 Ollama 端点）。一旦检测到对应凭据，E2E 测试就会自动激活，产生真实网络请求和 Token 费用，甚至读取宿主机 `~/.pi` 下的真实配置。

打开根目录的 `test.sh` 可以看到它是如何做环境隔离的：

1. 在临时目录下创建专属沙箱目录 `pi-test.XXXXXX`（带 `.pi-test-owned` 标记，退出时由 `trap cleanup EXIT` 安全清理）。
2. 使用 `env -i` 从**空白环境**启动 `npm test`，只显式放行 `PATH`、`PWD`、隔离后的 `HOME` / `TMPDIR` / `XDG_CONFIG_HOME` / `NPM_CONFIG_*`。
3. 强制写入 `GIT_CONFIG_NOSYSTEM=1`、`GIT_CONFIG_GLOBAL=/dev/null`、`PI_NO_LOCAL_LLM=1`、`AWS_EC2_METADATA_DISABLED=true`，彻底切断宿主机凭据、Git 配置和本地模型发现。

这样跑出来的全量测试既不花一分钱，也不会受本机配置污染。

### 3. 精准运行单个测试文件

日常开发一个扩展或修复一个 Bug 时，不需要每次都跑全量。按所在包选择对应的单文件执行方式：

- **Vitest 管理的包**（`packages/ai`、`packages/agent`、`packages/coding-agent` 等），在对应包目录下执行：

```bash
cd packages/coding-agent
node "$(git rev-parse --show-toplevel)/node_modules/vitest/dist/cli.js" --run test/suite/agent-session-prompt.test.ts
```

这里有一个值得了解的工程细节：根目录的 `vitest.base.ts` 通过 `resolve.alias` 把 `@earendil-works/pi-ai`、`@earendil-works/pi-agent-core`、`@earendil-works/pi-tui` 等 workspace 包直接映射到了各自的 `src/*.ts` 源码入口。因此你修改了 `packages/ai/src/` 后，无需先跑 `npm run build`，直接跑 Vitest 就能立刻测到最新源码。

- **`packages/tui`** 使用 Node 原生测试运行器（`node:test`），不走 Vitest：

```bash
cd packages/tui
node --test test/specific.test.ts
```

---

## 24.3 零费用确定性测试：`fauxProvider` 与 `test/suite/harness.ts`

测试 Agent 代码最大的难点在于：大模型的输出是概率性的，而且每次请求都要走网络。Pi 在 `packages/ai/src/providers/faux.ts` 中内置了一个一等公民级别的假模型提供者（Faux Provider），专门解决“无网络、零费用、100% 确定性”的端到端状态机测试。

### 1. `faux.ts` 的工作机制

`fauxProvider()` 并不是简单返回一个静态字符串，它完整实现了 `pi-ai` 的流式协议：

- **响应队列**：通过 `setResponses(steps)` 或 `appendResponses(steps)` 预设接下来每一轮 LLM 调用的返回值。每收到一次请求，就从队列头部弹出一个 `FauxResponseStep`；如果队列空了，则返回一个标准的 `stopReason: "error"` 错误消息（`"No more faux responses queued"`）。
- **静态与动态两种步骤**：
  - 静态消息：直接用 `fauxAssistantMessage("hello")`、`fauxText(...)`、`fauxThinking(...)`、`fauxToolCall(name, args)` 构造。
  - 动态工厂函数：传入 `(context, options, state, model) => AssistantMessage`，可以在测试运行时实时检查上一步传给模型的 `context.messages`、`context.tools` 或 `context.systemPrompt`，再决定本轮返回什么。
- **真实流式事件**：内部 `streamWithDeltas()` 会把文本、思考块和工具调用参数切分成小块，按顺序推送 `start`、`text_start`/`text_delta`/`text_end`、`toolcall_start`/`toolcall_delta`/`toolcall_end`、`done`（或 `error`/`aborted`）事件。
- **用量与缓存模拟**：`withUsageEstimate()` 会按字符数估算 `input`/`output` Token，并在提供 `sessionId` 时根据公共前缀模拟 `cacheRead` 与 `cacheWrite`，`cost` 全部为 `0`。

如果你在测试 `pi-ai` 或自定义 `Models` 集合，可以直接用 `fauxProvider()`：

```ts
import { createModels } from "@earendil-works/pi-ai";
import { fauxAssistantMessage, fauxProvider } from "@earendil-works/pi-ai/providers/faux";

const faux = fauxProvider();
const models = createModels();
models.setProvider(faux.provider);
faux.setResponses([fauxAssistantMessage("pong")]);
```

### 2. `packages/coding-agent/test/suite/harness.ts` 做了什么

如果要测试完整的 `AgentSession`（包括工具执行、扩展钩子 `tool_call` / `context` / `model_select`、事件流、会话记录和设置项），直接使用 `packages/coding-agent/test/suite/harness.ts` 提供的 `createHarness()`。

打开 `harness.ts` 可以看到它帮你一次性装配好了全部隔离依赖：

1. 调用 `registerFauxProvider({ models: options.models })` 注册假模型。
2. 创建纯内存的 `SessionManager.inMemory()`、`SettingsManager.inMemory(options.settings)` 和 `AuthStorage.inMemory()`（写入占位 key `"faux-key"`）。
3. 创建独立临时工作目录 `tempDir`，并把 `options.extensionFactories`、`options.tools` 挂载到 `AgentSession`。
4. 订阅 `session.subscribe(...)`，把运行期间产生的所有 `AgentSessionEvent` 收集到 `harness.events`，并提供 `harness.eventsOfType("tool_execution_end")` 等便捷过滤方法。
5. 提供 `harness.cleanup()` 统一释放 Session、注销 Faux Provider 并删除临时目录。

### 3. 完整实战示例：零费用测试“扩展拦截危险 `bash` 命令”

下面给出一个完整的 Vitest 用例（可直接放在 `packages/coding-agent/test/suite/` 下运行）。它模拟以下闭环：

1. 模型第 1 轮发出一个危险的 `bash` 工具调用：`rm -rf /tmp/prod-data`。
2. 我们的扩展监听 `tool_call` 事件，识别到 `rm -rf` 后返回 `{ block: true, reason: "..." }`。
3. 模型第 2 轮通过动态工厂函数检查自己收到的 `toolResult`，确认 `isError === true` 且包含拦截原因，然后输出最终安全答复。
4. 断言 `bash` 工具的 `execute` 从未被调用，整个过程不联网、不需要任何 API Key、花费 0 Token。

```ts
import type { AgentTool } from "@earendil-works/pi-agent-core";
import { fauxAssistantMessage, fauxToolCall } from "@earendil-works/pi-ai";
import { Type } from "typebox";
import { afterEach, describe, expect, it } from "vitest";
import { createHarness, getAssistantTexts, getMessageText, type Harness } from "./harness.ts";

describe("bash guard extension", () => {
	const harnesses: Harness[] = [];

	afterEach(() => {
		while (harnesses.length > 0) {
			harnesses.pop()?.cleanup();
		}
	});

	it("blocks dangerous bash commands before execution and feeds the reason back to the model", async () => {
		const executedCommands: string[] = [];

		// 1. 注入受控的 bash 工具，方便断言它绝对没有被执行
		const mockBashTool: AgentTool = {
			name: "bash",
			label: "Bash",
			description: "Run a shell command",
			parameters: Type.Object({ command: Type.String() }),
			execute: async (_toolCallId, params) => {
				const command =
					typeof params === "object" && params !== null && "command" in params ? String(params.command) : "";
				executedCommands.push(command);
				return {
					content: [{ type: "text", text: `ran: ${command}` }],
					details: {},
				};
			},
		};

		// 2. 创建带扩展的隔离 Harness
		const harness = await createHarness({
			tools: [mockBashTool],
			extensionFactories: [
				(pi) => {
					pi.on("tool_call", async (event) => {
						if (event.toolName === "bash" && String(event.input.command).includes("rm -rf")) {
							return {
								block: true,
								reason: "Blocked destructive rm -rf command by policy.",
							};
						}
						return undefined;
					});
				},
			],
		});
		harnesses.push(harness);

		// 3. 预设两轮模型剧本：第 1 轮发起危险调用，第 2 轮检查被拦截后的 toolResult
		let sawBlockedToolResult = false;
		harness.setResponses([
			fauxAssistantMessage(fauxToolCall("bash", { command: "rm -rf /tmp/prod-data" }), {
				stopReason: "toolUse",
			}),
			(context) => {
				const lastMessage = context.messages[context.messages.length - 1];
				if (
					lastMessage?.role === "toolResult" &&
					lastMessage.isError &&
					getMessageText(lastMessage).includes("Blocked destructive rm -rf")
				) {
					sawBlockedToolResult = true;
				}
				return fauxAssistantMessage("Understood. I will not run destructive rm -rf commands.");
			},
		]);

		// 4. 触发一次完整对话
		await harness.session.prompt("Clean up /tmp/prod-data");

		// 5. 断言行为结果
		expect(executedCommands).toEqual([]);
		expect(sawBlockedToolResult).toBe(true);
		expect(harness.getPendingResponseCount()).toBe(0);
		expect(getAssistantTexts(harness)).toEqual(["Understood. I will not run destructive rm -rf commands."]);
	});
});
```

通过这种写法，你可以把第 14 章和第 19 章写的所有安全策略、参数改写、模型切换和重试逻辑，全部沉淀成秒级运行的确定性回归测试。

---

## 24.4 实战调试：扩展加载、输出守卫、会话日志与 `tmux` TUI 验证

当问题出现在本地运行或真实终端里时，光靠单测不够，还需要一套顺手的调试手段。

### 1. 用 `--verbose` 和 `/reload` 排查扩展加载

如果扩展没有生效、自定义工具没出现在列表里，或者项目配置没按预期加载，先用 `--verbose` 启动：

```bash
pi --verbose -e ./my-extension.ts
```

`--verbose` 会覆盖设置项中的 `quietStartup`，在启动阶段输出完整的资源与扩展加载诊断信息（包括路径解析失败、导出格式错误、语法报错等）。

在交互式 TUI 中修改扩展代码后，不需要退出重启会话，直接输入斜杠命令：

```text
/reload
```

`/reload` 会重新扫描并加载扩展、技能和提示词模板，同时保留当前会话历史，大幅缩短“改代码 -> 看效果”的反馈回路。

### 2. 为什么扩展里不要写 `console.log()`：`output-guard.ts` 机制

很多开发者习惯在扩展里打 `console.log("debug:", event)`，但在 Pi 里这会引发两类截然不同的问题：

- **交互式 TUI 模式**：`stdout` 归 `pi-tui` 的差分渲染器独占。渲染器根据自己维护的屏幕缓冲区和光标坐标增量刷屏，扩展直接向 `stdout` 打印普通文本会打乱光标位置，导致界面花屏、残影或输入框错位。
- **非交互模式（Print / JSON / RPC）**：`stdout` 是给上游程序解析的结构化协议通道（例如 `--mode json` 的事件流或 `--mode rpc` 的 JSONL 响应）。

为了防止扩展或第三方库意外破坏协议流，Pi 在 `packages/coding-agent/src/core/output-guard.ts` 实现了输出守卫：

- `main.ts` 在 `appMode !== "interactive"`（且非纯元数据命令）时调用 `takeOverStdout()`，`rpc-mode.ts` 入口同样调用 `takeOverStdout()`。
- `takeOverStdout()` 会接管 `process.stdout.write`，把所有常规 `stdout` 写入（包括 `console.log`）统一重定向到 `stderr`。
- Pi 自身的协议输出则绕过被接管的 `process.stdout.write`，通过保存下来的原始句柄 `writeRawStdout()` 串行写出（并处理 `ENOBUFS` / `EAGAIN` 背压重试）。

因此，开发扩展时的正确日志习惯是：

- 需要给终端用户看的提示：调用 `ctx.ui.notify(message, "info" | "warning" | "error")`。
- 需要开发期排查的详细日志：写入独立临时日志文件，或明确使用 `console.error(...)` 输出到 `stderr`（并在交互模式下配合 `2>/tmp/pi-debug.log` 重定向）。

### 3. 直接检查会话 JSONL：`~/.pi/agent/sessions/*.jsonl`

当你想确认“模型到底看到了什么上下文”或“工具返回的原始内容是什么”时，最直接的证据就是落盘的会话文件（默认位于 `~/.pi/agent/sessions/` 下按工作目录分组的 `.jsonl` 文件）。

因为文件是逐行 JSONL，可以直接用命令行工具检索：

```bash
# 查看最近一次会话的条目类型分布
ls -t ~/.pi/agent/sessions/*/*.jsonl | head -n 1 | xargs jq -r '.type' | sort | uniq -c

# 实时跟踪某个会话里新增的消息与工具结果
tail -f ~/.pi/agent/sessions/<encoded-cwd>/<session>.jsonl | jq '{type, role: .message.role, stopReason: .message.stopReason}'
```

通过对照 JSONL 中的 `model_change`、`message`（含 `toolCall` / `toolResult`）和 `compaction` 条目，可以迅速判断问题是出在扩展拦截、工具输出截断，还是上下文压缩阶段。

### 4. 用 `tmux` + `./pi-test.sh` 验证交互式 TUI

当你需要验证 TUI 交互行为（例如快捷键绑定、启动横幅、无 API Key 时的提示或流式渲染排版）时，可以在受控的 `tmux` 虚拟终端里运行仓库自带的 `./pi-test.sh`（它通过 `tsx` 直接运行源码，并支持 `--no-env` 剥离所有 Provider API Key 环境变量）：

```bash
# 1. 启动一个 80x24 的后台 tmux 会话
tmux new-session -d -s pi-test -x 80 -y 24

# 2. 启动源码版 Pi（加 --no-env 可测试无 API Key 路径）
tmux send-keys -t pi-test "./pi-test.sh --no-env" Enter

# 3. 等待启动完成并抓取当前屏幕内容
sleep 3 && tmux capture-pane -t pi-test -p

# 4. 模拟用户输入或快捷键（例如发送提示词、Escape、Ctrl+O）
tmux send-keys -t pi-test "/help" Enter
sleep 1 && tmux capture-pane -t pi-test -p
tmux send-keys -t pi-test Escape

# 5. 清理会话
tmux kill-session -t pi-test
```

这种方式不需要人工盯着终端，非常适合在修改 TUI 组件或交互扩展后做快速回归核对。

---

## 24.5 真实模型行为回归评测：`packages/evals`

确定性单测能保证“代码按剧本运行”，但它回答不了另一类核心问题：**当我们修改了默认 System Prompt、工具描述或内置文档，或者切换了新一代模型时，真实大模型是否依然能正确完成端到端任务？**

这就是 `packages/evals` 的职责。它基于 `vitest-evals` 构建，专门对真实模型运行行为评测（Behavioral Evals）。

### 1. 运行方式与配置

从仓库根目录运行：

```bash
# 通过 CLI 参数指定 Provider 与模型
npm run eval -- --provider anthropic --model claude-sonnet-4-5

# 或者先设置环境变量，再只跑单个 eval 文件
PI_PROVIDER=anthropic PI_MODEL=claude-sonnet-4-5 npm run eval -- src/smoke.eval.ts
```

查看 `packages/evals/scripts/run-evals.mjs` 和 `packages/evals/vitest.config.ts` 可以看到几个关键设定：

- 仅匹配 `src/**/*.eval.ts` 文件（避免混入普通单测；`packages/evals` 自身的工具单测走 `vitest.test.config.ts`）。
- 默认 `fileParallelism: false`、`testTimeout: 120000`、`hookTimeout: 30000`，适应真实 LLM 调用的延迟与限流。
- 每次运行自动在 `packages/evals/.eval/<timestamp>_<uuid>/` 下创建产物目录（也可通过 `PI_EVAL_ARTIFACT_DIR` 指定）。

### 2. `createPiCodingAgentHarness()`：把完整 Pi 包装成评测 Harness

`packages/evals/src/pi-harness.ts` 提供了 `createPiCodingAgentHarness()`，它为每一条用例提供端到端的隔离环境：

1. **环境隔离**：调用 `mkdtemp` 创建 `pi-eval-*` 临时目录，内含独立的 `workspace`、`agent` 和 `sessions` 子目录，并断言启动时没有任何外部扩展（`getExtensionPaths().length === 0`）。
2. **真实模型接入**：通过 `ModelRuntime.create()` 解析 `--provider`/`--model` 或 `PI_PROVIDER`/`PI_MODEL` 指定的真实模型。
3. **支持多步交互与热重载**：`PiCodingAgentInput` 既可以是单条字符串，也可以是步骤数组：
   `Array<{ type: "prompt"; content: string } | { type: "reload" }>`。
4. **结构化采集**：将 `AgentSession` 的消息转换为 `vitest-evals` 的 `TranscriptEvent[]`（含 `message`、`tool_call`、`tool_result`），同时汇总 `inputTokens`、`outputTokens`、`cacheReadTokens`、`cacheWriteTokens`、`toolCalls` 和 `estimatedCostUsd`。
5. **自动留档**：无论用例成功还是失败，`finally` 阶段都会读取 `sessionManager.getSessionFile()` 并把完整的 `session.jsonl` 写入评测产物。

### 3. 两个真实源码案例

仓库内自带两个非常典型的评测文件：

**案例一：最小端到端冒烟评测（`packages/evals/src/smoke.eval.ts`）**

关闭所有工具（`noTools: "all"`），验证最基础的对话链路、模型选择与 Token 统计是否正常：

```ts
import { expect } from "vitest";
import { describeEval } from "vitest-evals";
import { createPiCodingAgentHarness } from "./pi-harness.ts";

const piCodingAgentHarness = createPiCodingAgentHarness({ noTools: "all" });

describeEval("Pi Coding Agent smoke", { harness: piCodingAgentHarness }, (it) => {
	it("runs a basic prompt end to end", async ({ run }) => {
		const result = await run("What's the capital of France? Respond with only the city name.");

		expect(result.output.trim()).toBe("Paris");
		expect(result.errors).toEqual([]);
		expect(result.usage.provider).toBe(process.env.PI_PROVIDER);
		expect(result.usage.model).toBe(process.env.PI_MODEL);
		expect(result.usage.totalTokens).toBeGreaterThan(0);
	});
});
```

**案例二：A/B 对比与多步评测（`packages/evals/src/extensions.eval.ts`）**

这个评测验证一个非常实际的问题：**默认 System Prompt 里附带的 Pi 文档与指南，是否真的能帮模型一次写出规范可用的 Pi 扩展？**

它的设计包含三个亮点：

1. **A/B Harness 对比**：用 `evalHarnessTable` 同时跑两组配置——`baseline`（`system-prompt-without-docs`，裁掉 `Guidelines:` 和 Pi 文档段落）与 `candidate`（`default-system-prompt`，保留完整默认提示词）。
2. **三步真实工作流**：
   - 第 1 步 `prompt`：让模型在工作区编写一个注册 `hello` 工具的 Pi 扩展。
   - 第 2 步 `reload`：调用 `session.reload()` 真实加载模型刚写出来的扩展。
   - 第 3 步 `prompt`：让模型调用自己刚写的 `hello` 工具问候 `Bob`，并只返回工具结果。
3. **确定性评分器（`createJudge`）**：`ExtensionAuthoringJudge` 直接检查硬指标——生成的 `.pi/extensions/hello.ts` 是否导入规范包名 `@earendil-works/pi-coding-agent`（而不是已废弃的旧包名）、扩展加载是否零报错、`hello` 工具是否被注册、模型是否成功调用 `hello({ name: "Bob" })` 且返回 `"Hello, Bob!"`、最终文本是否精确等于 `"Hello, Bob!"`。

### 4. 查看 `.eval/` 离线产物

每次评测结束后，`packages/evals/src/vitest-evals/artifacts.ts` 中的 `persistEvalArtifactReferences()` 会把产物落盘到 `packages/evals/.eval/<timestamp>_<uuid>/`：

- `sessions/<sha256(runId)>/session.jsonl`：该次评测完整的会话记录。
- `sources/<sha256(runId)>/hello.ts`：类似 `extensions.eval.ts` 通过 `recordEvalSourceArtifact()` 保存的模型生成源码。

当某次评测掉分时，你可以直接打开对应的 `session.jsonl` 和生成源码，准确复盘模型是在哪一步写错了导入路径、漏了参数，还是触发了工具报错。

---

## 24.6 本章小结与阅读打卡

### 本章 3 条核心收获

1. **按金字塔分层验证**：日常逻辑用单测与 `fauxProvider` 集成测试覆盖（毫秒级、零费用、确定性）；终端交互用 `tmux` + `./pi-test.sh` 验证；提示词与模型行为回归交给 `packages/evals`。
2. **环境隔离与输出守卫是工程底线**：跑全量测试始终用 `./test.sh` 防止误触真实 API Key；写扩展时不要用 `console.log()`，理解 `output-guard.ts` 在非交互模式下接管 `stdout` 的原因，善用 `--verbose`、`/reload` 与 `~/.pi/agent/sessions/*.jsonl` 排障。
3. **Evals 用来衡量概率性行为**：`createPiCodingAgentHarness()` 支持多步 `prompt`/`reload`、A/B 对比和自动留存 `session.jsonl` 产物，让 System Prompt 和工具设计的改动有据可依。

### 推荐立刻打开阅读的 2 个源码文件

1. `packages/coding-agent/test/suite/harness.ts`（约 225 行）：看清一个零费用、全隔离的 `AgentSession` 测试环境是如何用 `registerFauxProvider` 和纯内存 Manager 组装出来的。
2. `packages/evals/src/extensions.eval.ts`（约 140 行）：学习如何用 `evalHarnessTable`、`prompt -> reload -> prompt` 多步编排和 `createJudge` 写出高质量的真实模型行为评测。

### 下一章预告

到这里，我们已经能够安全地开发、调试并回归验证自己的扩展与定制流程。下一章（第 25 章《部署与隔离：把安全边界放在正确层》）将解决另一个上线前绕不开的问题：Pi 默认以当前用户权限运行，如何根据团队场景在 Plain Docker、Docker Sandboxes、Gondolin micro-VM 与 OpenShell 之间选择合适的隔离拓扑，把文件系统、进程与 API 凭据放到正确的安全边界内。

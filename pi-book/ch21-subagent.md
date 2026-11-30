# 第 21 章 Subagent：用独立 Pi 进程隔离上下文

> Pi 把 subagent 实现为 Extension tool（见 `examples/extensions/subagent/`），为每个委托任务启动一个独立的 `pi --mode json -p --no-session` 子进程。

## 21.1 为什么用子进程

独立进程提供：

- 独立的 context window 和 Agent Loop，避免探索过程的中间工具输出污染主会话上下文；
- 可单独指定 model、thinking level 与 tools；
- stdout JSONL 可结构化收集事件、消息和 usage；
- 主会话只接收整理后的 tool result。

子进程默认继承当前环境变量并在指定 `cwd` 运行，本身不提供 OS 级隔离。若要限制文件系统、网络或凭据访问，仍需配合容器或 VM 并显式收紧 `env`。

## 21.2 Agent 定义

官方示例从 `~/.pi/agent/agents/*.md`（用户级）和 `.pi/agents/*.md`（项目级）读取 Markdown 定义：

```md
---
name: reviewer
description: Inspect code for correctness and regression risks.
tools: read,grep,find,ls
model: anthropic/claude-sonnet-4-5
---

Act as a read-only reviewer. Cite files and explain concrete failure paths.
```

frontmatter 提供路由与权限配置，正文作为追加的系统提示。

## 21.3 启动命令与 `getPiInvocation()`

核心启动参数：

```ts
const args = ["--mode", "json", "-p", "--no-session"];
if (agent.model) args.push("--model", agent.model);
if (agent.tools?.length) args.push("--tools", agent.tools.join(","));
if (tmpPromptPath) args.push("--append-system-prompt", tmpPromptPath);
args.push(`Task: ${task}`);
```

系统提示正文先以 `0o600` 权限写入临时文件，再通过 `--append-system-prompt <path>` 传入，执行完成后在 `finally` 中删除临时目录。

### 如何跨运行时定位 `pi` 可执行文件：`getPiInvocation()`

子进程不能简单硬编码 `spawn("pi", args)`：在源码仓库中通过 `./pi-test.sh`（`tsx`）运行、在 Node 全局安装运行、或者在 Bun 单文件编译产物中运行时，`PATH` 里可能没有 `pi`，或指向了不同版本。

`examples/extensions/subagent/index.ts` 用 `getPiInvocation()` 统一处理三种场景：

```ts
import * as fs from "node:fs";
import * as path from "node:path";

function getPiInvocation(args: string[]): { command: string; args: string[] } {
  const currentScript = process.argv[1];
  const isBunVirtualScript = currentScript?.startsWith("/$bunfs/root/");
  // 1. Node / tsx / 源码运行：复用当前解释器 + 当前入口脚本
  if (currentScript && !isBunVirtualScript && fs.existsSync(currentScript)) {
    return { command: process.execPath, args: [currentScript, ...args] };
  }

  // 2. Bun 编译的独立二进制（execPath 本身就是 pi 二进制，不是 node/bun）
  const execName = path.basename(process.execPath).toLowerCase();
  const isGenericRuntime = /^(node|bun)(\.exe)?$/.test(execName);
  if (!isGenericRuntime) {
    return { command: process.execPath, args };
  }

  // 3. 兜底：从 PATH 查找 pi
  return { command: "pi", args };
}
```

拿到 `invocation` 后，再以 `shell: false` 启动子进程：

```ts
const invocation = getPiInvocation(args);
const child = spawn(invocation.command, invocation.args, {
  cwd: requestedCwd ?? parentCwd,
  shell: false,
  stdio: ["ignore", "pipe", "pipe"],
});
```

`shell: false` 避免把 `task` 字符串交给 shell 解释（防止命令注入），同时关闭 `stdin`（`"ignore"`）防止子进程阻塞等待输入。

## 21.4 解析 JSONL 事件流

子进程使用 `--mode json` 时，每行 stdout 都是一个独立的 JSON 事件对象。下面是一次典型只读审查子进程输出的精简片段：

```jsonl
{"type":"session","version":3,"id":"...","timestamp":"2026-09-06T01:00:00.000Z","cwd":"/repo"}
{"type":"agent_start"}
{"type":"turn_start"}
{"type":"message_end","message":{"role":"user","content":[{"type":"text","text":"Task: Check error handling in auth.ts"}]}}
{"type":"message_end","message":{"role":"assistant","content":[{"type":"toolCall","id":"call_1","name":"read","arguments":{"path":"src/auth.ts"}}],"model":"claude-sonnet-4-5","stopReason":"toolUse","usage":{"input":1200,"output":45,"cacheRead":0,"cacheWrite":0,"totalTokens":1245,"cost":{"total":0.0042}}}}
{"type":"tool_execution_start","toolCallId":"call_1","toolName":"read","args":{"path":"src/auth.ts"}}
{"type":"tool_execution_end","toolCallId":"call_1","toolName":"read","result":{"content":[{"type":"text","text":"..."}]},"isError":false}
{"type":"message_end","message":{"role":"toolResult","toolCallId":"call_1","toolName":"read","content":[{"type":"text","text":"..."}],"isError":false}}
{"type":"turn_end","message":{"role":"assistant","content":[]},"toolResults":[]}
{"type":"turn_start"}
{"type":"message_end","message":{"role":"assistant","content":[{"type":"text","text":"Finding: src/auth.ts:42 swallows lock errors."}],"model":"claude-sonnet-4-5","stopReason":"stop","usage":{"input":1850,"output":62,"cacheRead":1100,"cacheWrite":0,"totalTokens":1912,"cost":{"total":0.0031}}}}
{"type":"agent_end","messages":[...]}
```

父进程按行切分 stdout（注意保留未收完的尾行缓冲，进程 `close` 时再冲刷最后一行），重点提取：

- `message_end` 中的 `assistant` 消息：累计 `turns`、`usage`（input/output/cache/cost/contextTokens），记录 `model`、`stopReason` 和 `errorMessage`；
- 最终回复：倒序扫描收集到的消息列表，取最后一条 `assistant` 消息里的文本块，而不是只取第一轮输出（因为前几轮往往在调用工具）；
- `stderr` 与进程退出码 `exitCode`。

判断子任务是否失败时，不能只检查 `exitCode !== 0`：模型调用报错或中断时进程可能仍以 `0` 退出，必须同时检查 `stopReason === "error" || stopReason === "aborted"`。

对返回给主模型的输出应做字节上限截断（官方示例每个并行任务上限 `50 KB`），同时把完整消息结构保留在 tool result 的 `details` 中供 UI 展开查看。

## 21.5 Single、Parallel 与 Chain

```mermaid
flowchart LR
  S["single"] --> A["一个 agent / 一个 task"]
  P["parallel"] --> B1["agent 1"]
  P --> B2["agent 2"]
  P --> B3["agent 3"]
  C["chain"] --> C1["step 1"] --> C2["step 2 使用 previous"] --> C3["step 3"]
```

官方示例限制最多 8 个并行任务、最大并发度 4，防止瞬间打满 API 限流或本机 CPU。

- **parallel**：适合彼此独立的审查视角（如 correctness / security / tests）；
- **chain**：适合后一步依赖前一步产出的流水线，通过 `{previous}` 占位符传递上一步结论。注意截断或摘要 `{previous}`，避免链路越跑越长导致成本失控。

## 21.6 中断与失败传播

把工具 `execute(..., signal)` 的 `AbortSignal` 绑定到子进程：收到 abort 后发送 `SIGTERM`，并在 5 秒超时后升级为 `SIGKILL`。

返回结果应保留 agent 名、任务、`exitCode`、`stopReason`、`stderr` 和 `usage`，让主模型能明确区分“审查通过、无问题”和“子进程执行失败”。并行任务应采用部分成功语义：保留已完成子任务的输出，只标记失败项。

## 21.7 动手验证

可以直接用仓库自带的 subagent 示例扩展跑通一次单任务委托：

```bash
# 1. 准备一个最小只读 agent 定义
mkdir -p .pi/agents
cat <<'EOF' > .pi/agents/reviewer.md
---
name: reviewer
description: Read-only code reviewer
tools: read,grep,find,ls
---

Inspect the target file and list concrete bugs or edge cases. Keep it concise.
EOF

# 2. 用 -e 加载官方 subagent 扩展并启动 Pi
pi -e packages/coding-agent/examples/extensions/subagent/index.ts
```

在交互界面中输入：

```text
Use the subagent tool with agent "reviewer" to inspect package.json and report any issues.
```

预期现象：

- 主会话调用 `subagent` 工具，工具框内实时流式显示子进程执行的 `read` 调用与进度；
- 完成后显示子任务的 `turns`、token 用量与最终结论，且主会话上下文只增加这一条精简后的 tool result；
- 若要单独观察子进程原始输出，也可直接在终端执行：
  ```bash
  pi --mode json -p --no-session --tools read,ls "List files in the current directory"
  ```

## 21.8 与 Skill 的区别

| Skill | Subagent |
|---|---|
| 当前 Agent 读取说明 | 启动新 Pi 进程执行 |
| 共享当前 context window | 独立 context window |
| 主要成本是提示长度 | 产生额外完整模型调用与进程开销 |
| 适合规范化流程 | 适合并行视角与重探索任务的上下文隔离 |

能由 Skill 清楚指导当前 Agent 完成的任务，不需要启动子进程；只有当上下文隔离或并行收益明显大于延迟、成本和失败处理复杂度时，再引入 Subagent。

## 21.9 本章小结与阅读打卡

**本章要点**
- **独立进程换取上下文隔离**：Subagent 作为 Extension tool 运行 `pi --mode json -p --no-session`，通过 `getPiInvocation()` 兼容源码、Node 与 Bun 二进制，并以 `shell: false` 防止命令注入。
- **完整解析 JSONL 与失败信号**：按行解析子进程 stdout 聚合 turns 与 usage，取最后一条 `assistant` 文本并截断返回；判定失败必须同时检查 `exitCode !== 0` 与 `stopReason === "error" | "aborted"`。
- **受控编排与理性选型**：支持 single、有并发上限的 parallel 和带 `{previous}` 传递的 chain 模式，并将 `AbortSignal` 映射为 `SIGTERM -> SIGKILL`；简单流程优先用 Skill，避免为低收益任务付出多进程和重复 token 成本。

**源码阅读打卡**
- `packages/coding-agent/examples/extensions/subagent/index.ts`：重点看 `getPiInvocation()`、JSONL 流式解析、并发池控制与 `AbortSignal` 子进程终止逻辑。
- `packages/coding-agent/examples/extensions/subagent/agents.ts`：查看 `~/.pi/agent/agents` 与 `.pi/agents` 的 Markdown frontmatter 加载与合并规则。

**下一章预告**
无论是主会话还是 Subagent，底层都需要连接具体的大模型服务；当团队使用本地 Ollama/vLLM、企业代理网关或私有协议模型时，该如何平滑接入？**第 22 章（自定义 Provider 与私有模型）**将按复杂度递进，讲解 `models.json`、`pi.registerProvider()`、`createProvider()` 与凭据解析机制。

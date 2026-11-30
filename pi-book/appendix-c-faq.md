# 附录 C 常见问题与排障

> 排障前先运行 `pi --version`，记录包版本、运行模式、OS、Node/Bun 版本、终端类型和最小复现命令。

## C.1 安装与本仓库开发

### Q1：全局安装后 `pi` 不存在

确认 npm 全局 bin 目录在 `PATH` 中，并重新打开 shell：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
npm prefix -g
command -v pi
```

### Q2：在源码仓库如何运行当前代码

仓库根目录脚本 `./pi-test.sh` 通过工作区 `tsx` 直接运行 `packages/coding-agent/src/cli.ts`，不需要先编译 `dist`。先按仓库要求执行 `npm install --ignore-scripts`，再运行 `./pi-test.sh`。

### Q3：改代码后跑什么

代码变更后先运行全量静态检查：

```bash
npm run check
```

`npm run check` 不运行测试。所有非 e2e 测试通过根目录 `./test.sh` 执行，或在对应包目录运行单个测试文件。

## C.2 登录与模型

### Q4：提示没有凭据

交互模式运行 `/login`，或按 Provider 文档导出环境变量 / 配置 `~/.pi/agent/auth.json`。注意环境变量对应的是 Provider（如 `ANTHROPIC_API_KEY`），不是模型 ID。

### Q5：`--list-models` 没有目标模型

加上 `--verbose` 依次排查：Provider 扩展是否在模型解析前完成注册、项目是否已 trust、动态 factory 是否报错、是否配置了 `apiKey`（无鉴权本地服务也要填占位符如 `"ollama"`）、`models.json` 是否存在语法错误。

### Q6：私有 OpenAI-compatible 服务能聊天但 tool call 失败

普通文本流通过不代表工具协议完全兼容。核对 `api` 类型、`compat.supportsDeveloperRole`、`compat.maxTokensField`、`compat.requiresToolResultName` 以及 reasoning 格式，并用真实多轮工具调用测试验证。

## C.3 Project trust 与资源

### Q7：拒绝 trust 后哪些资源不加载

项目 `.pi` 下的 settings、Extensions、Skills、Prompts、Themes、system prompt 文件、项目 `.agents/skills` 以及项目级 packages 会跳过；全局和 CLI `-e` 显式传入的扩展仍正常加载。

### Q8：为什么未信任项目的 `AGENTS.md` 仍生效

Context files 不受 project trust 门控。处理不可信仓库时应传入 `--no-context-files`，或在容器/VM 沙箱中运行。

### Q9：CI 卡在 trust

非交互模式不会弹确认框。在 CI 中配置 `defaultProjectTrust`，或按需显式传入 `--no-approve`（安全默认）/`--approve`（仅限已审查仓库）。

## C.4 会话

### Q10：`-c` 找不到预期会话

默认 sessions 按 `cwd` 编码分目录保存。检查当前工作目录、`PI_CODING_AGENT_DIR`、`--session-dir` 以及上次是否带了 `--no-session`。用 `pi -r` 浏览会话列表通常比手找文件更快。

### Q11：`/tree`、`/fork`、`/clone` 有何区别

- `/tree`：在原 JSONL 文件内切换活动叶节点；
- `/fork`：从历史某条 user message 分叉出新会话文件；
- `/clone`：把当前活动分支完整复制为新会话文件。

### Q12：压缩后原消息丢了吗

不会。JSONL 会话文件中的完整历史保持不变；只是后续发给模型的上下文改由 compaction summary 和保留尾部拼装而成。

## C.5 工具与安全

### Q13：为什么 `bash`/`write` 没弹确认

Pi 默认以当前用户权限运行，不内置全局权限弹窗。需要确认门控时编写或安装 `tool_call` 拦截扩展，缩小 `--tools`，并在需要强隔离时使用 Docker Sandboxes、Gondolin 或 OpenShell。

### Q14：只移除 `write`/`edit` 是否等于只读

不是。`bash`、`!` 命令和自定义工具仍可写文件。真正的只读边界需要只读挂载或沙箱策略。

### Q15：工具输出被截断（truncated）怎么办

根据工具返回的行号 `offset`/`limit` 或完整输出文件路径分片读取；先用 `grep`/`find` 缩小范围，不要盲目拉大输出上限。

### Q16：模型反复调用被 block 的工具

`tool_call` 返回的 `reason` 会作为错误 tool result 发回模型。在 `reason` 中写明可用的替代方案，或直接通过 `pi.setActiveTools()` 移除该工具。

## C.6 TUI

### Q17：界面错位或闪烁

记录终端类型、tmux、`TERM`、列宽与主屏/备用屏模式。排查扩展是否直接向 `stdout` 打印了内容、自定义组件是否输出了超过 `width` 的行、ANSI 样式是否漏写重置。

### Q18：Shift+Enter 或组合键异常

确认终端支持 Kitty keyboard protocol 或已启用兼容模式，检查 tmux 是否开启 passthrough 以及 `~/.pi/agent/keybindings.json` 配置。

### Q19：图片不显示

确认终端支持 Kitty 或 iTerm2 图形协议，并在 tmux 中开启图形 passthrough；不支持图形协议的终端会回退为文本占位信息。

## C.7 Extension、Skill 与 Template

### Q20：Extension 没加载

运行 `pi --verbose` 查看加载诊断，检查：文件是否为 `.ts` 或目录 `index.ts`、默认导出是否为注册函数、项目是否已 trust、是否传了 `--no-extensions`、扩展目录的依赖是否已安装。

### Q21：`/name` 命令没出现在补全

Prompt Template 文件名、Skill `name` 或 `pi.registerCommand(name)` 会注册为斜杠命令。运行 `pi --verbose` 检查命名冲突诊断（同名扩展命令会保留并附带后缀）。

### Q22：Skill 描述出现了，但模型不读取正文

渐进披露不保证模型主动触发。用户可直接输入 `/skill:name` 强制展开，或把 `SKILL.md` 的 `description` 写得更明确（说明具体触发场景），同时确保 `read` 工具处于激活状态。

### Q23：Extension 在 `-p` / JSON / RPC 中崩溃或行为异常

先区分 `ctx.hasUI` 和 `ctx.mode`：

- `ctx.hasUI` 在 **TUI 和 RPC 模式**下都为 `true`（RPC 通过 `extension_ui_request` 转发 `confirm`/`select`/`input`/`editor`）；仅在 **`print`（`-p`）和 `json` 模式**下为 `false`。
- 调用 `confirm`/`select`/`input`/`editor` 前检查 `if (!ctx.hasUI)`，为非交互模式提供明确兜底（如自动阻断或使用默认值）。
- 调用仅终端支持的组件 API（如 `ctx.ui.custom()`、`setWidget()`、`setFooter()`、`setEditorComponent()`）前检查 `if (ctx.mode === "tui")`。

### Q24：为什么扩展里不能用 `console.log()`

- 在 TUI 模式下，Pi 接管了整个终端屏幕，向 `stdout` 直接写文本会破坏光标位置和差分渲染；
- 在 `--mode json` 和 `--mode rpc` 模式下，`stdout` 是严格的 JSONL 协议流，混入普通日志会导致调用方 JSON 解析失败。

替代做法：给用户看的提示用 `ctx.ui.notify()`；开发期调试日志用 `process.stderr.write()` 或追加写入临时日志文件。

### Q25：怎么在不花 API 费用的情况下测扩展

使用 `@earendil-works/pi-ai/providers/faux` 导出的 `fauxProvider()`、`fauxAssistantMessage()`、`fauxToolCall()` 配合 `createAgentSession()` 与 `DefaultResourceLoader` 在内存中离线测试（详见第 19 章 18.7 节），可以完整覆盖工具调用、拦截逻辑和状态恢复而不消耗任何真实 token。

### Q26：`tool_call` 修改参数后出现异常

`tool_call` 原地修改 `event.input` 后不会重新执行 schema 校验。修改参数时必须保证字段类型和必填项合法，并为其编写单元测试。

## C.8 JSON 与 RPC

### Q27：`--mode json` 与 `--mode rpc` 有何区别

`--mode json` 是单向只读事件输出；`--mode rpc` 是 stdin 命令 + stdout 响应/事件的双向 JSONL 协议（支持交互式 UI 请求转发）。两者都独立于实验性 CBOR `pi-protocol`。

### Q28：RPC 客户端偶尔 JSON 解析失败

只按 LF（`\n`）切分行并去掉可选 CR（`\r`）；不要使用会把 Unicode U+2028 / U+2029 当作换行符的读取器。持续排空 stdout，单独读取 stderr，只在收到完整行后再 `JSON.parse`。

### Q29：为什么 prompt 的 RPC response 成功了，但后续任务还是失败

RPC response 的 `success: true` 只表示命令已被接受或排队，不代表 Agent 回合执行成功。客户端应继续消费 `message_end`、`agent_end` 以及错误事件。

### Q30：实验性 Unix socket 客户端连不上

确认客户端使用 `@earendil-works/pi-client` 的 `new Client({ serverId, transportFactory })`（配合 `@earendil-works/pi-client/unix` 的 `createUnixTransportFactory({ path })`），服务端由宿主应用通过 `@earendil-works/pi-server/unix` 的 `createUnixServer(host, { path, serverId })` 启动，且两端 `serverId` 一致。`pi --mode rpc` 不监听 Unix socket。

## C.9 报告问题

提交高质量 issue 建议包含：

- 最小复现命令或代码；
- 完整错误信息与脱敏后的 stderr；
- `pi --version`、OS、Node/Bun 版本与终端类型；
- 相关 settings、active tools 与加载的扩展列表；
- 最小 session 或 JSONL 事件片段；
- 预期行为与实际行为。

安全漏洞请按仓库 `SECURITY.md` 私下报告，不要在公开 issue 中附带凭据或敏感会话内容。

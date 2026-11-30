# 第 3 章 快速上手：对话、工具与会话

> 本章只描述当前 CLI 的真实行为。完成后，读者应能启动 Pi、配置模型、观察工具调用，并区分 Print、JSON 与 RPC。

## 3.1 启动与认证

从源码启动：

```bash
./pi-test.sh
```

全局安装的用户则运行：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi
```

Pi 不使用操作系统 Keychain。凭据来源包括环境变量和 `~/.pi/agent/auth.json`。订阅型 Provider 或希望保存 API key 时，在交互界面执行：

```text
/login
```

也可以在启动前设置环境变量：

```bash
export ANTHROPIC_API_KEY='...'
pi
```

`auth.json` 由 coding-agent 管理，并以受限文件权限写入。认证解析和 Provider 自身的 OAuth/API-key 逻辑将在第 4、9 章拆解。

## 3.2 第一次请求

进入一个 Git 仓库后输入：

```text
概括这个仓库的用途，并告诉我应该运行哪些检查。只读取文件，不要修改。
```

默认暴露给模型的内置工具只有四个：

| 工具 | 用途 |
|---|---|
| `read` | 读取文本或图像文件 |
| `bash` | 执行 Shell 命令 |
| `edit` | 基于匹配内容修改文件 |
| `write` | 创建或覆盖文件 |

`grep`、`find`、`ls` 也是内置工具，但不属于默认四件套；可通过 `--tools` 或设置启用。

> 安全提示：Pi 默认没有权限弹窗。模型能直接调用已暴露的 `bash`、`edit` 和 `write`。若只做审阅，应从注册表层面收窄工具：

```bash
pi --tools read,grep,find,ls -p '审阅 src，指出问题，不要修改'
```

## 3.3 项目指令与信任

在仓库根创建 `AGENTS.md`：

```markdown
# Project Instructions

- 修改代码后运行 `npm run check`。
- 不运行生产迁移。
- 不提交代码，除非用户明确要求。
```

Pi 在启动时加载全局 `~/.pi/agent/AGENTS.md`，并沿目录层级从候选文件名中按顺序查找上下文文件：`AGENTS.override.md`、`AGENTS.md`、`AGENTS.MD`、`CLAUDE.md`、`CLAUDE.MD`（每个目录取最先命中的一个）。修改后执行 `/reload` 或重启。

项目信任与上下文文件是两个不同概念：Pi 可以在尚未信任项目时读取 context files；信任主要控制项目 `.pi/settings.json`、项目扩展、Skills、Prompts、Themes 和项目包。context file 仍可能包含提示注入，因此“能读取”不等于“安全可信”，详见第 13 章。

## 3.4 常用交互命令

输入 `/` 打开补全。内置命令由 `packages/coding-agent/src/core/slash-commands.ts` 统一声明，常用命令包括：

| 命令 | 作用 |
|---|---|
| `/login`、`/logout` | 管理 Provider 凭据 |
| `/model` | 选择模型（支持直接传 `<provider/model>`） |
| `/thinking` | 设置思考等级（`<level>`，如 `off`、`low`、`medium`、`high`） |
| `/scoped-models` | 配置按 `Ctrl+P` 循环切换时包含的模型集合 |
| `/settings` | 打开设置菜单（主题、消息投递方式等） |
| `/trust` | 保存当前项目的信任决定，供后续会话复用 |
| `/session`、`/name` | 查看当前会话统计，或为会话设置易读名称 |
| `/resume`、`/new` | 恢复已有会话或新建会话 |
| `/tree` | 在同一 JSONL 会话树中导航和切换分支 |
| `/fork`、`/clone` | 从历史用户消息分叉或从当前位置复制新会话文件 |
| `/compact` | 手动压缩上下文 |
| `/export`、`/import` | 导出会话（HTML 或 JSONL），或从 JSONL 文件导入并恢复 |
| `/share`、`/copy` | 将会话分享为私密 GitHub Gist，或复制最后一条助手消息到剪贴板 |
| `/reload` | 重载快捷键、扩展、Skills、Prompts、主题与 context files |
| `/hotkeys`、`/changelog` | 查看全部快捷键或版本变更记录 |
| `/quit` | 退出 Pi |

扩展、Prompt Template 和 Skill 也会向 `/` 补全列表注册自己的命令。

## 3.5 Shell 旁路：`!` 与 `!!`

交互编辑器中：

```text
!git status
```

命令在本地执行，结果写入会话并进入后续模型上下文。

```text
!!open .
```

双叹号同样执行命令，但将消息标为 `excludeFromContext`，模型不会看到输出。它仍可能出现在会话记录和 UI 中，因此不是秘密存储机制。

## 3.6 扩展包管理命令

当需要安装社区或团队发布的扩展、Skill、Prompt Template 或 Theme 包时，可以直接使用内置的包管理子命令（实现在 `packages/coding-agent/src/package-manager-cli.ts`）：

```bash
pi install <source>       # 安装 npm 包、Git 仓库或本地目录（加 -l 仅安装到当前项目）
pi list                   # 查看已安装的全局与项目级包
pi update [source]        # 更新全部或指定包
pi remove <source>        # 卸载已安装的包
```

安装完成后，在交互模式执行 `/reload` 或重新启动即可生效。

## 3.7 会话实际保存在哪里

coding-agent 将会话自动保存为 JSONL：

```text
~/.pi/agent/sessions/--<encoded-cwd>--/<timestamp>_<uuid>.jsonl
```

常用恢复方式：

```bash
pi -c                  # 继续当前项目最近会话
pi -r                  # 打开会话选择器
pi --no-session        # 不写会话文件
pi --session <path|id> # 打开指定文件或 ID
```

SQLite 并不是当前 CLI 的默认存储。仓库中的 SQLite 包服务于新的 AgentHarness session abstraction，第 9 章会解释两套系统为何同时存在。

## 3.8 三种非交互接口

### Print：只要最终文本

```bash
pi -p '概括 README.md'
cat README.md | pi -p '用三点概括'
```

### JSON：观察事件流

```bash
pi --mode json '列出顶层目录' | jq -c 'select(.type == "message_end")'
```

stdout 每行一个 JSON 对象，包括 session header、Agent 事件和最终消息。

### RPC：控制一个长驻子进程

```bash
pi --mode rpc --no-session
```

向 stdin 每行发送一个 JSON command，stdout 返回 response 和异步事件。例如发送一条 `prompt` 指令：

```json
{"id":"req-1","type":"prompt","message":"Hello"}
```

stdout 会先确认收到指令（`response`），随后流式推送事件，直到本次运行结束（以下为典型输出节选）：

```json
{"id":"req-1","type":"response","command":"prompt","success":true}
{"type":"agent_start"}
{"type":"turn_start"}
{"type":"message_start","message":{"role":"user","content":"Hello","timestamp":1760000000000}}
{"type":"message_end","message":{"role":"user","content":"Hello","timestamp":1760000000000}}
{"type":"message_start","message":{"role":"assistant","content":[],"stopReason":"stop","timestamp":1760000000100}}
{"type":"message_update","assistantMessageEvent":{"type":"text_delta","contentIndex":0,"delta":"Hi!"}}
{"type":"message_end","message":{"role":"assistant","content":[{"type":"text","text":"Hi!"}],"stopReason":"stop","timestamp":1760000000250}}
{"type":"turn_end","toolResults":[]}
{"type":"agent_end"}
```

可以看到，请求与响应通过 `id` 对应，模型输出的每个增量片段和状态切换都会作为独立一行 JSON 事件推送出来，外部程序只需按行读取并解析 `type` 字段即可驱动自己的界面或日志系统。

该协议使用 LF 分隔的 JSONL，不是 CBOR，也不监听 Unix socket。需要 CBOR 远程会话时，应使用实验性的 `pi-client` / `pi-server` 栈，见第 16 章。

## 3.9 本章小结

- 认证通过环境变量或 `~/.pi/agent/auth.json`，不是系统 Keychain。
- 默认工具是 `read`、`bash`、`edit`、`write`，而且默认没有权限确认。
- coding-agent 会话是 JSONL 树。
- Print 返回最终文本，JSON 输出事件，RPC 是 stdin/stdout JSONL 双工协议。
- 先掌握这些产品事实，再进入底层源码，后续概念才不会错位。

## 3.10 本章小结与阅读打卡

**本章要点**
- Pi 通过环境变量或 `~/.pi/agent/auth.json` 管理凭据，默认暴露 `read`、`bash`、`edit`、`write` 四个工具且无内置权限弹窗。
- 交互模式提供 `/model`、`/tree`、`/compact` 等内置命令，以及 `!`（入上下文）和 `!!`（不入上下文）两类本地 Shell 旁路。
- 默认会话以 JSONL 树存放在 `~/.pi/agent/sessions/`；非交互场景按需求选择 Print（纯文本）、JSON（单向事件流）或 RPC（双向 JSONL）。

**源码阅读打卡**
- `packages/coding-agent/src/core/slash-commands.ts`：查看全部内置 Slash 命令的声明清单与说明。
- `packages/coding-agent/src/package-manager-cli.ts`：了解 `pi install/remove/update/list` 包管理子命令的入口逻辑。

**下一章预告**：下一章《第 4 章 pi-ai：统一多 Provider 的 LLM 抽象》将进入最底层的模型调用层，拆解 Pi 如何把各家差异巨大的 LLM 协议统一成一套流式接口。

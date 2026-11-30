# 第 18 章 无代码定制：Context、模板、Skill、Theme 与 Package

> “Slash command”不是一种独立文件格式。无代码自定义命令来自 Prompt Template 或 Skill；需要执行代码逻辑时才使用 Extension。

## 18.1 先做选择

| 需求 | 使用 |
|---|---|
| 给整个仓库持续生效的规则 | `AGENTS.md` |
| 把一段 prompt 变成 `/review` | Prompt Template |
| 按需加载流程、脚本和参考资料 | Skill |
| 改 TUI 颜色或快捷键 | Theme / `keybindings.json` |
| 打包并分享以上资源（含 Extension） | Pi Package |
| 需要状态、工具、事件、UI 或网络调用 | Extension |

这条渐进路径能降低维护成本：静态文本和配置可以解决的问题，不需要引入具有当前用户权限的 TypeScript 模块。

## 18.2 Prompt Template

放置位置：

- 全局：`~/.pi/agent/prompts/*.md`；
- 已信任项目：`.pi/prompts/*.md`；
- 已安装的 Pi Package、settings 配置以及 CLI `--prompt-template <path>`。

例如新建 `.pi/prompts/review.md`：

```md
---
description: Review one package
argument-hint: "<package> [focus]"
---

Review package `$1`.
Focus on ${2:-correctness, tests, and public API compatibility}.
Additional context: ${@:3}
```

在编辑器中输入：

```text
/review packages/agent "concurrency and error handling"
```

展开后的内容为：

```text
Review package `packages/agent`.
Focus on concurrency and error handling.
Additional context: 
```

如果不传第 2 个参数（`/review packages/agent`），`${2:-...}` 会回退到默认值 `correctness, tests, and public API compatibility`。

`prompt-templates.ts` 支持的全部占位符语法如下：

| 占位符 | 含义 |
|---|---|
| `$1`、`$2`、... | 第 N 个位置参数（按引号和空白分词） |
| `$@`、`$ARGUMENTS` | 全部参数拼成的字符串 |
| `${N:-default}` | 第 N 个位置参数为空或缺失时使用 `default` |
| `${@:-default}`、`${ARGUMENTS:-default}` | 全部参数为空时使用 `default` |
| `${@:N}` | 从第 N 个参数起到末尾的切片 |
| `${@:N:L}` | 从第 N 个参数起取 L 个参数的切片 |

注意：切片和默认值是两套独立语法，`${@:2:-default}` 不受支持；需要默认值时使用 `${2:-default}` 或 `${@:-default}`。参数值和默认值本身不会再做二次占位符替换。

扫描 `prompts/` 目录时默认不递归；子目录中的模板需要通过 settings 或 package manifest 显式加入。模板只做静态文本展开，不保存状态，也不能拦截工具调用。

动手验证：

```bash
# 临时加载单个模板文件测试展开效果
pi --prompt-template .pi/prompts/review.md
# 在交互界面输入 /review packages/agent 观察补全提示与展开内容
```

## 18.3 Skill

Skill 适合多步、可复用、需要附带脚本或参考文档的流程：

```text
release-audit/
├── SKILL.md
├── references/checklist.md
└── scripts/verify.mjs
```

`SKILL.md` 示例：

```md
---
name: release-audit
description: Audit a release candidate. Use before versioning or publishing.
disable-model-invocation: false
---

# Release audit

1. Read `references/checklist.md`.
2. Inspect the working tree and changelog.
3. Run `scripts/verify.mjs` only after reviewing it.
4. Report blockers; do not publish automatically.
```

`disable-model-invocation: true` 会把 Skill 从系统提示的可用列表中隐藏，只允许用户通过 `/skill:release-audit` 手动展开。它适合昂贵、有副作用或只应显式触发的流程。

Skill 参数不做 Prompt Template 的 `$1` 占位符替换；`/skill:name args` 会把参数作为额外用户内容附在 Skill 指令之后。

## 18.4 Theme 与 Keybindings

### Theme

Theme 是 JSON 配置文件，位于 `~/.pi/agent/themes/*.json`（全局）或 `.pi/themes/*.json`（已信任项目）。启动时可以直接通过 CLI 切换内置主题或自定义主题：

```bash
pi --use-theme light
pi --use-theme dark
pi --use-theme team-dark
```

`theme-schema.json` 要求一个合法的自定义主题必须声明全部 51 个必填颜色 token（包含 `accent`、`border`、`text`、`toolPendingBg`、`syntaxKeyword`、`thinkingOff` 等；`scrollbarTrack`/`scrollbarThumb`/`searchMatchBg`/`searchMatchText`/`thinkingMax` 为可选，缺省时有回退值）。

新手制作自定义主题时，不要从空白 JSON 手写全部 51 个字段，直接复制内置主题作为起点：

```bash
mkdir -p ~/.pi/agent/themes
# 从已安装的 coding-agent 包目录复制内置 dark.json 或 light.json
cp "$(node -e 'console.log(require.resolve("@earendil-works/pi-coding-agent/package.json").replace(/package\.json$/, "dist/modes/interactive/theme/dark.json"))')" \
  ~/.pi/agent/themes/team-dark.json
```

打开 `~/.pi/agent/themes/team-dark.json`，把 `"name"` 改为 `"team-dark"`（名称不能包含 `/`），然后在 `vars` 中定义复用色板并在 `colors` 中引用：

```json
{
  "$schema": "https://raw.githubusercontent.com/earendil-works/pi/main/packages/coding-agent/src/modes/interactive/theme/theme-schema.json",
  "name": "team-dark",
  "vars": { "brand": "#4f8cff", "quiet": 242 },
  "colors": {
    "accent": "brand",
    "border": "brand",
    "borderAccent": "#7aa7ff",
    "borderMuted": "quiet"
    // ... 其余 47 个必填颜色 token（从 dark.json 保留）
  }
}
```

活动自定义主题支持热重载：保存 JSON 后，正在运行的 TUI 会立即刷新配色，不需要重启。

主题只控制显示，不应依赖颜色传递关键业务状态（例如“红色一定代表命令失败”）；终端色彩能力和用户选择的主题都会改变视觉呈现。

### Keybindings

交互模式下的快捷键配置保存在 `~/.pi/agent/keybindings.json`。可以在其中覆盖默认编辑器和应用快捷键（例如切换模型、展开工具输出、中断流式输出），修改后执行 `/reload` 或重启即可生效。

## 18.5 Context files

适合放进 `AGENTS.md` 的内容：

- 仓库真实的 build / check / test 命令；
- 允许修改的目录和生成文件规则；
- 代码风格、依赖策略和提交规则；
- 可验证的架构边界。

不适合放进 `AGENTS.md` 的内容：当前任务进度、容易过期的版本号、完整 API 手册、凭据，以及能从代码直接读出的大段细节。

Context files 会在每次会话进入系统提示，写作应简短、可执行、无内部矛盾。

## 18.6 Pi Packages 与包管理 CLI

当团队需要把 Prompt Template、Skill、Theme 和 Extension 一起打包复用时，使用 **Pi Package**。

### 安装、更新与管理命令

Pi 内置包管理子命令，支持 npm、git 和本地路径三种来源：

```bash
# 从 npm 安装（带版本号时会被锁定，pi update --extensions 不会自动升级）
pi install npm:@foo/bar@1.0.0

# 从 git 安装（支持 git: 简写或完整 https:// / ssh:// URL，可锁定 tag 或 commit）
pi install git:github.com/user/repo@v1
pi install https://github.com/user/repo

# 从本地路径安装（直接引用磁盘路径，不复制文件）
pi install ./relative/path/to/package

# 加上 -l / --local 写入项目级 .pi/settings.json（默认写入全局 ~/.pi/agent/settings.json）
pi install -l npm:@foo/bar

# 查看、移除与更新
pi list                              # 列出全局与项目已安装的 package
pi remove npm:@foo/bar               # 移除 package（alias: pi uninstall）；项目级加 -l
pi update                            # 默认仅更新 pi CLI 本体
pi update --extensions               # 更新已安装的未锁定 package，并校准锁定的 git ref
pi update --all                      # 同时更新 pi 本体和所有 package
pi update --models                   # 仅刷新模型目录缓存
pi update npm:@foo/bar               # 仅更新指定 package
```

`pi config` 会打开交互式资源开关界面，用来逐项启用或禁用已安装 package 与本地目录中的 Extension、Skill、Prompt 和 Theme（按 `Tab` 在全局与项目覆盖之间切换，或直接用 `pi config -l` 打开项目覆盖）。

如果只想临时试用某个远程包而不写入 settings，直接用 `-e`：

```bash
pi -e npm:@foo/bar
pi -e git:github.com/user/repo
```

临时包会安装到临时目录，仅在本次运行生效。

### 创建 Pi Package（`package.json` manifest）

一个 Pi Package 就是一个标准的 npm 包。可以在 `package.json` 的 `"pi"` 字段中声明资源路径（支持 glob 和 `!` 排除规则），并加上 `"pi-package"` 关键词：

```json
{
  "name": "team-pi-kit",
  "version": "1.0.0",
  "keywords": ["pi-package"],
  "pi": {
    "extensions": ["./extensions"],
    "skills": ["./skills"],
    "prompts": ["./prompts"],
    "themes": ["./themes"]
  }
}
```

如果不写 `"pi"` 字段，Pi 也会按约定目录自动发现根目录下的 `extensions/`、`skills/`、`prompts/`、`themes/`。如果扩展引用了 `@earendil-works/pi-ai`、`@earendil-works/pi-coding-agent`、`@earendil-works/pi-tui`、`typebox` 等 Pi 内置核心包，应把它们放在 `peerDependencies`（版本 `"*"`）中，避免重复打包。

## 18.7 加载与冲突

全局、项目、package、settings 和 CLI 来源会共同参与资源发现。冲突时以启动时的 diagnostics 提示为准（可用 `pi --verbose` 查看详细加载日志）。

项目下的 Prompt、Skill、Theme、Extension 和 system prompt 文件受 project trust 保护；普通 context files（如 `AGENTS.md`）不受 project trust 保护。在运行中修改资源后，执行 `/reload` 可重新发现并加载资源。

## 18.8 一个团队组合

```text
repo/
├── AGENTS.md                         # 稳定工程规则
└── .pi/
    ├── prompts/review.md             # 一次性 review prompt
    ├── skills/release-audit/SKILL.md # 按需流程
    └── themes/team-dark.json         # 显示主题
```

把策略分到正确层次后，每个文件都可独立审查。下一章在需要执行代码和订阅生命周期时引入 Extension。

## 18.9 本章小结与阅读打卡

**本章要点**
- **按需分层选工具**：常驻规则写进 `AGENTS.md`，一次性快捷提示用 Prompt Template（支持 `$1`、`${N:-default}`、`${@:N:L}` 展开），带脚本与参考资料的多步流程用 Skill，视觉与快捷键用 Theme / `keybindings.json`。
- **用 Pi Package 打包分发**：通过 `pi install`（支持 npm / git / 本地路径）、`pi update --extensions` 与 `pi config` 管理团队资源包，在 `package.json` 的 `"pi"` 字段声明目录并把核心包列为 `peerDependencies`。
- **区分信任门与热重载**：项目级 Prompt、Skill、Theme 与 Extension 受 project trust 保护，而 `AGENTS.md` 不受其限制；Theme 保存即热刷新，其余资源通过 `/reload` 重新发现。

**源码阅读打卡**
- `packages/coding-agent/src/core/prompt-templates.ts`：快速浏览位置参数分词、切片与默认值展开的实现细节。
- `packages/coding-agent/src/core/package-manager.ts`：了解 npm / git / 本地路径包的安装、锁定与资源清单解析流程。

**下一章预告**
当静态文本和配置无法满足需求——例如需要注册新工具、拦截危险命令、保存分支状态或弹出交互对话框时，就需要编写代码扩展。**第 19 章（Extension 开发：从工厂函数到工具拦截）**将系统讲解 `ExtensionAPI`、`ExtensionUIContext`、类型守卫、分支状态持久化与离线测试方法。

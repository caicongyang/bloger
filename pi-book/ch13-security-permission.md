# 第 13 章 安全与权限：信任门、工具能力和操作系统边界

本章的中心结论是：**Pi 没有内置的文件系统或命令权限沙箱。Pi 进程以启动它的操作系统用户身份运行。**项目 trust 决定哪些项目资源可以进入 Pi；工具列表决定模型可调用哪些工具；Extension hook 可以增加应用层策略。这些机制都不会改变进程的 OS 权限，也不能把不可信仓库变成隔离环境。

读本章时先区分三个常被混为一谈的“权限”问题：

1. **加载权限**：某个项目的设置、Extension、Skill 等是否能被 Pi 加载？这是 project trust 管的范围。
2. **工具调用策略**：某个模型工具调用能否继续执行？可由 `tool_call` Extension hook 决定，但默认没有通用审批门。
3. **操作系统访问控制**：Pi 进程能读写哪些文件、启动哪些进程、访问哪些网络和凭据？由启动 Pi 的用户、OS 策略及外部容器/沙箱决定。

前两层是 Pi 的应用逻辑，只有第三层才是主机资源边界。

## 13.1 Pi 能力的真实边界

| 机制 | 实际作用 | 不提供的保证 |
|---|---|---|
| OS 用户与文件权限 | 决定 Pi 进程可访问的主机资源 | 不会把用户自己可读的私钥对 Pi 隐藏 |
| Project trust | 控制项目配置及项目资源是否加载 | 不限制 trust 后的工具行为，也不限制核心工具读写 cwd |
| 工具 allowlist / denylist | 控制提供给 Agent 的工具定义 | 不是系统调用过滤器；剩余工具可能具有相近能力 |
| `tool_call` hook | 在工具执行前检查、修改或阻断调用 | 只覆盖经过 Agent 工具管线的调用；同权限 Extension 可绕过它 |
| `tool_result` hook | 修改交给模型的工具结果 | 不能撤销已经发生的文件、进程、网络副作用 |
| context 标记 | 让模型知道文本来自何处 | 不能可靠抵御 prompt injection |
| 容器、VM、微 VM、OS 沙箱 | 在 OS 层限制资源访问 | 错误挂载、过宽网络和暴露凭据仍会扩大边界 |

因此，“模型只拿到了 `read` 工具”不等于进程只读；“项目未信任”也不等于 Pi 不会读项目文件；“扩展弹了确认框”不等于内核会阻止绕过扩展的访问。

## 13.2 Project trust：加载项目资源之前的门

Project trust 是**资源加载决策**，不是逐次文件操作审批。源码中的 `hasTrustRequiringProjectResources()` 会检查当前工作目录的 `.pi` 下是否存在以下项目配置或资源：

- `.pi/settings.json`
- `.pi/extensions`、`.pi/skills`、`.pi/prompts`、`.pi/themes`
- `.pi/SYSTEM.md`、`.pi/APPEND_SYSTEM.md`
- 当前目录或祖先目录下的项目 `.agents/skills`（用户目录的 `~/.agents/skills` 不算项目资源）

单独存在一个空 `.pi` 目录不会触发 trust 决策。路径会规范化为 canonical path 后存储和比较。

受 trust 控制的资源包括项目设置、项目 Extension、Skill、prompt template、theme、system prompt，以及项目设置声明而需要安装的 package。它们会影响 Pi 的行为，其中 Extension 是可执行 TypeScript 代码。因此首次处理含这些资源的项目时，交互模式默认询问是否信任是一个**加载前的代码与配置门**。

### 决策来源和优先级

当没有本次运行的显式覆盖时，流程可以概括为：

```mermaid
flowchart TD
  A[发现受 trust 保护的项目资源] --> B{CLI --approve / --no-approve?}
  B -- 有 --> C[使用本次运行覆盖]
  B -- 无 --> D[加载可参与决策的全局与 CLI Extension]
  D --> E{project_trust handler 给 yes/no?}
  E -- 是 --> F[采用 handler 决定]
  E -- 否 --> G{当前目录或祖先有已保存决定?}
  G -- 有 --> H[采用最近路径决定]
  G -- 无 --> I{defaultProjectTrust}
  I -- always --> J[信任]
  I -- never --> K[不信任]
  I -- ask 且有交互 UI --> L[显示选择界面]
  I -- ask 且无 UI --> K
```

持久化决定位于 `~/.pi/agent/trust.json`。查询时，Pi 往父目录逐层查找，最近的显式决定优先；找不到才使用全局设置 `defaultProjectTrust`（默认 `ask`）。`/trust` 可保存当前目录或直接父目录决定，但只更新 trust 文件；当前会话不会因此立即重新加载资源，需重启后生效。

交互选择包括信任当前项目、信任父目录、仅本次会话信任，以及对应的不信任选项。CLI 的 `--approve`/`-a` 和 `--no-approve`/`-na` 覆盖本次命令的项目 trust，不等于授予或撤销 OS 权限。

非交互模式（`-p`、JSON、RPC）不会弹出 project trust 对话框。此时无已保存决定时，`defaultProjectTrust: "ask"` 和 `"never"` 会跳过受保护资源；`"always"` 会加载。自动化任务若想明确结果，应使用本次运行覆盖，或在受控环境中设置全局策略，不要假设无 UI 时会暂停等待批准。

### 启动时的两阶段加载

这道门的顺序很关键。`DefaultResourceLoader.reload()`（`packages/coding-agent/src/core/resource-loader.ts`）通过**两阶段加载**保证不可信的项目扩展绝不会在信任决策之前运行：

```mermaid
sequenceDiagram
  participant L as DefaultResourceLoader
  participant S as SettingsManager
  participant G as 全局 / CLI Extension
  participant U as 信任决策器 (trust.json / UI)
  participant P as 项目 Extension / 资源

  Note over L,S: 阶段 1：引导阶段（强制 projectTrusted = false）
  L->>S: setProjectTrusted(false) & reload()
  L->>G: 仅加载全局与 CLI (-e) Extension
  L->>U: 触发 resolveProjectTrust（先派发 project_trust 事件给全局/CLI 扩展）
  G-->>U: 返回 yes / no / undecided
  alt 扩展未决 (undecided)
    U->>U: 查 trust.json -> defaultProjectTrust -> 交互 UI 询问
  end
  U-->>L: 返回最终 projectTrusted (true / false)

  Note over L,P: 阶段 2：正式加载阶段
  L->>S: setProjectTrusted(projectTrusted) & reload()
  alt projectTrusted === true
    L->>P: 复用已加载的全局扩展，补载项目 Extension / Skill / Prompt / Theme / SYSTEM.md
  else projectTrusted === false
    L->>L: 跳过所有受保护的项目资源，仅保留全局与 CLI 资源
  end
```

四步顺序一目了然：
1. 先把 `SettingsManager` 置为 `projectTrusted: false`，屏蔽 `.pi/settings.json` 与所有项目级扩展/包；
2. 仅加载用户主动配置或传入的全局扩展、CLI `-e` 扩展及内联工厂扩展；
3. 向这些已加载的扩展派发 `project_trust` 事件（返回 `yes`/`no` 立即生效，可选 `remember: true` 持久化；返回 `undecided` 则回退到 `trust.json`、全局默认值与交互 UI）；
4. 拿到最终布尔结果后，再以该状态重载配置并解析完整资源集（阶段 1 已加载的全局扩展会直接复用，不会重复执行）。

项目 Extension 永远不会先执行、再弹窗问用户是否信任它。

### Trust 没有保护的输入

`AGENTS.override.md`、`AGENTS.md`、`AGENTS.MD`、`CLAUDE.md`、`CLAUDE.MD` 等 context 文件会从全局配置目录以及当前目录的祖先路径发现并加载，除非使用 `--no-context-files`。它们不属于上述 project trust gate。也就是说，项目未信任时，项目指令文本仍可能进入模型上下文。

这是两件不同的事：trust 决定 Pi 是否执行或采用项目资源；context 文件是输入文本。边界标记可以提示模型把文本当作项目内容，但模型仍可能受恶意指令影响。README、源码注释、测试输出、网页和工具结果也都可能包含 prompt injection。不要把“不信任项目”解读成“Pi 和模型没有读取项目内容”。

## 13.3 默认工具：没有通用的逐操作审批

默认内置工具集包含读取、搜索、列目录、编辑、写文件和 shell 命令等能力。模型发起的调用大致经过以下路径：

```mermaid
sequenceDiagram
  participant M as 模型
  participant A as Agent Loop
  participant H as tool_call 扩展钩子
  participant T as 工具实现
  participant O as 操作系统
  M->>A: 工具名与参数
  A->>A: 校验工具参数 schema
  A->>H: beforeToolCall（若注册钩子）
  alt 钩子阻断
    H-->>A: block 与原因
    A-->>M: 工具调用失败/被阻断
  else 未阻断
    H-->>A: 继续（可带修改后的参数）
    A->>T: 执行工具
    T->>O: 文件、进程或其他 OS 操作
    O-->>T: 结果
    T-->>A: 工具结果
    A->>H: tool_result（若注册钩子）
    A-->>M: 结果内容
  end
```

默认情况下没有通用权限弹窗来逐次批准 `read`、`write`、`edit` 或 `bash`。Interactive、print、JSON、RPC 是不同交互/传输模式，不会自动变成安全审批层。每次实际操作最终仍由工具实现调用操作系统，并继承 Pi 进程的权限。

参数 schema 的作用是约束调用形状。例如，`bash` 工具要求命令字段，`write` 要求路径和内容；schema 不会判定“这个路径是否获准写”“这个命令是否安全”。合法参数可能仍然造成危险副作用。

## 13.4 Extension hook：可以建立策略，但策略在进程内

`tool_call` hook 在工具执行前触发，可按工具名和输入做确认、审计、参数改写或阻断。示例位于 `packages/coding-agent/examples/extensions/permission-gate.ts`：它对若干危险 shell 字符串模式请求 UI 确认，无 UI 时默认阻断匹配项。这是展示扩展机制的例子，不是 Pi 默认启用的权限系统。

### 一个最小的危险命令确认扩展示例

下面的扩展检查模型准备交给 `bash` 工具的命令。如果命中规则，交互模式会显示确认框；用户拒绝时，hook 返回 `block`，Agent 不会执行这次工具调用。非交互模式没有 UI，因此对命中的命令直接阻断：

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  const dangerousPatterns = [
    /\brm\s+(-rf?|--recursive)/i,
    /\bsudo\b/i,
    /\b(chmod|chown)\b.*777/i,
  ];

  pi.on("tool_call", async (event, ctx) => {
    if (event.toolName !== "bash") return undefined;

    const command = String(event.input.command ?? "");
    if (!dangerousPatterns.some((pattern) => pattern.test(command))) {
      return undefined;
    }

    if (!ctx.hasUI) {
      return {
        block: true,
        reason: "Dangerous command blocked (no UI for confirmation)",
      };
    }

    const choice = await ctx.ui.select(
      `Potentially dangerous command:\n\n  ${command}\n\nAllow?`,
      ["Yes", "No"],
    );

    if (choice !== "Yes") {
      return { block: true, reason: "Blocked by user" };
    }

    return undefined;
  });
}
```

可将文件保存为 `~/.pi/agent/extensions/permission-gate.ts`，或在启动时通过 `pi --extension ./permission-gate.ts` 加载。之后，模型调用 `bash` 且命令命中规则时，Pi 会先执行 hook；只有用户选择“Yes”才继续执行。拒绝或无 UI 时，Agent 收到阻断原因，命令不会交给 shell。

这个例子只检查几种字符串写法，并不是真正的命令安全分析。例如，脚本、变量展开、命令组合或其他工具可能实现相同效果。因此它适合作为交互确认示范，不能替代 OS 沙箱；实际代码也可见 `packages/coding-agent/examples/extensions/permission-gate.ts`。

hook 设计有几个容易漏掉的细节：

- 可返回 `{ block: true, reason }` 阻断调用；
- 可原地修改 `event.input`，后面的 handler 会看到修改；
- 修改后的输入不会再次自动执行 schema 校验，扩展必须保证改写值仍合法；
- 按扩展顺序执行，首个阻断结果会结束调用；
- `tool_result` hook 能过滤或改写传给模型的结果，但此时操作已经发生；
- 扩展是同权限的 TypeScript 代码，可以直接使用 Node API 或启动子进程，不必经过内置工具 hook。

因此，基于字符串匹配的 `rm -rf` 检查只能算一层提示或策略。shell 语法、变量、脚本、别名、解释器调用、编码和其他工具都可能形成等价操作。若为组织部署构建审批策略，应定义明确策略、完整覆盖需要控制的入口，并把真正的资源限制放在 OS 沙箱中。

## 13.5 缩小工具集合，不等于缩小 OS 权限

CLI 可用 `--tools` 指定 allowlist、`--exclude-tools` 排除工具，`--no-builtin-tools` 禁用内置工具默认启用，同时保留扩展/自定义工具，`--no-tools` 禁用所有工具默认启用。`--tools` 与 `--exclude-tools` 作用于内置、扩展和自定义工具名；Extension API 也能用 `setActiveTools()` 切换 Agent 当前可见/可调用的工具。工具集合变化会反映在 Agent 的工具定义中，并从下一轮生效。

这些选项适合降低模型误调用的机会、简化工具面或构造工作流。例如只启用 `read,grep,find,ls` 能避免模型直接调用 `write` 和 `bash` 这类同名工具；allowlist 也能筛掉不需要的 Extension/custom tool。但这不限制 Extension 自己的直接副作用；如果仍暴露 `bash`，shell 仍可能写文件、访问网络或启动其他程序。工具集合是应用层能力选择，不是 OS 访问控制列表。

安全评估应看**所有剩余能力的组合**，而非单看一个工具名：是否能读任意路径？是否能执行命令？命令能否联网？Extension 能否任意执行代码？Pi 本身持有哪些凭据？

## 13.6 凭据、会话和本地数据

Pi 的 Provider 凭据通常由环境变量、模型运行时或 `~/.pi/agent/auth.json` 等来源提供。auth 文件创建时使用仅所有者读写的权限模式（`0600`），父目录按 `0700` 创建；这能减少同机其他 OS 用户的访问，但无法隔离以相同用户运行的进程。文件权限也不能保护环境变量免受同权限进程访问。

Session JSONL 记录对话与工具活动，通常保存在 `~/.pi/agent/sessions/` 下按工作目录划分的位置。不要把会话、导出文件、日志或分享链接视为密钥存储。敏感内容一旦进入模型上下文，可能出现在模型回复、工具参数或持久化会话中。

降低影响面的做法包括：

- 只给任务所需的 Provider 凭据，优先用短期、可撤销凭据；
- 不把主机的整个 `~/.pi/agent` 挂进不可信容器；
- 注意环境变量、git 凭据、SSH agent、云凭据和浏览器数据也可能被子进程继承或访问；
- 运行不可信任务时使用单独 OS 用户或一次性环境，并避免复用日常开发身份；
- 检查将被执行的 Extension、Skill、项目脚本及包安装来源。

## 13.7 常被误读的其他边界

### 项目未信任不代表核心工具不可用

Trust gate 跳过的是受保护的项目资源。Pi 仍可加载核心工具、全局资源和 context 文本，并照常在当前工作目录工作。项目代码或文件不会因为未信任而自动变成不可读、只读或不可执行。

### stdout guard 不负责防泄密

Pi 对 stdout 的接管主要是为了保护 TUI 渲染或 JSON/RPC 等协议输出，避免任意日志破坏终端或协议流。它不是密钥扫描器，不阻止工具把秘密写入文件、打印到 stderr 或发送到网络。终端上可读的工具结果也不构成审计证明；检查退出状态、文件差异和外部副作用才有意义。

### Plan mode 或审批示例不是强制沙箱

Plan mode 可以通过工具集收敛、状态切换和扩展 hook 实现工作流级审批。只要底层执行仍在同一 Pi 进程内，它就继承相同 OS 身份；不要把“先计划、后审批”的交互设计当作 OS 权限隔离。

## 13.8 真正限制资源：把 Pi 放进隔离边界

处理不可信仓库、无人值守任务、未知生成代码或高价值凭据时，应把**整个 Pi 进程及其子进程**放进容器、VM、微 VM、远程执行环境或 OS 策略沙箱。只隔离一个工具而让 Extension、shell 或其他执行路径留在主机上，会留下旁路。

```mermaid
flowchart LR
  Host[主机] --> Box[容器 / VM / OS 沙箱]
  Box --> Pi[Pi 与其子进程]
  Box --> WS[仅挂载所需工作区]
  Box --> Cred[最小、短期凭据]
  Box --> Net[按任务允许网络]
  WS --> Review[审查变更后再带回]
```

隔离配置应具体检查：

1. **文件系统**：仅挂载任务所需路径；敏感主机目录不挂载；需要防写时用只读挂载。读写 bind mount 仍允许容器改写主机文件。
2. **网络**：不需要外网时关闭或限制；需要时按目的地址缩小范围。
3. **凭据**：不挂载主机凭据目录和 SSH agent；只注入任务所需且可撤销的凭据。
4. **进程与资源**：限制特权、设备、系统调用、CPU、内存和运行时间；禁用不需要的宿主机 socket。
5. **输出回传**：将产物作为不可信输入审查，确认 diff 和副作用后再复制回可信环境。

容器只是执行边界的载体；挂载、网络和凭据配置才决定边界实际有多大。

## 13.9 按场景选择控制措施

| 场景 | 可用的 Pi 层措施 | 需要的真实隔离 |
|---|---|---|
| 自己维护的可信仓库，交互使用 | 了解工具行为；按需缩小工具集；审查 diff | 通常依赖个人 OS 用户边界 |
| 首次打开的外部仓库 | 不信任项目资源；审查 context 文件和代码；避免盲目执行建议 | 若自动执行命令，使用容器/临时环境 |
| 自动化或无人值守 Agent | 显式设定 project trust；使用 `--tools` 降低误操作机会；日志审计 | 独立低权限身份、隔离文件系统、网络策略、短期凭据 |
| 执行项目 Extension 或 Skill | 审查来源与源码；只加载所需资源 | 不可信代码应在容器/VM/OS 沙箱里运行 |
| 处理生产凭据或客户数据 | 避免把秘密放入 prompt/session；最小化凭据 | 专用环境、访问策略、短期凭据和输出审查 |

## 13.10 威胁建模清单

启动一个任务前，回答这些问题：

1. 仓库、context 文件、网页、测试输出和生成代码里，哪些内容不可信？
2. 目录里有哪些项目 settings、Extension、Skill、prompt template、theme 或 package？trust 决定是什么？
3. Pi 进程以哪个 OS 用户运行？该身份能读取哪些密钥和个人文件？
4. 需要哪些工具？是否存在 shell、任意文件写入、网络或任意代码扩展能力？
5. 工具之外的 Extension 和子进程会继承哪些凭据与访问权？
6. 工作目录是独立副本、只读挂载还是主机读写挂载？错误修改能否恢复？
7. 网络是否必要？可访问的主机和服务能否限制？
8. session、日志和导出会保留哪些敏感数据？谁能读取？
9. 谁负责审查 diff、命令结果和外部副作用？

记住这条边界即可避免大多数误解：**project trust 管“加载什么”，工具策略管“Agent 可请求什么”，操作系统和外部沙箱管“进程实际上能做什么”。**Pi 不把这三者混为一谈，也不宣称内置了 OS 级权限隔离。

## 13.11 本章小结与阅读打卡

**本章要点**
- **三层边界各司其职**：Project trust 控制项目资源是否加载，工具列表与 `tool_call` hook 控制应用层调用策略，只有 OS 用户、容器或 VM 沙箱才构成真正的主机资源隔离边界。
- **两阶段加载守住入口**：`DefaultResourceLoader.reload()` 先在 `projectTrusted: false` 下加载全局与 CLI 扩展并完成信任判定，确认信任后才加载项目资源；但 `AGENTS.md` 等 context 文件不属于 trust gate。
- **按组合能力评估风险**：缩减工具集或用正则拦截 `bash` 只能降低误操作，凭据与不可信仓库必须通过独立环境、最小挂载与短期凭据来收口。

**源码阅读打卡**
- `packages/coding-agent/src/core/resource-loader.ts`：浏览 `DefaultResourceLoader.reload()` 的两阶段信任加载顺序。
- `packages/coding-agent/examples/extensions/permission-gate.ts`：看清 `tool_call` hook 在有 UI 与无 UI 模式下的拦截写法。

**下一章预告**
明确安全边界后，下一步需要掌握 Pi 在运行时究竟暴露了哪些可编程接缝。**第 14 章（扩展事件：观察、拦截与生命周期）**将拆解底层 Agent Loop Hooks 与上层 Extension Events 的真实执行顺序、多 handler 组合规则以及并发队列机制。

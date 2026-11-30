# 第 2 章 环境搭建与工程结构

> 本章目标：得到一个能运行、能检查、能定位源码的本地环境，并理解 monorepo 的构建顺序。

## 2.1 前置条件

根 `package.json` 约束 Node.js `>=22.19.0`。仓库使用 npm workspaces，直接依赖固定精确版本，并通过 `.npmrc` 的最小发布时间策略降低供应链风险。

```bash
node --version
npm --version
git --version
```

建议使用 Node.js 22.19 或更新的 22.x/24.x 版本。还需要至少一种模型凭据；也可以先用 `./pi-test.sh --no-env` 验证启动和本地 UI，再通过 `/login` 配置。

## 2.2 安装依赖

```bash
git clone https://github.com/earendil-works/pi.git
cd pi
npm install --ignore-scripts
```

`--ignore-scripts` 禁止依赖包执行 lifecycle scripts。它是仓库文档中的供应链防护措施，不是用于跳过 Pi 的模型元数据下载；模型元数据刷新发生在 `npm run build` 中。

## 2.3 两种源码运行方式

开发时优先使用：

```bash
./pi-test.sh
```

该脚本用仓库内的 `tsx` 直接运行 `packages/coding-agent/src/experimental/cli.ts`（而不是预先生成的 `dist/bundle/cli.js`）。这个开发入口会先调用 `runExperimentalCommand(args)` 检查是否命中实验性子命令（例如 `client`），未命中再回退到标准入口 `main(args)`。因为直接执行 TypeScript 源码，修改代码后通常无需先执行 build。

要验证发布构建链，再执行：

```bash
npm run build
```

离线或不希望刷新模型目录时：

```bash
npm run build:offline
```

两者区别集中在 `packages/ai`：普通 build 会先运行 `generate-models` 刷新模型数据；offline build 只校验并复用仓库中已有的模型数据。

## 2.4 工程目录

```text
packages/
├── chord/                        # 跨包复用的应用组合框架（plugin / facet / service / delta / context）
├── telemetry/                    # 遥测契约、schema 工具、测试适配器
├── ai/                           # Provider、鉴权、模型目录、流式协议与图像生成
├── agent/                        # Agent Loop 与 durable AgentHarness
├── tui/                          # 终端输入、布局、组件和渲染器
├── coding-agent/                 # CLI、SDK、会话、资源和扩展系统
├── protocol/                     # 实验性远程会话 schema、CBOR、framing
├── client/                       # 实验性远程会话客户端
├── server/                       # 实验性远程会话服务端核心
├── session-backends/
│   └── sqlite-node/              # AgentHarness 的 Node SQLite 后端
└── evals/                        # 私有端到端评测套件（npm run eval）
```

其中两个容易被忽略但很关键的工作区包：

- **`packages/chord`**：零 Pi 内部依赖的基础框架，被 `coding-agent`、`agent`、`protocol`、`client`、`server` 共同引用。它把插件按运行环境拆成可独立加载的 **facet**，通过强类型 **service** 令牌管理依赖，并提供 JSON **delta** 增量同步和类似 Go 的显式 **context** 取消与传值机制。
- **`packages/evals`**：私有评测工作区（`private: true`），基于 `vitest-evals` 对 `coding-agent` 和 `pi-ai` 运行模型行为回归测试，通过根目录的 `npm run eval` 触发。

`packages/coding-agent/src/` 内部目录结构如下：

```text
packages/coding-agent/src/
├── bun/                          # Bun 单文件二进制构建入口与资源适配
├── cli/                          # CLI 参数解析、认证命令、启动前交互
├── client/                       # 远程 Client（@earendil-works/pi-client）的再导出入口
├── core/                         # Session、资源加载、模型、设置、工具与 Extension
├── experimental/                 # 实验性 CLI 入口（pi-test.sh 使用）与插件实验代码
├── extensions/                   # coding-agent 内置/辅助扩展入口
├── modes/                        # interactive、print、json/rpc 相关实现
├── utils/                        # 文件、图片缩放、进程、平台兼容等通用工具
├── cli.ts                        # 标准发布版可执行入口
├── config.ts                     # 应用名、配置目录与路径解析
├── index.ts                      # SDK 公开导出入口
├── main.ts                       # CLI 主装配入口
├── migrations.ts                 # 配置与本地目录迁移逻辑
├── package-manager-cli.ts        # pi install / remove / update / list 包管理子命令
└── rpc-entry.ts                  # 独立 RPC 打包入口
```

## 2.5 构建 DAG 与真实依赖

根 `package.json` 的 `build` 脚本按显式顺序逐包构建，没有引入 Turbo 或 Nx。

下图箭头表示“调用方依赖被指向的包”（实线为运行时 `dependencies`，虚线为 `devDependencies`）：

```mermaid
flowchart TD
  Chord["chord"]
  Tel["telemetry"]
  TUI["tui"]
  AI["ai"] --> Tel
  Agent["agent"] --> AI
  Agent --> Tel
  Agent --> Chord
  SQLite["session-backends/sqlite-node"] --> Agent
  SQLite --> AI
  Proto["protocol"] --> Chord
  Client["client"] --> Proto
  Client --> Chord
  Server["server"] --> Agent
  Server --> Proto
  Server --> Chord
  Coding["coding-agent"] --> TUI
  Coding --> Agent
  Coding --> AI
  Coding --> Chord
  Coding -. "devDep" .-> Client
  Coding -. "devDep" .-> Proto
  Coding -. "devDep" .-> Server
  Evals["evals"] -. "devDep" .-> Coding
  Evals -. "devDep" .-> AI
```

显式脚本的优点是顺序直观，排查失败位置很快；判断包与包之间的真实依赖边界时，应始终以各包 `package.json` 的 `dependencies` 与 `devDependencies` 为准。

## 2.6 检查、脚本与测试边界

```bash
npm run check
./test.sh
```

根目录中几个高频脚本的职责：

| 脚本 | 作用 |
|---|---|
| `npm run check` | 串行执行代码检查流水线（格式化与 lint、依赖锁定、运行时依赖边界、相对导入、入口图、shrinkwrap、`tsgo --noEmit` 类型检查、浏览器 smoke test）；不运行单元测试 |
| `npm run generate:models` | 重新生成 `packages/ai` 的文本模型与图像模型静态目录 |
| `npm run check:runtime-deps` | 校验各包运行时代码没有误引用未声明在 `dependencies` 中的包 |
| `npm run check:entry-graphs` | 校验公开入口的模块依赖图，防止服务端/实验代码意外泄漏进发布主路径 |
| `npm run eval` | 运行 `packages/evals` 中的端到端评测用例 |
| `./test.sh` | 仓库规定的非 e2e 测试入口；直接在根目录跑完整 Vitest 会因环境变量中的 Provider 凭据激活 e2e 路径 |

修改某个具体测试文件时，直接进入对应包目录运行单文件测试即可，例如在包根目录执行 `vitest --run test/specific.test.ts`（`packages/tui` 使用 `node --test test/specific.test.ts`）。

## 2.7 有效的源码阅读顺序

不要从 `main.ts` 的第一行硬读到底。更高效的顺序是：

1. 读目标包的 `README.md`，先知道公开契约。
2. 看 `package.json#exports` 和 `src/index.ts`，确定哪些是公开 API。
3. 从一个最小示例进入实现。
4. 用测试确认边界条件。
5. 最后再读产品层装配代码。

例如理解 Agent Loop：先读 `packages/agent/README.md` 的事件序列，再看 `agent.ts`、`agent-loop.ts`，最后回到 coding-agent 的 `agent-session.ts` 看它如何接入扩展事件和持久化。

## 2.8 本章小结

- `pi-test.sh` 直接运行源码；build 用于完整构建验证。
- `build` 刷新模型数据，`build:offline` 复用已有数据。
- 包目录中同时存在当前产品主线和实验性远程/Harness 线路。
- 公开文档 → exports → 实现 → 测试，是比按文件名猜架构更可靠的阅读路线。

## 2.9 本章小结与阅读打卡

**本章要点**
- 本地安装依赖需使用 `npm install --ignore-scripts`，开发调试优先运行 `./pi-test.sh` 直接执行 TypeScript 源码。
- `npm run build` 会刷新模型目录元数据，`npm run build:offline` 复用已有目录；各包按显式顺序构建，无黑盒构建框架。
- 质量验证分为 `npm run check`（静态与边界检查）和 `./test.sh`（非 e2e 测试），读源码时应按“README -> exports -> 实现 -> 测试”推进。

**源码阅读打卡**
- `package.json`：快速浏览根目录的 `build`、`check`、`check:runtime-deps` 等核心脚本定义。
- `pi-test.sh`：查看开发脚本如何通过 `tsx` 直接启动 `packages/coding-agent/src/experimental/cli.ts`。

**下一章预告**：下一章《第 3 章 快速上手：对话、工具与会话》将用真实命令带你跑通登录认证、内置工具调用、会话持久化以及 Print/JSON/RPC 三种非交互模式。

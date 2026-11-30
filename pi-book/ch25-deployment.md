# 第 25 章 部署与隔离：把安全边界放在正确层

> Pi 默认以当前用户权限运行。部署设计首先决定：“整个 Pi 都在沙箱内”还是“Pi 在宿主机，内置工具路由到沙箱”。

## 25.1 两种拓扑与选型

```mermaid
flowchart TB
  subgraph Whole["拓扑 A：整个 Pi 在隔离环境"]
    S1["Plain Docker / Docker Sandboxes / OpenShell"] --> P1["Pi + Extensions + Tools"]
  end
  subgraph Routed["拓扑 B：host Pi，工具路由"]
    P2["Host Pi + auth + UI"] --> E["Gondolin Extension"]
    E --> S2["micro-VM 中的 built-in tools"]
  end
```

| 方案 | 隔离范围 | 凭据位置 | 适用场景 |
|---|---|---|---|
| **Plain Docker** | 整个 `pi` 进程在本地容器内 | 进入容器环境变量 | 最简单的本地文件/进程隔离 |
| **Docker Sandboxes (`sbx`)** | 整个 `pi` 进程在受管沙箱内 | 留在宿主机，出站代理注入 | 本地隔离且不想把真实 API Key 放进容器 |
| **Gondolin** | 内置工具与 `!` 命令进本地 micro-VM | 留在宿主机 | 保留宿主机 TUI 与登录态，同时隔离常规文件/shell 执行 |
| **OpenShell** | 整个 `pi` 进程受文件系统/进程/网络/推理策略控制 | 可留在 gateway 侧 | 本地或远程 Kubernetes 企业级策略沙箱 |

拓扑 B 只隔离被 Extension 覆盖和路由的内置工具；其他自定义 Extension 工具仍在宿主机进程执行，除非它们也显式委派。

## 25.2 Plain Docker

`Dockerfile.pi`：

```dockerfile
FROM node:24-bookworm-slim

RUN apt-get update \
  && apt-get install -y --no-install-recommends bash ca-certificates git ripgrep \
  && rm -rf /var/lib/apt/lists/*
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent

WORKDIR /workspace
ENTRYPOINT ["pi"]
```

构建并运行：

```bash
docker build -t pi-sandbox -f Dockerfile.pi .
docker run --rm -it \
  -e ANTHROPIC_API_KEY \
  -v "$PWD:/workspace" \
  -v pi-agent-home:/root/.pi/agent \
  pi-sandbox
```

`-v "$PWD:/workspace"` 是读写 bind mount：容器内写入会直接改宿主机文件。需要只读分析时改用 `:ro`，或把代码复制到临时 volume，审查后再导出 patch。

使用命名 volume（`pi-agent-home:/root/.pi/agent`）让容器拥有独立的 settings、sessions 和 auth；不要直接挂载宿主 `~/.pi/agent`，否则沙箱会接触到宿主机凭据和历史会话。

## 25.3 Docker Sandboxes (`sbx`)：凭据不进容器

Plain Docker 的主要短板是真实 API Key 必须通过 `-e` 传进容器，容器内任意脚本都能 `env` 读走。Docker Sandboxes（`sbx`）通过**宿主机占位符（sentinel）+ 出站代理替换**解决这个问题：

1. 在宿主机先存好真实凭据；
2. 沙箱容器里只注入一个假占位符（例如 `sk-ant-oat01-{rand}`）；
3. 容器发往 `api.anthropic.com` 的出站流量经过 `sbx` 代理，代理在离开宿主机时才把占位符替换成真实凭据。

常用命令：

```bash
# 1. API Key 场景：把真实密钥存到宿主机 sbx 密钥库
sbx secret set anthropic

# 或者 OAuth Token 场景（先移除同名 anthropic secret，避免同时发 x-api-key 和 Bearer）：
sbx secret rm anthropic
sbx secret set-custom \
  --host api.anthropic.com \
  --env ANTHROPIC_OAUTH_TOKEN \
  --placeholder 'sk-ant-oat01-{rand}'

# 2. 使用预装了 pi 的官方 kit 启动交互沙箱（当前目录作为工作区）
sbx run --kit "docker.io/sbx/pi-kit:latest" pi

# 3. 脚本化/批处理调用
sbx exec <sandbox-name> -- pi -p "list the failing tests"
```

注意：不要在沙箱内执行 `/login`，否则真实 token 会被写入容器磁盘，破坏代理隔离模型。

## 25.4 Gondolin 工具路由

仓库自带的 `examples/extensions/gondolin` 会覆盖 `read`、`write`、`edit`、`bash`、`grep`、`find`、`ls`，并把用户 `!` 命令路由进本地 Linux micro-VM（需要 Node.js >= 23.6.0 与 QEMU）。宿主机当前目录挂载到 VM 的 `/workspace`，该目录下的写入仍会回写宿主机。

它适合保留宿主机 TUI 和认证，同时把常规工具执行收进 VM。审计时应检查所有 active tools，确认没有未路由的自定义工具直接操作宿主机。

## 25.5 OpenShell

OpenShell 把整个 Pi 放进由 gateway 统一管控的沙箱（可运行在本地 Docker/Podman/VM 或远程 Kubernetes），同时提供文件系统、进程、网络、凭据与推理路由策略。远程 gateway 场景通常不 bind-mount 宿主机目录，通过 `openshell sandbox upload` / `download` 传递输入输出；配置推理路由后，沙箱内访问 `https://inference.local`，由 gateway 在上游注入真实 Provider 凭据。

## 25.6 CI 非交互执行与 SDK 嵌入

### CLI 非交互模式

```bash
pi --no-session \
  --no-extensions \
  --tools read,grep,find,ls \
  -p "Review the checked-out change. Output findings only."
```

CI 部署要点：

- 使用只读 checkout 或一次性临时工作区（仅隐藏 `edit`/`write` 而保留 unrestricted `bash` 不等于只读）；
- 禁用不需要的项目资源和扩展（`--no-extensions` 或 `--no-approve`）；
- 使用短期、最小权限凭据并限制出站域名；
- 分别处理 stdout、stderr、exit code 和超时；需要程序解析过程数据时使用 `--mode json`；
- 将模型输出视为建议，不直接作为自动 merge 或发布授权。

### SDK 嵌入模板（CI / 后端服务）

在 Node.js 服务或自定义 CI runner 中直接嵌入 Pi 时，使用 `DefaultResourceLoader`、`createReadOnlyTools`（或 `createCodingTools`）和 `createAgentSessionRuntime`（需要管理会话切换/重建生命周期）或 `createAgentSession`（一次性无状态任务）：

```ts
import {
  createAgentSessionFromServices,
  createAgentSessionRuntime,
  createAgentSessionServices,
  createReadOnlyTools,
  DefaultResourceLoader,
  getAgentDir,
  SessionManager,
  SettingsManager,
} from "@earendil-works/pi-coding-agent";

async function runReviewService(repoDir: string, prompt: string) {
  const runtime = await createAgentSessionRuntime(
    async ({ cwd, agentDir, sessionManager, sessionStartEvent }) => {
      const settingsManager = SettingsManager.inMemory();
      const resourceLoader = new DefaultResourceLoader({
        cwd,
        agentDir,
        settingsManager,
        noExtensions: true, // CI/服务默认关闭本地扩展发现
        noThemes: true,
      });
      await resourceLoader.reload();

      const services = await createAgentSessionServices({
        cwd,
        agentDir,
        settingsManager,
        resourceLoader,
      });

      const created = await createAgentSessionFromServices({
        services,
        sessionManager,
        sessionStartEvent,
        // 只暴露只读工具；需要读写代码时改用 createCodingTools(cwd)
        tools: createReadOnlyTools(cwd).map((t) => t.name),
      });

      return { ...created, services, diagnostics: services.diagnostics };
    },
    {
      cwd: repoDir,
      agentDir: getAgentDir(),
      sessionManager: SessionManager.inMemory(),
    },
  );

  try {
    await runtime.session.prompt(prompt);
    return runtime.session.messages;
  } finally {
    await runtime.dispose();
  }
}
```

使用 `AgentSessionRuntime` 的好处是 `dispose()` 会统一触发 `session_shutdown` 并清理关联服务；如果后续需要支持 `/new`、`/fork` 或切换目录，也可直接复用同一个 runtime 工厂。

## 25.7 可观测性与隐私

Session JSONL、JSON 事件流、RPC、tool details、stderr 和 telemetry 都可能包含源码、路径、prompt 和工具输出。上线前应明确：保存哪些数据、保留周期、访问权限、跨境/跨租户边界，以及脱敏与删除策略。Telemetry schema 的 `sensitive` 标记只是元数据声明，脱敏必须在 adapter 和日志管线中实际执行。

## 25.8 部署检查表

1. Pi 进程和 Extension 运行在宿主机还是沙箱？
2. workspace 是只读、读写 bind mount，还是复制进去的副本？
3. `bash`、`!` 命令和自定义工具分别在哪个环境执行？
4. 出站网络只放行了哪些目标域名？
5. Provider 凭据是否短期且未进入容器磁盘？
6. 是否隔离了宿主机 `~/.pi/agent`、SSH agent、云 metadata 和 Docker socket？
7. 失败、abort 或超时后子进程是否能可靠清理？
8. 输出、日志和 session 文件是否完成脱敏？
9. 变更如何 review、测试和回滚？

部署的目标不是堆叠概念，而是能准确画出每个动作实际发生在哪个权限域。

## 25.9 本章小结与阅读打卡

**本章要点**
- **先选隔离拓扑再选工具**：拓扑 A 把整个 `pi` 进程放入隔离环境（Plain Docker、Docker Sandboxes `sbx`、OpenShell）；拓扑 B 让 Pi 留在宿主机，通过 Gondolin 扩展把内置工具与 `!` 命令路由进本地 micro-VM（注意未路由的自定义工具仍在宿主机运行）。
- **守住凭据与挂载红线**：不要把宿主机 `~/.pi/agent` 直接挂进容器；需要凭据不进容器磁盘时采用 `sbx` 或 OpenShell 的占位符 + 出站代理注入模式，读写 bind mount 会直接改写宿主机文件。
- **CI 与服务化遵循最小权限**：非交互 CI 使用只读工作区、`--no-session`、`--no-extensions` 与收窄的 `--tools`；后端嵌入用 `createAgentSessionRuntime` 显式收口资源与清理，并在日志和遥测管线中落实脱敏。

**源码阅读打卡**
- `packages/coding-agent/examples/extensions/gondolin/index.ts`：查看扩展如何覆写内置工具与 `user_bash`，将文件与命令执行路由进 micro-VM。
- `packages/coding-agent/src/core/agent-session-runtime.ts`：了解 `createAgentSessionRuntime()` 如何统一管理会话重建、`session_shutdown` 与服务释放。

**下一章预告**
架构原理、扩展开发、测试评测与部署隔离已经全部就绪，最后一步是把这些层次放进同一个真实项目里跑通。**第 26 章（综合实战：构建可审计的 team-review 套件）**将手把手组装 `AGENTS.md`、Prompt Template、Skill、Tool Policy Extension 与 CI 只读调用，把全书的最佳实践落成一套可验证的团队模板。

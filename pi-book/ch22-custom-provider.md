# 第 22 章 自定义 Provider：配置、代理、私有模型与自定义流

> 接入私有模型或企业网关并不一定要写 TypeScript。先按复杂度选方案：`models.json` 声明配置 -> `pi.registerProvider()` 扩展配置 -> `createProvider()` 完整原生 Provider。

## 22.1 三种接入方式怎么选

| 场景 | 推荐方式 | 是否需要写代码 |
|---|---|---|
| 本地 Ollama / vLLM / LM Studio、公司 OpenAI/Anthropic 代理、覆盖内置模型参数 | `~/.pi/agent/models.json` | 否（纯 JSON，打开 `/model` 即热重载） |
| 需要启动时动态拉取 `/v1/models`、带 OAuth 登录或按环境条件注册 | Extension + `pi.registerProvider(name, config)` | 少量 TypeScript |
| 自定义非标准流协议、精细控制认证解析、模型刷新与过滤 | Extension + `pi.registerProvider(createProvider(...))` | 完整 Provider 实现 |

## 22.2 零代码方案：`~/.pi/agent/models.json`

对绝大多数本地模型或代理网关，直接编辑 `~/.pi/agent/models.json` 是最快的路径。每次在 TUI 中打开 `/model` 时 Pi 都会重新读取该文件，无需重启。

### 接入本地 Ollama / vLLM

本地服务通常不校验 API Key，但 Pi 会检查 Provider 是否配置了认证方式，因此需要填一个占位符（如 `"ollama"`）：

```json
{
  "providers": {
    "ollama": {
      "baseUrl": "http://127.0.0.1:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "compat": {
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": false
      },
      "models": [
        { "id": "qwen2.5-coder:7b" },
        {
          "id": "gpt-oss:20b",
          "reasoning": true,
          "contextWindow": 128000,
          "maxTokens": 16384
        }
      ]
    }
  }
}
```

每个模型只需必填 `id`，其余字段（`name`、`reasoning`、`input`、`contextWindow`、`maxTokens`、`cost`）都有默认值。

### 覆盖内置 Provider 网关或单个模型参数

只改 `baseUrl` / `headers` 时会保留全部内置模型和原有登录态；用 `modelOverrides` 可以只微调某个模型的 `contextWindow`、`compat` 或 `samplingParams`：

```json
{
  "providers": {
    "anthropic": {
      "baseUrl": "https://ai-gateway.example.com/anthropic",
      "headers": { "X-Corp-Token": "$CORP_AI_TOKEN" }
    },
    "openai": {
      "modelOverrides": {
        "gpt-5.6-sol": {
          "contextWindow": 1050000
        }
      }
    }
  }
}
```

## 22.3 扩展配置：`pi.registerProvider()`

当需要随项目或团队包一起分发，或需要在启动时动态拉取模型列表时，在 Extension 中调用 `pi.registerProvider()`。

### 覆盖已有 Provider 或注册静态模型

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function register(pi: ExtensionAPI) {
  // 方式 A：只覆盖内置 Provider 的网关地址与请求头（保留内置模型目录）
  pi.registerProvider("anthropic", {
    baseUrl: "https://ai-gateway.example.com/anthropic",
    headers: { "X-Corp-Token": "$CORP_AI_TOKEN" },
  });

  // 方式 B：注册新的 OpenAI-compatible Provider（传入 models 会定义该 Provider 的目录）
  pi.registerProvider("local-openai", {
    name: "Local OpenAI",
    baseUrl: "http://127.0.0.1:8080/v1",
    apiKey: "$LOCAL_OPENAI_API_KEY",
    api: "openai-completions",
    models: [
      {
        id: "local-model",
        name: "Local Model",
        reasoning: false,
        input: ["text"],
        cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
        contextWindow: 32768,
        maxTokens: 4096,
      },
    ],
  });
}
```

`cost` 单位是每百万 token 的价格，`contextWindow` 是总上下文窗口，`maxTokens` 是单次最大输出 token。填错这些元数据会导致页脚成本统计、自动压缩阈值或请求参数异常。

### 动态模型发现

Extension 工厂函数支持 `async`。如果服务暴露了 `/v1/models`，应在工厂函数中完成拉取并注册——Pi 会等待它结束，确保启动 UI 和 `--list-models` 都能立即看到模型（不要拖到 `session_start` 才注册）。

注意：定义新 Provider 时必须提供 `apiKey`（无鉴权本地服务填占位符如 `"local"`）或 `oauth`，否则 `provider-composer.ts` 会在装配阶段抛出 `Provider <id>: no authentication method configured.`。

```ts
import type {
  ExtensionAPI,
  ProviderModelConfig,
} from "@earendil-works/pi-coding-agent";

interface ModelListResponse {
  data: Array<{ id: string }>;
}

function toPiModel(entry: { id: string }): ProviderModelConfig {
  return {
    id: entry.id,
    name: entry.id,
    reasoning: false,
    input: ["text"],
    cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
    contextWindow: 32768,
    maxTokens: 4096,
  };
}

export default async function register(pi: ExtensionAPI) {
  const response = await fetch("http://127.0.0.1:8080/v1/models");
  if (!response.ok) {
    throw new Error(`Model discovery failed: ${response.status}`);
  }
  const payload = (await response.json()) as ModelListResponse;

  pi.registerProvider("dynamic-local", {
    baseUrl: "http://127.0.0.1:8080/v1",
    apiKey: "$LOCAL_OPENAI_API_KEY", // 无鉴权本地服务可改为占位符 "local"
    api: "openai-completions",
    models: payload.data.map(toPiModel),
  });
}
```

## 22.4 完整原生 Provider：`createProvider()`

需要自定义 `/login` 流程、OAuth、动态模型刷新或自定义流协议时，直接构造原生 `pi-ai` `Provider` 并传给 `pi.registerProvider()`。注意懒加载 API 工厂来自子路径 `@earendil-works/pi-ai/api/openai-completions.lazy`：

```ts
import { createProvider } from "@earendil-works/pi-ai";
import { openAICompletionsApi } from "@earendil-works/pi-ai/api/openai-completions.lazy";
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function register(pi: ExtensionAPI) {
  pi.registerProvider(
    createProvider({
      id: "native-local",
      name: "Native Local",
      baseUrl: "http://127.0.0.1:8080/v1",
      auth: {
        apiKey: {
          name: "Local API key",
          async login(interaction) {
            const key = await interaction.prompt({
              type: "secret",
              message: "API key",
            });
            return { type: "api_key", key };
          },
          async resolve({ credential }) {
            return credential?.type === "api_key" && credential.key
              ? { auth: { apiKey: credential.key }, source: "stored API key" }
              : undefined;
          },
        },
      },
      models: [
        {
          id: "local-model",
          name: "Local Model",
          api: "openai-completions",
          provider: "native-local",
          baseUrl: "http://127.0.0.1:8080/v1",
          reasoning: false,
          input: ["text"],
          cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
          contextWindow: 32768,
          maxTokens: 4096,
        },
      ],
      api: openAICompletionsApi(),
    }),
  );
}
```

如果编写自定义 `stream` / `streamSimple`，必须遵守第 4 章的事件协议，正确处理 `AbortSignal`、usage、tool calls、thinking、错误分类和 context overflow。

## 22.5 Compatibility 不是随意开关

“OpenAI-compatible”只表示协议大致相似。不同网关对 `developer` role、`reasoning_effort`、max-token 字段名（`max_tokens` vs `max_completion_tokens`）、tool-result `name`、thinking 格式和 prompt caching 的要求经常不同，应通过 `compat` 与 `thinkingLevelMap` 精确声明。

上线前应通过真实请求验证：

1. 普通文本与流式 delta；
2. tool call 参数增量与 tool result 回放；
3. 多轮 thinking / signature；
4. 图片输入（若声明了 `"image"`）；
5. abort 与网络错误；
6. context overflow 识别；
7. usage 与成本统计。

只验证“Hello 能返回”不足以证明 Agent Loop 可用。

## 22.6 凭据存储与值解析机制

### `auth.json` 安全持久化

通过 `/login` 保存的 API key 和 OAuth 凭据写入 `~/.pi/agent/auth.json`：

- 创建文件时显式使用 `0o600` 权限（父目录 `0o700`），避免其他本地用户读取；
- 读写通过 `proper-lockfile` 加文件锁（`FileAuthStorageBackend`），防止多进程并发刷新 OAuth token 时互相覆盖。

### 配置值解析与转义规则

`apiKey` 和 `headers` 字段统一由 `resolve-config-value.ts` 解析，支持四种写法：

| 写法 | 行为 | 示例 |
|---|---|---|
| `$ENV_VAR` / `${ENV_VAR}` | 环境变量插值（可嵌入更长字符串）；变量缺失则视为未解析 | `"$MY_API_KEY"`、`"${PREFIX}_${SUFFIX}"` |
| `!command` | 执行整段 shell 命令并取 `stdout.trim()`（超时 10 秒） | `"!op read 'op://vault/item/key'"` |
| `$$` / `$!` | 转义为字面量 `$` 或 `!`（防止被当作环境变量或命令执行） | `"$$literal"`、`"$!not-a-command"` |
| 普通字符串 | 原样作为字面量使用 | `"ollama"` |

关于 `!command` 缓存行为需要注意两点：

- 通用配置解析 `resolveConfigValue()` 会在进程生命周期内缓存相同命令的 stdout（`commandResultCache`），避免重复拉起子进程；
- `models.json` 在发起真实请求时使用不带缓存的 `resolveConfigValueOrThrow()`（`resolveConfigValueUncached`），把 TTL 和重试策略交由命令脚本自身控制；而 `/model` 列出可用模型时只检查配置是否存在，不会执行外部命令。

不要把密钥写进 model metadata、session message 或 telemetry attribute。

## 22.7 动手验证

写完 `my-provider.ts` 或编辑完 `~/.pi/agent/models.json` 后，按以下两步验证：

```bash
# 1. 验证 Provider 已成功加载且模型出现在可用目录中
pi -e ./my-provider.ts --list-models

# 2. 直接用目标模型发一条最小非交互请求（不写 session）
pi -e ./my-provider.ts --no-session --model local-openai/local-model -p "Reply with exactly: pong"
```

排查技巧：

- 如果 `--list-models` 里看不到新模型，加 `--verbose` 查看扩展加载或 `provider-composer` 报错（常见原因是漏写 `apiKey`、环境变量未导出或 `models` 为空数组）；
- 如果第一步能看到模型但第二步报 400，通常是网关不兼容 `developer` role 或 `max_completion_tokens`，在配置里加上 `compat: { supportsDeveloperRole: false, maxTokensField: "max_tokens" }` 再重试。

## 22.8 本章结论

接入私有模型时按复杂度升级：优先用 `~/.pi/agent/models.json`，需要动态逻辑时用 `pi.registerProvider()`，需要定制协议或登录时再写 `createProvider()`。模型元数据和兼容开关直接决定 Agent Loop 的正确性，务必用真实工具调用验证。

## 22.9 本章小结与阅读打卡

**本章要点**
- **三级接入按需升级**：本地 Ollama/vLLM 与代理网关优先用零代码的 `~/.pi/agent/models.json`（打开 `/model` 即热重载）；需要动态发现或随包分发用 `pi.registerProvider()`；自定义流协议与 `/login` 再用 `createProvider()`。
- **元数据与 `compat` 决定可用性**：`contextWindow`、`maxTokens`、`cost` 及 `compat`（如 `supportsDeveloperRole`、`maxTokensField`）直接影响工具调用与自动压缩，上线前必须用真实 tool call 和多轮流式请求验证。
- **安全解析与持久化凭据**：`~/.pi/agent/auth.json` 以 `0o600` 权限加文件锁读写；`apiKey`/`headers` 支持 `$ENV_VAR`、`!command` 与 `$$`/`$!` 转义，其中 `models.json` 发起请求时不缓存 `!command` 结果。

**源码阅读打卡**
- `packages/coding-agent/src/core/provider-composer.ts`：查看 `models.json` 覆盖、扩展 Provider 注册与认证配置校验的合并逻辑。
- `packages/coding-agent/src/core/resolve-config-value.ts`：阅读环境变量插值、`!command` 执行与缓存/非缓存路径的区别。

**下一章预告**
前面几章都是在 `pi` CLI 进程内部通过配置文件或 Extension 扩展能力；如果你要把 Pi 直接作为库嵌入自己的 Node.js 后端服务或桌面应用，就需要跳过 CLI 入口、直接操控会话运行时。**第 23 章（SDK 嵌入：把 Pi 集成进自己的应用与后端服务）**将讲解 `createAgentSession()`、`AgentSessionRuntime` 与四类宿主状态的完全隔离写法。

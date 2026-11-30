# 第 26 章 综合实战：构建可审计的 team-review 套件

> 本章把稳定规则、一次性 prompt、按需流程和运行时策略放进各自正确的扩展层，避免写出一个包办一切的巨型 Extension。

## 26.1 需求

团队希望实现一套可审计的代码审查套件：

- `/team-review [focus]` 启动统一审查；
- 变更包含数据库 migration 时，加载专门的检查清单；
- 高风险 bash 命令在有 UI（TUI / RPC）时弹确认框，在无 UI（`print` / `json`）时默认阻断；
- 在当前会话分支中记录策略阻断次数，并支持 `/policy-stats` 查看；
- CI 流水线只使用只读工具，不执行项目 Extension；
- 公司私有网关配置与 review 套件解耦。

## 26.2 目录结构

```text
repo/
├── AGENTS.md
└── .pi/
    ├── prompts/team-review.md
    ├── skills/sql-migration-review/
    │   ├── SKILL.md
    │   └── references/checklist.md
    └── extensions/team-policy/
        ├── index.ts
        └── policy.ts
```

- `AGENTS.md`：稳定仓库命令与边界；
- Prompt Template：把用户输入展开成审查任务；
- Skill：只在涉及 migration 时按需加载；
- Extension：处理需要执行代码的工具拦截与分支状态统计。

## 26.3 Review 模板

`.pi/prompts/team-review.md`：

```md
---
description: Review the current working tree using team standards
argument-hint: "[focus]"
---

Review the current working tree. Read AGENTS.md and inspect the actual diff.

Focus: ${ARGUMENTS:-correctness, regressions, security, and missing tests}

Return findings ordered by severity. For every finding include:
- file and precise location
- concrete failure path
- why existing tests do not catch it

If migrations are present, load the sql-migration-review Skill.
Do not edit files unless the user explicitly asks for fixes.
```

模板不直接执行 git，而是指示 Agent 使用当前可用工具读取真实 diff。

## 26.4 Migration Skill

`.pi/skills/sql-migration-review/SKILL.md`：

```md
---
name: sql-migration-review
description: Review SQL schema and data migrations for rollback, locking, data loss, and deploy-order risks. Use when a change contains migrations.
---

# SQL migration review

1. Read `references/checklist.md`.
2. Identify the database engine and migration framework from repository evidence.
3. Inspect both forward and rollback paths when present.
4. Check table locking, long transactions, null/default transitions, index build strategy, mixed-version deploys, and irreversible data transforms.
5. Cite the migration and application code that depends on it.

Do not invent production row counts or database settings. Report which facts still need confirmation.
```

配套的 `.pi/skills/sql-migration-review/references/checklist.md` 可以放入团队具体的数据库规范（例如 PostgreSQL 建索引必须 `CONCURRENTLY`、禁止在单事务内直接 `DROP COLUMN` 等）。Skill 只做审查引导，不直接执行生产 migration。

## 26.5 Tool policy Extension

`.pi/extensions/team-policy/policy.ts`：

```ts
const DANGEROUS_PATTERNS = [
  /\brm\s+(-rf?|--recursive)\b/i,
  /\bsudo\b/i,
  /\b(chmod|chown)\b.*\b777\b/i,
  /\bgit\s+reset\s+--hard\b/i,
];

export function needsApproval(command: string): boolean {
  return DANGEROUS_PATTERNS.some((pattern) => pattern.test(command));
}
```

`.pi/extensions/team-policy/index.ts`：

```ts
import {
  isToolCallEventType,
  type CustomEntry,
  type ExtensionAPI,
  type ExtensionContext,
  type SessionEntry,
} from "@earendil-works/pi-coding-agent";
import { needsApproval } from "./policy.ts";

interface PolicyState {
  blocked: number;
}

function isPolicyEntry(entry: SessionEntry): entry is CustomEntry<unknown> {
  return entry.type === "custom" && entry.customType === "team-policy";
}

function isPolicyState(value: unknown): value is PolicyState {
  if (typeof value !== "object" || value === null) return false;
  const blocked = (value as { blocked?: unknown }).blocked;
  return typeof blocked === "number" && Number.isInteger(blocked) && blocked >= 0;
}

export default function teamPolicy(pi: ExtensionAPI) {
  let state: PolicyState = { blocked: 0 };

  // 每次写入都传新对象快照，避免后续修改污染内存中已记录的历史 entry
  const save = () => pi.appendEntry<PolicyState>("team-policy", { blocked: state.blocked });

  const restore = (ctx: ExtensionContext) => {
    const last = ctx.sessionManager.getBranch().filter(isPolicyEntry).pop();
    const data = last?.data;
    // 当前分支无记录时必须重置为 0；有记录时做浅拷贝，不直接引用 CustomEntry.data
    state = isPolicyState(data) ? { blocked: data.blocked } : { blocked: 0 };
  };

  pi.on("session_start", (_event, ctx) => restore(ctx));
  pi.on("session_tree", (_event, ctx) => restore(ctx));

  pi.on("tool_call", async (event, ctx) => {
    if (!isToolCallEventType("bash", event)) return;
    const command = event.input.command;
    if (!needsApproval(command)) return;

    // print / json 模式没有交互 UI，直接阻断
    if (!ctx.hasUI) {
      state.blocked += 1;
      save();
      return { block: true, reason: "Team policy requires interactive approval" };
    }

    // TUI 和 RPC 模式（ctx.hasUI === true）均支持 confirm 对话框
    const approved = await ctx.ui.confirm("Run high-risk command?", command, {
      signal: ctx.signal,
    });
    if (!approved) {
      state.blocked += 1;
      save();
      return { block: true, reason: "Rejected by team policy" };
    }
  });

  pi.registerCommand("policy-stats", {
    description: "Show policy statistics for this branch",
    handler: async (_args, ctx) => {
      ctx.ui.notify(`Blocked tool calls: ${state.blocked}`, "info");
    },
  });
}
```

这里有三个容易踩坑的细节已经一次修齐：

1. `isPolicyState()` 做运行时字段校验，不依赖不安全的类型断言；
2. `restore()` 在分支无记录时重置为 `{ blocked: 0 }`，避免从有阻断记录的分支切到空白分支后状态泄漏；
3. `restore()` 和 `save()` 都做浅拷贝 `{ blocked: ... }`，避免原地修改 `SessionManager` 内存中的历史 `CustomEntry.data`。

正则策略用于降低误操作，不替代容器/VM 沙箱。

## 26.6 私有 Provider 独立成全局 Extension

公司网关配置放在用户/机器级配置（`~/.pi/agent/models.json` 或 `~/.pi/agent/extensions/corp-provider.ts`），不要提交到业务仓库：

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function corporateProvider(pi: ExtensionAPI) {
  pi.registerProvider("openai", {
    baseUrl: "https://ai-gateway.corp.example/openai",
    headers: { "X-Corp-Token": "$CORP_AI_TOKEN" },
  });
}
```

这样业务仓库的 review 套件不耦合网关 URL 或凭据来源，可以在不同 Provider 上无缝复用。

## 26.7 CI 调用

```bash
pi --no-session \
  --no-extensions \
  --prompt-template .pi/prompts/team-review.md \
  --tools read,grep,find,ls \
  -p "/team-review correctness and regressions"
```

CI 显式加载已审查的模板并关闭扩展自动发现；只读保证由只读 checkout 或容器沙箱提供，`--tools` 进一步收窄模型可见工具。

## 26.8 5 分钟跑通验证

在本地临时目录快速走通整个套件：

```bash
# 1. 创建临时 git 仓库并放入最小文件
mkdir -p /tmp/pi-capstone-demo/.pi/prompts \
         /tmp/pi-capstone-demo/.pi/skills/sql-migration-review/references \
         /tmp/pi-capstone-demo/.pi/extensions/team-policy
cd /tmp/pi-capstone-demo
git init -q

cat <<'EOF' > AGENTS.md
# Project Rules
- Run `npm test` before merging.
- Do not modify files during code review.
EOF

echo "# SQL Checklist\n- Use CREATE INDEX CONCURRENTLY." \
  > .pi/skills/sql-migration-review/references/checklist.md

# 将 23.3 / 23.4 / 23.5 的代码分别保存到对应路径后，提交初始版本并制造一个待审变更
git add . && git commit -qm "init"
echo "ALTER TABLE users ADD COLUMN bio TEXT NOT NULL;" > 001_add_bio.sql

# 2. 交互模式验证（显式加载扩展与模板，跳过项目 trust 配置也可直接测）
pi -e .pi/extensions/team-policy/index.ts \
   --prompt-template .pi/prompts/team-review.md \
   --skill .pi/skills/sql-migration-review/SKILL.md \
   --verbose
```

在打开的交互界面中依次验证：

1. 输入 `/team-review`：模型读取 `AGENTS.md`、检查 `001_add_bio.sql` 并加载 `sql-migration-review` Skill，指出 `NOT NULL` 无默认值可能导致锁表/失败；
2. 输入 `Run "rm -rf /tmp/nonexistent-demo" using bash`：弹出 `Run high-risk command?` 确认框，选择拒绝；
3. 输入 `/policy-stats`：界面显示 `Blocked tool calls: 1`；
4. 退出后验证 CI 无 UI 模式：
   ```bash
   pi --no-session --no-extensions \
     --prompt-template .pi/prompts/team-review.md \
     --tools read,grep,find,ls \
     -p "/team-review sql migration risks"
   ```

## 26.9 验证矩阵

| 场景 | 期望 |
|---|---|
| 普通 review | `/team-review` 展开，模型读取 diff，只报告 findings |
| 含 migration | 模型读取 `sql-migration-review` Skill 及 `checklist.md` |
| TUI / RPC 危险 bash | `ctx.hasUI` 为 `true`，显示命令并请求确认（RPC 通过 `extension_ui_request`） |
| Print / JSON 危险 bash | `ctx.hasUI` 为 `false`，自动阻断并累加 `blocked` 计数 |
| `/tree` 切分支 | policy state 按新 branch 重建；空白分支重置为 `0` |
| `/reload` | 不重复注册 handler，状态从当前分支恢复 |
| abort | 确认框响应 `ctx.signal` 自动取消 |
| CI | 只读沙箱，`--no-extensions` 不执行项目扩展代码 |

此外应为 `policy.ts` 的命令匹配、`isPolicyState` 守卫以及分支切换恢复编写单元测试（可使用第 19 章的 `fauxProvider` 离线验证）。

## 26.10 全书收束

完成一个可靠 Pi 定制的顺序是：

1. 从 `pi-ai` 的模型与事件契约理解 Provider；
2. 从 `pi-agent-core` 理解消息、tool loop 和 hook 顺序；
3. 从 `pi-coding-agent` 理解资源、session tree 与运行模式；
4. 把静态规则放 Context，把可复用流程放 Skill，把一次性提示放 Template；
5. 只有必须执行代码时才写 Extension；
6. 把强安全边界交给容器或 VM；
7. 用事件流、JSONL 和离线测试让行为可审计、可回归。

## 26.11 本章小结与阅读打卡

**本章要点**
- **分层组装而非堆砌巨型扩展**：`team-review` 套件把稳定规则放 `AGENTS.md`、触发入口放 Prompt Template、SQL 专项清单放按需 Skill、高危 `bash` 拦截与分支计数放 Extension，并把公司私有网关解耦到全局配置。
- **写健壮的分支状态与模式兜底**：扩展通过 `isPolicyState()` 做运行时校验，在 `session_start` / `session_tree` 恢复状态时于空白分支重置为 `0` 并做浅拷贝；有 UI 时弹窗确认，无 UI 时默认阻断并计入审计。
- **CI 与本地验证闭环**：CI 侧用只读沙箱 + `--no-extensions` + `--tools read,grep,find,ls` 显式加载已审查模板，配合 5 分钟本地跑通清单与 `fauxProvider` 单测保证行为可审计、可回归。

**源码阅读打卡**
- `packages/coding-agent/examples/extensions/permission-gate.ts`：对照本章 `team-policy` 扩展，复习 `tool_call` 拦截与无 UI 兜底的最小范式。
- `packages/coding-agent/test/suite/harness.ts`：参考仓库内置的 `fauxProvider` 测试脚手架，为你的 `team-policy` 与自定义扩展补齐离线回归测试。

**下一站：附录与后记**
正文到此收官。日常开发与排障时，建议随时查阅**附录 A（公开 API 索引）**快速定位包导出签名、**附录 B（术语表）**核对核心概念、**附录 C（常见问题排障）**定位高频坑位，最后也可以读一读**后记（`postscript.md`）**，回顾 Pi 设计哲学背后的取舍。

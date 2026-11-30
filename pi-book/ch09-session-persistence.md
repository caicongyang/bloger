# 第 9 章 会话持久化：JSONL、树与活动 leaf

> `coding-agent` 的默认持久化层是 `SessionManager` 管理的 JSONL v3 会话文件。仓库同时包含面向 `AgentHarness` 的新一代存储后端（含 SQLite），二者服务于不同层次。

## 9.1 文件位置、格式与延迟首次落盘

默认会话路径按编码后的工作目录分组：

```text
~/.pi/agent/sessions/--<encoded-cwd>--/<timestamp>_<uuid>.jsonl
```

JSONL（JSON Lines）指每行一个独立 JSON 对象。第 1 行是 `session` header（不属于树，没有 `id`/`parentId`），从第 2 行起每行是一条 append-only entry（8 位随机十六进制 `id` 与指向父节点的 `parentId`）。使用 `--no-session` 或 `SessionManager.inMemory()` 时会话仅保存在内存中。

新建持久化会话时，`SessionManager._persist()`（`packages/coding-agent/src/core/session-manager.ts`）采用**延迟首次落盘**：在收到第一条 `assistant` 消息之前，header、初始模型设置和用户提问都暂存在内存数组 `fileEntries` 中，不在磁盘创建文件；第一条 `assistant` 到达时才用 `wx` 模式创建 `.jsonl` 并一次性刷盘，此后每条新 entry 通过 `appendFileSync` 逐行追加。这避免了空启动或首轮失败留下大量无用空文件。

## 9.2 扁平 JSONL 与内存树的对应关系

磁盘文件是按写入时间追加的扁平文本行，加载进内存后按 `parentId` 还原成树。

假设用户先走了方案 A（`e3 -> e4`），接着用 `/tree` 回到 `e2` 尝试方案 B（`e5 -> e6`）。磁盘上不会删除或改写 `e3`、`e4`，只是继续在末尾追加新行：

```text
磁盘上的扁平 JSONL（按时间追加）              内存重建的会话树（getTree()）
─────────────────────────────────          ─────────────────────────────
L1: header (version: 3)
L2: e1 (parent: null) user                 e1 (user: 设计方案)
L3: e2 (parent: e1)   assistant             └─ e2 (assistant)
L4: e3 (parent: e2)   user: 方案A               ├─ e3 (user: 方案A)
L5: e4 (parent: e3)   assistant A               │   └─ e4 (assistant A)
L6: e5 (parent: e2)   user: 方案B               └─ e5 (user: 方案B)
L7: e6 (parent: e5)   assistant B                   └─ e6 (assistant B) ← active leaf
```

这种 append-only tree 结构同时满足三件事：正常写入只追加文件末尾（崩溃时最多损坏最后半行，不影响前面历史）、`/tree` 可以无损保留所有探索分支、compaction 只需追加新节点而不改写历史。

## 9.3 9 种 Entry 类型与真实 JSONL 样例

JSONL v3 定义了 9 种 `SessionEntry`：

| `type` | 含义 | 是否进入模型上下文 |
|---|---|---:|
| `message` | 标准消息或 `bashExecution` | 取决于 `role`（`!!` 排除） |
| `model_change` | 切换 provider / modelId | 否，恢复会话模型 |
| `thinking_level_change` | 切换推理档位 | 否，恢复会话 thinkingLevel |
| `compaction` | 上下文压缩检查点 | 转为 `compactionSummary` |
| `branch_summary` | `/tree` 离开旧分支时的摘要 | 转为 `branchSummary` |
| `custom` | Extension 持久化状态 | 否 |
| `custom_message` | Extension 注入的对话消息 | 是（转为 `user`） |
| `label` | 给某条 entry 打书签或清除书签 | 否 |
| `session_info` | 会话显示名称 | 否 |

注意 `custom` 与 `custom_message` 的分工：`custom` 只用于 Extension 在会话重载后恢复内部状态，绝不进入 LLM；`custom_message` 才参与模型上下文。

下面是 5 类典型 entry 的真实 JSONL 行样例（为便于阅读省略了长文本）：

```json
{"type":"compaction","id":"c1a2b3d4","parentId":"e12a0001","timestamp":"2026-11-28T10:15:00.000Z","summary":"## Goal\nFix auth 401...","firstKeptEntryId":"e09a0001","tokensBefore":148200,"details":{"readFiles":["src/auth.ts"],"modifiedFiles":["src/middleware.ts"]}}
{"type":"branch_summary","id":"b9f01234","parentId":"e02a0001","timestamp":"2026-11-28T10:20:00.000Z","fromId":"e04a0001","summary":"The user explored a different conversation branch...","details":{"readFiles":["src/a.ts"],"modifiedFiles":[]}}
{"type":"label","id":"l7788990","parentId":"b9f01234","timestamp":"2026-11-28T10:21:00.000Z","targetId":"e02a0001","label":"baseline"}
{"type":"custom","id":"x1122334","parentId":"l7788990","timestamp":"2026-11-28T10:22:00.000Z","customType":"plan-mode","data":{"enabled":true,"step":2}}
{"type":"custom_message","id":"m5566778","parentId":"x1122334","timestamp":"2026-11-28T10:23:00.000Z","customType":"ci-alert","content":"CI build #42 failed on lint.","display":true}
```

## 9.4 从 leaf 重建活动路径

`buildSessionContext()` 的执行步骤非常直接：

1. 用 `Map<id, SessionEntry>` 建立索引；
2. 从当前 `leafId` 沿 `parentId` 回溯到 `null`，反转得到从根到叶的路径；
3. 遍历路径恢复最后一次生效的 `model` 与 `thinkingLevel`；
4. 若路径中存在 `compaction` entry，取最后一条 compaction：先输出它自身的摘要消息，再跳过它之前所有早于 `firstKeptEntryId` 的 entry，仅保留 `[firstKeptEntryId .. compaction 之前]` 以及 `compaction` 之后的新 entry；
5. 通过 `sessionEntryToContextMessages()` 把选中的 entry 投影为 `AgentMessage[]`。

## 9.5 `/tree`、`/fork`、`/clone` 与分支摘要

| 操作 | 目标文件 | 起点 | 典型用途 |
|---|---|---|---|
| `/tree` | 原文件 | 任意选中 entry | 在同一会话内回退并开辟新分支 |
| `/fork` | 新文件 | 选中的旧 `user` 消息 | 从历史节点拆出独立新会话 |
| `/clone` | 新文件 | 当前活动分支 | 复制当前状态后再尝试高风险修改 |

### 分支摘要（Branch Summarization）是如何生成的？

用 `/tree` 离开一条长分支时，Pi 可调用 `packages/coding-agent/src/core/compaction/branch-summarization.ts` 生成分支摘要，把放弃路径上的关键结论带到新分支：

1. **寻找最近公共祖先（deepest common ancestor）**：`collectEntriesForBranchSummary()` 对比旧 leaf 路径和目标节点路径，找到两条路径最深的公共节点，只收集旧 leaf 到公共祖先之间的 entry，避免重复总结共享前缀；
2. **过滤与预算控制**：`prepareBranchEntries()` 会跳过 `toolResult` 消息（保留 assistant 的 tool call 即可避免大段输出撑爆预算），并从最新向最旧倒序累加直到达到 `contextWindow - reserveTokens`；
3. **文件操作追踪**：自动提取工具调用中涉及的 `readFiles` 和 `modifiedFiles`（并从嵌套的旧 `branch_summary.details` 中累积），附在摘要末尾与 `BranchSummaryEntry.details` 中。

### `createBranchedSession()` 中的 `LabelEntry` 重链

`/fork` 和 `/clone` 会调用 `SessionManager.createBranchedSession(leafId)` 把活动路径抽成新会话文件。由于 `label` 在树里本身是一条普通 entry，后续消息的 `parentId` 可能直接挂在某条 `label` 上。抽出新文件时，Pi 会先过滤掉路径中间的 `label` entry，再把所有有效书签重新生成在文件末尾。

为了不破坏父指针链，`createBranchedSession()` 会：
- 把跳过 `label` 后的下一条普通 entry 的 `parentId` 重新连到前一条普通 entry 上；
- 如果某条 `compaction` entry 的 `firstKeptEntryId` 恰好指向被移除的 `label`，则通过 `replacementByLabelId` 自动重映射到它后面的第一条保留 entry，防止产生孤立子树或失效的压缩边界。

## 9.6 `firstKeptEntryId` 与 `retainedTail` 的区别

- **`firstKeptEntryId`** 是当前 `coding-agent` JSONL v3 正在积极读写的主格式字段，`SessionManager` 在 `appendCompaction()` 和 `buildContextEntries()` 中始终使用它，并不读写 `retainedTail`。
- **`retainedTail`** 属于新一代 `AgentHarness` 的 Storage Format 4。当 Harness 导入 coding-agent 的 JSONL v3 文件时，`packages/agent/src/harness/session/jsonl/legacy-v3.ts` 会把 `firstKeptEntryId` 迁移转换到 Format 4 的 `retainedTail` 结构。

## 9.7 会话格式版本迁移

`SessionManager` 当前版本号为 `CURRENT_SESSION_VERSION = 3`：

- **v1 -> v2**：早期线性文件缺少树指针，加载时自动补全 `id`/`parentId`，并把旧的 `firstKeptEntryIndex` 转成 `firstKeptEntryId`；
- **v2 -> v3**：把旧消息角色 `hookMessage` 统一重命名为 `custom`。

加载旧版本文件时会自动就地迁移并重写文件。注意区分三类不同迁移：会话格式迁移（`session-manager.ts`）、应用配置迁移（`src/migrations.ts`）和 SQLite 数据库 schema 迁移（`001_initial.sql`）。

## 9.8 导出与删除

`/export [file]` 可把当前会话导出为独立 HTML 便于阅读或分享；程序化分析则应直接读取原生 `.jsonl`。在 `/resume` 选择器中删除会话时，可用条件下优先调用系统 `trash` 工具放入回收站，避免不可逆误删。

## 9.9 与 `AgentHarness` / SQLite Backend 的关系

仓库同时维护了面向耐久执行架构的 `AgentHarness` 与 `SessionBackend` 抽象（支持 memory、Harness JSONL Format 4 和 SQLite 三种后端），与当前 `coding-agent` CLI 默认的 `SessionManager`（JSONL v3）并行存在：

```mermaid
flowchart TB
  A["coding-agent CLI\nAgentSession"] --> J["SessionManager\nJSONL v3 (firstKeptEntryId)"]
  H["AgentHarness"] --> B["SessionBackend 接口\nFormat 4 (retainedTail)"]
  B --> M["Memory Backend"]
  B --> J2["Harness JSONL Backend"]
  B --> S["SQLite Backend\n(packages/session-backends/sqlite-node)"]
```

其中 SQLite 后端（`packages/session-backends/sqlite-node/src/sqlite/migrations/001_initial.sql`）采用单文件多会话兼容设计（所有表均以 `session_id` 作用域隔离），全部使用 `WITHOUT ROWID` 聚簇索引表：

- **`sessions`**：会话元数据、消息计数缓存、`usage_payload` 和自增序号 `next_seq`；
- **`entries`**：树节点表（主键 `(session_id, id)`，配 `parent_id` 与 `seq` 索引）；
- **`scalar_values` / `list_values`**：按 `(session_id, namespace, key)` 存储的键值与列表状态（例如分支 tip、书签、lane 配置）；
- **`usage_ledger`**：独立账本表，记录每次模型/工具用量及调整项；
- **`branch_entries` / `branch_meta`**：SQLite 专用的分支物化索引表，加速按分支顺序和类型查询；
- **完整性触发器（`BEFORE INSERT` triggers）**：`trg_entries_validate` 与 `trg_usage_ledger_validate` 在数据库层强制校验父节点必须先于子节点写入，且 `entries.id` 与 `usage_ledger.id` 共享唯一命名空间，无需在 TypeScript 层额外做预检扫描。

## 9.10 本章结论

理解 `coding-agent` 会话持久化只需抓住三条主线：磁盘上是延迟首次落盘的 JSONL v3 只追加日志，内存里是按 `parentId` 重建的树与活动 leaf，上下文构造器通过 `firstKeptEntryId` 和分支摘要把树投影成模型可读的线性消息。而 `AgentHarness` 与 SQLite 后端则是在此之上演进出的新一代 Format 4 存储体系。

## 9.11 本章小结与阅读打卡

**本章要点**
- `SessionManager` 将会话保存为只追加的 JSONL v3 树，采用延迟首次落盘（收到首条 assistant 消息才建文件），9 种 entry 明确区分“发给模型”与“仅供状态/UI”。
- `/tree` 在原文件内移动活动 `leafId` 并可生成分支摘要，`/fork` 与 `/clone` 抽出新文件时会自动重链 `label` 指针并维护 `firstKeptEntryId` 边界。
- 新一代 `AgentHarness` 采用 Format 4（`retainedTail`）与可插拔 `SessionBackend`，其 SQLite 后端通过 `WITHOUT ROWID` 聚簇表和触发器保证树结构完整性。

**源码阅读打卡**
- `packages/coding-agent/src/core/session-manager.ts`：重点阅读 `_persist()`、`buildSessionContext()` 和 `createBranchedSession()`。
- `packages/session-backends/sqlite-node/src/sqlite/migrations/001_initial.sql`：浏览 SQLite 后端的表结构设计、分支物化索引与完整性触发器。

**下一章预告**：下一章《第 10 章 Context：从会话树到一次模型请求》将追踪活动分支如何一步步转换成发给 Provider 的 `Context`、系统提示如何组装，以及 Token 估算策略。

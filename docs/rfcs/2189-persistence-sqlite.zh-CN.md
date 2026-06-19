# RFC: 持久化 SQLite 迁移

### 1.1 `crates/state` — 部分 SQLite (rusqlite)

**后端**：通过 `rusqlite` 的 SQLite（不是 sqlx）。
**路径**：`~/.deepseek/state.db`
**表**：`threads`、`thread_dynamic_tools`、`messages`、`checkpoints`、`jobs`
**还有**：`session_index.jsonl` — 用于线程名称查找的仅附加 JSONL。
**Schema 版本控制**：无 —— 表形状由二进制隐式版本化。

### 1.2 `crates/tui/src/session_manager.rs` — JSON 会话

**后端**：单个 JSON 文件 + 通过 `write_atomic` 的原子写入。
**路径**：
- `~/.codewhale/sessions/{id}.json`（首选，v0.8.44+）或 `~/.deepseek/sessions/{id}.json`（回退）
- `~/.deepseek/sessions/checkpoints/latest.json` — 崩溃恢复检查点
- `~/.deepseek/sessions/checkpoints/offline_queue.json` — 离线/降级模式队列

**Schema 常量**：
- `CURRENT_SESSION_SCHEMA_VERSION: u32 = 1`（`SavedSession`）
- `CURRENT_QUEUE_SCHEMA_VERSION: u32 = 1`（`OfflineQueueState`）

**策略**：拒绝更新版 —— 旧二进制文件将拒绝加载由更新版本写入的数据。

### 1.3 `crates/tui/src/runtime_threads.rs` — JSON 运行时存储

**后端**：每记录 JSON 文件 + 用于事件的仅附加 JSONL。
**路径**（在 `~/.deepseek/tasks/runtime/` 或 `DEEPSEEK_RUNTIME_DIR` 下）：
- `threads/{id}.json`
- `turns/{id}.json`
- `items/{id}.json`
- `events/{thread_id}.jsonl` — 仅附加 JSONL 事件时间线
- `state.json` — 全局单调序列计数器

**Schema 常量**：
- `CURRENT_RUNTIME_SCHEMA_VERSION: u32 = 2`

**策略**：拒绝更新版。

### 1.4 `crates/tui/src/task_manager.rs` — JSON 任务存储

**后端**：每记录 JSON 文件 + 原子写入。
**路径**（在 `~/.deepseek/tasks/` 或 `DEEPSEEK_TASKS_DIR` 下）：
- `{id}.json` — 每任务记录
- `queue.json` — 队列状态

**Schema 常量**：
- `CURRENT_TASK_SCHEMA_VERSION: u32 = 2`

**策略**：拒绝更新版。

### 1.5 `crates/tui/src/automation_manager.rs` — JSON 自动化存储

**后端**：每记录 JSON 文件。
**路径**（在 `~/.deepseek/automations/` 或 `DEEPSEEK_AUTOMATIONS_DIR` 下）：
- `{id}.json`

**Schema 常量**：
- `CURRENT_AUTOMATION_SCHEMA_VERSION: u32 = 1`

### 1.6 `crates/tui/src/audit.rs` — JSONL 审计日志

**后端**：每个事件后 fsync 的仅附加 JSONL。
**路径**：`~/.deepseek/audit.log`
**Schema**：无版本字段 —— 每行是一个 `{"ts", "event", "details"}` blob。

### 1.7 问题摘要

| 区域 | 后端 | Schema 版本 | 写入策略 | 可查询性 |
|------|---------|---------------|----------------|-------------|
| state (threads/messages/jobs) | SQLite | 隐式 | 直接 SQL | SQL |
| sessions | JSON 文件 | v1 | 原子重命名 | 文件扫描 |
| runtime threads/turns/items | JSON 文件 | v2 | 原子重命名 | 文件扫描 |
| runtime events | JSONL | v2 | 附加+fsync | 线性扫描 |
| tasks | JSON 文件 | v2 | 原子重命名 | 文件扫描 |
| automations | JSON 文件 | v1 | 原子重命名 | 文件扫描 |
| audit | JSONL | 无 | 附加+fsync | 线性扫描 |

**关键痛点**：
1. **列出**线程/会话/任务需要扫描目录并反序列化每个文件。
2. **过滤**（例如"过去 7 天内所有失败的任务"）需要全扫描。
3. **无事务一致性** —— 在保存轮次及其项目之间崩溃可能留下孤儿。
4. **事件时间线增长** —— JSONL 追加对重放是 O(n)；无索引。
5. **跨四个模块的六个不同 schema 版本常量**，每个都有相同的拒绝更新版策略。

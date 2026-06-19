# codewhale 架构

本文档为开发者和贡献者提供 codewhale 架构的概述。

当前边界说明（v0.8.6）：
- `crates/tui` 仍是 TUI、运行时 API、任务管理器和工具执行循环的实时最终用户运行时。
- 其他工作区 crate 正在逐步拆分，但它们尚不是唯一的运行时权威来源。
- LSP 子系统（`crates/tui/src/lsp/`）已完全接入引擎的后工具执行路径（`core/engine/lsp_hooks.rs`），在每次 edit_file/apply_patch/write_file 后提供内联诊断。
- Swarm agent 系统在 v0.8.5 中移除。活动子智能体 surface 是单一的 `agent` 工具；持久 RLM 会话仍可通过 `rlm_open` / `rlm_eval` / `rlm_configure` / `rlm_close` 使用。
- 活动代码库中没有模型可见的 swarm 工具残留。

## 高层概览

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Interface                          │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐  │
│  │   TUI (ratatui) │  │  One-shot Mode  │  │  Config/CLI    │  │
│  └────────┬────────┘  └────────┬────────┘  └────────┬───────┘  │
└───────────┼─────────────────────┼────────────────────┼──────────┘
            │                     │                    │
            ▼                     ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Core Engine                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Agent Loop (core/engine.rs)           │   │
│  │  ┌─────────┐  ┌─────────────┐  ┌──────────────────────┐ │   │
│  │  │ Session │  │ Turn Mgmt   │  │ Tool Orchestration   │ │   │
│  │  └─────────┘  └─────────────┘  └──────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
            │                     │                    │
            ▼                     ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Tool & Extension Layer                      │
│  ┌──────────┐  ┌──────────┐  ┌─────────┐  ┌────────────────┐   │
│  │  Tools   │  │  Skills  │  │  Hooks  │  │  MCP Servers   │   │
│  │ (shell,  │  │ (plugins)│  │ (pre/   │  │  (external)    │   │
│  │  file)   │  │          │  │  post)  │  │                │   │
│  └──────────┘  └──────────┘  └─────────┘  └────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
            │                     │                    │
            ▼                     ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Runtime API + Task Management                  │
│  ┌─────────────────────────────┐  ┌──────────────────────────┐  │
│  │ HTTP/SSE Runtime API        │  │ Persistent Task Manager  │  │
│  │ (runtime_api.rs)            │  │ (task_manager.rs)        │  │
│  └─────────────────────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
            │                     │
            ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                        LLM Layer                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              LLM Client Abstraction (llm_client.rs)       │  │
│  │  ┌─────────────────┐  ┌─────────────────────────────┐    │  │
│  │  │  DeepSeek Client │  │  Compatible Client (DeepSeek)│    │  │
│  │  │   (client.rs)   │  │       (client.rs)           │    │  │
│  │  └─────────────────┘  └─────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## 模块组织

### 入口点

- **`main.rs`** - CLI 参数解析（clap）、配置加载、入口点路由

### 核心组件

- **`core/`** - 主引擎组件
  - `engine.rs` - 引擎状态、操作处理、消息处理
  - `engine/turn_loop.rs` - 流式轮次循环和工具执行编排
  - `session.rs` - 会话状态管理
  - `turn.rs` - 基于轮次的对话处理
  - `events.rs` - 用于 UI 更新的事件系统
  - `ops.rs` - 核心操作

### 配置

- **`config.rs`** - 配置加载、profile、环境变量
- **`settings.rs`** - 运行时设置管理

### 工作区 Crates

- **`crates/tools`** - 共享工具调用原语，包括 TUI 运行时使用的工具结果/错误/能力类型。
- **`crates/agent`** - 模型/provider 注册表（ModelRegistry），用于将模型 ID 解析为 provider 端点。
- **`crates/app-server`** - 用于无头 agent 工作流的 HTTP/SSE + JSON-RPC 应用服务器传输。
- **`crates/config`** - 配置加载、profile、环境变量优先级、CLI 运行时覆盖。
- **`crates/core`** - Agent 循环、会话管理、轮次编排、容量 flow guardrails。
- **`crates/execpolicy`** - 用于工具执行决策的审批/沙箱策略引擎。
- **`crates/hooks`** - 用于预/后工具事件的生命周期钩子（stdout、jsonl、webhook）。
- **`crates/mcp`** - 用于 Model Context Protocol 工具服务器的 MCP 客户端 + stdio 服务器。
- **`crates/protocol`** - 请求/响应帧和协议类型。
- **`crates/secrets`** - 用于 API 密钥存储的 OS keyring 集成。
- **`crates/state`** - SQLite 线程/会话持久化层。

### LLM 集成

- **`client.rs`** - DeepSeek 文档化 OpenAI 兼容 Chat Completions API 的 HTTP 客户端
- **`llm_client.rs`** - 带重试逻辑的抽象 LLM 客户端 trait
- **`models.rs`** - API 请求/响应的数据结构

#### DeepSeek API 端点

DeepSeek 暴露 OpenAI 兼容端点。CLI 使用：
- `https://api.deepseek.com/beta/chat/completions` - 默认 v0.8.16 DeepSeek 模型轮次
- `https://api.deepseek.com/beta/models` - 默认 v0.8.16 实时模型发现和健康检查

`https://api.deepseek.com/v1` 被接受用于 OpenAI SDK 兼容性，并且可以显式配置以选择退出严格工具模式、聊天前缀补全和 FIM 补全等 beta 专属功能。公共 DeepSeek 文档没有为此工作流记录 Responses API 路径；引擎通过 Chat Completions 驱动轮次。

### 工具系统

- **`tools/`** - 内置工具实现
  - `mod.rs` - 工具注册表和公共类型
  - `shell.rs` - Shell 命令执行
  - `file.rs` - 文件读写操作
  - `todo.rs` - Checklist 工具加旧版 todo 别名
  - `tasks.rs` - 模型可见的持久任务、gate、后台 shell 和 PR 尝试工具
  - `github.rs` - 通过 `gh` 支持的只读 GitHub 上下文和保护评论/关闭工具
  - `automation.rs` - 通过 `AutomationManager` 的模型可见调度工具
  - `plan.rs` - 规划工具
  - `subagent.rs` - 持久子智能体会话（替换已移除的 `agent_swarm` surface）
  - `spec.rs` - 工具规格
  - `rlm.rs` - 持久递归语言模型（RLM）会话——带语义助手调用和 `var_handle` 输出支持的沙箱 Python REPL

### 扩展系统

- **`mcp.rs`** - 用于外部工具服务器的 Model Context Protocol 客户端
- **`skills.rs`** - 插件/skill 加载和执行
- **`hooks.rs`** - 带条件的预/后执行钩子

### 用户界面

- **`tui/`** - 基于 ratatui 的终端 UI 组件
  - `app.rs` - 应用程序状态和消息处理
  - `ui.rs` - 事件处理、流状态和渲染逻辑
  - `approval.rs` - 工具审批对话框
  - `clipboard.rs` - 剪贴板处理
  - `streaming.rs` - 流式文本收集器

- **`ui.rs`** - 旧版/简单 UI 工具

### LSP 集成

- **`lsp/`** - 后编辑诊断注入 (#136)
  - `mod.rs` - `LspManager` — 懒加载每语言传输池 + 配置
  - `client.rs` - `StdioLspTransport` — 通过 stdio 的 JSON-RPC，带 `didOpen`/`didChange`/`publishDiagnostics`
  - `diagnostics.rs` - 诊断类型、严重性和 HTML 块渲染器
  - `registry.rs` - 语言检测和默认服务器映射（rust-analyzer、pyright、gopls、clangd、typescript-language-server、jdtls、vue-language-server）
  - 通过 `core/engine/lsp_hooks.rs` 接入引擎——在每次成功编辑后调用

### 安全

- **`sandbox/`** - 平台沙箱策略准备和拒绝报告
  - `mod.rs` - 沙箱类型定义
  - `policy.rs` - 沙箱策略配置
  - `seatbelt.rs` - macOS Seatbelt 配置文件生成
  - `landlock.rs` - Linux Landlock 检测和未来助手契约
  - `windows.rs` - Windows 助手契约；在 Job Object 进程包含助手存在之前不公开

### 工具

- **`utils.rs`** - 常用工具
- **`logging.rs`** - 日志基础设施
- **`compaction.rs`** - 长期对话的上下文压缩
- **`purge.rs`** - Agent 驱动的上下文清理（手术式消息移除/重写）
- **`pricing.rs`** - 成本估算
- **`prompts.rs`** - 系统提示模板
- **`project_doc.rs`** - 项目文档处理
- **`session.rs`** - 会话序列化
- **`runtime_api.rs`** - HTTP/SSE 运行时 API（`codewhale serve --http`）
- **`runtime_threads.rs`** - 持久线程/轮次/项目存储 + 可重放事件时间线
- **`task_manager.rs`** - 持久队列、工作器池、任务时间线和工件

## 数据流

### 交互式会话

1. TUI 接收用户输入
2. 输入由 `core/engine.rs` 处理
3. 消息通过 `llm_client.rs` 发送到 LLM
4. 响应在 `client.rs` 中流式传输回来并解析
5. 工具调用被提取并通过 `tools/` 执行
6. 钩子在工具执行前后触发
7. 结果聚合并发送回 LLM
8. 最终响应在 TUI 中渲染

### 崩溃恢复 + 离线队列

1. 发送用户输入之前，TUI 将检查点快照写入 `~/.codewhale/sessions/checkpoints/latest.json`
2. 启动默认保持全新；通过 `--resume`/`--continue`（或在 TUI 中 `Ctrl+R`）显式恢复之前的会话
3. 降级/离线时，新提示在内存中排队并镜像到 `~/.codewhale/sessions/checkpoints/offline_queue.json`
4. 队列编辑（`/queue ...`）持续持久化，以便草稿和排队提示在重启后存活
5. 成功的轮次完成清除活动检查点并写入持久会话快照
6. Agent/Yolo 轮次还在 `~/.codewhale/snapshots/<project_hash>/<worktree_hash>/.git` 下进行前/后轮次 side-git 工作区快照；`/restore N` 和 `revert_turn` 在不改变对话历史或您的 `.git` 的情况下恢复文件状态

### 工具执行

1. LLM 通过 `tool_use` 内容块请求工具
2. 工具注册表查找处理程序
3. 预执行钩子运行
4. 需要时请求审批（非 yolo 模式）
5. 工具执行（可能在 macOS 上沙箱化）
6. 后执行钩子运行
7. 结果元数据保留在运行时项目记录上
8. **LSP 后编辑钩子**（v0.8.6）：如果工具是 `edit_file`/`apply_patch`/`write_file` 且 LSP 启用，引擎运行 `run_post_edit_lsp_hook()` 收集诊断
9. **诊断刷新**（v0.8.6）：在下一个 API 请求之前，`flush_pending_lsp_diagnostics()` 将收集的错误作为合成用户消息注入
10. 结果返回到 agent 循环

### 后台任务

1. 客户端将任务加入队列（`/task add ...` 或 `POST /v1/tasks`）
2. `task_manager.rs` 在 `~/.codewhale/tasks` 下持久化任务 + 队列条目
3. 工作器拾取排队任务（有限池），转换为 `running`
4. 任务创建/使用运行时线程并开始运行时轮次
5. `runtime_threads.rs` 持久化线程/轮次/项目记录 + 单调事件序列
6. 时间线/工具摘要/工件引用持续增量持久化
7. 检查单状态、verifier gate、PR 尝试和保护 GitHub 事件从工具元数据应用到活动任务
8. 最终状态（`completed|failed|canceled`）是持久化的且可通过 TUI/API 查询

模型可见的持久任务工具是此同一管理器的 surface。它们不引入并行工作系统：`task_create` 将普通任务加入队列，`checklist_*` 更新任务本地进度，`task_gate_run` 和完成的 `task_shell_wait` 附加验证证据，自动化运行将普通持久任务加入队列。

### 运行时线程/轮次时间线

1. API/TUI 创建或恢复线程（`/v1/threads*`）
2. 线程上的轮次开始（`/v1/threads/{id}/turns`）
3. 引擎事件映射到项目生命周期事件（`item.started|item.delta|item.completed`）
4. 中断/引导操作仅应用于活动轮次
5. 压缩（自动/手动）作为 `context_compaction` 项目生命周期发出
6. 清理（agent 驱动）作为 `context_purge` 项目生命周期发出
7. 客户端重放历史并用 `/v1/threads/{id}/events?since_seq=<n>` 恢复

### 持久 Schema Gates

- `session_manager.rs`、`runtime_threads.rs` 和 `task_manager.rs` 在持久化记录上嵌入 `schema_version`。
- 加载时，较新的 schema 版本会被拒绝并显示明确错误，而不是静默截断/覆盖数据。
- 这允许安全的向前迁移，并防止二进制文件和存储状态不同步时损坏。

## 扩展点

### 添加新工具

1. 在 `tools/` 创建处理程序
2. 在 `tools/registry.rs` 注册
3. 添加工具规格（名称、描述、输入 schema）

### 添加 MCP 服务器

1. 在 `~/.codewhale/mcp.json` 配置
2. 服务器在启动时自动发现
3. 工具自动暴露给 LLM

### 创建 Skill

1. 用 `SKILL.md` 创建 skill 目录
2. 定义 skill 提示和可选脚本
3. 放置在 `~/.codewhale/skills/`

### 添加钩子

在 `~/.codewhale/config.toml` 中配置：

```toml
[[hooks]]
event = "tool_call_before"
command = "echo 'Running tool: $TOOL_NAME'"
```

## 关键设计决策

1. **流式优先**：所有 LLM 响应都流式传输以提高响应性
2. **工具安全**：非 YOLO 模式需要破坏性操作的审批，包括有副作用的 MCP 工具
3. **可扩展性**：MCP、skills 和钩子允许在不更改代码的情况下进行自定义
4. **跨平台**：核心适用于 Linux/macOS/Windows。沙箱保证是平台特定的：macOS Seatbelt 是活动策略路径；Linux 和 Windows 在助手强制执行之前不应被视为完整 OS 沙箱。
5. **最小依赖**：谨慎选择依赖以提高构建速度
6. **本地优先运行时 API**：HTTP/SSE 端点用于受信任的本地主机访问，今天由 `crates/tui` 运行时提供服务

## 配置文件

- `~/.codewhale/config.toml` - 主配置（`~/.deepseek/config.toml` 仍作为旧版回退被读取）
- `/etc/deepseek/managed_config.toml` - 可选托管默认值层（Unix）
- `/etc/deepseek/requirements.toml` - 可选允许策略约束（Unix）
- `~/.codewhale/mcp.json` - MCP 服务器配置
- `~/.codewhale/skills/` - 用户 skills 目录

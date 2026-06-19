# 工具 surface

为什么是这些特定的工具，为什么这样分组，以及每个工具如何被选择而不是可用的 shell 等价物。这是 `crates/tui/src/prompts/agent.txt` 的配套文档。

## 设计立场

- **每当专用工具返回结构化输出时，优先使用专用工具而不是 `exec_shell`。** Bash 转义容易出错，平台行为各不相同（GNU vs BSD `grep`、`rg` 并非总是安装）。结构化输出也解放了模型不必重新解析自由格式文本。
- **`exec_shell` 用于其他一切。** 构建、测试、格式化、lint、临时命令、任何平台特定的东西。我们不尝试包装长尾。
- **删除不能击败其 shell 等价物的工具。** 同一支持操作的两个工具别名是一个模型陷阱——LLM 会在它们之间交替，缓存命中率受到影响。

## 当前 surface（v0.8.49）

### 文件操作

| 工具 | 领域 |
|---|---|
| `read_file` | 读取 UTF-8 文件。PDF 通过捆绑的纯 Rust 提取器自动提取（无需 Poppler 安装）；`pages: "1-5"` 切片大型文档。 |
| `list_dir` | 结构化、gitignore 感知的列表。优先于 `exec_shell("ls")`。 |
| `write_file` | 创建或覆盖文件。 |
| `edit_file` | 在单个文件内进行搜索和替换。比完全重写更便宜。 |
| `apply_patch` | 应用统一 diff。多 hunk 编辑的正确工具。 |
| `retrieve_tool_result` | 读取先前大型工具输出的摘要或切片，这些输出被溢出到 `~/.codewhale/tool_outputs/`；使用 `summary`、`head`、`tail`、`lines` 或 `query` 而不是重放整个结果。 |
| `handle_read` | 从实时工具环境持有的 `var_handle` 载荷中读取有界限的投影。这是 RLM 会话、子智能体对话记录和其他大型符号载荷的基础。 |

### 搜索

| 工具 | 领域 |
|---|---|
| `grep_files` | 在工作区内用正则表达式搜索文件内容；结构化匹配 + 上下文行。纯 Rust（`regex` crate），无 `rg`/`grep` shell-out。 |
| `file_search` | 模糊匹配文件名（不是内容）。当您大致知道名称时使用。 |
| `web_search` | 默认使用 DuckDuckGo，回退到 Bing；可在配置中选择 Bing、Tavily、Bocha、Metaso 和百度。排名片段 + `ref_id` 用于引用。 |
| `fetch_url` | 对已知 URL 进行直接 HTTP GET。当链接已知的比 `web_search` 快。HTML 默认剥离为文本。 |

### Shell

Shell 工具仅在活动会话或 profile 启用 shell 访问时出现在模型可见的工具目录中。在 Agent 模式中，这通常意味着 `allow_shell = true`；YOLO 自动启用 shell 访问。Plan 模式保持 shell 执行关闭。

| 工具 | 领域 |
|---|---|
| `exec_shell` | 运行 shell 命令。前台运行可取消，但仅用于有界命令；超时杀死进程并返回后台重运行提示。 |
| `exec_shell_wait` | 轮询后台任务以获取增量输出。取消轮次停止等待而不杀死任务。 |
| `exec_shell_interact` | 向运行中的后台任务发送 stdin 并读取增量输出。 |
| `exec_shell_cancel` | 按 ID 取消一个正在运行的后台 shell 任务，或当显式请求时取消所有正在运行的后台 shell 任务。 |
| `task_shell_start` | 在后台启动长时间运行的命令并立即返回。优先于前台 shell 运行诊断、测试、搜索和可能运行数分钟的服务器。 |
| `task_shell_wait` | 轮询后台命令。如果在完成后提供 `gate`，则在活动持久任务上记录结构化 gate 证据。 |

当前台 shell 命令超时时，进程不会静默继续。工具结果告诉模型用 `task_shell_start` 或带 `background = true` 的 `exec_shell` 重运行长时间工作，然后用 `task_shell_wait` 或 `exec_shell_wait` 轮询。

交互式 shell 作业也通过 `/jobs` 可见。TUI 作业中心由与 `exec_shell`/`task_shell_start` 相同的 shell 管理器提供，显示命令、cwd、经过时间、状态、输出尾部、进程本地 shell ID 以及可用的链接持久任务 ID。`/jobs show`、`/jobs poll`、`/jobs wait`、`/jobs stdin` 和 `/jobs cancel` 为实时作业提供检查、轮询、stdin 和取消控制。作业是进程本地的；重启后，实时进程状态不会重新附加，任何记住的脱离条目必须标记为陈旧而不是呈现为实时进程。

Shell 权限策略由 `crates/execpolicy` 评估。拒绝前缀在信任前缀之前检查，无论层如何都阻止匹配命令。信任前缀仅在允许信任快捷方式的模式中跳过审批。类型化 ask 记录当前是狭窄的基础：当一个在 `AskForApproval::Never` 下匹配时，命令被拒绝，因为运行时无法询问用户；否则现有允许/拒绝行为不变。TUI 运行时从兄弟 `permissions.toml` 文件加载仅 ask 的记录，并在 Auto/session 审批快捷方式之前应用匹配的 `exec_shell` 命令 ask 规则。

### MCP 管理器和命令面板发现

MCP 服务器配置通过 `/mcp` 和 `/config` 中的 `mcp_config_path` 行在 TUI 中 surface。`/mcp` 显示解析的配置路径、服务器启用/禁用状态、传输、命令或 URL、超时、连接错误以及发现的工具/资源/提示。它支持 init、add、enable、disable、remove、validate 和 reload/reconnect 的窄管理器操作。配置编辑立即写入，但模型可见的 MCP 工具池在编辑后需要重启。

命令面板包括按服务器分组的 MCP 条目。禁用和失败的服务器保持可见，发现的工具/提示使用展示给模型的运行时名称，如 `mcp_<server>_<tool>`。

### Git / 诊断 / 测试

| 工具 | 领域 |
|---|---|
| `git_status` | 检查仓库状态而不运行 shell。 |
| `git_diff` | 检查工作树或暂存区的 diff。 |
| `diagnostics` | 在一次调用中获取工作区、git、沙箱和工具链信息。 |
| `run_tests` | 带可选参数的 `cargo test`。 |
| `run_verifiers` | 在检测到的 Rust、Node、Python 和 Go 项目中并行运行独立的验证器 gate，带可选自定义 `program` + `args` gate 用于其他生态系统。 |

### 任务管理和持久工作

| 工具 | 领域 |
|---|---|
| `update_plan` | 复杂多阶段工作的高级策略元数据；将 `checklist_write` 保持为主要进度 surface。 |
| `task_create` | 通过 `TaskManager` 创建/加入持久后台任务的队列。这是长时间运行 agent 工作的真实可执行工作对象。 |
| `task_list` | 列出带有状态和链接运行时 ID 的持久任务。 |
| `task_read` | 读取持久任务详情：线程/轮次链接、时间线、checklist、gate、工件、PR 尝试、GitHub 事件。 |
| `task_cancel` | 取消排队的或正在运行的持久任务。需要审批。 |
| `checklist_write` | 活动线程/任务下的粒度进度。Checklist 状态从属于持久任务。 |
| `checklist_add` / `checklist_update` / `checklist_list` | 单项目 checklist 操作。 |
| `note` | 一次性的重要事实。 |

旧版 `todo_write`、`todo_add`、`todo_update` 和 `todo_list` 名称是保存的对话记录重放的隐藏兼容别名。它们仍然可通过确切名称调用，但它们不属于模型可见目录；兼容性结果包括 `_deprecation.use_instead = checklist_*` 和 `_deprecation.removed_in = 0.9.0`。

`update_plan` 接受旧版形状（`explanation` 加 `plan` 步骤）和更丰富的 PlanArtifact 形状用于 Plan 模式审阅。更丰富的字段是可选的，仅在有证据支持时才应填充：`title`、`objective`、`context_summary`、`sources_used`、`critical_files`、`constraints`、`recommended_approach`、`verification_plan`、`risks_and_unknowns` 和 `handoff_packet`。对话记录卡片、Plan 模式确认提示、`/relay` 和 fork-state 交接都渲染相同的工件，以便计划可以被审阅、接受、修订、重放或委托而不丢失其源上下文。

策略元数据和 checklist 工作是一个 Work surface。将 `update_plan` 视为阶段上下文和排序意图，而 `checklist_*` 保持计数任务账本。当两者都存在时，UI 投影应将策略围绕 checklist 分组，而不是为同一运行显示两个同级 checklist/进度系统。

### 验证 gate 和工件

| 工具 | 领域 |
|---|---|
| `task_gate_run` | 运行已批准的验证命令并将结构化证据附加到活动持久任务：命令、cwd、退出码、持续时间、分类、摘要和日志工件。 |

大型日志和命令输出应该是带有对话记录中紧凑摘要的工件。`task_gate_run` 为活动持久任务自动处理此。

子智能体运行通过 `agent` 暴露紧凑运行收据：`run_id`、`follow_up`、`takeover`、`artifacts`、`usage`、`verification` 和 `worker_record`。使用量在工作者级 token 记账可用之前标记为 `unknown`，验证在单独 gate 或工件证明声明之前是 `self_report_only`。

### GitHub 上下文和受保护的写入

| 工具 | 领域 |
|---|---|
| `github_issue_context` | 通过 `gh issue view` 进行只读 issue 上下文；大型 body 在可能时成为任务工件。 |
| `github_pr_context` | 通过 `gh pr view` 进行只读 PR 上下文；可选通过 `gh pr diff --patch` 捕获 diff；大型 body/diff 在可能时成为任务工件。 |
| `github_comment` | 需要审批的 issue/PR 评论，带结构化证据。 |
| `github_close_issue` | 需要审批的 issue 关闭。需要非空的接受标准和证据；除非明确允许，否则拒绝脏工作树。切勿用于 PR。 |
| `github_close_pr` | 需要审批的 PR 关闭。需要与 issue 关闭相同的结构化证据，并在工具输出/审计记录中保持 PR 措辞。 |

### PR 尝试

| 工具 | 领域 |
|---|---|
| `pr_attempt_record` | 将当前 git diff 捕获为尝试元数据加上持久任务上的补丁工件。 |
| `pr_attempt_list` | 列出记录在任务上的尝试。 |
| `pr_attempt_read` | 检查一个记录尝试及其工件引用。 |
| `pr_attempt_preflight` | 对尝试补丁运行 `git apply --check`。无工作树变更。 |

### 自动化

| 工具 | 领域 |
|---|---|
| `automation_create` | 创建调度自动化。需要审批。 |
| `automation_list` / `automation_read` | 检查持久自动化和最近运行。 |
| `automation_update` | 更新提示、调度、cwd 或状态。需要审批。 |
| `automation_pause` / `automation_resume` / `automation_delete` | 生命周期控制。需要审批。 |
| `automation_run` | 现在运行自动化；运行将普通持久任务加入队列。需要审批。 |

### 子智能体

v0.8.33 开始将大型工具输出移向符号句柄：工具返回小的 `var_handle` 对象，`handle_read` 从支持环境检索有界限的切片、计数或 JSON 投影。这保持父对话记录小，同时保留到完整载荷的恢复路径。

活动模型面向的子智能体 surface 有意很小：

| 工具 | 领域 |
|---|---|
| `agent` | 启动一个聚焦的子级运行。在父级可以保持协调时返回 agent id、紧凑收据和对话记录句柄。 |

委托协议见 `agent.txt`，角色分类学见 [`SUBAGENTS.md`](SUBAGENTS.md)（`general` / `explore` / `plan` / `review` / `implementer` / `verifier` / `custom`）。

`agent` 默认开始新的子对话。传递 `fork_context: true` 当子级应从父级当前请求前缀继续时。

## 模型应如何选择工具

### 文件操作

1. **读取文件** → `read_file`（结构化输出，自动处理 PDF）
2. **列出目录** → `list_dir`（gitignore 感知，结构化）
3. **写入新文件或覆盖** → `write_file`
4. **编辑现有文件** → `edit_file`（搜索替换，比完全重写便宜）
5. **应用补丁** → `apply_patch`（多 hunk 编辑）
6. **读取大型工具输出** → `retrieve_tool_result`（溢出到磁盘的输出）

### 搜索

1. **搜索文件内容** → `grep_files`（纯 Rust，无需外部工具）
2. **查找文件名** → `file_search`（模糊匹配）
3. **网络搜索** → `web_search`（DuckDuckGo/Bing/其他）
4. **获取已知 URL** → `fetch_url`（比 web_search 快）

### Shell

1. **短命令** → `exec_shell`（有界超时，可取消）
2. **长时间运行的命令** → `task_shell_start`（后台运行）
3. **轮询后台任务** → `task_shell_wait`
4. **交互式 shell** → `exec_shell_interact`

### Git

1. **检查状态** → `git_status`（无需 shell）
2. **查看 diff** → `git_diff`
3. **诊断** → `diagnostics`

### 测试

1. **运行测试** → `run_tests`（`cargo test`）
2. **运行验证器** → `run_verifiers`（多语言支持）

### 任务

1. **创建任务** → `task_create`
2. **更新进度** → `checklist_write`
3. **列出任务** → `task_list`

### GitHub

1. **查看 issue** → `github_issue_context`
2. **查看 PR** → `github_pr_context`
3. **评论** → `github_comment`
4. **关闭** → `github_close_issue` / `github_close_pr`

## 何时使用 `exec_shell` 而不是专用工具

在以下情况下使用 `exec_shell`：

- 命令没有专用工具
- 平台特定的行为（GNU vs BSD）
- 需要管道或复杂重定向
- 临时命令
- 构建、测试、lint 命令

在以下情况下使用专用工具：

- 专用工具返回结构化输出
- 需要更好的错误处理
- 避免 shell 转义问题

# 模式与审批

codewhale 有两个相关概念：

- **TUI 模式**：您所处的可见交互类型（Plan/Agent/YOLO）。
- **审批模式**：UI 在执行工具前请求确认的激进程度。
- **WhaleFlow 覆盖层**：可选的长期运行工作流编排，当任务需要多个协调的工作器时，可以在任何 TUI 模式之上运行。

模型选择是独立的。`--model auto` 和 `/model auto` 将每轮路由到具体的模型和思考级别；它们不是 TUI 模式，也不属于 `Tab` 循环。

WhaleFlow 也独立于 `Tab` 模式循环。它是用于可重复工作流和 Fleet 工作器的可见持续工作层。高扇出 swarm 式工作流在 v0.8.61 中仍受限，直到它通过持久的 Fleet 支持的工作器而不是仅提示的子智能体扇出进行路由。活动模式仍控制权限；WhaleFlow 控制大型任务是否被规划为具有自己进度视图的可恢复工作流。

## TUI 模式

按 `Tab` 完成作曲家菜单，在轮次运行时将草稿排队为下一轮后续，同时在作曲家空闲时循环切换可见模式：**Plan → Agent → YOLO → Plan**。
按 `Shift+Tab` 循环切换推理努力程度。
运行 `/mode` 打开模式选择器，或直接用 `/mode agent`、`/mode plan`、`/mode yolo`、`/mode 1`、`/mode 2` 或 `/mode 3` 切换。

- **Plan**：设计优先的提示。只读调查工具保持可用；shell 和补丁执行保持关闭。当您想深入思考并生成计划供人类（您自己稍后或审阅者）审阅时使用此模式。
- **Agent**：多步骤工具使用。Shell 执行（`exec_shell`、`task_shell_start`、`task_shell_wait`）需要配置中 `allow_shell = true`；审批提示为每次调用加门禁。文件写入允许而无提示。
- **YOLO**：启用 shell + 信任模式并自动批准所有工具。仅在受信任的仓库中使用。

### 按模式的工具可用性

| 工具系列 | Plan | Agent | YOLO |
|:---|:---:|:---:|:---:|
| 只读文件、搜索和诊断工具 | yes | yes | yes |
| 文件写入和补丁工具 | no | yes | yes |
| Shell 工具（`exec_shell`、`task_shell_start`、等待、交互、取消）| no | 需审批，当 `allow_shell = true` | yes |
| 付费或外部服务工具 | 需审批 | 需审批 | 自动批准 |
| 访问工作区根目录之外 | no | 仅在信任模式时 | yes |

如果 Agent 模式下模型的工具目录中缺少 shell 工具，先检查 `allow_shell`。该设置可来自活动配置/profile 或运行时会话。YOLO 将 shell 访问与信任模式和自动批准一起开启，这就是 shell 命令在 Agent 模式目录未列出时可能仍能工作的原因。

所有有操作能力的模式都可访问通过 `rlm_open`、`rlm_eval`、`rlm_configure` 和 `rlm_close` 的持久 RLM 会话。在 RLM Python REPL 内部，`sub_query_batch` 会并行发出 1-16 个廉价的子调用，固定到 `deepseek-v4-flash`。当工作太大或太重复以至于不适合父对话记录时，模型会使用它。

快速的 `deepseek-v4-flash` / 思考关闭路径在产品语言中称为 Fin。Fin 是路由、摘要、廉价子调用和协调工作的接缝；它不改变审批行为。

`/goal` 设置带有可选 token 预算的会话目标，并使活动目标保持可见作为 Work 上下文。`/goal pause` 停止目标延续而不改变目标，`/goal resume` 恢复并将目标发送回轮次，`/goal complete` 标记为完成，`/goal blocked` 标记为阻塞，`/goal clear` 移除目标。目标状态不改变活动 TUI 模式、审批模式或模型路由。这与 `--model auto` 分开，后者仅控制模型和思考选择。

WhaleFlow 建立在同一分离基础上：目标可以要求 agent 继续工作，而 WhaleFlow 提供用于大扇出的可重复工作流/进度界面。在 UI 中，WhaleFlow 运行应显示为在主屏幕上的覆盖层，而不是 Agent、Plan 和 YOLO 之外的第四种模式。

App-server 客户端可以用 `thread/goal/set` 持久化线程范围的目标，用 `thread/goal/get` 读取，用 `thread/goal/clear` 清除。该持久化记录带有 `active`、`paused`、`blocked`、`usage_limited`、`budget_limited` 或 `complete` 状态，以及需要线程恢复语义的客户端的 token/时间记账字段。

## 兼容性说明

- 带有 `default_mode = "normal"` 的旧设置文件仍加载为 `agent`；保存时会重写为规范化值。

## Escape 键行为

`Esc` 是取消栈，而不是模式切换。

- 首先关闭斜杠菜单或临时 UI。
- 如果轮次正在运行，则取消活动请求。
- 如果作曲家为空，则丢弃排队的草稿。
- 如果有文本，则清除当前输入。
- 否则为空操作。

## 审批模式

您可以在运行时覆盖审批行为：

```text
/config
# 编辑 approval_mode 行为：suggest | auto | never
```

旧版说明：`/set approval_mode ...` 已停用，改用 `/config`。

- `suggest`（默认）：使用按模式规则。
- `auto`：自动批准所有工具（类似于 YOLO 审批行为，但不强制 YOLO 模式）。
- `never`：阻止任何被认为不安全/只读的工具之外的工具。

## 小屏幕状态行为

当终端高度受限时，状态区域首先压缩，以便 header/chat/composer/footer 保持可见：

- 加载和排队状态行按可用高度分配预算。
- 当完整预览不适合时，排队预览会折叠为紧凑摘要。
- `/queue` 工作流保持可用；紧凑状态仅影响渲染密度。

## 工作区边界和信任模式

默认情况下，文件工具仅限于 `--workspace` 目录。启用信任模式以允许在 工作区之外访问文件：

```text
/trust
```

YOLO 模式自动启用信任模式。

## MCP 行为

MCP 工具暴露为 `mcp_<server>_<tool>`，并使用与内置工具相同的审批流程。只读 MCP 助手可能在建议性审批模式下自动运行；有副作用可能的 MCP 工具需要审批。

见 `MCP.md`。

## 相关 CLI 标志

运行 `codewhale --help` 获取权威列表。常用标志：

- `-p, --prompt <TEXT>`：一次性提示模式（打印并退出）
- `codewhale exec --auto --output-format stream-json <PROMPT>`：运行工具支持的非交互 agent 并为 harnesses 和后端包装器发出每行一个 JSON 对象
- `codewhale exec --resume <ID|PREFIX> <PROMPT>` / `--session-id <ID|PREFIX>`：非交互地继续保存的会话
- `codewhale exec --continue <PROMPT>`：继续此工作区最近的保存会话
- `codewhale swebench run --instance-id <ID> --issue-file <PATH>`：在单个 SWE-bench 任务上运行工具支持的 agent 并写入/更新预测 JSONL 行
- `codewhale fork <ID|PREFIX>` / `codewhale fork --last`：将保存的会话复制为新的兄弟会话；分支会话保留添加性父会话元数据，并在会话列表中显示该 lineage
- `--model <MODEL>`：当使用 `codewhale` 门面时，向 TUI 转发 DeepSeek 模型覆盖
- `--workspace <DIR>`：文件工具的工作区根目录
- `--yolo`：以 YOLO 模式启动
- `-r, --resume <ID|PREFIX|latest>`：恢复保存的会话
- `-c, --continue`：恢复此工作区最近的会话
- `--max-subagents <N>`：限制为 `1..=20`
- `--mouse-capture` / `--no-mouse-capture`：选择加入或退出内部鼠标滚动、对话记录选择、右键上下文操作和对话记录滚动条拖动。鼠标捕获在非 Windows 终端和 Windows Terminal/ConEmu/Cmder 上默认启用，这样拖动选择只复制对话记录文本，从段落中移除视觉换列换行符，并保持在对话记录窗格范围内；拖动时按住 Shift 或使用 `--no-mouse-capture` 进行原始终端选择。它在传统 Windows 控制台（CMD 不带 `WT_SESSION` / `ConEmuPID`）和 JetBrains JediTerm——PyCharm/IDEA/CLion/etc.——中默认关闭，因为在这些环境中终端宣传鼠标支持但将 SGR 鼠标事件作为原始文本转发 (#878, #898)。在任何默认关闭的地方使用 `--mouse-capture` 选择加入。原始终端选择可以跨越右侧边栏并包含视觉换行，因为选择归终端所有，而不是 TUI (#898)。
- `--profile <NAME>`：选择配置 profile
- `--config <PATH>`：配置文件路径
- `-v, --verbose`：详细日志

## 分支和回滚

DeepSeek-TUI 有三个相关但有意分离的恢复路径：

- `codewhale fork <ID>` 从现有保存对话创建新保存会话并记录源会话 ID。这是不覆盖原始会话而探索不同答案路径的安全方式。
- Esc-Esc 回退将实时对话记录倒带到之前的用户提示并将该提示恢复到作曲家进行编辑。
- `/restore` 和 `revert_turn` 工具从 side-git 快照恢复工作区文件。`/restore list [N]` 在选择回滚点之前列出更多快照选项。它们不重写对话历史。

Pi 风格的文件中树浏览器是更大的 UI/数据模型项目。v0.8.40 发布了有界的 fork/backtrack 原语和显式 lineage 元数据。

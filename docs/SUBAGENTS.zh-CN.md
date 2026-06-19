# 子智能体

子智能体是嵌套工作器分配的用户面向术语：父级通过 `agent` 启动聚焦角色（`explore`、`review`、`implementer`、`verifier`、...），在工作器运行时获取返回的 `agent_id` 和对话记录句柄。

在架构上，子智能体不应成为第二个执行子层。持久原语是 [`AGENT_RUNTIME.md`](AGENT_RUNTIME.md) 中描述的 fleet 支持的工作器运行：重试、终端状态、收据、工件引用、检查和重启行为属于那里。模型面向的启动器是单一的 `agent` 工具，脱离的工作应收敛到与 Agent Fleet 相同的生命周期。

当前的 `agent` 实现委托给持久的子智能体运行时，同时该迁移完成。它仍然可用于会话内短期委托，但如果子级在等效的 fleet 工作器会从账本重试时因临时 provider 超时而失败，这是运行时统一差距。对于必须容忍 provider 波动、进程重启、睡眠或远程执行的工作，首选 Fleet 或 WhaleFlow 支持的 fleet 运行。

子智能体默认继承父级的工具注册表，但子智能体是叶工作器：它们不接收 `agent` 或嵌套生命周期工具。`agent` 启动脱离的后台工作：取消父轮次会停止父等待路径，但不会杀死已打开的子运行。

本文档涵盖角色分类学和当前兼容性控制。活动编排层是 `agent`；见 `crates/tui/src/prompts/constitution.md" 子智能体策略"和内联工具描述。

## 角色分类学

`agent` 上的 `type` 字段选择子级的系统提示姿态（`agent_type` 作为兼容性别名被接受）。每个角色都是对工作的不同立场——不仅仅是不同的标签。

## 维护者姿态

子智能体帮助 CodeWhale 更快前进，但父级 agent 仍拥有维护者决策。使用子级收集证据、审阅补丁和运行验证，同时保持 [`AGENT_ETHOS.md`](AGENT_ETHOS.md) 中的社区姿态：issues 是开放接收，PR 门是审查负载控制，收获的工作需要明确的贡献者积分。

当子级审阅社区工作时，父级仍应在合并、收获、关闭或推迟之前检查 PR 差异、linked issues、测试和 CI。子智能体的结果是一个工作集，而不是维护者职责的替代品。

| 角色 | 立场 | 写入？| Shell 姿态 | 典型用途 |
|---------------|----------------------------------------|---------|---------------|----------------------------------------------|
| `general` | 灵活的；做父级说的任何事 | yes | yes | 默认值；多步骤任务 |
| `explore` | 只读；快速映射相关代码 | no | 只读 | "找到 `Foo` 的每个调用站点" |
| `plan` | 分析并产生策略 | 最少 | 最少 | "设计迁移；不要执行" |
| `review` | 带严重性分数的读和评级 | no | 只读 | "审计此 PR 的 bug" |
| `implementer` | 用最小编辑落地特定变更 | yes | yes | "重写 `bar.rs::Foo::bar` 做 X" |
| `verifier` | 运行测试/验证，报告结果 | no | 测试聚焦 | "运行 cargo test --workspace，报告" |
| `custom` | 显式窄工具允许列表 | 取决于 | 取决于 | 带手动挑选工具的锁定调度 |

每个角色的完整系统提示位于 `crates/tui/src/tools/subagent/mod.rs`（搜索 `*_AGENT_PROMPT`）。当子级启动时，提示前缀自动加载；父级的分配提示成为第一轮的用户消息。

## 上下文分叉

`agent` 默认从全新开始：子级获得其角色提示加上您传递的任务。当子级应从父级的当前请求前缀继续时，使用 `fork_context: true`。在分叉模式下，运行时在可用时保持父级预填充/提示前缀字节相同，追加结构化状态快照，然后在尾部添加子智能体角色指令和任务。这保留了 DeepSeek 前缀缓存重用，同时为子级提供继续、审阅、摘要或压缩工作所需的上下文。

对于独立探索使用新会话。当任务依赖于父级对话记录中已有的决策、文件、todos 或计划状态时，使用分叉会话。

## 委托简报

父级应传递紧凑简报而不是松散段落。当前模型面向的 `agent` 工具仍接受单个 `prompt` 字符串，因此将这些字段放在该字符串中：

```
QUESTION:
SCOPE:
ALREADY_KNOWN:
EFFORT: quick | medium | thorough
STOP_CONDITION:
OUTPUT: VERDICT, EVIDENCE, GAPS, NEXT
```

`explore` 简报默认为快速、只读调查。约 3-5 次工具调用足以快速探索：定向、搜索、读取决定性行，然后返回。除非证据与之矛盾，否则不要重复 `ALREADY_KNOWN` 工作。审阅和验证者简报可以花费更多调用，但应在决定性证据后停止。实施者和修复风格简报应在范围扩展前或重复失败后使用检查点，而不是小额调用上限。

好的委托提示示例：

```text
QUESTION: PR #3124 是否引入围绕 provider 路由的发布风险行为？
SCOPE: PR #3124 差异、linked issue、provider 路由测试、docs/PROVIDERS.md。
ALREADY_KNOWN: 分支是 hunter/0.8.62-glm-subagents；工作区版本保持 0.8.61。
EFFORT: medium
STOP_CONDITION: 一旦您有一个 BLOCKER/MAJOR 问题或足够证据证明没有 MAJOR+ 问题，立即返回。
OUTPUT: VERDICT、带有 file:line refs 或 PR refs 的 EVIDENCE、GAPS、NEXT。
```

```text
QUESTION: 子智能体提示在哪里组装？
SCOPE: crates/tui/src/prompts*、crates/tui/src/tools/subagent/*。
ALREADY_KNOWN: 模型面向的启动器只有 `agent`；不要寻找已删除的生命周期工具。
EFFORT: quick
STOP_CONDITION: 识别提示源文件和包装分配文本的函数后停止。
OUTPUT: VERDICT, EVIDENCE, GAPS, NEXT.
```

```text
QUESTION: 聚焦提示/子智能体测试过滤器是否有效，如果不，什么会失败？
SCOPE: cargo test -p codewhale-tui --bin codewhale-tui --locked prompt；如需要，子智能体过滤器。
ALREADY_KNOWN: 不要修复失败；捕获确切命令、退出码和第一个相关断言。
EFFORT: medium
STOP_CONDITION: 一个干净的 PASS 或一个带有命令证据的可重现失败断言后停止。
OUTPUT: VERDICT, EVIDENCE, GAPS, NEXT.
```

### 何时选择哪个角色

- **`general`** — 当任务是"做整个事情"而不是"去看看"、"设计"或"验证"时。这是正确的默认值；只有在姿态重要时才使用更具体的角色。
- **`explore`** — 当父级需要证据来决定下一步做什么时。探索者便宜且快速；为独立区域并行打开 2-3 个。
  他们应首先定向：确认项目根目录，在不熟悉的树中读取相关 `AGENTS.md`/`README.md` 指导，仅搜索可能范围，然后返回 `path:line-range` 证据而不是叙述性游览。使用的角色名是 `explore` 或 `explorer`。
- **`plan`** — 当父级有目标但没有可执行分解时。规划者编写工件（`update_plan` 行、`checklist_write` 条目）但不执行它们。
- **`review`** — 当已有变更且父级想要评级时。审阅者不打补丁——他们在发现中描述修复，以便父级可以在 verdict 为"修复它"时分派实施者。
- **`implementer`** — 当变更已指定且只需落地时。实施者保持严格范围：最小编辑，无顺路重构，握手前快速验证。
- **`verifier`** — 当父级需要对测试套件或其他验证进行权威通过/失败时。验证者不修复失败；他们捕获失败断言 + 堆栈并将修复候选置于 RISKS 下。
- **`custom`** — 仅在父级需要显式约束工具集时。通过 `allowed_tools` 字段传递允许列表；在 legacy/内部子智能体记录上；模型面向的 `agent` 工具保持公开 schema 故意小。

### 别名

模型可以用多种方式拼写每个角色：

| 规范形式 | 别名 |
|---------------|------------------------------------------------------------------|
| `general` | `worker`、`default`、`general-purpose` |
| `explore` | `explorer`、`exploration` |
| `plan` | `planning`、`planner`、`awaiter` |
| `review` | `reviewer`、`code-review`、`code_review` |
| `implementer` | `implement`、`implementation`、`builder` |
| `verifier` | `verify`、`verification`、`validator`、`tester` |
| `custom` | （无；需要显式 `allowed_tools` 数组）|

所有匹配都不区分大小写。未知值产生类型错误列出可接受集合，因此模型可以在下一轮自我纠正。

## 并发上限

默认情况下，最多 **20** 个子智能体并发运行（可通过 `~/.codewhale/config.toml` 中的 `[subagents].max_concurrent` 配置；默认值等于 20 的硬上限）。当父级达到上限时，`agent` 返回带有上限值的错误；父级应等待后台完成事件后再打开更多 agent，或询问用户。

默认情况下，每个 admitted 的子级可以立即启动——没有人为节流。如果您想要更温和的扇出，降低 `[subagents].launch_concurrency`（直接子级同时启动的数量）；超出该限制的子级**排队**等待启动槽而不是突发。`launch_concurrency` 默认为解析后的 `max_subagents` 上限。（pre-v0.8.61 的 `interactive_max_launch` 键仍作为弃用别名被接受；当两者都设置时，新键优先。）

上限只计算**运行中**的 agent——完成/失败/取消的记录持久化以供检查，但不占用槽。在进程重启后丢失其 `task_handle` 的 agent（例如从 `.codewhale/state/subagents.v1.json` 加载工作区持久化状态的）也不算入上限。

## 按角色模型 (#3018)

子级可以运行与父级不同的模型。两个配置层馈入同一覆盖映射（`[subagents.models]` 键在冲突时获胜，键不区分大小写）：

```toml
[subagents]
default_model  = "deepseek-v4-flash"   # 每个角色的回退
worker_model   = "deepseek-v4-pro"     # worker / general
explorer_model = "deepseek-v4-flash"   # explorer / explore
awaiter_model  = "deepseek-v4-flash"   # awaiter / plan
review_model   = "deepseek-v4-pro"     # review
custom_model   = "deepseek-v4-pro"     # custom

[subagents.models]
# 自由形式角色 → 模型映射；agent 接受的任何角色别名都可以。
implementation = "deepseek-v4-pro"
```

模型 ID 可以是**活动 provider 接受的任何模型**——验证是 provider 感知的，在生成时而非加载时发生。在官方 DeepSeek API 上只接受 DeepSeek id；其他每个 provider 将 id 传递给 provider API，这是权威机构。非 DeepSeek 示例：

```toml
provider = "moonshot"
model = "kimi-k2.7-code"

[subagents]
worker_model = "kimi-k2.6"
```

当应用于子路由时，模型 ID 以相同方式验证；官方 DeepSeek API 上的无效 id 会使用接受 id 列表使生成失败，而不是不透明的 provider 400。

使用 `/model auto` 时，子智能体路由也是 provider 感知的：有已知大/廉价对的 provider（DeepSeek，以及 NVIDIA NIM、OpenRouter、Novita、SiliconFlow、SGLang、vLLM 上的托管 DeepSeek 路由）在该对之间路由；没有已知廉价层的 provider（例如 Ollama、Moonshot）跳过网络路由器并在会话模型上保持子级。

## 每步 API 超时 (#1806, #1808)

每个子智能体步骤将其 DeepSeek `create_message` 调用包装在每步超时中，这样单个卡住请求就不会无限期地固定父级的完成唤醒通道。默认值是 `120` 秒，匹配旧版硬编码值。behind `agent` 背后合法超过此值的长时间思考子级（例如重型计划或审阅工作）可以在 `~/.codewhale/config.toml` 中延长超时：

```toml
[subagents]
api_timeout_secs = 900  # 15 分钟；限制为 1..=1800
```

值被限制为 `1..=1800`。`0` 和未设置保持旧版 `120` 秒默认值，因此现有安装看不到行为变化。

## 陈旧 agent 心跳 (#2614)

运行中的 agent 也跟踪管理器可见的进度。如果子级在心搏窗口停止发出进度，管理器自动取消它，释放其子智能体槽，并通过返回的对话记录句柄和持久化工作器记录保持可检查的已取消记录。默认值是 5 分钟：

```toml
[subagents]
heartbeat_timeout_secs = 300  # 限制为 30..=3600
```

有效心搏保持在 `api_timeout_secs` 之上至少 30 秒，因此配置的长时间模型请求不会在其自身请求超时触发之前被取消。

## 生命周期

每个打开的会话产生通过以下进展的记录：

```
Pending → Running → (Completed | Failed(reason) | Cancelled | Interrupted(reason))
```

当管理器检测到其 task handle 消失的 `Running` agent 时，`Interrupted` 触发——通常是在进程重启后从 `.codewhale/state/subagents.v1.json` 加载工作区持久化状态。父级可以用相同的分配打开替换会话或将中断视为终端状态。

### 会话边界 (#405)

每个 `SubAgentManager` 实例在构造时为自己分配一个新的 `session_boot_id`。每个新会话在 agent 上盖上该 id；工作区状态文件记录它以进行重启恢复。

侧边栏/状态投影默认关注当前会话 agent。不再运行的前会话 agent 被视为归档记录，以便模型不会将陈旧工作误认为实时工作。

从 pre-#405 持久化状态文件加载的记录（无 `session_boot_id` 字段）被分类为前会话，因为管理器无法将它们与当前启动匹配。

## 运行收据、后续和接管

每个兼容性子智能体在 `.codewhale/state/subagents.v1.json` 中有持久化工作器记录。该记录是子智能体通道的当前运行账本切片，直到这些通道直接由 fleet 账本支持：它存储 `run_id`、目标、角色/模型、工作区/分支、生命周期事件、工件引用、后续目标、接管目标、使用来源和验证来源。

`agent` 在顶层和内部 `worker_record` 返回带有这些字段的会话投影。正常的父级契约不是轮询：继续工作并在子级完成时消耗完成事件。如果需要审计细节，用 `handle_read` 检查返回的 `transcript_handle`。

旧版后续传递仅保留用于旧对话记录和内部恢复。如果消息已被传递，工作器记录存储有限预览和时间戳。新的模型面向流程应在子级分配不再适合时打开替换 `agent`。

工件是符号引用。对返回的 `transcript_handle` 使用 `handle_read` 获取对话记录细节，并将 `result_summary` 视为子级自我报告，除非 `verification.status` 指向单独的 gate 或收据。`usage.status` 在子智能体 token 记账连接到工作器账本之前是 `unknown`。

## 输出契约

每个子智能体产生带有五个部分的最终结果字符串，按顺序：

```
SUMMARY:    一段话；你做了什么以及发生了什么
CHANGES:    修改的文件，带一行描述；如果是只读则"None."
EVIDENCE:   path:line-range 引用和关键发现；每条一个要点
RISKS:      可能出错的地方 / 父级应仔细检查的地方
BLOCKERS:   阻止你的东西；如果干净完成则"None."
```

确切格式位于 `crates/tui/src/prompts/subagent_output_format.md`。父级将 `EVIDENCE` 读为下一轮的工作集，因此探索者和审阅者应在这里精确。

## 记忆和 `remember` 工具 (#489)

启用记忆时（`[memory] enabled = true` 或 `DEEPSEEK_MEMORY=on`），子智能体继承父级的记忆文件。它们可以通过 `remember` 工具追加持久笔记——适用于探索者发现值得跨会话携带的项目约定的场景，或验证者了解"此测试不稳定"的场景。

记忆写入作用域是用户自己的 `memory.md` 文件；它们不通过标准写入审批流程。

## 实现笔记

- 源码：`crates/tui/src/tools/subagent/mod.rs`。
- 持久化状态：`<workspace>/.codewhale/state/subagents.v1.json`。Schema 版本 `1`（向前兼容——新的可选字段使用 `#[serde(default)]`）。
- `SubAgentRuntime::background_runtime()` 从 `child_runtime()` 开始，但用新的取消令牌替换轮次作用域的子令牌，因此父轮次取消不会停止脱离的后台会话。
- `is_running` 检查忽略其 `task_handle` 为 `None` 的 agent；这避免了在并发上限中对持久化但脱离的记录进行计数 (#509)。
- `SharedSubAgentManager` 是 `Arc<RwLock<...>>`——读取路径使用读锁，因此 `/agents` 和侧边栏投影在多智能体扇出期间不会阻塞主循环 (#510)。

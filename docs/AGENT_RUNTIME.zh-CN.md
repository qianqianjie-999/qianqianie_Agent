# CodeWhale Agent 运行时——一个持久底层，熟悉的启动器

本文档解释子智能体、headless `exec` 路径和 Agent Fleet 如何关联。它的存在是因为这些已经漂移成*两个*并行的"worker"系统，修复方案是使 **fleet 支持的工作器运行** 成为持久原语。"Sub-agent"对于嵌套角色仍然是实用的产品词汇，但它不能暗示具有较弱生命周期语义的单独执行底层。它还回答了 #2972 中的开放方向问题（"多少 Claude Code 收敛是正确的？"）。

## 核心思想

运行脱离 agent 工作的恰好**一件事**：一个包装在持久工作器生命周期中的 **headless agent 运行时**。它是一个带有完整（策略控制的）工具 surface 的模型循环，可以依次通过相同生命周期委托子工作。其他一切只是*启动*那个运行时的不同方式，或者*观察*它的不同方式。

```
                         ┌───────────────────────────────┐
                         │     headless agent runtime     │
                         │  (full tools + can sub-spawn)  │
                         └───────────────────────────────┘
                            ▲             ▲             ▲
            launches │              │              │ launches
                     │              │              │
        ┌────────────┴───┐  ┌───────┴────────┐  ┌──┴───────────────────┐
        │   TUI turn     │  │ `codewhale     │  │   Agent Fleet         │
        │  (interactive, │  │   exec`        │  │  (durable: ledger,    │
        │   in-process)  │  │  (headless CLI,│  │   scheduler, SSH,     │
        │                │  │   anyone/any-  │  │   alerts) — launches   │
        │                │  │   time)        │  │   `codewhale exec`     │
        └────────────────┘  └────────────────┘  │   per worker          │
                                                 └───────────────────────┘
```

- **子智能体**是一个带有角色（`explore`、`review`、`implementer`、`verifier`、...）的*嵌套分配*的用户面向名称。它应该由与 fleet 相同的工作器运行生命周期支持。`agent` 是模型面向的启动器，而不是第二个运行时。
- **`codewhale exec`** 是 headless 前门：任何人随时可用（CI、脚本、另一个 agent）、完整工具、发出 `stream-json` 事件流，可以生成子智能体。它是带有 CLI 的*那个*运行时。
- **fleet 工作器***就是* fleet 启动和持久跟踪的 `codewhale exec` 运行——本地作为子进程，或远程作为 `ssh host … codewhale exec …`。fleet 不重新实现执行；它在*一个*运行时之上添加**编排**（持久账本、调度/租约/重试、主机传输、警报升级）。

所以"fleet vs 子智能体"不是两个类别。它是**相同的 headless 运行**：Fleet 是持久控制平面，而子智能体是嵌套工作器的角色/UX 词汇。

## 切换规则

如果脱离的 `agent` 子级在一次性 provider 超时时失败而没有重试，而等效的 fleet 工作器会重试并保留账本证据，那么切换是不完整的。将此视为 CodeWhale 运行时差距，而不是正常的"子智能体行为"。

目标规则：

- 持久的或长时间运行的工作通过 fleet 工作器生命周期；
- `agent` 应该将持久工作器运行加入队列或观察它，而不是拥有独立生命周期；
- 仅在进程内子级作为小的兼容性/延迟优化被允许，它们必须暴露与 fleet 路径相同的终端状态、重试语义、收据和检查句柄。

在产品语言中说"打开子智能体"是没问题的。在架构语言中，这意味着"用这个角色启动嵌套 fleet 工作器"。

## 为什么是这个形状（以及为什么它修复了延迟）

激励问题：生成许多进程内子智能体使 TUI 滞后，因为每个子级克隆了一个重型运行时并重建了整个工具注册表，*而且* TUI 为每个子级渲染了完整的卡片/对话记录。

调查 Claude Code、Codex 和 Kimi，保持编排器在高扇出时轻量的*不是*进程边界——所有三个都在进程内运行子智能体。它是**隔离 + 紧凑事件流**：

- 子级的对话记录**永远不会**流回父级——父级获得结果摘要和小的事件流；
- UI 渲染**计数**（`2 running / 3 done`），而不是每个工作器一个子会话；
- 每个工作器的工具 surface 直接从**角色/capability 配置文件**构建，而不是"构建所有然后过滤"。

因此，"Headless"意味着*执行不像 UI 那样塑造*——它并**不**意味着更少的能力。headless 工作器保持完整工具集并可以生成子智能体。

当工作也需要是**持久的**（在 TUI 关闭、笔记本电脑睡眠后存活）或**远程的**（SSH）时，fleet 将工作器作为 `codewhale exec` 运行在进程外。然后重型构造完全存在于另一个进程中，因此编排器保持平滑，无论扇出如何，运行在重启后存活——#3154 的日尺度自主目标。

## 一个递归轴

工作器在 `spawn_depth = 0` 运行，可以生成子级而 `spawn_depth + 1 ≤ max_spawn_depth`，因此 `N` 的预算提供 `N` 个嵌套委托级别。子智能体和 fleet 工作器共享**一个**轴，来自 `codewhale_config`：

- `DEFAULT_SPAWN_DEPTH = 3`——独立子智能体和 fleet 工作器的默认预算（因此它们不能漂移成"两个移动目标"）；
- `MAX_SPAWN_DEPTH_CEILING = 3`——每个配置值（fleet `max_spawn_depth`、`agent` 的 `max_depth`）钳制的硬上限。

根工作器即使在预算为 0 时也运行；预算控制*子*委托。默认提供至少三个嵌套级别。

## 事件词汇表

fleet 账本持久化工作器自己的事件流，而不是单独的、模拟的分类法。`codewhale exec --output-format stream-json` 发出 `{"type": "content" | "tool_use" | "tool_result" | "metadata" | "done" | "error"}` 行，映射到 fleet 账本的 `FleetWorkerEventPayload`（`RunningTool`、`Running`、`Completed`、`Failed`、…）。一个词汇表，两个 surface。

## 与 Claude Code 的收敛 (#2972)

CodeWhale 应该在**形状**上与 Claude Code 收敛，而不是品牌：

- **采用**：带有真正 CLI/SDK 前门的 headless 运行时；作为返回摘要（而不是对话记录）的隔离运行的子智能体；紧凑、事件驱动的扇出投影；capability/角色工具配置文件；skills 生态系统 (#2743)；结构化运行收据。
- **保持独特**：CodeWhale 品牌和第一类 DeepSeek/GLM/MiniMax/多 provider 支持；本地优先的 **Agent Fleet**（持久的、SSH 能力的编排）作为 CodeWhale 自己在共享运行时之上的层；WhaleFlow 作为编排覆盖层。
- **不要**为每个 surface 分叉执行语义。TUI、`agent`、`exec`、运行时 API 和 fleet 都必须驱动*相同的*运行时并观察*相同*的事件流——那里的分歧是产生"两个移动目标"的原因，本文档的存在是为了防止它。

任何新 agent surface 的试金石：*它是启动和观察一个运行时，还是发明第二个？* 只有前者被允许。

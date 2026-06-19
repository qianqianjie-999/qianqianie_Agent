# 仓库代理指导

## 现在在哪里工作（首先阅读）

- **仓库：** `Hmbown/CodeWhale`。此仓库存在于多个设备上，因此**不要**在此硬编码特定设备的检出路径 —— 在您拥有的任何本地检出中工作，并在编辑前**始终用 `git branch --show-current` 确认。**
- **活动分支：** `hunter/0.8.62-glm-subagents`（也在 `origin/hunter/0.8.62-glm-subagents`）。0.8.61 已发布；所有新工作都落在这里。
- **工作区版本在 `Cargo.toml` 中故意仍为 `0.8.61`** —— 升级到 `0.8.62` 推迟到 GLM-5.2 路由在 live Z.ai + OpenRouter 上进行端到端烟雾测试之后（见 CHANGELOG `## [Unreleased]`）。不要机会性地升级它。
- **里程碑路标：** GitHub 里程碑 `v0.8.62`（id 47）。用 `gh issue list --repo Hmbown/CodeWhale --milestone "v0.8.62" --state open` 检查 live 状态。
- **默认分支是 `main`。** 永远不要直接提交到 `main`；总是在 `hunter/0.8.62-glm-subagents` 上工作（或从中创建一个新分支以进行隔离更改）。只有当一个工作单元可审查时才向 `main` 打开 PR。
- **推送更改前始终运行：** `cargo fmt`，然后是该区域的针对性测试（`cargo test -p codewhale-tui --bins <filter>`、`cargo test -p codewhale-config`、`cargo test -p codewhale-protocol`，…）。完整 gate：`cargo test --workspace`。发布构建：`cargo build --release -p codewhale-cli -p codewhale-tui`。
- **已知套件小问题（预先存在的，不是回归）：** `config_command_allow_shell_*` 在 `~/.codewhale/settings.toml` 设置 `default_mode = "yolo"` 的机器上失败（测试不是 hermetic）；`run_verifiers_background_*` 在完整套件并行下不稳定，但在隔离运行时通过。不要将这些视为由您的更改引起的。

## 持续代理工作约定

- 每个提交一个关注点；写一个真实的提交正文。不要压缩不相关的更改。
- 作为 **WIP** 提交，除非您已实际验证了行为（构建了二进制文件、运行了测试、重现了修复）。没有证据地陈述"已修复"比诚实的 WIP 更糟糕。
- 不要重新引入已删除的机制：面向模型的子代理 surface 是**仅 `agent`**（无 `agent_open`/`agent_eval`/`agent_close`/`delegate_to_agent` 等）；无容量/一致性/运行时标签系统；无生命周期工具；无运行时提示/标签注入。`constitution.md` 是唯一的基础提示。
- 可配置的子代理深度保留。除非明确需要并解释，否则不要添加任意新限制。
- 旧交接中报告的子代理 **TUI 冻结已通过 v0.8.61 切换解决**（cap-20、persist-debounce、AgentProgress 重绘节流、ListSubAgents 合并、input-pump-off-render-thread）。主要的"阻塞 I/O 使工作池饥饿"理论已测量并**证伪**（`git rev-parse` ~10ms，18 核机器）。不要为冻结提交投机性的 `spawn_blocking` 修复。

## CodeWhale 管理

- 将社区贡献者视为合作伙伴。好的-faith PR、issue 报告、重现、日志、审查和验证评论是维护者的证据，而不是队列噪音。
- 保持 gate 温暖和 dry-run，除非 Hunter 明确批准 enforcement。Gate 副本应该清晰且尊重地引导贡献者。
- 在每个收割的 PR、issue 报告或评论中 credited。尽可能保留作者身份；否则使用 `.github/AUTHOR_MAP` 中的可映射 GitHub noreply `Co-authored-by` trailer。
- 未经 Hunter 批准，不要标记、发布、创建 GitHub Release 或推送发布工件。
- 在保持 DeepSeek 支持一流的同时使用 CodeWhale 品牌。退役遗留的 `deepseek-tui` 名称永远不应读作弃用 DeepSeek 模型或 provider 支持。
- 从代码、测试、链接的 issues、评论和检查结果审查 PR。永远不要仅从标题或标签合并、关闭、收割或延迟社区工作。
- 尊重树中的并发工作。不要 revert 或重写其他人或代理的无关编辑。

## 发布 PR 集成

- 在分类拥挤的发布队列时使用 scratch 集成分支。诸如此类的分支 `scratch/v0.8.59-pr-train-YYYYMMDD` 可以合并或 cherry-pick 许多 PR head 以快速暴露冲突、缺失测试、重复工作和隐藏耦合。
- 将 scratch 分支视为证据，而不是要交付的工件。不要从 scratch train 标记、发布或 fast-forward 发布分支。将安全解析的 hunk 或 commit 收获回发布分支，窄小、可审查的提交。
- 仅当 PR 相对于 `main` 干净、有可接受的检查且不跨越信任边界 surface 时，才首选直接 GitHub 合并。相对于 `main` 干净的 PR 仍可能与发布分支冲突；在称为 merge-ready 之前，针对实际发布 head 进行测试。
- 对于已批准的 PR，从对发布分支的 scratch 合并开始，然后决定是直接合并、带冲突解决的 cherry-pick 还是 credited 收获。维护者批准是优先信号，不是跳过审查或测试的许可。
- 收割时，保留或添加机器可读的 credited：尽可能保留原始作者，在 commit/PR 正文、changelog 或发布说明中添加 `Co-authored-by`，并在相关 issue/PR 评论中包含 `Harvested from PR #N by @handle`，以便 auto-close 工作流可以在其到达 `main` 后关闭 PR 并 credited。
- 仅在验证了相关分支上已登陆的 commit 后才关闭或更新 issues 和 PR。如果发布分支已包含等效行为，请留下明确链接到 commit 并描述任何剩余 delta 的注释。
- 对于活动发布队列，从 GitHub `v0.8.62` 里程碑开始（`gh issue list --repo Hmbown/CodeWhale --milestone "v0.8.62"`），在采取行动前刷新状态。`docs/` 下较旧的 per-version 分诊文档仅作为历史参考。

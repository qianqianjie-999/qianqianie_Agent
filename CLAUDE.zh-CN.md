# Claude 仓库指导

首先阅读 `AGENTS.md`。此文件作为在此仓库工作的基于 Claude 的代理的兼容性指令来源存在。

## 管理默认值

- 将社区 PR 和 issues 视为维护者证据。在合并、收获、关闭或延迟工作之前，检查代码、测试、链接的 issues、评论和 CI。
- 未经 Hunter 明确批准，不要标签、发布、创建 GitHub Release 或推送发布工件。
- 在保持 DeepSeek 模型/provider 一流支持以及遗留迁移关怀的同时使用 CodeWhale 品牌。
- 在适用的地方，用 authorship、`Co-authored-by`、`Harvested from PR #N by @handle` 和 changelog/发布说明保留收获工作的贡献者 credited。

## Scratch 集成分支

- 对于发布队列，从真正的着陆分支创建一次性本地分支，例如 `scratch/vX.Y.Z-pr-train-YYYYMMDD`。
- 使用 scratch 分支批量合并或 cherry-pick 候选 PR head，了解哪些冲突、测试和重叠是真实的。
- 不要交付 scratch 分支本身。它可能包含嘈杂的合并提交、部分冲突解决方案和不相关的 PR 交互。
- 在 scratch 实验之后，仅将安全结果作为窄提交或直接合并移回发布分支。保持每个最终提交可解释和可测试。
- 相对于 `main` 干净的 PR 不一定相对于发布分支干净。针对将实际接收工作的分支测试 mergeability。
- 对于已批准的 PR，将批准视为强烈的优先信号。在落地之前仍要检查差异、评论、检查结果和发布分支冲突。

## v0.8.62 发布工作

- 活动分支是 `hunter/0.8.62-glm-subagents`。此仓库存在于多个设备上，因此不要硬编码检出路径 —— 在您拥有的任何本地检出中工作，并在编辑前用 `git branch --show-current` 确认。0.8.61 已发布；所有新工作都在这里，绝不在 `main` 上。
- 除非 Hunter 给出一个更新的分支/里程碑，否则基于 GitHub `v0.8.62` 里程碑（`gh issue list --repo Hmbown/CodeWhale --milestone "v0.8.62" --state open`）进行基础发布分类。
- 按此顺序处理队列：发布阻止程序、最近批准的 PR、小范围的干净 PR、有明显修复的阻塞 PR、可安全收获的脏 PR，然后是更大的架构 issues。
- 优先在 scratch 分支上批量 PR 冲突发现，然后将已审查、credited、测试的切片收获回发布分支。
- 在声称 issue 完成之前，验证分支是否已包含等效工作。如果有，准备 GitHub note/关闭路径而不是重新实现。
- 参见 `AGENTS.md` → "现在在哪里工作"了解构建/测试命令、已知套件小问题和已删除的机制 guardrails（仅 agent surface，无生命周期/一致性系统）。

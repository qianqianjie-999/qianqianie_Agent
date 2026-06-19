# Skill 调用设计——`$<skill-name>` 内联语法

状态：**仅设计**（v0.8.53 周期）。此周期没有目录/解析器代码落地；实施目标是 **0.9.0**。本文档描述将要构建的内容以及它必须针对今日代码遵守的契约。

相关设计文档：`TOOL_LIFECYCLE.md`（工具生命周期状态 + 每个 skill 的工具限制）、`/memory`、`/context`、`/rules`、`/workflow`（`/whaleflow`）、`/overlay` 的命令 surface 分类注释。关于 `codex/v0.8.53` 的开放 PR：#2684（子智能体角色词汇表/生命周期信号/eval 人体工程学）和 #2685（git 历史 active + RLM/field 错误）。这里没有任何内容与这些矛盾。

---

## 1. 问题

Skill 激活没有单一、模型可读的入口，候选 surface 都相互竞争：

- `/skill` 斜杠命令、`load_skill` 风格工具、插件/命名空间命名（`superpowers:systematic-debugging`、`github:gh-fix-ci`）和长时间运行的工作流命令（`/workflow` / `/whaleflow`）都*可以*是"启动 skill 的方式"。没有一个是规范的。
- 斜杠命令已经过载了。`/memory`、`/context`、`/rules`、`/config`、`/provider`、`/workflow`、`/overlay` 每个映射到一个子系统；将 skill 调用塞入 `/` 空间会迫使较弱的模型在每个按键时去混淆"这是命令还是 skill？"。
- 更弱/更小的模型（CodeWhale 定位的更便宜的 provider）不能可靠地选择正确的机制。它们会自由文本"让我使用系统调试"而不是实际加载 skill body，因此指导永远不会进入上下文窗口。
- 今天**没有解析器在提交时激活内联 skill 提及。** `slash_menu.rs:86`（`partial_inline_skill_mention_at_cursor`）识别内联 `/<skill>` 标记*仅用于弹出目的的光标下*；`ui.rs:4721`（`build_queued_message`）中的提交路径不解析或激活任何内联提及。也没有激活模式概念（始终开启/全局/模型决策/手动），而且 skills 尚不能限制工具。

我们需要 一个前缀，它确切地表示"调用这个 skill"，在视觉上与命令不同，并且对小模型来说廉价地正确发出。

---

## 2. 提案

采用 **`$` 作为 skill 调用前缀**，其中**标记*就是* skill 名称**——不是名为 `$skill` 的字面命令。

```
$systematic-debugging figure out why MiMo auth fails
$test-driven-development add coverage before fixing
$github:gh-fix-ci inspect the failing checks
$aleph search the planning doc
```

前导 `$` 是标记；从 `$` 到下一个空白的所有内容是 **skill id**。行的其余部分是用户的请求，传递给模型，skill body 已经作为活动指导加载。

这故意是一种*引用/宏*符号，类似于 shell 变量展开或 `@mention`：`$skill-id` 解析为"该 skill 的内容和工具策略"，然后周围 prose 是任务。

`$` 在三个地方有效（见 §4）：用户 composer、命令面板输入和**面向模型的规划文本**——因此模型本身可以在其计划中写 `$systematic-debugging` 并让它解析。

---

## 3. 解析规则

给定标记 `$<id>`（id 捕获到下一个空白）：

1. **精确名称优先。** 直接查找 id：
   `discover_in_workspace(workspace).get(id)` — `skills/mod.rs:553` 构建注册表；`SkillRegistry::get`（`skills/mod.rs:421`）精确匹配 `s.name == id`。Skill 名称来自前台matter `name:`（或第一个 `# Heading` 回退），在 `skills/mod.rs:382-417` 解析。精确命中无条件获胜。

2. **命名空间 `$ns:skill`。** 如果 id 包含 `:`，将冒号前的部分视为 source/plugin 命名空间，冒号后的部分视为 skill 名称：`$github:gh-fix-ci`、`$superpowers:systematic-debugging`。命名空间 id 是当裸 id 模糊时用户被告知输入的消歧手柄。（全局/通配符命名空间——`$github:*`——明确推迟，见 §6。）

3. **模糊匹配*建议*，从不静默选择。** 如果没有精确（或命名空间精确）命中，对 `SkillRegistry::list()`（`skills/mod.rs:426`）运行不区分大小写的子字符串/前缀匹配。如果恰好一个 skill 匹配，将其作为建议 surface（"您是指 `$systematic-debugging` 吗？"），但**不**自动激活它。如果多于一个匹配，列出它们并要求用户/模型重新发出消歧 id（§7）。模糊性永远不会解析为静默选择。

4. **遵守启用状态。** 解析的 skill 仅在 `SkillRegistry::get` 时激活...

解析顺序因此是：**精确 → 命名空间精确 → 启用检查 → ...**

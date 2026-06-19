---
name: delegate
description: 用于多步骤编码、研究或验证工作的战略委托。当任务可以拆分为父推理加上通过 agent 工具的专注子代理执行时使用。
metadata:
  short-description: 将专注工作委托给子代理
---

# 委托

当子代理可以在父代理保持架构判断、集成和最终验证的同时并行执行专注工作时，使用子代理。

## 保留 vs 委托

保留在父代理中：

- 理解用户的实际请求和约束
- 架构、安全、产品和发布风险决策
- 跨模块集成
- 最终审查、测试解释和面向用户的摘要

委托给子代理：

- 在有限文件集上的只读探索
- 具有清晰文件所有权边界的机械编辑
- 专注的测试或 lint 运行
- 从明确规范生成的样板
- 可以在父工作继续时运行的独立检查

不要委托微小的单步任务、模糊的产品决策、没有明确接受标准的有害操作，或最终验证。

## 启动专注工作

使用 `agent` 进行专注的子运行。同时启动独立的子代理，以便它们可以并行运行。

优先使用 provider 中立的 `model_strength` 而不是硬编码的模型 id —— `type: "explore"` 已经默认为 `model_strength: "faster"`（更便宜的同系列兄弟），所以对于只读探索，您通常可以完全省略它：

```json
{
  "name": "config_audit",
  "prompt": "检查 crates/tui/src/config.rs 和 crates/tui/src/settings.rs 中是否有重复的模型默认逻辑。仅返回文件/行发现；不要编辑文件。",
  "type": "explore",
  "model_strength": "faster",
  "cwd": "."
}
```

对于代码更改，给子代理一个精确的写边界，并告诉它不要回退无关的编辑。通过 `model_strength: "same"` 保持实现子代理有能力：

```json
{
  "name": "docs_patch",
  "prompt": "仅更新 docs/configuration.md 以记录新的 [statusline] 键。匹配周围样式。不要编辑其他文件。",
  "type": "implementer",
  "model_strength": "same",
  "cwd": "."
}
```

仅当子代理真正需要当前对话前缀时使用 `fork_context: true`。为新鲜、更窄的上下文省略它。

## 评估和验证

子代理输出是自我报告。在依赖它们之前重新检查实质性声明：

- 直接读取更改的文件。
- 本地运行相关测试。
- 在提交之前检查意外差异。
- 针对源数据验证外部可见或有害的声明。

## 提示形状

好的委托提示包括：

- 确切的任务
- 子代理拥有的文件或模块
- 子代理不得触碰的文件或行为
- 预期输出格式
- 接受标准

弱提示：

```text
修复设置 bug。
```

强提示：

```text
仅拥有 crates/tui/src/settings.rs 及其测试。保留现有配置键名称。添加一个回归测试，表明特定于 provider 的 API 密钥更改不会重启 DeepSeek onboarding。返回更改的路径和测试命令输出。
```

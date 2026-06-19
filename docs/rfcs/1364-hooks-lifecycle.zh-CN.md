# RFC: 钩子生命周期数据流

**Issue:** #1364
**Status:** 草案
**Date:** 2026-05-28

## 1. 问题

CodeWhale 已经有生命周期钩子和 MCP 支持，但当前钩子 surface 主要是观察者-only。这阻止了需要参与智能体数据流的便携式扩展：

- 在用户消息到达模型之前注入内存/上下文
- 为下一轮准备上下文的轮次后后台分析
- 用于编排和审计扩展的子智能体生命周期可见性

当前的 `message_submit` 事件在分派之前触发，但其输出被忽略。`TurnComplete`、`AgentSpawned` 和 `AgentComplete` 在内部存在，但它们未作为可配置的钩子事件暴露。

## 2. PR 拆分

此问题应作为三个 PR 实现。每个 PR 应该可独立审查，并应将钩子系统保持在可用状态。

### PR 1: 可变的 `message_submit`

为 `message_submit` 添加结构化钩子执行路径，该路径可以在发送到引擎之前转换或阻止用户提交的文本。

范围：

- 保持现有 `[[hooks.hooks]]` 配置形状
- 将 JSON 负载通过 stdin 传递给钩子
- 将包含 `text` 的 stdout JSON 解释为替换用户文本
- 将退出代码 `2` 视为故意阻止
- 按配置顺序串行运行多个提交钩子
- 保持现有环境变量以实现兼容性
- 保持 `shell_env` stdout 解析不变

非目标：

- 无工具参数变更
- 非所有钩子事件的全局 stdout JSON 语义
- 无对话或模型响应变更

### PR 2: `turn_end`

将现有轮次完成生命周期公开为钩子事件。

范围：

- 添加带有事件名称 `turn_end` 的 `HookEvent::TurnEnd`
- 从 UI 的 `EngineEvent::TurnComplete` 分支触发，在核心应用状态、使用量、成本、通知和收据状态更新之后
- 将轮次元数据作为 JSON 通过 stdin 传递
- 使失败非阻塞且仅为警告
- 在负载中包含 `stop_hook_active` 字段，初始为 `false`，以便合约以后可以支持重入保护

非目标：

- 不改变轮次状态
- 不阻止用户输入
- `turn_end` 不改变对话

v0.9 分支的实施说明：窄的 #2578 收获使用为子智能体生命周期钩子引入的共享结构化观察者路径。它在排队的后续分派之前触发，在队列恢复状态已知之后，因此负载可以报告排队消息数量，而不让钩子改变接下来发送的内容。`turn_end` 的 stdout 被忽略；只有 `message_submit` 有 stdout 变更合约。

### PR 3: 子智能体生命周期观察者钩子

将子智能体启动和完成作为仅观察者钩子事件公开。

范围：

- 添加带有事件名称 `subagent_spawn` 的 `HookEvent::SubagentSpawn`
- 添加带有事件名称 `subagent_complete` 的 `HookEvent::SubagentComplete`
- 从现有的 `AgentSpawned` 和 `AgentComplete` UI 分支触发
- 将子智能体元数据作为 JSON 通过 stdin 传递
- 使失败非阻塞且仅为警告

非目标：

- 第一版本中无子智能体生成门控
- 无子智能体提示/结果变更
- 无子智能体调度变更

## 3. PR 1 详细计划

### 3.1 合约

配置：

```toml
[[hooks.hooks]]
event = "message_submit"
```

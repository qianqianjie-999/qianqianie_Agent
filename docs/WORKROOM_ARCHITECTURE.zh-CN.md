# Workroom 架构

## 目的

Workrooms 是 CodeWhale 的聊天原生抽象，用于持久的、可寻址的 agent 工作线程。它们位于 Runtime API 的临时线程模型和面向用户的外壳（TUI、移动端、聊天桥接）之间。

这是 v0.9 架构草案。在 v0.8.62 中，只有协议数据类型和链接解析器。Runtime 端点、持久状态、移动端渲染和模型可见的链接解析是计划的后续工作。

## 组件图

```
┌─────────────────────────────────────────────────────┐
│ 用户外壳                                        │
│  ┌──────┐  ┌─────────┐  ┌──────────┐               │
│  │ TUI  │  │ Mobile  │  │ Bridges  │               │
│  └──┬───┘  └────┬────┘  └────┬─────┘               │
│     │           │            │                       │
│     └───────────┼────────────┘                       │
│                 │  未来 HTTP + workroom 链接         │
├─────────────────┼───────────────────────────────────┤
│ Runtime API     │                                    │
│  ┌──────────────┴──────────────┐                    │
│  │ 计划的 workroom 端点         │                    │
│  │  GET /workrooms            │                    │
│  │  GET /workroom/:id/threads │                    │
│  │  GET /workroom/resolve     │                    │
│  └──────────────┬─────────────┘                    │
│                 │                                    │
│  ┌──────────────┴─────────────┐                    │
│  │ 现有端点                   │                    │
│  │  /thread /app /prompt ...  │                    │
│  └────────────────────────────┘                    │
└─────────────────────────────────────────────────────┘
```

## 数据流

1. **创建。** 当使用 workroom 上下文（标题、工作区、外部引用）启动线程时，创建未来 workroom。workroom id 是稳定的，可以作为 `codewhale://workroom/...` 链接共享。

2. **事件发布。** 每个 agent 动作（工具调用、审批、失败）被记录为 workroom 事件日志中的 `WorkroomEvent`。事件带有 `AgentAttribution` 元数据，跟踪产生它们的 provider、模型和 agent。

3. **链接解析。** 当 `codewhale://workroom/...` 链接出现在聊天外壳中时，未来的 `resolve_workroom_link` 工具（或 API 端点）解析它并返回作用域上下文：线程元数据、外部引用和最近事件摘要。调用模型然后可以决定是否读取完整线程对话记录。

4. **列表。** 未来的 `/workrooms` 端点返回所有可见 workrooms 的摘要（id、标题、updated_at、活动线程计数）。外壳消费它用于收件箱/最近活动视图。

## 状态存储

持久化的 workroom 状态应该与现有 CodeWhale 状态共存：

```
~/.codewhale/
├── workrooms/
│   ├── wr_abc123.json     # Workroom 元数据 + 事件日志
│   └── wr_def456.json
├── threads/               # 现有线程状态（不变）
├── checkpoints/
├── config.toml
└── ...
```

每个 `.json` 文件包含 workroom 元数据（`Workroom` 结构体）、`WorkroomThread` 描述符列表和有限数量的最近 `WorkroomEvent` 记录。这个状态存储尚未实现。

## Crate 职责

| Crate | 职责 |
|---|---|
| `codewhale-protocol` | 类型：`Workroom`、`WorkroomId`、`WorkroomThread`、`WorkroomEvent`、`WorkroomLink`、`ExternalThreadRef`、`AgentAttribution` |
| `codewhale-app-server` | 未来端点：`GET /workrooms`、`GET /workroom/:id/threads`、`GET /workroom/resolve` |
| `codewhale-tui` | 未来模型面向的链接解析和可选侧边栏收件箱 |
| `codewhale-state` | 未来：持久 workroom 存储（第二阶段） |

## 阶段状态

| 阶段 | 功能 | 状态 |
|---|---|---|
| 1 | RFC 设计文档 | ✅ 完成 |
| 1 | 协议数据类型 | ✅ 完成（带测试）|
| 1 | App-server workroom 端点 | ⏳ 未开始 |
| 1 | `resolve_workroom_link` 工具 | ⏳ 未开始 |
| 1 | 安全模型文档 | ✅ 完成 |
| 1 | 架构文档 | ✅ 完成 |
| 2 | 持久 workroom 状态存储 | ⏳ 未开始 |
| 2 | 移动端页面 workroom 收件箱 | ⏳ 未开始 |

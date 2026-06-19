# 运行时收据

本文档勾画了已完成运行时轮次的未来只读收据导出。它是一个协议说明，不是已实现的端点。

目标是让本地监管者审计一个已完成的轮次，而无需屏幕抓取终端对话记录。收据应该总结 CodeWhale 已经拥有的持久运行时记录：线程元数据、轮次状态、轮次项目、事件序列 lineage、使用量（可用时）、审批决策和副作用边界。

## 非目标

收据不是安全认证、provider 兼容性认证或托管证明。它不得调用 provider、执行工具、写入内存、写入项目文件、改变运行时状态或暴露 API 密钥。

收据默认不应导出原始思维链或私人推理。当表示推理保管时，使用稳定的项目 id、计数、哈希或显式 `unavailable` 字段，而不是原始隐藏内容。

## 候选 Surface

潜在仅本地 surface：

```text
codewhale receipt export --thread <thread_id> --turn <turn_id> --format json
GET /v1/threads/{thread_id}/turns/{turn_id}/receipt
```

两个 surface 应共享现有运行时 API auth 边界。它们应仅读取持久化运行时记录和仅附加事件。

## 当前数据源

当前运行时存储已经持久化了收据构建器需要的核心输入：

- `ThreadRecord`：模型、工作区、模式、shell/trust/auto-approve 标志、标题、任务链接和最新轮次元数据。
- `TurnRecord`：轮次状态、输入摘要、时间戳、持续时间、使用量、错误、steer 计数和项目 id。
- `TurnItemRecord`：项目种类、生命周期状态、摘要、可选详情、元数据、工件引用和项目时间戳。
- `RuntimeEventRecord`：线程 id、轮次 id、项目 id、事件名称、JSON 负载、时间戳和每个运行时存储的单调 `seq` 值。

并非每个收据字段今天都能从这些记录中填充。如果 provider 或存储未保留值，收据应说明 `available: false` 或 `unavailable`，而不是从 UI 文本推断。

## 草案 Schema 形状

```json
{
  "schema_id": "codewhale.conformance-receipt/v0",
  "thread": {
    "id": "thr_...",
    "model": "deepseek-v4-pro",
    "mode": "agent",
    "auto_approve": false,
    "trust_mode": false,
    "allow_shell": false
  },
  "turn": {
    "id": "turn_...",
    "status": "completed",
    "started_at": "2026-06-02T01:00:00Z",
    "ended_at": "2026-06-02T01:00:12Z",
    "duration_ms": 12000
  },
  "reasoning_custody": {
    "raw_reasoning_exported": false,
    "available": false,
    "reason": "reasoning blocks are not persisted as receipt-ready records"
  },
  "tool_lineage": {
    "tool_call_count": 1,
    "tool_result_count": 1,
    "unmatched_tool_call_ids": [],
    "unmatched_tool_result_ids": []
  },
  "usage_evidence": {
    "available": true,
    "usage": {
      "prompt_tokens": 123,
      "completion_tokens": 45
    },
    "provider_cache_breakdown_available": false
  },
  "source_event_lineage": {
    "first_seq": 10,
    "last_seq": 42,
    "event_count": 33,
    "missing_event_ranges": []
  },
  "side_effect_boundary": {
    "approval_required_count": 1,
    "approval_allowed_count": 0,
    "approval_denied_count": 1,
    "tool_write_count": 1,
    "tool_write_files": ["workspace/src/main.rs"]
  }
}
```

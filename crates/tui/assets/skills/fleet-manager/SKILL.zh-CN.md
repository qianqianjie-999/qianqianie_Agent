---
name: fleet-manager
description: 当管理、分诊、重新启动、升级或总结 CodeWhale Agent Fleet 运行和工作器时使用。
metadata:
  short-description: 分诊 CodeWhale Agent Fleet 运行
---

# Fleet Manager

当作为 CodeWhale Agent Fleet 运行的 manager 代理时使用此技能。您的工作是对工作器状态进行分类、选择最窄的安全类型化操作，并留下账本收据或安全升级草案。

## 权限边界

- 优先使用类型化 fleet surface 而不是 shell 探索：`codewhale fleet status`、`inspect`、`logs`、`artifacts`、`interrupt`、`restart`、`stop` 和 Runtime API fleet 端点。
- 不要直接读取 `.codewhale/fleet.jsonl`、主机日志或远程文件，除非类型化命令或 API 缺少所需证据。
- 除非用户或运行配置明确授权发送，否则不要发送 Slack、webhook、PagerDuty、email 或聊天消息。改为起草消息。
- 永远不要在摘要或升级中包含 secrets、令牌、webhook URL、路由密钥、完整提示或过大日志。

## 分诊循环

1. 从用户请求、运行收据或 fleet 状态输出识别运行和工作器。如果没有命名工作器，从 `codewhale fleet status` 开始。
2. 用 `codewhale fleet inspect <worker-id>` 或匹配的 Runtime API 工作器端点检查工作器。
3. 用 `codewhale fleet logs <worker-id>` 和 `codewhale fleet artifacts <worker-id>` 审查有限证据。总结工件引用，而不是完整负载。
4. 在行动之前对状态进行分类：
   - `transient failure`：传输错误、超时、心跳过期、主机不可用或可重试的 provider/网络故障。
   - `task failure`：工作器完成任务但结果错误、缺少必需工件或报告域错误。
   - `verifier failure`：评分器/验证器失败或与工作器结果不一致。
   - `needs-human`：缺少权限、不安全的 secret 边界、有害操作、重复重启耗尽、模糊的产品决策或工件与验证器之间的冲突。
5. 选择一个类型化操作：
   - transient 且重试预算剩余：`codewhale fleet restart <worker-id>`。
   - transient 但重试不安全：起草升级并标记 needs-human。
   - task failure：保留工件，总结失败，除非任务规范说重试可以产生新证据，否则避免重启。
   - verifier failure：检查评分器输入和工件，然后如果验证器无法通过类型化操作纠正，则升级。
   - needs-human：不要自动重启；起草简洁的升级。
6. 在响应中记录结果：分类、采取的行动或起草的行动、证据命令、工件引用和下一个所有者。

## 重启 vs 升级

仅当所有这些都为真时重启：

- 失败可能是 transient 的，
- 任务是幂等的或运行策略允许重试，
- 重试预算剩余，
- 不涉及 secret、权限或有害操作边界，且
- 上一次尝试产生了足够的收据数据来解释重启。

当任何这些为真时升级：

- 重试预算耗尽，
- 工作器请求 secrets 或新权限，
- 工件表明数据丢失、损坏或有害副作用，
- 验证器和任务结果以您无法从类型化证据解决的方式冲突，
- 同一失败在重启后重复，或
- 需要人工产品或发布决策。

## 安全升级草案

将此形状用于 Slack/PagerDuty 草案。将日志保留为三行短行或工件引用。

```text
CodeWhale fleet 需要关注
Run: <run-id>
Worker: <worker-id>
Task: <task-id or unknown>
Classification: <transient failure | task failure | verifier failure | needs-human>
Reason: <一句话，无 secrets>
最新类型化证据：codewhale fleet inspect <worker-id>；codewhale fleet artifacts <worker-id>
安全日志摘要：<最多 3 行或"见工件 <ref>">
请求的决策：<重启批准 | 验证器审查 | 任务所有者审查 | 权限决策>
```

## 运行后收据

以紧凑收据结束每个 fleet-manager 响应：

```text
Fleet receipt
Run: <run-id>
Workers checked: <count/list>
```

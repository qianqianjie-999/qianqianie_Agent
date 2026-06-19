# Workroom 安全模型

## 范围

本文档涵盖 CodeWhale Workrooms 的安全边界——[RFC 3209](../../docs/rfcs/3209-workrooms.md) 中描述的线程化 agent 对话的持久、可寻址容器。

Workrooms **不**引入任何新的网络服务、云依赖或默认开启的公共共享。安全责任由控制 Runtime API 的操作员保留。

本文档描述 v0.9 workroom surface 的预期安全契约。在 v0.8.62 中，只有协议数据类型和链接解析。持久状态、Runtime API 端点、令牌作用域、事件存储和模型可见的链接解析仍是后续工作。

## 原则

1. **本地优先。** 未来持久化的 workroom 状态应该存在于 CodeWhale 主目录下，受用户唯一的文件系统权限保护。无云同步、无遥测、无第三方托管。

2. **链接中无 secrets。** `codewhale://workroom/wr_...` URL 仅包含不透明的 UUID。它们不携带 API 密钥、bearer 令牌、密码或文件路径。拥有 workroom 链接的攻击者在没有 Runtime API 访问权限的情况下什么也做不了。

3. **无公共读取路径。** 未来的 workroom 端点必须在 `Authorization` 头中需要有效的 bearer 令牌。不应有未经身份验证的 `/workroom/...` 路由。

4. **事件中无 secrets。** `WorkroomEvent` 负载绝不能包含 API 密钥、auth 令牌或明文凭证。`ArtifactLinked` 事件种类引用文件路径，而不是内容。事件用于索引/参考，而不是重放 agent 工具输出。

5. **共享是显式的。** workroom 默认为 `Private`。操作员可以将其标记为 `Shared` 并列出允许的 bearer 令牌。操作员控制发放、轮换和撤销哪些令牌。

## 威胁模型

| 威胁 | 缓解 |
|---|---|
| 攻击者获取 workroom 链接 | 链接仅包含不透明 UUID；解析需要 Runtime API auth |
| 攻击者暴力破解 workroom ID | UUID v4（`2^122` 空间）；未来 API 在公开查找 surface 之前应添加速率限制 |
| 攻击者注入恶意事件 | 未来事件写入应仅通过受信任的 Runtime 客户端流动 |
| 攻击者渗透 workroom 状态 | 未来文件系统状态应通过操作系统用户权限和运行时 auth 进行门控 |
| Bearer 令牌泄漏 | 操作员轮换令牌；未来共享规则应可在不触及 workroom 状态的情况下撤销 |

## API auth

未来的 workroom 端点应继承与其他受保护路由相同的 auth 中间件（`/thread`、`/app`、`/tool` 等）：

- 需要 `Authorization: Bearer <token>` 头
- 令牌根据运行时配置的 bearer 令牌验证
- 如果缺失或无效则 401 Unauthorized

## 未来工作

| 项目 | 风险 | 状态 |
|---|---|---|
| 静态事件加密 | 如果 workrooms 移至多用户模型，则在第二阶段范围内 | 未实现 |
| 共享 workrooms 的审计日志 | 如果跨操作员使用共享令牌则有用 | 未实现 |
| 令牌作用域（读/写/管理员）| 目前所有令牌都具有完全访问权限 | 未计划 |

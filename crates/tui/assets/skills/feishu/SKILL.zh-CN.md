---
name: feishu
description: 处理飞书或 Lark bots、文档、表格、多维表格、审批流程和 OpenAPI/MCP 设置，而不硬编码凭证。
---

# 飞书 / Lark

当用户要求飞书、Lark 或"飞书"集成工作时，使用此技能。

## 基本规则

- 飞书中国 API 使用 `open.feishu.cn`；Lark 国际 API 使用 `open.larksuite.com`。
- 永远不要硬编码应用密钥、webhook 密钥、租户令牌或用户令牌。使用环境变量如 `FEISHU_APP_ID`、`FEISHU_APP_SECRET`、`FEISHU_WEBHOOK_URL` 和 `FEISHU_WEBHOOK_SECRET`。
- 如果凭证不可用，则生成设置说明或本地 stub，而不是假装集成是实时的。

## 常见用例

- Bot webhook 消息
- 应用访问令牌和租户访问令牌流程
- 文档、表格、Wiki 和多维表格读取/写入
- 审批或工作流状态更新
- 飞书/Lark MCP 服务器配置

## 工作流

1. 澄清目标是飞书还是 Lark。
2. 确定凭证类型：webhook、内部应用、市场应用或 OAuth 用户令牌。
3. 当 secrets 配置好时，优先使用官方 OpenAPI 端点和签名 webhook。
4. 对于 MCP，构建或配置一个暴露窄工具的服务器，如 `send_message`、`read_doc`、`append_sheet_row` 或 `query_bitable`。
5. 用 `deepseek mcp add` 注册 MCP 服务器，然后运行 `deepseek mcp validate` 和 `deepseek mcp tools`。
6. 在发送外部可见的消息之前，用 dry run、沙盒文档或读回调用进行验证。

在发送消息、写入生产文档或更改审批/工作流状态之前请确认。

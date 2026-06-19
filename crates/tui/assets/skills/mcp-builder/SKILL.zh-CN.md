---
name: mcp-builder
description: 为 codewhale 设计、构建、配置或调试 Model Context Protocol 服务器，包括 stdio 和 HTTP/SSE 传输。
---

# MCP 构建器

当用户要求创建、配置或调试 MCP 服务器或工具集成时，使用此技能。

## 设计规则

- 对于本地工具优先使用 stdio MCP 服务器，对于远程服务优先使用 HTTP/SSE。
- 保持工具模式小、类型化且显式。尽可能返回结构化 JSON。
- 将 secrets 放入环境变量，绝不放入提交的 config 中。
- 对于 HTTP/SSE 客户端，默认发送 `Accept: application/json, text/event-stream`，除非服务器明确要求其他内容。
- 在外部 API 周围添加超时和清晰的错误消息。

## DeepSeek 设置

常用命令：

```bash
deepseek mcp init
deepseek mcp add my-server --command node --arg server.js
deepseek mcp add remote-server --url http://127.0.0.1:3000/mcp
deepseek mcp list
deepseek mcp validate
deepseek mcp tools
```

当需要凭证或自定义路由头时，HTTP/SSE 条目可以在 `~/.deepseek/mcp.json` 中包含每个服务器的 header。

## 工作流

1. 定义服务边界和最小有用工具。
2. 选择传输和凭证处理。
3. 使用维护中的 MCP SDK（如果有）实现服务器。
4. 用 `deepseek mcp add` 添加服务器或编辑 `~/.deepseek/mcp.json`。
5. 运行 `deepseek mcp validate`，然后 `deepseek mcp tools`。
6. 在完成之前测试一个快乐路径和一个失败路径。

# ACP 注册表提交准备

为 #3192 准备。这只是本地维护者准备；不要从此 train 打开或推送外部的 `agentclientprotocol/registry` PR。

## 上游注册表要求

于 2026-06-14 检查 `agentclientprotocol/registry`：

- 新条目住在名称与 `id` 字段匹配的目录中。
- 每个条目需要 `agent.json` 加上必需的 `icon.svg`。
- `agent.json` 需要 `id`、`name`、`version`、`description` 和至少一个 `distribution` 方法。
- 支持的分发方法是 `binary`、`npx` 和 `uvx`。
- 包和二进制版本必须与条目版本匹配，不允许使用 `latest`。
- 二进制平台 ID 是 `darwin-aarch64`、`darwin-x86_64`、`linux-aarch64`、`linux-x86_64`、`windows-aarch64` 和 `windows-x86_64`。
- 图标必须是 16x16 SVG、正方形、单色，并使用 `currentColor`。
- 注册表 CI 运行 auth 检查：`initialize` 必须返回至少一个 `authMethods` 条目，其 `type: "agent"` 或 `type: "terminal"`。

外部 PR 作者的来源：

- https://github.com/agentclientprotocol/registry
- https://github.com/agentclientprotocol/registry/blob/main/FORMAT.md
- https://github.com/agentclientprotocol/registry/blob/main/CONTRIBUTING.md
- https://github.com/agentclientprotocol/registry/blob/main/AUTHENTICATION.md
- https://github.com/agentclientprotocol/registry/blob/main/agent.schema.json

## 本地 ACP 就绪审计

CodeWhale 已经通过 `codewhale serve --acp` 暴露 ACP。

本地已实现：

- `crates/tui/src/main.rs` 接受 `serve --acp` 并分派到 ACP 服务器。
- `crates/tui/src/acp_server.rs` 通过换行符分隔的 stdio 实现 JSON-RPC 2.0。
- `initialize` 广告：
  - `agentInfo.name = "codewhale"`
  - `agentInfo.title = "codewhale"`
  - `agentInfo.version = env!("CARGO_PKG_VERSION")`
  - `promptCapabilities.embeddedContext = true`
  - `loadSession = false`
  - `mcpCapabilities.http = false`
  - `mcpCapabilities.sse = false`
  - `authMethods` 带有终端 auth：`auth set --provider <provider>`
- `session/new` 使用 cwd 创建内存会话。
- `session/prompt` 接受字符串提示以及 text/resource/resource_link 块，通过配置的 CodeWhale 客户端路由，发出一个 `session/update` agent 消息块，然后返回 `stopReason: "end_turn"`。
- `session/cancel` 当前返回 `null`。

需明确说明的已知限制：

- 适配器是基准 ACP，不是完整的交互式 TUI/运行时 surface。
- `session/cancel` 被接受但尚未取消飞行中的 provider 调用。
- 响应在 provider 完成后发出；它不是 token 流。
- ACP 不暴露 shell 工具、文件写入工具、检查点重放、会话加载或 HTTP/SSE 运行时 API。
- 注册表提交应在打开外部 PR 之前 gate 在上游注册表 auth-check 的本地运行上。

建议：在匹配的 npm 版本发布后首先提交 `npx` 分发。它避免直接发布资产 URL 折腾，让 npm wrapper 处理平台选择、校验和、镜像和 glibc 预检。

## 外部注册表文件

在 `agentclientprotocol/registry` 中创建此目录：

```text
codewhale/
  agent.json
  icon.svg
```

将 `0.8.61` 替换为最终发布的 CodeWhale 版本。不要使用 `@latest`。

### `codewhale/agent.json`

```json
{
  "id": "codewhale",
  "name": "CodeWhale",
  "version": "0.8.61",
  "description": "Provider-agnostic terminal coding agent with first-class DeepSeek support.",
  "repository": "https://github.com/Hmbown/CodeWhale",
  "website": "https://github.com/Hmbown/CodeWhale/blob/main/docs/RUNTIME_API.md#acp-stdio-adapter-codewhale-serve---acp",
  "authors": ["Hunter Bown"],
  "license": "MIT",
  "distribution": {
    "npx": {
      "package": "codewhale@0.8.61",
      "args": ["serve", "--acp"]
    }
  }
}
```

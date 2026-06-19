# RFC: MCP 模块化

**Issue:** #2190
**Status:** 草案
**Date:** 2026-05-26

## 1. 当前状态

### 1.1 `codewhale-mcp` crate (`crates/mcp/`)

当前的 MCP 实现生活在一个具有两个职责的单一 crate 中：

- **MCP 客户端** —— 通过 stdio 连接到 MCP 服务器，管理协议握手、工具发现和工具调用。TUI 使用它将 MCP 工具作为 `mcp_<server>_<tool>` 条目 surface 在工具注册表中。
- **MCP stdio 服务器** —— 最小 MCP 服务器，通过 stdio 向外部 MCP 客户端暴露 CodeWhale 自己的工具。用于 `codewhale mcp` CLI 子命令。

客户端和服务器共享协议类型（JSON-RPC 消息、工具模式），但有不同的生命周期关注点和不同的调用者。

### 1.2 集成点

- `crates/tui/src/mcp.rs` — MCP 客户端集成：服务器生命周期、工具发现、工具执行转发
- `crates/tui/src/mcp_server.rs` — MCP stdio 服务器：通过 stdio MCP 协议暴露 TUI 工具
- `docs/MCP.md` — 用户面向的文档

## 2. 动机

### 2.1 关注点分离

客户端和服务器共享一个 crate，但在运行时没有共享代码路径。它们导入相同的协议类型，但扮演不同的角色：
- 客户端是**出站** —— 它连接到外部服务器
- 服务器是**入站** —— 它接受来自外部客户端的连接

将它们混合在一个 crate 中会产生不必要的耦合：服务器 API 的更改会重新编译客户端，反之亦然。

### 2.2 OAuth 支持

当前 MCP 客户端没有 OAuth 支持。需要 OAuth 的 MCP 服务器（例如 GitHub、Google）无法使用。为客户端添加 OAuth 需要：
- 令牌存储（密钥链、基于环境的或基于配置的）
- OAuth 流程（设备代码、PKCE 或客户端凭证）
- 令牌刷新和过期处理

这些关注点仅在客户端，不应影响服务器 crate。

### 2.3 在 TUI 外部重用

MCP 客户端当前嵌入在 TUI 二进制文件中。如果我们想从以下位置使用 MCP 工具：
- `app-server`（HTTP/SSE 运行时 API）
- `codewhale` CLI（非交互模式）
- 外部消费者（库使用）

...客户端需要是一个具有干净公共 API 的独立 crate。

## 3. 提议的 crate 拆分

```
crates/mcp/           →  crates/mcp-protocol/   (共享类型，无 I/O)
                          crates/mcp-client/     (客户端实现)
                          crates/mcp-server/     (服务器实现)
```

### 3.1 `codewhale-mcp-protocol`

**内容：** JSON-RPC 消息类型、工具模式类型、协议常量、握手类型、错误类型。无 I/O，无异步运行时依赖。

**依赖：** `serde`、`serde_json`、`codewhale-protocol`（用于工具模式）

**公共 API：**
```rust
pub mod messages;     // JSON-RPC 请求/响应/通知类型
pub mod tools;        // MCP 工具模式类型
pub mod errors;       // MCP 错误代码
pub mod version;      // 协议版本常量
```

### 3.2 `codewhale-mcp-client`

**内容：** MCP 客户端：stdio 传输、进程管理、握手、工具发现、工具调用、OAuth 支持。

**依赖：** `codewhale-mcp-protocol`、`tokio`、`serde_json`、`tracing`、`oauth2`（新增，用于 OAuth）、`keyring`（可选，用于令牌存储）

**公共 API：**
```rust
pub struct McpClient {
    // 配置
}

impl McpClient {
    pub async fn connect(config: McpClientConfig) -> Result<Self>;
```

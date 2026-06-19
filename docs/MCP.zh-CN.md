# MCP（外部工具服务器）

codewhale 可以通过 MCP（Model Context Protocol）加载额外工具。MCP 服务器是通过 stdio 与 TUI 启动和通信的本地进程。

浏览说明：
- `web.run` 是规范的内置浏览工具。
- `web_search` 仍作为旧版提示和集成的兼容性别名可用。

服务器模式说明：
- `codewhale-tui serve --mcp` 运行 MCP stdio 服务器。
- `codewhale-tui serve --http` 运行运行时 HTTP/SSE API（单独模式）。
- `codewhale` 调度器将 `codewhale mcp-server` 公开为等效的 stdio 入口点，由拆分 CLI 使用。

## 引导 MCP 配置

在解析的 MCP 路径创建起始 MCP 配置：

```bash
codewhale-tui mcp init
```

`codewhale-tui setup --mcp` 执行相同的 MCP 引导以及 skills 设置。

常用管理命令：

```bash
codewhale-tui mcp list
codewhale-tui mcp tools [server]
codewhale-tui mcp add <name> --command "<cmd>" --arg "<arg>"
codewhale-tui mcp add <name> --url "http://localhost:3000/mcp"
codewhale-tui mcp enable <name>
codewhale-tui mcp disable <name>
codewhale-tui mcp remove <name>
codewhale-tui mcp validate
```

## TUI 内管理器

在交互式 TUI 内部，`/mcp` 打开一个紧凑的管理器，用于解析的 MCP 配置路径。它显示每个配置的服务器、是否启用或禁用、其传输、命令或 URL、超时值、连接错误，以及发现工具/资源/提示（当发现已运行时）。

支持 TUI 内操作：

```text
/mcp init
/mcp init --force
/mcp add stdio <name> <command> [args...]
/mcp add http <name> <url>
/mcp enable <name>
/mcp disable <name>
/mcp remove <name>
/cp validate
/mcp reload
```

`/mcp validate` 和 `/mcp reload` 重新连接以进行 UI 发现并刷新管理器快照。从 TUI 进行的配置编辑立即写入，但模型可见的 MCP 工具池不会热重载；管理器将此标记为需要重启，直到 TUI 重启。

## Hugging Face MCP

Hugging Face 提供用于 Hub 资源、文档、数据集、Spaces 和社区工具的托管 MCP 服务器。CodeWhale 不从 `/hf` 调用 Hugging Face 的 Hub HTTP API；它仅帮助您检查和设置常规 MCP 管理器将加载的 MCP 配置。

推荐的设置路径是 Hugging Face 设置生成的配置：

1. 登录后访问 <https://huggingface.co/settings/mcp>。
2. 选择最接近您的 CodeWhale 配置形状的 MCP 客户端并复制生成的服务器片段。
3. 将 Hugging Face 服务器条目粘贴到解析的 MCP 配置文件中。
4. 重启 CodeWhale，或如果模型可见的工具池仍需要重建，则运行 `/mcp reload` 获取管理器快照并重启。

CodeWhale 同时读取 `servers` 和 `mcpServers`，因此设置生成的片段可以适应而无需更改 MCP 文件的其余部分。仅形状示例如下：

```json
{
  "servers": {
    "huggingface": {
      "url": "https://huggingface.co/mcp",
      "headers": {
        "Authorization": "Bearer ${HF_TOKEN}"
      }
    }
  }
}
```

上面的占位符不是可运行的 secret。在您的私人 MCP 配置中使用设置生成的值，切勿提交真实的 Hugging Face tokens。

交互式助手：

```text
/hf mcp status
/hf mcp setup
/hf concepts
```

`/hf mcp status` 检查配置的 MCP 文件中常见的 Hugging Face 服务器名称或 Hugging Face MCP URL。`/hf concepts` 解释 Hugging Face provider 路由、Hugging Face MCP 和显式 Hub 工作流之间的区别。

官方文档：<https://huggingface.co/docs/hub/hf-mcp-server>

## 配置文件位置

默认路径：

- `~/.codewhale/mcp.json`（当 CodeWhale 文件不存在时仍读取 `~/.deepseek/mcp.json`）

覆盖：

- 配置：`mcp_config_path = "/path/to/mcp.json"`
- 环境变量：`DEEPSEEK_MCP_CONFIG=/path/to/mcp.json`

`codewhale-tui mcp init`（和 `codewhale-tui setup --mcp`）写入此解析路径。

交互式 `/config` 编辑器也公开 `mcp_config_path`。在 TUI 中更改它会更新 `/mpc` 使用的路径，并且在模型可见的 MCP 工具池重建之前需要重启。

编辑文件或更改 `mcp_config_path` 后，重启 TUI。

## 工具命名

发现的 MCP 工具暴露给模型为：

- `mcp_<server>_<tool>`

示例：名为 `git` 的服务器上名为 `status` 的工具变为 `mcp_git_status`。

命令面板包含按服务器分组的 MCP 条目。它显示禁用和失败的服务器而不是隐藏它们，并使用展示给模型的相同运行时工具名称。

## 资源和提示助手

CLI 也在 MCP 启用时公开助手工具：

- `list_mcp_resources`（可选 `server` 过滤器）
- `list_mcp_resource_templates`（可选 `server` 过滤器）
- `mcp_read_resource` / `read_mcp_resource`（别名）
- `mcp_get_prompt`

## 最小示例

```json
{
  "timeouts": {
    "connect_timeout": 10,
    "execute_timeout": 60,
    "read_timeout": 120
  },
  "servers": {
    "example": {
      "command": "node",
      "args": ["./path/to/your-mcp-server.js"],
      "env": {},
      "disabled": false
    }
  }
}
```

您也可以使用 `mcpServers` 而不是 `servers` 以便与其他客户端兼容。

## 将 DeepSeek 作为 MCP 服务器运行

您可以将本地 DeepSeek 二进制文件注册为 MCP 服务器，以便其他 DeepSeek 会话（或任何 MCP 客户端）可以调用其工具。

### 快速设置

```bash
codewhale-tui mcp add-self
```

这解析当前二进制路径，生成运行 `codewhale-tui serve --mcp` 的配置条目，并将其写入您的 MCP 配置文件。默认服务器名称是 `codewhale`。

选项：

- `--name <NAME>` — 自定义服务器名称（默认：`codewhale`）
- `--workspace <PATH>` — 服务器的工作区目录

### 手动配置

`~/.codewhale/mcp.json` 中的等效手动条目：

```json
{
  "servers": {
    "codewhale": {
      "command": "/path/to/codewhale",
      "args": ["serve", "--mcp"],
      "env": {}
    }
  }
}
```

`codewhale-tui` 二进制文件直接支持 `serve --mcp`。`codewhale` 调度器提供等效的 `codewhale mcp-server` stdio 入口点。使用您的 `PATH` 上可用的那个（运行 `which codewhale` 或 `which codewhale-tui` 查找完整路径）。`mcp add-self` 命令自动解析正确的二进制文件。

### 前置要求

- `command` 中引用的二进制文件必须存在且可执行。
- MCP 服务器通过 stdio 作为子进程运行——无需网络端口。
- 每个 MCP 客户端会话生成自己的服务器进程。

### 工具命名

来自自托管 DeepSeek 服务器的工具遵循标准命名约定：

- `mcp_deepseek_<tool>`（如果服务器名为 `codewhale`）

例如，`shell` 工具变为 `mcp_deepseek_shell`。

### MCP 服务器 vs HTTP/SSE API vs ACP

| | `codewhale-tui serve --mcp` | `codewhale-tui serve --http` | `codewhale-tui serve --acp` |
|---|---|---|---|
| **协议** | MCP stdio | HTTP/SSE JSON-RPC | ACP stdio |
| **用例** | MCP 客户端的工具服务器 | 直接消费 API 的应用程序的运行时 API | 用于 Zed/自定义 ACP 客户端的编辑器 agent |
| **配置** | `~/.codewhale/mcp.json` 条目 | 直接 URL 连接 | 编辑器 `agent_servers` 自定义命令 |
| **生命周期** | 每个客户端会话生成 | 长运行守护进程 | 每个编辑器 agent 会话生成 |

当您希望其他 MCP 客户端可以使用 DeepSeek 工具时使用 `mcp add-self`。
当构建直接消费 API 的应用程序时使用 `serve --http`。
当编辑器想要将 DeepSeek 作为 ACP agent 交谈时使用 `serve --acp`。

### 验证

添加后，测试连接：

```bash
codewhale-tui mcp validate
codewhale-tui mcp tools codewhale
```

## 服务器字段

按服务器设置：

- `command`（字符串，必需）
- `args`（字符串数组，可选）
- `env`（对象，可选）
- `connect_timeout`、`execute_timeout`、`read_timeout`（秒，可选）
- `disabled`（布尔值，可选）
- `enabled`（布尔值，可选，默认为 `true`）
- `required`（布尔值，可选）：如果此服务器无法初始化，启动/连接验证失败。
- `enabled_tools`（数组，可选）：此服务器的允许工具列表。
- `disabled_tools`（数组，可选）：在 `enabled_tools` 之后应用的拒绝列表。

## 安全说明

MCP 工具现在通过与内置工具相同的工具审批框架流动。只读 MCP 助手（资源/提示列表和读取）可以在建议性审批模式下无提示运行，而有副作用的 MCP 工具需要审批。

您仍应仅配置您信任的 MCP 服务器，并将 MCP 服务器配置视为等同于在您的机器上运行代码。

## 故障排除

- 运行 `codewhale-tui doctor` 确认它解析的 MCP 配置路径以及是否存在。
- 在 TUI 中，运行 `/mcp validate` 刷新可见服务器/工具快照。
- 如果 MCP 配置缺失，运行 `codewhale-tui mcp init --force` 重新生成。
- 如果工具不出现，验证服务器命令从您的 shell 工作，并且服务器支持 MCP `tools/list`。

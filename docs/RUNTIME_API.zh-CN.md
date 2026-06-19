# 运行时 API 和集成契约

`codewhale app-server` 是规范的本地运行时 API 和控制平面。本地 SDK、基准测试主管、移动/远程控制客户端和编辑器集成与之对话，而不是屏幕抓取终端输出。它提供完整的 HTTP/SSE 运行时 API（`/v1/*`）、通过 stdio 的 JSON-RPC 控制传输以及手机友好的移动页面。`codewhale doctor --json` 提供机器可读的健康状态，`codewhale serve --acp` 通过 stdio 为 Zed 等编辑器说话 Agent Client Protocol。

`codewhale serve --http` / `serve --mobile` 仍是 `codewhale app-server --http` / `--mobile` 的**兼容性别名**；两者启动相同的服务器。新集成应以 `app-server` 为目标。

`codewhale exec` 是独立的一次性 headless 工作器路径（stream-json、fleet 工作器子进程、CI/基准测试原语）。它不是此 API 的一部分，但共享相同的运行时、provider/model 解析、权限 profile 和事件词汇表。

本文档是嵌入 DeepSeek 引擎的本地工作台应用程序（和其他本地主管）的稳定集成契约。

## 架构

```
本地主管 / SDK / 基准测试 harness
        │
        ├─ codewhale app-server --http     → HTTP/SSE 运行时 API (/v1/*)        [规范]
        ├─ codewhale app-server --mobile   → 运行时 API + 移动控制页面
        ├─ codewhale app-server --stdio    → 通过 stdio 的 JSON-RPC 2.0 控制传输
        ├─ codewhale doctor --json         → 机器可读的健康和 capability
        ├─ codewhale serve --acp           → 用于 Zed 等编辑器的 ACP stdio agent
        ├─ codewhale serve --mcp           → MCP stdio 服务器
        ├─ codewhale serve --http/--mobile → `app-server --http/--mobile` 的旧版别名
        └─ codewhale exec [args]           → 一次性 headless 工作器 (stream-json)
```

引擎作为本地进程运行。所有 API 默认绑定到 `localhost`。无托管中继、无 provider-token 托管、无 secret 泄露。

关于已完成轮次的拟议只读审计导出，见 [`docs/RECEIPTS.md`](RECEIPTS.md)。该文档是协议说明；收据 CLI/API surface 尚未实现。

## 运行时 API 入口点

| 入口 | 传输 | 用途 |
|---|---|---|
| `codewhale app-server --http` | HTTP/SSE 在 `127.0.0.1:7878` | 完整 `/v1/*` 运行时 API（规范） |
| `codewhale app-server --mobile` | HTTP/SSE 在 `0.0.0.0:7878` + `/mobile` | 运行时 API + 手机控制页面 |
| `codewhale app-server --stdio` | 通过 stdio 的 JSON-RPC 2.0 | 本地 SDK / 基准测试控制探测（无监听器） |
| `codewhale app-server` | HTTP 在 `127.0.0.1:8787` | 旧版进程内 app-server（`/healthz`、`/thread`、`/app`、`/prompt`、`/tool`、`/jobs`） |
| `codewhale serve --http` / `--mobile` | 与 `app-server --http`/`--mobile` 相同的服务器 | 兼容性别名 |

`app-server --http` 和 `--mobile` 启动通过 `serve --http` 历史访问的相同成熟运行时 API 服务器——没有路由或行为改变，因此下面文档化的每个端点在两个入口点上是相同的。运行时 API token 从 `--auth-token` 读取，然后 `CODEWHALE_RUNTIME_TOKEN`，然后 `DEEPSEEK_RUNTIME_TOKEN`；仅在环回绑定时使用 `--insecure-no-auth`。`serve` 兼容性别名保留其 `--insecure` 标志。

`--stdio` 控制传输是换行符分隔的 JSON-RPC 2.0。探测它而不花费模型 token：

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"healthz"}' \
  '{"jsonrpc":"2.0","id":2,"method":"capabilities"}' \
  '{"jsonrpc":"2.0","id":3,"method":"shutdown"}' \
  | codewhale app-server --stdio
```

`capabilities` 返回播告的方法族（`thread/*`、`app/*`、`prompt/*`）和完整方法列表；`thread/capabilities`、`app/capabilities` 和 `prompt/capabilities` 按族范围限定它。方法集在 `crates/app-server/src/lib.rs` 中通过漂移测试固定，因此 SDK 和基准测试客户端可以依赖它不会静默更改。

## 基准测试和 SDK 契约

app-server 的存在是为了让外部基准测试或 SDK 可以回答——而不是抓取 TUI 输出——*运行了什么路由、哪个 provider/model/推理/权限 profile 生效、发生了什么事件、使用了多少 token 以及运行如何完成*。持久 Thread/Turn/Item 数据模型已经携带了大部分这些；表格将每个基准测试需求映射到 harness 读取它的位置。

| 基准测试需求 | 来源 | 状态 |
|---|---|---|
| 路由 / 有效模型 | `TurnRecord` + thread `model`；per-run `--provider`/`--model` 覆盖 | 可用 |
| 权限 / 沙箱 / 审批 profile | thread `auto_approve`、sandbox + 审批策略 | 可用 |
| 运行 / thread / turn ID | `thread_id`、`turn_id`、SSE 事件信封 | 可用 |
| 事件流 | `GET /v1/threads/{id}/events`（重放 + 实时 SSE）| 可用 |
| 轮次状态 / 终端分类 | `TurnRecord.status` + 错误摘要 | 可用 |
| Token 使用量 | `TurnRecord.usage`；通过 `GET /v1/usage` 聚合 | 可用 |
| 单次读取运行收据（路由 + 使用量 + 成本）| `GET /v1/threads/{id}/turns/{turn_id}/receipt` | 提议中（[RECEIPTS.md](RECEIPTS.md)）|

对于一次性/headless 基准测试运行，优先使用带显式 `--provider <id> --model <id>` 的 `codewhale exec`，以便失败时识别确切的 provider/model 对。当 harness 需要启动/恢复/引导/中断轮次、列出模型/capabilities、跟随事件流或读取使用时，使用 `app-server`。两条路径共享相同的运行时，因此路由有效模型解析和事件词汇表匹配。

### 发布冒烟测试

`scripts/release/app-server-smoke.sh` 是提交的前置发布检查：

```bash
scripts/release/app-server-smoke.sh                 # stdio 健康/capabilities 探测（无 token）
scripts/release/app-server-smoke.sh --matrix        # + 打印配置的 provider/model 矩阵
scripts/release/app-server-smoke.sh --matrix --real # + 每个 provider 执行一个廉价的 sentinel
```

stdio 探测针对一次性配置运行，因此它从不读取真实密钥。矩阵从 `codewhale auth list` 发现配置的 provider，映射每个到廉价模型（用 `SMOKE_MODEL_<SLUG>` 覆盖每个 provider），跳过未配置的 provider，并对未映射的大声失败。`auth list` 仅报告存在标志，exec 输出通过 redactor 传递，因此 secret 从不打印。解析器在针对假 `codewhale` 二进制文件的 `scripts/release/app-server-smoke.test.sh` 中有覆盖。

## ACP stdio 适配器：`codewhale serve --acp`

`codewhale serve --acp` 通过换行符分隔的 stdio 为 ACP 兼容编辑器客户端说话 JSON-RPC 2.0。初始适配器实现 ACP 基线：

- `initialize`
- `session/new`
- `session/prompt`
- `session/cancel`

提示请求通过配置的 DeepSeek 客户端和当前默认模型路由。响应作为 `session/update` agent 消息块发出，后跟带有 `stopReason: "end_turn"` 的 `session/prompt` 响应。

适配器有意保守：它尚未通过 ACP 暴露 shell 工具、文件写入工具、检查点重放或会话加载。对于完整的本地运行时 API 使用 `codewhale serve --http`，当另一个客户端需要 DeepSeek 的工具作为 MCP 工具时使用 `codewhale serve --mcp`。

## Capability 端点：`codewhale doctor --json`

返回描述当前安装就绪状态的 JSON 对象。适合从 macOS 工作台进行健康检查轮询。

```bash
codewhale doctor --json
```

### 响应 schema（关键字段）

| 字段 | 类型 | 描述 |
|---|---|---|
| `version` | string | 已安装版本（例如 `"0.8.9"`）|
| `config_path` | string | 解析的配置文件路径 |
| `config_present` | bool | 配置文件是否存在 |
| `workspace` | string | 默认工作区目录 |
| `api_key.source` | string | `env`、`config` 或 `missing` |
| `base_url` | string | API 基础 URL |
| `default_text_model` | string | 默认模型 |
| `memory.enabled` | bool | 记忆功能是否开启 |
| `memory.path` | string | 记忆文件路径 |
| `memory.file_present` | bool | 记忆文件是否存在 |
| `mcp.config_path` | string | MCP 配置文件路径 |
| `mcp.present` | bool | MCP 配置是否存在 |
| `mcp.servers` | array | 每个服务器的健康状态：`{name, enabled, status, detail}` |
| `skills.selected` | string | 解析的 skills 目录 |
| `skills.global.path` / `.present` / `.count` | — | CodeWhale 全局 skills 目录（`~/.codewhale/skills`，支持旧版 `~/.deepseek/skills`）|
| `skills.agents.path` / `.present` / `.count` | — | 工作区 `.agents/skills/` 目录 |
| `skills.agents_global.path` / `.present` / `.count` | — | agentskills.io 全局 skills 目录（`~/.agents/skills`）|
| `skills.local.path` / `.present` / `.count` | — | `skills/` 目录 |
| `skills.opencode.path` / `.present` / `.count` | — | `.opencode/skills/` 目录 |
| `skills.claude.path` / `.present` / `.count` | — | `.claude/skills/` 目录 |
| `tools.path` / `.present` / `.count` | — | 全局工具目录 |
| `plugins.path` / `.present` / `.count` | — | 全局插件目录 |
| `sandbox.available` | bool | 此 OS 上沙箱是否可用 |
| `sandbox.kind` | string 或 null | 沙箱种类（例如 `"macos_seatbelt"`）|
| `storage.spillover.path` / `.present` / `.count` | — | 工具输出溢出目录 |
| `storage.stash.path` / `.present` / `.count` | — | Composer 暂存 |

### 示例

```json
{
  "version": "0.8.9",
  "config_path": "/Users/you/.codewhale/config.toml",
  "config_present": true,
  "workspace": "/Users/you/projects/codewhale-tui",
  "api_key": {
    "source": "env"
  },
  "base_url": "https://api.deepseek.com/beta",
  "default_text_model": "deepseek-v4-pro",
  "memory": {
    "enabled": false,
    "path": "/Users/you/.codewhale/memory.md",
    "file_present": true
  },
  "mcp": {
    "config_path": "/Users/you/.codewhale/mcp.json",
    "present": true,
    "servers": []
  },
  "skills": {
    "selected": "/Users/you/.codewhale/skills",
    "global": {
      "path": "/Users/you/.codewhale/skills",
      "present": true,
      "count": 3
    }
  },
  "sandbox": {
    "available": true,
    "kind": "macos_seatbelt"
  }
}
```

## 运行时 API 端点

### 线程端点

- `POST /v1/threads` - 创建新线程
- `GET /v1/threads` - 列出线程
- `GET /v1/threads/{id}` - 获取线程
- `DELETE /v1/threads/{id}` - 删除线程

### 轮次端点

- `POST /v1/threads/{id}/turns` - 创建轮次
- `GET /v1/threads/{id}/turns` - 列出轮次
- `GET /v1/threads/{id}/turns/{turn_id}` - 获取轮次
- `GET /v1/threads/{id}/turns/{turn_id}/events` - 获取轮次事件流

### 事件端点

- `GET /v1/threads/{id}/events` - 获取线程事件流（SSE）

### 使用量端点

- `GET /v1/usage` - 获取使用量统计

### 应用端点

- `GET /healthz` - 健康检查
- `GET /app/status` - 应用状态
- `POST /app/interrupt` - 中断活动轮次

## 认证

运行时 API 使用 token 认证：

```bash
# 使用环境变量
export CODEWHALE_RUNTIME_TOKEN=your-token

# 使用 CLI 标志
codewhale app-server --auth-token your-token
```

对于开发，使用 `--insecure-no-auth` 禁用认证：

```bash
codewhale app-server --insecure-no-auth
```

## 使用示例

### 创建线程

```bash
curl -X POST http://127.0.0.1:7878/v1/threads \
  -H "Authorization: Bearer $CODEWHALE_RUNTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"metadata": {"name": "my-thread"}}'
```

### 发送消息

```bash
curl -X POST http://127.0.0.1:7878/v1/threads/{thread_id}/turns \
  -H "Authorization: Bearer $CODEWHALE_RUNTIME_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content": "Hello, DeepSeek!"}'
```

### 跟随事件流

```bash
curl -N http://127.0.0.1:7878/v1/threads/{thread_id}/events \
  -H "Authorization: Bearer $CODEWHALE_RUNTIME_TOKEN"
```

## 错误处理

API 返回标准 HTTP 状态码和 JSON 错误响应：

```json
{
  "error": {
    "code": "invalid_request",
    "message": "Missing required field: content"
  }
}
```

常见错误码：

- `400 invalid_request` - 请求格式错误
- `401 unauthorized` - 缺少或无效的 token
- `404 not_found` - 资源不存在
- `500 internal_error` - 服务器内部错误

## 速率限制

API 当前无限速。未来的版本可能会引入速率限制。

## SDK 支持

CodeWhale 为以下语言提供 SDK：

- Python（即将推出）
- JavaScript/TypeScript（即将推出）
- Rust（直接使用 crates）

## 集成示例

### Python 集成

```python
import requests

API_BASE = "http://127.0.0.1:7878"
TOKEN = "your-token"
HEADERS = {"Authorization": f"Bearer {TOKEN}"}

# 创建线程
response = requests.post(
    f"{API_BASE}/v1/threads",
    headers=HEADERS,
    json={"metadata": {"name": "my-thread"}}
)
thread_id = response.json()["id"]

# 发送消息
response = requests.post(
    f"{API_BASE}/v1/threads/{thread_id}/turns",
    headers=HEADERS,
    json={"content": "Hello!"}
)

# 跟随事件流
events = requests.get(
    f"{API_BASE}/v1/threads/{thread_id}/events",
    headers=HEADERS,
    stream=True
)
for line in events.iter_lines():
    if line:
        print(line.decode())
```

### JavaScript 集成

```javascript
const API_BASE = "http://127.0.0.1:7878";
const TOKEN = "your-token";
const HEADERS = { "Authorization": `Bearer ${TOKEN}` };

// 创建线程
const threadRes = await fetch(`${API_BASE}/v1/threads`, {
  method: "POST",
  headers: { ...HEADERS, "Content-Type": "application/json" },
  body: JSON.stringify({ metadata: { name: "my-thread" } })
});
const { id: threadId } = await threadRes.json();

// 发送消息
await fetch(`${API_BASE}/v1/threads/${threadId}/turns`, {
  method: "POST",
  headers: { ...HEADERS, "Content-Type": "application/json" },
  body: JSON.stringify({ content: "Hello!" })
});

// 跟随事件流
const events = await fetch(
  `${API_BASE}/v1/threads/${threadId}/events`,
  { headers: HEADERS }
);
for await (const line of events.body.getLines()) {
  console.log(line);
}
```

## 故障排除

### 连接被拒绝

确保 `codewhale app-server` 正在运行：

```bash
codewhale app-server --http
```

### 401 Unauthorized

检查 token 是否正确设置：

```bash
echo $CODEWHALE_RUNTIME_TOKEN
```

### 线程不存在

确保使用正确的线程 ID。列出可用线程：

```bash
curl http://127.0.0.1:7878/v1/threads \
  -H "Authorization: Bearer $CODEWHALE_RUNTIME_TOKEN"
```

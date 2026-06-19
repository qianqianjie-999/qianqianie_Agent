# Agent Fleet

Agent Fleet 是用于持久性多工作器运行的本地优先控制平面。它**不是**一个独立的执行引擎：fleet 工作器是由 fleet 启动和持久跟踪的headless `codewhale exec` 运行。见 [AGENT_RUNTIME.md](AGENT_RUNTIME.md) 了解子智能体、`exec` 和 fleet 如何在单一持久运行时上收敛。在产品语言中，用户可能仍"打开子智能体"；在架构语言中，持久嵌套工作应该是带有角色的 fleet 支持的工作器。

当工作需要重试、睡眠/重启存活、远程执行、收据或账本审计跟踪时，使用 Fleet 而不是短寿命的 `agent` 扇出。初始 CLI surface 是：

```sh
codewhale fleet init
codewhale fleet run tasks.json --max-workers 4
codewhale fleet status
codewhale fleet inspect <worker-id>
codewhale fleet logs <worker-id>
codewhale fleet artifacts <worker-id>
codewhale fleet interrupt <worker-id>
codewhale fleet restart <worker-id>
codewhale fleet stop --all
```

Fleet 状态存储在 `.codewhale/fleet.jsonl` 下工作区中。工作器日志和适配器日志存储在 `.codewhale/fleet/` 和 `.codewhale/fleet-host/` 下。

## 命名：模式、WhaleFlow、Fleet 和 Swarm

这些名称描述不同的层，而不是相互竞争的系统。Agent、Plan 和 YOLO 保持权限/工作模式。WhaleFlow 是编排覆盖层，当任务需要持续工作流时可以在这些模式之上运行。

- **WhaleFlow** 是可重复的工作流计划和我面向的编排覆盖层：决定下一步运行哪些阶段和 agent 的脚本/IR，保持中间结果不在主对话中，可以检查或重新运行。WhaleFlow 运行应该有可见的进度视图和清晰的活动 header 状态，而不是感觉像一个隐藏的后台任务。
- **Fleet** 是执行底层：headless 工作器、本地/SSH 主机、信任策略、租约、心搏、日志、收据和状态 API。
- **Swarm** 是 WhaleFlow 内部的高扇出行为。它在 v0.8.61 中是受限的：`/swarm` 不能复活仅提示的子智能体扇出。一旦持久的 worker 和 goal 重新分派底层可用，它应该编译成 WhaleFlow 支持的 fleet 运行。

UI 指导：保持主对话记录平静。WhaleFlow 运行应显示为紧凑的进度卡片，加上带有阶段名称、工作器计数、收据的 Work/Agents 侧边栏行，以及用于子工作器的嵌套缩进。谨慎使用 whale 标记作为活动 header/状态信号；避免为每个工作器重复 emoji 密集的行。

## 任务规格

`codewhale fleet run` 接受 JSON 或 TOML。最小 JSON 规格：

```json
{
  "name": "local smoke",
  "tasks": [
    {
      "id": "lint",
      "name": "Lint",
      "instructions": "Run the lint check and report failures.",
      "expected_artifacts": ["log"]
    }
  ]
}
```

工作器是可选的。如果省略，CodeWhale 创建本地工作器槽直到 `--max-workers`。

任务规格在 Rust 中类型化，并将验证数据与工作器对话记录分开。任务可以声明：

- `id`、`name`、`description`、`objective` 和 `instructions`
- `worker` 角色、工具配置文件、工具和所需 capabilities
- `workspace` 根、所需文件、可写路径和环境允许列表
- `input_files`、额外 `context`、`budget`、`timeout_seconds` 和 `retry_policy`
- `expected_artifacts`、`scorer`、`tags` 和自由形式的 `metadata`

工作器在 `.codewhale/fleet/` 下编写有限的工件文件，只在账本中记录工件引用：种类、路径、校验和、MIME 类型和大小。收据记录 `pass`、`fail`、`partial`、`skip` 或 `timeout`；失败的收据也可以将源标记为 `transport`、`task` 或 `verifier`。`codewhale fleet status` 单独显示那些失败源计数。

确定性内置评分器是 `exit_code`、`file_exists`、`regex_match` 和 `json_path`。规格也可以声明 `command`、`code_whale_verifier_prompt` 或 `manual`；那些在显式验证器通过完成之前记录部分收据。

### 使用角色预设

任务可以引用角色名称，fleet 管理器从角色注册表填充默认值。内置角色（`smoke-runner`、`reviewer`、`builder`、`read-only`）始终可用；在 `[fleet.roles]` 中定义您自己的。

```json
{
  "name": "smoke check",
  "tasks": [
    {
      "id": "lint",
      "name": "Lint check",
      "instructions": "Run lint and report failures.",
      "worker": { "role": "smoke-runner" },
      "expected_artifacts": ["log"]
    }
  ]
}
```

任务继承角色的工具配置、预算和超时。您可以在任务规格中覆盖任何字段：

```json
{
  "id": "deep-review",
  "name": "Deep review",
  "instructions": "Review the entire crate for soundness issues.",
  "worker": {
    "role": "reviewer",
    "tools": ["cargo", "rg", "git"],
    "capabilities": ["rust"]
  },
  "input_files": ["crates/**/*.rs"],
  "budget": { "max_tokens": 32000 },
  "expected_artifacts": ["log", "report"],
  "scorer": { "kind": "regex_match", "path": ".codewhale/fleet/report.md", "pattern": "finding|all clear" }
}
```

### 多任务运行示例

单个 fleet 运行可以并行分派多个独立任务：

```json
{
  "name": "CI gate",
  "tasks": [
    {
      "id": "check",
      "name": "Compile check",
      "instructions": "Run cargo check --workspace and report errors.",
      "worker": { "role": "builder" },
      "expected_artifacts": ["log"],
      "scorer": { "kind": "exit_code" }
    },
    {
      "id": "clippy",
      "name": "Clippy lint",
      "instructions": "Run cargo clippy --workspace and report warnings.",
      "worker": { "role": "reviewer", "tools": ["cargo", "cargo-clippy"] },
      "expected_artifacts": ["log"],
      "scorer": { "kind": "exit_code" }
    },
    {
      "id": "security",
      "name": "Secret audit",
      "instructions": "Search for plaintext secrets and report any matches.",
      "worker": { "role": "read-only", "tools": ["rg"] },
      "input_files": ["crates/**/*.rs"],
      "expected_artifacts": ["log", "report"],
      "retry_policy": { "max_attempts": 1 }
    }
  ]
}
```

## 警报

Fleet 警报默认禁用。调用方必须在发送任何内容之前提供启用的警报配置。路由匹配类型化的 fleet 事件类，而不是日志字符串：

- `stale`
- `restart_exhausted`
- `needs_human`
- `budget_exceeded`
- `verifier_failed`
- `run_completed`

适配器配置存储环境变量名称，而不是 secret 值。发送时代码从环境或未来的 secrets provider 解析这些名称。账本记录只存储审计标签如 `slack`、`webhook` 或 `pagerduty`；持久化在账本中的任务规格会删除 webhook URL 和路由密钥。

示例警报配置形状：

```json
{
  "enabled": true,
  "dry_run": true,
  "routes": [
    {
      "class": "run_completed",
      "adapter": "slack",
      "env": {
        "SLACK_WEBHOOK": "..."
      }
    }
  ]
}
```

## 角色注册表

在 `~/.codewhale/config.toml` 中定义自定义角色：

```toml
[fleet.roles.smoke-runner]
tools = ["cargo", "rustc"]
capabilities = ["rust"]
budget = { max_tokens = 8000 }
timeout_seconds = 300

[fleet.roles.reviewer]
tools = ["cargo", "rg", "git"]
capabilities = ["rust"]
budget = { max_tokens = 16000 }
timeout_seconds = 600

[fleet.roles.builder]
tools = ["cargo", "rustc", "cargo-expand"]
capabilities = ["rust"]
budget = { max_tokens = 32000 }
timeout_seconds = 900

[fleet.roles.read-only]
tools = ["rg", "git"]
capabilities = []
budget = { max_tokens = 4000 }
timeout_seconds = 120
```

## 工作器工具配置文件

工具配置文件控制每个工作器可以访问哪些工具：

```json
{
  "name": "tool profile",
  "tools": ["cargo", "rg", "git", "shell"],
  "shell": {
    "allow": true,
    "sandbox": "workspace-write",
    "timeout_seconds": 60
  }
}
```

## 预算和超时

为任务指定 token 预算和超时：

```json
{
  "budget": {
    "max_tokens": 16000,
    "max_cost": 0.50
  },
  "timeout_seconds": 600
}
```

## 重试策略

为任务指定重试策略：

```json
{
  "retry_policy": {
    "max_attempts": 3,
    "backoff_seconds": 30,
    "retry_on": ["transport", "timeout"]
  }
}
```

## 工件

工作器可以产生工件文件：

```json
{
  "expected_artifacts": ["log", "report", "diff"]
}
```

工件在 `.codewhale/fleet/<worker-id>/` 下创建。

## 验证器

内置评分器类型：

- `exit_code`：检查命令退出码
- `file_exists`：检查文件是否存在
- `regex_match`：检查文件内容是否匹配正则表达式
- `json_path`：检查 JSON 文件中的值

```json
{
  "scorer": {
    "kind": "regex_match",
    "path": ".codewhale/fleet/report.md",
    "pattern": "all clear|no issues"
  }
}
```

## 状态和检查

Fleet 状态：

- `pending`：任务正在等待工作器
- `running`：任务正在运行
- `completed`：任务成功完成
- `failed`：任务失败
- `cancelled`：任务被取消

检查运行状态：

```bash
codewhale fleet status
codewhale fleet inspect <worker-id>
codewhale fleet logs <worker-id>
```

## 取消和中断

取消正在运行的任务：

```bash
codewhale fleet interrupt <worker-id>
codewhale fleet stop --all
```

## 故障排除

### 工作器未启动

检查 fleet 配置和工作区权限。

### 任务超时

增加 `timeout_seconds` 或检查工作器是否卡住。

### 验证器失败

检查评分器配置和预期工件是否正确生成。

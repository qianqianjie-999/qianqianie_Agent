# 配置

codewhale 从 TOML 配置文件和环境变量读取配置。在进程启动时，
如果存在工作区本地的 `.env` 文件，它也会加载它。
使用跟踪的 `.env.example` 作为模板；复制到 `.env`，
然后只编辑你需要的 provider 和安全旋钮。

## 项目指令和仓库权威

每个仓库可以携带两个不同的、互补的文件：

- **`AGENTS.md`** — 跨智能体的**项目指令**（散文）。这是"智能体应该如何在此仓库工作"
  的规范文件。运行 `/init` 来搭建一个。`CLAUDE.md` 和 `.claude/instructions.md`
  作为兼容性回退被读取。
- **`.codewhale/constitution.json`** — CodeWhale 特有的**仓库权威/优先级策略**：
  当本地来源冲突时，CodeWhale 应该首先信任什么，以及在声称任务完成之前要验证什么。
  `.codewhale/` 位于仓库内部（类似于 `.github/`）。示例：

  ```json
  {
    "schema_version": 1,
    "authority": [
      "current user request",
      "live code and tests",
      "GitHub issue/PR details",
      "AGENTS.md",
      "memory",
      "old handoffs"
    ],
    "protected_invariants": [
      "do not break old-session transcript replay"
    ],
    "branch_policy": "PRs target the integration branch, not main",
    "verification_policy": {
      "before_claiming_done": ["run focused tests", "read changed files back"]
    },
    "escalate_when": [
      "a destructive action was not explicitly authorized"
    ]
  }
  ```

  所有字段都是可选的。当存在时，该文件被渲染为高层权威块中的简洁散文，
  并优先于旧的 `WHALE.md`。

  这是 CodeWhale 层次结构中的**本地法律**层：
  *基础神话与全球宪法*（`prompts/constitution.md` 中的模型提示，
  包括 Brother Whale 身份锚）→
  *仓库宪法*（`.codewhale/constitution.json`，即此文件）→
  *任务包*（当前目标）→
  *运行时策略*（在代码中强制执行的权限/沙箱/成本限制）。
  仓库宪法给出决策规则；它不替换全球宪法或当前用户请求。

> **`WHALE.md` 已弃用。** 它与 `AGENTS.md` 令人困惑地重叠。
> CodeWhale 仍然**读取**现有的 `WHALE.md`（在 `AGENTS.md` 之下），
> 以便旧仓库继续工作，并发出弃用通知，但它不再被创建或推荐，
> 并将在弃用窗口后从默认发现中删除。将普通指令移到 `AGENTS.md`，
> CodeWhale 特有的权威策略移到 `.codewhale/constitution.json`。
> （模型提示中附带的中共CodeWhale 宪法是另一回事，不受影响。）

## 它在哪里查找

默认配置路径：

- `~/.codewhale/config.toml`
- 旧版回退：`~/.deepseek/config.toml`

覆盖：

- CLI：`codewhale --config /path/to/config.toml`
- 环境：`CODEWHALE_CONFIG_PATH=/path/to/config.toml`
- 旧环境别名：`DEEPSEEK_CONFIG_PATH=/path/to/config.toml`

如果两者都设置了，`--config` 优先。环境变量覆盖在文件加载后应用。

### 用户工作区条目

对于应该存在于用户全局配置而不是仓库中的 shell 选择加入，
添加一个工作区范围的条目：

```toml
[workspace.'/absolute/path/to/project']
allow_shell = true
```

该条目仅在启动时工作区路径与表键匹配时适用。
旧的 `[projects."/absolute/path/to/project"]` 表也被接受用于此用户拥有的覆盖。

在交互模式下，per-project 覆盖
`<workspace>/.codewhale/config.toml` 在此用户条目之后应用。
项目级的 `allow_shell = false` 仍然优先。

### Per-project 覆盖 (#485)

当 TUI 在包含 `<workspace>/.codewhale/config.toml` 文件的工作区启动时，
该文件中声明的值合并到全局配置之上。
当 CodeWhale 路径不存在时，仍读取旧的
`<workspace>/.deepseek/config.toml` 文件。
这让仓库锁定自己的 provider、模型、沙箱策略或审批策略，
而无需触及用户的 `~/.codewhale/config.toml`。
传递 `--no-project-config` 以跳过一次启动的覆盖。

项目覆盖中支持的键（仅限顶级字段）：

| 键 | 效果 |
|---|---|
| `provider` | 切换后端（例如企业仓库的 `"nvidia-nim"`） |
| `model` | 覆盖 `default_text_model` |
| `api_key` | 使用 per-repo key（通常从 `.env` 读取，**不要提交**） |
| `base_url` | 指向自托管端点 |
| `reasoning_effort` | 为复杂仓库强制 `"high"` / `"max"` |
| `verbosity` | 使用 `"normal"` 或 `"concise"` 提示/输出规范 |
| `approval_policy` | `"never"` / `"on-request"` / `"untrusted"` 用于固执的仓库 |
| `sandbox_mode` | `"read-only"` / `"workspace-write"` / `"danger-full-access"` |
| `mcp_config_path` | per-repo MCP 服务器集 |
| `notes_path` | 在仓库中保持笔记 |
| `max_subagents` | 为受限仓库限制并发（限制为 1..=20） |
| `allow_shell` | 在 `false` 时限制 shell 工具访问 |

覆盖有意缩小范围——它涵盖仓库维护者最可能想要跨贡献者标准化的字段。
其他设置（skills_dir、hooks、capacity、retry 等）保持用户全局。
如果你的仓库需要更多，请提交一个描述具体用例的 issue。

`codewhale` facade 和 `codewhale-tui` 二进制文件共享相同的配置文件，
用于 DeepSeek 认证和模型默认值。
`codewhale auth set --provider deepseek`（以及旧的 `codewhale login --api-key ...` 别名）
将 key 保存到 `~/.codewhale/config.toml`（如有必要，在首次启动时迁移旧的 `~/.deepseek/config.toml`），
`codewhale --model deepseek-v4-flash` 被转发到 TUI 作为 `DEEPSEEK_MODEL`。

凭证查找在任何显式 CLI `--api-key` 之后使用 `config -> keyring -> env`。
运行 `codewhale auth status` 检查活动 provider 的配置文件、
OS keyring 后端、环境变量、获胜来源和不打印 key 本身的前四位标签。
该命令仅探测活动 provider 的 keyring 条目。

对于托管的、通用 OpenAI 兼容的或自托管的 provider，
设置 `provider = "nvidia-nim"`、`"openai"`、`"atlascloud"`、`"wanjie-ark"`、
`"volcengine"`、`"openrouter"`、`"xiaomi-mimo"`、`"novita"`、`"fireworks"`、
`"siliconflow"`、`"siliconflow-CN"`、`"arcee"`、`"moonshot"`、`"sglang"`、
`"vllm"` 或 `"ollama"`，或传递 `codewhale --provider <name>`。
有关 provider 注册表（包括认证变量、默认 base URL、模型 ID 和能力元数据），
请参阅 [PROVIDERS.md](PROVIDERS.md)。
facade 将 provider 凭证保存到共享用户配置，并将解析的 key、base URL、provider
和模型转发到 TUI 进程。使用
`codewhale auth set --provider nvidia-nim --api-key "YOUR_NVIDIA_API_KEY"`
或 `codewhale auth set --provider openai --api-key "YOUR_OPENAI_COMPATIBLE_API_KEY"`
或 `codewhale auth set --provider atlascloud --api-key "YOUR_ATLASCLOUD_API_KEY"`
或 `codewhale auth set --provider wanjie-ark --api-key "YOUR_WANJIE_API_KEY"`
或 `codewhale auth set --provider xiaomi-mimo --api-key "YOUR_XIAOMI_KEY"`
或 `codewhale auth set --provider fireworks --api-key "YOUR_FIREWORKS_API_KEY"`
或 `codewhale auth set --provider siliconflow --api-key "YOUR_SILICONFLOW_API_KEY"`
或 `codewhale auth set --provider arcee --api-key "YOUR_ARCEE_API_KEY"`
通过 facade 保存 provider key。通用 `openai` provider 默认为
`https://api.openai.com/v1`，接受 `OPENAI_BASE_URL`，默认为 OpenAI 兼容网关的
`deepseek-v4-pro`。`atlascloud` 默认为 `https://api.atlascloud.ai/v1`，
接受 `ATLASCLOUD_BASE_URL`，使用 `deepseek-ai/deepseek-v4-flash` 作为其默认模型。
`wanjie-ark` 指向 Wanjie Ark 的 OpenAI 兼容端点
`https://maas-openapi.wanjiedata.com/api/v1`，默认为 `deepseek-reasoner`，
并原样传递模型 ID，因为 Wanjie 模型访问是账户范围的。
SGLang、vLLM 和 Ollama 是自托管的，默认情况下可以无需 API key 运行。
Ollama 默认为 `http://localhost:11434/v1`，并原样发送模型标签，
如 `codewhale-coder:1.3b` 或 `qwen2.5-coder:7b`。
自托管 provider 和 loopback 自定义 URL（`localhost`、`127.0.0.1`、`[::1]`、`0.0.0.0`）
默认不读取密钥存储，除非明确请求 API-key 认证；
当本地服务器确实需要 bearer 认证时，使用环境变量或配置文件 key。
SiliconFlow 默认为 `https://api.siliconflow.com/v1`，接受 `SILICONFLOW_BASE_URL`，
默认为 `deepseek-ai/DeepSeek-V4-Pro`。
`provider = "siliconflow-CN"` 选择中国区域默认 `https://api.siliconflow.cn/v1`，
同时共享相同的 `[providers.siliconflow]` 表和 `SILICONFLOW_API_KEY` 凭证槽。
Arcee AI 默认为 `https://api.arcee.ai/api/v1`，接受 `ARCEE_BASE_URL`，
默认使用 `trinity-large-thinking` 进行 CodeWhale 智能体工作。
`trinity-large-preview` 也被列为直接 Arcee API 模型；
OpenRouter 的 `arcee-ai/trinity-large-thinking` 保持 OpenRouter 命名空间形式，
而直接 Arcee provider 使用裸 `trinity-large-thinking` ID。
直接 Arcee 大模型 API 调用被跟踪为 256K-context BF16 服务；
Thinking 具有推理能力，而 Preview 未标记为思考模型。

### 自定义 OpenAI 兼容网关

对于实现 OpenAI Chat Completions API 的第三方服务，
使用内置的 `openai` provider 名称并将其 provider 表指向网关：

```toml
provider = "openai"
default_text_model = "your-model-id"

[providers.openai]
api_key = "YOUR_OPENAI_COMPATIBLE_API_KEY"
base_url = "https://your-gateway.example/v1"
```

不要发明自定义 provider 名称；`provider` 必须是上面列出的已知 provider 之一。
将端点放在 `[providers.openai]` 下，而不是旧的顶级 `base_url`，
这样 OpenAI 兼容 provider 就能接收它。
`default_text_model` 是发送到网关的模型 ID；
如果你在一个配置中保留多个 provider 表，
`[providers.openai].model` 可以用作 OpenAI-provider 特定覆盖。

如果网关接受 `POST /chat/completions` 但拒绝 `/v1/chat/completions`，
请设置 provider 本地的 `path_suffix`：

```toml
[providers.openai]
base_url = "https://your-gateway.example/v1"
path_suffix = "/chat/completions"
```

后缀仅适用于聊天完成请求。模型列表和 DeepSeek beta 路径保持其内置路由，
因此通用网关覆盖不会意外重写 `/models` 或 `/beta/completions`。

对于证书损坏或被拦截的私有网关，首选 `SSL_CERT_FILE` 和可信 CA 捆绑包。
作为最后手段，provider 表可以设置 `insecure_skip_tls_verify = true`；
这仅对活动 LLM provider 客户端禁用证书验证，
使其他 HTTP 客户端保持不变，并在 `codewhale doctor` 中报告。

默认允许 Ollama、SGLang 和 vLLM 等本地 HTTP 端点使用 localhost
或 loopback 地址。对于非本地的 `http://` 网关，
仅在可信网络上用 `DEEPSEEK_ALLOW_INSECURE_HTTP=1` 启动：

```bash
DEEPSEEK_ALLOW_INSECURE_HTTP=1 codewhale
```

需要额外请求头的第三方 OpenAI 兼容网关可以在顶级或 provider 表下设置
`http_headers = { "X-Model-Provider-Id" = "your-model-provider" }`，
例如 `[providers.deepseek]`。配置后，codewhale 在模型 API 请求上发送这些自定义头。
等效的环境覆盖是 `DEEPSEEK_HTTP_HEADERS`，
使用逗号分隔的 `name=value` 对，例如
`X-Model-Provider-Id=your-model-provider,X-Gateway-Route=dev`。
`Authorization` 和 `Content-Type` 由客户端管理，不被此设置覆盖。

### 视觉模型

CodeWhale 的聊天 provider 和 `image_analyze` 工具是分开配置的。
主聊天路径保持选定的文本/工具 provider；
当 `vision_model` 功能启用时，图像分析通过 `[vision_model]` 运行。

小米当前的图像理解文档包括 `mimo-v2.5` 用于图像输入。
要使用 MiMo 进行 `image_analyze`，请明确配置视觉模型：

```toml
[features]
vision_model = true

[vision_model]
model = "mimo-v2.5"
api_key = "YOUR_XIAOMI_KEY"
base_url = "https://api.xiaomimimo.com/v1"
```

上面的示例使用小米 MiMo 的按量付费 OpenAI 兼容端点。
如果你正在使用 Token Plan key（`tp-...`）用于 `[vision_model]`，
你必须明确设置 `base_url`，因为此通用 OpenAI 兼容块不会自动选择 MiMo 端点。
新加坡账户使用 `https://token-plan-sgp.xiaomimimo.com/v1`，
中国区域账户使用 `https://token-plan-cn.xiaomimimo.com/v1`。

要在已解析路径上引导 MCP 和 skills 目录，请运行 `codewhale-tui setup`。
要仅搭建 MCP，请运行 `codewhale-tui mcp init`。

注意：setup、doctor、mcp、features、sessions、resume/fork、exec、review
和 eval 是 `codewhale-tui` 二进制文件的子命令。
`codewhale` 调度程序暴露一组不同的命令
（`auth`、`config`、`model`、`thread`、`sandbox`、`app-server`、`mcp-server`、`completion`），
并将普通提示转发到 `codewhale-tui`。

### 启动更新检查

默认情况下，TUI 启动后台检查以获取最新的稳定 CodeWhale release，
仅当有更新的 release 可用且官方 release 资源完整时才显示简短 toast。

为空气隔离、企业代理或托管桌面环境完全禁用启动检查：

```toml
[update]
check_for_updates = false
```

要将启动检查重定向到内部端点，请设置 `update_uri`，
该端点返回 GitHub 兼容的 latest-release JSON。
带有 `tag_name` 字段的最小镜像元数据被接受；
如果存在 `assets`，CodeWhale 要求与官方 release 相同的上传资源集，
然后才显示 toast。

```toml
[update]
check_for_updates = true
update_uri = "https://internal.mirror.example/codewhale/releases/latest"
```

当 `update_uri` 未设置时，启动检查遵循 release 镜像环境变量，
如 `CODEWHALE_RELEASE_BASE_URL`，然后回退到官方 GitHub API 端点。
如果配置的 `update_uri` 无法获取或解析，且设置了 release 镜像环境变量，
TUI 会回退到该镜像而不是使启动失败。

## 配置 profiles

你可以在同一文件中定义多个 profile：

```toml
api_key = "PERSONAL_KEY"
default_text_model = "deepseek-v4-pro"

[profiles.work]
api_key = "WORK_KEY"
base_url = "https://api.deepseek.com/beta"

[profiles.nvidia-nim]
provider = "nvidia-nim"
api_key = "NVIDIA_KEY"
base_url = "https://integrate.api.nvidia.com/v1"
default_text_model = "deepseek-ai/deepseek-v4-pro"

[profiles.fireworks]
provider = "fireworks"
default_text_model = "accounts/fireworks/models/deepseek-v4-pro"

[profiles.siliconflow]
provider = "siliconflow"
default_text_model = "deepseek-ai/DeepSeek-V4-Pro"

[profiles.siliconflow.providers.siliconflow]
base_url = "https://api.siliconflow.com/v1"

[profiles.openai-compatible]
provider = "openai"

[profiles.openai-compatible.providers.openai]
base_url = "https://openai-compatible.example/v4"
model = "glm-5"

[profiles.atlascloud]
provider = "atlascloud"

[profiles.atlascloud.providers.atlascloud]
base_url = "https://api.atlascloud.ai/v1"
model = "deepseek-ai/deepseek-v4-flash"

[profiles.sglang]
provider = "sglang"
base_url = "http://localhost:30000/v1"
default_text_model = "deepseek-ai/DeepSeek-V4-Pro"

[profiles.vllm]
provider = "vllm"
base_url = "http://localhost:8000/v1"
default_text_model = "deepseek-ai/DeepSeek-V4-Pro"

[profiles.ollama]
provider = "ollama"
base_url = "http://localhost:11434/v1"
default_text_model = "codewhale-coder:1.3b"
```

选择一个 profile：

- CLI：`codewhale --profile work`
- 环境：`DEEPSEEK_PROFILE=work`

如果选择了 profile 但缺失，codewhale 会退出并列出可用 profile 的错误。

## Harness Profiles

v0.9 添加了用于模型特定运行框架姿态的配置数据模型。
这是一个预览模式：它可以被解析和测试，但运行时 provider/模型选择和
提示/工具行为在稍后的 v0.9 切片中连接。
当没有配置的 profile 匹配时，解析器回退到 cutline 文档中列出的模型族的内置 seed profile。
配置的 profile 始终优先于这些 seed。

```toml
[[harness_profiles]]
provider_route = "deepseek"
model_pattern = "deepseek-v4.*"

[harness_profiles.posture]
kind = "cache-heavy"          # standard | cache-heavy | lean | custom
max_subagents = 10            # 0 means runtime default
prefer_codebase_search = false
compaction_strategy = "prefix-cache" # default | prefix-cache | aggressive
tool_surface = "full"              # full | read-only | auto
safety_posture = "standard"        # standard | strict | permissive
```

未知的姿态名称或 harness profile 内的未知键会导致配置反序列化失败，
而不是静默成为 `custom`。这是有意的：一旦运行时 wiring 消耗这些 profile，
拼写错误应该是可见的。
v0.9 实现顺序和自动创建者边界记录在
[`HARNESS_PROFILE_CUTLINE.md`](rfcs/HARNESS_PROFILE_CUTLINE.md)。

## 环境变量

大多数运行时环境变量覆盖配置值。API-key 变量在保存的配置和 keyring 凭证之后作为回退。

三个面向用户的槽位——provider、模型、base URL——暴露 `CODEWHALE_*` 别名。
当两种形式都设置时，`CODEWHALE_*` 值优先；
`DEEPSEEK_*` 表单为较旧的 shell 保留：

- `CODEWHALE_PROVIDER`（首选）/ `DEEPSEEK_PROVIDER`（旧别名）—
  `deepseek|nvidia-nim|openai|atlascloud|wanjie-ark|volcengine|openrouter|xiaomi-mimo|novita|fireworks|siliconflow|siliconflow-CN|arcee|moonshot|sglang|vllm|ollama`
- `CODEWHALE_MODEL`（首选）/ `DEEPSEEK_MODEL`（旧别名）— 活动 provider 的默认模型
- `CODEWHALE_BASE_URL`（首选）/ `DEEPSEEK_BASE_URL`（旧别名）— 活动 provider 的 base URL

其余变量：

- `DEEPSEEK_API_KEY`
- `DEEPSEEK_HTTP_HEADERS`（自定义模型请求头，逗号分隔的 `name=value` 对）
- `DEEPSEEK_DEFAULT_TEXT_MODEL`（`DEEPSEEK_MODEL` 的额外旧别名）
- `DEEPSEEK_STREAM_IDLE_TIMEOUT_SECS`（流空闲超时秒数；默认 `300`，限制为 `1..=3600`）
- `DEEPSEEK_STREAM_OPEN_TIMEOUT_SECS`（连接建立 + 响应头等待秒数；默认 `45`，限制为 `5..=300`；与每块空闲超时不同）
- `NVIDIA_API_KEY` 或 `NVIDIA_NIM_API_KEY`（当 provider 为 `nvidia-nim` 时首选；回退到 `DEEPSEEK_API_KEY`）
- `NVIDIA_NIM_BASE_URL`、`NIM_BASE_URL` 或 `NVIDIA_BASE_URL`
- `NVIDIA_NIM_MODEL`
- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `OPENAI_MODEL`
- `ATLASCLOUD_API_KEY`
- `ATLASCLOUD_BASE_URL`
- `ATLASCLOUD_MODEL`
- `WANJIE_ARK_API_KEY`、`WANJIE_API_KEY` 或 `WANJIE_MAAS_API_KEY`
- `WANJIE_ARK_BASE_URL`、`WANJIE_BASE_URL` 或 `WANJIE_MAAS_BASE_URL`
- `WANJIE_ARK_MODEL`、`WANJIE_MODEL` 或 `WANJIE_MAAS_MODEL`
- `VOLCENGINE_API_KEY`、`VOLCENGINE_ARK_API_KEY` 或 `ARK_API_KEY`
- `VOLCENGINE_BASE_URL`、`VOLCENGINE_ARK_BASE_URL` 或 `ARK_BASE_URL`
- `VOLCENGINE_MODEL` 或 `VOLCENGINE_ARK_MODEL`
- `OPENROUTER_API_KEY`
- `OPENROUTER_BASE_URL`
- `XIAOMI_MIMO_TOKEN_PLAN_API_KEY`、`MIMO_TOKEN_PLAN_API_KEY`、`XIAOMI_MIMO_API_KEY`、`XIAOMI_API_KEY` 或 `MIMO_API_KEY`
- `XIAOMI_MIMO_BASE_URL` 或 `MIMO_BASE_URL`
- `XIAOMI_MIMO_MODEL` 或 `MIMO_MODEL`
- `XIAOMI_MIMO_MODE` 或 `MIMO_MODE`
- `NOVITA_API_KEY`
- `NOVITA_BASE_URL`
- `FIREWORKS_API_KEY`
- `FIREWORKS_BASE_URL`
- `HUGGINGFACE_API_KEY` 或 `HF_TOKEN`（当 provider 为 `huggingface` 时，`HF_TOKEN` 作为回退别名被接受）
- `HUGGINGFACE_BASE_URL` 或 `HF_BASE_URL`
- `HUGGINGFACE_MODEL` 或 `HF_MODEL`
- `SILICONFLOW_API_KEY`
- `SILICONFLOW_BASE_URL`
- `SILICONFLOW_MODEL`
- `ARCEE_API_KEY`
- `ARCEE_BASE_URL`
- `ARCEE_MODEL`
- `ANTHROPIC_API_KEY`
- `ANTHROPIC_BASE_URL`
- `ANTHROPIC_MODEL`
- `MOONSHOT_API_KEY` 或 `KIMI_API_KEY`
- `MOONSHOT_BASE_URL` 或 `KIMI_BASE_URL`
- `MOONSHOT_MODEL`、`KIMI_MODEL_NAME` 或 `KIMI_MODEL`
- `SGLANG_BASE_URL`
- `SGLANG_MODEL`
- `SGLANG_API_KEY`（可选；许多 localhost SGLang 服务器不需要认证）
- `VLLM_BASE_URL`
- `VLLM_MODEL`
- `VLLM_API_KEY`（可选；许多 localhost vLLM 服务器不需要认证）
- `OLLAMA_BASE_URL`
- `OLLAMA_MODEL`
- `OLLAMA_API_KEY`（可选；许多 localhost Ollama 服务器不需要认证）
- `DEEPSEEK_LOG_LEVEL` 或 `RUST_LOG`（`info`/`debug`/`trace` 启用轻量级详细日志）
- `DEEPSEEK_SKILLS_DIR`
- `DEEPSEEK_MCP_CONFIG`
- `DEEPSEEK_NOTES_PATH`
- `DEEPSEEK_MEMORY`（`1|on|true|yes|y|enabled` 开启用户记忆）
- `DEEPSEEK_MEMORY_PATH`
- `DEEPSEEK_ALLOW_SHELL`（`1`/`true` 启用）
- `DEEPSEEK_APPROVAL_POLICY`（`on-request|untrusted|never`）
- `DEEPSEEK_SANDBOX_MODE`（`read-only|workspace-write|danger-full-access|external-sandbox`）
- `DEEPSEEK_MANAGED_CONFIG_PATH`
- `DEEPSEEK_REQUIREMENTS_PATH`
- `DEEPSEEK_MAX_SUBAGENTS`（限制为 `1..=20`）
- `DEEPSEEK_TASKS_DIR`（运行时任务队列/工件存储，默认为 `~/.codewhale/tasks`，
  当仅存在旧目录时回退到旧的 `~/.deepseek/tasks`）
- `DEEPSEEK_ALLOW_INSECURE_HTTP`（`1`/`true` 允许非本地 `http://` base URL；默认拒绝）
- `DEEPSEEK_FORCE_HTTP1`（`1|true|yes|on` 将 HTTP 客户端固定到 HTTP/1.1，
  禁用 HTTP/2；在处理长期 H2 流有问题的 Windows 或代理后很有用）
- `CODEWHALE_HOME`（覆盖基础数据目录；默认为 `~/.codewhale`）。
  如果你之前导出了 `DEEPSEEK_HOME`，请重命名为 `CODEWHALE_HOME`；
  旧环境变量不用于新的 CodeWhale 状态路径。
- `CODEWHALE_RELEASE_BASE_URL`（release 资产镜像，由 `codewhale update`
  和 TUI 启动更新检查使用，当 `[update].update_uri` 未设置时，
  或作为无法获取该配置 URI 时的回退）
- `DEEPSEEK_AUTOMATIONS_DIR`（覆盖自动化存储目录；
  默认为 `~/.codewhale/automations`，
  当仅存在旧目录时回退到 `~/.deepseek/automations`）
- `DEEPSEEK_CAPACITY_ENABLED`
- `DEEPSEEK_CAPACITY_LOW_RISK_MAX`
- `DEEPSEEK_CAPACITY_MEDIUM_RISK_MAX`
- `DEEPSEEK_CAPACITY_SEVERE_MIN_SLACK`
- `DEEPSEEK_CAPACITY_SEVERE_VIOLATION_RATIO`
- `DEEPSEEK_CAPACITY_REFRESH_COOLDOWN_TURNS`
- `DEEPSEEK_CAPACITY_REPLAN_COOLDOWN_TURNS`
- `DEEPSEEK_CAPACITY_MAX_REPLAY_PER_TURN`
- `DEEPSEEK_CAPACITY_MIN_TURNS_BEFORE_GUARDRAIL`
- `DEEPSEEK_CAPACITY_PROFILE_WINDOW`
- `DEEPSEEK_CAPACITY_PRIOR_CHAT`
- `DEEPSEEK_CAPACITY_PRIOR_REASONER`
- `DEEPSEEK_CAPACITY_PRIOR_V4_PRO`
- `DEEPSEEK_CAPACITY_PRIOR_V4_FLASH`
- `DEEPSEEK_CAPACITY_PRIOR_FALLBACK`
- `NO_ANIMATIONS`（`1|true|yes|on` 在启动时强制 `low_motion = true` 和
  `fancy_animations = false`，无论保存的设置如何；
  参见 [`docs/ACCESSIBILITY.md`](./ACCESSIBILITY.md)）。
- `SSL_CERT_FILE` — 企业代理/TLS 检查 MITM 用户
  将此指向 PEM 捆绑包（或单个 DER 证书），证书与平台系统信任存储一起添加。
  失败记录警告并继续——现有系统根仍然适用。

### 指令来源（`instructions = [...]`，#454）

添加额外系统提示源的列表，这些来源与自动加载的 `AGENTS.md`
一起按声明顺序连接：

```toml
instructions = [
    "./AGENTS.md",
    "~/.codewhale/global.md",
    "~/team/agents-shared.md",
]
```

规则：

- 路径通过 `expand_path` 运行，因此 `~` 和环境变量有效。
- 每个文件限制为 100 KiB；过大的文件被截断并带有 `[…elided]` 标记，而不是跳过。
- 缺失的文件会被跳过并发出追踪警告，因此过时的条目不会导致启动失败。
- 项目配置（`<workspace>/.codewhale/config.toml`，或旧的 `<workspace>/.deepseek/config.toml`）
  **完全替换**用户数组，而不是合并。
  如果你两者都要，在项目数组中列出 `~/global.md`。
  在项目中设置 `instructions = []` 以清除用户列表。

### `/hooks` 列表

在 TUI 中运行 `/hooks`（或 `/hooks list`）查看每个配置的 lifecycle hook，
按事件分组，包括每个 hook 的名称、命令预览、超时和条件。
`[hooks].enabled` 标志的状态显示在顶部，这样当 hooks 被全局抑制时就很明显了。
Hooks 配置在 `[[hooks.hooks]]` 条目下——参见现有的
hook 系统文档了解完整模式。

### 可变的 `message_submit` hooks

`message_submit` hooks 在提交的消息添加到历史或发送到模型之前运行。
与仅观察者的 lifecycle hooks 不同，非后台的 `message_submit` hooks
可以替换或阻止提交的文本。

```toml
[[hooks.hooks]]
event = "message_submit"
command = "~/.codewhale/hooks/inject-context.sh"
timeout_secs = 2
continue_on_error = true
```

hook 通过 stdin 接收 JSON：

```json
{
  "event": "message_submit",
  "text": "original user text",
  "session_id": "sess_12345678",
  "workspace": "/path/to/workspace",
  "mode": "agent",
  "model": "deepseek-chat",
  "total_tokens": 1234
}
```

如果 hook 以 `0` 退出并打印带有非空字符串 `text` 字段的 JSON，
该值将替换提交的文本：

```json
{ "text": "replacement user text" }
```

以 0 退出且 stdout 为空，或 stdout JSON 没有 `text`，保持当前文本不变。
JSON `text` 字段不能为空；`{"text":""}` 被视为无效 stdout 并被忽略。
退出 `2` 在轮次开始前阻止提交；
`reason` 字段、stderr 或 stdout 可以提供 TUI 中显示的状态消息。
其他非零退出遵循 hook 的 `continue_on_error` 设置。
当 `continue_on_error = true` 让提交继续时，
超时和生成失败也作为临时 TUI 状态消息显示。

多个 `message_submit` hooks 按配置顺序运行，
每个 hook 接收前一个 hook 产生的文本。
标记为 `background = true` 的 hooks 是仅观察者，不能转换或阻止消息。
现有环境变量保持可用。
`shell_env` hooks 保持其现有的 `KEY=VALUE` stdout 契约；
JSON stdout 契约存在于 `message_submit`（如上）和 `tool_call_before`（如下）。

### `tool_call_before` 决策 hooks

`tool_call_before` hooks 在每个工具调用执行之前运行。
除了旧的硬拒绝（退出代码 `2`，无论 stdout 如何始终优先），
前台 hook 可以打印带有退出代码 `0` 的 JSON 决策：

```json
{
  "decision": "allow" | "deny" | "ask",
  "reason": "human-readable explanation (used for deny)",
  "updatedInput": { "command": "ls -la" },
  "additionalContext": "text appended to the tool result for the model"
}
```

所有字段都是可选的。空 stdout、非 JSON stdout 和没有 `decision` 字段的 JSON
的行为与之前完全相同（allow）。无法识别的 `decision` 字符串记录警告并被视为 allow。

- `deny` 阻止工具；模型收到包含 `reason` 的权限拒绝工具结果。
- `ask` 即使对于本来会自动运行的工具也强制交互式批准提示。
- `updatedInput` 必须是 JSON 对象；它在执行前替换工具输入。
  当多个 hooks 提供它时，最后一个 hook 获胜。
- `additionalContext` 作为 `[hook context] ...` 附加到发送回模型的工具结果。
  多个 hooks 的上下文被连接。

当多个 hooks 匹配时，优先级为 deny > ask > allow。
标记为 `background = true` 的 hooks 不能引导工具调用——
它们立即退出，不捕获结果。

示例 deny hook：

```toml
[[hooks.hooks]]
event = "tool_call_before"
command = '''echo '{"decision":"deny","reason":"blocked by project policy"}' '''
condition = { type = "tool_name", name = "exec_shell" }
```

示例 ask hook（强制批准每个 MCP 工具）：

```toml
[[hooks.hooks]]
event = "tool_call_before"
command = '''echo '{"decision":"ask"}' '''
condition = { type = "tool_name", name = "mcp__*" }
```

示例输入重写：

```toml
[[hooks.hooks]]
event = "tool_call_before"
command = "~/.codewhale/hooks/clamp-shell-timeout.sh"
condition = { type = "tool_name", name = "exec_shell" }
```

其中脚本读取 hook 上下文，然后打印带有调整后参数的
`{"updatedInput": {...}}`。

`tool_name` 条件支持 `*` glob：`mcp__*` 匹配每个 MCP 工具
（例如 `mcp__github__create_issue`），但不匹配内置工具如 `read_file`；
确切名称精确匹配。模式中的其他 regex 元字符按字面匹配。

### 项目本地 hooks

仓库可以在 `<workspace>/.codewhale/hooks.toml` 中提供策略，
使用与 `[hooks]` 表相同的形状（顶级字段加上 `[[hooks]]` 条目）。
项目 hooks 是可执行的 shell 配置，
因此 CodeWhale 仅在工作区在用户拥有的配置中被信任后才加载它们
（通过信任提示或 `[projects."<workspace>"] trust_level = "trusted"` 条目）。
会话 `/trust on` 模式本身不会启用 repo 提供的 hooks，
repo 本地的旧标记如 `.deepseek/trusted` 也不会启用项目 hooks。
一旦被信任，项目 hooks 被附加到 `config.toml` 的全局 hooks 之后，
因此它们最后运行，对于 `updatedInput` 赢得平局。
格式错误的受信任项目文件记录警告，启动回退到仅全局 hooks。

```toml
# .codewhale/hooks.toml
[[hooks]]
event = "tool_call_before"
command = '''echo '{"decision":"deny","reason":"no shell in this repo"}' '''
condition = { type = "tool_name", name = "exec_shell" }
```

### 轮次结束观察者 hooks

`turn_end` hooks 在每个模型轮次结束后观察，
此时 post-turn 状态、使用总量、成本核算、通知、收据和队列恢复已更新。
它们通过 stdin 接收 JSON，仅为观察者：stdout 被忽略，
失败记录为警告，hook 不能阻止用户输入、改变转录或改变下一个排队的后续操作。

```toml
[[hooks.hooks]]
event = "turn_end"
command = "~/.codewhale/hooks/turn-audit.sh"
timeout_secs = 2
continue_on_error = true
```

负载包括常见 hook 元数据加上 post-turn 核算：

```json
{
  "event": "turn_end",
  "session_id": "sess_12345678",
  "workspace": "/path/to/workspace",
  "mode": "agent",
  "model": "deepseek-chat",
  "turn_id": "turn_12345678",
  "status": "completed",
  "error": null,
  "duration_ms": 1834,
  "usage": {
    "input_tokens": 1200,
    "output_tokens": 180,
    "prompt_cache_hit_tokens": 900,
    "prompt_cache_miss_tokens": 300,
    "reasoning_tokens": null,
    "reasoning_replay_tokens": null
  },
  "totals": {
    "session_tokens": 1380,
    "conversation_tokens": 1380,
    "input_tokens": 1200,
    "output_tokens": 180
  },
  "tool_count": 2,
  "queued_message_count": 1,
  "stop_hook_active": false
}
```

对于 `interrupted` 或 `failed` 轮次，`status` 反映该终端状态，
`error` 在可用时携带引擎错误字符串。
`stop_hook_active` 保留用于将来重新进入保护，目前始终为 `false`。

### 子智能体生命周期 hooks

`subagent_spawn` 和 `subagent_complete` hooks 观察子智能体生命周期事件。
它们通过 stdin 接收有界 JSON 元数据，仅为观察者：
hook 失败记录为警告，不阻止子智能体调度、改变提示或改变结果。
对于这些观察者事件，`continue_on_error` 没有影响：
即使较早的 hook 非零退出，后续匹配的 hooks 仍会运行。

```toml
[[hooks.hooks]]
event = "subagent_complete"
command = "~/.codewhale/hooks/subagent-audit.sh"
timeout_secs = 2
continue_on_error = true
```

`subagent_spawn` 接收：

```json
{
  "event": "subagent_spawn",
  "agent_id": "agent_12345678",
  "session_id": "sess_12345678",
  "workspace": "/path/to/workspace",
  "mode": "agent",
  "model": "deepseek-chat",
  "total_tokens": 1234,
  "prompt_preview": "bounded prompt preview",
  "prompt_truncated": false
}
```

`subagent_complete` 接收相同的常见字段加上终端元数据：

```json
{
  "event": "subagent_complete",
  "agent_id": "agent_12345678",
  "session_id": "sess_12345678",
  "workspace": "/path/to/workspace",
  "mode": "agent",
  "model": "deepseek-chat",
  "total_tokens": 1234,
  "status": "completed",
  "result_preview": "bounded result preview",
  "result_truncated": false
}
```

预览被限制在传递之前，以便生命周期 hooks 不接收完整的
子智能体提示、转录或无界结果。
当需要完整的子智能体详情时，使用 `agent` 返回的转录句柄。

### Composer stash（`/stash`，Ctrl+S）

在 composer 中按 **Ctrl+S** 将当前草稿停放到
`~/.codewhale/composer_stash.jsonl`。
`/stash list` 显示停放的草稿及其单行预览和时间戳；
`/stash pop` 恢复最近停放的草稿（LIFO）；
`/stash clear` 清除文件。
最多 200 个条目；多行草稿完整往返。

## 设置文件（持久化 UI 偏好）

codewhale 还将用户偏好存储在：

- 新安装的 `~/.codewhale/settings.toml`
- 当现有设置文件存在时，`~/.deepseek/settings.toml` 或旧平台配置目录
  `deepseek/settings.toml`

值得注意的设置包括 `auto_compact`（默认为 `false` 用于 1M 类模型，
256K 类模型的模型感知默认开启），
它在活动模型限制之前选择进入替换式摘要。
触发器默认为 `auto_compact_threshold_percent = 80`。
默认 V4 路径为缓存重用保留稳定的 message prefix；
当你明确想要自动替换压缩时，使用手动 `/compact` / Ctrl+L 或启用 `auto_compact`。
你可以从 TUI 用 `/settings` 和 `/config`（交互式编辑器）检查或更新这些。

常见设置键：

- `theme`（`system`、`dark`、`light`、`grayscale`、`catppuccin-mocha`、
  `tokyo-night`、`dracula`、`gruvbox-dark`；默认 `system`）：
  `system` 遵循终端背景检测，`dark`/`light` 使用 DeepSeek 调色板，
  `grayscale` 是低调的的黑/白主题，命名社区预设应用于整个 TUI。
  别名如 `whale`、`mono`、`black-white`、`tokyonight` 和 `gruvbox` 被接受。
- `auto_compact`（开/关，默认关闭）
- `auto_compact_threshold_percent`（10-100，默认 `80`）：
  仅在 `auto_compact` 启用时使用的预发送自动压缩阈值。
- `paste_burst_detection`（开/关，默认开启）：
  用于不发出括号粘贴事件的终端的后备快速键粘贴检测。
  这与终端括号粘贴模式无关。
- `mention_menu_limit`（整数，默认 `128`）：
  在 composer 渲染可见窗口之前保留的最大 `@`-提及弹出候选数。
  可见行仍取决于终端高度。
- `mention_walk_depth`（整数，默认 `6`）：
  `@`-提及完成遍历的最大工作区深度。
  在深度嵌套的工作区中设置为 `0` 以获得无限深度；
  除非需要，否则在非常大的仓库中保持默认。
- `mention_menu_behavior`（`fuzzy`、`browser`；默认 `fuzzy`）：
  控制 `@`-提及完成如何填充。
  `fuzzy` 搜索工作区并应用提及频率。
  `browser` 仅按确定性字母顺序列出当前键入目录段的直接子项。
- `show_thinking`（开/关）
- `show_tool_details`（开/关）
- `locale`（`auto`、`en`、`ja`、`zh-Hans`、`pt-BR`；默认 `auto`）：
  UI chrome 语言环境。`auto` 检查 `LC_ALL`、`LC_MESSAGES`，然后是 `LANG`；
  不支持或缺失的语言环境回退到英语。
  运行时还在系统提示中暴露解析的语言环境，
  作为 V4 推理和回复的自然语言回退，
  当最新用户消息不明确时。
  清晰的用户语言仍然优先；中文轮次即使解析的语言环境是英语，
  也应产生中文 `reasoning_content` 和中文最终回复。
- `background_color`（`#RRGGBB`、`RRGGBB` 或 `default`）：
  可选的主 TUI 背景颜色，应用于根、标题、转录和页脚表面，
  同时保持面板对比度。
- `cost_currency`（`usd`、`cny`；默认 `usd`）：
  页脚、上下文面板、`/cost`、`/tokens` 和长轮次通知摘要使用的货币。
  别名 `rmb` 和 `yuan` 规范化为 `cny`。
- `default_mode`（agent、plan、yolo；旧 `normal` 被接受并规范化为 `agent`）
- `sidebar_focus`（`auto`、`work`、`tasks`、`agents`、`context`、`hidden`；
  默认 `auto`）：选择正确的侧边栏焦点。
  `auto` 优先 Work、Tasks、Agents，然后是可选 Context，
  并使用 Work 作为单个安静空状态。
  `hidden` 完全禁用右侧边栏，
  以便原始终端选择不能从转录穿过侧边栏边框。
  旧 `plan` 和 `todos` 值被接受并规范化为 `work`。
- `max_history`（提交的输入历史条目数；清除的草稿也保存在本地用于 composer 历史搜索）
- `default_model`（模型名称覆盖）

TUI 中只有 `agent`、`plan` 和 `yolo` 是可见模式。
用 `/mode` 在它们之间切换。
为兼容性，较旧的设置文件中的 `default_mode = "normal"` 仍加载为 `agent`。

本地化范围在 [LOCALIZATION.md](LOCALIZATION.md) 中跟踪。
v0.7.6 核心包仅涵盖高可见性 TUI chrome；
provider/工具模式、人格提示和完整文档保持英语，
除非稍后明确翻译。

可读性语义：

- 选择在转录、composer 菜单和模态中使用统一风格。
- 页脚提示使用专用语义角色（`FOOTER_HINT`），
  因此提示文本在主题间保持可读。

### Token 数量和驱动

DeepSeek V4 前缀缓存使 token 标签变得重要。这些数量保持分离：

| 数量 | 含义 | 允许驱动 |
|---|---|---|
| 活动请求输入估计 | 下一个请求的实时系统提示和转录有效载荷的保守估计。 | 标题/页脚上下文百分比、自动压缩触发、可选 Flash seam 触发和紧急溢出预检。 |
| 保留响应头部空间 | 内部轮次预算加上安全头部空间。v0.8.16 将正常轮次保持在 `262144` 保留输出 token，并为上下文窗口检查添加 `1024` 安全 token，尽管 V4 能力元数据报告官方最大输出 `384000`。 | 仅限紧急溢出预算检查。 |
| 累计 API 使用量 | 提供商报告的输入加上跨完成 API 调用的输出 token 总和；多工具轮次可能多次计算相同的稳定前缀。 | 仅限会话使用量和近似成本遥测。 |
| Prompt 缓存命中/未命中 | 最近一次调用（当可用时）的提供商缓存遥测。 | 仅限缓存命中显示和成本估计；从不压缩或 seam 触发。 |
| 上下文百分比 | 活动请求输入估计除以模型上下文窗口。 | 仅限显示；它镜像上下文安全措施使用的活动输入基础。 |
| 成本估计 | 来自提供商使用量和配置 DeepSeek 费率的近似花费。 | 仅限显示。 |

对于默认 V4 路径，替换压缩保持可选
（`auto_compact = false` 默认为关闭），
并在启用时在活动模型的压缩阈值触发。
对于 256K 类模型，自动压缩默认开启，
除非用户明确配置 `auto_compact`。
Flash seam 管理器保持可选（`[context].enabled = false`），
容量控制器保持禁用，除非已配置。

### 命令迁移说明

如果你从旧版本升级：

- 旧：`/codewhale`
  新：`/links`（别名：`/dashboard`、`/api`）
- 旧：`/set model deepseek-reasoner`
  新：`/config` 并将 `model` 行编辑为 `deepseek-v4-pro` 或 `deepseek-v4-flash`
- 旧：可见的 `Normal` 模式或 `default_mode = "normal"`
  新：使用 `Agent` / `default_mode = "agent"`；旧的 `normal` 仍映射为 `agent`
- 旧：在斜杠 UX/帮助中发现 `/set`
  新：使用 `/config` 进行编辑，使用 `/settings` 进行只读检查

## 关键参考

### 核心键（TUI/引擎使用）

- `provider`（字符串，可选）：`deepseek`（默认）、`nvidia-nim`、`openai`、`atlascloud`、`wanjie-ark`、`volcengine`、`openrouter`、`xiaomi-mimo`、`novita`、`fireworks`、`siliconflow`、`siliconflow-CN`、`arcee`、`moonshot`、`minimax`、`zai`、`stepfun`、`deepinfra`、`huggingface`、`together`、`openai-codex`、`anthropic`、`sglang`、`vllm` 或 `ollama`。
  旧的 `deepseek-cn` 配置仍被接受作为 `deepseek` 的别名；
  DeepSeek 在全球使用相同的官方主机 [`https://api.deepseek.com`](https://api-docs.deepseek.com/)。
  `nvidia-nim` 通过 `https://integrate.api.nvidia.com/v1` 指向 NVIDIA 的 NIM 托管 DeepSeek 端点；
  `openai` 指向通用 OpenAI 兼容端点，默认为 `https://api.openai.com/v1`；
  `atlascloud` 指向 AtlasCloud 的 OpenAI 兼容端点 `https://api.atlascloud.ai/v1`；
  `wanjie-ark` 指向 Wanjie Ark 的 OpenAI 兼容端点 `https://maas-openapi.wanjiedata.com/api/v1`；
  `volcengine` 指向火山引擎 Ark 的 OpenAI 兼容编码端点 `https://ark.cn-beijing.volces.com/api/coding/v3`；
  `openrouter` 指向 `https://openrouter.ai/api/v1`；
  `xiaomi-mimo` 指向小米 MiMo 的 OpenAI 兼容端点，
  默认对 Token Plan key（`tp-...`）使用 `https://token-plan-sgp.xiaomimimo.com/v1`，
  对按量付费 key 使用 `https://api.xiaomimimo.com/v1`；
  如果你的 Token Plan 账户在中国区域配置，请明确设置 `base_url`；
  `novita` 指向 `https://api.novita.ai/openai/v1`；
  `fireworks` 指向 `https://api.fireworks.ai/inference/v1`；
  `siliconflow` 指向 SiliconFlow，默认为 `https://api.siliconflow.com/v1`；
  `siliconflow-CN` 指向 SiliconFlow 中国区域端点，同时共享 `[providers.siliconflow]`；
  `arcee` 指向 Arcee AI 的 OpenAI 兼容端点 `https://api.arcee.ai/api/v1`；
  `moonshot` 指向 Moonshot/Kimi，默认为 `https://api.moonshot.ai/v1`；
  `minimax` 指向 MiniMax `https://api.minimax.io/v1`；
  `zai` 指向 Z.ai `https://api.z.ai/api/coding/paas/v4`；
  `stepfun` 指向 `https://api.stepfun.ai/v1`；
  `deepinfra` 指向 `https://api.deepinfra.com/v1/openai`；
  `huggingface` 指向 `https://router.huggingface.co/v1`；
  `together` 指向 `https://api.together.xyz/v1`；
  `openai-codex` 指向 `https://chatgpt.com/backend-api`；
  `anthropic` 指向 `https://api.anthropic.com`；
  `sglang` 指向 `http://localhost:30000/v1`；
  `vllm` 指向 `http://localhost:8000/v1`；
  `ollama` 指向 `http://localhost:11434/v1`。
  如果你的小米 MiMo Token Plan 账户在中国区域配置，请明确设置 `https://token-plan-cn.xiaomimimo.com/v1`。
  明确设置 `https://api.deepseek.com` 或 `https://api.deepseek.com/v1` 以选择退出 DeepSeek beta 功能。
- `api_key`（字符串，托管 provider 需要）：对于 DeepSeek/托管 provider 必须非空
  （或设置 provider API key 环境变量）。
  自托管 SGLang、vLLM 和 Ollama 可以省略。
- `base_url`（字符串，可选）：默认为 DeepSeek 的 OpenAI 兼容 Chat Completions API
  `https://api.deepseek.com/beta`，
  包括旧的 `provider = "deepseek-cn"` 配置。
  其他默认值：`nvidia-nim` 为 `https://integrate.api.nvidia.com/v1`，
  `openai` 为 `https://api.openai.com/v1`，
  `atlascloud` 为 `https://api.atlascloud.ai/v1`，
  `wanjie-ark` 为 `https://maas-openapi.wanjiedata.com/api/v1`，
  `volcengine` 为 `https://ark.cn-beijing.volces.com/api/coding/v3`，
  `openrouter` 为 `https://openrouter.ai/api/v1`，
  `xiaomi-mimo` 当 API key 以 `tp-...` 开头时为 `https://token-plan-sgp.xiaomimimo.com/v1`，
  否则为 `https://api.xiaomimimo.com/v1`，
  `novita` 为 `https://api.novita.ai/openai/v1`，
  `fireworks` 为 `https://api.fireworks.ai/inference/v1`，
  `siliconflow` 为 `https://api.siliconflow.com/v1`，
  `siliconflow-CN` 为 `https://api.siliconflow.cn/v1`，
  `arcee` 为 `https://api.arcee.ai/api/v1`，
  `moonshot` 为 `https://api.moonshot.ai/v1`，
  `minimax` 为 `https://api.minimax.io/v1`，
  `zai` 为 `https://api.z.ai/api/coding/paas/v4`，
  `stepfun` 为 `https://api.stepfun.ai/v1`，
  `deepinfra` 为 `https://api.deepinfra.com/v1/openai`，
  `huggingface` 为 `https://router.huggingface.co/v1`，
  `together` 为 `https://api.together.xyz/v1`，
  `openai-codex` 为 `https://chatgpt.com/backend-api`，
  `anthropic` 为 `https://api.anthropic.com`，
  `sglang` 为 `http://localhost:30000/v1`，
  `vllm` 为 `http://localhost:8000/v1`，
  `ollama` 为 `http://localhost:11434/v1`。
- `path_suffix`（字符串，可选 provider-table 键）：
  为不提供 `/v1/chat/completions` 的 OpenAI 兼容网关覆盖聊天完成路径。
  例如，`[providers.openai] path_suffix = "/chat/completions"`
  将聊天请求发送到无版本 base URL 加上 `/chat/completions`；
  `models` 和 `beta/*` 请求保持其正常路由。
- `insecure_skip_tls_verify`（布尔，可选 provider-table 键）：
  默认为 false。当活动 provider 表上为 true 时，
  仅 LLM provider HTTP 客户端跳过 TLS 证书验证。
  对于企业或私有 CA 捆绑包，首选 `SSL_CERT_FILE`；
  `codewhale doctor` 在启用时报告此设置。
- `default_text_model`（字符串，可选）：DeepSeek 和通用 OpenAI 兼容端点默认为 `deepseek-v4-pro`，
  NVIDIA NIM 为 `deepseek-ai/deepseek-v4-pro`，
  AtlasCloud 为 `deepseek-ai/deepseek-v4-flash`，
  Wanjie Ark 为 `deepseek-reasoner`，
  火山引擎 Ark 为 `DeepSeek-V4-Pro`，
  OpenRouter 和 Novita 为 `deepseek/deepseek-v4-pro`，
  小米 MiMo 为 `mimo-v2.5-pro`，
  Fireworks 为 `accounts/fireworks/models/deepseek-v4-pro`，
  SiliconFlow 和 DeepInfra 为 `deepseek-ai/DeepSeek-V4-Pro`，
  Arcee AI 为 `trinity-large-thinking`，
  Moonshot 为 `kimi-k2.7-code`，
  MiniMax 为 `MiniMax-M3`，
  Z.ai 为 `GLM-5.2`，
  StepFun 为 `step-3.7-flash`，
  SGLang/vLLM 为 `deepseek-ai/DeepSeek-V4-Pro`，
  Ollama 为 `deepseek-coder:1.3b`。
  Hugging Face 和 Together AI 都默认为 `deepseek-ai/DeepSeek-V4-Pro`。
  当前公共 DeepSeek ID 是 `deepseek-v4-pro` 和 `deepseek-v4-flash`，
  两者都有 1M 上下文窗口、384K 最大输出，
  思考模式默认启用。
  旧的 `deepseek-chat` 和 `deepseek-reasoner`
  在 2026 年 7 月 24 日之前保持作为 `deepseek-v4-flash` 的兼容性别名，
  除了 SiliconFlow 将 `deepseek-reasoner` 和 `deepseek-r1` 映射到其 Pro 模型，
  而 `deepseek-chat` 和 `deepseek-v3` 映射到 Flash。
  Provider 特定映射在支持的地方将 `deepseek-v4-pro` / `deepseek-v4-flash`
  转换到每个 provider 的模型 ID。
- `reasoning_effort`（字符串，可选）：`off`、`low`、`medium`、`high`、`max`、`xhigh` 或 `ultracode`；
  默认为配置的 UI 层。
  DeepSeek Platform 接收顶级 `thinking` / `reasoning_effort` 字段。
  OpenAI Codex 将过时的 `off` 规范化为 `low`，
  并将 `max` / `ultracode` 发送为 Responses `xhigh`。
  Z.ai 接收文档化的 `thinking` 控制，
  并将启用的思考视为 GLM 编码 high/max 通道。
  NVIDIA NIM 通过 `chat_template_kwargs` 接收等效设置。
- `verbosity`（字符串，可选）：`normal` 或 `concise`。
  `normal` 保持默认会话提示。
  `concise` 追加一个提示规范块，用于直接、低闲聊输出；
  CLI 非交互命令（`exec`、`eval` 和 `swebench`）
  默认为 `concise`，除非配置/环境/CLI 覆盖它。
  用 `CODEWHALE_VERBOSITY` 或旧别名 `DEEPSEEK_VERBOSITY` 按进程覆盖。
- `allow_shell`（布尔，可选）：默认为 `false`；shell 工具必须明确启用。
- `approval_policy`（字符串，可选）：`on-request`、`untrusted` 或 `never`。
  `/config` 中的运行时 `approval_mode` 编辑也接受 `on-request` 和 `untrusted` 别名。
- `sandbox_mode`（字符串，可选）：`read-only`、`workspace-write`、`danger-full-access`、`external-sandbox`。
  平台支持不相同。macOS 使用 Seatbelt 进行策略执行。
  Linux 支持围绕 Landlock 提供帮助程序 gate。
  Windows 目前不宣传 OS 沙箱；计划的 Windows 帮助程序契约从进程树隔离开始，
  在实现之前不得描述为只读文件系统隔离、workspace-write 强制执行、
  网络阻止、注册表隔离或 AppContainer 隔离。
- `permissions.toml`（同级文件，可选）：
  与 `config.toml` 一起加载的仅提问类型权限规则记录，
  例如 `~/.codewhale/permissions.toml`。
  此模式基础接受带有 `tool` 加上可选 `command` 或 `path` 字段的 `[[rules]]` 条目。
  加载的规则供给执行策略引擎，
  并在可以提问的审批模式中强制批准；
  在 `approval_policy = "never"` 下，匹配的 ask 规则被拒绝，
  因为不能显示提示。
  这有意尚不接受类型化的 allow/deny 记录、glob 扩展或批准 UI 持久化。
- `managed_config_path`（字符串，可选）：在用户/环境配置之后加载的托管配置文件。
- `requirements_path`（字符串，可选）：用于强制执行允许的批准/沙箱值的需求文件。
- `max_subagents`（int，可选）：默认为 `20`，限制为 `1..=20`。
- `subagents.*`（可选）：`agent` 的 per-role/type 模型默认值。
  显式工具 `model` 值优先，然后是 role/type 覆盖，
  然后是父运行时模型。
  支持的便利键有 `default_model`、`worker_model`、`explorer_model`、
  `awaiter_model`、`review_model`、`custom_model`、`max_concurrent`、
  `launch_concurrency`、`api_timeout_secs` 和 `heartbeat_timeout_secs`。
  `[subagents] max_concurrent` 值覆盖顶级 `max_subagents`，
  也限制为 `1..=20`。
  `[subagents] launch_concurrency` 设置一次启动多少直接子项，
  然后其余的排队等待启动槽；
  它默认为解析的 `max_subagents` 上限，限制为 `1..=max_subagents`
  （已弃用的 `interactive_max_launch` 键被接受为别名，
  当两者都设置时新键获胜）。
  `[subagents] api_timeout_secs` 控制子智能体模型调用的每步 API 超时，
  限制为 `1..=1800`，`0` 或未设置保留旧的 120 秒默认值。
  `[subagents] heartbeat_timeout_secs` 控制过时的运行智能体清理，
  默认为 `300`，限制为 `30..=3600`，同时保持在解析的 API 超时之上。
  `[subagents.models]` 接受小写 role 或 type 键，
  如 `worker`、`explorer`、`general`、`explore`、`plan` 和 `review`。
  值必须在生成子智能体之前规范化为支持的 DeepSeek 模型 id。
- `skills_dir`（字符串，可选）：
  默认为 `~/.codewhale/skills`（每个 skill 是一个包含 `SKILL.md` 的目录）。
  当存在时，优先使用工作区本地的 `.agents/skills` 或 `./skills`；
  运行时还发现全局 agentskills.io 兼容的 `~/.agents/skills`
  和更广泛的 Claude 生态系统的 `~/.claude/skills`。
  首次启动安装常用工作流程的版本化捆绑 skills，
  包括 skill 创建、委托、MCP/插件脚手架、文档、演示、电子表格、PDF
  和飞书/Lark。
  有关便携式 `SKILL.md` 捆绑和 Claude Code 插件运行时之间的支持边界，
  请参阅 [CLAUDE_PLUGIN_COMPAT.md](CLAUDE_PLUGIN_COMPAT.md)。
- `[skills].scan_codewhale_only`（布尔，默认 `false`）：
  当为 `true` 时，会话 skill 发现忽略跨工具根，
  如 `.claude/skills`、`.opencode/skills`、`.cursor/skills` 和 `~/.agents/skills`。
  CodeWhale 仍扫描 `<workspace>/.codewhale/skills`、`~/.codewhale/skills`
  和任何显式 `skills_dir` 覆盖。
- `mcp_config_path`（字符串，可选）：
  默认为 `~/.codewhale/mcp.json`，
  当 CodeWhale 路径不存在时回退到旧的 `~/.deepseek/mcp.json`。
  它在 `/config` 中可见，可以从 TUI 更改。
  新路径立即被 `/mcp` 使用，
  但重建模型可见的 MCP 工具池需要重启 TUI。
- `notes_path`（字符串，可选）：
  默认为 `~/.codewhale/notes.txt`，
  当 CodeWhale 路径不存在时回退到旧的 `~/.deepseek/notes.txt`，
  并被模型可见的 `note` 工具使用。
- `[memory].enabled`（布尔，可选）：默认为 `false`。当为 `true` 时，
- `[features]`（可选）：功能标志的顶级表。
  每个键是一个功能标志名称，值为布尔值。
  功能标志控制可选功能（如 shell 工具、子智能体、Web 搜索、
  MCP、exec 策略）的加载。
  某些功能可能需要额外的系统依赖或配置。
  默认所有功能关闭。
  示例：
  ```toml
  [features]
  shell_tool = true
  subagents = true
  web_search = true # 启用规范的 web.run 以及兼容性 web_search 别名
  apply_patch = true
  mcp = true
  exec_policy = true
  ```

你也可以为单次运行覆盖功能：

- `codewhale-tui --enable web_search`
- `codewhale-tui --disable subagents`

使用 `codewhale-tui features list` 检查已知标志及其有效状态。
原生 `/config` 视图还包括用于实验功能标志的只读 **Experimental** 部分。
它显示每个标志的有效启用/禁用状态以及该状态是否来自默认值或配置的覆盖。
在 `[features]` 中或用 `--enable` / `--disable` 更改功能标志；
`/config` 部分是一个审计表面，不是稳定性承诺。
Goal 和 WhaleFlow 预览行可能会作为占位符出现在那里，
直到这些工作流程毕业到真正的 gated 标志之后。

## Web Search Provider

`web_search` 默认使用 DuckDuckGo，不需要 API key。
DuckDuckGo 路径在 DDG 返回机器人挑战或没有可解析结果时保持 Bing 回退。
Bing 仍可供明确想要它的用户选择，
并且当需要 API 支持的 provider 时，
可以选择 Tavily、Bocha、Metaso、Baidu、火山引擎或 Sofya。

对于提供 DuckDuckGo 兼容 HTML 的私有/内部搜索服务，
保持 `provider = "duckduckgo"` 并设置 `base_url`；
CodeWhale 将 `q` 查询参数附加到该端点并将其主机的网络策略应用。
自定义端点不回退到公共 Bing。
`CODEWHALE_SEARCH_BASE_URL` 可以按进程覆盖；
`DEEPSEEK_SEARCH_BASE_URL` 保持作为旧别名被接受。

**Metaso** ([metaso.cn](https://metaso.cn)) 有每天 100 次搜索的免费配额；
为更高配额设置 `METASO_API_KEY` 或 `[search] api_key`。

**Baidu** 使用百度 AI 搜索
`https://qianfan.baidubce.com/v2/ai_search/web_search`。
设置 `BAIDU_SEARCH_API_KEY` 或 `[search] api_key`。
这只是搜索工具后端；
它不添加百度模型 provider。

**Sofya** ([sofya.co](https://sofya.co)) 返回完整的提取页面内容而不是片段。
设置 `[search] api_key` 为你的 `ay_live_...` key 或 `SOFYA_API_KEY` 环境变量。
这只是搜索工具后端；它不添加 Sofya 模型 provider。

```toml
[search]
provider = "baidu" # duckduckgo | bing | tavily | bocha | metaso | baidu | volcengine | sofya
# base_url = "https://search.example/html/" # 对 provider = "duckduckgo" 可选
# api_key = "YOUR_KEY" # tavily、bocha、baidu、volcengine 和 sofya 需要；metaso 可选
```

## 本地媒体附件

在 composer 中使用 `@path/to/file` 将本地文本文件或目录上下文添加到下一条消息。
使用 `/attach <path>` 用于本地图像/视频媒体路径，
或 `Ctrl+V` 用于从剪贴板附加图像。
DeepSeek 公共 Chat Completions API 当前接受文本消息内容，
因此媒体附件作为显式本地路径引用发送，
而不是本机图像/视频有效载荷。
附件行在提交前出现在 composer 上方；
移动到 composer 开头，按 `↑` 选择附件行，
然后按 `Backspace` 或 `Delete` 移除它，
而不手动编辑占位符文本。

## 托管配置和需求

codewhale 支持策略分层模型：

1. 用户配置 + profile + 环境覆盖
2. 托管配置（如果存在）
3. 需求验证（如果存在）

Unix 上的默认值：
- 托管配置：`/etc/deepseek/managed_config.toml`
- 需求：`/etc/deepseek/requirements.toml`

需求文件形状：

```toml
allowed_approval_policies = ["on-request", "untrusted", "never"]
allowed_sandbox_modes = ["read-only", "workspace-write"]
```

如果配置值违反需求，启动失败并显示描述性错误。

有关公式、干预行为和遥测，请参见 `docs/capacity_controller.md`。

## 关于 `codewhale-tui doctor`

`codewhale-tui doctor` 遵循与 TUI 其余部分相同的配置解析规则。
这意味着 `--config`、`CODEWHALE_CONFIG_PATH`
和旧的 `DEEPSEEK_CONFIG_PATH` 被尊重，
MCP/skills 检查使用解析的 `mcp_config_path` / `skills_dir`
（包括环境覆盖）。

要引导缺失的 MCP/skills 路径，请运行 `codewhale-tui setup --all`。
你也可以运行 `codewhale-tui setup --skills --local`
创建一个工作区本地的 `./skills` 目录。

`codewhale-tui doctor --json` 打印机器可读报告，
跳过实时 API 连接探测。
顶级键：`version`、`config_path`、`config_present`、`workspace`、
`api_key.source`、`base_url`、`default_text_model`、
`mcp`、`skills`、`tools`、`plugins`、`sandbox`、`platform`、
`api_connectivity`、`capability`。
CI 消费者应该依赖 `api_key.source`（`env`/`config`/`missing`），
而不是解析人工可读的 `doctor` 文本。

`capability` 键包含来自静态知识（release 文档、API 指南）
而不是实时 API 探测的 per-provider 能力信息。
顶级子键：`resolved_provider`、`resolved_model`、`context_window`、
`max_output`、`thinking_supported`、`cache_telemetry_supported`
和 `request_payload_mode`。

在 CI 脚本中使用 `capability.context_window` 和 `capability.max_output`
进行模型限制检查；
不要将 `capability.max_output` 视为每轮请求预算。
使用 `capability.thinking_supported` 决定是否配置推理努力。

## 设置状态、清理和扩展目录

`codewhale-tui setup` 接受一些超出现有 `--mcp`、`--skills`、
`--local`、`--all` 和 `--force` 的标志：

- `--status` — 打印紧凑的一屏状态
  （api key、base URL、模型、MCP/skills/tools/plugins 计数、沙箱、`.env` 存在）。
  只读且无网络；在 CI 中运行安全。
  如果 `.env` 缺失且工作区中存在 `.env.example`，
  状态输出指向 `cp .env.example .env`。
- `--tools` — 用描述性 `README.md` 搭建 `~/.codewhale/tools/`，
  说明自描述 frontmatter 约定（`# name:` / `# description:` / `# usage:`）
  和遵循它的 `example.sh`。
  该目录有意不是自动加载的；
  通过 MCP、hooks 或 skills 将各个脚本接入智能体。
- `--plugins` — 用 `README.md` 和使用与 `SKILL.md` 相同 frontmatter 形状的
  `example/PLUGIN.md` 占位符搭建 `~/.codewhale/plugins/`。
  插件也不会自动加载；
  当你想要它们活跃时，从 skill、hook 或 MCP wrapper 中引用它们。
- `--all` 现在一起搭建 MCP + skills + tools + plugins。
- `--clean` — 列出 `~/.codewhale/sessions/checkpoints/latest.json`
  和 `offline_queue.json`（如果存在）。
  旧的 `~/.deepseek/sessions/checkpoints/` 文件不会自动扫描；
  设置 `CODEWHALE_HOME=~/.deepseek` 进行一次性的旧清理。
  传递 `--force` 实际删除匹配的文件。
  这永远不会触及真实会话历史或任务队列。

`--status` 和 `--clean` 与 scaffold 标志互斥。

## 为什么引擎剥离 XML/`[TOOL_CALL]` 文本

codewhale 仅通过 API 工具通道（结构化的 `tool_use` / `tool_call` 项）
发送和接收工具调用。
`crates/tui/src/core/engine.rs` 中的流式循环识别一组固定的
假包装起始标记——`[TOOL_CALL]`、`<codewhale:tool_call`、`<tool_call`、`<invoke `、
`<function_calls>`——并将它们从可见助手文本中清除，
而不会将它们变成结构化工具调用。
当包装被剥离时，循环为每轮发出一个紧凑的 `status` 通知，
以便用户看到可见文本缩小的原因。
将任何重新启用基于文本的工具执行的行为视为回归；
`crates/tui/tests/protocol_recovery.rs` 中的协议恢复测试锁定了契约。

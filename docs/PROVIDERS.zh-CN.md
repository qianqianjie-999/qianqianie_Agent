# Provider 注册表

本注册表描述绑定到当前 CodeWhale 代码库的 provider 行为。它有意保守：已发布的条目仅限于 provider ID、配置键、认证路径、基础 URL、模型解析以及代码库已知的 capability 元数据。

DeepSeek 仍是第一类默认 provider。NVIDIA NIM、OpenRouter、火山引擎 Ark、小米 MiMo、Novita、Fireworks、SiliconFlow、Arcee AI、DeepInfra、Together AI、Z.ai、StepFun、MiniMax、通用 OpenAI 兼容端点、自托管运行时、Moonshot/Kimi 和 Hugging Face Inference Providers 是用于在同一终端 harness 上运行其他托管或本地模型端点的附加路由。

保持同步的来源：

- `crates/config/src/lib.rs` - 共享 provider ID、默认值、环境变量优先级。
- `crates/tui/src/config.rs` - TUI provider ID、provider capability 元数据以及 provider 特定环境处理。
- `crates/agent/src/lib.rs` - `codewhale model list` 和 `codewhale model resolve` 使用的静态 `ModelRegistry`。
- `config.example.toml` 和 `docs/CONFIGURATION.md` - 用户面向的配置示例和环境变量参考。
- `scripts/check-provider-registry.py` - 规范 provider ID、实时 TUI provider ID、TOML 表名、静态注册表行以及文档化默认值的漂移检查。

## Provider 选择

规范 provider ID 为：

`deepseek`、`nvidia-nim`、`openai`、`atlascloud`、`wanjie-ark`、`volcengine`、`openrouter`、`xiaomi-mimo`、`novita`、`fireworks`、`siliconflow`、`siliconflow-CN`、`arcee`、`moonshot`、`zai`、`stepfun`、`minimax`、`sglang`、`vllm`、`ollama`、`huggingface`、`deepinfra`、`together`、`openai-codex` 和 `anthropic`。

使用任何这些 surface 选择 provider：

- CLI：`codewhale --provider <id>`
- TUI：`/provider <id>` 或 provider 选择器
- 环境变量：`CODEWHALE_PROVIDER=<id>`；`DEEPSEEK_PROVIDER=<id>` 是旧版别名
- 配置：`provider = "<id>"`

`deepseek-cn`、`deepseek_china`、`deepseekcn` 和 `deepseek-china` 被接受作为 `deepseek` 的旧版别名。它们不选择不同的官方主机；DeepSeek 在全球使用相同的官方 API 主机。

`huggingface`、`hugging-face`、`hugging_face` 和 `hf` 都选择 Hugging Face Inference Providers 路由。这是用于 chat/inference 的 OpenAI 兼容路由，不是 Hub 浏览、model-card 检查、上传或工件导出。

新的共享配置写入 `~/.codewhale/config.toml`。现有 `~/.deepseek/config.toml` 文件仍为兼容性被读取。

## 认证和环境规则

对于托管 provider，`codewhale auth set --provider <id>` 为该 provider 保存 API 密钥。API 密钥环境变量是保存配置和 keyring 凭证之后的回退输入；显式进程级 `--api-key` 仍为该启动赢得胜利。

对于基础 URL 和模型选择，优先使用：

- `CODEWHALE_BASE_URL` / `CODEWHALE_MODEL` 用于活动 provider。
- 下面列出的 provider 特定基础 URL/模型环境变量。
- `DEEPSEEK_BASE_URL`、`DEEPSEEK_MODEL` 和 `DEEPSEEK_DEFAULT_TEXT_MODEL` 作为旧版别名。

除非设置 `DEEPSEEK_ALLOW_INSECURE_HTTP=1`，否则拒绝非本地 `http://` 基础 URL。允许自托管运行时的环回 HTTP URL。

## 自定义 DeepSeek 兼容端点

大多数自定义 DeepSeek 兼容部署可以使用现有 provider ID。不要创建 `[providers.deepseek_custom]`；provider 表名是固定的。相反，选择最接近的已发货路由并覆盖其端点/模型：

- DeepSeek 兼容托管 API：保持 `provider = "deepseek"` 并设置 `[providers.deepseek].base_url` 加上 `[providers.deepseek].model`，或用 `DEEPSEEK_BASE_URL` 和 `DEEPSEEK_MODEL` 启动。
- 通用 OpenAI 兼容网关：使用 `provider = "openai"` 配合 `[providers.openai].base_url` 加上 `[providers.openai].model`，或用 `OPENAI_BASE_URL` 和 `OPENAI_MODEL` 启动。
- 本地 OpenAI 兼容运行时：使用 `provider = "vllm"`、`"sglang"` 或 `"ollama"` 配合匹配的 provider 特定基础 URL/模型值。

DeepSeek 兼容主机的示例用户配置：

```toml
provider = "deepseek"

[providers.deepseek]
api_key = "YOUR_API_KEY"
base_url = "https://your-provider.example/v1"
model = "deepseek-ai/DeepSeek-V4-Pro"
```

通用网关的示例配置：

```toml
provider = "openai"

[providers.openai]
api_key = "YOUR_GATEWAY_API_KEY"
base_url = "https://gateway.example/v1"
model = "your-deepseek-compatible-model"
```

带有损坏或拦截证书的私有网关应将 `SSL_CERT_FILE` 与受信任的 CA 包一起使用。作为最后手段，可以在活动的 `[providers.*]` 表上设置 `insecure_skip_tls_verify = true`；它仅适用于 LLM provider 客户端并由 `codewhale doctor` 显示。

将 `provider`、`api_key` 和 `base_url` 保持在用户配置或进程环境中。项目本地配置覆盖故意无法设置这些键，因此仓库无法静默地将提示或凭证重定向到其他端点。

## 已发货 Provider

| Provider ID | TOML 表 | 认证环境变量 | 基础 URL 环境变量和默认值 | 默认或静态模型 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `deepseek` | `[providers.deepseek]` | `DEEPSEEK_API_KEY` | `CODEWHALE_BASE_URL` / `DEEPSEEK_BASE_URL`；默认 `https://api.deepseek.com/beta` | `deepseek-v4-pro`、`deepseek-v4-flash`；兼容性别名 `deepseek-chat`、`deepseek-reasoner` | 第一类默认。Beta URL 启用严格工具模式、聊天前缀补全和 FIM 补全。将 `https://api.deepseek.com` 或 `/v1` 显式设置以选择退出 beta 专属功能。 |
| `nvidia-nim` | `[providers.nvidia_nim]` | `NVIDIA_API_KEY`、`NVIDIA_NIM_API_KEY`，回退 `DEEPSEEK_API_KEY` | `NVIDIA_NIM_BASE_URL`、`NIM_BASE_URL`、`NVIDIA_BASE_URL`；默认 `https://integrate.api.nvidia.com/v1` | `deepseek-ai/deepseek-v4-pro`、`deepseek-ai/deepseek-v4-flash` | 通过 NVIDIA NIM 托管的 DeepSeek V4。TUI 配置路径接受 `NVIDIA_NIM_MODEL`。 |
| `openai` | `[providers.openai]` | `OPENAI_API_KEY` | `OPENAI_BASE_URL`；默认 `https://api.openai.com/v1` | 注册表条目：`deepseek-v4-pro`、`deepseek-v4-flash`；默认配置模型 `deepseek-v4-pro` | 用于网关和自定义端点的通用 OpenAI 兼容路由。当用于明确的第三方 OpenAI 兼容路由时使用此，而不是发明新的 provider ID。接受 `OPENAI_MODEL`。 |
| `atlascloud` | `[providers.atlascloud]` | `ATLASCLOUD_API_KEY` | `ATLASCLOUD_BASE_URL`；默认 `https://api.atlascloud.ai/v1` | 默认 `deepseek-ai/deepseek-v4-flash`；当选择 AtlasCloud 时，显式 `vendor/model-id` 值直通 | OpenAI 兼容托管路由。TUI 配置路径接受 `ATLASCLOUD_MODEL`，静态 `ModelRegistry` 保持 DeepSeek V4 回退行，provider 提示的 CLI 模型 ID 按原样发送到 AtlasCloud。使用 Atlas Cloud 自己的目录或 Coding Plan 页面获取当前 provider 自有模型列表和定价。 |
| `wanjie-ark` | `[providers.wanjie_ark]` | `WANJIE_ARK_API_KEY`、`WANJIE_API_KEY`、`WANJIE_MAAS_API_KEY` | `WANJIE_ARK_BASE_URL`、`WANJIE_BASE_URL`、`WANJIE_MAAS_BASE_URL`；默认 `https://maas-openapi.wanjiedata.com/api/v1` | `deepseek-reasoner` | OpenAI 兼容托管路由。接受 `WANJIE_ARK_MODEL`、`WANJIE_MODEL` 和 `WANJIE_MAAS_MODEL`。 |
| `volcengine` | `[providers.volcengine]` | `VOLCENGINE_API_KEY`、`VOLCENGINE_ARK_API_KEY`、`ARK_API_KEY` | `VOLCENGINE_BASE_URL`、`VOLCENGINE_ARK_BASE_URL`、`ARK_BASE_URL`；默认 `https://ark.cn-beijing.volces.com/api/coding/v3` | `DeepSeek-V4-Pro`、`DeepSeek-V4-Flash` | 火山引擎/Volcano Engine Ark OpenAI 兼容编码端点。接受 `VOLCENGINE_MODEL` 和 `VOLCENGINE_ARK_MODEL`。 |
| `openrouter` | `[providers.openrouter]` | `OPENROUTER_API_KEY` | `OPENROUTER_BASE_URL`；默认 `https://openrouter.ai/api/v1` | `deepseek/deepseek-v4-pro`、`deepseek/deepseek-v4-flash`；近期大型 ID 包括 `arcee-ai/trinity-large-thinking`、`minimax/minimax-m3`、`xiaomi/mimo-v2.5-pro`、`qwen/qwen3.6-flash`、`qwen/qwen3.6-35b-a3b`、`qwen/qwen3.6-max-preview`、`qwen/qwen3.6-27b`、`qwen/qwen3.6-plus`、`google/gemma-4-31b-it`、`z-ai/glm-5.1`、`z-ai/glm-5.2`、`moonshotai/kimi-k2.7-code`、`moonshotai/kimi-k2.6` | 附加开放模型路由层。它不替换 DeepSeek；它让用户在选择时通过 OpenRouter 路由支持的模型 ID。 |
| `xiaomi-mimo` | `[providers.xiaomi_mimo]` | `XIAOMI_MIMO_TOKEN_PLAN_API_KEY`、`MIMO_TOKEN_PLAN_API_KEY`、`XIAOMI_MIMO_API_KEY`、`XIAOMI_API_KEY`、`MIMO_API_KEY` | `XIAOMI_MIMO_BASE_URL`、`MIMO_BASE_URL`、`XIAOMI_MIMO_MODE`、`MIMO_MODE`；默认 `https://token-plan-sgp.xiaomimimo.com/v1` | Chat: `mimo-v2.5-pro`、`mimo-v2.5`；语音/TTS: `mimo-v2.5-tts`、`mimo-v2.5-tts-voicedesign`、`mimo-v2.5-tts-voiceclone`、`mimo-v2-tts` | 小米 MiMo OpenAI 兼容聊天补全路由。Token Plan 密钥（`tp-...`）默认使用 `api-key` 认证和 token-plan 端点；按量付费模式使用标准 API 密钥（`sk-...`）和 `https://api.xiaomimimo.com/v1`。它发送 `max_completion_tokens` 并使用 MiMo 的 `thinking` 字段进行推理控制。`codewhale speech` / `tts` 使用 TTS 模型。 |
| `novita` | `[providers.novita]` | `NOVITA_API_KEY` | `NOVITA_BASE_URL`；默认 `https://api.novita.ai/openai/v1` | `deepseek/deepseek-v4-pro`、`deepseek/deepseek-v4-flash` | 用于 DeepSeek 模型 ID 的 OpenAI 兼容托管路由。使用配置或 `CODEWHALE_MODEL` / `DEEPSEEK_MODEL` 进行模型覆盖。 |
| `fireworks` | `[providers.fireworks]` | `FIREWORKS_API_KEY` | `FIREWORKS_BASE_URL`；默认 `https://api.fireworks.ai/inference/v1` | `accounts/fireworks/models/deepseek-v4-pro` | OpenAI 兼容托管路由。使用配置或 `CODEWHALE_MODEL` / `DEEPSEEK_MODEL` 进行模型覆盖。 |
| `siliconflow` | `[providers.siliconflow]` | `SILICONFLOW_API_KEY` | `SILICONFLOW_BASE_URL`；默认 `https://api.siliconflow.com/v1` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | OpenAI 兼容托管路由。官方文档使用 `.com` 端点。接受 `SILICONFLOW_MODEL`。推理别名 `deepseek-reasoner` 和 `deepseek-r1` 映射到 Pro；`deepseek-chat` 和 `deepseek-v3` 映射到 Flash。 |
| `siliconflow-CN` | `[providers.siliconflow_cn]` | `SILICONFLOW_API_KEY` | `SILICONFLOW_BASE_URL`；默认 `https://api.siliconflow.cn/v1` | 使用 SiliconFlow 模型集 | 中国区域 SiliconFlow 路由。未设置时回退到 `[providers.siliconflow]` 的 api_key / base_url / model。用 `provider = "siliconflow-CN"` 或 `CODEWHALE_PROVIDER=siliconflow-CN` 选择它。 |
| `arcee` | `[providers.arcee]` | `ARCEE_API_KEY` | `ARCEE_BASE_URL`；默认 `https://api.arcee.ai/api/v1` | `trinity-large-thinking`、`trinity-large-preview` | Arcee AI 直接 OpenAI 兼容路由，跟踪为 256K 上下文 BF16 服务。接受 `ARCEE_MODEL`。OpenRouter 的 `arcee-ai/trinity-large-thinking` 保持 OpenRouter 命名空间模型 ID；直接 Arcee 使用裸 `trinity-large-thinking` ID。 |
| `moonshot` | `[providers.moonshot]` | `MOONSHOT_API_KEY`、`KIMI_API_KEY` | `MOONSHOT_BASE_URL`、`KIMI_BASE_URL`；默认 `https://api.moonshot.ai/v1` | `kimi-k2.7-code`、`kimi-k2.6`；Kimi Code 路径在 `https://api.kimi.com/coding/v1` 使用 `kimi-for-coding` | Moonshot/Kimi 路由。`kimi` 和 `kimi-k2` 别名选择 `kimi-k2.7-code`；接受 `MOONSHOT_MODEL`、`KIMI_MODEL_NAME` 和 `KIMI_MODEL`。Kimi 思考通过 `reasoning_content` 流式传输；CodeWhale 将其保留在 Thinking 单元中并为其进行思考/工具调用连续性重放。`[providers.moonshot] auth_mode = "kimi_oauth"` 从 `KIMI_CODE_HOME`/`~/.kimi-code` 读取 Kimi Code OAuth 凭证，带旧版 `KIMI_SHARE_DIR`/`~/.kimi` 回退。 |
| `zai` | `[providers.zai]` | `ZAI_API_KEY`、`Z_AI_API_KEY` | `ZAI_BASE_URL`、`Z_AI_BASE_URL`；默认 `https://api.z.ai/api/coding/paas/v4`；通用 API `https://api.z.ai/api/paas/v4` | `GLM-5.2` 默认；`GLM-5.1`、`GLM-5-Turbo` 可用 | Z.AI GLM Coding Plan 路由。`GLM-5.2` 是默认的；设置 `model = "GLM-5.1"` 或 `ZAI_MODEL=GLM-5.1` 获取更小的模型，或 `GLM-5-Turbo` 用于 faster/explore 子智能体使用的快速变体。 |
| `stepfun` | `[providers.stepfun]` | `STEPFUN_API_KEY`、`STEP_API_KEY` | `STEPFUN_BASE_URL`、`STEP_BASE_URL`；默认 `https://api.stepfun.ai/v1` | `step-3.7-flash` | StepFun / StepFlash 直接 OpenAI 兼容路由。接受 `STEPFUN_MODEL` 和 `STEP_MODEL`。 |
| `minimax` | `[providers.minimax]` | `MINIMAX_API_KEY` | `MINIMAX_BASE_URL`；默认 `https://api.minimax.io/v1`；中国境内 `https://api.minimaxi.com/anthropic` 的 Anthropic 兼容路由 | `MiniMax-M3`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M2.5`、`MiniMax-M2.5-highspeed`、`MiniMax-M2.1`、`MiniMax-M2.1-highspeed`、`MiniMax-M2` | MiniMax 直接 OpenAI 兼容路由。CodeWhale 发送 `reasoning_split = true` 以便 MiniMax 思考与答案文本分开到达，直接 MiniMax ID 与 `minimax/minimax-m3` 等 OpenRouter 命名空间 ID 保持不同。 |
| `sglang` | `[providers.sglang]` | 可选 `SGLANG_API_KEY` | `SGLANG_BASE_URL`；默认 `http://localhost:30000/v1` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | 自托管 OpenAI 兼容路由。本地部署通常省略认证。接受 `SGLANG_MODEL`。 |
| `vllm` | `[providers.vllm]` | 可选 `VLLM_API_KEY` | `VLLM_BASE_URL`；默认 `http://localhost:8000/v1` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | 自托管 vLLM OpenAI 兼容路由。本地部署通常省略认证。接受 `VLLM_MODEL`。 |
| `ollama` | `[providers.ollama]` | 可选 `OLLAMA_API_KEY` | `OLLAMA_BASE_URL`；默认 `http://localhost:11434/v1` | `deepseek-coder:1.3b`；provider 提示的自定义标签直通 | 自托管 Ollama OpenAI 兼容路由。本地部署通常省略认证。接受 `OLLAMA_MODEL`。 |
| `huggingface` | `[providers.huggingface]` | `HUGGINGFACE_API_KEY`、`HF_TOKEN` | `HUGGINGFACE_BASE_URL`、`HF_BASE_URL`；默认 `https://router.huggingface.co/v1` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | Hugging Face Inference Providers OpenAI 兼容路由。接受的别名：`huggingface`、`hugging-face`、`hugging_face`、`hf`。组织前缀模型 ID 直通。接受 `HUGGINGFACE_MODEL` 和 `HF_MODEL`。Hub 浏览/导出是单独的将来功能。 |
| `deepinfra` | `[providers.deepinfra]` | `DEEPINFRA_API_KEY`、`DEEPINFRA_TOKEN` | `DEEPINFRA_BASE_URL`；默认 `https://api.deepinfra.com/v1/openai` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | DeepInfra OpenAI 兼容路由。OpenAI SDK 的直接替代品。 |
| `together` | `[providers.together]` | `TOGETHER_API_KEY` | `TOGETHER_BASE_URL`；默认 `https://api.together.xyz/v1` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | Together AI OpenAI 兼容路由。接受 `TOGETHER_MODEL`。模型别名 `deepseek-v4-pro` 和 `deepseek-v4-flash` 规范化为 Together 的组织前缀 ID。 |
| `openai-codex` | `[providers.openai_codex]` | 通过 `codex login` 的 OAuth（`~/.codex/auth.json`）；环境变量覆盖 `OPENAI_CODEX_ACCESS_TOKEN`、`CODEX_ACCESS_TOKEN` | `OPENAI_CODEX_BASE_URL`/`CODEX_BASE_URL`；默认 `https://chatgpt.com/backend-api` | `gpt-5.5` | **实验性。** 重用您现有的 ChatGPT/Codex CLI OAuth 登录并通过 `/codex/responses` 的 OpenAI Responses API 通信。访问令牌从 `~/.codex/auth.json` 读取和刷新；不存储 API 密钥。接受 `OPENAI_CODEX_MODEL`/`CODEX_MODEL` 和 `OPENAI_CODEX_ACCOUNT_ID`/`CODEX_ACCOUNT_ID`。CodeWhale 用 400K Codex 家族有效上下文窗口为这条路预算，即使公共 API 模型表列出更大的原生 `gpt-5.5` 窗口。 |
| `anthropic` | `[providers.anthropic]` | `ANTHROPIC_API_KEY` | `ANTHROPIC_BASE_URL`；默认 `https://api.anthropic.com` | `claude-opus-4-8`、`claude-sonnet-4-6`（默认）、`claude-haiku-4-5` | 原生 Anthropic Messages API 路由（`/v1/messages`、`x-api-key` + `anthropic-version: 2023-06-01`）——不是 OpenAI 兼容的。通过 `cache_control` 断点进行提示缓存，自适应思考 + `output_config.effort`，签名思考块逐字重放，缓存遥测根据 #2961 规范化。接受 `ANTHROPIC_MODEL`。 |

### Hugging Face Provider vs MCP vs Hub

CodeWhale 的 `huggingface` provider ID 只是 Hugging Face Inference Providers 的 OpenAI 兼容 chat 推理路由。它用 `/provider huggingface`、`CODEWHALE_PROVIDER=huggingface` 或 `provider = "huggingface"` 选择。

Hugging Face MCP 是一个单独的外 部工具路由。通过 `docs/MCP.md` 中描述的 MCP 配置进行配置，优选使用 <https://huggingface.co/settings/mcp> 的设置生成片段。在 TUI 中，`/hf mcp status` 检查 Hugging Face MCP 服务器是否出现在解析的 MCP 配置中，`/hf mcp setup` 打印设置工作流和仅形状占位符，`/hf concepts` 解释 provider/MCP/Hub 区别。

Hub 发布或仓库管理仍通过 Hub 本机工具（如 `huggingface_hub` 或 git）的显式用户操作。`/hf` 助手不上传到 Hugging Face，也不执行直接的 Hugging Face Hub HTTP 搜索。

### 小米 MiMo 注意事项

`xiaomi-mimo` 默认为 `mimo-v2.5-pro` 用于长期上下文推理和编码工作。聊天选择器也暴露最新 Omni 模型 `mimo-v2.5`。小米 MiMo TTS 可通过 `codewhale --provider xiaomi-mimo speech "text" --model tts`（或 `tts` 别名）以及 Agent/YOLO 模式下的模型可见 `speech` / `tts` 工具使用。

Token Plan 密钥默认为新加坡端点 `https://token-plan-sgp.xiaomimimo.com/v1`。如果您的 MiMo 账户为中国区域配置，在 `[providers.xiaomi_mimo]` 中显式设置 `base_url = "https://token-plan-cn.xiaomimimo.com/v1"` 或设置 `mode = "token-plan-cn"`。欧洲 Token Plan 账户可使用 `mode = "token-plan-ams"`；`mode = "pay-as-you-go"` 选择标准 API 端点和标准 MiMo 密钥系列。

语音设计和语音克隆速记映射到 `mimo-v2.5-tts-voicedesign` 和 `mimo-v2.5-tts-voiceclone`。小米当前的[图像理解指南](https://platform.xiaomimimo.com/docs/en-US/usage-guide/multimodal-understanding/image-understanding)包括用于图像输入的 `mimo-v2.5`。CodeWhale 通过单独的 `[vision_model]` / `image_analyze` 路径暴露图像分析；当使用 MiMo 进行视觉时，将该模型设置为 `mimo-v2.5`。

### 近期 OpenRouter 大型模型

OpenRouter 补全和静态注册表行包括 2026 年 4 月起通过 OpenRouter 模型元数据验证的大型模型：
`arcee-ai/trinity-large-thinking`、`qwen/qwen3.6-flash`、`qwen/qwen3.6-35b-a3b`、`qwen/qwen3.6-max-preview`、`qwen/qwen3.6-27b`、`qwen/qwen3.6-plus`、`minimax/minimax-m3`、`xiaomi/mimo-v2.5-pro`、`xiaomi/mimo-v2.5`、`moonshotai/kimi-k2.7-code`、`moonshotai/kimi-k2.6`、`z-ai/glm-5.1`、`z-ai/glm-5.2`、`z-ai/glm-5-turbo`、`tencent/hy3-preview`、`google/gemma-4-31b-it`、`google/gemma-4-26b-a4b-it` 和 `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`。
`minimax/minimax-m3` 从 OpenRouter 2026 年 5 月 31 日列表中添加，作为用于编码、工具使用和长期 agent 工作的 1M 上下文多模态模型。
`z-ai/glm-5.2` 现在是 Z.AI Coding Plan 和 OpenRouter 上默认的 GLM 路由；`GLM-5.1` / `z-ai/glm-5.1` 作为更小的模型保持可用，`GLM-5-Turbo` / `z-ai/glm-5-turbo` 作为 faster/explore 子智能体使用的更快同家族兄弟。

## 静态模型注册表

`codewhale model list` 和 `codewhale model resolve` 使用 `crates/agent/src/lib.rs` 中的静态注册表。这与实时 `/models` 发现不同。当端点支持模型列表时，使用 `/models` 或 `codewhale models` 从活动 API 端点获取模型 ID。

| Provider | 静态注册表条目 | 工具调用 | 注册表推理标志 |
| --- | --- | --- | --- |
| `deepseek` | `deepseek-v4-pro`、`deepseek-v4-flash` | yes | yes |
| `nvidia-nim` | `deepseek-ai/deepseek-v4-pro`、`deepseek-ai/deepseek-v4-flash` | yes | yes |
| `openai` | `deepseek-v4-pro`、`deepseek-v4-flash` | yes | yes |
| `atlascloud` | `deepseek-ai/deepseek-v4-flash`、`deepseek-ai/deepseek-v4-pro` | yes | yes |
| `wanjie-ark` | `deepseek-reasoner` | yes | yes |
| `volcengine` | `DeepSeek-V4-Pro`、`DeepSeek-V4-Flash` | yes | yes |
| `openrouter` | `deepseek/deepseek-v4-pro`、`deepseek/deepseek-v4-flash`、`arcee-ai/trinity-large-thinking`、`minimax/minimax-m3`、`minimax/minimax-2.7`、`xiaomi/mimo-v2.5-pro`、`xiaomi/mimo-v2.5`、`qwen/qwen3.6-flash`、`qwen/qwen3.6-35b-a3b`、`qwen/qwen3.6-max-preview`、`qwen/qwen3.6-27b`、`qwen/qwen3.6-plus`、`qwen/qwen3.7-max`、`moonshotai/kimi-k2.7-code`、`moonshotai/kimi-k2.6`、`z-ai/glm-5.1`、`z-ai/glm-5.2`、`z-ai/glm-5-turbo`、`tencent/hy3-preview`、`google/gemma-4-31b-it`、`google/gemma-4-26b-a4b-it`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`、`nvidia/nemotron-3-ultra-550b-a55b` | yes | yes |
| `xiaomi-mimo` | `mimo-v2.5-pro`、`mimo-v2.5`；语音/TTS ID 通过 `codewhale speech` / `tts` 选择 | yes | chat 模型 yes；语音/TTS 模型 no |
| `novita` | `deepseek/deepseek-v4-pro`、`deepseek/deepseek-v4-flash` | yes | yes |
| `fireworks` | `accounts/fireworks/models/deepseek-v4-pro` | yes | yes |
| `siliconflow` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | yes | yes |
| `arcee` | `trinity-large-thinking`、`trinity-large-preview`；provider 提示的自定义模型 ID 直通 | yes | `trinity-large-thinking` yes；`trinity-large-preview` no |
| `moonshot` | `kimi-k2.7-code`、`kimi-k2.6` | yes | yes |
| `zai` | `GLM-5.2`、`GLM-5.1`、`GLM-5-Turbo`；provider 提示的自定义模型 ID 直通 | yes | yes |
| `stepfun` | `step-3.7-flash` | yes | no |
| `minimax` | `MiniMax-M3`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M2.5`、`MiniMax-M2.5-highspeed`、`MiniMax-M2.1`、`MiniMax-M2.1-highspeed`、`MiniMax-M2` | yes | yes |
| `sglang` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | yes | yes |
| `vllm` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | yes | yes |
| `ollama` | `deepseek-coder:1.3b`；当 provider 提示为 `ollama` 时自定义标签直通 | yes | no |
| `huggingface` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | yes | no |
| `deepinfra` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | yes | yes |
| `together` | `deepseek-ai/DeepSeek-V4-Pro`、`deepseek-ai/DeepSeek-V4-Flash` | yes | yes |
| `openai-codex` | `gpt-5.5` | yes | yes |
| `anthropic` | `claude-opus-4-8`、`claude-sonnet-4-6`、`claude-haiku-4-5` | yes | `claude-opus-4-8` 和 `claude-sonnet-4-6` yes；`claude-haiku-4-5` no |

AtlasCloud 保持与配置层相同的默认模型，并为 Pro 和 Flash 行添加 provider 范围的别名。其他 AtlasCloud 模型 ID 仍应通过 `ATLASCLOUD_MODEL`、配置或在可用时通过实时模型列表选择。

## Capability 元数据

`codewhale-tui doctor --json` 暴露 `capability` 对象。这是静态元数据，不是实时 API 探测。当前字段为：

`resolved_provider`、`resolved_model`、`context_window`、`max_output`、`thinking_supported`、`cache_telemetry_supported` 和 `request_payload_mode`。

大多数已发货 provider 使用 Chat Completions 请求负载模式。原 生 Anthropic 使用 Messages，`openai-codex` 使用 Responses。

| Provider/模型类 | 上下文窗口 | 最大输出元数据 | 思考支持 | 缓存遥测 | FIM 端点 |
| --- | --- | --- | --- | --- | --- |
| DeepSeek V4 (`deepseek-v4-pro`、`deepseek-v4-flash`) | 1,000,000 | 384,000 | yes | yes | 仅 DeepSeek beta |
| DeepSeek 兼容性别名 (`deepseek-chat`、`deepseek-reasoner`) | 1,000,000 | 384,000 | yes | yes | 仅 DeepSeek beta |
| NVIDIA NIM V4 注册表模型 | 1,000,000 | 384,000 | yes | yes | 代码中未记录 |
| 火山引擎 Ark V4 模型 ID | 1,000,000 | 384,000 | yes | yes | 代码中未记录 |
| OpenRouter、Novita、Fireworks、SiliconFlow、SGLang 和 vLLM V4 模型 ID | 1,000,000 | 384,000 | yes | no | 代码中未记录 |
| 小米 MiMo `mimo-v2.5-pro`、`mimo-v2.5` | 1,000,000 | 131,072 | yes | no | 代码中未记录 |
| OpenRouter Qwen 3.6 Flash / Plus | 1,000,000 | 65,536 | yes | no | 代码中未记录 |
| OpenRouter Qwen 3.6 35B / 27B | 262,144 | 262,140 | yes | no | 代码中未记录 |
| OpenRouter Qwen 3.6 Max Preview | 262,144 | 65,536 | yes | no | 代码中未记录 |
| OpenAI API `gpt-5.5` | 1,050,000 | 128,000 | yes | no | 代码中未记录 |
| OpenAI Codex / ChatGPT 路由 (`openai-codex`) | 400,000 有效 | 128,000 | yes | no | 路由在 `/codex/responses` 使用 Responses 负载 |
| Wanjie Ark `reasoner` / `r1` 模型 ID | 128,000 | 4,096 | yes | no | 代码中未记录 |
| 直接 Arcee API `trinity-large-thinking` | 262,144 | 262,144 | yes | no | 代码中未记录 |
| 直接 Arcee API `trinity-large-preview` | 262,144 | 4,096 | 医生 capability 元数据中 no | no | 代码中未记录 |
| 直接 Moonshot/Kimi `kimi-k2.7-code`、`kimi-k2.6`、`kimi-for-coding` | 262,144 | 262,144 | yes | no | 代码中未记录 |
| 直接 Z.AI `GLM-5.2`（默认）| 1,000,000 | 131,072 | yes | no | 代码中未记录 |
| 直接 Z.AI `GLM-5.1` | 202,752 | 131,072 | yes | no | 代码中未记录 |
| 直接 Z.AI `GLM-5-Turbo` | 202,752 | 131,072 | yes | no | faster/explore 子智能体兄弟 |
| 直接 MiniMax `MiniMax-M3` | 1,000,000 | 524,288 | yes | no | 代码中未记录 |
| 直接 MiniMax M2.x 模型 | 204,800 | MiniMax 输出元数据提升之前的 4,096 回退 | yes | no | 代码中未记录 |
| 通用 `openai` 和 AtlasCloud | 128,000 | 4,096 | 医生 capability 元数据中 no | no | 代码中未记录 |
| Ollama | 8,192 | 4,096 | no | no | 代码中未记录 |
| Hugging Face Inference Providers V4 模型 ID | 131,072 | 4,096 | yes | no | 代码中未记录 |
| 其他已识别 DeepSeek 模型 ID | 128,000，除非模型名称带有显式 `Nk` 提示 | 4,096 | 除非匹配 V4/reasoner 逻辑否则 no | 仅 DeepSeek/NIM | 仅 DeepSeek beta |

工具调用支持由静态 `ModelRegistry` 和端点接受 OpenAI 兼容 `tools` 负载的能力单独跟踪。自定义 OpenAI 兼容或本地端点即使 CodeWhale 可以发送 schema 仍可能拒绝工具调用。

### Hugging Face Inference Providers 注意事项

已发货的 Hugging Face 路由针对 `https://router.huggingface.co/v1` 的 OpenAI 兼容 Inference Providers 路由器。首先用 `HUGGINGFACE_API_KEY` 配置认证，或 `HF_TOKEN` 作为回退。首先用 `HUGGINGFACE_BASE_URL` 配置端点，或 `HF_BASE_URL` 作为回退；首先用 `HUGGINGFACE_MODEL` 配置模型，或 `HF_MODEL` 作为回退。

# Model Lab 路线图

Model Lab 是 CodeWhale 计划的开放模型工作台。北极星很简单：CodeWhale 应该成为每个提供开源和开放权重模型的 provider 的最佳终端编码 agent 工作台。Model Lab 是这些模型变得可发现、可评估、可路由、可服务和可导出的方式，而不会削弱当前的终端代理契约：本地工作区控制、显式 provider auth、审批 gate 和清晰的隐私边界。

本文档是路线图语言。以下某些工作集仅为路线图。

## 今日已实现

- DeepSeek 是今日的第一类默认 provider，具有 `deepseek-v4-pro`、`deepseek-v4-flash`、流式思考块、Fin 路由、`DEEPSEEK_*` 环境变量和 `~/.deepseek` 配置兼容性。
- OpenRouter、Novita、Fireworks、NVIDIA NIM、AtlasCloud、Wanjie Ark、Hugging Face Inference Providers、通用 OpenAI 兼容端点、SGLang、vLLM 和 Ollama 是支持的 provider 路径，只要它们的 ID 出现在 `/provider`、`codewhale --provider` 或 `codewhale models` 中。
- Hugging Face Inference Providers 可通过 `https://router.huggingface.co/v1` 的 OpenAI 兼容路由器获得。选择带有 `huggingface`、`hugging-face`、`hugging_face` 或 `hf` 的路由；配置 `HUGGINGFACE_API_KEY` 或 `HF_TOKEN` 用于 auth。
- 模型自动路由为每轮选择具体的 DeepSeek 模型和思考级别。它不是一个 TUI 模式。
- Fin 是用于路由、摘要、廉价检查、RLM 子调用、唤醒验证和二进制完成检查的快速 `deepseek-v4-flash` 思考关闭路径。
- 自我托管的 OpenAI 兼容端点可通过 SGLang、vLLM、Ollama 或通用 `openai` provider 配置使用。

## 仍有计划

- 原生 Hugging Face Hub 浏览器、模型护照选择器或直接 Hub 搜索工作流。OpenAI 兼容的 Hugging Face Inference Providers 路由作为聊天 provider 单独实现。
- 内置 Hugging Face 模型卡、数据集、适配器、safetensors 元数据、Spaces 或 Jobs 工作流。
- 原生 Unsloth、NeMo 或 Arcee 集成。
- 专用 Model Lab UI 标签。
- 内置基准测试套件、eval 排行榜、托管可观察性或训练基础设施编排。

在这些落地之前，使用上面的 provider 路径、MCP 服务器或由用户明确配置的外部工作流。

## Model Lab 原则

Model Lab 应该帮助用户回答实际问题：

- 哪个模型应该处理这一轮？
- 哪个开放或开放权重模型我可以在本地运行或通过可信的 provider 运行？
- 哪个 provider 以我需要的延迟、价格、上下文窗口、许可证和隐私姿态提供这个模型？
- 这个模型花了多少钱，它表现如何，什么数据离开了我的机器？
- 我可以复现、导出或自我托管路由吗？

它永远不应该隐藏 provider 边界、静默上传本地工件，或在 CodeWhale 实际可以路由到它之前将模型描述为可用。

## Hugging Face 工作集

今日已实现：

- Hugging Face Inference Providers 作为显式 OpenAI 兼容路由器 provider，用 `huggingface`、`hugging-face`、`hugging_face` 或 `hf` 选择。
- 模型 ID 完全按照选择的方式发送到路由器，包括带 org 前缀的 Hugging Face 模型 ID。

计划范围：

- Hub API auth 和模型发现。
- 模型卡、许可证、标签、safetensors 元数据、适配器和数据集链接，以终端友好的方式 surface。
- 在已单独分离的 Hugging Face Inference Providers 聊天路由之上的原生 Hub 浏览器和模型护照元数据。
- Hugging Face Jobs 作为用户批准实验的可选远程执行路径。

目前非目标：声称在代码中实现这些 surface 之前就存在原生 Hub 搜索、模型护照、Spaces/Jobs 或 Model Lab UI。推理 provider API 密钥不暗示 Hub 浏览/导出、上传或 Jobs 授权。

## Unsloth 工作集

计划范围：

- 面向已经拥有数据和处理路径的用户的微调配方和适配器工作流。
- 保持数据集、适配器和检查点位置明确的导出指南。
- 可返回本地服务或托管 OpenAI 兼容端点的模型的兼容性说明。

## NeMo 工作集

计划范围：

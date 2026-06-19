# 更新日志

此项目所有值得注意的更改都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)，此项目遵循 [Semantic Versioning](https://semver.org/spec/v2.0.0.html)。

## [Unreleased]

## [0.8.62] - 2026-06-17

### Changed

- **GLM-5.2 现在是默认的直接 Z.AI 模型。** `DEFAULT_ZAI_MODEL` 在 `codewhale-tui` 和 `codewhale-config` 中都解析为 `GLM-5.2`；`glm-5.1` 别名仍解析为 `GLM-5.1`（默认值从别名分支解耦，因此不再跟踪默认值）。文档和 `config.example.toml` 不再将 GLM-5.2 描述为 opt-in 预览。
- **GLM-5-Turbo 注册为真实模型** 并作为 GLM 家族的更快/explore 子代理兄弟连接：a `GLM-5.2` 父代理将 faster/explore 子代理路由到 `GLM-5-Turbo`（直接 Z.ai）和 `z-ai/glm-5-turbo`（OpenRouter），而不是下到 GLM-5.1。GLM-5.1 和 GLM-5-Turbo 本身没有更便宜的层，子在父代理上保持。
- **`type: "explore"` 子代理默认为 `model_strength: "faster"`。** 有界只读查找/搜索/状态工作现在自动使用更便宜的同系列兄弟，除非提供了明确的 `model` 或 `model_strength: "same"`。非 explore 角色保持保守的 `same` 默认值。
- **GPT-5.5 / OpenAI Codex faster 路由保持在 GPT-5.5 上**，推理解析为 `low`（Codex Responses API 没有真正的 `off`，因此解析的努力现在是诚实的 `low` 而不是被静默重写为 `off`）。当不存在更便宜的同 provider 兄弟时，不会编造 DeepSeek/GLM 回退。DeepSeek Pro→Flash 路由及其无思考更快通道保持不变。
- **基础提示 / 委托技能指导** 更新以鼓励并行只读探索（2-4 个 `type: "explore"` 子代理），用于广泛的 repo、版本、分支、基准测试和 API-surface 调查，同时在父代理中保持架构、集成和最终验证。委托技能示例现在使用 provider 中立的 `model_strength` 而不是硬编码的 DeepSeek 模型 id。
- **Agent 综合 guardrails。** 基础宪章现在围绕充分证据而不是开放式持久化来构建工具：额外的读取、搜索和委托必须针对缺失的事实，代理应该用限制来回答，而不是无限扩大搜索。运行时循环 guard 现在更早地阻止重复只读/委托调用，并用一个强制综合工具错误 cap 单轮中重复的广泛查找/委托循环。Guard 元数据区分完全重复（`identical_tool_call`）和无进度循环（`no_progress_tool_loop`）。
- **子代理交接和可见性。** 直接子代理完成在下一个父模型请求之前被排空，因此完成的子代理可以立即唤醒主模型，而不是等待空工具使用分支或空闲引擎路径。嵌套子代理现在向其直接父收件箱报告完成；主模型仍仅接收直接子代理的完成，避免孙代理洪水，同时保留嵌套证据流。子代理输出指导现在要求子代理依赖子报告时提供子代理来源：当子代理依赖子报告时，引用子 `agent_id` 和子的 EVIDENCE 行，不要将子代理发现呈现为直接验证的事实。侧边栏将子代理ordering为父/子树，并用父代理和深度信息注释嵌套行在悬停文本中。
- **子代理摘要来源（#2652）。** 子代理的自由文本结果现在被明确视为未验证的自我报告而不是确认的证据。完成 sentinel 带有 `summary_kind: complete | truncated`，因此父模型可以分支判断它是看到了完整报告还是被剪切的摘要。短摘要（≤ 12,000 字符）得到软的"重新验证实质性声明"后缀；更长的摘要被头尾截断，并带有诚实的标记，说明省略的中间部分无法通过 `retrieve_tool_result` 检索。因此每个摘要恰好携带一个边界标记，而不是两者都带。
- **Provider 元数据集中化。** Provider 环境变量、配置键、别名和 auth 提示现在通过共享 `ProviderMetadata` 注册表在 `codewhale-config`、`codewhale-tui` 和 `codewhale-cli` 之间解析，减少 provider 选择器、`codewhale auth`、`doctor --json` 和设置提示之间的漂移。

### Added

- **Agent 澄清问题（#3102）。** 代理现在拥有第一类 `request_user_input` 工具，通过模态 UI surface 向用户提出结构化澄清问题，而不是仅发出聊天消息并希望用户注意到。镜像 approval/secret-request 流程，harness 已用于权限。该工具接受 1-3 个问题，每个问题带有 header、id、2-4 个可选选项（标签 + 描述）以及 `allow_free_text` / `multi_select` 标志（两者都默认为 `false` 以保持向后兼容）。输入在前端验证并带有可操作的错误。在所有层连接：`request_user_input` 工具、引擎处理（`turn_loop` → `approval`）、交互式 TUI 模态（`UserInputView`）具有完整键盘导航，以及运行时协议（`EventFrame::UserInputRequest` + `AppRequest::SubmitUserInput`），因此无头/app-server 客户端可以编程方式回答。并行测试覆盖线往返和省略标志默认值。
- **对话超链接 — 带外 OSC 8（#3029）。** 可点击文件/文件:行/URL 链接现在通过列漂移安全路径到达终端。链接负载由 markdown 渲染器嵌入带内，然后从 ratatui 缓冲区单元格中提取并由 `ColorCompatBackend` 带外重新发出 —— 因此 `ESC` 字节从不占据显示列或破坏选择。支持终端获得实时超链接；其他终端看到标签文本不变。剪贴板/选择提取在纵深防御中剥离残余代码。
- **仅 CodeWhale 技能发现 gate（#3296）。** 新 `[skills].scan_codewhale_only = true` 将会话时间技能发现限制在 CodeWhale 拥有的根目录（`<workspace>/.codewhale/skills`、`~/.codewhale/skills` 和任何显式 `skills_dir`），同时忽略跨工具目录（如...

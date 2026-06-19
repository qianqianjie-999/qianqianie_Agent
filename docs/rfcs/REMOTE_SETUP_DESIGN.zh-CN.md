# `codewhale remote-setup` — 设计和实施计划

状态：**设计**（不要针对 0.8.48 发布 wrap 实现；在分支上或 0.8.48 发布后落地）。作者交接文档，镜像 `REFACTOR_HANDOFF.md` 的风格。

## 目标

一个命令 —— `codewhale remote-setup` —— 引导用户完成以下远程 CodeWhale agent 的部署，用户可以通过手机聊天应用与之对话：

- **云目标：** 腾讯 Lighthouse **或** Azure（可扩展到 GCP/Hetzner/bare）。
- **聊天桥接：** 飞书/Lark **或** Telegram（可扩展到 Slack/Discord）。
- **模型 provider：** 现有 `PROVIDERS` 注册表中的任何条目（DeepSeek、OpenAI、NVIDIA NIM、Atlascloud、WanjieArk、OpenRouter、Novita、Fireworks、Moonshot、SGLang、vLLM、Ollama、Xiaomi）。

与用户锁定的决策：
- **形式：** 二进制内置的原生 Rust 子命令（触及 `crates/cli` + `crates/tui`）。
- **范围：** 生成部署包**并且**可选地通过云 CLI（`az` / CNB）自动配置，位于确认门之后。

## 先前实践：Hermes Agent（仅参考 —— 不要复制）

Nous Research 的 Hermes Agent（Python）解决了相同的问题，**验证了此设计**。用它来获取想法；保持 CodeWhale 的风格（Rust 核心、零依赖 Node 桥接、纯文本回复）。

- 其 `gateway/platform_registry.py` 正是这里表驱动方法：一个 `PlatformEntry { name, label, adapter_factory, check_fn, validate_config, required_env, install_hint, setup_fn, source }`。这 1:1 映射到我们的 `BridgeSpec`/`CloudTarget` 行，其每个平台的 `setup_fn` + `required_env` 是我们的向导读取以提示的内容。单个网关进程向多个平台扇出 —— 我们想要的模型。
- 其 `gateway/pairing.py` 镜像我们的允许列表/首次配对流程。

### Telegram 加固检查表（从 `gateway/platforms/telegram.py` 挖掘）

该适配器经过战斗测试；其方法名称列举了我们 MVP 桥接应该处理的边缘情况。针对 `integrations/telegram-bridge` 的状态：

| 边缘情况 | Hermes | 我们的桥接 |
|---|---|---|
| 409 轮询冲突（两个 `getUpdates`） | `_looks_like_polling_conflict` | **done** — 轮询循环退避 10s + 警告 |
| 429 `retry_after` | 速率限制处理 | **done** — `telegramApi` 遵守 `parameters.retry_after` |
| 论坛"General topic = 1" 发送/打字不对称 | `_message_thread_id_for_send` vs `_for_typing` | **done** — 在发送时 id 为 1 时省略 `message_thread_id` |
| 重启后"要回复的消息未找到" | `_send_with_dm_topic_reply_anchor_retry` | **绕过** — 我们从不设置 `reply_to_message_id` |
| 网络/连接超时重试 | `_looks_like_network_error` | 部分 — 轮询循环中通用 3s 退避 |
| 文本批处理 + 进度编辑（编辑一条消息 vs 垃圾邮件） | `test_telegram_text_batching` | **推迟** — 我们每 15s 发送一个块 |
| MarkdownV2 转义 + 表格渲染 | `_escape_mdv2`、`_wrap_markdown_tables` | **推迟** — 纯文本（安全；表格看起来是纯的）|
| Webhook 模式作为长轮询的替代 | `_webhook_mode` | 范围外 — 仅长轮询（无入站端口）|

推迟的项目是有意的：进度编辑和 MarkdownV2 增加了真正的 UX 抛光，但也增加了复杂性，而且（对于 MDV2）一整类解析器转义错误。在 `remote-setup` 落地后重新访问。

## 设计原则：表驱动，像 `ProviderSpec` 一样

provider 注册表（`crates/config/src/lib.rs::PROVIDERS`）是要复制的模型："添加 provider 是一行。"将相同的方法应用于云和桥接，这样矩阵通过数据增长，而不是通过新的控制流。

```
        CloudTarget  ×  BridgeSpec   +  ProviderSpec（现有注册表）
        ───────────     ──────────      ────────────────────────────────
        lighthouse      feishu          deepseek / openai / nvidia-nim / …
        azure           telegram        （向导读取 PROVIDERS，提示该
        （未来…）        （未来…）         provider 的 env_keys[0]）
```

架构已经暗示的清晰分离：
- **Provider = `runtime.env` 关注点。** 运行时从 `CODEWHALE_PROVIDER` 和 provider 自己的密钥变量解析 provider。桥接永远不需要知道运行时背后是哪个 provider —— 它只将 `model` 转发到 `/v1/threads`。所以"多 provider"只触及 `runtime.env` 生成。
- **Cloud = 它运行在哪里 + 秘密存储在哪里。**
- **Bridge = 聊天应用和 `127.0.0.1:7878` 之间的纯传输。**

## 命令 surface

`crates/cli/src/lib.rs` `Commands` 中的新变体：

```rust
/// 配置和配置远程 CodeWhale agent（云 + 聊天桥接）。
RemoteSetup(RemoteSetupArgs),
```

`RemoteSetupArgs`（clap）：

| 标志 | 含义 |
|---|---|
| `--cloud <azure\|lighthouse>` | 跳过云提示。 |
| `--bridge <telegram\|feishu>` | 跳过桥接提示。 |
| `--provider <slug>` | Provider slug；根据 `PROVIDERS` 验证。 |
| `--out <dir>` | 包输出目录（默认 `./codewhale-deploy/<cloud>-<bridge>`）。 |
| `--generate-only` | 发出包，不配置（默认）。 |
| `--apply` | 运行云 CLI 实际配置（自动配置路径）。 |
| `--yes` | 跳过最终确认门（CI/非交互式）。 |
| `--non-interactive` | 如果任何必需值缺失则失败，而不是提示。 |

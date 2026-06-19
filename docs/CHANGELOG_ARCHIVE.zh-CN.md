# Changelog 存档

CodeWhale 的旧版本（v0.8.39 及更早）。最新版本存在于 [CHANGELOG.md](../CHANGELOG.md)。

## [0.8.39] - 2026-05-17

### Fixed

- **Feishu/Lark 桥接启动顺序有保护。** 桥接现在保持 `ThreadStore` 在启动打开持久化线程状态之前初始化，并带有回归测试以防止将其移动到首次使用下方。
- **`/model` 选择器再次即时打开精选列表。** 回退了 v0.8.38 的实时目录重构：选择器不再在打开时进行阻塞网络调用，再次显示精选的 `auto` / `deepseek-v4-pro` / `deepseek-v4-flash` 行。`/models` 命令仍列出实时 provider 目录。
- **"审批本次会话"再次按命令家族分组。** 会话审批现在再次由有损耗的、arity 感知的指纹键控，因此批准 `cargo build` 也覆盖 `cargo build --release`。拒绝保持来自 #1617 的精确每调用指纹，因此拒绝一次调用不再过度阻止后续的、不同的工具调用。
- **Docker 首次运行状态目录可写。** 镜像现在预创建 `/home/deepseek/.deepseek` 并带有 `deepseek` 所有权，以便记录的命名卷启动可以在首次使用时创建运行时线程状态（#1684）。
- **运行时 API 系统提示覆盖在第一轮后存活。** 使用 `system_prompt` 覆盖创建的线程现在在该提示通过模式/上下文刷新之前保持不变，直到构建模型请求（#1688）。
- ** compaction 在工具繁重的历史中保留用户文本查询。** 当保留的尾部仅包含工具调用/结果时，自动 compaction 现在固定最新用户文本消息，避免下次请求时 OpenAI 兼容 Jinja 模板失败（#1704）。
- **Pager 跳转落在可见底部。** 在 pager 中按 `G` 或 End 不再超过渲染钳制，因此 `k`/Up 随后立即向上滚动，鼠标滚轮现在直接滚动 pager 覆盖（#1706，#1716）。
- **鼠标滚轮作为箭头滚动保留 composer 草稿。** 当 `composer_arrows_scroll` 启用时，Up/Down 现在即使 composer 中有文本也滚动对话记录，而不是用输入历史替换草稿（#1677）。
- **多行 composer 箭头在输入行之间移动。** 纯 Up/Down 现在在回退到输入历史之前在多行草稿内移动光标，而单行鼠标滚轮作为箭头滚动保持不变（#1721）。
- **第三方 `reasoning_content` 流不再破坏文本输出。** 在 `reasoning_content` 中流式传输答案文本的通用 OpenAI 兼容 provider 现在将其渲染为正常文本，除非选定的 provider 是支持推理内容语义的一个（#1673）。
- **macOS 系统主题检测识别亮色模式。** 当 `COLORFGBG` 缺失或不可用时，`theme = "system"` 现在回退到 macOS 外观检测，并将缺失的 `AppleInterfaceStyle` 键视为亮色模式（#1670）。
- **`rlm_open` 接受模式填充的空白源字段。** 空 `file_path`、`content` 和 `url` 字符串现在计为不存在，因此提供一个真实源的调用不再通过恰好一个源验证器失败（#1712）。
- **调整大小后立即保持对话记录分页可用。** 终端调整大小后，PageUp/PageDown 现在使用调整后的视口高度，而不是在下一次渲染之前回退到单行跳转（#1724）。
- **ACP 响应字符串化 JSON-RPC id。** `serve --acp` 现在即使客户端发送数字 id 也返回字符串 id，匹配 Zed 更严格的 ACP 客户端期望（#1696）。

### Thanks

感谢 **Matt Van Horn ([@mvanhorn](https://github.com/mvanhorn))** 提供了 #1699 中的 Docker 首次运行权限修复和从 #1702 收割的运行时系统提示回归测试。感谢 **Kristopher Clark ([@krisclarkdev](https://github.com/krisclarkdev))** 提供了 #1704 中的 compaction 用户查询保留修复。感谢 **Stephen Xu ([@wlon](https://github.com/wlon))** 提供了 #1706 中的 pager 跳转底部修复。感谢 **tdccccc ([@tdccccc](https://github.com/tdccccc))** 提供了 #1715 中的 composer 滚动修复和 #1716 中的 pager 鼠标滚轮支持。感谢 **Paulo Aboim Pinto ([@aboimpinto](https://github.com/aboimpinto))** 提供了从 #1719 收割的多行 composer 箭头导航测试。感谢 **LittleBlacky ([@LittleBlacky](https://github.com/LittleBlacky))** 提供了 #1680 中的 provider 门控 `reasoning_content` 流修复。感谢 **Eosin Ai ([@Aitensa](https://github.com/Aitensa))** 提供了 #1674 中的 macOS 系统外观回退。感谢 **Anaheim ([@AnaheimEX](https://github.com/AnaheimEX))** 提供了 #1712 中的 `rlm_open` 模式验证报告。感谢 **THatch26 ([@THatch26](https://github.com/THatch26))** 提供了 #1724 中的终端调整大小分页修复。感谢 **Alvin ([@alvin1](https://github.com/alvin1))** 提供了 #1696 中的 Zed ACP id 兼容性报告。

## [0.8.38] - 2026-05-15

### Changed

- **更新指导在网站上更清晰。** 首页和安装页面现在 surface `deepseek update`，同时为 Homebrew、npm 和 Cargo 安装保持包管理器更新路径可见。
- **README 设置文档再次是最新的。** 英文、简体中文和日文 README 现在使用当前 Docker 卷/工作区调用，记录更新路径，列出当前 provider/模型切换 surface，并将特定于发布的功能说明发送回 changelog。

### Fixed

- **OpenAI 兼容 provider 接收更严格的请求体。** Fireworks...

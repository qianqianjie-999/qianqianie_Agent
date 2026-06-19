# 无障碍访问

DeepSeek-TUI 在终端中运行，因此平台自己的无障碍堆栈（屏幕阅读器、放大镜、终端级主题）完成了大部分工作。TUI 提供了一小套开关，可以减少屏幕阅读器和低运动用户的视觉运动和密度。

## 快速参考

| 开关 | 默认 | 效果 |
| --- | --- | --- |
| `NO_ANIMATIONS=1` 环境变量 | 未设置 | 启动时，强制 `low_motion = true` 和 `fancy_animations = false`。覆盖 `settings.toml` 中保存的任何内容。 |
| `low_motion` 设置 | `false` | 使用更平静的流式节奏和更低的重绘 cadence，以便光标/状态移动不那么激进。页脚水条由 `fancy_animations` 单独控制。 |
| `fancy_animations` 设置 | `true` | 页脚喷水条和脉冲子智能体计数器。设置为 `false` 以保持实时轮次 chrome 静止。 |
| `status_indicator` 设置 | `whale` | 标题状态芯片。设置为 `dots` 以使用紧凑的点循环，或 `off` 以隐藏。 |
| `calm_mode` 设置 | `false` | 默认折叠工具输出详情并修剪状态消息。对每次重绘都会播报的屏幕阅读器有用。 |
| `show_thinking` 设置 | `true` | 设置为 `false` 以完全隐藏模型 `reasoning_content` 块。 |
| `show_tool_details` 设置 | `true` | 设置为 `false` 以将工具调用渲染为单行，而不是展开的载荷。 |

## 标准环境变量 surface

在您的 shell 配置文件中设置这些，以便它们应用于每个会话：

```bash
# 强制低运动 + 无花哨动画。
export NO_ANIMATIONS=1

# 可选：遵守更宽的终端颜色约定。
export NO_COLOR=1            # 被底层 ratatui 后端遵守
```

`NO_ANIMATIONS` 接受 `1`、`true`、`yes` 或 `on` 中的任何一个（不区分大小写）。任何其他值（包括 `0`、`false`、空或未设置）都会保留您保存的设置。

覆盖在启动时应用一次。更改会话中的环境变量没有效果——设置只在下次启动时重新读取。

## 通过 `/settings` 配置

相同的开关可从命令面板到达：

* `/settings set low_motion on`
* `/settings set fancy_animations off`
* `/settings set calm_mode on`
* `/settings set status_indicator off`

通过这种方式写入的设置在新安装时持久化到 `~/.codewhale/settings.toml`，旧版 `~/.deepseek/settings.toml` 和平台 config-dir 设置作为兼容回退保留。
`NO_ANIMATIONS` 环境变量在启动时仍然优先，因此取消设置环境变量是遵守您保存的选择的方式。

Tilix 和 Terminator 会话自动以低运动模式启动，因为那些基于 VTE 的终端在活动轮次期间报告了可见的重绘闪烁。如果您的终端版本渲染干净，您仍然可以在启动后覆盖保存的设置。

## 屏幕阅读器用户注意事项

* `low_motion` 将空闲重绘循环减慢到每帧约 120ms，以便光标不会不断重新定位。结合 `calm_mode`，重绘率保持足够低，VoiceOver / Orca 播报可以与模型输出线性跟踪，而不是在每个 tick 上重新读取整个屏幕。
* 对话记录是纯文本——没有图像或画布渲染——因此任何与平台无障碍服务集成的终端（例如 macOS Terminal.app、iTerm2、Ghostty、Windows Terminal）都会直接传递渲染的内容。
* 如果您发现某个 UI surface 在 `low_motion = true` 时仍然产生运动，请在 [`PRIOR: Screen-reader / accessibility flag`](https://github.com/Hmbown/CodeWhale/issues/450) 上提交一个问题，并附上截图或终端录制。

## 相关问题/历史

* [#450](https://github.com/Hmbown/CodeWhale/issues/450)——
  记录现有标志，添加 `NO_ANIMATIONS` 启动覆盖，并编写此页面。
* [#449](https://github.com/Hmbown/CodeWhale/issues/449)——
  页脚状态线现在使用活动主题的对比对，而不是定制的调色板。

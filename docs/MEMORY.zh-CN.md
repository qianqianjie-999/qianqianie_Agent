# 用户记忆

用户记忆功能为模型提供一个小型的持久笔记文件，每轮都会注入到系统提示中。这是放置应跨会话保留的偏好和约定的位置——"我更喜欢 pytest 而不是 unittest"、"这个代码库使用 4 空格缩进"、"提交前始终运行 `cargo fmt`"——无需在每次对话中重复它们。

记忆是**可选的**。默认禁用时，不加载任何内容，不拦截任何内容，`remember` 工具也不会暴露给模型。这为未请求此功能的用户保持零开销行为。

## 启用记忆

设置环境变量：

```bash
export DEEPSEEK_MEMORY=on
```

可接受的真值包括 `1`、`on`、`true`、`yes`、`y` 和 `enabled`。

…或在 `~/.codewhale/config.toml` 中添加：

```toml
[memory]
enabled = true
```

切换后重启 TUI。反向操作禁用。

记忆文件默认位于 `~/.codewhale/memory.md`；在 `config.toml` 中用 `memory_path` 或在环境中用 `DEEPSEEK_MEMORY_PATH` 覆盖。当两者都设置时，`DEEPSEEK_MEMORY_PATH` 优先于配置文件。现有的 `~/.deepseek/memory.md` 文件在不存在 `.codewhale` 记忆文件时仍作为旧版回退被支持。

## 快速示例

```text
# remember that this repo prefers cargo fmt before commits
/memory
/memory path
/memory edit
/memory help
```

- 在作曲家输入 `# remember that this repo prefers cargo fmt before commits` 以添加带时间戳的要点而不触发轮次。
- 运行 `/memory` 确认功能写入的位置和当前存储的内容。
- 当您想在编辑器中手动整理文件时运行 `/memory edit`。

## 注入什么

当记忆启用且文件存在时，每轮的系统提示携带一个额外的块：

```xml
<user_memory source="/Users/you/.codewhale/memory.md">
- (2026-05-03 22:14 UTC) prefer pytest over unittest
- (2026-05-03 22:31 UTC) this codebase uses 4-space indentation
…
</user_memory>
```

该块位于提示组装中的 volatile-content 边界之上，因此它保持在 DeepSeek 前缀缓存在轮次之间的缓存内。文件在每次提示构建调用时读取——通过 `/memory` 或外部编辑器的编辑在下一轮生效，无需重启。

大于 100 KiB 的文件被加载但截断，附加一个标记以便您可以看到切割位置。

## 三种添加记忆的方式

### 1. `# ` 作曲家前缀 (#492)

在作曲家中输入以 `#` 开头（但不是 `##` 或 `#!`）的单行：

```
# remember to use 4-space indentation in this repo
```

TUI 拦截输入并将带时间戳的要点追加到您的记忆文件。**不触发轮次**——您的输入被消耗，状态行确认它写入的路径，您可以继续输入您的真实问题。

多 `#` 前缀故意按正常轮次提交处理，这样您可以粘贴 Markdown 标题而不会感到惊讶。

### 2. `/memory` 斜杠命令 (#491)

检查、清除或获取有关编辑文件的提示：

| 子命令 | 效果 |
|---------------------|--------------------------------------------------------|
| `/memory` | 内联显示解析路径和当前内容 |
| `/memory show` | 无参数形式的别名 |
| `/memory path` | 仅打印解析路径 |
| `/memory clear` | 用空标记替换文件 |
| `/memory edit` | 打印 `${VISUAL:-${EDITOR:-vi}} <path>` shell 行 |
| `/memory help` | 显示命令特定帮助和当前路径 |

`/memory edit` 形式故意只是打印命令而不是在进程内生成编辑器——这保持了斜杠命令处理程序的简单性和一致性，无论您使用什么编辑器。

您也可以从常规帮助界面发现此功能：

- `/help memory` 显示斜杠命令摘要和使用行。
- `/memory help` 打印记忆特定子命令以及解析路径。

### 3. `remember` 工具（自动更新，#489）

当记忆启用时，模型获得此形状的 `remember` 工具：

```json
{
  "name": "remember",
  "description": "Append a durable note to the user memory file...",
  "input_schema": {
    "type": "object",
    "properties": {
      "note": { "type": "string", ... }
    },
    "required": ["note"]
  }
}
```

当模型注意到值得跨会话保留的持久偏好、约定或事实时使用此工具。工具自动批准，因为写入作用域是用户自己的记忆文件——将它们置于标准写入审批流程之后会使自动记忆捕获的目的落空。

如果模型将 `remember` 用于瞬态任务状态（"我目前正在编辑 foo.rs"），结果是无害的但浪费上下文。工具的描述明确告诉模型**不要**那样做——仅限持久的单句笔记。

## 文件格式

记忆是带时间戳的纯 Markdown 要点：

```markdown
- (2026-05-03 22:14 UTC) prefer pytest over unittest
- (2026-05-03 22:31 UTC) this codebase uses 4-space indentation
- (2026-05-04 09:02 UTC) all PRs need 2 reviewers before merge
```

您可以在任何编辑器中手动编辑文件——加载器不关心时间戳格式；它只是将整个文件作为记忆块读取。时间戳是约定，以便您在整理文件时可以看出每个笔记添加的时间。

## 层级和导入

记忆有意设计为**用户范围**而不是仓库范围。它与项目指令源并列——而不是在其中——例如 `AGENTS.md`、`.codewhale/instructions.md`、旧版 `.deepseek/instructions.md` 和 `instructions = [...]`。

- 使用**记忆**用于应跨仓库和会话跟随您的持久个人偏好。
- 使用**项目指令**用于应随代码库携带的仓库特定约定。

当前记忆加载器逐字读取一个解析的文件路径。`@path` 导入/包含**目前不支持**；如果您需要更大的可重用指令包，请将其放在项目指令文件或 skill 中。

## 不放在记忆中的内容

记忆用于**持久的**信号。不应放在那里的内容：

- **密钥** — 无 API keys、tokens、passwords。文件是磁盘上的纯文本并逐字注入系统提示。
- **瞬态任务状态** — "我目前正在编辑解析器" 每个会话都会改变；它不属于跨会话记忆。
- **对话片段** — 引用式笔记属于笔记工具（`note`），而不是记忆。
- **长指令** — 任何超过几句话的内容应放在 `AGENTS.md`（项目级）或 [skill](../crates/tui/src/skills/mod.rs)（可重用指令包）中。

## 隐私和范围

记忆文件完全位于您机器上的 `~/.codewhale/` 中。它永远不会上传到任何云服务——TUI 只会

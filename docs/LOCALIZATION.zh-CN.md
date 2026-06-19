# 本地化矩阵

状态日期：2026-04-29

本文档仅跟踪 UI 本地化。它不会更改模型输出语言、provider 行为或 DeepSeek 负载支持。媒体附件保留本地路径文本引用，除非另行添加原生媒体负载支持。

## 源码审计

v0.7.6 一致性检查使用实时 GitHub 源码和 `/opt/homebrew/bin/gh`。

| 项目 | 引用 | 证据 | 结果 |
|---|---:|---|---|
| Codex CLI | `openai/codex@df966996a75333add031fca47b72655e9ee504fd` | `gh repo view openai/codex`；递归树扫描 `locale`、`i18n`、`l10n`、`translation`、`messages`；README 语言扫描 | 在审计树中未找到已签入的 CLI UI 本地化注册表。将 Codex CLI 一致性视为英语优先终端 UI 行为，而非已发货 locale 标签的来源。 |
| opencode | `anomalyco/opencode@00bb9836a60f1dcdd0ce5078b05d12f749fdde66` | `packages/console/app/src/lib/language.ts`、`packages/app/src/context/language.tsx`、`packages/web/src/i18n/locales.ts`、`packages/app/src/i18n/parity.test.ts` | opencode 随应用/文档 locale 基础设施一起发布，包含语言检测、locale 标签、文档 locale 别名、阿拉伯语 RTL 方向和针对性键的一致性测试。 |

## v0.7.6 已发货核心包

这些 locale 通过 `settings.toml` 中的 `locale` 和通过 `LANG` / `LC_ALL` 自动检测得到支持。

| Locale | 显示 | 脚本 | 方向 | 回退 | 优先级层 | v0.7.6 范围 | 备注 |
|---|---|---|---|---|---|---|---|
| `en` | English | Latin | LTR | `en` | Baseline | 源字符串保持规范。 | 英语始终可用。 |
| `ja` | Japanese | Jpan | LTR | `en` | v0.7.6 必须有 | 核心 TUI chrome | 涵盖 composer 占位符/历史搜索、帮助 chrome 和 `/config` chrome。 |
| `zh-Hans` | Chinese Simplified | Hans | LTR | `en` | v0.7.6 必须有 | 核心 TUI chrome | `zh`、`zh-CN` 和 `zh-Hans` 解析到这里。繁体中文未发货。 |
| `pt-BR` | Portuguese (Brazil) | Latin | LTR | `en` | v0.7.6 必须有 | 核心 TUI chrome | `pt` 和 `pt-PT` 当前回退到巴西葡萄牙语；欧洲葡萄牙语未单独发货。 |
| `es-419` | Spanish (Latin America) | Latin | LTR | `en` | v0.7.6 必须有 | 核心 TUI chrome | `es` 和区域变体解析到这里。 |
| `vi` | Vietnamese | Latin | LTR | `en` | v0.7.6 必须有 | 核心 TUI chrome | 完全翻译的 UI chrome，已通过自动化宽度测试。 |

选择：

```toml
locale = "auto"     # 默认；检查 LC_ALL、LC_MESSAGES，然后是 LANG
locale = "ja"
locale = "zh-Hans"
locale = "pt-BR"
locale = "es-419"
locale = "vi"
```

回退：

- 缺失或不支持的配置 locale 回退到英语。
- `auto` 在未检测到支持的環境 locale 时回退到英语。
- 解析的 locale 包含在系统提示中作为 V4 推理和回复的回退自然语言。最新用户消息优先，包括 `reasoning_content`，因此中文轮次即使解析的 locale 是英语也应保持中文。

## 计划的全球南方 QA 矩阵

除非后续更改添加了完整的消息覆盖和 QA 证据，否则这些在 v0.7.6 中不会被声明为已发货翻译。

| Locale | 显示 | 脚本 | 方向 | 优先级层 | 覆盖状态 | 回退 | QA 状态 | 布局风险 |
|---|---|---|---|---|---|---|---|---|
| `ar` | Arabic | Arab | RTL | 后续 | 计划中 | `en` | 仅自动化渲染器样本；发货前需要本地审查 | RTL 排序、标点混合、按键混合 |
| `hi` | Hindi | Deva | LTR | 后续 | 计划中 | `en` | 仅自动化渲染器样本；发货前首选本地或流利审查 | 组合标记、光标宽度、截断 |
| `bn` | Bengali | Beng | LTR | 后续 | 计划中 | `en` | 仅矩阵；发货前需要本地审查 | 组合标记、换行 |
| `id` | Indonesian | Latin | LTR | 后续 | 计划中 | `en` | 仅矩阵；需要自动化窄宽快照和审查者通过 | 比英语更长的标签 |
| `sw` | Swahili | Latin | LTR | 后续 | 计划中 | `en` | 仅矩阵；发货前需要本地或流利审查 | 翻译质量、更长的命令描述 |
| `ha` | Hausa | Latin | LTR | 后续 | 计划中 | `en` | 仅矩阵；发货前需要本地或流利审查 | 变音符号和术语 |
| `yo` | Yoruba | Latin | LTR | 后续 | 计划中 | `en` | 仅矩阵；发货前需要本地或流利审查 | 声调标记和术语 |
| `fil` | Filipino/Tagalog | Latin | LTR | 后续 | 计划中 | `en` | 仅矩阵；发货前需要源字符串 | 术语一致性 |
| `fr` | French | Latin | LTR | 后续 | 计划中 | `en` | 仅矩阵；审查者通过 required | 非洲 locale 术语不同 |

## 消息覆盖

第一个注册表通过涵盖高可见度终端 chrome 的稳定消息 ID：

- composer 占位符
- composer 历史搜索标题、占位符、提示和无匹配状态
- `/config` 标题、过滤占位符、无匹配状态、过滤计数和页脚提示
- 帮助覆盖标题、过滤占位符、无匹配状态、部分标签和页脚提示

v0.7.6 中尚未翻译：

- 模型/系统提示和人格
- provider 或工具模式
- 完整斜杠命令描述和每个状态/toast/错误路径
- 除此配置说明之外的 README/文档内容

## 翻译者备注

除非后续词汇表明确更改这些技术术语，否则保持稳定：`Plan`、`Agent`、`YOLO`、`/config`、`/mcp`、`@path`、`/attach`、`DeepSeek`、`MCP`、`CLI`、`TUI` 和按键和弦如 `Enter`、`Esc`、`Tab`、`PgUp` 和 `PgDn`。

## QA 检查表

在将计划 locale 提升为已发货之前：

1. 在 `crates/tui/src/localization.rs` 中添加完整的消息覆盖。
2. 添加 locale 解析测试和缺失键测试。
3. 至少为 composer、help 和 `/config` 添加窄宽渲染覆盖。
4. 验证 CJK 宽度、RTL 标点、组合标记和截断。
5. 记录本地/流利审查状态，或将 locale 标记为仅自动化 QA。

# CodeWhale 用户指南

本指南面向你使用 CodeWhale 的第一个小时。它解释了主要工作流程、重要的安全控制，
以及当你需要完整参考时下一步去哪里。

CodeWhale 有更深入的安装、配置、provider、模式、快捷键、工具和运维参考文档。
把本页作为引导式演练，然后在需要每个选项时跟随"下一步"链接。

## 1. 欢迎使用 CodeWhale

CodeWhale 是一个终端编程智能体。你从工作区运行它，给它一个任务，它可以使用
结构化工具来检查文件、运行命令、编辑代码，并以证据回报结果。

与普通聊天模型的重要区别是 CodeWhale 围绕一个运行框架构建：

- 它保持活动工作区和会话可见。
- 它将每个轮次通过明确的模式和审批规则路由。
- 它在转录中显示工具调用，而不是隐藏工作。
- 它可以保留会话、分叉对话，并稍后继续。
- 它可以运行子智能体进行专注的后台工作。

你可以用 CodeWhale 回答小问题：

```text
Explain the authentication flow in this repository.
```

你也可以用它来完成多步骤工作：

```text
Find the failing validation path, propose a fix, and wait for my approval
before editing files.
```

对于新仓库，开始时保守一些。让 CodeWhale 先探索和计划，再要求它修改文件。
这给你一个可审查的路径，更容易及早发现错误的假设。

下一步：[ARCHITECTURE.md](ARCHITECTURE.md) 解释内部运行框架和运行时模型。

## 2. 首次启动

用适合你机器的路径安装 CodeWhale。每条支持的安装路径都提供 `codewhale`
调度程序和 `codewhale-tui` 运行时。

```bash
# npm
npm install -g codewhale

# Cargo
cargo install codewhale-cli --locked
cargo install codewhale-tui --locked

# Homebrew，仅用于旧版安装
# tap/formula 仍使用旧的 deepseek-tui 名称。在 formula 重命名之前，
# 新安装优先使用 npm、Cargo、Docker 或直接下载。
brew tap Hmbown/deepseek-tui
brew install deepseek-tui
```

当你需要隔离运行时时，也可以使用 Docker：

```bash
docker volume create codewhale-home
docker run --rm -it \
  -e DEEPSEEK_API_KEY="$DEEPSEEK_API_KEY" \
  -v codewhale-home:/home/codewhale/.codewhale \
  -v "$PWD:/workspace" \
  -w /workspace \
  ghcr.io/hmbown/codewhale:latest
```

从你希望它工作的仓库或目录启动 CodeWhale：

```bash
codewhale
```

首次启动时，CodeWhale 需要活动 provider 的 API key。DeepSeek 是默认 provider。
最直接的设置路径是：

```bash
codewhale auth set --provider deepseek
```

你也可以通过环境提供 key：

```bash
export DEEPSEEK_API_KEY="your-key"
codewhale
```

新的 CodeWhale 配置存储在 `~/.codewhale/config.toml`。旧的
`~/.deepseek/config.toml` 文件仍被支持，用于从旧名称迁移的用户。

设置完成后，运行诊断检查：

```bash
codewhale doctor
```

当你需要机器可读的报告时，使用 JSON 形式：

```bash
codewhale doctor --json
```

如果 doctor 命令报告被拒绝的 key 来自环境，请在再次测试保存的配置之前
移除或替换该环境变量。

下一步：[INSTALL.md](INSTALL.md) 涵盖特定平台的安装路径，
[CONFIGURATION.md](CONFIGURATION.md) 涵盖配置解析，
[PROVIDERS.md](PROVIDERS.md) 涵盖 provider ID 和凭证。

## 3. 你的第一个任务

在真实工作区中从一个只读任务开始：

```text
Map the repository structure and tell me where the CLI entrypoint lives.
```

然后请求一个专注的计划：

```text
I want to add a small validation for empty config values. Inspect the relevant
code and propose the smallest safe change before editing anything.
```

当你准备好编辑时，要具体说明验收标准：

```text
Implement the validation you proposed. Keep the change scoped to config
parsing, add or update the narrowest test, and run the relevant check.
```

好的第一个提示包含四个细节：

- 你想要的结果。
- 你关心的文件、功能或行为。
- 什么是超出范围的。
- 什么验证应该算作完成。

例如：

```text
Fix the broken provider error message in the config loader. Do not change the
provider registry. Add a regression test and run only the config crate tests.
```

如果你不确定 bug 在哪里，就说：

```text
Investigate why `codewhale doctor` reports the wrong provider. Do not edit
files yet. Return the likely cause, evidence, and a proposed patch plan.
```

在不熟悉的代码上，CodeWhale 效果最好，当调查和实现分步骤进行时。
对于小型、已充分理解的更改，单个实现请求就够了。

下一步：[MODES.md](MODES.md) 解释何时使用 Plan、Agent 和 YOLO。

## 4. 理解界面

交互式 TUI 有几个稳定的区域：

- 标题栏：当前会话、活动模型、模式和高层次状态。
- 转录区：对话、工具调用、命令输出摘要和模型响应。
- 撰写器：你输入提示词、斜杠命令和文件提及的地方。
- 侧边栏：工作状态、任务、智能体或相关会话信息的上下文面板。
- 状态和页脚区域：实时活动、排队的后续事项和简短命令提示。

页脚状态行是可配置的。运行 `/statusline` 选择哪些页脚标签可见，
或在 `config.toml` 中设置 `[tui].status_items` 来控制选择和顺序。
当前支持的键包括 `mode`、`model`、`cost`、`balance`（仅 DeepSeek / DeepSeekCN）、
`status`、`agents`、`reasoning_replay`、`prefix_stability`、`cache`、
`context_percent`、`git_branch`、`last_tool_elapsed`（占位符）、
`rate_limit`（占位符）和 `tokens`。省略 `status_items` 保持内置默认顺序；
将其设置为 `[]` 以隐藏可配置标签。

转录是审计跟踪。当 CodeWhale 读取文件、运行命令或编辑代码时，
动作会出现在那里。如果命令失败，使用可见的失败输出作为你下一条指令的一部分，
而不是重新开始。

撰写器接受正常提示和斜杠命令。输入 `/` 以发现可用命令。
当你希望模型专注 于特定文件或目录而不是广泛搜索时，使用文件提及。

侧边栏在轮次跨越多个步骤时很有用。它可以保持目标、智能体状态和上下文信息可见，
而转录继续增长。

键盘快捷键因上下文、终端和平台而异。本指南避免复制完整快捷键目录，
以免与 TUI 不同步。

下一步：[KEYBINDINGS.md](KEYBINDINGS.md) 是完整的快捷键参考。

## 5. 模式

CodeWhale 有三个可见的 TUI 模式：

| 模式 | 用于 | 默认姿态 |
| --- | --- | --- |
| Plan | 更改前的探索、设计和审查 | 只读调查 |
| Agent | 正常的多步骤编码工作 | 带审批门的工具使用 |
| YOLO | 你想要自动执行的受信任仓库 | 自动批准和信任 |

用模式选择器从 TUI 切换模式：

```text
/mode
```

或直接切换：

```text
/mode plan
/mode agent
/mode yolo
```

Plan 模式是在不熟悉仓库中开始的最安全地方。它用于检查和决策，而非文件编辑。
对于非平凡的工作，Plan 模式的确认提示可以显示一个接地气的 PlanArtifact：
目标、上下文、使用的来源、关键文件、约束、方法、验证计划、风险和交接笔记。
当智能体使用丰富的 artifact 形状时，空的部分是可见的，
所以你可以要求修订而不是接受一个未详细说明的计划。

Agent 模式是大多数贡献工作的默认模式。它让 CodeWhale 读取、运行检查、
并在保持风险操作在审批门后的情况下编辑文件。

YOLO 模式用于你有意希望模型无需停下来等待批准就能行动的受信任工作区。
不要在你不信任的仓库中使用它。

模式与模型路由是分开的。`Tab` 在撰写器空闲时循环可见模式，
而 `/model auto` 控制轮次的模型和思考级别选择。

你也可以通过编辑 `/config` 中的审批模式来更改审批行为。
只有当你理解它如何改变工具执行时才使用此功能。

下一步：[MODES.md](MODES.md) 有完整的模式、审批和信任模式参考。

## 6. 斜杠命令

斜杠命令是在撰写器中输入的。当你想要直接更改 CodeWhale 状态而不是用自然语言
询问模型时，它们很有用。

初次用户的常用命令：

| 命令 | 用途 |
| --- | --- |
| `/mode` | 打开模式选择器或用 `/mode agent` 切换 |
| `/model` | 选择模型或使用 `/model auto` |
| `/models` | 从活动端点获取或列出模型 |
| `/provider` | 选择活动 API provider |
| `/config` | 编辑运行时和 provider 设置 |
| `/statusline` | 选择哪些页脚状态标签可见 |
| `/settings` | 检查持久化 UI 偏好 |
| `/compact` | 总结长上下文以恢复 token 预算 |
| `/review` | 请求结构化审查工作流程 |
| `/memory` | 检查或管理已启用的记忆 |
| `/mcp` | 配置或检查 MCP 服务器集成 |

当你想要切换默认 DeepSeek 路由时使用 `/provider`。
Provider ID、环境变量、模型默认值和能力注释保存在 provider 注册表文档中。

当你想要 CodeWhale 每轮选择模型和思考级别时使用 `/model auto`。
当你需要可重复的比较或严格成本配置时使用固定模型。

当会话变长且模型开始携带过多历史时使用 `/compact`。
压缩用原始转录细节换取简洁的工作摘要。

本指南有意不列出每个命令。命令 surface 比入职流程变化更频繁，
且 TUI 命令面板是你在会话内部时的权威来源。

下一步：[CONFIGURATION.md](CONFIGURATION.md) 涵盖运行时设置，
[MCP.md](MCP.md) 涵盖 Model Context Protocol 集成。

## 7. 使用工具

CodeWhale 工具是结构化动作。模型不仅可以生成散文，
还可以调用工具来检查和更改工作区。

工具支持的工作示例包括：

- 在解释之前读取文件。
- 在提议重构之前搜索调用点。
- 运行专注的测试命令。
- 应用小补丁。
- 打开子智能体进行并行调查。

工具使用受模式、审批和沙箱策略管辖。确切行为取决于当前模式和配置，
但基本规则很简单：从 Plan 开始进行只读探索，使用 Agent 进行正常更改，
保留 YOLO 用于受信任的自动化。

工作区边界很重要。CodeWhale 应该在你启动它的目录或你配置的工作区中工作。
当任务应该保持在仓库内时，要明确：

```text
Only inspect and edit files under this repository. Do not touch parent
directories or global config.
```

当命令需要网络、在工作区外写入或执行危险的 shell 操作时，
期待审批提示，除非你配置了更宽松的行为。

好的工具指令是具体的：

```text
Run the narrowest test that covers this parser change. If it fails, report the
failure and stop before broadening the test scope.
```

在专注修复期间避免请求广泛的清理。较小的工具范围使转录更容易审查，
最终 diff 更容易合并。

下一步：[TOOL_SURFACE.md](TOOL_SURFACE.md) 列出工具 surface，
[ SANDBOX.md](SANDBOX.md) 解释沙箱行为。

## 8. 子智能体和并行工作

子智能体是后台子智能体。父会话给子智能体一个专注的任务，
接收一个智能体 id，并可以在子智能体运行时继续工作。

主要编排工具是：

- `agent`：用一个任务和角色启动一个专注的子智能体。
  子智能体在后台运行，返回一个紧凑的收据加上转录句柄。

你通常不需要直接调用这些工具。用自然语言请求并行工作：

```text
Open one read-only explorer for the config crate and another for the TUI
provider picker. Have both return file references and risks before we plan the
fix.
```

有用的角色包括：

| 角色 | 适用于 |
| --- | --- |
| `general` | 多步骤任务；未指定角色时的默认 |
| `explore` | 只读代码映射 |
| `plan` | 设计和迁移规划 |
| `review` | 对现有更改的 bug 专注审查 |
| `implementer` | 一个严格指定的编辑 |
| `verifier` | 运行检查并报告通过/失败证据 |

子智能体在可以干净地分离工作时最有用。不要将它们用于微小的编辑，
也不要要求多个智能体同时写入相同的文件。

下一步：[SUBAGENTS.md](SUBAGENTS.md) 涵盖角色、生命周期、并发和输出契约。

## 9. 技能

技能是可复用的指令包。技能通常是一个 `SKILL.md` 文件，
教 CodeWhale 如何执行重复的工作流程、使用工具家族或遵循项目约定。

当任务有可重复的过程时使用技能：

- 审查特定类型的 PR。
- 处理文档或电子表格格式。
- 遵循团队发布清单。
- 使用项目特定的记忆或 wiki 工作流程。

在 TUI 内部，`/skill` 在技能可用时激活它，`/skills` 列出已安装的技能。
命令面板也可以将技能条目与正常斜杠命令一起显示。

好的技能是狭窄的。它们应该告诉模型要遵循什么工作流程、
收集什么证据以及避免什么。它们不应该隐藏凭证或替换正常的仓库文档。

如果仓库有自己的说明，将其视为活动工作的一部分。
在编辑之前阅读本地指导，并将任何贡献保持在仓库的约定范围内。

下一步：参见 [SKILL_INVOCATION_DESIGN.md](SKILL_INVOCATION_DESIGN.md) 了解
技能激活行为，[CLAUDE_PLUGIN_COMPAT.md](CLAUDE_PLUGIN_COMPAT.md) 了解
Claude Code 技能/插件兼容性，[CONFIGURATION.md](CONFIGURATION.md) 了解
配置路径和项目权威。

## 10. 获取帮助

从 doctor 输出开始：

```bash
codewhale doctor
```

在提交详细 issue 时使用 JSON：

```bash
codewhale doctor --json
```

对于认证问题，检查哪个来源优先：保存的配置、keyring、环境和显式启动标志。
过时的 `DEEPSEEK_API_KEY` 环境变量可以覆盖你期望使用的配置。

对于 provider 问题，确认活动 provider 和模型：

```text
/provider
/model
```

对于冗长或令人困惑的会话，使用 `/compact` 减少上下文压力，
或在相同工作区开始一个新会话并总结你需要的内容。

报告 issue 时，请包括：

- CodeWhale 版本。
- 安装方式。
- 操作系统和终端。
- Provider 和模型。
- 确切的命令或提示。
- 相关的 doctor 输出。
- 问题是否在新的工作区中发生。

不要将 API key、私有源代码或秘密粘贴到公开 issue 中。

下一步：[OPERATIONS_RUNBOOK.md](OPERATIONS_RUNBOOK.md) 有运维分类和恢复步骤。

## 常见问题

### CodeWhale 只用于 DeepSeek 吗？

DeepSeek 是默认的一级路由，但 CodeWhale 也支持其他托管和本地 OpenAI 兼容 provider。
使用 `/provider` 或 `codewhale --provider <id>` 来选择 provider。
在配置非默认路由时保持 provider 注册表打开。

### 我应该首先使用哪种模式？

在不熟悉的代码上使用 Plan，在正常实现上使用 Agent，
只在自动执行可接受的受信任仓库上使用 YOLO。

### 为什么 CodeWhale 在运行命令前要询问？

审批是安全模型的一部分。Shell 命令、付费工具、写入和预期工作区外的操作
可能有副作用。审批提示让你在仍然让模型做有用工作的同时保持控制。

### 我如何在 macOS 上运行 Python 文件？

在包含该文件的文件夹中打开终端，运行：

```bash
python3 your_file.py
```

如果 macOS 说 `python3` 缺失，从 [python.org](https://www.python.org/downloads/macos/)
安装 Python 或用 Homebrew：

```bash
brew install python
```

在 CodeWhale 内部，让智能体检查文件并用 `python3 your_file.py` 运行它。
如果脚本需要包，先在虚拟环境中安装它们：

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 your_file.py
```

### 我的配置存储在哪里？

新的 CodeWhale 配置使用 `~/.codewhale/config.toml`。
为保持兼容性，仍支持旧的 `~/.deepseek/config.toml`。
当工作区配置存在时，项目覆盖也可能影响行为。

### 如何保持成本可预测？

使用 `/model auto` 进行路由，在需要严格配置时选择固定模型，
并压缩长会话。对于较大的任务，让 CodeWhale 在实现前先计划，
这样就不会在错误的路径上浪费 token。

### 如何继续以前的工作？

CodeWhale 保存会话。使用会话选择器或 README 和模式指南中记录的
resume/continue CLI 路径。对于危险实验，在改变方向前先分叉会话。

`/sessions` 选择器从当前工作区开始范围，这样恢复保持在
你打开的项目上。在选择器中按 `a` 显示来自每个工作区的会话，
或在恢复特定 id 之前运行 `codewhale sessions` 列出所有保存的会话
及最后更新时间戳。

### 当模型困惑时我应该做什么？

停下来重新陈述目标、约束和当前证据。如果转录很长，
使用 `/compact` 或用简短的交接开始一个新会话。
如果问题是操作性的，运行 `codewhale doctor` 并检查报告的配置和 provider 状态。

### 我应该把项目规则放在提示还是文件中？

对持久化的项目规则使用仓库文件，对轮次特定的意图使用提示。
如果工作流程在项目间重复，考虑将其变成一个技能。

### CodeWhale 可以编辑当前仓库外的文件吗？

这取决于工作区边界、沙箱设置、信任模式和审批策略。
对于贡献工作，将指令保持在当前仓库范围内，除非你故意需要其他东西。

### 阅读本指南后我应该去哪里？

阅读你要更改内容的专注参考。对大多数用户来说，
下一页是安装、配置、provider、模式、快捷键、工具和子智能体。

下一步：[INSTALL.md](INSTALL.md)、[CONFIGURATION.md](CONFIGURATION.md)、
[PROVIDERS.md](PROVIDERS.md)、[MODES.md](MODES.md) 和
[TOOL_SURFACE.md](TOOL_SURFACE.md)。

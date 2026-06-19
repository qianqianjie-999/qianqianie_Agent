---
name: skill-creator
description: 创建或改进 codewhale 技能。当用户想要新技能、更新现有技能，或需要关于技能何时应该是技能而非 MCP、钩子、工具或插件脚手架的指导时使用。
metadata:
  short-description: 创建 DeepSeek 技能
---

# 技能创建者

使用此技能来创建小的、有用的 codewhale 技能，与本仓库实际发布的运行时匹配。

## 什么是技能

技能是一个带有 `SKILL.md` 文件的本地文件夹。DeepSeek 在发现期间读取技能名称和描述，然后仅当用户或任务匹配该技能时才加载正文。

发现路径，按优先级顺序：

- `<workspace>/.agents/skills`
- `<workspace>/skills`
- `<workspace>/.opencode/skills`
- `<workspace>/.claude/skills`
- `<workspace>/.cursor/skills`
- `~/.agents/skills`
- `~/.claude/skills`
- `~/.deepseek/skills`

使用技能进行模型指令、工作流和轻量级约定。对于外部 API 或持久工具使用 MCP。对于自动本地事件使用钩子。仅将插件文件夹用作打包/脚手架，直到存在真正的插件加载器。

## 最小形状

```text
my-skill/
`-- SKILL.md
```

```markdown
---
name: my-skill
description: 当 DeepSeek 应该遵循这个特定工作流时使用。
---

# 我的技能

代理的指令。
```

前台事项解析是故意简单的。保持 `name` 和 `description` 为简单的单行值。使用小写连字符命名。

## 编写规则

- 使 `description` 面向行动且触发特定。这是 DeepSeek 在加载正文之前看到的主要信号。
- 保持正文可操作。包括要做什么、要避免什么以及如何验证结果。
- 不包括通用编程建议、营销文案或冗长的背景材料。
- 将冗长的细节移到 `references/`，并准确说明何时打开它们。
- 仅当社区技能脚本值得维护时，才添加 `scripts/`。
- 仅当工作流需要模板、fixtures、示例或重用的文件时，才添加 `assets/`。
- 不要假设脚本是安全的。社区技能脚本需要用户意图和信任审查。

## 创建工作流

1. 用一句话定义技能边界。
2. 决定技能是否是正确的 surface：
   - 指令性工作流：技能
   - 外部服务/API：MCP 服务器加可选技能
   - 重复的 shell 帮助器：本地工具或脚本加可选技能
   - 打包多个部分：插件脚手架加技能/MCP 激活说明
3. 创建 `<skill-name>/SKILL.md`。
4. 用 `name` 和 `description` 编写前台事项。
5. 写简洁的正文，包括：
   - 触发器和范围
   - 必需的输入或假设
   - 分步工作流
   - 验证检查
   - 安全说明
6. 仅当真正减少复杂性时才添加配套文件。
7. 通过 `/skills` 加载技能或通过运行相关技能发现测试（如果编辑此仓库）来验证。

## 更新现有技能

- 保留用户的本地意图。除非用户要求重写，否则不要完全替换工作技能。
- 当技能触发不足或过度触发时，收紧描述。
- 删除过时的工具名称、不可用的依赖项以及不适用于 codewhale 的其他代理的复制指令。
- 保持示例简短并与本运行时的命令和工具直接相关。

## 验证检查表

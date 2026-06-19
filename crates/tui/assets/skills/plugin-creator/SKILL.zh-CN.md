---
name: plugin-creator
description: 搭建 codewhale 本地插件目录和激活说明。当用户要求为 codewhale 创建、打包或草绘插件时使用。
---

# 插件创建者

当用户想要 DeepSeek 插件脚手架或插件风格扩展的计划时，使用此技能。

DeepSeek 插件当前是文档化的打包约定，不是自动加载的运行时。要明确这一点。插件仅当从技能、钩子、MCP 服务器或未来的插件加载器引用时才变为活动状态。

## 工作流

1. 选择位置：
   - 全局用户插件：`~/.deepseek/plugins/<plugin-name>/`
   - 工作区插件：`<workspace>/plugins/<plugin-name>/`
2. 将名称规范化为小写连字符。
3. 用前台事项创建 `PLUGIN.md`：

```markdown
---
name: my-plugin
description: 此插件打包或启用什么。
status: draft
---

# 我的插件

它做什么、如何启用它，以及它期望的任何脚本或 MCP 服务器。
```

4. 仅当有用时才添加配套文件夹：
   - `skills/` 用于模型指令
   - `scripts/` 用于由技能或钩子调用的帮助器
   - `mcp/` 用于 MCP 服务器包或配置说明
   - `assets/` 用于模板、示例或 fixtures
5. 在 `PLUGIN.md` 中包含激活部分，明确说明用户今天应该如何打开它。
6. 通过列出创建的文件并检查 `PLUGIN.md` 有 `name` 和 `description` 前台事项来验证。

不要声称将文件夹放入 `plugins/` 本身会改变运行时行为。如果用户要求实时插件系统，请单独提出加载器设计，并保持脚手架诚实。

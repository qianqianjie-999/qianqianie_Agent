# Claude 插件兼容性

当 Claude Code skill 文件夹是纯 `SKILL.md` 目录时，CodeWhale 将它们视为指令包。它不运行 Claude Code 插件运行时。

## 支持

- 由正常 skill 注册表发现的工作区或全局 `.claude/skills/<name>/SKILL.md` 目录。
- GitHub 或 tarball 安装，包含一个选定的 skill 目录如 `skills/<name>/SKILL.md`、`.agents/skills/<name>/SKILL.md`、`.claude/skills/<name>/SKILL.md`，或以 `skills/<name>/SKILL.md` 结尾的嵌套包布局。
- 选定 skill 目录内的配套文件，如 `references/`、`examples/` 或仅在 skill 明确加载和信任后使用的脚本。

## 不作为插件运行时支持

Claude Code 插件功能保持在 v0.8.60 兼容性边界之外：

- `.claude-plugin/plugin.json` 元数据和激活语义。
- 自定义斜杠命令包。
- 插件构建步骤、编译的 TypeScript agent、仪表板服务器、共享插件状态或令牌门控服务进程。
- 需要特定 Claude 运行时行为的前台字段，如 `model: inherit`。

如果 Claude Code 插件仓库包含多个 skills，一次安装或迁移一个 `skills/<name>` 目录。`/skill install` 会拒绝带有清晰消息的多 skill 插件存档，因此它永远不会静默选择一个 skill 并丢弃插件运行时行为。

对于更丰富的集成，将插件的可执行 surface 包装为 MCP、hooks 或命名外部命令的 CodeWhale skill。

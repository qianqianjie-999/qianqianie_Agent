---
name: skill-installer
description: 从 GitHub 或本地技能文件夹安装、更新、信任或检查 DeepSeek 技能。当用户要求可用技能或想要安装社区技能时使用。
---

# 技能安装器

当用户想要查找、安装、更新、信任或删除 DeepSeek 技能时使用此技能。

## 命令

- 列出已安装的技能：`/skills`
- 激活技能：`/skill <name>`
- 搭建新技能：`/skill new`
- 从 GitHub 安装：`/skill install github:<owner>/<repo>`
- 更新已安装的技能：`/skill update`
- 删除技能：`/skill uninstall <name>`
- 信任技能以使用脚本/工具：`/skill trust <name>`

## 工作流

1. 识别来源：
   - 带 `SKILL.md` 的现有本地文件夹
   - GitHub 仓库或注册表条目
   - 用户请求新的技能脚手架
2. 优先使用 DeepSeek 原生的 `/skill` 命令而不是临时复制。
3. 对于 GitHub/社区技能，在推荐信任之前检查 `SKILL.md`。将脚本和配套文件视为未信任，直到审查。
4. 安装后，如果技能没有立即出现在可用技能列表中，请告诉用户重启会话。
5. 如果技能与工作区技能冲突，说明工作区技能目录优先于全局 `~/.deepseek/skills`。

除非用户明确要求且技能已审查或信任，否则不要执行社区技能脚本。

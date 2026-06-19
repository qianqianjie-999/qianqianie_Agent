# 重品牌：DeepSeek TUI → CodeWhale

从 **v0.8.41** 开始，此项目以新名称发货：`codewhale`。

本文档解释了什么改变了，什么没改变，以及如何迁移。DeepSeek provider 集成什么都没变——只有本地 CLI / TUI 品牌。

## TL;DR

```bash
# 1. 卸载旧的 wrapper 或二进制文件。
npm uninstall -g deepseek-tui      # 或者：
cargo uninstall deepseek-tui-cli 2>/dev/null || true
cargo uninstall deepseek-tui 2>/dev/null || true
                                    # 旧版 Homebrew 安装可能使用：
                                    # brew upgrade deepseek-tui

# 2. 以新名称安装。
npm install -g codewhale            # 或者：
cargo install codewhale-cli --locked
cargo install codewhale-tui --locked
                                    # 旧版 Homebrew 安装可能仍使用
                                    # brew install deepseek-tui，直到 tap
                                    # formula 重命名。

# 3. 使用新命令运行。
codewhale doctor
codewhale
```

您现有的 `~/.deepseek/config.toml`、`~/.deepseek/sessions/`、`~/.deepseek/skills/`、`~/.deepseek/tasks/` 和 `~/.deepseek/mcp.json` 不会被删除。新 CodeWhale 安装优先使用 `~/.codewhale/`，而旧版 `~/.deepseek/` 状态在您迁移时仍然是可读的回退。现有 `DEEPSEEK_*` 环境变量继续工作。

## 什么被重命名了

| Surface | 之前 | 之后 |
|---|---|---|
| CLI 调度器二进制文件 | `deepseek` | `codewhale` |
| TUI 运行时二进制文件 | `deepseek-tui` | `codewhale-tui` |
| npm wrapper 包 | `deepseek-tui` | `codewhale` |
| Crates.io crates | `deepseek-tui-cli` / `deepseek-tui` / `deepseek-*` | `codewhale-cli` / `codewhale-tui` / `codewhale-*` |
| 发布资产 | `deepseek-<platform>` / `deepseek-tui-<platform>` | `codewhale-<platform>` / `codewhale-tui-<platform>` |
| 校验清单 | `deepseek-artifacts-sha256.txt` | `codewhale-artifacts-sha256.txt` |

## 本地状态发生了什么变化

新安装将产品自有状态写入 `~/.codewhale/` 下。现有的 `~/.deepseek/` 配置、会话、skills、任务、MCP 配置、内存和笔记在您迁移时保持可读作为旧版回退。CodeWhale 永远不会自动删除旧目录。

## 什么没有改变

任何针对 DeepSeek provider API 的内容都保持原样：

- **环境变量**：`DEEPSEEK_API_KEY`、`DEEPSEEK_BASE_URL`、`DEEPSEEK_MODEL`、`DEEPSEEK_PROVIDER`、`DEEPSEEK_PROFILE`、`DEEPSEEK_YOLO`、`DEEPSEEK_LOG_LEVEL`，以及现有的 `DEEPSEEK_TUI_*` 运行时旋钮（`DEEPSEEK_TUI_BIN`、`DEEPSEEK_TUI_RELEASE_BASE_URL` 等）。它们为向后兼容性保留；重命名它们会破坏地球上的每个 shell rc。
- **模型 ID**：`deepseek-v4-pro`、`deepseek-v4-flash` 和旧版别名 `deepseek-chat` 和 `deepseek-reasoner`。
- **主机**：`api.deepseek.com`（全球）和 `api.deepseeki.com`（中国回退）。
- **GitHub 仓库 URL**：https://github.com/Hmbown/CodeWhale。旧的 `Hmbown/DeepSeek-TUI` URL 在过渡期间重定向到那里。
- **Homebrew tap 和 formula**（`Hmbown/homebrew-deepseek-tui`）：对现有安装仍使用旧版 formula 名称。在 tap 重命名之前将其视为仅兼容；新安装文档优先使用 `codewhale` npm、Cargo、Docker 或直接下载。
- **Docker 镜像**：`ghcr.io/hmbown/codewhale`。

## 弃用垫片（v0.9.0 中移除）

为了在重命名期间保持现有 shell 别名、脚本和 CI 工作，v0.8.41 及更高版本的 v0.8.x 发布版附带了**弃用垫片**：

- 一个 `deepseek` 二进制文件，打印一行警告到 stderr 并将 argv 转发到 `codewhale`。
- 一个 `deepseek-tui` 二进制文件，对 `codewhale-tui` 执行相同操作。
- 旧版 `deepseek-tui` npm 包已弃用，不再接收新发布。请改为安装 `codewhale` npm 包。

这些二进制垫片在 **v0.9.0** 中移除。DeepSeek provider 支持、模型 ID、`DEEPSEEK_*` 环境变量和旧版 `~/.deepseek/` 状态回退保持支持。

## 实际上迁移

### npm

```bash
npm uninstall -g deepseek-tui
npm install -g codewhale
```

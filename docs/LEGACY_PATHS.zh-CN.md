# 旧版 `.deepseek/` 兼容性路径——审计和迁移状态 (#3068)

CodeWhale 从 DeepSeek-TUI 重命名。为了避免破坏现有安装，运行时从新的 `~/.codewhale/` 位置读取状态，但**回退**到旧的 `~/.deepseek/` 位置，并且始终**写入** `~/.codewhale/`。本文档审计每个旧版引用并记录 keep / deprecate / remove 决策，以便迁移可审计。

## 规范解析器（用于新代码）

状态目录解析在 `crates/config/src/lib.rs` 中合并：

| 符号 | 行 | 用途 |
|---|---|---|
| `CODEWHALE_APP_DIR = ".codewhale"` | 3428 | 规范 app 目录 |
| `LEGACY_APP_DIR = ".deepseek"` | 3431 | 旧版 app 目录（仅回退）|
| `codewhale_home()` | 3437 | `~/.codewhale` |
| `legacy_deepseek_home()` | 3451 | `~/.deepseek`（旧版）|
| `resolve_state_dir(subdir)` | 3469 | **读取**路径：`~/.codewhale/<subdir>`，仅当旧版目录存在时才回退到 `~/.deepseek/<subdir>` |
| `ensure_state_dir(subdir)` | 3484 | **写入**路径：始终在 `~/.codewhale/<subdir>` 下创建 |

迁移契约：带回退的读取，写入到新目录。这为仍有 `~/.deepseek/` 的用户保留 v0.8.44 迁移，同时将所有新写入指向 `~/.codewhale/`。

## 每路径决策

**以下所有旧版引用的决策：keep-as-fallback。** 删除 `.deepseek` 回退会使原地升级且从未重新运行 onboarding 的用户陷入困境。仅在首次运行积极迁移 `~/.deepseek/` → `~/.codewhale/` 的发布和弃用窗口后重新审视。

| 引用 | 通过 `resolve_state_dir` 路由？ | 决策 |
|---|---|---|
| `config::resolve_state_dir` / `ensure_state_dir` | n/a（解析器本身）| keep——规范 |
| `crates/tui/src/skills/mod.rs`（`~/.deepseek/skills`）| no——硬编码 | keep-as-fallback；在后续重构中通过解析器路由 |
| `crates/tui/src/prompts.rs`（`LEGACY_HANDOFF_RELATIVE_PATH = ".deepseek/handoff.md"`）| no——显式旧版 const | keep——显式旧版 handoff 回退 |
| `crates/tui/src/workspace_trust.rs` | no——硬编码 | keep-as-fallback；后续 |
| `crates/tui/src/session_manager.rs` | no——硬编码 | keep-as-fallback；后续 |
| `crates/tui/src/skill_state.rs` | no——硬编码 | keep-as-fallback；后续 |
| `crates/tui/src/tools/skill.rs` | no——硬编码 | keep-as-fallback；后续 |
| `crates/tui/src/snapshot/mod.rs` | no——硬编码 | keep-as-fallback；后续 |
| `crates/tui/src/workspace_discovery.rs` | no——硬编码 | keep-as-fallback；后续 |

## 后续（单独的、非文档更改——超出 #3068 范围）

问题中提到的可选合并——将上述硬编码站点通过 `resolve_state_dir`/`ensure_state_dir` 路由，而不是手动连接 `.deepseek`/`.codewhale`——是一个应该作为自己的 PR 和测试一起落地的 small refactor，断言每个迁移站点的 read-fallback + write-to-new。它有意保留在此审计之外，以便文档可以安全地单独落地。

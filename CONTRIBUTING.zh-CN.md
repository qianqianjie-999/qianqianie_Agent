# 为 codewhale 做贡献

感谢您对 codewhale 贡献的兴趣！本文档提供贡献的指南和说明。

## 入门

### 先决条件

- Rust 1.88 或更高版本（edition 2024）
- Cargo 包管理器
- Git

### 设置开发环境

1. Fork 并克隆仓库：
   ```bash
   git clone https://github.com/YOUR_USERNAME/CodeWhale.git
   cd CodeWhale
   ```

2. 构建项目：
   ```bash
   cargo build
   ```

3. 运行测试：
   ```bash
   cargo test --workspace --all-features
   ```

4. 用开发设置运行：
   ```bash
   cargo run --bin codewhale
   ```

## 开发工作流

### 代码风格

- 提交前运行 `cargo fmt` 以确保一致的格式
- 运行 `cargo clippy` 并处理所有警告
- 遵循 Rust 命名约定（函数/变量用 snake_case，类型用 CamelCase）
- 为公共 API 添加文档注释

### 测试

- 为新功能编写测试
- 确保所有现有测试通过：`cargo test --workspace --all-features`
- 将单元测试放在它们覆盖的代码旁边（标准 Rust `#[cfg(test)]` 模块），并在所属 crate 的 `tests/` 目录下添加集成测试（例如 `crates/tui/tests/` 或 `crates/state/tests/`）。仓库根目录的 `tests/` 目录未使用

### 提交消息

使用清晰的、描述性的提交消息，遵循 conventional commits：

- `feat:` 新功能
- `fix:` Bug 修复
- `docs:` 文档更改
- `refactor:` 代码重构
- `test:` 添加或更新测试
- `chore:` 维护任务

示例：`feat: add doctor subcommand for system diagnostics`

当提交收割自社区 PR 的代码时（见下面的"您的贡献如何落地"），在提交正文中包含 `Harvested from PR #N by @author` 行。auto-close 工作流监视此模式并在 credited 后关闭引用的 PR，以便贡献者获得其工作已发布 的清晰信号。

## 您的贡献如何落地

我们遵循"落地有用的，credited 贡献者"的刻意模式，这偶尔会让新的贡献者惊讶。两条路径：

### 路径 1 — 直接合并

如果您的 PR 范围明确、通过 CI、不触及信任边界 surface（auth / sandbox / publishing / branding）、且不与 main 冲突，维护者直接合并它。这是最常见的小 bug 修复和良好测试的功能添加的结果。

### 路径 2 — 收获

如果您的 PR 很大、混合范围、与 main 冲突、或需要维护者应用比往返贡献者更快的抛光，维护者可能将有用的提交或 hunk **收获**到 `main` 上的新提交，而不是直接合并 PR。这**不是拒绝** —— 这意味着您的代码已落地。

当发生这种情况时：

- 收获的提交的message包括 `Harvested from PR #N by @your-handle`。这是合约：该行是您的 credited，也是您的贡献已发布的信号。
- 如果维护者复制或改编您的代码，收获的提交也保留归属尽可能保留原始作者身份：要么在 cherry-pick 上保留提交作者，要么添加...

# CodeWhale 发布运行手册

此运行手册是发布 Rust crates、GitHub 发布资产和 `codewhale` npm wrapper 的真实来源。

当前打包说明：
- `codewhale-tui` 是今天发货给用户的实时运行时 crate。
- `codewhale-app-server` 是一个支持库 crate。发货的入口点是 `codewhale app-server`；不要添加或发布独立的 app-server 二进制文件。

## 规范发布目标

- 面向最终用户的 crates：
  - `codewhale-tui`
  - `codewhale-cli`
- 从此工作区发布的支持 crates：
  - `codewhale-secrets`
  - `codewhale-config`
  - `codewhale-protocol`
  - `codewhale-state`
  - `codewhale-agent`
  - `codewhale-execpolicy`
  - `codewhale-hooks`
  - `codewhale-mcp`
  - `codewhale-tools`
  - `codewhale-core`
  - `codewhale-app-server`
  - `codewhale-whaleflow`

## 版本协调

- Rust crates 从 [Cargo.toml](../Cargo.toml) 继承共享工作区版本。
- 内部路径依赖版本应匹配共享工作区版本；一旦工作区版本移动，过时的旧 pin 就是发布阻塞程序。
- npm wrapper 版本位于 [npm/codewhale/package.json](../npm/codewhale/package.json)。
- `codewhaleBinaryVersion` 控制 npm wrapper 下载的 GitHub 发布二进制文件。
- 允许仅打包的 npm 发布：
  - 提升 npm 包版本
  - 保持 `codewhaleBinaryVersion` 固定在先前发布的 Rust 二进制文件
  - 在 `npm publish` 之前重新运行 `npm pack` 冒烟检查

## 预检

在 cut 标签之前从仓库根目录运行这些：

```bash
./scripts/release/check-versions.sh   # workspace、npm、lockfile 之间的版本漂移
cargo fmt --all -- --check
cargo check --workspace --all-targets --locked
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo publish --dry-run --locked --allow-dirty -p codewhale-tui
./scripts/release/publish-crates.sh dry-run
```

`check-versions.sh` 也在每次 push/PR 时在 CI 中运行（`.github/workflows/ci.yml` 中的 `versions` 作业），因此 `Cargo.toml`、每个 crate 清单、`npm/codewhale/package.json` 和 `Cargo.lock` 之间的漂移在发布时之前就被捕获，而不是在发布时。

源码控制的 CNB 管道镜像了 `fix/*`、`rebrand/*`、`work/v*` 和 `main` 的重型 Linux 版本/fmt/check/clippy/test/npm-smoke gates。GitHub Actions 保持便宜的 drift/fmt 状态加上 macOS 和 Windows 覆盖，而 CNB 承担 Linux 工作。

`publish-crates.sh dry-run` 对没有未发布工作区依赖的 crates 执行完整 `cargo publish --dry-run`，对依赖的工作区 crates 执行打包预检。这避免了 crates.io 尚不包含新工作区版本的假阴性，同时仍在发布前验证包内容。

对于 npm wrapper 验证，构建两个发货的二进制文件并运行跨平台冒烟工具。这会打包 npm wrapper，将其安装到干净的临时项目中，通过 HTTP 提供本地发布资产，并检查调度器到 TUI 路径（`codewhale doctor --help`）和直接 TUI 入口点（`codewhale-tui --help`）。

```bash
cargo build --release --locked -p codewhale-cli -p codewhale-tui
node scripts/release/npm-wrapper-smoke.js
```

设置 `DEEPSEEK_TUI_KEEP_SMOKE_DIR=1` 以保留临时 pack/install 目录以供检查。

要在本地也执行 `npm run release:check`，请在启动服务器之前使用完整的资产矩阵夹具重新生成本地资产目录：

```bash
DEEPSEEK_TUI_PREPARE_ALL_ASSETS=1 node scripts/release/prepare-local-release-assets.js
cd npm/codewhale
DEEPSEEK_TUI_VERSION=X.Y.Z DEEPSEEK_TUI_RELEASE_BASE_URL=http://127.0.0.1:8123/ npm run release:check
```

将 `DEEPSEEK_TUI_VERSION` 设置为您为该本地运行验证的 npm 包版本。

CNB 工作流运行 Linux tarball 安装 + 委托入口点冒烟测试；GitHub Actions 保持 macOS 和 Windows 冒烟覆盖。

发布后，证明发布在两个注册表中可见：

```bash
```

## 发布后验证

验证发布在两个注册表中都可见：

```bash
cargo search codewhale-tui --limit 1
cargo search codewhale-cli --limit 1
npm view @anthropic-ai/codewhale version   # 如果发布了 npm 包
```

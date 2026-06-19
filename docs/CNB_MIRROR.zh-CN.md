# CNB Cool 镜像

`cnb.cool/codewhale.net/codewhale` 是此 GitHub 仓库的单向镜像，适用于 GitHub 速度慢或被屏蔽的网络用户（主要在中国大陆）。镜像接收每次对 `main` 的推送、每个用于第一方发布工作的 `fix/*`、`rebrand/*` 和 `work/v*` 分支、每个 `v*` 发布标签，以及 Lighthouse/飞书设置使用的腾讯发布候选分支。

## 工作原理

镜像由 [`Sync to CNB`](../.github/workflows/sync-cnb.yml) GitHub Actions 工作流维护：

- **触发：** 对 `main` 的 `push`、任何 `v*` 标签的 `push`、匹配 `work/v*` 的发布工作分支、匹配 `fix/*` 和 `rebrand/*` 的第一方修复和重品牌分支、匹配 `work/v*-feishu-*` 或 `work/v*-lighthouse*` 的腾讯设置分支，或 `workflow_dispatch` 用于手动恢复。
- **Auth：** HTTPS 基本 auth，用户 `cnb`，仓库 secret `CNB_GIT_TOKEN` 作为密码。
- **范围：** 仅推送触发该运行的 ref。标签推送精确推送那个标签。分支推送镜像 `main`、第一方 `fix/*`/`rebrand/*` 分支，或显式匹配的发布/腾讯设置分支。其他功能分支和 dependabot ref 有意*不*镜像。
- **并发：** 运行通过 `cnb-sync` 并发组序列化，因此 `auto-tag.yml` 的背靠背 `main` 推送和标签推送不会相互竞争。
- **重试：** 每个推送在工作流放弃之前最多重试三次，线性退避（5s、10s）。

CNB 管道配置也在 GitHub 上的 [`.cnb.yml`](../.cnb.yml) 中进行源码控制。这是故意的：sync 工作流强制将 GitHub ref 镜像到 CNB，因此仅在 CNB 端创建的管道文件将被覆盖。通过 GitHub PR 提交 `.cnb.yml` 更改，并让单向镜像将它们带到 CNB。

## CNB 标签发布

当 CNB 收到 `v*` 标签时，根 `.cnb.yml` 标签管道从源码构建 Linux x64 发布资产并发布带有以下内容的 CNB 发布：

- `codewhale-linux-x64`
- `codewhale-tui-linux-x64`
- `codewhale-artifacts-sha256.txt`

这为可以访问 CNB 但不能访问 GitHub 的用户提供了一条 CNB 本地的发布路径。GitHub 仍然是规范的 macOS/Windows 发布矩阵；CNB 标签管道是中国友好的 Linux x64 回退。

## CNB Linux CI 和发布预检

第一方 `fix/*` 和 `rebrand/*` 分支被镜像到 CNB，因此重型 Linux Rust gates 在腾讯托管的运行器上运行，而不是 GitHub Actions：

- `./scripts/release/check-versions.sh`
- `cargo fmt --all -- --check`
- `cargo check --workspace --all-targets --locked`
- `cargo clippy --workspace --all-targets --all-features --locked -- -D warnings`
- `cargo test --workspace --all-features --locked`
- `cargo build --release --locked -p codewhale-cli -p codewhale-tui`
- `node scripts/release/npm-wrapper-smoke.js`

匹配 `work/v*` 的发布分支也运行飞书桥接检查和 `./scripts/release/publish-crates.sh dry-run`。GitHub Actions 保持便宜的 drift/fmt 状态加上 CNB 无法替代的 macOS 和 Windows 作业。

## 发布后验证镜像

在 `release.yml` 为 `vX.Y.Z` 标签完成后，CNB 镜像应该同时在新提交的 `main` 上和新标签上：

```bash
# 快速检查：新标签在 CNB 上存在吗？
git ls-remote https://cnb.cool/codewhale.net/codewhale.git \
    refs/tags/vX.Y.Z

# 快速检查：CNB 的 main 是否与 origin/main 在同一提交上？
gh_main=$(git ls-remote https://github.com/Hmbown/CodeWhale.git refs/heads/main | awk '{print $1}')
cnb_main=$(git ls-remote https://cnb.cool/codewhale.net/codewhale.git refs/heads/main | awk '{print $1}')
test "$gh_main" = "$cnb_main" && echo "in sync" || echo "DIVERGED: gh=$gh_main cnb=$cnb_main"
```

或直接检查工作流运行：

```bash
gh run list --workflow=sync-cnb.yml --repo Hmbown/CodeWhale --limit 5
```

如果最新运行的发布标签是 `success`，则镜像已捕获它。如果是 `failure`，请按照下面的手动回退操作。

## 手动回退

如果工作流因任何原因失败（CNB 速率限制、令牌过期、GitHub 中断等），维护者可以从他们的本地检出手动推送到 CNB。这有效，因为 CNB 令牌是一个个人 PAT——工作流使用的相同令牌存在于维护者的密码管理器中。

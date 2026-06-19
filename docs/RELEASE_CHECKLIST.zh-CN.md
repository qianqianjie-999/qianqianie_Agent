# 发布检查清单

v0.8.21/v0.8.22 CHANGELOG 差距证明我们需要的前置标签检查清单。按照从发布分支上的干净 worktree（`work/vX.Y.Z-...`）的顺序逐步执行。将任何未勾选的框视为发布阻塞程序。

有关底层工具（预检脚本、npm smoke、publish-crates）的更深层上下文，请参见 [`RELEASE_RUNBOOK.md`](RELEASE_RUNBOOK.md)。
对于 v0.9.0，在标记之前还要完成专用的 [`V0_9_0_RELEASE_ACCEPTANCE.md`](V0_9_0_RELEASE_ACCEPTANCE.md) 矩阵；它涵盖了 provider 路由、WhaleFlow 功能 gate、GUI/运行时 smoke、远程工作台决策和通用检查清单未列举的信用卫生。

## 1. CHANGELOG 条目存在

- [ ] `CHANGELOG.md` 顶部有 `## [X.Y.Z] - YYYY-MM-DD` 标题
- [ ] 条目 credits 每个外部贡献者、收割的 PR 作者、链接的 issue 报告者、复现/日志提供者、审查者和验证助手，其工作实质性塑造了这个版本。使用以下命令获取提交列表：
      ```
      git log vPREV..HEAD --no-merges --format="%h %an <%ae> %s" \
        | grep -v '<your-email@…>'
      ```
      对于每个贡献者，链接他们的显示名称和（如果已知）`@github-handle`。然后检查链接的 issues 和收割的 PR，以便不会因为报告者/助手没有创作提交而丢失。
- [ ] 条目使用 Keep a Changelog 标题——`Added`、`Changed`、`Fixed`、`Security`、`Removed`、`Deprecated`。仅在有用户必须解决的实质性问题时才添加 `Known issues`。
- [ ] 条目提及所有引用的 issue/PR 编号为 `#NNNN`，以便 GitHub 上的自动链接器可以获取它们。
- [ ] 运行 `scripts/sync-changelog.sh` 重新生成 `crates/tui/CHANGELOG.md`（嵌入二进制文件以供 `/change` 使用的最近发布切片）。不要手动编辑该文件，也不要将完整的根 changelog 复制到其中——较旧的条目存在于 `docs/CHANGELOG_ARCHIVE.md`。

## 2. 版本 pin 同步

- [ ] 运行 `./scripts/release/prepare-release.sh X.Y.Z`——它提升工作区版本、每个 crate 依赖 pin、`npm/codewhale/package.json`（`version` + `codewhaleBinaryVersion`）、README install-tag 示例，刷新 `Cargo.lock`，重新生成 `crates/tui/CHANGELOG.md` 和 `web/lib/facts.generated.ts`，最后运行 `check-versions.sh`。**在运行它之前**写 CHANGELOG 条目。
- [ ] `npm/deepseek-tui/package.json` 保持私有/仅兼容性，**不**提升或发布。
- [ ] `./scripts/release/check-versions.sh` 报告
      `Version state OK: workspace=X.Y.Z, npm=X.Y.Z, lockfile in sync.`
- [ ] `./scripts/release/check-ohos-deps.sh` 报告 OpenHarmony 目标图未拉取不支持的 `nix` 0.28/0.29、`portable-pty`、`starlark`、`arboard` 或 `keyring` crates。

## 3. 预检 gates

按顺序从仓库根目录运行：

- [ ] `cargo fmt --all -- --check`
- [ ] `cargo check --workspace --all-targets --locked`
- [ ] `cargo clippy --workspace --all-targets --all-features --locked -- -D warnings`
- [ ] `cargo test --workspace --all-features --locked`
      （在声明为 flakes 之前，使用 `cargo test -p PKG --bin BIN -- TEST_NAME` 隔离重新运行任何单一失败。
      改变进程范围状态的测试——`HOME`、`cwd`、`RUST_LOG`——可能在并行中竞争。在 `Known issues` 中记录确认的 flakes。）
- [ ] `./scripts/release/publish-crates.sh dry-run`

## 4. npm wrapper smoke

- [ ] `cargo build --release --locked -p codewhale-cli -p codewhale-tui`
- [ ] `node scripts/release/npm-wrapper-smoke.js`
      （如果事后需要检查临时安装，请设置 `DEEPSEEK_TUI_KEEP_SMOKE_DIR=1`。）

## 5. 分支和 PR

- [ ] 分支已推送：`git push -u origin work/vX.Y.Z-...`
- [ ] PR 已打开：`gh pr create --base main --title "chore(release): prepare vX.Y.Z"`
- [ ] PR 正文包括：
  - 发布主题的一段摘要
  - 自上次发布以来的新提交的打孔列表
  - 任何 **Security** 项目的明确标注，以便审阅者看到它们
  - 贡献者感谢列表
  - CHANGELOG 中的 `Known issues` 块（如果有）
- [ ] PR 标题是**中性的**——不要在标题中放置 CVE 风格的语言或特定攻击细节。将这些保存到标签推送后的 GitHub 发布说明中。

## 5b. 分支卫生（合并后）

发布/集成合并落地后，使发布提示的位置显而易见并安全地清理陈旧分支。在 scratch/renovate 分支上留下工作 checkout（即使 `HEAD` 已经与标签匹配）会产生发布焦虑：贡献者无法判断他们的工作是否已合并。

- [ ] 首先运行 dry-run 报告（只读，不删除任何内容）：

      ```sh
```

## 6. 标签和发布

- [ ] 确认所有 CI 检查都通过
- [ ] 从发布分支创建标签：`git tag vX.Y.Z`
- [ ] 推送标签：`git push origin vX.Y.Z`
- [ ] 等待 `release.yml` 工作流完成
- [ ] 验证 GitHub 发布已创建并包含所有资产
- [ ] 验证 crates.io 发布可见
- [ ] 如果适用，验证 npm 包可见

## 7. 发布后清理

- [ ] 合并 PR
- [ ] 删除发布分支（如果不再需要）
- [ ] 更新相关问题
- [ ] 通知相关方

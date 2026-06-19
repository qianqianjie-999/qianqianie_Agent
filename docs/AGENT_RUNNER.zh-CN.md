# Agent Runner 协议

headless agent（DigitalOcean droplet 上的 DeepSeek V4，或任何 codewhale exec 调用者）如何拾取、实现、验证和交付里程 issue——完全自主。

## 前置要求

- `gh` CLI 使用细粒度 PAT 认证，范围为 `Hmbown/CodeWhale`（Contents RW、Issues RW、PRs RW、Metadata R）
- `$PATH` 上有 `codewhale` 二进制文件（v0.8.57+）
- `DEEPSEEK_API_KEY`（或等效的 provider 密钥）在 agent 用户 shell 中导出
- 每个 issue 一个 `git worktree`（从不直接提交到 `main`）

---

## 循环

### 1. 拾取

```bash
gh issue list \
  --repo Hmbown/CodeWhale \
  --milestone v0.8.58 \
  --label agent-ready \
  --state open \
  --json number,title,url
```

选择一个 issue。优先选择 `release-blocker` → `bug` → `enhancement` 顺序。不要拾取已标记为 `agent-in-progress` 的 issue。

### 2. 声明

```bash
gh issue edit <N> --add-label agent-in-progress --remove-label agent-ready
```

这可以防止其他 agent 拾取同一个 issue。

### 3. 隔离

```bash
cd /opt/whalebro/codewhale
git fetch origin
git worktree add ../worktrees/issue-<N> -b agent/<N>-<slug> origin/main
cd ../worktrees/issue-<N>
```

每个 issue 有自己的分支和工作树。分支名称约定是 `agent/<issue-number>-<short-slug>`。

### 4. 执行

```bash
gh issue view <N> --json body -q .body | \
  codewhale exec --auto --output-format stream-json "$(cat)"
```

agent 读取 issue body 并实现修复。为每个 issue 使用一个 tmux 会话，以便运行在 SSH 断开连接后继续：

```bash
tmux new-session -d -s "issue-<N>" \
  "gh issue view <N> --json body -q .body | \
   codewhale exec --auto --output-format stream-json \"\$(cat)\" 2>&1 | tee /tmp/issue-<N>.log"
```

要恢复中断的运行（`--continue` 拾取此工作区最近的会话；`--resume latest` 仅存在于交互式 TUI 中）：

```bash
codewhale exec --auto --output-format stream-json --continue "..."
```

### 5. 验证

从 issue 的 **Verification** 部分运行确切的命令。如果通过，继续。如果失败，用错误输出作为上下文循环回步骤 4，或标记为 `needs-human`。

### 6. 交付

```bash
gh pr create \
  --repo Hmbown/CodeWhale \
  --base main \
  --title "<descriptive title>" \
  --body "Closes #<N>" \
  --label v0.8.58
```

所有交付通过 PR——从不直接推送到 `main`。合并前需要人工审查。

### 7. 阻塞时

```bash
gh issue edit <N> --add-label needs-human --remove-label agent-in-progress
gh issue comment <N> --body "Blocked: <reason>.  Human decision needed."
```

常见阻塞：缺少凭证、范围模糊、测试环境不可用、网络中断。

---

## 标签语义

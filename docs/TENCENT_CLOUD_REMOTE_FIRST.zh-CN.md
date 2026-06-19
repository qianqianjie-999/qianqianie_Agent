# 腾讯云远程优先快速入门

这是为想要始终在线 agent 工作区、电话控制 surface 以及在中国大陆表现良好的技术栈的 codewhale 用户提供的腾讯原生教学路径。

它补充了本地安装路径。如果您只想在笔记本电脑上使用 `codewhale`，请从 README 快速入门开始。如果您想要"作为远程工作台的 CodeWhale，可以从手机控制"，请从这里开始。

## 默认技术栈

```text
GitHub main/tags
  -> CNB 镜像：cnb.cool/codewhale.net/codewhale
  -> 可选 CNB 构建/部署管道
  -> 腾讯 Lighthouse 香港
       /opt/whalebro/codewhale
       /opt/whalebro/worktrees
       codewhale-runtime.service 在 127.0.0.1:7878
       codewhale-feishu-bridge.service 或 codewhale-telegram-bridge.service
  -> 飞书/ Lark 或 Telegram 手机 DM

EdgeOne 是可选的：
  公共 HTTPS 域名 -> EdgeOne -> Lighthouse 上的 Caddy/Nginx
```

## 每个部分做什么

- **CNB** 是腾讯端的源码和自动化通道。当 GitHub 慢时，现有的 `cnb.cool` 镜像对克隆和标记安装有用。可选的 CNB 部署模板存在于 `deploy/tencent-lighthouse/cnb/`。
- **Lighthouse** 是私有的始终在线主机。它拥有 `/opt/whalebro`、systemd、Rust/Node 安装和 `codewhale serve --http` 运行时。
- **Telegram** 是最简单的手机 MVP。桥接使用长轮询，因此第一次设置不需要公共 webhook URL。
- **飞书/ Lark** 是腾讯原生企业手机 UI。桥接使用长连接模式，因此第一次设置不需要公共 webhook URL。
- **EdgeOne** 仅在您有意暴露 Web surface（如文档、状态页面或未来的 webhook 端点）时才是公共边缘。不要将运行时 API 放在 EdgeOne 后面。

## 第一课：让远程 Agent 运行

1. 购买或重用香港的腾讯 Lighthouse 实例。
2. 默认情况下从 CNB 克隆（当分支或标签存在时）：

   ```bash
   export CODEWHALE_REPO_URL=https://cnb.cool/codewhale.net/codewhale.git
   git ls-remote "$CODEWHALE_REPO_URL" refs/heads/main
   ```

   匹配 `work/v*-feishu-*` 或 `work/v*-lighthouse*` 的腾讯设置分支由 GitHub CNB 同步工作流镜像。仅当 CNB 工作流或凭证不健康时才使用 GitHub URL。

3. 在服务器上引导 `/opt/whalebro`：

   ```bash
   export CODEWHALE_BRANCH=main
   git clone --branch "$CODEWHALE_BRANCH" "$CODEWHALE_REPO_URL" /tmp/codewhale
   cd /tmp/codewhale
   sudo CODEWHALE_REPO_URL="$CODEWHALE_REPO_URL" \
     CODEWHALE_REPO_BRANCH="$CODEWHALE_BRANCH" \
     bash scripts/tencent-lighthouse/bootstrap-ubuntu.sh
   ```

4. 为 `codewhale` 用户安装 Rust，构建两个二进制文件，并使用 `docs/TENCENT_LIGHTHOUSE_HK.md` 安装 systemd 单元。
5. 配置 Telegram bot（`CODEWHALE_BRIDGE=telegram` 和 `/etc/codewhale/telegram-bridge.env`）或飞书/ Lark 自建应用（`CODEWHALE_BRIDGE=feishu` 和 `/etc/codewhale/feishu-bridge.env`），运行验证器，然后运行 VPS doctor。
6. 从手机 DM，验证 `/status`、无害提示、`/interrupt`、`/threads`、`/resume`、审批允许/拒绝、服务重启和重启持久性。

## 第二课：让 CNB 成为部署按钮

手动 Lighthouse 路径工作后，将 `deploy/tencent-lighthouse/cnb/` 中的非活动示例复制到 CNB 仓库：

- `cnb.yml.example` -> `.cnb.yml`
- `tag_deploy.yml.example` -> `.cnb/tag_deploy.yml`

预期的部署按钮应该：

1. 运行桥接验证/测试和轻量级发布版本检查。
2. 使用存储为 CNB secret 的部署密钥 SSH 到 Lighthouse。
3. 更新 `/opt/whalebro/codewhale`。
4. 重新构建/安装两个二进制文件。
5. 重新安装/重启 systemd 服务。
6. 运行 `scripts/tencent-lighthouse/doctor.sh`。

在部署密钥、目标主机、计费/配额和回滚策略明确之前，不要在 `main` 上启用此功能。

## 第三课：仅为公共 HTTPS 添加 EdgeOne

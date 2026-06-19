# 腾讯 Lighthouse 香港手机设置

此运行手册在腾讯云 Lighthouse 香港实例上设置作为始终在线的 codewhale 主机，可以从手机上的飞书/ Lark 或 Telegram 控制。

如果您将其作为腾讯原生默认路径进行教学，请从 [docs/TENCENT_CLOUD_REMOTE_FIRST.md](TENCENT_CLOUD_REMOTE_FIRST.md) 开始。本文件是 Lighthouse 主机本身的实施运行手册。

## 目标架构

```text
CNB 镜像或 GitHub 分支
  -> /opt/whalebro/codewhale

手机聊天应用
  -> 飞书/ Lark 长连接 bot，或 Telegram 长轮询 bot
  -> codewhale-feishu-bridge.service 或 codewhale-telegram-bridge.service
  -> http://127.0.0.1:7878 codewhale serve --http
  -> /opt/whalebro
       -> codewhale/

可选公共边缘：
EdgeOne -> Lighthouse 上的 Caddy/Nginx 公共站点
```

运行时 API 必须保持在 `127.0.0.1`。桥接是唯一面向手机的 control surface。EdgeOne 是可选的，应该只 front 一个有意的公共 HTTP 服务，而不是运行时 API。

## 远程 Whalebro 工作区

使用 `/opt/whalebro` 作为 VPS 工作区根目录。第一类检出是 `/opt/whalebro/codewhale`。

首先创建这些路径：

- `/opt/whalebro/codewhale`
- `/opt/whalebro/worktrees`

Linux 足以完成 Rust、Node 和服务工作。仅限 Mac 的发布工作（如 iOS 模拟器运行、`.app`/DMG 检查、notarization 和 Apple 签名）仍属于 Mac。

## Lighthouse 实例

旅行推荐套餐：

- 区域：香港（中国）
- 镜像： plain Ubuntu 24.04 LTS 或最新 Ubuntu LTS
- 大小：第一个月购买 HK 2 vCPU / 4 GB / 70 GB 计划
- 登录：SSH 密钥，而非密码
- 防火墙：SSH 开放；运行时 API 仅限 localhost

腾讯的 Lighthouse 文档称 Linux 实例可以使用 SSH 密钥，Lighthouse 防火墙默认打开 SSH/HTTP/HTTPS。

使用 4 GB RAM 以舒适地编译 Rust 和运行桥接。4 vCPU / 8 GB 计划更适合多个并行 agent 工作器。

## 手机桥接选择

使用 Telegram 作为最简单的 MVP：用 `@BotFather` 创建一个 bot，将令牌放入 `/etc/codewhale/telegram-bridge.env`，并用 `CODEWHALE_BRIDGE=telegram` 安装服务。

当您特别想要腾讯原生路径、租户控制或中国企业聊天集成时，使用飞书/ Lark。

## 飞书/ Lark 应用

在以下位置创建企业自建应用：

- 飞书中国：https://open.feishu.cn/app
- Lark 国际：https://open.larksuite.com/app

配置：

1. 启用 bot 能力。
2. 复制 App ID 和 App Secret。
3. 添加消息发送/接收权限。最小实用集合是：
   - `im:message`
   - `im:message:send_as_bot`
   - 您的租户的直接消息读取权限
   - 仅当您稍后有意启用群组控制时才添加群组 @message 读取权限
4. 添加事件订阅 `im.message.receive_v1`。
5. 使用长连接 / WebSocket 模式。
6. 发布应用并将 bot 添加到您的飞书/ Lark 聊天。

## 服务器引导

SSH 到 Lighthouse 实例并运行：

```bash
sudo apt-get update
sudo apt-get install -y git
export CODEWHALE_BRANCH=main
export CODEWHALE_REPO_URL=https://cnb.cool/codewhale.net/codewhale.git
git clone --branch "$CODEWHALE_BRANCH" "$CODEWHALE_REPO_URL" /tmp/codewhale
```

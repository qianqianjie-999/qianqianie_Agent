# Docker

CodeWhale 为每个版本发布一个面向多架构的 Linux 镜像到 GitHub Container Registry。

```bash
docker pull ghcr.io/hmbown/codewhale:latest
```

## 快速开始

使用 Docker 管理的数据卷运行发布的镜像：

```bash
docker volume create codewhale-home

docker run --rm -it \
  -e DEEPSEEK_API_KEY="$DEEPSEEK_API_KEY" \
  -v codewhale-home:/home/codewhale/.codewhale \
  -v "$PWD:/workspace" \
  -w /workspace \
  ghcr.io/hmbown/codewhale:latest
```

使用固定的发布标签以实现可重现的安装：

```bash
docker run --rm -it \
  -e DEEPSEEK_API_KEY="$DEEPSEEK_API_KEY" \
  -v codewhale-home:/home/codewhale/.codewhale \
  -v "$PWD:/workspace" \
  -w /workspace \
  ghcr.io/hmbown/codewhale:vX.Y.Z
```

将 `vX.Y.Z` 替换为 [GitHub Releases](https://github.com/Hmbown/CodeWhale/releases) 中的标签。

## 默认镜像契约

`ghcr.io/hmbown/codewhale:latest` 和 semver 标签是保守的运行时镜像：

- 容器以非 root `codewhale` 用户运行，UID/GID 为 `1000:1000`
- 镜像不授予无密码 `sudo`
- 镜像旨在针对挂载的工作区运行 CodeWhale，而不是在运行时改变基础操作系统
- 用户状态属于挂载在 `/home/codewhale/.codewhale` 的卷

默认是有意的。保持使用它以获得最小的信任边界。如果项目需要在 Docker 内部需要 `apt-get`、编译器工具链、Node/Python 包管理器、自定义 CA 证书或其他主机式设置，请构建一个明确的工具箱镜像，而不是更改默认镜像契约。

## 可选加入的工具箱/自定义镜像

仓库包含一个扩展官方镜像的示例 [`docs/examples/Dockerfile.toolbox`](examples/Dockerfile.toolbox)，具有无密码 `sudo` 和常见开发包。当您想要可重现的项目环境时，使用固定的 CodeWhale 标签构建它：

```bash
docker build -f docs/examples/Dockerfile.toolbox \
  --build-arg CODEWHALE_IMAGE=ghcr.io/hmbown/codewhale:vX.Y.Z \
  --build-arg TOOLBOX_PACKAGES="git openssh-client curl build-essential pkg-config python3 python3-pip nodejs npm" \
  -t codewhale-toolbox:my-project .
```

仅对临时测试使用 `latest`。对于共享项目，保持 `CODEWHALE_IMAGE` 值固定，并像任何其他开发环境更改一样审查包添加。

使用相同的工作区和状态挂载运行工具箱镜像：

```bash
docker volume create codewhale-my-project-home

docker run --rm -it \
  -e DEEPSEEK_API_KEY="$DEEPSEEK_API_KEY" \
  -v codewhale-my-project-home:/home/codewhale/.codewhale \
  -v "$PWD:/workspace" \
  -w /workspace \
  codewhale-toolbox:my-project
```

在这个可选镜像内部，CodeWhale 可以使用 `sudo apt-get update` 和 `sudo apt-get install -y <package>` 等命令。对于可重现的容器，优先将这些包烘焙到工具箱 Dockerfile 中，而不是让长期存在的容器漂移。

不要将 API 密钥、SSH 私钥或其他 secrets 烘焙到自定义镜像中。在运行时传递 API 密钥并有意地挂载任何 SSH 材料，最好是只读且仅对需要它的项目。

### Compose 工具箱模板

如果您更喜欢可重现的 `docker compose` 入口点，请使用 [`docs/examples/compose.toolbox.yml`](examples/compose.toolbox.yml)。它从 [`docs/examples/Dockerfile.toolbox`](examples/Dockerfile.toolbox) 构建工具箱镜像。

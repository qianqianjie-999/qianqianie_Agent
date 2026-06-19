# 安装 CodeWhale

本文档涵盖所有支持的安装路径以及最常见的"安装失败"问题，包括 **Linux ARM64** 和其他不常见平台。

如果你只需要简短版本，请查看
[主 README](../README.md#install) 或
[简体中文 README](../README.zh-CN.md#安装)。

---

## 1. 支持的平台

CodeWhale 为以下平台/架构组合提供配套的 `codewhale` 和 `codewhale-tui` 预编译二进制文件。Linux ARM64 从 v0.8.8 开始提供；Linux RISC-V 从 v0.8.47 之后的第一个版本开始提供。

| 平台          | 架构           | npm install | `cargo install` | GitHub release 资源                                    |
| ------------- | -------------- | :---------: | :-------------: | ----------------------------------------------------- |
| Linux         | x64 (x86_64)   |     ✅      |       ✅        | `codewhale-linux-x64`, `codewhale-tui-linux-x64`        |
| Linux         | arm64          |     ✅      |       ✅        | `codewhale-linux-arm64`, `codewhale-tui-linux-arm64`    |
| Linux         | riscv64        |     ✅      |       ✅        | `codewhale-linux-riscv64`, `codewhale-tui-linux-riscv64`|
| macOS         | x64            |     ✅      |       ✅        | `codewhale-macos-x64`, `codewhale-tui-macos-x64`        |
| macOS         | arm64 (M系列)  |     ✅      |       ✅        | `codewhale-macos-arm64`, `codewhale-tui-macos-arm64`    |
| Windows       | x64            |     ✅      |       ✅        | `codewhale-windows-x64.exe`, `codewhale-tui-windows-x64.exe` |
| 其他 Linux (musl, 其他架构) | — |   ❌¹    |       ✅²       | 从源码构建                                     |
| FreeBSD / OpenBSD              | — |   ❌      |       ✅²       | 从源码构建                                     |

¹ npm 包会退出并显示明确错误，提示你到这里查看。
² 如果你的工具链能编译最新的 Rust 工作区；参见下面的[从源码构建](#7-从源码构建)。

Linux 发布资源是 glibc 构建，而非 musl 构建。它们动态链接正常的 Linux 运行时库如 `libdbus-1` 和 `libc`；SQLite 目前通过 `rusqlite` 打包进二进制文件，因此官方发布资源用户不需要单独的 `libsqlite3` 运行时包。Alpine 等基于 musl 的系统应使用[从源码构建](#7-从源码构建)。

### Linux glibc 最低版本要求

官方 Linux GNU 发布资源要求构建发布版本时使用的 glibc 版本。在当前的 v0.8.62 发布分支中，本地 Linux GNU 资产在 Ubuntu 24.04 上构建，可能需要 `GLIBC_2.39`。Ubuntu 22.04 搭载 glibc 2.35，因此这些二进制文件会失败并报错：

```text
version `GLIBC_2.39' not found
```

npm wrapper、`codewhale update` 和 Unix 归档安装程序会在安装前预检 Linux 二进制文件，并将旧系统引导到 Cargo/源码构建。如果你使用的是 Ubuntu 22.04、Debian stable、RHEL/CentOS、Alpine/musl 或其他更旧的 Linux 基础系统，请使用：

```bash
cargo install codewhale-cli --locked
cargo install codewhale-tui --locked
```

发布工程跟进：针对更旧的 glibc 基线构建 Linux GNU 资源，或添加 musl/静态 Linux 资源。本安装指南记录了最低版本要求和预检行为；不改变 CI 运行程序选择。

> **Linux ARM64 注意 (v0.8.7 及更早版本)。** v0.8.7 及更早版本**不**发布 Linux ARM64 预编译版本；HarmonyOS 轻薄本、Asahi Linux、Raspberry Pi、AWS Graviton 等用户会遇到 `Unsupported architecture: arm64` 错误，提示来自 `npm i -g codewhale`。v0.8.8 发布了 `codewhale-linux-arm64` 和 `codewhale-tui-linux-arm64`，因此在任意基于 glibc 的 ARM64 Linux 上执行 `npm i -g codewhale` 都能正常工作。如果你被困在 v0.8.7，请跳转到[从源码构建](#7-从源码构建)——`cargo install` 完全可用。
> 有关 HarmonyOS PC 和 OpenHarmony 交叉编译设置，请参阅
> [HarmonyOS 和 OpenHarmony](HarmonyOS.md)。

---

## 2. 下载安全与校验和

官方发布二进制文件仅从
`https://github.com/Hmbown/CodeWhale/releases` 和名为 `codewhale` 的 npm 包发布。除非你明确信任该镜像，否则不要从假冒仓库、归档文件或搜索结果镜像安装发布资源。

每个 GitHub release 都包含 `codewhale-artifacts-sha256.txt`。如果你手动下载二进制文件，运行前请验证：

```bash
# 从包含下载的二进制文件的目录运行。
curl -L -O https://github.com/Hmbown/CodeWhale/releases/latest/download/codewhale-artifacts-sha256.txt
sha256sum -c codewhale-artifacts-sha256.txt --ignore-missing
```

在 macOS 上，请使用 `shasum -a 256 -c codewhale-artifacts-sha256.txt` 而不是 `sha256sum`。

如果杀毒软件标记了官方发布二进制文件，请将其视为未解决状态，直到精确识别出工件。请在 GitHub issue 中包含以下所有信息：

- release 标签，例如 `v0.8.36`
- 确切的下载 URL
- 文件名，例如 `codewhale-linux-x64`
- 你机器上的文件 SHA-256
- 杀毒产品名称和检测名称

这让维护者能够区分官方工件上的误报与来自假冒仓库或镜像下载的工件。

---

## 3. 通过 npm 安装

npm 是推荐的安装路径。`codewhale` wrapper 在 v0.8.62 发布（Node 18+；v0.8.56 及更高版本可用 wrapper）。

```bash
npm install -g codewhale
codewhale --version   # 0.8.62
```

`postinstall` 脚本从匹配的 GitHub release 下载正确的二进制文件对，验证 SHA-256 清单，并在你的 `PATH` 上暴露 `codewhale`、`codew` 和 `codewhale-tui`。

有用的环境变量：

| 变量                            | 用途                                                                                |
| ----------------------------------- | -------------------------------------------------------------------------------------- |
| `CODEWHALE_VERSION`                 | 指定 wrapper 下载的 release（规范方式）                                    |
| `DEEPSEEK_TUI_VERSION`              | `CODEWHALE_VERSION` 的遗留别名（默认为 `codewhaleBinaryVersion`）            |
| `DEEPSEEK_TUI_GITHUB_REPO`          | 将下载器指向一个 fork（`owner/repo`）                                          |
| `DEEPSEEK_TUI_RELEASE_BASE_URL`     | 覆盖下载根目录（例如内部镜像或 release-asset 代理）            |
| `DEEPSEEK_TUI_FORCE_DOWNLOAD=1`     | 即使缓存的二进制文件标记匹配也重新下载                                     |
| `DEEPSEEK_TUI_DISABLE_INSTALL=1`    | 完全跳过 `postinstall` 下载（CI 冒烟测试、vendor 二进制文件）                 |
| `DEEPSEEK_TUI_OPTIONAL_INSTALL=1`   | 下载/解压错误时不失败 `npm install`——在 CI 矩阵中有用            |

> **从中国大陆下载 npm 慢？** 如果 `npm install` 本身很慢（不只是 postinstall 二进制文件下载），请使用 npm registry 镜像：
> ```bash
> npm config set registry https://registry.npmmirror.com
> npm install -g codewhale
> ```
> 如果你更喜欢 Cargo 而不是 npm，另请参阅[第 4 节](#4-通过-cargo-安装任意-tier-1-rust-目标)。

---

## 4. 通过 Cargo 安装（任意 Tier-1 Rust 目标）

如果 GitHub releases 很慢、被阻止，或者你使用的是不支持的架构，请直接从 crates.io 安装。需要两个 crate——调度程序在运行时委托给 TUI 运行时。

```bash
# 需要 Rust 1.88+（https://rustup.rs）
cargo install codewhale-cli --locked   # 提供 `codewhale`
cargo install codewhale-tui     --locked   # 提供 `codewhale-tui`
codewhale --version
```

> **Linux：先安装构建时依赖项。** `cargo install` 从源码编译，在 Linux 上 `codewhale-tui` crate 链接 `libdbus-1`（用于 D-Bus secret-service 后端的凭证存储）。在运行 `cargo install` 之前安装所需系统包：
>
> ```bash
> # Debian / Ubuntu
> sudo apt-get install -y build-essential pkg-config libdbus-1-dev
>
> # Fedora / RHEL
> sudo dnf install -y gcc make pkgconf-pkg-config dbus-devel
> ```
>
> 如果你使用 npm wrapper 或下载 GitHub Release 二进制文件，这些**不需要**构建时包——预编译二进制文件只需要运行时库（`libdbus-1`），大多数桌面 Linux 安装已经存在。

### 中国 / 镜像友好的安装

从中国大陆安装时，请为 **rustup**（Rust 工具链安装程序）和 **Cargo**（包注册表）配置镜像，以避免 TLS 超时和下载失败。

**步骤 1：通过 rustup 镜像安装 Rust**

```bash
# PowerShell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
(New-Object Net.WebClient).DownloadFile('https://win.rustup.rs/x86_64', 'rustup-init.exe')

# git-bash / msys2
export RUSTUP_DIST_SERVER=https://mirrors.tuna.tsinghua.edu.cn/rustup
export RUSTUP_UPDATE_ROOT=https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup
./rustup-init.exe -y --default-toolchain stable

# Linux / macOS
export RUSTUP_DIST_SERVER=https://mirrors.tuna.tsinghua.edu.cn/rustup
export RUSTUP_UPDATE_ROOT=https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
```

如果 TUNA 镜像在你的网络上较慢，`rsproxy.cn` 是 Linux/macOS 的另一个 rustup 镜像选项：

```bash
export RUSTUP_DIST_SERVER=https://rsproxy.cn
export RUSTUP_UPDATE_ROOT=https://rsproxy.cn/rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
```

`RUSTUP_DIST_SERVER` 和 `RUSTUP_UPDATE_ROOT` 环境变量必须在**运行 rustup-init 之前**设置；否则工具链下载会碰到与安装程序相同的 TLS 握手问题。

**步骤 2：配置 Cargo registry 镜像**

```toml
# ~/.cargo/config.toml
[source.crates-io]
replace-with = "tuna"

[source.tuna]
registry = "sparse+https://mirrors.tuna.tsinghua.edu.cn/crates.io-index/"
```

`rsproxy`、腾讯云 COS 和阿里云 OSS 镜像的工作方式相同；选择你网络上最快的那个。

### 腾讯云远程优先设置

对于可以从手机控制的常驻工作区，请使用腾讯原生路径，而不是将安装视为单个笔记本电脑步骤：

- CNB 镜像/源码：`https://cnb.cool/codewhale.net/codewhale.git`
- 腾讯云 Lighthouse HK：`/opt/whalebro` 远程工作区
- 飞书/Lark：长连接手机桥
- EdgeOne：面向文档/状态/webhook 表面的可选公共 HTTPS edge

从 [腾讯云远程优先快速入门](TENCENT_CLOUD_REMOTE_FIRST.md) 开始，然后按照[腾讯云 Lighthouse 香港手机设置](TENCENT_LIGHTHOUSE_HK.md) 操作。

---

## 5. 通过 Nix 安装

**尝试它**

如果你已有支持 flake 的 Nix，运行：

```sh
nix run github:Hmbown/CodeWhale
```

Nix 构建 `codewhale-tui` 然后启动 `codewhale` 调度程序。在 `--` 之后传递参数，例如：

```sh
nix run github:Hmbown/CodeWhale -- --help
```

### Flake

将 inputs 添加到 `flake.nix`：

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

    codewhale-tui.url = "github:Hmbown/CodeWhale";
    codewhale-tui.inputs.nixpkgs.follows = "nixpkgs";
  };
}
```

安装到 NixOS 模块：

```nix
{
  outputs = { self, nixpkgs, codewhale-tui }:
  let
    # 将 system "x86_64-linux" 替换为你的系统
    system = "x86_64-linux";
  in
  {
    # 将 `yourhostname` 改为你实际的主机名
    nixosConfigurations.yourhostname = nixpkgs.lib.nixosSystem {
      inherit system;
      modules = [
        # ...
        {
          environment.systemPackages = [ codewhale-tui.packages.${system}.default ];
        }
      ];
    };
  };
}
```

---

## Homebrew（旧版 tap）

Homebrew 目前仅提供旧的 `deepseek-tui` tap，在 formula 重命名为 `codewhale` 期间保留以保持兼容性。它安装相同的当前版本二进制文件：

```bash
brew tap Hmbown/deepseek-tui
brew install deepseek-tui
```

使用 `brew upgrade deepseek-tui` 更新。目前还没有 `codewhale` formula；重命名完成后，本节将切换到它。

---

## 6. 从 GitHub Releases 手动下载

每个平台在 Releases 页面上以**两种形式**出现（这是有意的——参见 #3208）：
**裸二进制文件**（`codewhale-<platform>` 和 `codewhale-tui-<platform>`，无扩展名）和 **`.tar.gz` / `.zip` 归档**（`codewhale-<platform>.tar.gz`），后者捆绑相同的两个二进制文件加上一个 `install.sh`。裸二进制文件是 npm wrapper 和应用内 `codewhale update` 下载的内容；归档是最简单的手动安装（参见 §5）。以下步骤直接使用裸二进制文件。

从 [Releases 页面](https://github.com/Hmbown/CodeWhale/releases) 获取与你平台匹配的一对二进制文件，并将它们放到你 `PATH` 上的目录中（例如 `~/.local/bin`）：

```bash
# Linux ARM64 示例
mkdir -p ~/.local/bin
curl -L -o ~/.local/bin/codewhale      \
    https://github.com/Hmbown/CodeWhale/releases/latest/download/codewhale-linux-arm64
curl -L -o ~/.local/bin/codewhale-tui  \
    https://github.com/Hmbown/CodeWhale/releases/latest/download/codewhale-tui-linux-arm64
chmod +x ~/.local/bin/codewhale ~/.local/bin/codewhale-tui
codewhale --version
```

> **macOS Gatekeeper 注意。** 如果你用浏览器下载了二进制文件，macOS 可能会用"Apple 无法验证"警告阻止它们。清除两个二进制文件的隔离属性并重试：
> ```bash
> xattr -d com.apple.quarantine ~/.local/bin/codewhale ~/.local/bin/codewhale-tui 2>/dev/null || true
> ```

根据 per-release SHA-256 清单验证完整性：

```bash
curl -L -o /tmp/codewhale-artifacts-sha256.txt \
    https://github.com/Hmbown/CodeWhale/releases/latest/download/codewhale-artifacts-sha256.txt
( cd ~/.local/bin && sha256sum -c /tmp/codewhale-artifacts-sha256.txt --ignore-missing )
```

（在 macOS 上使用 `shasum -a 256 -c` 而不是 `sha256sum`。）

### 回滚到之前的 release

如果新 release 在你的机器上有问题，明确安装上一个正常版本。将 `X.Y.Z` 替换为你想恢复的版本。

```bash
# npm wrapper，仅适用于已发布到 npm 的版本
npm install -g codewhale@X.Y.Z

# Cargo install 路径；两个 crate 都需要
cargo install codewhale-cli --version X.Y.Z --locked --force
cargo install codewhale-tui --version X.Y.Z --locked --force
```

对于手动安装，请从精确的 release tag 下载两个二进制文件或平台归档，并验证来自同一 tag 的匹配校验和清单：

```bash
# 单个二进制文件
curl -L -o codewhale-artifacts-sha256.txt \
  https://github.com/Hmbown/CodeWhale/releases/download/vX.Y.Z/codewhale-artifacts-sha256.txt

# 平台归档
curl -L -o codewhale-bundles-sha256.txt \
  https://github.com/Hmbown/CodeWhale/releases/download/vX.Y.Z/codewhale-bundles-sha256.txt
```

在 CodeWhale 工作区内，`/restore list [N]` 列出 side-git 文件快照，`/restore <N>` 从选定的快照恢复文件。该工作区回滚不会改变你安装的二进制文件版本，也不会重写对话历史。

### Windows Scoop

`codewhale` 包列在 Scoop 的主 bucket 中：

```powershell
scoop update
scoop install codewhale
codewhale --version
```

Scoop manifest 在此仓库的 release 工作流之外维护，可能落后于 GitHub/npm/Cargo releases。当你需要立即获取最新版本时，请使用 npm 或手动 GitHub release 下载。

### Windows NSIS 安装程序

从 v0.8.50 开始，为喜欢传统双击安装的 Windows 用户提供了独立的基于 NSIS 的安装程序（不需要 npm、Scoop 或 Cargo）。

**下载** 从 [Releases 页面](https://github.com/Hmbown/CodeWhale/releases/latest) 下载 `CodeWhaleSetup.exe`。

**安装** 双击设置可执行文件。安装程序：

- 将 `codewhale.exe` 和 `codewhale-tui.exe` 并排安装到 `%LOCALAPPDATA%\Programs\CodeWhale\bin`
- 将安装目录添加到**当前用户** `PATH`
- 在 Windows **应用和功能**中注册，方便卸载

**静默安装**（面向 IT 管理员、SCCM、Intune）：

```powershell
CodeWhaleSetup.exe /S
```

安装程序是每用户的，不需要提升权限。在目标用户上下文中运行静默安装，或使用部署工具为每个需要 CodeWhale 的用户配置文件运行安装程序。

当前 release 构建的安装程序是未签名的，可能会触发 Windows SmartScreen。在部署前验证 `codewhale-artifacts-sha256.txt` 中的 SHA-256 校验和，如果你的环境需要签名应用程序包，则在你的内部部署管道中为安装程序签名。

**自己构建安装程序**（需要 [NSIS](https://nsis.sourceforge.io)）：

```powershell
cd scripts\installer
# 将 codewhale.exe 和 codewhale-tui.exe 放在这里，然后：
makensis /DVERSION=<version> codewhale.nsi
```

**手动回退**——如果安装程序被组策略阻止，请参阅[课堂安装指南](CLASSROOM_INSTALL.md)获取逐步 PowerShell 命令。

> **部署到教室或实验室？** 请参阅完整的[课堂安装清单](CLASSROOM_INSTALL.md)，了解静默安装、API 密钥配置、镜像说明和故障排除。

---

## 7. 从源码构建

这是我们不发布的任何平台的万能方案——包括 musl、riscv64、LoongArch、FreeBSD 和 2024 年之前的 ARM64 发行版。

### 前置条件

- **Rust** 1.88 或更高版本——用 [rustup](https://rustup.rs) 安装。
- **Linux 构建时依赖**（Debian/Ubuntu/openEuler/Kylin）：
  ```bash
  sudo apt-get install -y build-essential pkg-config libdbus-1-dev
  # openEuler / RHEL 系列：
  # sudo dnf install -y gcc make pkgconf-pkg-config dbus-devel
  ```
- **不需要**工作中的 `cmake`。

### 构建和安装

```bash
git clone https://github.com/Hmbown/CodeWhale.git
cd CodeWhale

cargo install --path crates/cli --locked   # 提供 `codewhale`
cargo install --path crates/tui --locked   # 提供 `codewhale-tui`

codewhale --version
```

两个二进制文件默认落在 `~/.cargo/bin/` 中；确保该目录在你的 `PATH` 上。

### 从 x64 交叉编译到 ARM64 Linux

如果你想在 x64 Linux 主机上构建 ARM64 Linux 二进制文件（例如用于 HarmonyOS / openEuler ARM64 轻薄本），请使用 [`cross`](https://github.com/cross-rs/cross)，它用 Docker 容器包装官方 Rust 交叉目标：

```bash
# 一次
rustup target add aarch64-unknown-linux-gnu
cargo install cross --locked

# 每次构建
cross build --release --target aarch64-unknown-linux-gnu -p codewhale-cli
cross build --release --target aarch64-unknown-linux-gnu -p codewhale-tui
```

生成的二进制文件落在 `target/aarch64-unknown-linux-gnu/release/codewhale` 和 `target/aarch64-unknown-linux-gnu/release/codewhale-tui`。将匹配的一对复制到 ARM64 主机（例如通过 `scp`）并 `chmod +x` 它们。

如果你没有可用的 Docker，直接安装交叉链接器，让 Cargo 完成工作：

```bash
sudo apt-get install -y gcc-aarch64-linux-gnu
rustup target add aarch64-unknown-linux-gnu

cat >> ~/.cargo/config.toml <<'EOF'
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"
EOF

cargo build --release --target aarch64-unknown-linux-gnu -p codewhale-cli
cargo build --release --target aarch64-unknown-linux-gnu -p codewhale-tui
```

同样的方法适用于 `aarch64-unknown-linux-musl` 如果你的发行版是基于 musl 的。

### 从源码构建 Windows 版本

在 Windows 上构建需要来自 [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) 的 **MSVC C 工具链**（免费的可选 workload 安装程序，而非完整的 IDE）。

**前置条件（Windows）**

1. 安装 Visual Studio 2022 Build Tools——选择 **"使用 C++ 的桌面开发"** workload。
2. 安装 [Rust](https://rustup.rs) 1.88+（如果从中国大陆下载，请参阅上面的[中国镜像说明](#中国--镜像友好的安装)）。
3. 安装 [Windows 版 Git](https://git-scm.com/download/win)（提供 `git` 和 `git-bash` 终端）。

**推荐终端**：Windows Terminal、`git-bash` 或 PowerShell。`cmd.exe` 可以工作，但缓冲区较小且 PATH 行为有限。

**设置 MSVC 环境**

在 PowerShell 或 `git-bash` 中安装后，你需要初始化 MSVC 环境。以下是你可以在每个新终端中运行的命令，或者将其放入你的 shell 配置文件（`~/.bashrc`、`~/.zshrc` 等）中：

```powershell
# PowerShell
Invoke-WebRequest -Uri https://aka.ms/vs/17/release/vsbuildtools.exe -OutFile vsbuildtools.exe
Start-Process -Wait -FilePath vsbuildtools.exe -ArgumentList '--add Microsoft.VisualStudio.Workload.VCTools', '--add Microsoft.VisualStudio.Component.VC.Tools.x86.x64', '--add Microsoft.VisualStudio.Component.Windows11SDK.22621', '--quiet', '--norestart'
```

### HarmonyOS 和 OpenHarmony

HarmonyOS PC 和 OpenHarmony 支持 ARM64 Linux 交叉编译。从源码构建的说明在 [HarmonyOS 和 OpenHarmony](HarmonyOS.md) 中。

---

## 8. 验证安装

安装完成后，运行诊断命令确认一切正常：

```bash
codewhale doctor
```

`doctor` 命令检查以下内容：

- 你的 `~/.codewhale/` 配置目录是否存在
- 二进制文件是否可执行
- 你的 `PATH` 上是否有正确的工具
- 你的 provider 凭证是否有效
- 你的网络连接是否可以到达已知端点

如果一切正常，你应该看到所有检查通过。如果有任何问题，`doctor` 会打印结构化的修复提示。

将 JSON 输出粘贴到 GitHub issue 中，如果你需要帮助的话。

`doctor` 如果发现问题会以非零状态退出，并打印结构化的修复提示。如果你需要帮助，请将 JSON 输出粘贴到 GitHub issue 中。

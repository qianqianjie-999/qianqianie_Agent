# HarmonyOS 和 OpenHarmony

本页涵盖 HarmonyOS PC 上的 CodeWhale 和 OpenHarmony 交叉编译设置。

## 在 HarmonyOS PC 上运行

HarmonyOS PC 可以在其用户空间与 glibc 兼容时使用正常的 Linux ARM64 包：

```bash
npm i -g codewhale
codewhale --version
```

您也可以从 GitHub Releases 页面下载 `codewhale-linux-arm64` 和 `codewhale-tui-linux-arm64`，并将两个二进制文件放在 `PATH` 上。

## 交叉编译到 OpenHarmony

仓库不检查特定机器的 SDK 路径。将 `OHOS_NATIVE_SDK` 设置为 OpenHarmony 原生 SDK 目录，即包含 `llvm/bin`、`sysroot` 和 `build/cmake/ohos.toolchain.cmake` 的目录。

在 Windows PowerShell 上：

```powershell
$env:OHOS_NATIVE_SDK="<path-to-openharmony-native-sdk>"
. .\scripts\ohos-env.ps1
rustup target add aarch64-unknown-linux-ohos
cargo build --target aarch64-unknown-linux-ohos -p codewhale-cli
```

在 Linux 或 macOS 上：

```bash
export OHOS_NATIVE_SDK=/path/to/openharmony/native
. ./scripts/ohos-env.sh
rustup target add aarch64-unknown-linux-ohos
cargo build --target aarch64-unknown-linux-ohos -p codewhale-cli
```

设置脚本为 `aarch64-unknown-linux-ohos` 导出 Cargo 的特定于目标的 `linker`、`AR`、`CC`、`CXX`、`CFLAGS`、`CXXFLAGS`、`CARGO_ENCODED_RUSTFLAGS`、`CC_SHELL_ESCAPED_FLAGS` 和 CMake 工具链变量。

## 编译器包装器

对于临时编译器调用，使用 `scripts/ohos/` 中的包装器。它们读取相同的 `OHOS_NATIVE_SDK` 变量，不包含本地路径。

Windows PowerShell：

```powershell
.\scripts\ohos\ohos-clang.ps1 --version
.\scripts\ohos\ohos-clangxx.ps1 --version
```

Linux 或 macOS：

```bash
sh ./scripts/ohos/ohos-clang.sh --version
sh ./scripts/ohos/ohos-clangxx.sh --version
```

如果您想直接将 POSIX 包装器作为 `./scripts/ohos/ohos-clang.sh` 运行，请先使它们可执行：

```bash
chmod +x ./scripts/ohos/ohos-clang.sh ./scripts/ohos/ohos-clangxx.sh
```

## Cargo 配置

`.cargo/config.toml` 有意不设置签入的 linker 路径。Cargo 无法在 `linker` 或 CMake 工具链路径值内展开环境变量，因此这些值由 `scripts/ohos-env.ps1` 和 `scripts/ohos-env.sh` 导出。

## 依赖保护

发布预检运行无 SDK 依赖检查：

```bash
./scripts/release/check-ohos-deps.sh
```

该保护为 `aarch64-unknown-linux-ohos` 解析 `codewhale-tui` 依赖图，如果不支持的主机/UI crates 重新进入目标图则会失败：`nix` 0.28/0.29、`portable-pty`、`starlark`、`arboard` 或 `keyring`。这不能替代真实的 SDK/sysroot 构建，但它在发布之前捕获已知的 `starlark -> rustyline -> nix` 和 PTY/keyring 回归。

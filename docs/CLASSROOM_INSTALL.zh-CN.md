# CodeWhale 教室/实验室安装检查清单

在运行 Windows 的实验室或教室机器上部署 CodeWhale 的分步检查清单。

> **受众**：IT 人员、教学助理、实验室管理员。
> **前提条件**：每台目标机器运行 Windows 10（1809+）或 Windows 11。

---

## 安装前检查清单（每台机器运行一次）

| # | 任务 | 完成？ |
|---|------|-------|
| 1 | 确认 Windows 版本：`winver` → 10 build 17763+ 或 11 | ☐ |
| 2 | 确保用户账户是**标准用户**（不是本地管理员）。安装程序不需要提升权限。 | ☐ |
| 3 | 验证出站 HTTPS（端口 443）是否对 `api.openai.com`（或课程使用的 LLM provider）开放。 | ☐ |
| 4 | 获取安装程序：从 v0.8.50+ [发布](https://github.com/Hmbown/CodeWhale/releases/latest) 或您的部门镜像下载 `CodeWhaleSetup.exe`。 | ☐ |
| 5 | 在部署前验证 SHA-256 哈希与 `codewhale-artifacts-sha256.txt` 一致。 | ☐ |
| 6 | 注意当前发布安装程序未签名，可能会触发 Windows SmartScreen，除非您的组织在部署前对其进行签名。 | ☐ |

---

## 安装

### 选项 A——静默安装（推荐用于成像/SCCM/Intune）

```powershell
# 作为目标用户或通过每用户部署工具运行
CodeWhaleSetup.exe /S
```

静默安装程序：
- 安装到 `%LOCALAPPDATA%\Programs\CodeWhale\bin`
- 将 bin 目录添加到**当前用户** PATH
- 在 Windows"应用和功能"中注册以进行卸载

### 选项 B——交互式安装

1. 双击 `CodeWhaleSetup.exe`。
2. 接受许可证。
3. 选择安装目录（大多数设置使用默认目录即可）。
4. 点击**安装**。

### 选项 C——手动回退（无安装程序）

如果 NSIS 安装程序被组策略阻止，请手动安装：

```powershell
# 1. 创建目录
$binDir = "$env:LOCALAPPDATA\Programs\CodeWhale\bin"
New-Item -ItemType Directory -Force -Path $binDir

# 2. 下载二进制文件（根据您的镜像或发布标签调整 URL）
$tag = (Invoke-RestMethod -Uri "https://api.github.com/repos/Hmbown/CodeWhale/releases/latest").tag_name
Invoke-WebRequest -Uri "https://github.com/Hmbown/CodeWhale/releases/download/$tag/codewhale-windows-x64.exe"     -OutFile "$binDir\codewhale.exe"
Invoke-WebRequest -Uri "https://github.com/Hmbown/CodeWhale/releases/download/$tag/codewhale-tui-windows-x64.exe" -OutFile "$binDir\codewhale-tui.exe"

# 3. 添加到用户 PATH（持久化）
$currentPath = [Environment]::GetEnvironmentVariable("Path", "User")
$pathParts = @($currentPath -split ";" | Where-Object { $_ })
if ($pathParts -notcontains $binDir) {
    $newPath = (@($pathParts) + $binDir) -join ";"
    [Environment]::SetEnvironmentVariable("Path", $newPath, "User")
}

# 4. 刷新当前会话 PATH
$env:Path = [Environment]::GetEnvironmentVariable("Path", "User") + ";" + [Environment]::GetEnvironmentVariable("Path", "Machine")
```

---

## 安装后验证

在**每台机器**上运行这些（或抽查样本）：

| # | 命令 | 预期输出 | 完成？ |
|---|---------|-----------------|-------|
| 1 | `codewhale --version` | 打印版本字符串 | ☐ |
| 2 | `codewhale doctor` | 所有检查通过 | ☐ |
| 3 | `codewhale-tui --version` | 打印版本字符串 | ☐ |

如果找不到 `codewhale`，用户可能需要打开**新的**终端窗口以使 PATH 更改生效。

## 实验室验证检查清单

在干净的实验室机器上运行一次，并在已有旧版 CodeWhale 安装的机器上再次运行：

| # | 场景 | 预期结果 | 完成？ |
|---|----------|-----------------|-------|
| 1 | 安装时没有现有的 CodeWhale PATH 条目 | 仅添加 `%LOCALAPPDATA%\Programs\CodeWhale\bin` | ☐ |
| 2 | 安装两次 | PATH 不会重复 | ☐ |
| 3 | 安装时存在相邻 PATH 条目如 `C:\Tools\CodeWhale\bin-extra` | 保留相邻条目 | ☐ |
| 4 | 通过在新版 `CodeWhaleSetup.exe` 上安装旧版进行升级 | 应用和功能版本以及两个 `--version` 输出与新构建匹配 | ☐ |
| 5 | 使用 `Uninstall.exe /S` 静默卸载 | 文件、卸载注册表项和仅精确的安装程序 PATH 条目被移除 | ☐ |

---

## API 密钥配置

...（文档继续）

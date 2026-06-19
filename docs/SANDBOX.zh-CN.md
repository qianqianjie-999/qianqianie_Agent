# 沙箱威胁模型

CodeWhale 执行由 AI 推理生成的 shell 命令。沙箱模块限制这些命令对主机系统可以执行的操作。本文档描述每个平台的沙箱实际强制执行什么、什么是尽力而为的、什么是明确超出范围的。

## 平台概览

| 机制 | 平台 | 类型 | 状态 |
|---|---|---|---|
| Seatbelt | macOS | 强制访问控制 | 已强制执行 |
| Landlock | Linux | 文件系统访问控制 | 已强制执行 |
| seccomp BPF | Linux | 系统调用过滤器 | 已强制执行 |
| 进程加固 | Linux | 内核 prctl / rlimit | 已强制执行 |
| Bubblewrap (bwrap) | Linux | 命名空间隔离 | 可选 |
| Windows Job Object | Windows | 进程树包含 | v1 (PR #2220) |

## 威胁模型：每个层解决什么

### 1. 进程加固（仅 Linux）

**何时运行：** 在生成任何线程之前、Tokio 启动之前、任何数据加载到内存之前。

**做什么：**

- `PR_SET_DUMPABLE=0` — 防止 ptrace，使 `/proc/<pid>/` 由 root 拥有
- `PR_SET_NO_NEW_PRIVS=1` — 不可逆；没有任何子进程可以提升权限
- `RLIMIT_CORE=0` — 无 core dump，因此敏感数据永远不会写入磁盘

**保护什么：**
- 通过 ptrace/strace/gdb 进行进程检查
- 通过 setuid/setgid/fscaps 进行权限提升
- 泄露 API keys、tokens、提示内容的 core dump

**不保护什么：**
- 受损子进程读取其父级的 `/proc/<pid>/mem`（已被 `PR_SET_DUMPABLE=0` 使 `/proc/<pid>/` 由 root 拥有的 block 阻止）
- 绕过 prctl 的内核漏洞

### 2. Landlock（Linux，内核 5.13+）

**何时运行：** 通过辅助脚本或 `landlock_restrict_self` 在每个子进程生成时应用。只有进程本身可以限制 Landlock——父级无法在子级上强制 Landlock。

**做什么：**
- 将文件系统访问限制为路径白名单
- 处理：`EXECUTE`、`READ_FILE`、`READ_DIR`、`WRITE_FILE`、`REMOVE_DIR`、`REMOVE_FILE`、`MAKE_DIR`、`MAKE_REG`、`MAKE_SYM`、`TRUNCATE`

**保护什么：**
- 读取工作区之外的文件（例如 `/etc/passwd`、`~/.ssh`）
- 写入系统目录（`/usr`、`/bin`、`/lib`）
- 在受保护位置创建或删除文件

**不保护什么：**
- 网络访问（Landlock 仅限文件系统）
- 进程检查（为此使用 seccomp）
- 读取已映射的文件（Landlock 在 `open()` 时应用）

**检测：** `detect_denial()` 检查 stderr 中的 `Permission denied`、`Operation not permitted`、`EACCES`、`EPERM`。

### 3. seccomp BPF（仅 Linux）

**何时运行：** 通过 `prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER)` 在子进程上安装。

**做什么：**
- 约 100 个安全系统调用的白名单（文件 I/O、内存、进程、IPC、同步、信号、时间）
- **明确拒绝：** `ptrace`、`mount`、`umount2`、`kexec_load`、`kexec_file_load`、`init_module`、`finit_module`、`delete_module`、`bpf`、`reboot`、`swapon`、`swapoff`、`pivot_root`、`setuid`/`setgid`/`setreuid`/`setregid`/`setresuid`/`setresgid`、`personality`
- 白名单上任何系统调用 → `SECCOMP_RET_KILL_PROCESS` (SIGSYS)

**保护什么：**
- 通过 ptrace 劫持进程
- 挂载文件系统（绕过 Landlock 只读限制）
- 加载内核模块
- 加载 BPF 程序（会绕过 seccomp 本身！）
- 重启系统
- 通过 setuid/setgid 更改权限

**不保护什么：**
- 用于恶意目的的合法系统调用
- 通过允许的系统调用的侧信道攻击（例如时序）

**检测：** `detect_denial()` 检查退出码 31 (SIGSYS) 或 stderr 中的 `Bad system call`、`bad system call`、`SIGSYS`、`seccomp`。

### 4. Bubblewrap / bwrap（Linux，可选）

**何时运行：** 如果 `/usr/bin/bwrap` 存在**且**配置键 `[sandbox] prefer_bwrap = true` 已设置。作为子命令的外层包装器运行。

**做什么：**
- 用 `--unshare-all` 创建新的挂载命名空间
- 用只读绑定挂载整个根文件系统
- 用读写访问绑定挂载工作区目录
- 用 `--chdir` 进入工作区

**保护什么：**
- 在工作区之外进行任何文件系统写入（比单独使用 Landlock 更强，因为它在命名空间级别而非仅文件系统访问强制执行）
- 意外修改系统文件

**不保护什么：**
- 网络访问（bwrap 默认不使用 `--unshare-all` 创建网络命名空间；子进程仍有完整的网络访问权限）
- 进程检查
- 内存攻击

**安装：** 用户必须自行安装 bubblewrap：
- Ubuntu/Debian：`apt install bubblewrap`
- Fedora：`dnf install bubblewrap`
- Arch：`pacman -S bubblewrap`

CodeWhale **不** vend bwrap。

**回退：** 如果 bwrap 未安装，沙箱回退到仅 Landlock。

### 5. Seatbelt（macOS）

**何时运行：** 通过 `sandbox-exec` 包装命令应用。Seatbelt 配置文件根据 `SandboxPolicy` 动态生成。

**做什么：**
- 根据策略配置文件限制文件系统访问
- 可以限制网络访问（当 `network_access: false` 时）

**保护什么：**
- 读取/写入允许路径之外的文件
- 网络连接（当配置时）

**不保护什么：**
- 进程检查（Seatbelt 不阻止 ptrace）
- 系统调用级别攻击

**检测：** 检查 stderr 中的 `file-write` 和 `network` 拒绝模式。

### 6. Windows Job Object（v1，PR #2220）

**何时运行：** 通过 `PROC_THREAD_ATTRIBUTE_JOB_LIST` 和受限令牌分配在进程生成时应用。

**做什么（v1）：**
- 带 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 的 Job Object——当父级退出时所有子进程终止
- 内存上限：每个进程 1 GB，每个 Job 2 GB
- 活动进程限制：64
- UI 限制：无法访问桌面句柄
- 受限令牌：删除 Administrators 组 SID，设置 medium-low 完整性级别

**推迟什么（v2）：**
- WFP（Windows 过滤平台）防火墙规则——v1 中网络是开放的
- 生成时的文件系统 ACL 集成（存在存根）
- AppContainer 隔离
- 注册表键隔离

**检测：** 检查 stderr 中的 `Access is denied`、`STATUS_ACCESS_DENIED`、`ERROR_ACCESS_DENIED`、`ERROR_PRIVILEGE_NOT_HELD`、`ERROR_ACCESS_DISABLED_BY_POLICY` 和完整性/AppContainer 模式。

## 纵深防御

Linux 沙箱按顺序应用层：

```
进程加固（prctl）    ← 在线程之前
    ↓
Landlock（文件系统）        ← 在子进程生成时
    ↓
seccomp BPF（系统调用）       ← 在子进程生成时
    ↓
bwrap（命名空间隔离）  ← 可选外层包装
```

每层解决不同的威胁面。seccomp 无法保护文件系统（那是 Landlock 的工作）。Landlock 无法阻止 ptrace（那是 seccomp + PR_SET_DUMPABLE 的工作）。bwrap 添加了 Landlock 和 seccomp 都无法提供的命名空间级别隔离。

## 配置

`~/.codewhale/config.toml` 中的相关配置键：

```toml
# 沙箱策略模式
sandbox_mode = "workspace-write"  # read-only | workspace-write | danger-full-access | external-sandbox

# Linux bubblewrap 传递
prefer_bwrap = false              # 需要 `bubblewrap` 包已安装

# 外部沙箱后端
sandbox_backend = "none"          # "none" 或 "opensandbox"
sandbox_url = "http://localhost:8080"
sandbox_api_key = "YOUR_API_KEY"
```

环境变量覆盖：

- `DEEPSEEK_SANDBOX_MODE` → `sandbox_mode`
- `DEEPSEEK_PREFER_BWRAP=true` → `prefer_bwrap`
- `DEEPSEEK_SANDBOX_BACKEND` → `sandbox_backend`
- `DEEPSEEK_SANDBOX_URL` → `sandbox_url`
- `DEEPSEEK_SANDBOX_API_KEY` → `sandbox_api_key`

## 检测沙箱拒绝

当命令失败时，沙箱管理器检查拒绝模式：

| 平台 | 拒绝机制 | 退出码 | Stderr 模式 |
|---|---|---|---|
| macOS Seatbelt | sandbox-exec 违规 | 非零 | `file-write`、`network` |
| Linux Landlock | EACCES / EPERM | 非零 | `Permission denied`、`Operation not permitted` |
| Linux seccomp | SIGSYS (31) | 31 或 159 | `Bad system call`、`SIGSYS` |
| Linux bwrap | 挂载/命名空间失败 | 非零 | varies |
| Windows | 访问被拒绝 / 权限 | 非零 | `Access is denied`、`ERROR_PRIVILEGE_NOT_HELD` |

`SandboxManager` 上的 `was_denied()` 方法聚合所有平台特定检查。`denial_message()` 方法返回人类可读的说明。

## 限制

### 沙箱不保护什么

- **网络攻击** — 只有 macOS Seatbelt 可以阻止网络；Linux 和 Windows v1 让网络开放
- **内存攻击** — 没有平台阻止子进程读取自己的内存或利用内存损坏漏洞
- **时序侧信道** — 允许的系统调用可用于基于时序的信息泄露
- **资源耗尽** — Linux job 对象限制内存和进程计数，但不限制 CPU、文件描述符或磁盘 I/O
- **内核漏洞** — 如果内核本身有漏洞，沙箱无法防止利用（这适用于所有平台）
- **供应链** — 如果子进程下载并执行不受信任的代码，沙箱限制该代码可以做什么，但不防止下载

### 平台特定差距

- **Linux：** Landlock 仅保护文件系统访问。seccomp 添加系统调用过滤，但使用可能需要为新系统调用更新的白名单。
- **macOS：** Seatbelt 配置文件在运行时生成。配置错误的配置文件可能过于宽松。
- **Windows v1：** 生成时没有文件系统 ACL 强制。网络完全开放。Job Object 仅限进程树。

## 相关

- `crates/tui/src/sandbox/` — 实现
- `crates/config/src/lib.rs` — 配置键
- `crates/tui/src/tools/diagnostics.rs` — `diagnostics` 工具报告 `sandbox_available`、`sandbox_type`、`bwrap_available`、`cgroup_version`
- `config.example.toml` — 带注解的配置参考
- Issue #2180 — 本文档
- Issue #2182 — seccomp 过滤器实现
- Issue #2183 — 进程加固
- Issue #2184 — bwrap 传递
- Issue #2185 — Windows Job Object v1
- Issue #2186 — SandboxExecutor trait 统一
- Issue #2187 — 沙箱 parity 测试

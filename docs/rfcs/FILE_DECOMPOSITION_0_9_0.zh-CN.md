# RFC: v0.9.0 文件分解

## 问题

六个文件超过 5,000 行。最糟糕的是在单个翻译单元中积累了 provider 特定逻辑、测试代码和 UI 渲染。这使得 provider 添加需要触及 15+ 个文件，并使代码审查变得脆弱。

### 当前状态（行数）

| 文件 | 行数 | 内容 |
|------|-------|----------|
| `crates/tui/src/config.rs` | 10,046 | Provider 解析、env 处理、模型别名、能力矩阵、2,000+ 行测试 |
| `crates/tui/src/tui/ui.rs` | 9,400 | TUI 渲染循环、输入处理、命令分派、/logout 清除 |
| `crates/tui/src/tui/ui/tests.rs` | 8,360 | ui.rs 的测试 |
| `crates/tui/src/main.rs` | 7,998 | CLI 参数解析、模式选择、启动 |
| `crates/tui/src/tui/app.rs` | 7,256 | 应用程序状态结构和生命周期 |
| `crates/tui/src/runtime_threads.rs` | 5,454 | 异步运行时编排 |

## 提议的分解

### 1. `config.rs` → provider 模块树

拆分 `crates/tui/src/config.rs` 为：

```
crates/tui/src/config/
├── mod.rs              # 重新导出、Config 结构体、加载/保存
├── provider.rs         # ApiProvider 枚举、parse/as_str/display_name/all
├── capability.rs       # ProviderCapability、provider_capability()
├── model_resolution.rs # wire_model_for_provider、normalize_model_name_for_provider
├── env.rs              # EnvGuard、env 变量优先级、每个 provider 的 env 处理
├── constants.rs        # 所有 DEFAULT_*_MODEL 和 DEFAULT_*_BASE_URL 常量
└── tests/              # 测试模块
    ├── mod.rs
    ├── provider.rs
    ├── capability.rs
    ├── model_resolution.rs
    └── env.rs
```

**为什么：** 每个新 provider 当前需要在分散在一个 10K 行文件中的约 20 个 match 分支中编辑。有了自己的模块中的常量和隔离的解析逻辑，添加 provider 变成：添加常量、添加枚举变体、每个函数添加一个 match 分支。漂移检查脚本可以独立验证每个子模块。

### 2. `ui.rs` → 视图模块

拆分 `crates/tui/src/tui/ui.rs` 为：

```
crates/tui/src/tui/
├── ui.rs               # 核心渲染循环、帧分派（保持在 2,000 行以下）
├── input.rs            # 键盘/鼠标输入处理
├── command_dispatch.rs # /command 路由、/logout、/config
└── status_bar.rs       # 状态栏渲染
```

**为什么：** /logout 清除逻辑、命令分派和渲染循环是独立的关注点。`ui.rs` 当前有一个 6,200 行的函数体用于 `execute_command_input`，混合了输入解析、命令路由和状态变更。

### 3. `main.rs` → CLI 模块

拆分 `crates/tui/src/main.rs` 为：

```
crates/tui/src/cli/
├── mod.rs              # Cli 结构体、参数解析
├── args.rs             # 参数定义
└── startup.rs          # 模式选择、配置加载、恢复逻辑
```

**为什么：** `main.rs` 达到 8K 行表明 CLI 定义已经超出单个文件。将参数定义与启动逻辑分离使入口点可读。

### 4. Provider 添加应该是数据驱动的

当前 provider 模式需要触及：
- `config.rs`: 20+ match 分支
- `cli/src/lib.rs`: 4+ match 分支
- `agent/src/lib.rs`: 静态注册表
- `tui/provider_picker.rs`: 选择器列表
- `docs/PROVIDERS.md`: 注册表
- `config.example.toml`: 示例部分
- `README.md`: env 变量表
- `scripts/check-provider-registry.py`: 漂移检查

数据驱动的方法会将每个 provider 定义为一个结构体，包含其常量、env 变量、能力元数据和显示名称 —— 然后从数据派生 match 分支。这是一个更大的重构，但会将 provider 添加减少到单个文件更改。

## 优先级

1. **config.rs 分解** — 最高影响，大多数 provider 折腾发生在这里
2. **ui.rs 分解** — 第二高，/logout 和命令分派是独立的

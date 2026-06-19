# 工具 Surface 生命周期策略（v0.8.53）

**状态：** 设计文档/策略。没有目录代码在此周期落地——代码工作**被推迟**。本文档是 GitHub **#2681** 的总括策略，**#2682** 和 **#2683** 作为计划节食的具体实例。它描述了*将要做什么*以及任何未来节食 PR 必须保持的不变量。

**相关开放工作的范围（不要矛盾）：**
- PR **#2684**——子智能体角色词汇表、生命周期信号、eval 人体工程学。此策略 rebase 上的旧版子智能体名称清理 + guardrail 测试。
- PR **#2685**——git-history active + RLM/field 错误。

所有文件:行引用针对截至 v0.8.52/0.8.53 的当前 CodeWhale 检出验证树。

---

## 1. 目的和弱模型问题

CodeWhale 附带了一个大型原生工具 surface。该 surface 的第一轮*活动*分区是每个模型在运行单个 `tool_search_*` 调用之前看到的。今天那个活动集包含几个**近似重复的工具**，它们在不同的名称下映射到*相同的*实现：

- `exec_wait` 和 `exec_shell_wait` 都是 `ShellWaitTool`
  （`crates/tui/src/tools/registry.rs:526,529`）。
- `exec_interact` 和 `exec_shell_interact` 都是 `ShellInteractTool`
  （`registry.rs:527,530`）。
- `tts` 和 `speech` 都是 `SpeechTool`
  （`registry.rs:787-792`，都推迟了）。
- `todo_write` 和 `checklist_write` 是*相同的* `TodoWriteTool`
  的两种构建方式（`crates/tui/src/tools/todo.rs:184-196`）。

对于强模型，冗余名称是无害的噪音。对于**更弱/更小的模型**（Arcee Trinity 车道、`deepseek-v4-flash` 子执行器以及任何非思考执行器），可见集中每个额外的近似重复都是真实的成本：

- 它用没有*任何区别*的选项扩大了选择空间，增加了错误的工具选择和同义词之间的振荡。
- 它在稀缺的第一轮目录预算（第 5 节）上花费零信息条目。
- 它稀释了"一个名称 = 一件事"契约，而该契约允许小模型推理整个 surface。

生命周期策略的存在是为了**缩小和约束模型可见的 surface**，而不会破坏重放引用现已停用名称的旧对话记录的能力。

---

## 2. 五个生命周期状态

每个原生工具名称恰好占据一个生命周期状态。

| 状态 | 含义 | 第一轮可见？ | 在 `tool_search_*` 中？ | 如果被调用则执行？ | 何时使用 |
|---|---|---|---|---|---|
| **active** | 规范的，在第一轮目录头部 | **Yes** | n/a（已活动）| Yes | 模型默认应该使用的工具 |
| **deferred** | 注册 + 可发现，按需激活 | No | **Yes** | Yes | 真正的、有用的工具，但不值得第一轮槽位 |
| **hidden-compatibility** | 注册 + 可分发，但从活动**和**搜索中移除 | No | **No** | **Yes——相同行为，静默** | 旧同义词仅保留以便旧对话记录重放；没有模型应该新发现它 |
| **deprecated** | 像 hidden-compat，但执行**将替换通知附加到结果元数据** | No | **No** | **Yes——有效，加上"改用 X"通知** | 我们主动引导调用者离开的停用名称，仍然可以安全重放 |
| **removed** | 完全不注册 | No | No | **No——硬错误** | 仅在 `planned_removal_version` 之后，一旦正式放弃重放支持 |

### hidden-compatibility vs deprecated——要精确

两种状态都是**不可见的**（不是活动，不在工具搜索中），两种都保持**可分发的**（调用它们仍然有效）。唯一的*区别*是面向调用者的信号：

- **hidden-compatibility：** 完全静默。该工具的行为逐字节与规范对应物相同。当*没有行为或命名教训要教*时我们使用这个——该名称是一个纯别名，我们只是不希望模型重新学习它。（示例：`exec_wait` 字面上是 `exec_shell_wait`。）
- **deprecated：** 行为相同*并成功*，但工具结果的**元数据**带有附加通知，如 `"deprecated: use checklist_write instead"`。通知仅放在**该调用返回的结果元数据中**——从不在缓存的工具目录前缀中（见第 8 节）。当有我们想让调用者（和阅读对话记录的任何人类）被推向的规范替换时，我们使用这个。

两种状态都不会改变调用的*行为*。重放总是有效。

---

## 3. 代码中的表示

生命周期表示为 **const 名称集加上别名/清单表** 在 `crates/tui/src/core/engine/tool_catalog.rs`，以及现有的 `DEFAULT_ACTIVE_NATIVE_TOOLS`（`tool_catalog.rs:37-64`）和 `ARCEE_FIRST_TURN_NATIVE_TOOLS`（`tool_catalog.rs:106-115`）。

### 3a. 名称集和清单（草图）

```rust
// crates/tui/src/core/engine/tool_catalog.rs  (计划的)

/// 从活动集和工具搜索中移除的工具，但仍可注册和分发，行为逐字节相同。静默。
pub(super) const HIDDEN_COMPATIBILITY_TOOLS: &[&str] = &[
    "exec_wait",          // == exec_shell_wait  (ShellWaitTool)
    "exec_interact",      // == exec_shell_interact  (ShellInteractTool)
    // ...更多待定
];

/// 像 hidden-compat，但执行在结果元数据中附有 "use X instead" 通知。
pub(super) const DEPRECATED_TOOLS: &[&str] = &[
    "todo_write",         // -> checklist_write
    // ...更多待定
];

/// 已完全移除——不是注册表的一部分。
/// 仅在 >= planned_removal_version 后添加。
pub(super) const REMOVED_TOOLS: &[&str] = &[
    // ...
];

/// 官方规范名称。用于第一轮目录和差异检测。
pub(super) const CANONICAL_TOOLS: &[&str] = &[
    "exec_shell",
    "exec_shell_wait",
    "exec_shell_interact",
    "checklist_write",
    // ...
];
```

### 3b. 调度表（草图）

```rust
// crates/tui/src/core/engine/tool_dispatch.rs  (计划的)

pub(super) fn dispatch(name: &str) -> Result<Tool, ToolError> {
    if CANONICAL_TOOLS.contains(&name) {
        return build_canonical(name);
    }
    if HIDDEN_COMPATIBILITY_TOOLS.contains(&name) {
        return build_canonical(alias_target(name)); // 静默
    }
    if DEPRECATED_TOOLS.contains(&name) {
        let mut result = build_canonical(alias_target(name));
        result.metadata.push_deprecated_notice(name, alias_target(name));
        return result;
    }
    if REMOVED_TOOLS.contains(&name) {
        return Err(ToolError::Removed(name));
    }
    Err(ToolError::Unknown(name))
}
```

---

## 4. 活跃模型 vs 工具搜索分区

生命周期状态控制*两个独立分区*的可见性：

| 分区 | 活跃 | 推迟 | Hidden-Compat | Deprecated | Removed |
|---|---|---|---|---|---|
| **第一轮目录** | ✓ 可见 | ✗ 不可见 | ✗ 不可见 | ✗ 不可见 | ✗ 不存在 |
| **tool_search** | n/a | ✓ 可见 | ✗ 不可见 | ✗ 不可见 | ✗ 不存在 |

这意味着 deferred 工具在工具搜索中是*可发现的*，但在第一轮目录中是隐藏的。这支持"更多工具，但不要在第一轮膨胀"的目标。

---

## 5. 第一轮目录预算

为了保持第一轮目录精简和有信息量，活跃集应遵循这些约束：

- **硬上限：** `MAX_FIRST_TURN_ACTIVE_TOOLS = 20`（可配置）
- **信息密度目标：** 每个条目应该代表模型在第一轮可以做出的*有意义的选择*。零信息别名占用预算而什么都不添加。
- **定期审查：** 每次发布前审查活跃集以识别新的近似重复。

---

## 6. 过渡规则

### 6a. 添加新工具

1. 首先作为 **deferred** 添加（注册 + 可发现，但不膨胀第一轮）。
2. 累积使用证据和模型反馈。
3. 仅当工具证明自己值得第一轮槽位时才提升到 **active**。
4. 文档化添加理由。

### 6b. 停用旧名称

1. 如果旧名称是纯别名 → **hidden-compatibility**（静默）
2. 如果有规范替换 → **deprecated**（带通知）
3. 保持该状态至少一个主要版本
4. 在 >= `planned_removal_version` 后 → **removed**

### 6c. 恢复

如果社区或内部反馈表明移除为时过早：

1. 将工具从 **removed** 移回 **deprecated** 或 **hidden-compatibility**
2. 记录恢复理由
3. 通知用户

---

## 7. 与子智能体的关系（#2684）

子智能体工具名称遵循相同的生命周期契约。`agent` 工具是规范的活动工具。旧的子智能体名称（如 `agent_open`、`agent_eval`）应被识别为 **hidden-compatibility** 或 **deprecated** 并最终移除。

详见 PR **#2684** 中的子智能体角色词汇表和生命周期信号。

---

## 8. 对话记录重放保证

对于**任何**生命周期状态，重放包含该工具名称的旧对话记录必须*继续工作*：

- **active、deferred、hidden-compatibility、deprecated：** 调用完全按照记录时的行为执行。
- **removed：** 调用失败并显示 `ToolError::Removed`。
- **元数据通知：** 仅附加到 *新* 调用结果，从不修改缓存的目录前缀。

这确保了对话记录既是可重放的审计线索，也是用户投资的历史证明。

---

## 9. 沟通和文档

- 生命周期状态变更在 CHANGELOG 中记录。
- Deprecated 工具在工具结果元数据中包含用户可读通知。
- Hidden-compatibility 和 deprecated 工具在代码中标记并记录。
- 移除的工具在文档中标记为已删除，并说明原因。

---

## 10. 实施检查表

将工具标记为已停用时：

- [ ] 确认规范替代品存在且功能等效
- [ ] 将旧名称添加到 `DEPRECATED_TOOLS` 或 `HIDDEN_COMPATIBILITY_TOOLS`
- [ ] 更新调度表以返回 deprecated 通知（如适用）
- [ ] 添加对话记录重放测试
- [ ] 记录在 CHANGELOG 中
- [ ] 通知社区（如适用）

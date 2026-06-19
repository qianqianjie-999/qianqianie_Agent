# WhaleFlow 创作

WhaleFlow 有一个运行时边界：-authored 工作流源码降级为类型化的 Rust `WorkflowSpec`，Rust 验证 IR，调度器/headless 工作器运行时执行叶子。创作语言不会获得隐藏的权限来拥有文件、shell、网络、provider、取消或 TUI 状态。

## 语言选择

| Surface | 优势 | 权衡 | v0.8.60 立场 |
|---|---|---|---|
| YAML / JSON IR | 简单、可审查、无运行时 | 对于生成的工作流来说冗长 | 保持作为交换/调试格式 |
| Starlark | 现有的安全评估器和辅助函数 | 对于大多数 JS/TS 开发者和编码 agent 来说不太熟悉 | 保持支持 |
| JavaScript | 熟悉的对象语法和轻松的 agent 生成 | 如果作为通用运行时执行则不安全 | 通过声明式仅编译子集获得第一类创作 |
| TypeScript | 工作流 SDK 最佳编辑器/类型故事 | 如果支持完整 TS 则需要剥离/类型检查 | 目前相同的仅编译子集；稍后更丰富的 SDK |

默认的高能力路径是 TypeScript/JavaScript 创作，但仅作为编译步骤。v0.8.60 编译器接受 `.workflow.js` 或 `.workflow.ts` 中 `workflow({...})` 内的 JSON 兼容对象，将其降级为 `WorkflowSpec`，并运行与 Starlark 使用的相同的 Rust 验证 gate。

## 契约

接受的源码形状：

```js
export default workflow({
  "id": "issue-audit-js",
  "goal": "Audit an issue fix with parallel agents",
  "nodes": [
    {
      "branch": {
        "id": "parallel-audit",
        "children": [
          { "agent": { "id": "code-audit", "prompt": "Review code", "agent_type": "review" } },
          { "agent": { "id": "test-audit", "prompt": "Review tests", "agent_type": "verifier" } }
        ]
      }
    },
    { "reduce": { "id": "summary", "inputs": ["code-audit", "test-audit"], "prompt": "Summarize" } }
  ]
});
```

支持的节点包装器：`agent`、`branch`、`sequence`、`reduce`、`teacher_review`、`loop_until`、`cond` 和 `expand`。带有 `kind` / `spec` 的原始 `WorkflowNode` JSON IR 也保持有效。

编译器拒绝有效结构，如 `import`、`require`、`fetch`、`process`、`Deno`、`Bun`、`child_process`、文件读写、`eval`、`async` 和 `await`。这有意比 JavaScript 更严格：工作流源码是一种熟悉的声明格式，不是第二个执行运行时。

## 验证

- `cargo test -p codewhale-whaleflow --locked javascript`
- `cargo test -p codewhale-whaleflow --locked starlark`

当前示例：`workflows/issue_audit.workflow.js`。

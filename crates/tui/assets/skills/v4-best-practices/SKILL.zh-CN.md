---
name: v4-best-practices
description: 在多步骤或计划驱动的任务上以思考模式使用 deepseek-v4-pro 或 deepseek-v4-flash 时使用。提供规则以防止过时引用、未验证的计划假设和模糊的计划输出。
---

# V4 最佳实践

多步骤 V4 思考模式工作流的规则。每条规则防止一个特定的、可观察的失败类。

## 1. 编写前验证引用

在代码或计划输出中引用文件路径、函数或类型之前，调用 `grep_files` 或 `read_file` 确认它存在于工作区。

```
# 坏：从内存中假设 edit_file path="src/config/loader.rs"
# 好：grep_files pattern="pub fn load_config" → 确认 src/config/mod.rs:42
#      然后引用 src/config/mod.rs:42
```

避免的失败：`edit_file` 对不存在的路径报错；LSP 诊断对幻觉符号报错。

## 2. 在多文件执行前生成验证器子代理

在执行触及 3+ 文件的计划之前，生成一个 `deepseek-v4-flash` 子代理（关闭思考）来读取目标文件并确认路径/符号假设仍然成立。

```
agent type="verifier" model="deepseek-v4-flash"
  prompt: "读取这些文件并确认：[列出假设]。报告不匹配。"
```

避免的失败：多步骤编辑部分失败，因为文件结构在计划起草后发生了变化。

## 3. 计划输出必须使用确认的 path:line 引用

在计划模式输出中，用从先前 `grep_files` 结果中提取的 `path:line` 引用替换模糊的位置指针。

```
# 坏："更新客户端模块中的重试逻辑"
# 好："更新 crates/tui/src/client.rs:187 处的重试循环"
```

避免的失败：当计划方向不精确时，代理模式执行无法定位预期的编辑目标。

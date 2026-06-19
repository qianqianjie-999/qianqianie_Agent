# CodeWhale 操作运行手册

此运行手册涵盖本地 CLI/TUI 运行时的实际调试和事件响应。

## 快速分类

1. 确认二进制文件和配置：
   - `cargo run -- --version`
   - `cat ~/.codewhale/config.toml`（或检查配置的 profile）
2. 启用详细日志：
   - `RUST_LOG=deepseek_cli=debug cargo run`
   - 对于 HTTP 重试/重新连接：`RUST_LOG=deepseek_cli::client=debug cargo run`
3. 捕获当前状态：
   - `ls ~/.codewhale/sessions`
   - `ls ~/.codewhale/sessions/checkpoints`
   - `ls ~/.codewhale/tasks`

## 事件：轮次挂起或流停止

症状：
- TUI 保持加载状态
- 部分助手输出但无完成

检查：
1. 检查重试/健康日志（`deepseek_cli::client`）
2. 验证端点连接：
   - `curl -sS https://api.deepseek.com/beta/models -H "Authorization: Bearer $DEEPSEEK_API_KEY"`
3. 确认工具输出中没有本地沙箱/权限死锁

操作：
1. 如果前台 shell 命令正在运行，按 `Ctrl+B` 将其移至后台（轮次继续运行，命令成为 `/jobs` 下的后台作业）；如果想取消轮次，请改用 `Ctrl+C`。
2. 如果命令已在后台启动，请使用 `exec_shell_cancel` 和返回的任务 id 让助手取消它。
3. 当想停止请求本身时，使用 `Esc` 或 `Ctrl+C` 中断当前轮次。
4. 重试提示；如果仍然失败，重新启动 TUI。
5. 重新启动后，验证先前的排队/飞行中运行时轮次显示为中断，而不是保持在运行状态。

## 事件：网络中断/离线行为

预期行为：
- 新提示在离线模式活动时排队
- 队列状态持久化到 `~/.codewhale/sessions/checkpoints/offline_queue.json`

检查：
1. 在 TUI 中打开队列：`/queue list`
2. 确认持久化队列文件存在并更新时间戳

操作：
1. 恢复连接
2. 重新发送排队的条目（从 `/queue edit <n>` + Enter，或正常输入流程）
3. 确保队列为空时清除队列文件

## 事件：需要崩溃恢复

预期行为：
- 检查点存储在 `~/.codewhale/sessions/checkpoints/latest.json`
- 启动开始新会话，除非提供 `--resume`/`--continue`

操作：
1. 通过 `codewhale --resume <id>` 或 TUI 中的 `Ctrl+R` 明确恢复先前的工作
2. 如果需要检查点检查，检查 `latest.json` 的 schema 不匹配/详情
3. 如果 schema 比二进制支持更新，升级二进制或移除过时的检查点

## 事件：持久状态 Schema 错误

症状：
- 类似 `schema vX is newer than supported vY` 的错误

受影响的存储：
- sessions（`~/.codewhale/sessions/*.json`）
- 运行时 thread/turn/item 记录
- tasks（`~/.codewhale/tasks/tasks/*.json`）

操作：
1. 确认二进制版本和迁移预期
2. 在编辑之前备份状态目录
3. 任选其一：
   - 使用更新的兼容二进制文件运行，或
   - 归档不兼容的记录并重新生成状态

## 事件：MCP/工具执行失败

检查：
1. 验证 `~/.codewhale/mcp.json` schema 和服务器命令路径
2. 确认服务器进程可以手动启动
3. 检查 TUI 历史/日志中的沙箱拒绝

操作：
1. 使用所需审批重试（或者仅在适当时使用 YOLO）
2. 暂时禁用失败的 MCP 服务器并隔离问题
3. 验证后使用 `/mcp` 诊断重新启用

## 事件后检查清单

1. 保留日志和相关状态文件
2. 记录触发器、影响和缓解
3. 添加或更新回归测试（重试/恢复/schema）
4. 如果行为发生变化，更新此运行手册和架构文档

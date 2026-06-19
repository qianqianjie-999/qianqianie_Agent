# 安全策略

codewhale 是一个直接访问文件操作、shell 执行和网络访问的编程智能体。安全披露受到认真对待。

## 支持的版本

只有最新的稳定版本收到安全补丁。不向后移植到旧版本。

| 版本 | 支持 |
|---|---|
| 最新稳定版 | :white_check_mark: |
| < 最新版 | :x: |

在[发布页面](https://github.com/Hmbown/CodeWhale/releases)检查当前版本。

## 报告漏洞

**不要为安全漏洞打开公开的 GitHub issue。**

通过以下方式私下报告：

- **GitHub 私人咨询**： [github.com/Hmbown/CodeWhale/security/advisories/new](https://github.com/Hmbown/CodeWhale/security/advisories/new)
- **电子邮件**： [security@deepseek-tui.com](mailto:security@deepseek-tui.com) — 在主题行中包含 `[SECURITY]`

在您的报告中包括：

- 漏洞描述以及被利用时的影响
- 重现步骤或概念证明
- 受影响的版本和配置详情
- 任何建议的缓解措施（可选）

## 响应时间线

| 阶段 | 目标 |
|---|---|
| 确认 | 收到后 48 小时内 |
| 评估 | 评估后 5 天内 — 分类严重性、范围和修复方法 |
| 补丁（关键） | 评估后 14 天内 |
| 补丁（中/低） | 下一个功能发布或按维护者时间线 |
| 披露 | 补丁发布后且用户有时间更新后 |

您将在每个阶段收到状态更新。如果时间线延迟，我们将传达原因和修订估计。

## 范围

### 范围内（什么算数）

- 通过精心制作的提示或模型响应远程代码执行
- 沙箱逃逸 —— 突破 YOLO 模式工作区边界或 shell `cwd`  confinement
- 凭证泄露 —— API 密钥、令牌或环境 secrets 的泄露
- 在预期工作区之外任意文件读/写（`PathEscape` 绕过）
- 通过 `fetch_url` 或 `web_search` 对内部网络端点的 SSRF
- 未授权的 MCP 服务器访问或工具调用

### 范围外

- 对维护者或贡献者的社会工程
- 针对 DeepSeek API 的拒绝服务/速率限制耗尽
- 第三方依赖中的漏洞（向上游项目报告）
- 需要物理访问受害者机器的攻击
- 未在 codewhale 上下文中演示的理论性 ML 模型注入攻击

如果您不确定 bug 是否在范围内，请无论如何报告它。我们将进行分类并回复。

## 名人堂

我们为提交已验证安全漏洞的报告者维护名人堂。要获得 credited，请在报告中包括您首选的名称/句柄。

*尚无条目 —— 成为第一个。*

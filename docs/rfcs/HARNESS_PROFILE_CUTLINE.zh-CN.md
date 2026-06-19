# Harness Profile 分界线

本注释定义了 HarnessProfile 工作的 v0.9.0 顺序。自动 Harness Creator 不得在配置文件 schema、解析器、种子配置文件和面向用户的状态 surface 明确和测试之前运行。

## 决定

对于 v0.9.0，CodeWhale 应该首先将 harness 配置文件视为类型化策略数据。自动配置文件演变推迟到重放证据、候选清单和推广门存在之后。

第一个实现通道在以下位置停止：

1. `HarnessPosture` 枚举和策略旋钮。
2. `HarnessProfile` schema 和注册表。
3. 确定性配置文件解析器。
4. 常见模型系列的种子配置文件。
5. Repo constitution 覆盖输入。
6. 已解析 provider、模型、配置文件和 repo 定律的状态/UX 显示。

只有在这些 surface 可见和测试之后，CodeWhale 才应添加证据存储、候选清单、推广门或 agentic Harness Creator。

## 必需的种子配置文件

| 模型系列 | 预期姿态 | 备注 |
| --- | --- | --- |
| DeepSeek V4 Pro / Flash | 缓存重 | 保持前缀稳定性和大上下文连续性。 |
| Xiaomi MiMo v2.5 Pro / Flash | 缓存重 | 类似的 long-context/cache 姿态，但路由和 auth 保持与 DeepSeek 不同。 |
| Arcee Trinity Thinking | 缓存重或显式 Arcee 配置文件 | 诸如 `trinity-large-thinking` 之类的直接 Arcee ID 不得隐藏在 OpenRouter 别名后面。 |
| Hugging Face / 本地 / 开放权重路由 | 精简 | 偏爱更小的上下文包、更严格的工具 surface 和面向子智能体的分解。 |
| 通用 OpenAI 兼容网关 | 标准，除非匹配 | 不要从裸端点推断特定 provider 的姿态。 |

Provider 路由、端点、模型 id、HarnessProfile 和 repo constitution 必须单独可见。配置文件解析器可以选择配置文件，但不得静默更改 provider auth、base URL、模型 ID、工具允许列表或 repo 权限。

## Repo Constitution 边界

`.codewhale/constitution.json` 是本地 repo 定律，不是另一个 provider 配置文件。解析器可以在项目信任检查之后将其作为输入读取，但配置文件选择必须同时显示：

- 面向模型的姿态，例如 `cache-heavy` 或 `lean`；
- repo-定律 来源，例如 `.codewhale/constitution.json` 或无。

## 自动演变边界

AHE/GEPA 风格的配置文件演变是未来工作。它只能作为灵感引用，但在文本区分这些阶段之后：

1. 来自记录证据的候选提议；
2. 针对较弱或受限学生的重放/eval；
3. 带有必需测试和策略检查的推广门决策；
4. 可检查的覆盖更新或回滚。

在 schema/解析器/显示通道构建超出 schema 解析和纯解析器检查的 HarnessProfile 运行时行为之前，v0.9.0 没有配置文件应该被静默提升、变更或写入缓存的主覆盖。

## 烟雾证据

在 v0.9.0 发布带有超出 schema 解析和纯解析器检查的 HarnessProfile 运行时行为之前，验收矩阵应记录以下证据：

- DeepSeek V4 解析为缓存重配置文件；
- Xiaomi MiMo 解析为缓存重配置文件而不共享 DeepSeek auth；
- Arcee 直接 `trinity-large-thinking` 通过直接 `arcee` 路由解析，而非 OpenRouter `arcee-ai/trinity-large-thinking` 别名；
- 通用/HF/本地模型解析为精简或标准配置文件；
- TUI 或运行时状态 surface 分别显示 provider、模型、配置文件和 repo constitution；
- 在正常 Agent 或 WhaleFlow 运行期间无自动配置文件变更。

对于 v0.9.0，纯解析器测试可能满足配置文件选择证据，但状态显示和运行时使用仍推迟到单独的 PR  Deliberately 接入这些 surface。发布说明仍应将 HarnessProfile 称为类型化 schema/解析器基础，而非自动 harness creator。

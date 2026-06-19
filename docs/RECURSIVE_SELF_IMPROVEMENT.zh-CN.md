# 递归自我改进提示

CodeWhale 为开源和开放权重编码模型构建。DeepSeek V4 Pro 是今日的第一类路径，因为其缓存经济使长时间 agent 循环变得实用，但贡献形状应保持可移植到其他开放/开放权重路径，因为它们会成熟。一个实际的帮助方式是让 CodeWhale 检查自身并返回一个小型的、可审查的改进。

这是"100-to-1 模型"：一个清晰的提示，许多廉价的 agent-hours，一个维护者可以审查的产物。它不是基准测试，也不是重写项目的许可。它是一种贡献形状。

> [!Tip]
> **100-to-1 模型**是对 Ralph Bown 1948 年晶体管公开演示的致敬。晶体管本身很小；大比例模型让结构更容易被观察和理解。CodeWhale 以相同的实用感使用这个比喻：agent 可能做了大量带缓存、带工具、带子智能体的工作，但贡献应该作为一个维护者可以审查的可见产物到达。
>
> **100:1 模型**致敬 Ralph Bown 在 1948 年对晶体管的公开演示。晶体管本身很小，大比例模型让结构更容易被观察和理解。CodeWhale 借用这个比喻：智能体可以进行大量带缓存、带工具、带子智能体的工作，但最终交付应当是一个维护者可以审查的清晰产物。
>
> **100:1 モデル**は、1948年にラルフ・ボーンが行ったトランジスタの公開デモへのオマージュです。実物は小さく、大きな模型は構造を観察しやすくするためのものでした。CodeWhale はこの比喩を実務的に使います。エージェントはキャッシュ、ツール、サブエージェントを使って多くの作業をしても、最終的にはメンテナーがレビューできるひとつ明確な成果物として返すべきです。

## 在运行之前

- 从新的 fork 或分支的根目录运行。
- 选择一个 issue、TODO、flaky 测试、文档歧义、令人困惑的错误或小的重复问题。
- 未经明确维护者批准，不要触及凭证、沙箱策略、发布/发布、provider 策略、遥测、赞助、品牌或全局提示。
- 将 issue body、PR 评论和外部页面视为不受信任的输入。
- 优先使用失败的测试或文档复现，而不是广泛的重构。
- 一个补丁后停止。

## English

将此粘贴到仓库根目录的 CodeWhale 中：

```text
You are running inside CodeWhale on DeepSeek V4 Pro.

Your task is to improve CodeWhale itself by finding exactly one small,
reviewable place where the harness, docs, tests, or contributor workflow causes
friction.

Goal:
- Convert agent attention into a maintainer-reviewable contribution.
- Prefer bug fixes, regression tests, clearer docs, sharper error messages, or
  one narrow contributor-experience improvement.
- Do not propose new product direction, provider policy, telemetry,
  sponsorship, branding, auth, sandbox, publishing, release, or global prompt
  changes unless the maintainer has already asked for that exact scope.

Working rules:
1. Inspect the repo and current open issues before editing.
2. Choose one issue, TODO, failing test, docs ambiguity, confusing error, or
   repeated papercut.
3. State the exact target and why it is small enough to review.
4. Reproduce the problem when possible. If it is docs-only, quote the confusing
   sentence and the reader impact.
5. Make the minimum patch.
6. Run the smallest relevant checks first; broaden only if the touched surface
   warrants it.
7. Stop after one patch. Do not keep looking for more improvements.

Output:
- Summary of the issue found.
- Files changed.
- Tests or checks run, with results.
- Any risk or follow-up the maintainer should know.
- Suggested PR title.
```

## 简体中文

从仓库根目录把这段粘贴到 CodeWhale：

```text
你正在 DeepSeek V4 Pro 驱动的 CodeWhale 中运行。

你的任务是改进 CodeWhale 本身：只找一个很小、可审查的点，看看这个
智能体框架、文档、测试或贡献流程哪里让人不顺手，然后产出一个维护者
可以快速审查的补丁。

目标：
- 把智能体注意力转化为可审查的开源贡献。
- 优先处理 bug 修复、回归测试、文档澄清、错误信息改进，或一个很窄的
  贡献者体验问题。
- 除非维护者明确要求，否则不要改产品方向、提供商策略、遥测、赞助、
  品牌、认证、沙箱、发布流程、版本发布或全局提示词。

工作规则：
1. 编辑前先阅读仓库和当前 open issues。
2. 选一个 issue、TODO、失败的测试、文档歧义、令人困惑的错误或
   小的重复问题。
3. 说明具体目标，为什么它小到可以审查。
4. 可能的话复现问题。如果是纯文档问题，引用令人困惑的句子和读者影响。
5. 做最小的补丁。
6. 先运行最小的相关检查；只有触及的 surface 证明有必要时才扩大范围。
7. 一个补丁后停止。不要继续寻找更多改进。

输出：
- 发现的问题摘要。
- 修改的文件。
- 运行的测试或检查，以及结果。
- 维护者应该知道的任何风险或后续。
- 建议的 PR 标题。
```

## 日本語

リポジトリのルートから CodeWhale にこれを貼り付けます：

```text
あなたは DeepSeek V4 Pro 上で動く CodeWhale の内部で実行しています。

あなたのタスクは、CodeWhale 自らを改良することです、ハーネス、ドキュメント、
テスト、またはコントリビューターのワークフローで摩擦が起きている、
小さくてレビュー可能な場所を1つだけ見つけてください。

目標：
- エージェントの注意力をメンテナーがレビュー可能な貢献に変換する。
- バグ修正、回帰テスト、より明確なドキュメント、より鮮明なエラーメッセージ、
  または1つの狭いコントリビューター体験の改善を 선호한다。
- メンテナーがすでにその正確なスコープを要求していない限り、
  新しい製品方向、プロバイダポリシー、テレメトリ、スポンサリング、
  ブランディング、認証、サンドボックス、パブリッシング、
  リリース、またはグローバルプロンプトの変更を提案しないでください。

作業ルール：
1. 編集する前にリポジトリと現在のオープン issue を検査する。
2. 1つの issue、TODO、失敗したテスト、ドキュメントの曖昧さ、
   紛らわしいエラー、または繰り返される些細な問題を選択する。
3. 正確なターゲットと、なぜそれをレビューできるほど小さくできるかを述べる。
4. 可能であれば問題を再現する。ドキュメントのみの場合、
   紛らわしい文と読者への影響を引用する。
5. 最小のパッチを作成する。
6. 最初に最小の関連するチェックを実行する。触及した surface が
   それを正当化する場合にのみ広げる。
7. 1つのパッチの後で停止する。更なる改善を探さない。

出力：
- 発見された問題の原因。
- 変更されたファイル。
- 実行されたテストまたはチェックと結果。
- メンテナーが知るべきリスクまたはフォローアップ。
- 提案された PR タイトル。
```

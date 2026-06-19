# SWE-bench

CodeWhale 的 SWE-bench 适配器写入官方 SWE-bench 评估 harness 期望的预测文件。它不替换 harness；它从本地任务工作区生成 `model_patch` 行。

## 单个实例

从在 SWE-bench 实例基础提交检出的工作区开始，将 issue 文本保存在本地：

```bash
codewhale swebench run \
  --instance-id django__django-12345 \
  --issue-file issue.md \
  --predictions-path all_preds.jsonl
```

`run` 调用工具支持的非交互模式，等效于 `codewhale exec --auto`，默认使用 `stream-json` 输出。当轮次完成时，CodeWhale 将 `git diff --binary --no-ext-diff` 导出为一个 JSONL 预测行：

```json
{"instance_id":"django__django-12345","model_name_or_path":"codewhale/deepseek-v4-pro","model_patch":"diff --git ..."}
```

如果您已经运行过 CodeWhale，或手动编辑了工作区，在不进行另一次模型轮次的情况下导出当前 diff：

```bash
codewhale swebench export \
  --instance-id django__django-12345 \
  --predictions-path all_preds.jsonl
```

两个命令都更新相同 `instance_id` 的行，而不是追加重复行。未跟踪的文件在 diff 导出前用 `git add -N` 标记，以便新创建的文件出现在补丁中。

## 评估

使用官方 SWE-bench 设置说明安装 SWE-bench 和 Docker，然后将预测文件传递给官方 harness：

```bash
python -m swebench.harness.run_evaluation \
  --dataset_name princeton-nlp/SWE-bench_Lite \
  --predictions_path all_preds.jsonl \
  --max_workers 1 \
  --run_id codewhale-smoke
```

在 Apple Silicon 上，官方 SWE-bench 文档建议添加 `--namespace ''` 以便在本地构建镜像而不是拉取 Linux 镜像。

## 批量驱动形状

简单的批量运行器应为每个实例准备工作区，将 issue body 写入 `issue.md`，运行 `codewhale swebench run`，然后对累积的 `all_preds.jsonl` 调用一次 harness。

为了可重现的运行，固定以下内容：

- CodeWhale 版本和提交：`codewhale --version`
- 模型标签：`--model-name-or-path codewhale/deepseek-v4-pro`
- harness 使用的数据集和分割
- Docker 平台和工作器数量
- `all_preds.jsonl` 文件和 CodeWhale 流日志

官方参考：

- SWE-bench 仓库：https://github.com/SWE-bench/SWE-bench
- SWE-bench harness 文档：https://www.swebench.com/SWE-bench/api/harness/

## 预测文件格式

CodeWhale 为每个实例生成一个 JSONL 行：

```json
{
  "instance_id": "django__django-12345",
  "model_name_or_path": "codewhale/deepseek-v4-pro",
  "model_patch": "diff --git a/...\nb/...\n..."
}
```

## 实例 ID 格式

SWE-bench 实例 ID 遵循格式 `<repo>__<issue-number>`：

- `django__django-11050` - Django issue #11050
- `pytest__pytest-12072` - pytest issue #12072
- `flask__flask-2293` - Flask issue #2293

## 数据集

SWE-bench 提供多个数据集：

- `princeton-nlp/SWE-bench_Lite` - SWE-bench Lite（更小、更易解决的实例）
- `princeton-nlp/SWE-bench` - 完整 SWE-bench（更大、更复杂的实例）

## 工作流程

### 1. 准备

检出问题并准备工作区：

```bash
# 创建工作区
mkdir -p workspace
cd workspace

# 检出实例基础提交
git clone https://github.com/django/django.git
cd django
git checkout <base-commit>
```

### 2. 保存 Issue

将 issue 内容保存到 `issue.md`：

```bash
# 从 GitHub 获取 issue
curl -s https://api.github.com/repos/django/django/issues/12345 > issue.json

# 提取标题和正文
cat issue.json | jq -r '.title + "\n\n" + .body' > issue.md
```

### 3. 运行

```bash
codewhale swebench run \
  --instance-id django__django-12345 \
  --issue-file issue.md \
  --predictions-path all_preds.jsonl
```

### 4. 评估

```bash
python -m swebench.harness.run_evaluation \
  --dataset_name princeton-nlp/SWE-bench_Lite \
  --predictions_path all_preds.jsonl \
  --max_workers 1 \
  --run_id codewhale-smoke
```

## 故障排除

### 实例未找到

确保实例 ID 正确且数据集包含该实例。

### Git 冲突

确保工作区干净，没有未提交的更改。

### 超时

增加超时设置或检查工作区是否有问题。

### Docker 问题

确保 Docker 正在运行且有足够的资源。

# 基准测试

CodeWhale 与三个外部基准测试集成以衡量现实世界的编码 agent 性能。每个基准测试测试不同的 surface：

| 基准测试 | 测试内容 | Harness | 输出格式 |
|---|---|---|---|
| **SWE-bench** | 从 GitHub issues 生成补丁 | CodeWhale 内置（`codewhale swebench`）| `all_preds.jsonl` |
| **Terminal-Bench** | 端到端终端任务（编译、部署、配置）| Harbor 框架适配器 | Harbor 结果 JSON |
| **PinchBench** | 现实世界 agent 任务（日历、邮件、编码、研究）| 通过 OpenClaw 兼容适配器的独立运行器 | PinchBench 结果 JSON |

全部三个都需要 Docker。SWE-bench 和 Terminal-Bench 还需要单独安装官方评估 harness。

## 前置要求

```bash
# Docker（所有基准测试）
docker --version

# Python 3.10+ 配合 uv（Terminal-Bench、PinchBench、SWE-bench eval）
python3 --version
uv --version

# CodeWhale v0.8.53+
codewhale --version

# API key
export DEEPSEEK_API_KEY="sk-..."
```

## SWE-bench

CodeWhale 通过 `codewhale swebench run` 和 `codewhale swebench export` 提供内置 SWE-bench 支持。见 [docs/SWEBENCH.md](SWEBENCH.md) 获取单实例工作流。

### 批量运行

```bash
# 从数据集分割运行所有实例
./scripts/benchmarks/run-swebench.sh \
  --dataset princeton-nlp/SWE-bench_Lite \
  --split test \
  --predictions-path ./results/swebench_preds.jsonl

# 运行单个实例
./scripts/benchmarks/run-swebench.sh \
  --instance-id django__django-12345 \
  --issue-file ./issue.md \
  --predictions-path ./results/swebench_preds.jsonl
```

### 评估

```bash
python -m swebench.harness.run_evaluation \
  --dataset_name princeton-nlp/SWE-bench_Lite \
  --predictions_path ./results/swebench_preds.jsonl \
  --max_workers 1 \
  --run_id codewhale-v0.8.53
```

## Terminal-Bench（通过 Harbor）

Terminal-Bench 在真实终端任务上测试 agent——编译、部署、配置服务器、训练模型。[Harbor 框架](https://github.com/harbor-framework/harbor) 是官方 harness。

CodeWhale 通过 Harbor 适配器插入（`scripts/benchmarks/harbor/codewhale_agent.py`）。

### 设置

```bash
pip install harbor
```

### 运行

```bash
# 通过便捷脚本
./scripts/benchmarks/run-terminal-bench.sh \
  --dataset terminal-bench@2.0 \
  --model deepseek/deepseek-chat \
  --n-concurrent 4

# 或直接用 harbor
harbor run \
  --dataset terminal-bench@2.0 \
  --agent codewhale \
  --model deepseek/deepseek-chat \
  --n-concurrent 4
```

### 自定义 agent 路径

如果适配器不是系统范围安装的，让 Harbor 指向它：

```bash
harbor run \
  --dataset terminal-bench@2.0 \
  --agent scripts.benchmarks.harbor.codewhale_agent:CodeWhaleAgent \
  --model deepseek/deepseek-chat
```

### 比较 CodeWhale 和 Codex

当您需要对同一任务、模型、超时和环境的一个规范化行时，使用配对比较 harness：

```bash
python scripts/benchmarks/cli-compare.py \
  --task prove-plus-comm \
  --model deepseek/deepseek-chat \
  --runs 3
```

harness 在 `benchmark_results/cli-compare-*` 下写入原始 Harbor 日志以及 `summary.json`、`summary.md` 和 `metadata.json`。缺失的指标报告为 JSON `null`，生成的运行目录故意被 git 忽略；只在文档或发布说明中保留策展摘要。

## PinchBench

PinchBench 衡量 agent 在现实世界任务上的表现——调度、邮件分类、代码生成、研究、文件管理。它使用 OpenClaw 作为 agent 运行时。

### 设置

```bash
./scripts/benchmarks/run-pinchbench.sh --install
```

### 运行（MiMo v2.5 Pro——默认）

```bash
# 通过 OpenRouter 的 MiMo v2.5 Pro（默认）
./scripts/benchmarks/run-pinchbench.sh

# 通过直接小米 API 的 MiMo v2.5 Pro
./scripts/benchmarks/run-pinchbench.sh --direct-mimo

# 特定任务
./scripts/benchmarks/run-pinchbench.sh --suite task_calendar,task_stock
```

### 运行（其他模型）

```bash
./scripts/benchmarks/run-pinchbench.sh --model openrouter/deepseek/deepseek-v4-pro
```

### MiMo v2.5 注意事项

PinchBench 默认通过 OpenRouter 路由。MiMo 型号可作为 `openrouter/xiaomi/mimo-v2.5-pro`（Pro）和 `openrouter/xiaomi/mimo-v2.5`（Omni）使用。对于直接小米 API 访问，使用 `--direct-mimo` 并设置 `XIAOMI_MIMO_API_KEY`。

有关完整选项参考，请参见 `scripts/benchmarks/run-pinchbench.sh --help`。

## 可重现性清单

发布基准测试结果时，记录：

- [ ] CodeWhale 版本：`codewhale --version`
- [ ] Git 提交：`git rev-parse HEAD`
- [ ] 模型和 provider（例如 `deepseek/deepseek-chat`）
- [ ] 基准测试数据集和版本
- [ ] Docker 平台（`linux/amd64` vs `linux/arm64`）
- [ ] 工作器并发
- [ ] 时间戳（UTC）
- [ ] 完整结果文件（`all_preds.jsonl`、Harbor 结果目录或 PinchBench 结果 JSON）

## 参考

- SWE-bench：https://github.com/SWE-bench/SWE-bench
- Terminal-Bench：https://github.com/laude-institute/terminal-bench / https://www.tbench.ai
- Harbor：https://github.com/harbor-framework/harbor / https://harborframework.com
- PinchBench：https://github.com/pinchbench/skill / https://pinchbench.com

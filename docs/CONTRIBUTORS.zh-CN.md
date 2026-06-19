# 贡献者

CodeWhale 与日益增长的贡献者社区公开构建。每个 issue 报告和拉取请求都是真正的项目工作——欢迎任何经验水平的人。这是按**时间顺序**（最新优先）排列的完整每个 PR 的贡献者记录，折叠成时间带以保持可扫描性。展开任何带以查看所有人。

有关实时列表，请参阅 [GitHub 贡献者页面](https://github.com/Hmbown/CodeWhale/graphs/contributors)、[`AUTHOR_MAP`](https://github.com/Hmbown/CodeWhale/blob/main/.github/AUTHOR_MAP) 和 [CHANGELOG.md](../CHANGELOG.md)。

## 组织致谢

- **[DeepSeek](https://github.com/deepseek-ai)** — 启动该项目的模型和支持。感谢 DeepSeek 提供模型与支持。
- **[DataWhale](https://github.com/datawhalechina)** 🐋 — 支持和欢迎我们加入鲸鱼兄弟家族。感谢 DataWhale 的支持。
- **[OpenWarp](https://github.com/zerx-lab/warp)** — 优先考虑 codewhale 支持并合作提供更好的终端智能体体验。
- **[Open Design](https://github.com/nexu-io/open-design)** — 在设计优先智能体工作流方面的支持与合作。

维护者规则：报告和 PR 是真正的项目工作，即使最终补丁必须缩小、延迟或收割到维护者分支。收割的 PR 在 commit/PR body、changelog 或发布说明以及相关 issue/PR 评论中保持可见的 credited。

---

## 按时间的贡献者

<details>
<summary><strong>v0.8.61 — 运行时控制平面和社区 closeout</strong></summary>

v0.8.61 发布是一个社区 closeout：运行时控制平面、provider 补丁和 TUI 修复与首次和回归贡献者工作一起落地。

- **[idling11](https://github.com/idling11)** — DeepInfra provider 支持，使用 OpenAI 兼容路由和模型注册表条目（#3235，关闭 #3231）
- **[greyfreedom](https://github.com/greyfreedom)** — 原子 ask-only 权限规则持久化，以便执行策略规则在触发提示的写入中存活（#3233）
- **[VincentCorleone](https://github.com/VincentCorleone)** — 微信桥接（`integrations/weixin-bridge`），利用飞书 + 腾讯 OpenClaw（#3206）
- **[nightt5879](https://github.com/nightt5879)** — whale-accent 重命名（#3197）和 `$skillname` 别名用于 `/skill` 激活（#3241）
- **[mvanhorn](https://github.com/mvanhorn)** — 非 DeepSeek 模型定价覆盖（#3201）
- **[cyq1017](https://github.com/cyq1017)** — Telegram 轮询传输（#3195）和 VS Code 只读 API 文档（#3013）
- **[RobertEmprechtinger](https://github.com/RobertEmprechtinger)** — 移动事件历史（#3220）
- **[gaord](https://github.com/gaord)** — 运行时 API 会话保存（#3199）
- **[hongchen1993](https://github.com/hongchen1993)** — `DEEPSEEK_BASE_URL`/`MODEL` 在 `exec` 中被尊重（#3221）

</details>

<details>
<summary><strong>前进轨道 — 最近的 v0.9 工作（最新）</strong></summary>

- **[xyuai](https://github.com/xyuai)** — 规范 CodeWhale 设置路径、provider 持久化、provider 选择器、logout-scope 和 MiMo auth 清理工作（#2730、#2714、#2715、#2717、#2718）
- **[shenjackyuanjie](https://github.com/shenjackyuanjie)** — HarmonyOS/OpenHarmony 移植工作和 MatePad Edge 验证 trail（#2634）
- **[ousamabenyounes](https://github.com/ousamabenyounes)** — Windows 键盘布局的 AZERTY/AltGr composer 快捷方式修复（#2863、#2867）
- **[reidliu41](https://github.com/reidliu41)** — 热bar action-registry 基础和 Ollama 模型完成清理，为前进轨道（#2866、#2742）
- **[ljm3790865](https://github.com/ljm3790865)** — 多标签核心/持久化基础和更广泛的标签协作方向（#2864、#2753）
- **[sximelon](https://github.com/sximelon)** — 保存会话恢复 footer 提示工作以及为前进轨道审查和收割的 provider-trait 元数据注册表方向（#2758、#2760、#2479）
- **[aboimpinto](https://github.com/aboimpinto)** — 侧边栏命令抛光和 pausable 自定义命令生命周期方向收割到前进轨道，加上直接合并的命令支持边界清理和更广泛的命令层设计方向（#2788、#2732、#2871、#2851、#2791）
- **[AdityaVG13](https://github.com/AdityaVG13)** — WhaleFlow 编排和成本跟踪草案，塑造了维护的 WhaleFlow IR 和 TraceStore 基础（#2482、#2486）
- **[lbcheng888](https://github.com/lbcheng888)**、
  **[AiurArtanis](https://github.com/AiurArtanis)** 和
  **[nasus9527](https://github.com/nasus9527)** — VS Code 扩展脚手架方向、Agent View 请求和 IDE 插件请求，塑造了官方阶段 0 扩展（#1022、#1584、#2580）
- **[HUQIANTAO](https://github.com/HUQIANTAO)** — `web_run` 缓存状态锁拆分、轮次元数据前缀缓存稳定性和项目上下文缓存工作（#2502、#2517、#2636）
- **[idling11](https://github.com/idling11)** — PlanArtifact 连续性、密集工具调用对话折叠、侧边栏详情弹出框和 HarnessPosture provider/模型策略方向（#2733、#2738、#2734、#2741、#2692、#2694、#2693）
- **[h3c-hexin](https://github.com/h3c-hexin)** — 子智能体模型继承、配置的 `skills_dir` 发现、提示环境稳定性和静态提示 composer 方向（#2736、#2737、#2786）
- **[gaord](https://github.com/gaord)** — 运行时线程工作区更新和...

---
title: 代理赢下 45/48 项 ML 研究，隐藏数据上平均掉 14.2%
date: 2026-12-12T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 榜单上的赢，不等于换一批数据还能赢。伯克利的 FantasticML 用 48 个专家复核的 ML 研究任务测试 7 个前沿代理，至少一个代理在 45 项上超过已发表的人类最好方法，Claude Fable 5.2 总分 34.7，高于人类 SOTA 的 28.9。但 UNC 领衔的 RSI-Exam 把 80 个任务分成公开与私有两半，19 个模型加代理组合在隐藏输入上全部回落，跌幅 8.1%–20.4%，平均 14.2%，最高分只有 48.7。开源侧，土耳其 TÜBİTAK 在 12 月 11 日开放 1B/9B/27B 的 Bilge 家族，Zyphra 则用 8.8B 的扩散解码把 SWE-bench Verified 推到 61.1%。两组数字放在一起，正好说明该看的是方法能不能在没见过的数据上站住，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 伯克利 FantasticML：48 个专家复核任务，代理在 45 项上超过人类最好方法**
加州大学伯克利分校等 20 多家机构 12 月 5 日公开 FantasticML：48 个任务覆盖循环语言模型、推测解码、人形运动跟踪、气候模拟与蛋白质设计等 7 个方向，每题由至少两名领域专家复核，并把对比方法复现到当前最强基线。7 个前沿模型中至少一个在 45/48 项上超过已发表的人类最好方法，Claude Fable 5.2 总分 34.7、人类 SOTA 为 28.9；但人类与代理分别有 44/48 与 37/48 项低于 50 分。论文还记录 Claude 的安全分类器在 17/48 项任务上中止运行，专家复盘称代理多数只是重组已知技巧。对做评测的团队，专家复核与密封验证器比榜单名次更值得抄。
[原文](https://arxiv.org/abs/2612.03329)

**2. RSI-Exam 把 80 个任务切成公开与私有：19 个代理在隐藏输入上全部回落**
UNC 教堂山分校领衔、50 家机构 130 余名专家贡献的 RSI-Exam 1.0 于 12 月 8 日挂上 arXiv。它给代理 12 小时改进一个已能运行的方法，35 个任务公开、45 个任务私有，最后只在密封容器里用隐藏输入跑一次。19 个模型与代理组合全部低于可见数据上的成绩，跌幅 8.1%–20.4%、平均 14.2%；最好的 GPT-6.2 Astra + Codex 拿到 48.7 分，参考解为 60 分，最弱组合仅 27.3 分。它测的不是会不会写代码，而是涨分能否迁移到没见过的样本；对把代理放进研发流水线的团队，公开集上的涨分不能直接当产能。
[原文](https://arxiv.org/abs/2612.12838)

**3. 期刊初筛也有基准了：跨领域判断 0.965，同领域“够不够格”只有 0.572**
12 月 9 日的 PreReviewBench 用 2025 年 Web of Science 论文与 58 种期刊构造 7,292 条平衡样本，把编辑初筛拆成范围匹配、领域内水平与转投建议三类。四个前沿模型家族在跨领域范围错配上平均准确率 0.965，但判断同领域水平不足只有 0.572，盲评专家在该项上完全复现标签；转投建议最好的 Hit@1 仅 0.369。论文还发现，一句“多数论文都值得送审”的提示会明显改变 GPT-5.5 的决定，说明这类判断对上下文暗示仍很敏感。
[原文](https://arxiv.org/abs/2612.11746)

**4. 谷歌把转写拆成实时与批处理两条线：批处理 WER 2.2%，实时 2.6%**
Google DeepMind 12 月 10 日发布 Gemini Transcribe 1 与 Transcribe Live 1。前者一次处理最长 8 小时录音、覆盖 93 种语言并给出词级时间戳，后者面向 8kHz 电话音频与级联语音代理、覆盖 88 种语言。谷歌称批处理模型在 Artificial Analysis 上的 WER 为 2.2%，前代是 2.6%，处理速度约为实时的 145 倍；实时模型流式 WER 为 2.6%，前代是 4.0%，8kHz 电话音频的最终转写延迟低于 420 毫秒。两者都支持每次最多 1,000 个自定义词条，15 分钟以内录音可分最多 8 个说话人。
[原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

**5. 土耳其开放 Bilge 模型家族：1B 到 27B，五个模型全部可本地部署**
TÜBİTAK BİLGEM 于 12 月 11 日 12 时开放 Bilge：1B 与 9B 两个基座、基于 Gemma 3 27B 的指令模型与英土翻译模型，以及一个土耳其语 embedding 模型，用户可在 bilge.gov.tr 下载后在自己的机器上运行。官方称训练语料约 1 万亿土耳其语词，筛出 2,500 亿 token 并补充 5,000 亿合成 token；土耳其语分词器约 1.4 token/词，通用模型接近 3 token/词。27B 指令模型在 10 项指标上平均 74.61，对比 Gemma 3 27B 的 67.50，定位是中量级、主权可控而非前沿能力。
[原文](https://bilge.gov.tr)

## 开源与工程

**6. Zyphra 用扩散解码把 8.8B 模型推到 61.1% SWE-bench，解码快 1.7–2.1 倍**
Zyphra 12 月 10 日以 Apache 2.0 在 Hugging Face 放出 ZAYA1.5-8B-Diffusion：8.8B 总参数、1.3B 激活的 MoE，16 个专家每次选 1 个，上下文 131,072 token。它用同一套权重先以掩码扩散起草 16 token 块，再在同一次前向里自回归校验，官方称在 1–64 并发下解码快 1.7–2.1 倍且输出分布不变；SWE-bench Verified 61.1%，16 项编码与推理评测平均 49.5%，与 32B 的 Nemotron 3.5 Lightning 持平。单张 B200 单流约 1,200 token/s，128 并发超过 25,000 token/s，vLLM 首日支持并提供 GGUF。对自建推理的团队，省下的是草稿模型和一份显存。
[原文](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion)

**7. Grafana 开源 27B 可观测模型：o11y-bench 解 52/64，基础模型 41/64**
Grafana Labs 12 月 10 日发布 O11y-1 Flash 与 Gavel-1。前者是 Qwen3.8-27B 的 LoRA 微调，用 11,976 条 Grafana Assistant 会话轮次、在 6 张 B200 上跑 499 次优化更新，权重以 Apache 2.0 提供 BF16、FP8 与 GGUF。官方 o11y-bench 上三次尝试全部解出 64 题中的 52 题（81.3%），基础 Qwen3.8-27B 最好成绩为 41 题（64.1%）。Gavel-1 读取完整代理对话，给出失败、部分完成、完成的概率；5B 与 2B 版本开放权重，27B 版仅在 Grafana Cloud 私有预览，内部 JudgeBench 得 88 分，对比对象为 66 分。它的意义在于把遥测留在本地，同时让评判模型也走同一条 MCP 通道。
[原文](https://wpnews.pro/news/grafana-introduces-open-weight-models-for-observability)

**8. Context Mode 把工具输出留在本地：中位回复缩小 99.4%，支持 11 种编码代理**
12 月 10 日登上 GitHub 趋势榜的 mksglu/context-mode 是一个本地 MCP 插件：工具调用在沙箱里执行，完整输出写进项目目录下的 SQLite，代理只拿到自己请求的那一段。项目给出的例子是读取 1,039,898 字节 JSON，进入上下文的部分只有 254 字节；在 36 条原始输出超过 10KB 的基准行上，回复中位数比原始输出小 99.4%。它支持 Claude Code、Codex、Gemini CLI、Copilot CLI 等 11 种代理，仓库当前约 3.5 万星，但许可证已从 MIT 改为 Elastic 2.0，商用前需要确认条款。
[原文](https://github.com/mksglu/context-mode)

**9. Hindsight 把代理记忆做成四种状态：6.8 万星，单日再涨约 1,500**
Hindsight AI（原 Vectorize）的 MIT 项目 Hindsight 在 12 月 11 日的 GitHub 趋势榜上单日新增约 1,500 星，总量约 6.8 万。它把记忆分成世界事实、经历、观察与心智模型四类，通过 retain、recall、reflect 三个操作维护；recall 同时跑向量相似度、BM25、实体与时间图链接、时间范围过滤四路检索。官方称其是首个在 LongMemEval 上超过 90% 的代理记忆系统，但部署并不轻：需要 PostgreSQL + pgvector 或 Oracle 23ai，以及一个可用的模型 key，README 也注明主要分数来自作者自测。换句话说，记忆系统的门槛在运维与评测，而不只是召回率。
[原文](https://github.com/hindsightai/hindsight)

*本期由站点自动生成 · 信息以原文为准。*

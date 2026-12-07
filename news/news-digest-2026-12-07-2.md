---
title: 昇腾单卡每小时收入 118 元，1.5B 机器人模型跑上 8GB Jetson
date: 2026-12-07T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期把 AI 工程的账本摊开：DeepSeek 开源 DeepInfer 的昇腾实测显示，950DT 单卡每小时收入 117.9 元，约为英伟达 SM100 的 37%，但在 60% 利用率下仍有 79% 毛利率与 11.4 个月回本期。端侧同步压缩，Multiverse 把 3.62B 的 π0.5 压成 1.5B 的 Ash，在 8GB Jetson 上 221 毫秒完成一次决策；Ai2 的 Molmo 3 用 4B/8B 开放权重做 3D 理解，英伟达则把 RNA 模型做到 48.5 亿参数。另一面是运维代价：一张迟到近 10 小时的账单告警，最终变成 7.6 万加元欠款，提醒团队预算告警不等于刹车。哪些数字能当决策依据，正文逐条拆开。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 阿里开放“百慕大”科研系统：MIPLIB 105 题破纪录，FrontierMath 四级全满分**
12 月 4 日，阿里巴巴向全球研究者开放基于千问的“百慕大”科研大模型系统，科学家可提交假设、专业知识和实验数据，并追踪模型的推理与输出。官方称在 MIPLIB 开放难题集上，105 道题取得优于历史记录的解，数量是海外头部模型叠加商业求解器方案的 5 倍以上；FrontierMath 从 Tier 1 到 Tier 4 全部满分，基因组学生物统计公开评测也高于海外最优。系统强调科研人员主导、AI 承担繁重计算，过去两个月已在数学、药物凝聚态、遗传机制与工业优化等场景试用；但上述成绩均为阿里自述，尚待独立复现。
[原文](https://tech.ifeng.com/c/8yaNH1jt3qV)

**2. OpenAI 与 Anthropic 称未发布模型发现加密弱点，后量子迁移提前到 2027 上半年**
12 月 5 日，两家公司发布联合声明，称各自在测试未发布模型时独立发现“保护互联网的部分密码学”存在弱点，问题位于底层数学且一直存在，不影响 NIST 的后量子标准，也不构成对公众的即时威胁。两家已向美国政府报告并配合披露节奏，但没有公布受影响算法、发现方法与时间线；同时把自身系统的后量子迁移从数年缩短到 2027 年上半年，关键系统更早完成。
[原文](https://www.idlen.io/news/openai-anthropic-ai-models-found-cryptography-weaknesses/)

**3. Ai2 开源 Molmo 3：4B/8B 权重读懂 3D，深度评测 83.0 超 Gemini 4 Argon**
12 月 3 日，Allen Institute for AI 以 Apache 2.0 放出 Molmo 3 的 4B 与 8B 两个版本，除图像与视频描述外，还能估计深度、距离、表面朝向和跨视角对应点，并输出点、分割掩码与 3D 框。官方称 8B 在 Depth-Eval 得 83.0，Gemini 4 Argon 为 62.0；3D MVP-Eval 得 66.6，GPT-6 Astra 为 12.3；4B 在七项空间基准平均 64.5，高于 Qwen3.8-27B 的 55.1。训练用了 2,232 万样本与 11 个新数据集，但部分数据仅限研究用途。
[原文](https://huggingface.co/allenai/Molmo3-4B)

**4. Gemini 4 Neon 两周处理 100 万亿 token，Antigravity 日活涨 60%**
12 月 5 日，Google CEO 桑达尔·皮查伊在 X 上称，11 月 18 日发布的 Gemini 4 Neon 在约两周内于 Google API 上累计处理超过 100 万亿 token，达到同一里程碑比此前任何 Google 模型快 50%；Antigravity 的日活用户增长超过 60%，Gemini 4 发布后 Google AI Ultra 付费订阅数翻倍以上，Gemini 应用使用量创历史新高。上述均为公司自述，未给出订阅基数、输入输出 token 拆分或重度用户占比；Neon 支持 100 万 token 上下文，主要面向复杂软件工程与知识工作。
[原文](https://technseo.com/news/gemini-4-neon-100-trillion-api-tokens)

## 开源与工程

**5. 英伟达开源 CodonFM 5B：按密码子读 RNA，同义突变 AUROC 约 0.67**
12 月 1 日，英伟达在 GTC 华盛顿站联合 Arc Institute 发布 CodonFM 5B 与 5B-CDWT，两个 48.5 亿参数的 RNA 编码器按三个核苷酸一个密码子切分，保留同义密码子之间的差异。模型在 1.3 亿条以上、覆盖 2.2 万多个物种的蛋白编码序列上训练，上下文 2,046 个密码子；权重按 NVIDIA Open Model License、代码 Apache-2.0 开放，FP32 权重约 19.4GB，官方建议 40GB 以上显卡。在 12.9 万条 ClinVar 同义变异上，CDWT 版本 AUROC 约 0.67，高于已发表最强基线的约 0.61。
[原文](https://huggingface.co/nvidia/CodonFM-Encodon-5B-v1)

**6. DeepSeek 开源 DeepInfer 昇腾版：单卡每小时收入 117.9 元，为 SM100 的 37%**
12 月 1 日，DeepSeek 以 Apache-2.0 开源生产级推理框架 DeepInfer 的昇腾适配，首批 259 个文件，已在线上承接 V4.1 Flash 流量。昇腾 950DT-PC16 UBL128 在平均输入 98.44K token、缓存命中 97.2% 时，P50 首字 277ms、P90 459ms，单流 137.9 token/s，prefill 26.03K token/s、decode 7.409K token/s；按闲时价格单卡每小时收入 117.9 元，英伟达 SM100 为 318.1 元。伯恩斯坦据此测算，60% 利用率下华为方案毛利率 79%、回本期 11.4 个月，GB200 为 72% 与 18.1 个月；这也是头部模型厂商首次公开带线上数据的国产加速器推理基线，但 KV 缓存、负载均衡等线上组件未开源。
[原文](https://news.aibase.com/zh/news/668473487255815572)

**7. Multiverse 把 3.62B 机器人模型压到 1.5B，8GB Jetson 上 221 毫秒决策**
12 月 4 日，Multiverse Computing 在 Hugging Face 发布 Ash-Droid 与 Ash-Libero，把 Physical Intelligence 的 3.62B π0.5 压到 1.51B 与 1.46B，权重文件从 7.47GB 降到 3.02GB 与 2.92GB，参数减少约 58%–60%。在官方基准中，Ash-Droid 把 MolmoSpaces 成功率从 20.5% 提到 30.8%、RoboLab 从 30.6% 提到 41.8%，Ash-Libero 在 LIBERO-PRO 从 53.7% 提到 58.1%；8GB Jetson Orin Nano Super 上每次决策 221–230ms，原版会因显存不足跑不起来；官方还称推理延迟降低 40%–50%、峰值显存减半。模型对年营收 2,000 万美元以下组织免费，成绩与提升来源仍以厂商自述为主。
[原文](https://digestai.news/story/hugging-face-releases-ash-a-60-smaller-robotics-model-for-edge-devices)

**8. TradingAgents 冲到 12.48 万星：24 小时加 212 星，金融代理按角色分工**
12 月 4 日，开源金融研究框架 TradingAgents 在 GitHub Trending 上单日新增 212 星，总星数达 124,800、forks 23,855。项目以 TypeScript 为主、Apache-2.0 许可，由一个主代理把任务分给股票研究、宏观策略、量化分析与风险等专业代理，再汇总成带来源链接的结论；支持 OpenAI、Anthropic、Tauric 以及 vLLM、Ollama 等自托管模型，提供计划模式与 PDF/Markdown 导出。项目 2024 年 12 月创建，本轮增长更多反映金融代理的社区热度，实盘效果仍需独立验证。
[原文](https://github.com/TauricResearch/TradingAgents)

**9. 20 分钟的 GCP 账单告警迟到 10 小时，7.6 万加元账单进了催收**
12 月 4 日，一位开发者在 r/googlecloud 发帖称，自己为 Vertex AI 设置的 20 分钟成本异常告警实际迟到 9 小时 42 分，期间一个失控的 Gemini 2.5 Flash 循环把账单推到约 7.6 万加元；C$286 预算的 50%、80%、100% 告警均未触发，账户最终被暂停并移交催收。发帖者称已先付 8,600 加元，仍被追 63,896 加元。Google 未确认该个案，但其文档明确“仅告警预算不会限制用量”，新出的 spend cap 才能在数分钟内暂停 Vertex；这也解释了为什么预算提醒不能当刹车。
[原文](https://explainx.ai/blog/google-cloud-vertex-ai-collections-budget-alert-delay-december-2026)

*本期由站点自动生成 · 信息以原文为准。*

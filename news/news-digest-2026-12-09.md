---
title: 560B 开源旗舰落地，Copilot 把模型选择交给路由
date: 2026-12-09T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“把选择权交给系统”。蚂蚁 inclusionAI 12 月 7 日把 Ling-3.2-flash 的 560B 权重以 MIT 放到 Hugging Face，25B 激活、1M 上下文，官方口径下 DeepSWE 从 59.7% 升到 72.1%，但 575GB 的下载和官方建议的八卡配置仍把多数团队挡在门外。Meta 次日把 Muse Ember 1.1 定位成子代理，价格降到每百万输入 0.07 美元，让“大模型规划、小模型跑量”第一次有了清晰账单。工程侧，Copilot Fusion 用逐轮路由把单任务成本压到 Opus 5.5 的三分之一，Interoperable Context 则试图让技能与知识库跨代理搬移。能力之外，成本与可迁移性正在成为新的选型标准，逐条数字与边界都在正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 蚂蚁 Ling-3.2-flash 放开 560B 权重：MIT 许可，25B 激活，1M 上下文**
inclusionAI 12 月 7 日在 Hugging Face 与 ModelScope 放出 Ling-3.2-flash 完整权重，MIT 许可、560B 总参数、每 token 激活 25B，原生支持文本、图像与视频，经 YaRN 扩到 100 万 token 上下文，FP8 检查点约 574.7GB。模型卡称其在 DeepSWE 多步工程任务上从 59.7% 升到 72.1%，OmniDocBench 1.5 拿到 92.1，Artificial Analysis 智能指数从 30 升到 33；但这些都是厂商自报，尚无独立复现，官方建议的八卡节点也说明它更像企业自托管选项，而非工作站模型。
[原文](https://huggingface.co/inclusionAI/Ling-3.2-flash)

**2. Meta 把 Muse Ember 1.1 做成子代理：单任务成本砍到一半**
Meta 12 月 8 日发布 Muse Ember 1.1，明确把它定位成给 Muse Wonder、Muse Spark 打配合的小模型：在 Artificial Analysis 智能指数上以最大推理拿到 40.8，单任务成本约 0.077 美元，而 1.0 是 36.1 分、0.136 美元。API 价格同时降到每百万输入 0.07 美元、输出 0.35 美元，缓存输入 0.002 美元，长上下文不再加价，12 月 15 日前在 Meta Model API、OpenRouter、Vercel 等渠道免费。它支持文本、图像、音频与视频输入，卖点不是单项最强，而是把高频工具调用拆给便宜模型。
[原文](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)

**3. NVIDIA 开放 STRATA：5 公里分辨率跑全球风暴，能耗降约 50 倍**
NVIDIA Research 与劳伦斯伯克利、太平洋西北、劳伦斯利弗莫尔国家实验室在 NeurIPS 2026 展示 STRATA，一个用自回归 Transformer 模仿全球风暴解析大气模拟的模型：约 5 公里分辨率、能稳定跑完 24 小时全球推演，官方称能耗约为传统数值模式的五十分之一。对照是物理模式每模拟一天约需 1 兆瓦时，且常沦为难以反复运行的“英雄任务”。代码、权重和三套训练数据已公开，做法是把地球切成小瓦片学习再拼成全球场；边界同样清楚，目前只验证 24 小时，公里级气候模拟仍是下一步。
[原文](https://developer.nvidia.com/blog/run-global-kilometer-scale-weather-simulations-with-50x-more-energy-efficiency/)

**4. 思科 Decision Model 1 只输出概率：网络代理的每一步先过决策层**
思科 12 月 7 日通过 Model Foundry 在 Cloud Control 开放 Decision Model 1 开发者预览，它不写自由文本，只接受选择、打分与是/否三类问题，返回每个允许答案的概率 JSON，供代理决定调哪个诊断工具、证据是否足够、何时转人工。思科用 7,979 个样本对 TypeSafe 的 Jev 1.14.0 做了五组对比，称四组不落后，其中 RAGTruth 不支持论断识别领先 7.2 个百分点，响应 135 至 239 毫秒；但在 JevBench 一项明显落后，说明它仍是专用件而非通用裁判。
[原文](https://blogs.cisco.com/ai/cisco-decision-model-1-the-decision-plane-for-agenticops)

## 开源与工程

**5. Copilot Fusion 全面开放：逐轮换模型，单任务 4.13 美元登顶编码代理榜**
GitHub 12 月 7 日完整公开 Copilot Fusion 的工程细节，并宣布它进入所有 Copilot 套餐的模型选择器。它不是模型，而是逐轮路由器：简单回合走单模型，中等回合让便宜模型先写、裁判低于 3 分再交给强模型修，难回合让最多三个异家族评审并行挑错。Fusion Max 在 Artificial Analysis Coding Agent Index v2.1 的 17 个代理里以 60 分排第一，单任务均价 4.13 美元、29.8 分钟；Claude Code 配 Opus 5.5 是 58 分、12.61 美元、66 分钟。Terminal-Bench 4.1 上它拿到 71.2%，领先 5.4 个百分点，但优势主要来自这一项，另外两项并未领跑。
[原文](https://aiera.blog/github-copilot-fusion-general-availability-coding-agent-index/)

**6. 四家公司发起 Interoperable Context：技能与知识库可跨代理搬，记忆不搬**
OpenAI、微软、NVIDIA 与 Notion 12 月 7 日发布联名公开信，成立 Interoperable Context 工作组，主张把技能、插件、指令、知识库与文档做成通用格式，在 MCP、AGENTS.md、Agent Skills、Agent Plugins 之上扩展，缺口处再共同补标准。公开信明确把对话历史、记忆、个性化与内部状态排除在外，也没有给出规范草案、时间表或治理架构；Anthropic 与 Google 这两个协议主要推动方均未出现在创始名单。Notion 透露其 MCP 数据流量一年增长约 60 倍，说明代理已经把工作区当知识后端，但“可带走”目前仍只是承诺。
[原文](https://interoperable-context.org)

**7. camelFS 把文件操作搬出虚拟机：70%–85% 的工具调用不再等冷启动**
camelAI 12 月 7 日发布 camelFS，一个 API 优先的版本化文件系统：读写、grep、diff 与回滚直接走 HTTP 和 Durable Object，文件存在 SQLite 与 R2，不占 Linux 容器算力；只有真需要 bash、编译或装包时，才懒挂载只读 FUSE 加可写 tmpfs overlay。团队统计，典型 30 轮编码代理会话里 70%–85% 的调用是纯文件操作，只有 15%–30% 需要内核，因此把存储与计算解耦能省掉大量冷启动。项目以 AGPL-3.0 开源，并用乐观并发控制避免并行子代理互相覆盖。
[原文](https://camelai.com/blog/edit-ai-agent-files-without-booting-a-vm)

**8. SageMaker 上的前缀缓存实测：首字延迟降 96.4%，百万请求成本从 251 降到 62 美元**
AWS 12 月 8 日发布教程，用 AWS SGLang 深度学习容器（SGLang 0.5.19）在 SageMaker AI 的 ml.g5.xlarge 上跑 DeepSeek-R1-Distill-Qwen-7B，验证 RadixAttention 前缀缓存。共享前缀 2,048 token 时，缓存命中把首字延迟从 530.3 毫秒压到 72.6 毫秒，降 86.3%；8,192 token 时从 2,093 毫秒降到 75.9 毫秒，降 96.4%。端到端延迟分别降 29.8% 与 64.6%，吞吐从 1.56 升到 6.26 请求每秒，满负载百万请求成本从 251.17 美元降到 62.48 美元。缓存只省预填充，解码仍要逐 token 付账。
[原文](https://aws.amazon.com/blogs/machine-learning/how-to-use-prompt-caching-for-llms-on-amazon-sagemaker-ai/)

**9. MiniMax 开源 MFlashKV：KV 缓存落到 SSD，768 会话仍守住 14.2 毫秒**
MiniMax 12 月 6 日以 MIT 许可开源 MFlashKV，一个让 GPU 与昇腾直接对 NVMe 读写 4KiB 块的 I/O 引擎，把 M4 稀疏注意力里的冷 KV 块放到 SSD，只在 HBM 留热块与索引，并用 MSA2 提前两层预取。官方在 768 路 M4 会话回放中称，SSD 版本每个输出 token 中位延迟 14.2 毫秒，与全 HBM 持平，吞吐保留 99.3%；在 25 毫秒中位目标下达到 53,800 token/s，比全 HBM 高约 39%。按媒体成本算，HBM 约 220 美元/GB、SSD 约 1.25 美元/GB，但权重与热工作集仍要 HBM，且结果尚未被第三方复现。
[原文](https://github.com/MiniMax-AI/MFlashKV)

*本期由站点自动生成 · 信息以原文为准。*

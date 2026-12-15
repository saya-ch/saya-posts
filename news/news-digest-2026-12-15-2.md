---
title: GPT-6.3 Astra 原生处理音视频，小米 700B 循环模型只涨 0.74% 参数
date: 2026-12-15T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是把感知、记忆与算力账本摊开算。OpenAI 12 月 11 日的 GPT-6.3 Astra 首次原生处理音频与视频，并上线可连续工作超过一天的持久模式，Terminal-Bench 4.1 得 67.3%，API 价格不变。小米同周公开 700B 循环模型 MiMiMo，只多 0.74% 参数就追平增加 38% 参数的深度扩展；谷歌把批量转写压到 2.2% 词错误率，Zyphra 用自推测扩散把解码提速 2.1 倍。工程侧，NVIDIA 的前缀缓存回放、Cloudflare 的独立复核安全审计、Magnitude 的分层推理与 Context Mode 的上下文瘦身，都在回答同一个问题：能力如何落进可复现的账单。想看清每个数字的来路，展开正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. GPT-6.3 Astra 原生处理音视频，持久模式可连续工作超过一天**
OpenAI 12 月 11 日上线 GPT-6.3 Astra：首次把声音直接当 token 处理、视频帧联合编码，并在 Codex 与 Responses API 加入可连续工作数小时甚至超过一天的持久模式；官方称给足 24 小时后，高难数学研究题从 67.3% 升到 78.5%，Terminal-Bench 4.1 为 67.3%。API 价格维持每百万输入 8 美元、输出 40 美元，付费档用量提高到 3 倍；但系统卡显示 Chrome 渲染器漏洞利用成功率从 60% 升到 90%，网络安全仍为 Critical，生物与化学、AI 自我改进被列为 High，能力与监督得一起看。
[原文](https://openai.com/index/introducing-gpt-6-3-astra/)

**2. 小米 MiMiMo 把 700B 循环模型压到只增 0.74% 参数**
小米 LLM-Core 与上海交大 12 月 8 日公开 MiMiMo：在约 700B 的 HySparse2 MoE 上把第 2–23 层跑两遍，两遍只共享路由专家，总参数仅增 0.74%，却追平需增 38% 参数的深度扩展；三项代理基准通过率比不循环高 8.5–20.9 个百分点，生成 token 少 11%–36%，DeepSWE 通过率由 23.0% 升至 44.0%。论文显示，在看过最多 8 次的轨迹上循环版验证损失还低 11%，但目前只有方法、没有权重，团队计划用于下一代 MiMo-V3。
[原文](https://arxiv.org/abs/2612.13385)

**3. 谷歌 Gemini Transcribe 1：8 小时音频、93 种语言、2.2% 词错误率**
谷歌 12 月 10 日推出 Gemini Transcribe 1 与 Live 1：前者一次可处理最长 8 小时、93 种语言的录音，15 分钟内可区分最多 8 位说话人并给出词级时间戳，比 3.5 代快约 30%，Artificial Analysis 词错误率 2.2%。Live 1 面向 8kHz 电话音与实时语音代理，覆盖 88 种语言、流式词错误率 2.6%，两者都支持最多 1,000 个自定义词，已同步进入 Gemini API、企业版、Gemini App 与 YouTube 自动字幕，旧 3.5 代可直接替换。
[原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

**4. Zyphra 开源 ZAYA1.5-8B-Diffusion，用同权重自推测解码提速 2.1 倍**
Zyphra 12 月 10 日开源 ZAYA1.5-8B-Diffusion：8.8B 总参、1.3B 激活的 MoE，用同一套权重在单次前向里以掩码扩散起草 7 个 token、再自回归验证，输出分布与自回归解码一致；官方称解码最高快 2.1 倍、单张 B200 单请求约 1,200 token/s，128 并发下仍维持每秒 2.5 万以上 token。它在 SWE-bench Verified 得 61.1%，16 项编码与代理评测均分 49.5%，131K 上下文、Apache 2.0、vLLM 首日支持；分数与提速均为厂商自测，技术报告尚未发布。
[原文](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)

## 开源与工程

**5. NVIDIA 开源零售助手蓝图：前缀缓存把首 token 时延砍到 602ms**
NVIDIA 12 月 11 日发布零售助手开放蓝图，基于 LangChain Deep Agents 与 Nemotron 3.5 Super VL，用 OpenTelemetry 追踪每次模型调用并回放真实流量：在 4 块 H100 上跑 25 条购物旅程、每轮 880 次调用、约 930 万提示 token 与 12.6 万补全 token，开启前缀缓存后中位首 token 时延从 1,168ms 降到 602ms，吞吐提升 1.4–1.7 倍。Nemotron 3.5 Super VL 混用 Mamba 与注意力层，缓存要同时存 Mamba 状态；蓝图也提醒，生产集群受负载均衡与冷启动影响，实际表现更接近关闭缓存。
[原文](https://developer.nvidia.com/blog/serve-more-shoppers-at-once-scale-your-retail-ai-assistant-with-nvidia-nemotron/)

**6. Cloudflare 重写安全审计技能：盲测 10 个旧漏洞找到 7 个**
Cloudflare 12 月 9 日重发 MIT 许可的 security-audit-skill：把代码拆成小单元交给只读评审，每条发现再由未参与发现的代理独立复核，可在 Claude Code、Codex、OpenCode 等代理里跑，不依赖专用安全模型。它用 10 个已修复的真实漏洞做盲测，一轮找到 7 个、第 8 个的关键部分，漏掉的 2 个都在未读取的第三方库；10 个仓库共花 190 美元，平均每个仓库约 19 美元；Cloudflare 称新版更像 harness 而非 skill，完整审计一个典型服务约花 15–100 美元。
[原文](https://blog.cloudflare.com/new-security-audit-skill)

**7. Magnitude 一周涨 6,710 星，把 MoE 拆到 GPU、内存与 SSD**
Magnitude 在 GitHub 上一周涨 6,710 星、12 月 12 日总数达 18,169，以 Apache 2.0 许可和 Rust 实现，把稀疏 MoE 的共享层与常用专家放显存、次常用放内存、其余放 SSD 并按 token 预取，对外提供 OpenAI 与 Anthropic 兼容接口，可在 Apple Silicon、NVIDIA、AMD、Intel 或纯 CPU 上运行，并提供桌面应用与 CLI。项目自测 0.3.20 版在 64K 上下文下，Qwen4-35B-A3B 于 RTX 5090 达 710 token/s、48GB M4 Pro 达 96 token/s，12 月 11 日已发到 0.3.28；这些速度是厂商基准，换硬件仍需自测。
[原文](https://github.com/magnitudedev/magnitude)

**8. Context Mode 把 99.4% 工具输出挡在上下文之外，但许可证不是开源**
Context Mode 以 4 万 GitHub 星、120 万 npm 下载爬上趋势榜：它把文件读取、命令与网页抓取放进本地沙箱，完整输出写进每项目一个 SQLite 索引，客户端只取所需片段，支持 11 种编码代理。作者在 36 行 10KB 以上输出的基准里给出中位 99.4% 的字节缩减，但这是字节而非 token 口径、也不是账单降幅；一次完整调试会话从 281,261 字节压到 3,266 字节，作者估算约 7 万 token 降到 817 token；许可证是 source-available 的 ELv2，托管 Gateway 另收费。
[原文](https://github.com/mksglu/context-mode)

**9. TileKV 重做 CPU 上的 KV 缓存，vLLM 吞吐最高提升 48.3 倍**
Yonsei 团队 12 月 9 日公开的 TileKV 针对带矩阵引擎的 CPU 重做前缀缓存：让命中请求的注意力计算共享对缓存前缀的读取，把 KV 存成矩阵引擎可直接相乘的 INT8，并按预测读取耗时组织每一步以满足 TPOT 目标；他们在 Intel AMX 的 vLLM 上实现，goodput 最高提升 48.3 倍。这是尚未经同行评议的 arXiv 预印本，收益绑定 CPU 与 AMX，不能直接外推到 GPU 集群。
[原文](https://arxiv.org/abs/2612.12029)

*本期由站点自动生成 · 信息以原文为准。*

---
title: Gemini 智能体免费跑腿，OpenAI Skydive 实时接管 Mac
date: 2026-12-16T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“助手开始直接动手”。谷歌 12 月 14 日把 Gemini 智能体免费推到美国、加拿大、澳大利亚与韩国，能在后台代打电话、用密码管理器登录并用 Google Pay 结账；OpenAI 同一天上线 Skydive，用实时桌面视频与麦克风音频驱动 Mac，官方称响应比旧版快 17–26 倍。研究侧，IBM 把请求编译成可自检的 Python 程序，让 Granite 4.1 3B 在七项指令基准上平均涨 4.7 分；Genmo 的 45B 世界模型在 MolmoSpaces 拿到 59.6% 零样本成功率。工程侧，VoxNexus 把 24M/28M 的流式语音模型塞进 2GB 手机，Fish Audio 则开源 35B-A3B 的实时语音代理。想看清每条边界与原始链接，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Gemini 智能体免费开放四国：后台跑腿，付款前先问你**
谷歌 12 月 14 日把 Gemini 智能体推到美国、加拿大、澳大利亚与韩国，免费覆盖移动端、网页、macOS 与 Windows，新增的 Agent 标签页把提问、计划和后台任务放在同一段连续对话里；它会每天早上汇总日程冲突与未付账单，并可代打电话、用 Google Password Manager 登录、用 Google Pay 在预算内结账，发送消息和付款前会请求语音或一键确认。Gemini Live 同日向 70 多种语言开放并行任务，挂断后仍可继续在后台执行。
[原文](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)

**2. OpenAI Skydive 把 Mac 变成实时语音工作台：响应快 17–26 倍**
OpenAI 12 月 14 日在 ChatGPT macOS 桌面端上线 Skydive，改用整屏实时视频流与麦克风音频，替换过去的“截图—分析—点击”循环，由 GPT-6.1 Terra 边看边操作，可随时打断接管。官方称默认档响应快 17 倍、最快档 26 倍，OSWorld 2.1 单任务从约 11 分钟降到约 2 分钟（人类中位 1.6 小时）；Pro 订阅（除 EEA、英国、瑞士）与全球 Business Premium 可用，Pro 100/200/500 每周约 5/10/25 小时额度，Windows 尚未开放。
[原文](https://openai.com/index/meet-skydive)

**3. IBM 把请求编译成自检程序：Granite 4.1 3B 平均涨 4.7 分，反超直接 8B**
IBM Research 12 月 14 日介绍 ProgInf：生成器用轻量 LoRA 在 Granite 4.1 上写出请求专属 Python 程序，把长度、顺序、表格一致等要求写成检查，执行器用冻结的基座模型回答程序内的模型调用，失败时只重试出错步骤。七个指令遵循基准上，3B 与 8B 平均分分别提高 4.7 和 5.3 分，3B 的 42.1 分超过直接回答的 8B（41.0），8B 到 46.3；作者也承认在 TreB 的 LLM 裁判下分别落后 0.3 与 2.4 分，arXiv 为 2612.08326。
[原文](https://arxiv.org/abs/2612.08326)

**4. Anthropic 给 AI 生产率算账：高暴露行业每小时产出多 20%，工资未见变化**
Anthropic 12 月 15 日发布《Undercurrents》：把 63 个美国行业按 Claude 使用暴露度分组后，高暴露行业自 2022 年底 ChatGPT 发布以来每小时产出增长逾 20%，低暴露行业仅 3%；2025 年以来最暴露四分之一的年生产率增速比其余行业快 6 个百分点。报告给 AI 的“谨慎估计”是每年为美国生产率增速贡献 0.3–1 个百分点，同时明确失业率与工资尚未出现可见变化，并把经济指数数据改为月度发布。
[原文](https://www.anthropic.com/research/economic-index-december-2026-report)

**5. Genmo 用 45B 世界模型直接控机器人：MolmoSpaces 零样本 59.6%**
Genmo 12 月 14 日发布 Mochi 2：45B 稀疏 MoE 视频扩散模型，用 70 多种人类与机器人形态的下一帧预测训练，冻结主干后用轻量头同时做动作、仿真与价值判断；在自测 MolmoSpaces 上零样本成功率 59.6%，比下一名学习策略高 10.1 分，77 个真机任务未用任务专属数据完成，Close-v1 最高 93.1%、Pick-and-Place-NextTo-v2 最低 34.6%。模型可在 1 块 B200 上实时流水线控制、4 块降低延迟，蒸馏带来 24.5 倍加速；不过结果均为 Genmo 自测，WorldJudge 也是内部评测，权重与访问条款尚未公布。
[原文](https://www.marktechpost.com/2026/12/15/genmo-mochi-2-world-model-robot-control/)

## 开源与工程

**6. Fish Audio 开源 Realtime1-Mini：35B-A3B 语音代理，84.9 分排第五**
Fish Audio 12 月 14 日开放 Realtime1-Mini 权重：Thinker 为 35B 总参、3B 激活的 MoE，支持 262K 上下文，直接吃原始通话音频并输出文本或工具调用；ATD 转场检测器每 320 毫秒给出 8 种对话信号，英语结束轮次 F1 为 92.5%。托管端点在 Artificial Analysis Speech-to-Speech v2.1 得 84.9，23 套系统中排第 5、主要实验室旗舰中排第 3，Big Bench Audio 99.7、τ-Voice 2.0 80.7，价格每小时 1.20 美元；权重按社区许可开放，年收入低于 50 万美元可商用，且不含音频解码器，自建仍需接流式 TTS。
[原文](https://fish.audio/blog/fish-audio-realtime1-mini/)

**7. VoxNexus 开源 24M/28M 流式语音模型：0.96 秒延迟，2GB 手机可跑**
VoxNexus 12 月 9 日公开 VoxNexus-ASR-v1：24M 英文与 28M 中文 Zipformer 模型，同一套权重支持 0.96 秒因果流式与离线解码；在 47 个组件、约 1,246 小时的 Open VN 基准上，流式中文 CER 12.76%、英文 WER 13.09%，超过 154M X-ASR、809M Whisper large-v3-turbo 与 4.4B X2Streaming-ASR，离线为 11.35%/11.81%。在 Hugging Face Open ASR 七个公开英文集上，24M 英文模型离线 WER 8.03%，略优于 Whisper large-v3-turbo 的 8.39%；实测覆盖六款零售手机，最低到 2GB 内存的 32 位入门机，Open VN 基准与权重同步开放。
[原文](https://arxiv.org/abs/2612.14803)

**8. 韩国把三个免费 AI 代理铺到全国：电话、短信、电视都能用**
韩国科学技术信息通信部 12 月 15 日 10 时正式开放“AI for All”三项服务：SK 电讯 A.ll、KT EeumCube 与 Kakao Dr.TalkTalk，分别通过电话/短信、短号 100 与 Genie TV、KakaoTalk 触达，基础聊天与公共服务不限量免费，目标覆盖约 5,100 万人口。官方今年提供 512 块 NVIDIA B200，2027 年预算 2,500 亿韩元（约 1.89 亿美元），免费期至少到 2030 年；三家称内部评测达到全球免费 AI 服务约 90% 的水平，但首日部分服务出现约半小时连接错误，公共试用将持续到 12 月 30 日。
[原文](https://en.yna.co.kr/view/AEN20261215001300320)

**9. 一个天气应用的 4,011 次提交：53% 只改测试，1.7% 的 PR 敢不带测试改代码**
开发者 12 月 14 日公布对 Meteogram 的逐提交审计：5 周内从空仓库到两版上架，4,011 次提交里有 1,242 次是合并，剩余 2,769 次中 53% 只改测试、32% 同时改应用与测试、仅 7% 单独改应用代码；1,071 个任务 PR 中只有 1.7% 在没有任何测试改动的情况下改应用代码。应用约 4.7 万行 Swift，测试超过 36 万行，另有 7.9 万行 shell 验收脚本，测试与代码行数比约 10:1；作者称这套“代理工厂”更像 2015 年的开发团队，价值在把测试和审查前置，而非把提交数当成绩。
[原文](https://dev.to/rafalpienkowski/4000-commits-for-a-weather-app-where-the-work-actually-went-compared-with-7-open-source-apps-55bf)

*本期由站点自动生成 · 信息以原文为准。*

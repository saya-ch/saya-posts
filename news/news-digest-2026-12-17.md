---
title: Lyria 4 分段改歌，Kling 4.5 一次生成 45 秒，ProteinMoE 用 28% 参数
date: 2026-12-17T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“把生成变成可编辑的工程”。Google 12 月 15 日放出 Lyria 4，先用带时间戳的歌曲计划再生成音频，支持 45 秒到 5 分钟、48kHz 与分段/分轨修改；Kling 4.5 Preview 把单次视频拉长到 45 秒，并用 480p 草稿压低试错成本。研究侧，ProteinMoE 以 16B 参数、每 token 只激活 28% 的 MoE 设计登上 Nature Methods，DiscoverPhysics 则让 16 个模型去猜 22 个虚构宇宙的物理定律，最好成绩停在 73%。开源与工程端，Hindsight、Omega 与 ARTEX 分别把代理记忆、长时任务和自动化渗透测试做成可自托管项目；GitHub 同期下线 6 个 Copilot 模型，也提醒团队检查工作流里的模型名。想看清每个数字与边界，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Google 发布 Lyria 4：先写带时间戳的歌曲计划，再按段、按轨改歌**
Google DeepMind 12 月 15 日发布 Lyria 4，把音乐生成改成“先规划、再生成、可回改”的流程：模型先拆出 intro、verse、chorus、bridge、outro 等带时间戳的段落，记录 BPM、乐器、风格与歌词，再生成 45 秒到 5 分钟、48kHz 的音频；用户能单独改一个段落、换一件乐器或把歌词翻成六种语言，而不用整首重来。它当天接入 Google Flow Music、Gemini API、AI Studio 与 Gemini app 的 Ultra 档，API 每次请求 0.10 美元，每个输出都带 SynthID 水印。
[原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

**2. Kling 4.5 Preview 把单次视频拉到 45 秒：16,000 token 提示词，480p 草稿先行**
Kling AI 12 月 14 日向付费订阅者开放 Kling 4.5 Preview，单次生成从 4.0 的 30 秒提高到 45 秒，提示词上限翻倍到 16,000 token，支持 21:9 到 9:16 六种画幅、文本/图像输入与 26 种语言对白。新加入的 Draft Mode 先用 480p 试镜头，选定后再渲染 1080p；按公开价目，480p 每秒 0.014 美元、1080p 每秒 0.072 美元，API 与 MCP/CLI 先向部分企业客户开放。
[原文](https://www.newswire.com/newsroom/en/sports-leisure-and-entertainment/kling-ai-launches-kling-4.5-preview-bringing-45-second-video-generation-1553326)

**3. ProteinMoE 登上 Nature Methods：16B 参数每次只激活 28%，算力降 67.7%**
12 月 15 日在线发表于 Nature Methods 的 ProteinMoE 是一个 16B 参数的稀疏专家蛋白质语言模型，训练语料为 UniRef90 与 ColabFoldDB 的 1.2 万亿个氨基酸，每个 token 只从 8 个专家里取 2 个、激活约 28% 参数，使计算量比同规模稠密模型低 67.7%、最高快 3 倍。作者报告它在突变效应预测、蛋白质性质预测与从头序列设计等 2,829 项任务上达到当时最佳，并把权重放到 Hugging Face；专家分工还提供了按生物尺度解释模型行为的入口。
[原文](https://doi.org/10.1038/s41592-026-03410-5)

**4. DiscoverPhysics 让 16 个模型猜 22 个虚构宇宙：最强也只过 73%**
Flatiron Institute、NYU 与普林斯顿团队 12 月 15 日公布最新榜单的 DiscoverPhysics 让模型在 22 个由 N 体模拟器生成的“异世界”里设计实验、读轨迹、提交自然语言解释和 Python 定律实现；这些世界改动了引力、加入隐藏粒子或让相互作用随时间变化。16 个模型里，最强代理只通过约 73% 的世界，Claude Fable 5 与 Opus 5.5 在 pass@5 口径下各解出 16/22，开放模型明显落后，失败集中在必须挖出隐藏结构的世界。评测同时卡轨迹误差低于 0.1 与解释分不低于 0.9，提醒“预测对”不等于“讲得对”。
[原文](https://arxiv.org/abs/2605.26087)

**5. OpenAI 让 GPT-6 Cyber 在运行中改写漏洞利用：NGINX 测试每次拿到代码执行**
OpenAI 12 月 15 日发布 Dave Aitel 撰写的“dynamic weird machine programming”研究：面对 NGINX HTTP/2 的堆溢出 CVE-2026-123007，固定脚本在负载较高的 Rocky Linux 测试机上每次中止，而 GPT-6 Cyber 在运行中读取泄漏的堆内存、对照源码改写下一位动作，在作者观察到的每次测试中都拿到代码执行。F5 已在 NGINX Open Source 1.31.9 与 1.30.7 修复该漏洞，CVSS 4.0 评分 9.2；OpenAI 未公布测试次数，外部也尚未复现。
[原文](https://openai.com/index/dynamic-weird-machine-programming/)

## 开源与工程

**6. Hindsight 把代理记忆做成“会学习”的 MIT 项目：69.1k 星，v1.3.1**
Hindsight 在 12 月 10 日冲到 GitHub Trending 第 4，项目当时约 69.1k 星、MIT 协议，最新版本 v1.3.1；它把记忆分成世界事实与代理经历，先抽取实体、时间与关系，再在后台把相关事实合并成带引用和证据计数的 observations，最后沉淀为会随新证据重写的 mental models。检索并行走语义向量、BM25、实体图和时间范围四条路径，再用 RRF 与 cross-encoder 重排；可跑成 Docker 服务、嵌入式 Python 包或托管服务，数据库使用 PostgreSQL + pgvector。
[原文](https://github.com/hindsightai/hindsight)

**7. Omega 用 6 天拿到约 1k 星：Apache 2.0 的长时多代理运行时**
Future AGI 12 月 10 日开源的 Omega 是一个 Apache-2.0、TypeScript 的长时任务代理框架，v1.0.1 与 npm 包 @future-agi/omega-core 1.3.0 在 12 月中陆续发布，仓库 6 天内约 1k 星。它把任务拆成并行的分级任务树，用磁盘账本保存状态以便崩溃续跑，给团队设统一预算和 operator gate，并支持 A2A 协议；内置的 Omega Memory 宣称不依赖向量库、可跨 1000 万 token 记忆，公司自测把 BFCL v4 从 69.38% 提到 81.87%，仍需第三方复现。
[原文](https://github.com/future-agi/omega)

**8. ARTEX 一天涨 1,501 星：38.7k 星的多代理渗透测试平台**
BaaRai/ARTEX 12 月 12 日在 GitHub Trending 一天增加 1,501 星，总星数到 38.7k、fork 约 1.4 万，采用 AGPL-3.0、Go 编写的单二进制加嵌入式 Next.js 界面。它让 planner 把目标拆成 intent，worker 在一次性 Docker 容器里调用 nmap、nuclei、httpx、ffuf、sqlmap 等真实工具，再把每个发现与捕获到的 HTTP 请求/响应绑定；系统自身不带模型，可接 Anthropic、OpenAI、Ollama 或兼容端点，并强制范围规则、审批门和预算。
[原文](https://github.com/BaaRai/ARTEX)

**9. LangBot 一周涨约 5,000 星：一个 Apache 2.0 代码库接管 10+ 聊天平台**
LangBot 12 月 16 日走到 25,053 星、当周增加约 5,036 星，采用 Apache-2.0、Python 3.11+，最新版本 v4.12.2（12 月 12 日）。项目把模型接到 Discord、Slack、Telegram、LINE、微信/企业微信、飞书、钉钉、QQ 等十余个消息平台，用同一套 Web 面板管理 bot、处理器与知识库；4.12.0 加入 beta 的可视化 Workflows 和定时任务，支持 MCP、RAG，并可接 Dify、Coze、n8n、Langflow。对需要跨平台部署机器人的团队，它省掉的是每个平台重复写适配层。
[原文](https://github.com/langbot-app/LangBot)

**10. GitHub Copilot 12 月 14 日下线 6 个模型：Kimi K3 暂无指定替代**
GitHub 11 月 13 日公告、12 月 14 日执行：Claude Fable 5、Claude Haiku 4.5、Gemini 3.8 Flash、Gemini 4 Argon、Grok 4.6 与 Kimi K3 从 Copilot Chat、inline edits、ask/agent 模式与代码补全中同时移除。官方给出的替代依次是 Fable 5.2、Haiku 5.5、Gemini 4 Hydrogen、Gemini 4 Carbon、Grok 4.7，Kimi K3 仍标“待公布”；Haiku 4.5 对年度个人订阅者保留，企业版若关掉默认启用则要手动在模型策略里放行替代项。
[原文](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)

*本期由站点自动生成 · 信息以原文为准。*

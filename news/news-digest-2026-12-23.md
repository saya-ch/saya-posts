---
title: Claude Opus 5.6 登顶 AA 榜，Kimi 首个 Flash 上线，OpenHands 易主
date: 2026-12-23T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期最值得对比的是三家前沿实验室同一天的定价与能力取舍。Anthropic 把 Opus 5.6 和 Sonnet 5.6 维持原价，Opus 5.6 以 65 分登顶 AA 智能指数，Sonnet 5.6 直接成为免费档默认模型。OpenAI 把 GPT-6.2 Cyber 交给受限的 Daybreak Red 客户，在 ExploitBench Plus 上拿到 82.7% 的任意代码执行率。开源侧，Kimi K3.2 Flash 用 1M 上下文和每百万 token 0.30/1.20 美元的价格切入高频任务，太初 4B 具身模型以不到一半参数跑出 71.06 的 14 项均值，micro1 则以逾 1 亿美元收购 OpenHands。模型价格、权重开放与代理数据闭环同时变化，逐条核对数字与边界后，点击正文查看全部 10 条精选。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Claude Opus 5.6 与 Sonnet 5.6 原价上线，Opus 登顶 AA 智能指数**
Anthropic 于 12 月 21 日发布 Opus 5.6 与 Sonnet 5.6，API 价格维持每百万 token 4/20 美元和 2/10 美元，Sonnet 5.6 成为 claude.ai 免费档默认模型，其价格只有 Opus 的一半，两款均支持 1M 上下文并在 Claude Duet 中同步上线。官方称 Opus 5.6 在 AA 智能指数 v5.1 拿到 65 分，高于 GPT-6.3 Astra 的 61 分，FrontierCode 2.0 与 Terminal-Bench 4.1 分别为 57.6% 和 73.0%，生物、密码学与预训练研究请求会被路由到旧模型，同时新增 Claude 3D Builds，让团队在预算不变的前提下完成换代。
[原文](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

**2. OpenAI 放出 GPT-6.2 Cyber，ExploitBench Plus 任意代码执行率 82.7%**
OpenAI 12 月 21 日推出面向漏洞研究、二进制分析与补丁验证的 GPT-6.2 Cyber，先向 Daybreak Red 精选客户开放，并可通过 Amazon Bedrock 调用，Daybreak Blue 也扩大了对 GPT-6 Astra 与 GPT-6.1 Sol 的测试邀请。官方称其在 ExploitBench Plus 上取得 82.7% 的任意代码执行率，高于 Gemini Titanium 的 63.5% 与 Mythos 5.2 的 36.5%，输出 token 用量不到后者的五分之一，Daybreak Red 同时获得拒绝率更低的 GPT-6.3 Astra，且模型能直接分析并修补编译后的二进制与固件。
[原文](https://openai.com/index/introducing-gpt-6-2-cyber/)

**3. Kimi K3.2 Flash 上线：1M 上下文，缓存输入降价 98%**
Moonshot 12 月 22 日发布 Kimi 家族首个 Flash 模型 K3.2 Flash，保留 1M token 上下文并原生支持图像与视频输入，已进入 Kimi Work、Kimi Code、Kimi.ai 与 Kimi App，官方同时承认它在最难任务上仍弱于 K3.1 Pro，并称这是首个面向日常工作的轻量模型。计划 API 定价为每百万输入 0.30 美元、输出 1.20 美元，缓存命中输入 0.006 美元，较未缓存降低 98%，AA 智能指数 43 分与 K3.1 Pro 持平，权重将在数周内开放，对高频代理与文档处理，缓存价格比标价更关键。
[原文](https://www.kimi.ai/blog/kimi-k3-2-flash)

**4. 太初开源 ZDTaichu5.1-4B，14 项基准均值 71.06 反超 9B 前代**
太初 AI 12 月 21 日开源 4B 多模态具身模型 ZDTaichu5.1-4B，采用 Qwen3.5-4B 语言解码器与 C-RADIOv4-H 视觉编码器，输出结构化计划与可执行 Python 机器人控制代码，模型卡显示它在 14 项任务中 13 项胜过 Qwen3.5-4B。模型卡报告 14 项基准均值 71.06，高于前代 9B 的 69.36 与同规模 Qwen3.5-4B 的 62.13，空间与具身 7 项平均领先 15.63 分，LIBERO-PRO 与 RoboTwin 2.0 分别达到 85.00% 和 64.00%，权重、训练代码与数据集已开放，RoboDojo 专用权重未开源。
[原文](https://huggingface.co/TaichuAI/ZDTaichu5.1-4B)

**5. 推荐系统论文：只改交互历史格式，Recall@400 最高涨 69.6%**
12 月 16 日上传的 arXiv 论文固定模型、语义 ID 与训练配方，只调整用户交互历史的序列化格式，在信息流推荐上把精确 Recall@400 最多拉高 69.6%（图片）与 32.7%（视频）。作者总结出近期性 token、媒体类型与逐动作标注等五项结论，并发现只监督新交互还能再提升 34.3%，据此提出“先修输入结构、再扩规模”的假设，说明格式本身就能改变召回上限，且这一效应在图片与视频两类信息流上都成立。
[原文](https://arxiv.org/abs/2612.27648)

## 开源与工程

**6. micro1 以逾 1 亿美元收购 OpenHands，开源代理团队并入数据公司**
训练数据公司 micro1 12 月 21 日宣布收购开源代理平台 OpenHands，交易含留任方案价值超过 1 亿美元，约 25 名团队成员随创始人 Robert Brennan 与 Graham Neubig 加入，双方未公布交割完成日期。OpenHands 拥有逾 9.5 万 GitHub 星标和 6000 万次下载，此前累计融资约 2340 万美元，收购后仍保持开源，micro1 计划把真实任务中的代理轨迹用于前沿模型训练。
[原文](https://www.micro1.ai/blog/micro1-acquires-openhands)

**7. 谷歌开源 GNM：729 个面部关键点，单日涨 1,240 星**
Google 在 GitHub 以 Apache-2.0 开源 GNM 参数化人体模型与感知栈，GNM Head 已可用、GNM Body 处于预览，支持 NumPy、JAX、PyTorch 与 TensorFlow，头部模型把身份、表情与姿态拆成独立控制，项目以人类基因组命名，目标是做数字人的参数化底座。其预测栈可从单张图片或单目视频拟合 729 个面部关键点并输出 68 个 OpenXR 表情 blendshape，12 月 21 日登上 GitHub Trending 榜首，累计 4,242 星、单日新增 1,240 星。
[原文](https://github.com/google/GNM)

**8. antirez 的 ds4 冲上趋势榜：C 引擎本地跑 DeepSeek V4**
Redis 作者 Salvatore Sanfilippo 的 MIT 许可 C 语言推理引擎 ds4（DwarfStar）在 12 月 21 日登上 GitHub Trending，累计 25,047 星、单日新增 202 星。项目面向 DeepSeek V4 Flash、V4 PRO 与 GLM 5.x，支持 Metal、CUDA 与 ROCm，并可在内存不足时把权重流式放到 SSD，定位是少而精的本地推理路径而非通用 GGUF 运行器，README 仍标注 beta 质量。
[原文](https://github.com/antirez/ds4)

**9. Rust 编码代理 jcode：单会话约 28 MB 内存，14 毫秒冷启动**
Rust 编写的终端编码代理 harness jcode 在 12 月 21 日以 23,060 星、单日新增 180 星进入 GitHub Trending，采用 MIT 许可。项目主打多会话密度，单会话常驻内存约 27.8 MB、冷启动约 14 毫秒，提供同仓库多代理 swarm 模式、语义向量记忆与 20 多个模型提供方接入，把每轮对话嵌入成语义向量后按余弦相似度自动召回。
[原文](https://github.com/1jehuang/jcode)

**10. knolo-core 把代理知识打成可校验镜像，7 天涨 891 星**
HiveForensics-AI 的 knolo-core 在 12 月 20 日至 21 日冲到 GitHub Trending 第 2，累计 1,090 星、7 天新增 891 星，采用 Apache-2.0 许可。它把来源、主张与元数据打包成可移植 Knowledge Image，用 SHA-256 摘要固定后经 MCP 在本地挂载，查询返回完整性收据与状态根，不需要向量数据库，项目强调收据只证明字节与清单一致，不代表主张为真。
[原文](https://github.com/HiveForensics-AI/knolo-core)

*本期由站点自动生成 · 信息以原文为准。*

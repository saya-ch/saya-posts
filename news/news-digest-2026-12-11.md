---
title: GPT-5.2 拿下 GDPval 七成，开源 Kimi 追平网攻靶场，Qwen4 撑起 1M 上下文
date: 2026-12-11T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“能力开始按场景重新计价”。OpenAI 12 月 11 日放出 GPT-5.2 三档模型，Thinking 在覆盖 44 个职业的 GDPval 上拿到 70.9% 的胜或平率，比 GPT-5 的 38.8% 接近翻倍，SWE-Bench Pro 与 GPQA Diamond 也同步抬升。开源侧，Kimi K3.1 Pro 在英国 AISI 的 23 步网攻靶场里 10 次攻破 3 次，追平 6 月的 Claude Mythos 5，且无需越狱；Qwen4-35B-A3B 用 3.8B 激活参数撑起 1M 上下文。另有 Cohere 的 2B 语音模型、Niantic 的 15 倍速建图与 IBM 减参 30%–50% 的层设计。如果说上一轮比的是参数和榜单，这一期更像在看谁能把能力装进具体工作流，并为专业交付、语音转写、空间建图与本地推理各标出一条可核算的成本线。哪些数字能直接用作选型依据，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. GPT-5.2 三档同发：GDPval 胜或平率 70.9%，首次压过 44 个职业的人类专家**
OpenAI 12 月 11 日发布 GPT-5.2 Instant、Thinking、Pro 三档，Thinking 在覆盖 44 个职业的 GDPval 上拿到 70.9% 的胜或平率，GPT-5 为 38.8%；SWE-Bench Pro 55.6%、SWE-bench Verified 80.0%、GPQA Diamond 92.4%、ARC-AGI-2 52.9%。付费 ChatGPT 用户先上线，API 同日向全部开发者开放。官方把这一代定位为专业工作与长时程代理，三档分别覆盖日常问答、复杂推理与高精度任务。
[原文](https://openai.com/index/introducing-gpt-5-2/)

**2. Cohere 把语音模型压到 450M：2B 版英文 WER 4.39%，Apache 2.0 开放权重**
12 月 7 日，Cohere 发布 Transcribe 2 与 Transcribe 2 Nano，参数分别为 2B 与 450M，均以 Apache 2.0 开放权重，覆盖 14 种语言并加入词级时间戳、自动语种识别与 verbatim/clean 两种转写模式。官方称 2B 版在 Hugging Face Open ASR 七个公开英文集上平均 WER 4.39%，较 3 月版本的 6.26% 降 1.87 个百分点；Nano 为 5.22%，bf16 权重约 0.93GB。两款模型都可本地、私有云或 Cohere API 运行，权重已在 Hugging Face 上架。
[原文](https://cohere.com/blog/transcribe-2)

**3. Niantic 的 Vega 把建图提速 15 倍：17 厘米定位，周末重建 150 亿高斯旧金山**
Niantic Spatial 12 月 8 日发布面向物理 AI 的基础模型 Vega，输入手机视频、360 全景、无人机与激光雷达，输出带真实尺度的 3D 高斯与神经地图。官方称平均比上一代管线快约 15 倍：1 分钟全景视频约 1 分钟处理完，25 英亩无人机测绘不到 2 分钟；单张 RTX PRO 6000 上 1,359 张图像耗时 2 分 47 秒。定位平均误差 17 厘米，无先验单图重定位 0.29 米，城市级重建快 500 倍。Vega 的差异在“记录”而非“想象”：输出是可测量的神经地图，机器人可在 GPS 退化时用它定位。
[原文](https://www.nianticspatial.com/blog/vega)

**4. 开源 Kimi 在网攻靶场追平 Claude Mythos 5：10 次成功 3 次，单次约 42 美元**
英国 AI 安全研究院 12 月 8 日公布三套加固靶场结果：Moonshot 的开放权重 Kimi K3.1 Pro 在 23 步的 Doing Life 中 10 次完整攻破 3 次，Claude Mythos 5 为 2 次，平均推进到第 20 与第 19 步；更难的 Doing Life Advanced 中 Kimi 成功 1 次，Mythos 5 最好到第 21 步。两者都没攻破无预设路径的 Zero Energy。Kimi 未拒绝任何任务、无需越狱，单次成功约 42 美元。AISI 强调 Mythos 5 只是 6 月的闭源前沿，靶场也没有真人防守。它的结论更像能力门槛提示：开放权重与闭源前沿的网攻差距仍在 4–7 个月，但 6 月的能力已经可被任何人下载。
[原文](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)

**5. 9 个模型都读不懂“生活事件”：隐含偏好更新只有 2.2%–13.3%，人类为 93.3%**
arXiv 12 月 7 日论文 2612.06323 把“事件到偏好”的推断与普通记忆检索拆开，测试 9 个模型、27,720 条样本：用户明说偏好变了时模型几乎全对，但只通过搬家、受伤等生活事件暗示时，准确率跌到 2.2%–13.3%，低于抛硬币；人类标注者为 93.3%，在无歧义子集仍有 90.0%。论文指出这不是长上下文检索问题，增加测试时计算也补不上，生产代理需要显式的偏好覆盖逻辑或确认流程。对做个人助理的团队，这比“上下文再长一点”更值得优先修：检索能找回事件，却不一定改写偏好状态。
[原文](https://arxiv.org/abs/2612.06323)

## 开源与工程

**6. Qwen4-35B-A3B 开源：3.8B 激活撑起 1M 上下文，Apache 2.0 当日进 llama.cpp**
阿里 Qwen 团队 12 月 4 日在 Hugging Face 放出 Qwen4-35B-A3B，约 35B 主参数、每 token 激活约 3.8B，另有约 20.5B 的逐层 n-gram 嵌入，合计约 56B；256 个路由专家每次选 8 个加 1 个共享专家，原生支持文本、图像、视频与 1,048,576 token 上下文，许可证为 Apache 2.0。发布当天 transformers、llama.cpp、vLLM、SGLang、MLX 均给出支持，BF16、FP8、GGUF 权重同步上线；有实测在 48GB M4 Pro 上以约 24GB 内存跑到 63.2 tok/s。对想本地部署的团队，真正的门槛不是 35B 这个数字，而是 20.5B 的嵌入表与量化后的实际内存。
[原文](https://huggingface.co/blog/qwen4)

**7. 谷歌把“分类”从生成里拆出来：单次前向快 3.8–5.5 倍，APK 里 0MB 权重**
12 月 8 日，Google 在 AI Edge Gallery 上线结构化决策：模型不再逐 token 生成文本或 JSON，而是一次前向给 Boolean、Choice、Score 三类选项打分，并返回校准过的概率。官方称比多 token 生成快 3.8–5.5 倍、能耗低 50% 以上；Android 侧走 ML Kit GenAI Decisions API（Alpha），由 AICore 调 Gemini Nano，APK 不打包模型权重；跨平台侧用 MediaPipe Decision Maker，支持 iOS、桌面、Web、Python 与 Flutter。这套接口适合把“要不要调用云端模型”变成一个本地可判定的门控，而不是让模型先写一段解释。
[原文](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)

**8. IBM 开源 CoFrNets：用连分数层替换 FFN，参数少 30%–50%**
IBM Research 12 月 4 日以 Apache 2.0 为主许可开源 CoFrNets，PyTorch 包可直接替换 Transformer 的前馈层；其带门控、非扩张的变体在 GPT-2 XL（1.5B）与 Llama 3（3.2B）上报告“性能相当或更好、参数少 30%–50%”。关键改动是把除法重写为对数与指数，省掉此前深层连分数网络所需的逐层增量训练。作者也说明结果仍属实验室规模，尚未在大模型与独立复现中验证。替换前最好先在自有任务上做一次消融，确认省下的参数没有换走精度。
[原文](https://github.com/IBM/CoFrNets)

**9. 本周 GitHub 把票投给“本地跑得动”：LLM 仓库 7 天涨 10.4 万星**
Upstar 统计 12 月 4–10 日 511 个 LLM 仓库合计新增 103,661 星，环比多 14%；本地推理方向更猛，132 个 local-llm 仓库新增 40,464 星、环比增 68%。单项目看，magnitude 一周 +6,099 星（总计 15.7k），把模型拆到 GPU、内存与 SSD 上跑；Strata 一周 +9,090 星（总计 59.4k），主打消费级硬件一键安装；带内建检索的 moss 一周 +2,561 星（总计 3.8k）。这组数据也解释了为什么 Qwen4 的内存实测会被反复转发：大家关心的已不是榜单，而是能不能在自己机器上跑完一个完整任务。
[原文](https://upstar.dev/t/llm)

*本期由站点自动生成 · 信息以原文为准。*

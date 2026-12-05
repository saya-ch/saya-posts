---
title: SGLang 1.0 换掉网关，多模型闭环被证明会语义收窄
date: 2026-12-05T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期把镜头对准“系统怎么变稳”，而不是又发了多大的模型。SGLang 1.0 合并 1,835 个 PR，用 Rust 写的 sgl-router 取代旧网关，DeepSeek-V4.1-Flash 在 GB300 上每卡吞吐最多提升 59%；llama.cpp 1.1.1 则把 Qwen4-35B-A3B 与 1.1T 的 Ergo 接进本地推理，并补上后台 shell 任务。研究侧有两个不太乐观的数字：Nature Machine Intelligence 发现多模型闭环在 200 到 1,000 轮内语义持续收窄，13 种干预都没能可靠逆转；SealKV 把 2 bit KV 缓存压到 6.6 倍，64K 上下文解码最高快 3.44 倍。工具链还在向前跑，但“多智能体自动产生多样性”这个假设，正被大规模实验正面质疑。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 多模型闭环跑到 1,000 轮：词面越来越花，语义却持续收窄**
《Nature Machine Intelligence》12 月 1 日刊出芝加哥大学团队的闭环实验：让 DeepSeek-V3、GPT-4-mini、GPT-5.6 Luna 与 Phi-4 组成多方对话，连跑 200 到 1,000 轮后，累计词面多样性一路上升，但同一轮内的语义多样性在早期冲高后持续收窄，跨运行的表征也越来越像。团队测试了温度、提示词、记忆、智能体数量、激活引导与强化学习等 13 种干预，没有一种能可靠恢复语义多样性；第 200 轮时尾部 token 存活率降到 0.17，机制分析指向自回归生成的固有性质，而不只是对齐或从众偏好。复现代码以 MIT 协议公开。
[原文](https://www.nature.com/articles/s42256-026-01345-2)

**2. SealKV 把 KV 缓存压到 2 bit：显存省 6.6 倍，解码最高快 3.44 倍**
12 月 1 日挂上 arXiv 的 SealKV 把网格编码量化搬进持续增长的 KV 缓存：量化以“密封块”为单位，等块内 token 到齐后只编码一次，从而把最新 token 与编码解耦，并减掉旋转无法消除的逐通道偏移。它在 2 bit 下把 KV 显存压到 6.6 倍，Qwen3-14B 上只掉 0.37 分，3 bit 及以上基本无损；接进 vLLM 后，64K 上下文的峰值解码吞吐是 BF16 的 2.81 倍（4 bit）与 3.44 倍（2 bit），且不需要离线校准。
[原文](https://arxiv.org/abs/2612.02036)

**3. Mistral 开源 1.24B 多模态嵌入：图像、16 帧视频与长文本同处一个向量空间**
11 月 30 日，Mistral 放出首个开放权重多模态嵌入模型 Mistral Multimodal Embed（内部代号 Clipstral）：1.24B 参数由 409M 视觉塔、50M 视频时序编码器与 783M 文本塔组成，把原生分辨率图像、16 帧视频与任意长度多语言文本映射到同一个 1,024 维空间，权重与推理代码以 Apache 2.0 挂在 Hugging Face。官方在 14 个开放编码器、37 个基准的统一口径下称其在 4B 以下取得最强的图像与视频检索，XM3600 的 36 语种 R@1 为 59.7，单张 H100 或 H200 即可部署。它把检索、零样本分类与去重都化成最近邻查询，适合不能把素材传出内网的团队。
[原文](https://mistral.ai/news/mistral-multimodal-embed)

**4. 把序列长度当可训练属性：2 倍压缩接近无损，1M 上下文预填充接近 X²**
同一天提交的《Shorter Sequences, Faster Models》提出把“序列长度”当成可训练属性：在嵌入层与 Transformer 主干之间加一个归一化投影模块，让模型原生在压缩后的序列上预训练与自回归解码。作者用覆盖每个解码状态的训练构造消除训练-推理错配，除压缩倍率 X 外不需要新超参；79M 到 537M 的对照实验中，2 倍压缩在 537M 上接近无损，1M 上下文时预填充加速接近 X²，并能与 GQA 相乘叠加，且不需要新推理内核。论文把压缩后的 token 视为新的建模单位，称质量会随模型增大而逼近原序列。
[原文](https://arxiv.org/abs/2612.02368)

## 开源与工程

**5. SGLang 1.0 正式版：1,835 个 PR 收进稳定线，Rust 路由取代旧网关**
12 月 4 日，SGLang 发布 v1.0.0，把 0.5 时代 1,835 个 PR、418 位贡献者收进首个稳定线：Rust 写的 sgl-router 0.1.0 取代并移除 sgl-model-gateway，实验性 Rust 前端 sglang-server 覆盖 OpenAI chat/completions、/v1/responses 与 Anthropic Messages 等路由。官方称 DeepSeek-V4.1-Flash 在 GB300 的 PD 分离部署下每卡吞吐最多提升 59%，同时新增 Kimi-K3.1-Pro、ERNIE-5.5-Flash 等 12 个模型与寒武纪 MLU 支持；管理接口改为必须提供 --admin-api-key，0.5 的废弃 flag 会直接拒绝启动。升级并非无痛：旧的 --disable-cuda-graph 被拆成解码与预填充两个开关，环境变量取值非法也会在启动时直接报错。
[原文](https://www.lmsys.org/blog/2026-12-04-sglang-v1)

**6. llama.cpp 1.1.1：一次接入 Qwen4-35B-A3B 与 1.1T 的 Ergo**
llama.cpp 在 12 月 4 日发布 v1.1.1，一次接入 Qwen4-35B-A3B、亚马逊 1.1T MoE 的 Ergo（MXFP4 转换）、Apertus v1.5 的 8B/70B 文本、MiniCPM5 MoE 与 Inkling-2-Mini 的 DFlash2 草稿头，底层 ggml 同步升到 1.2.0，为 FP8 与 NVFP4 量化矩阵乘、FlashAttention sinks 补上接口。服务端新增 shell 工具的后台任务与 /tools/tasks 路由，可把正在跑的命令转后台、读输出再停掉；CORS 多源、温度 0 下的 checkpoint 重放与 SWA cell 复用等长期问题也在这一版修掉。
[原文](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1)

**7. OpenClaw 12.2：长会话顶出上下文时，先摘要旧对话而不丢待发消息**
OpenClaw 12 月 3 日发布 v2026.12.2，规模是 65 个 PR、43 个直接提交与 38 位贡献者，重点不在新功能而在“长会话别断”：当历史把请求顶出上下文时，它可以把更多旧对话摘要掉而不丢待发消息，并在模型路由与前缀不变时复用上次测得的请求大小，减少开轮时的误报溢出。更新侧修了 Windows 就地升级把启动项误认成第二个 Gateway、macOS 升级后旧 Gateway 残留等问题；就地升级至少需要 1.4 GB 空闲空间，同时扩展了 Gemini、MiniMax、Z.AI 与 Antigravity 的模型和媒体支持。
[原文](https://docs.openclaw.ai/releases/2026.12.2)

**8. AG2 1.4.0：OpenAI 默认改走 Responses API，ACP 终端权限真正生效**
AG2 11 月 29 日发布 1.4.0，是一次带破坏性变更的整理：OpenAIConfig 默认切到 Responses API 且请求默认 store=True，想继续用 Chat Completions 要显式换成 OpenAICompletionsConfig；Anthropic 集成要求 anthropic>=2,<3 并移除 temperature、top_p 与 top_k，Gemini 要求 google-genai>=3.2。Agent(assembly=...)、Agent(knowledge=...) 与 TaskConfig 等旧入口被移除，改为 assembler 中间件、KnowledgePlugin 与 Agent.as_tool()。安全侧修掉 ACP 客户端“宣称禁用终端却仍接受远程终端请求”的问题，1.4.0 起 allow_terminal=False 会真正拒绝。
[原文](https://github.com/ag2ai/ag2/releases/tag/v1.4.0)

*本期由站点自动生成 · 信息以原文为准。*

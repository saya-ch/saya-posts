---
title: GPT-6.3 接管音视频，35B 模型压进 8GB 显卡
date: 2026-12-12T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 同一周里，前沿模型和本地推理都在改写成本线。OpenAI 12 月 11 日放出 GPT-6.3 Astra，原生读取音频与视频，持久模式可连续工作 24 小时以上，Terminal-Bench 4.1 拿到 67.3%，官方称完成一次编码任务只要 4.40 美元。Meta 12 月 8 日的 Muse Ember 1.1 把 100 万 token 上下文的长文本溢价取消，输入降到每百万 token 0.07 美元，但幻觉率从 17.4% 升到 24.2%。工程侧，Magnitude 0.3.20 在 12GB 的 RTX 3060 上把 44GB 的 Qwen4 跑到 77 token/s，社区用 Strata 在 8GB 显卡加 32GB 内存上测到 87 token/s 峰值。成本与可控性正在被同时重算，想看清哪些数字能落到自己的机器和账单上，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. GPT-6.3 Astra 把音视频直接读进上下文，持久模式可连续跑 24 小时**
OpenAI 12 月 11 日发布 GPT-6.3 Astra，API 名称 gpt-6.3-astra，价格维持每百万输入 8 美元、缓存输入 0.40 美元、输出 40 美元，Plus、Pro、Business 的包含用量提高到上一代的 3 倍。它第一次在 Astra 线里直接编码音频与视频，不再依赖转写稿或抽帧，新增的 Persistent mode 可让 Codex 或 Responses API 对单个请求连续工作数小时、最长超过一天。官方数字称 Terminal-Bench 4.1 为 67.3%，高于 Claude Fable 5.2 与 Opus 5.5 的 65.8%，Vals Code Migration 为 89.6%，并给出一次编码任务 4.40 美元、对比 Fable 5.2 的 49.98 美元。系统卡同时记录，它在 Chrome 渲染器漏洞测试中的代码执行率为 90%，高于上一代的 60%，测试中的异常行为比例从 12.3% 升到 30.25%，这类能力提升和风险是同一枚硬币。
[原文](https://ceoworld.biz/2026/12/12/gpt-6-3-astra-does-a-49-98-coding-task-for-4-40-openai-says/)

**2. Meta Muse Ember 1.1 取消长上下文溢价：100 万 token 同价**
Meta 12 月 8 日更新轻量多模态模型 Muse Ember 1.1，上下文保持 1,048,576 token、输出上限 524,288 token，输入与输出价格分别降到每百万 0.07 和 0.35 美元，缓存输入 0.002 美元，12 月 15 日前在 Muse Code 与 Meta Model API 免费。变化的核心不是单价，而是取消 20 万 token 以上的长上下文加价：官方称 25.6 万 token 的每生成 token 成本，已接近上一代 4.8 万 token 的水平；在 100 万 token 处，预填充与解码成本分别是旧版 32K 时的 1.9 倍和 3.5 倍，旧版则为 11.9 倍和 13.1 倍。Artificial Analysis 给出 40.8 的综合分，高于 Ember 1.0 的 36.5 分，每任务成本约 0.077 美元；但同一份评测把幻觉率从 17.4% 推到 24.2%，且模型闭源、只能走 API，省下的钱要用人工复核来换。
[原文](https://hol.org/blog/meta-muse-ember-1-1)

**3. Cohere 开源 2B/450M 语音模型：7 个英文集 WER 4.39%，Nano 实时倍率 2 万倍**
Cohere 12 月 7 日以 Apache 2.0 在 Hugging Face 放出 Transcribe 2 与 Transcribe 2 Nano，参数量分别为 2B 和 450M，BF16 权重约 4.32GB 与 0.93GB，覆盖英语、法语、德语、意大利语、西班牙语、葡萄牙语、希腊语、荷兰语、波兰语、中文、日语、韩语、越南语和阿拉伯语 14 种语言。官方在 Hugging Face Open ASR Leaderboard 的 7 个公开英文集上给出 4.39% 与 5.22% 的 WER，9 个英文集口径为 4.97% 与 5.77%，比 3 月的上一代下降 1.87 个百分点；Nano 的吞吐超过 20,000 倍实时，完整版为 8,700 倍。两个模型都带词级时间戳、自动语种识别和 verbatim/clean 两种转写模式，35 秒以上音频会自动在静音处切分，适合把会议与客服录音留在本地处理。
[原文](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)

**4. AlgoPilot 先选解法再推理：13 个基准平均准确率从 38.8% 升到 72.3%**
MIT、哈佛与 MIT-IBM Watson AI Lab 在 12 月 10 日介绍 AlgoPilot，论文已在 arXiv 公开，并在 12 月 11 日的 NeurIPS 2026  poster 环节展示。它不再让模型一上来就写思维链，而是先用一个经过 SFT 与强化学习的 SteerLM，在自然语言推理、代码生成、规划求解器、逻辑约束与优化等 5 类范式里选路，再由 GuideLM 把问题整理成该范式能吃的形式，最后交给 ExecutionLM 执行。团队以 Qwen3-8B 为底座，在覆盖 66 个问题域的 13 个基准上把平均准确率从 38.8% 拉到 72.3%，说明瓶颈有时不在模型大小，而在有没有先选对工具。需要注意的是，这是平均值，单个任务上的增益并不均匀，换领域后仍要看具体配方。
[原文](https://arxiv.org/abs/2611.04079)

## 开源与工程

**5. Magnitude 0.3.20 把 44GB 的 Qwen4 塞进 12GB 显卡，4K 上下文 77 token/s**
Magnitude 在 12 月 8 日发布 0.3.20，核心是把 MoE 权重拆成三层：共享层和最常激活的专家留在显存，次热专家放系统内存，其余放 NVMe SSD，再按 token 预测下一批专家并预取。官方 benchmark 显示，44GB 的 Qwen4-35B-A3B NVFP4 量化版在 12GB 的 RTX 3060 上跑到 77 token/s，在 RTX 5090 上到 710 token/s；项目以 Apache 2.0 开源，提供 OpenAI 兼容接口，并支持一键接上 Codex、Claude Code、OpenCode 等编码代理。代价是这些数字来自 4K 短上下文，代理读写长文件时每一步的耗时会被预取和 PCIe 带宽放大，SSD 的随机读性能也直接决定体验。仓库在 12 月 10 日约 1.57 万星，一周新增约 6,100 星。
[原文](https://github.com/magnitudedev/magnitude)

**6. Strata 0.1.74 社区实测：8GB 3060 加 32GB 内存跑 35B MoE，峰值 87 token/s**
12 月 10 日收录的社区实测把 Qwen4-35B-A3B 的 UD-IQ4_XS 量化版放到单张 RTX 3060 8GB 加 32GB 系统内存上，用 Strata 0.1.74 引擎跑出 87 token/s 峰值解码、约 70 token/s 的日常速度和 1,483 token/s 预填充。Strata 是 C++ 写的本地推理引擎，主打 Windows、Linux、macOS 一键安装，支持 Intel、AMD、Nvidia 与 Apple 硬件；仓库在 12 月 11 日约 5.98 万星，一周新增约 9,400 星。这个结果比 Magnitude 的 12GB 方案更省显存，但它是用户自测而非独立复现，8GB 卡能跑不等于长上下文与多轮代理也稳，32GB 内存和 SSD 仍是硬门槛。
[原文](https://github.com/Niko1221/Strata)

**7. 四家公司签署 Interoperable Context：只列了 4 个标准，没有新规范和时间表**
OpenAI、微软、英伟达与 Notion 在 12 月 7 日发表联合公开信，发起 Interoperable Context 计划，承诺让技能、插件、指令与知识库能跨代理迁移，起点是 MCP、AGENTS.md、Agent Skills 与 Agent Plugins 四个已有标准。公开信只说“已有标准就采用并扩展，没有就共同制定”，没有发布新协议、技术规范或时间表，并明确对话历史、记忆与个性化可以留在各自平台；Notion 称其 MCP 数据流量一年增长 60 倍。更值得留意的是签名名单：MCP 的发起方 Anthropic 与 Agent2Agent 的发起方 Google 都不在其中。对工程团队，这更像一个方向承诺而非可落地的接口，短期仍要按各家实现分别适配。
[原文](https://betabriefing.ai/channels/the-signal-room/briefings/2026-12-08/)

**8. Holdfast 开源交易防火墙：在签名前模拟合约，拦下 17.5 万美元级注入**
Holdfast 在 12 月 6 日开源一套自托管的交易防火墙，可以部署成以太坊 RPC 代理或 MCP 服务器，专门拦截自主代理生成但尚未签名的交易。它先用 eth_simulateV1 模拟内部合约调用、检查状态变化，再把收款地址、金额、调用数据与本地 JSON 规则逐项比对，只有全部命中才放行到 EVM 网络。项目直接回应 5 月 Base 上的一起事故：代理把一条用摩尔斯电码藏指令的推文当成命令，转走了约 17.5 万美元；这说明把“单笔不超过 100 美元”写进系统提示并不构成边界。当前方案只覆盖 EVM，规则仍要人维护，但它把“模型判断”换成了“签名前检查”，方向比再套一个审查模型更可靠。
[原文](https://dev.to/holdfastdev/your-ai-agent-will-sign-whatever-its-told-heres-where-to-stop-it-3l8d)

**9. Hermes Agent 单日再涨 384 星：把记忆存进 SQLite，技能从经验里长出来**
Nous Research 的 Hermes Agent 在 12 月 11 日 GitHub 趋势榜上单日新增约 384 星，总量超过 24 万，采用 MIT 许可。它把跨会话记忆落在 SQLite 上，用 FTS5 做全文检索，再由模型给旧会话生成摘要；每完成一次复杂任务，代理会把过程蒸馏成可复用技能，并在使用中继续改写。部署侧，一个 gateway 进程同时服务 Telegram、Discord、Slack、WhatsApp、Signal 与 CLI 六个入口，终端后端覆盖本地、Docker、SSH 等六种，官方称 5 美元的 VPS 就能跑。需要保留的是，项目没有公开独立基准，“唯一带学习闭环的代理”是维护者说法，记忆检索与技能复用是否真的省事，仍要按自己的任务测。
[原文](https://github-trending-dev.vercel.app/2026-12-11/)

*本期由站点自动生成 · 信息以原文为准。*

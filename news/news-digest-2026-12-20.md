---
title: 30B 开源编码模型接住百万环境，FlashProve 提速 30 倍，Codex 监督只答对 51%
date: 2026-12-20T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期主线是把模型的能力折成基础设施的账。英伟达把 30B 的 Cascade-3 以 3B 激活参数开放权重，模型卡给出 SWE-bench Verified 75.7 与 Terminal Bench 2.1 85.3；Anthropic 的 FlashProve 把单张 H100 的证明吞吐抬高 30 倍，却仍是未审计的研究原型。研究侧，OpenAI 对 15 万个内部上下文窗口的统计显示，Codex 的研究设计决策增长 16 倍，研究员在自评最重要的决策上只答对 51%；Thinking Machines 的 TinkerBench 则用 20 个任务检验代理能否把微调成本压到前沿模型的 1%。工程侧，QVAC Grid 用纯 C++ 换取并发吞吐，Etched 芯片上的内核由模型在 28 小时内写到 97% roofline。想核对每个数字的口径与边界，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 英伟达开放 Cascade-3-30B-A3B：3B 激活撑起 100 万上下文，SWE-bench Verified 75.7**
12 月 18 日，英伟达 Nemotron Labs 把 Cascade-3-30B-A3B 的权重以 OpenMDW 1.1 放上 Hugging Face，模型总参数 31.58B、每 token 只激活约 3B，52 层中混入 23 层 Mamba、23 层 MoE 与 6 层注意力，并支持 1,048,576 token 上下文。团队称用 Cascade RL 与多域 on-policy 蒸馏后训练，覆盖近 100 万个软件工程、终端、前端、网络安全与 3D 环境；模型卡自报 SWE-bench Verified 75.7、Terminal Bench 2.1 85.3、NL2Repo 55.6、CyberGym 74.5，技术报告与训练数据仍待发布。
[原文](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)

**2. FlashProve 证明提速 30 倍：单张 H100 每秒 3,680 token，还能证明安全过滤跑过**
Anthropic 12 月 17 日更新开源推理证明原型 FlashProve：在 1,000 token 请求上，单张 H100 的证明吞吐从 110 token/s 提到 3,680 token/s，开启架构隐藏后为 2,900 token/s，单核 CPU 验签耗时 0.3–0.6 秒。新版本用 10/12 位整数替代 4 位表示，支持最长 256K 上下文的证明，并能证明请求与回复上确实跑过指定安全过滤；代价是证明开销约为 vLLM 预填充的 3–5 倍，且官方明确它仍是无独立安全审计的研究原型。
[原文](https://www.anthropic.com/research/progress-on-flashprove)

**3. Codex 研究设计决策半年增 16 倍，研究员识别关键选择只对 51%**
OpenAI 12 月 18 日公开《Staying in the loop》，统计 4 月 1 日至 11 月 30 日的 150,000 个内部上下文窗口：排除批量流程后，Codex 做出的研究设计决策增长 16 倍，是同期流量 8 倍增速的两倍，20% 的员工对话至少包含一个可能改变实验内容或解读的代理决策。在让研究员回忆最近一次 Codex 会话并回答选择题时，他们对自己评为最重要的决策，只有 51% 选对代理真正做出的选择，随机基线为 33%；资历较浅者在内部系统知识题上也答得更少。
[原文](https://openai.com/index/human-oversight-of-ai-research/)

**4. TinkerBench 用 20 个任务考代理微调：最佳提升 30%，推理成本压到 1%**
Thinking Machines 12 月 18 日联合 Proximal 发布 TinkerBench，设置 20 个真实定制任务，要求代理自行选基座、清洗数据、搭评测并在 Tinker 上完成微调，再按微调后模型的质量与推理成本打分。官方称顶级代理平均把任务表现提升 30%，所得模型完成同一任务只需前沿模型约 1% 的推理成本；榜单上 GPT-6.3 Astra 以 31.4 分领先 Fable 5.2 的 28.7 与 Opus 5.5 的 26.9。团队把 10 个公开任务放到 GitHub、Harbor Hub 与 Hugging Face，完整 20 题与 Artificial Analysis 的 TinkerBench-AA 榜同步评估。
[原文](https://thinkingmachines.ai/news/tinkerbench/)

## 开源与工程

**5. Tether 开源 QVAC Grid：纯 C++ 推理引擎，8 张 H100 并发 64 用户达 7,568 token/s**
Tether AI Research 12 月 18 日以 Apache 2.0 开源 QVAC Grid，把调度器、内存池与前缀缓存从 SGLang 的 Python 栈改写成 C++20 与 LibTorch，提供 OpenAI 兼容接口，面向自有或租用 GPU 的本地部署。公司自测在 8 张 H100、64 并发用户下输出 7,568 token/s，比 vLLM 高 24%、比 SGLang 高 39%；8 张 B300 同负载为 14,672 token/s，单用户 B300 则以 509 token/s 对上 SGLang 的 195 token/s。它支持 GLM-5.3、Qwen3.8-Flash-Next 等模型，但所有加速数字均为厂商自报，尚无独立复测。
[原文](https://qvac.tether.io/blog/introducing-qvac-grid)

**6. 模型 28 小时为 Etched 芯片写内核：Kimi K3 MLA 达到 97% roofline**
OpenAI 与 Etched 12 月 18 日公布，在只给编程模型与架构文档、且该芯片架构不在训练数据中的条件下，模型写出了数值准确的 Kimi-K3 Gated MLA 内核，并把单内核优化到估算 roofline 的 97%，耗时 28 小时，余弦相似度高于 0.999。模型还在工程师已调优的 Kimi-K3-2.8T 上把每芯片预填充吞吐再抬 14.2%（30 小时），并把 DeepSeek-V3.1 671B 的解码性能在并发 1、16、256 下分别提高 27%、49% 与 116%。两家公司未披露所用模型、算力成本与绝对 token 速度，结果尚无第三方复现。
[原文](https://openai.com/index/faster-inference-with-etched/)

**7. T3 Code 0.1.17 六天并入 2,562 项改动，原生语音备注直接送模型**
开源编码代理控制台 T3 Code 12 月 19 日发布 0.1.17，GitHub 发布说明列出 6 天内来自 240 位贡献者的 2,562 项改动，另有 2,285 项修复与性能改进。新版允许在输入框录制语音备注并直接送给支持音频的模型，终端里的链接会在线程浏览器中打开，可按仓库固定 GitHub 账号，加入可遮住敏感信息的广播模式与 /fork 命令，并支持把无线程项目连同文件迁移到另一台机器。项目以 MIT 许可开放，定位是统一驱动 Claude Code、Codex、Cursor 等已有代理，而不是自带模型循环。
[原文](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17)

**8. Intelligent UI 把每条回答编译成界面：JSX 语法、沙箱运行时、CPU 增量降到个位数**
OpenAI 12 月 18 日公开 ChatGPT 的新响应系统 Intelligent UI：模型用接近 MDX 的语法混合 Markdown、JSX 与 JavaScript 描述界面，服务端编译器把它变成程序，客户端运行时在隔离沙箱内执行，再由各平台原生渲染器画出图表、滑块或小工具，并可边生成边交互。工程师称新增编译器、运行时与渲染器一度让每个负载的服务器 CPU 用量翻倍以上，借助 Codex 并行分析后在发布前把增量压到低个位数百分比；模型输出的代码留在沙箱里，只能通过运行时发送安全 UI 更新。官方称这是 ChatGPT 发布以来响应系统的最大改动之一。
[原文](https://openai.com/index/how-we-built-intelligent-ui/)

**9. Orca 星标超过 VS Code：MIT 许可的并行代理桌面端，默认权限与遥测引争议**
12 月 18 日，Orca 作者 Jinjing Liang 表示这个 MIT 许可的开源项目在 GitHub 星标数上超过微软 VS Code 仓库；此前一周它刚突破 18 万星，项目用隔离的项目副本并行驱动 Claude Code、Codex、Grok 等编码代理，并提供桌面、移动端与远程运行时。热度之外，社区也在审视它默认给机器人较大命令权限、遥测需主动退出的设置；作者同晚否认被收购传闻，称项目会保持独立与开放。
[原文](https://github.com/stablyai/orca)

*本期由站点自动生成 · 信息以原文为准。*

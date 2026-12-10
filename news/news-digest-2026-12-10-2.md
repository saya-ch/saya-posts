---
title: 839B 基座先交卷，3B 学会重建权重，vLLM 睡下只剩 3 MiB
date: 2026-12-10T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“状态”开始被重新计价。Reflection 12 月 8 日宣布 839B 总参数、39B 激活的 Beam 2 完成预训练，30.7T token 换来 2.03 倍算力效率，但权重仍未放出；Weight Space Labs 的 Theta 把 5 万个网络的权重压进 3B 潜空间，ResNet-50 重建后从 60.4% refine 到 67.4%。工程侧，vLLM 把睡眠时的显存占用从 16,730 MiB 压到 3 MiB，TileKV 用 INT8 缓存在 CPU 上把 goodput 拉高最多 48.3 倍。三件事都在回答同一个问题：当模型、权重与显存都成为可计价的资源，系统该怎么设计，而不是只比榜单分数。这组数字比口号更能说明落地进度，想看清每条的数字与边界，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Reflection Beam 2 完成预训练：839B 总参数只激活 39B，30.7T token 换 2.03 倍算力效率**
Reflection AI 12 月 8 日公布，Beam 2 是 60 层、8/256 专家路由的稀疏 MoE，总参数 839B、每 token 激活 39B，预训练语料 30.7T token、上下文 32K，比 10 月的 Beam（501B/23B、23.8T）全面放大。官方称四流范数锚定残差、MuonH 优化器、精确分位负载均衡与 GLAD-MTP 带来 2.03 倍算力效率，训练 goodput 达 92.4%、零回滚；在私有代码、11 月后论文与 10 月后网页三组自建留出集上，Beam 2 Base 的 bpb 为 0.3823，外推预测 0.3784，360.9 倍算力外推误差约 1%。但权重尚未发布，评测集也由自家构造，官方因此呼吁行业建立独立的困惑度评测标准。
[原文](https://reflection.ai/blog/pretraining-beam2)

**2. Weight Space Labs 发布 Theta：3B 模型学会读写 5 万个网络的权重**
Weight Space Labs 与圣加仑大学 12 月 8 日发布 Theta，一个 3B 参数的变分自编码器，训练数据不是文本而是权重：从 Hugging Face 320 万个开放权重模型中筛出 5 万个，合计约 170B 个“权重 token”，每个 token 由 256 个权重组成。它把任意网络压成紧凑的潜变量再解码回可运行权重，2 倍压缩的 ResNet-50 在 ImageNet 上重建后 top-1 为 60.4%，在潜空间 refine 10 步升到 67.4%，原网络为 76.3%；一个小型 CIFAR-10 CNN 靠潜空间优化达到 66% 准确率，步数比 Adam 少 2.8 倍。94% 的模型在潜空间中的最近邻来自同一领域，200M/1B/3B 三档以 MIT 许可开放。训练集刻意排除了常见的 7B 到 70B 语言模型检查点，3B 以上网络尚未验证，所有数字均为自测。
[原文](https://weightspacelabs.ai/theta/)

**3. TileKV 把 CPU 前缀缓存从“省空间”改成“省读取”，vLLM 上 goodput 最高 48.3 倍**
12 月 7 日上传的 arXiv 论文（2612.12029）指出，CPU 的矩阵引擎读缓存 KV 的速度远低于 GPU，命中前缀的请求会被现有 attention kernel 反复读取，量化格式还可能因每次读取都要类型转换而更慢。TileKV 让同一次命中请求的多次 attention 计算共享前缀读取，把缓存存成矩阵引擎可直接相乘的 INT8，并按预测读取时间组织每一步解码，以守住 TPOT SLO。作者在 Intel AMX 的 CPU 上把它实现进 vLLM，实验称 goodput 相比原版最高提升 48.3 倍。对显存紧张、想用 CPU 承接长上下文前缀复用的团队，这条路线补上了“算得动”之外的另一半。
[原文](https://arxiv.org/abs/2612.12029)

## 开源与工程

**4. vLLM 睡眠模式只留 3 MiB 显存：唤醒 4 到 7 秒，训练吞吐多 7%**
vLLM 12 月 7 日发布与 NVIDIA、阿里云合作的优化：在 GB300 节点上跑 DeepSeek-V4.1-Flash（DP4EP4），一级睡眠（权重留在主机内存、丢弃 KV 缓存）时最忙 GPU 的占用从 16,730 MiB 降到 3 MiB。首个周期后，入睡 3 到 6 秒、唤醒 4 到 7 秒，而重启要重新加载权重并重捕 118 张 CUDA 图，约 215 到 290 秒。省下的显存直接变成训练吞吐：46B 稠密模型在同样的四张 GPU 上，per-GPU 从 3,041 token/s 升到 3,257 token/s，约 7%。需要注意，DP+EP 检查点仍需作者 fork 与未合并的 NCCL PR，单机 TP 路径才已进主干。
[原文](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)

**5. llama.cpp v1.1.1 补上 Qwen4 与 1.1T Ergo，把 shell 命令挪到后台**
llama.cpp 12 月 4 日发布 v1.1.1，距 v1.1.0 只有 8 天，新增 Qwen4-35B-A3B、Amazon-FMR/Ergo（1.1T MoE，MXFP4 转换）、MiniCPM5 MoE 与 Apertus v1.5 文本支持，并把决策模型的 batch API 重构成 pool span 与 attention scope。对长期跑 llama-server 的人，更关键的是运维修复：多序列共享的 SWA cell 可复用、KV 缓存轮转按图节点预算、温度 0 的 checkpoint 回放不会卡住、多来源 CORS 会回显请求方 origin；内置 shell 工具支持后台任务，可用 /tools/tasks 读取输出并停止。UI 还能把整段对话作为 agent trace 分享到 Hugging Face 数据集。
[原文](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1)

**6. Transformers 5.27 接入 Cohere ASR v2：2.15B 与 0.45B 两档，覆盖 14 种语言**
Hugging Face 12 月 7 日发布 Transformers 5.27.0，新增 Cohere ASR v2 的模型代码：Conformer 编码器-解码器，2.15B 与 0.45B 两个尺寸，支持 14 种语言、自动语言检测、逐字或清理两种转写、长音频切块，以及 10ms/80ms 两种粒度的词级时间戳。这次发布还恢复了 MXFP4 GPT-OSS 在 CPU 与 XPU 上的 MegaBlocks MoE kernel，修掉 Triton-only 路径导致的 CPU 崩溃与 XPU 变慢；同时修复 device_map 使用整数 GPU 索引时的 kernel 初始化，以及 Qwen4-Exp/Qwen4 MoE 的 CPU、磁盘 offload。破坏性变更里包括 Granite Docling v2 的命名调整，升级前要过一遍迁移说明。
[原文](https://github.com/huggingface/transformers/releases/tag/v5.27.0)

**7. AWS 把 Strands Box 接进 AgentCore：每个会话一台 microVM，凭据不进沙箱**
AWS 12 月 8 日发布部署指南，AgentCore CLI 现在可以把 Strands Box 智能体直接部署到 Bedrock AgentCore Runtime，不必再手动打包沙箱与云资源。每个会话跑在独立的 Firecracker microVM 里，Box 在内部按 Dogwood 策略逐条检查文件路径、命令、HTTP 请求与 MCP 工具调用，并参考智能体此前做过什么；放行的请求经 AgentCore gateway 补上来自 AgentCore identity 的工具凭据，智能体本身拿不到密钥。生产环境还可把 runtime 放进没有互联网路由的 VPC，所有 allow/deny 决策写入 CloudWatch Logs。Strands Box 仍是 preview，策略边界要自己设计。
[原文](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)

**8. Simon Willison 演示 LLM 0.32：推理 token 进日志，一条命令接任意兼容端点**
Simon Willison 12 月 7 日的 Datasette Advent 视频把 LLM 今年的两个大功能串了起来：0.32 版（8 月发布）把模型的推理 token 以灰字打到标准错误，同时写入日志并可从 Python API 读取；`llm openai endpoint` 则能对任意 OpenAI 兼容端点发 prompt，配合 uvx 无需预装。演示里他用本地 llama-server 跑的 Qwen4-35B-A3B 描述一张鹈鹕照片，一条命令完成；同一天他还给 datasette-llm 加了界面，用来管理哪些模型可用于哪些用途。对想把本地模型、托管 API 与 SQLite 查询串成一条工作流的开发者，这两个能力比换一个更强的模型更实用。
[原文](https://simonwillison.net/2026/Dec/7/llm/)

*本期由站点自动生成 · 信息以原文为准。*

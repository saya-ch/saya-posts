---
title: 1M 上下文压进 22GB 显存，开源模型开始算落地账
date: 2026-12-06T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一周的开源模型不再只比分数，而是先算显存：Qwen4-35B-A3B 把 1M 上下文压到 BF16 每 token 约 20 KiB，量化后 21.9GB 就能在 32GB 笔记本上跑；Amazon Ergo 走到另一个极端，1.1T 权重最省也要 626GB，8 张 80GB 卡才装得下。MiniMax M4 干脆把 KV 缓存挪到 SSD，用华为 950DT 弥补 HBM 不足；IBM 则开源 CoFrNets，称换掉前馈层可省 30%–50% 参数，但只在 1.5B 与 3.2B 模型上验证过。工程侧还有 528KB 的纯汇编 UEFI 推理器、Claude Code 对旧代理代码的审计，以及 DeepSeek 给开放权重加上的安全前提。本期把模型、硬件与工具链放进同一张账单里对照，既看纸面参数，也看部署时真正卡住的地方。哪些能马上用、哪些只是论文与话术，正文逐条拆开。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Qwen4-35B-A3B 开源：1M 上下文，量化后 21.9GB 进笔记本**
阿里 Qwen 团队 12 月 4 日把 Qwen4-35B-A3B 的权重放上 Hugging Face，Apache-2.0，约 35B 主参数、每 token 只激活 3.8B，另带 20.5B 的逐层 n-gram 嵌入表，合计约 56B。文本塔按“3 层 Gated DeltaNet + 1 层 Qwen 稀疏注意力”重复 10 次，把 1,048,576 token 上下文的 KV 压到 BF16 每 token 约 20 KiB；Q4_K_M 量化后 21.9GB，能在 32GB 内存的笔记本上跑。官方给出 vLLM 64 并发约 2,660 token/s、M5 上 MTP 提速 22%，Artificial Analysis 智能指数 25，单任务成本约 0.55 美元。
[原文](https://aiunderstanding.org/news/qwen-releases-qwen4-35b-a3b-open-weight-model-on-hugging-face)

**2. IBM 开源 CoFrNets：换掉前馈层，参数少 30%–50%**
IBM Research 12 月 4 日在 GitHub 以 Apache-2.0 开源 CoFrNets，把 Transformer 的前馈层换成连分式结构，官方称在 GPT-2 XL（1.5B）与 Llama 3（3.2B）上以 30%–50% 更少参数达到或超过原基线。关键改动是把除法改写成对数与指数，去掉深层“连分式梯子”逐层增量训练的要求，仓库提供 pip 可装的 cofrnet 模块与 nanoGPT 示例。作者承认增益尚未在更大模型上复现，论文 12 月 8 日在 NeurIPS 2026 张贴，现阶段更像可试用的实验室组件，而不是能直接替换生产 FFN 的结论。
[原文](https://github.com/IBM/CoFrNets)

**3. 850M 的 VisionPsy2 在手机上 4 秒内读图，跑分 69.30**
Tether AI Research 12 月 3 日发布 VisionPsy2，两个规模 850M 与 490M，均以 Qwen3.5-0.8B 为底、Apache-2.0 开放权重，支持 131,072 token 上下文。850M 在 26 个多模态基准上平均 69.30，官方称高于其测试过的所有 4B 以下视觉模型；490M 由深度、宽度与词表剪枝后重训，平均 60.98，反而高于未剪枝的源模型。在 Galaxy S26+ 上，850M 用 1.2GB 内存、4 秒内作答，490M 为 0.8GB、2.9 秒；权重同时提供 safetensors 与 GGUF，可走 llama.cpp。需要留意官方新闻稿把许可写成“研究与教育用途”，商用前要核对模型卡。
[原文](https://tether.io/news/tethers-850m-vision-ai-model-outscored-larger-google-and-liquid-ai-models-in-tests/)

**4. Crashtral 用 4 万次碰撞仿真，把整车计算压到几秒**
Mistral 12 月 3 日发布 Crashtral（Mistral Crash Dynamics），一个 1.5B 的物理基础模型，用 8 款车、40,000 次整车碰撞仿真预训练，输入网格与工况后在数秒内给出车体变形、塑性应变与应力，而传统有限元一次要跑数小时、最细的算例可达 24 小时。官方称最大模型比按车单独训练的专家在位移上高 2.7%、塑性应变高 4.8%；预训练覆盖 8 款车后，迁移到未见过的卡车只需 44 次仿真，单车型基线要 108 次。目前只覆盖正面碰撞，权重要到 2027 年 1 月才上 Hugging Face，认证仍以传统仿真与实车测试为准。
[原文](https://aiincontext.com/articles/mistral-s-crashtral-predicts-full-vehicle-crashes-in-seconds)

**5. DeepSeek 给开放权重加前提：拿不出安全余量就不发**
DeepSeek 12 月 3 日公布 14 页《AI 系统性风险管理政策摘要》，把“开放权重”与“自家 API”拆成两条独立决策：模型在网络安全、化生风险、有害操纵、失控四个领域达到前沿水平，若拿不出内部记录的安全余量，就可以只发服务、不发权重。分级按最强开源模型与最强闭源前沿模型划 L1–L3，L2 需红线分析、缓解措施与至少 7 人伦理委员会签字；所有候选权重还要关掉服务端过滤器重测，因为下载者拿不到这些护栏。政策没有说已有模型被扣下，V4 与 V4.1 Flash 仍可下载，但下一代的下载链接不再是默认项。
[原文](https://www.techtimes.com/articles/332245/20261205/deepseek-may-withhold-open-weights-downloaded-models-lack-guardrails-against-shutdown-rewrites.htm)

## 开源与工程

**6. Amazon Ergo：1.1T 权重 626GB，8 张 80GB 卡才装得下**
Amazon 12 月 1 日在 re:Invent 发布首个开放权重模型 Ergo：1.1T 总参数、每 token 激活 55B、1,048,576 token 上下文、128K 输出，权重按 MXFP4 626GB、MXFP8 1.17TB、BF16 2.22TB 三档放出。MoE 只省算力不省显存，最省的 4bit 版本也要 8 张 80GB 级卡才装得下，官方只支持 SGLang 与 vLLM，没有 GGUF、Ollama 或 LM Studio。许可为自定义的 Amazon Ergo Open-Weights License，Bedrock 定价 1/3 美元每百万输入/输出 token；模型卡自己的 12 行表里 Kimi K3.1 Pro 赢了 8 行，Terminal-Bench 4.0 以 63.3 比 46.2 领先。
[原文](https://bytee.org/amazon-ergo-open-weight-model-1-1-trillion-parameters-builders/)

**7. MiniMax M4 把 KV 缓存挪到 SSD，单卡 1,589 token/s**
MiniMax 12 月 3 日发布 M4：2.74T 总参数、66B 激活、1M 上下文，原生支持文本、图像与视频，技术报告标题直接叫《在算力约束下扩展智能》。它把 MSA2 稀疏注意力与 MFlashKV 结合，让 KV 缓存直接落到 SSD 而不明显掉速，从而在 HBM 只有 GB300 一半的华为 Ascend 950DT 上，做到单芯片 1,589 token/s（按每用户 100 token/s 计）。API 定价 0.80/3.10 美元每百万输入/输出 token，缓存读取 0.05 美元；权重承诺“几周内”开放，但截至 12 月 4 日仓库仍只有“即将发布”，许可证也未定。
[原文](https://neurohive.io/en/news/minimax-m4-open-weight-moe-model-benchmarks/)

**8. 富士通 PHOTON 称长上下文快 10 倍，但只在 PoC 里**
富士通 12 月 4 日发布 Kozuchi PHOTON，把现有开源 Transformer 转成分层“语义单元”结构，官方在约 100 万 token 的长上下文上测到约 10 倍吞吐：118B 的 Laguna S 2.1 快 11.4 倍，594B 的 Inkling 2 Small 快 9.3 倍。同步推出从零训练的 35B A3B 模型，26 个基准几何平均 56.5%，对 Google Gemma 4 26B A4B 的 37.6%，并在 21 项上取胜。说法很硬，但 10 倍数字来自厂商自己的 GPU 测试，客户只从 12 月 4 日起做 PoC，没有公开权重或可复现脚本；它更像一张给受监管行业的私有化路线图。
[原文](https://dailyaibrief.com/news/fujitsu-kozuchi-photon-llm-10x-faster-c7GaGUBR)

**9. Claude Code 2.1.335：先审计为旧模型写死的代理骨架**
Anthropic 12 月 3 日发布 Claude Code 2.1.335，共 76 项修复，最值得看的是 /claude-api harness-audit：它扫描为旧模型写的代理骨架，包括循环上限、子代理拆分、上下文管理、注入式提醒与会话启动代码，并把修改建议打成 diff。终端新增 claude mcp add --web，付费计划可把远程 MCP 服务器直接注册成 claude.ai 连接器；/desktop 与 claude --desktop 开始支持 Linux 桌面。工程细节上，5 分钟有效期的 MCP OAuth token 改为只用半程再刷新，少掉每次工具调用前的一次刷新往返；组织策略也开始限制本地 MCP 服务器。
[原文](https://clauding.de/en/posts/claude-code-2-1-335/)

**10. 528KB 纯汇编 UEFI 直接跑 35B 模型，比 llama.cpp 快 44%**
GitHub 项目 llm.asm 这周冲到约 5,959 star，MIT 许可：一个 528KB 的 BOOTX64.EFI，不要 Linux、CUDA、C 编译器或 nvidia.ko，直接在 RTX 3090 上解析 VBIOS、加载 NVIDIA 签名 GSP 固件、映射 GMMU 页表，再从 BlockIO 流式读 20.5GB GGUF。作者用纯 x86-64 NASM 加手写 SM86 SASS 跑 Qwen4-35B-A3B，64K 上下文占 22GB 显存，服务 OpenAI 兼容接口；三跑平均 222.14 对 llama.cpp CUDA 的 154.43 token/s（+44%），pp512 为 5,754 对 5,273（+9.1%）。这是极客式证明，不是可运维方案：换卡要重写内核，也没有多用户调度与容错。
[原文](https://github.com/alesha-pro/llm.asm)

*本期由站点自动生成 · 信息以原文为准。*

---
title: Agent SDK 换上 Codex 内核，稀疏索引把 1M 上下文首字提速 1.76 倍
date: 2026-12-03T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期把镜头从发布会挪回机房里。12 月 2 日的 OpenAI Agents SDK v1.0.0-alpha.3 把 Codex 的执行循环编译进 Python 包，旧工作流被移到 classic 命名空间，迁移成本第一次摆到明面。推理侧，AttnEx 用约 15 个索引头撑住 128K 到 1M 的上下文，Cadence 把投机解码的回退率从 31.4% 压到 0.53%，DeepInfer 则补齐 Ascend 950DT 的融合算子与确定性采样。研究端，Photon 用 3340 万参数在单核 CPU 上守住 0.9894 的 F1，StratEdit 只改 0.3% 权重就砍掉 57% 的思考长度。这些数字各自带着硬件与评测口径，正文逐条标出边界，也给出可以自己复跑的那一步。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Photon 用 3340 万参数在 CPU 上守住 0.9894 的 F1**
日志异常检测长期靠有监督模板，系统一换、模板一漂就失效，7B 级模型又贵到无法常驻。Superlog 12 月 2 日公开的 Photon 1.0 换了个思路：33.4M 参数编码器先在四个未见系统、2,970 万行日志上做零样本打分，再靠调查员反馈在线微调，做到 0.9894 平均 F1、0.9813 召回与 0.23% 窗口误报，单核处理每 100 行窗口只要 0.068 至 0.103 毫秒。官方称同等 F1 下比带判定缓存的 Claude Opus 少 3.65 倍调查调用、稳态延迟低 65,700 倍，但它仍需要一个上游代理按需复核。
[原文](https://arxiv.org/abs/2612.04258)

**2. AttnEx 按层分配索引头，1M 上下文首字延迟再快 1.76 倍**
长上下文推理里，可训练稀疏注意力靠多头索引器每层挑固定数量的键，但各层都用一样的头数，打分矩阵还要和 KV 缓存抢显存。12 月 1 日上传的 AttnEx 按注意力覆盖率给每层单独定尺寸，平均只留约 15 个头，而 DeepSeek-V3.2 用 64 个、GLM-5.1 用 32 个；它把打分与精确 top-k 融合成一步，只写回存活候选。八个 128K 基准上质量与原索引器持平，在 8 张 H200 的 vLLM 里首字延迟最高快 1.52 倍；512MB 打分矩阵预算下跑 1M 上下文，仍快 1.76 倍。
[原文](https://arxiv.org/abs/2612.01233)

**3. StratEdit 只改 0.3% 权重，把思考长度砍掉 57%**
长链推理模型的过度思考既是延迟问题也是成本问题，截断解码或提前退出只能治标，在线长度惩罚强化学习又要验证器、训练还不稳。12 月 2 日的 StratEdit 走静态权重编辑：从简单题分层采样里提取与长度耦合的 Fisher 方向，对不足 0.3% 的权重做一次校准更新，推理时零额外开销。在 Qwen3-8B 与 Qwen3.5-35B-A3B 上，思考长度降 57%，简单题答后回退从 14 至 20 次降到约 4 次；数学提示上提取的编辑迁到逻辑题，35B 盲测 MATH 反涨 10.1 个百分点，通用困惑度只动 0.05%。
[原文](https://arxiv.org/abs/2612.04220)

**4. Unwrite 给线性注意力做删除：一次加法，1.4 毫秒**
线性注意力把整段上下文混进固定状态，用户要删掉一条错误或敏感记录时，通常只能从头重放。12 月 2 日的 Unwrite 在阅读时并行维护一份跳过该记录的状态，用低秩矩阵保存两者差值，删除时只需一次加法，既不用原文也不用检查点。它在三个线性注意力模型上的答案与全量重放一致，在混合模型上比注意力掩码删得更干净；Gated DeltaNet 1.3B 上单次删除约 1.4 毫秒，比检查点重放最快 739 倍。
[原文](https://arxiv.org/abs/2612.04321)

**5. Cadence 给每个请求的延迟设上限，回退率从 31.4% 压到 0.53%**
投机解码按平均吞吐调参，会把等待成本摊给同批请求：一个小模型的草稿被拒，整批都要多等一步。12 月 2 日的 Cadence 改成逐步限制每个请求相对自回归多等的时长，先保住每个请求的第一个草稿 token，再用一条离线接受曲线填满剩余预算。112 个请求时，SGLang 默认方案吞吐提升 13%，却有 26% 的请求变慢；在 Qwen3-32B 高负载下，Cadence 比自回归快 1.30 倍、比默认方案快 1.26 倍，回退率从 31.4% 降到 0.53%。
[原文](https://arxiv.org/abs/2612.04294)

## 开源与工程

**6. OpenAI Agents SDK 把 Codex 内核装进 Python 包**
OpenAI 12 月 2 日发布 Agents SDK v1.0.0-alpha.3，让 `from openai_agents import Agent, Runner` 直接跑 Codex CLI 同款 agent loop，旧循环移到 `openai_agents.classic`，语音与 Realtime 分列独立命名空间。包内带编译好的引擎，可压缩长对话、跨 worker 恢复检查点；只发 4 个平台 wheel、支持 CPython 3.10 至 3.14，且仅在 GitHub 发布、不上 PyPI。官方提醒代码与已存会话不会自动迁移，得先在小环境里验证。
[原文](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3)

**7. transformers 5.25 一次接入五个架构，索引注意力只用三档键**
transformers 12 月 1 日发布 v5.25.0，一次加入五个架构。Aleph Alpha 的 Kolibri 1.1 保留 MoE 与滑窗注意力，每五层插一层索引注意力，每个查询只看前 8 个 token、最近 128 个与得分最高的 2,048 个键，KV 量化到 NVFP4；MiniCPM5-15B-A2.5B 每 token 从 160 个专家里选 16 个，另加共享专家；PI0.5 把机器人状态离散成 256 个桶写进提示，Param2Moe 覆盖英语、印地语与 21 种印度语言。次日 v5.25.1 只修补丁。
[原文](https://github.com/huggingface/transformers/releases/tag/v5.25.0)

**8. DeepInfer 补齐 Ascend 950DT：融合注意力与确定性采样同时到位**
DeepSeek 11 月 28 日更新 DeepInfer，为 Ascend 950DT 加上融合注意力、Mega Gate、Mega-MHC、FP8 einsum 输出、原生 DeepSelect、批不变推理与确定性采样，并用 UDMA 重排 EPLB 专家、用大页分配 KV 缓存；SM100 侧解码同步提速，视觉编码器融合 GEMM 收尾。官方基准配置是 8 张 NPU 做 prefill、64 张做 decode，仍只支持 V4.1-Flash 离线推理；KV 缓存系统、分离式部署与多副本负载均衡都不在这版代码里。
[原文](https://github.com/deepseek-ai/deepinfer)

**9. Hermes Agent 把 586 个 PR 滚成一个稳定版**
Hermes Agent 12 月 2 日发布 v0.23.6，把 v0.23.5 以来的 586 个已合并 PR、2,533 个非合并提交、4,998 个改动文件（新增 165,466 行、删除 103,936 行）与 974 个已关 issue 收进一个补丁版。飞书、QQ 机器人、钉钉与微信从核心里拆成插件，旧实例会自动安装、飞书默认装好但保持空闲；ByteRover 与 RetainDB 两个记忆后端被移除，完整说明留到 v0.24.0。
[原文](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

**10. MarkItDown 0.1.10 给 PDF 与压缩包加上资源上限**
微软 MarkItDown 12 月 3 日发布 v0.1.10，给 PDF 转换、OCR 渲染与压缩包展开分别加上可配置的资源上限，避免一个超大文件或压缩炸弹把内存吃满；doc-intel 通道开始暴露可选模型、特性、查询字段与结构化输出，语音识别端点被显式固定。这个版本还把 Windows 下 ExifTool 目录匹配改成大小写不敏感，并升级 frontmatter 依赖。
[原文](https://github.com/microsoft/markitdown/releases/tag/v0.1.10)

*本期由站点自动生成 · 信息以原文为准。*

---
title: MiniCPM-o 5.5 权重开源，vLLM 0.36 吞吐最高翻三倍
date: 2026-12-30T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期把镜头对准能力如何落到可部署的工程里。OpenBMB 在 12 月 29 日以 Apache 2.0 放出 35B-A3B 的 MiniCPM-o 5.5，全双工音视频与工具调用可本地运行，并开放 BF16 与多种量化权重，官方称 LES 2.0 把内存占用从 42.4 GiB 压到 7.58 GiB。同日 vLLM 0.36.0 带来 Rust 前端、Anthropic 兼容端点与 Hopper FP8 KV，宣称部分内核吞吐提升 1.1 到 3.4 倍；Meta 的 Stem Fission 则用 MIT 许可把整首歌拆成四轨，MUSDB18-HQ 上报告 14.97 dB。加上 DeepSeek 图片搜索 API 与 smolagents 的会话隔离修复，这些更新共同说明开源栈正在补部署与检索接口的细节，也提醒读者区分厂商自测与独立复现。想看每条的数字口径和限制，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. OpenBMB 开源 MiniCPM-o 5.5：35B-A3B 全双工，内存压到 7.58 GiB**
12 月 29 日，OpenBMB 在 GitHub 与 Hugging Face 以 Apache 2.0 放出 MiniCPM-o 5.5，约 35B 总参、每 token 激活约 3B，权重提供 BF16、GGUF、GPTQ 与 AWQ 等形态。官方称 LES 2.0 把 M4 iPad 上的内存占用从 42.4 GiB 降到 7.58 GiB，降幅 82%，P95 帧级决策延迟从 2.28 秒降到 0.88 秒；自报 Omni-StreamingEval 76.6 对 Doubao-Seed-Realtime-1.0 的 61.5，FDB v1.5 为 86.4 对 GPT-Live-1 的 80.1，FDB v3 为 60.0 对 Gemini 4 Live 的 59.0。全双工指模型可在说话的同时继续看与听，并能在工具调用或推理期间被用户打断。这些分数均为厂商自测，不同行使用的基准也不同，不能直接横向相加。
[原文](https://github.com/OpenBMB/MiniCPM-o)

**2. Meta 开源 Stem Fission：MIT 许可，整首歌拆成四轨**
Meta 研究团队在 12 月 26 日公开 Stem Fission 的代码与权重，MIT 许可，包含 v1-Large（1034M 参数、约 7 GB 显存）、v1-Small（444M、约 4 GB）与去混响模型 dereverb-v1-Large（909M、约 7 GB）。官方在 MUSDB18-HQ 上报告 14.97 dB 的平均分离指标，并称在 11 名听者、10 首歌的 30 段 10 秒片段盲听测试中，分离人声得分 3.89，接近原始人声的 3.86，高于 Demucs 的 2.85；参考代码在 RTX PRO 6000 上处理 3 分钟歌曲约 71.8 秒。四轨为 vocals、drums、bass 与 other，可直接用于卡拉 OK、分轨练习与混音。测试规模不大且由作者完成，独立复现尚未出现。
[原文](https://github.com/facebookresearch/stem-fission)

**3. 南京大学 MiniSkydive：免训练全双工桌面代理，OSWorld 47.5%**
南京大学 MiG 团队在 12 月 21 日提交的 arXiv 论文与 GitHub 仓库中发布 MiniSkydive，Apache 2.0 许可，不需要额外训练，直接通过 HTTP 视觉语言模型、OpenAI Realtime API 或 Gemini Live 接入现有模型。作者称在 OSWorld-Verified 的 360 项 Ubuntu 任务上拿到 47.5%，与回合式基线 47.2% 基本持平，但平均步数从 20.6 降到 16.8；在自建的 13 项 Skydive-Arena 上平均 453.0 分，低于 OpenAI 闭源 Skydive 的 814.7，差距约 1.8 倍。它把快速执行与慢速规划放在同一上下文，属于 training-free 路线。其卖点是 865 毫秒的中位响应与可打断执行，论文尚未经同行评审。
[原文](https://github.com/MiG-NJU/MiniSkydive)

**4. LibreYOLO26 一次放出 25 个模型：COCO 57.7 mAP，T4 上 14 毫秒**
LibreYOLO 项目在 12 月 29 日发布 LibreYOLO26，覆盖检测、实例分割、姿态、有向框与分类 5 类任务，n 到 xl 共 5 档、合计 25 个模型，参数量约 340 万到 5500 万。官方给出的 COCO 指标为 57.7 mAP、T4 上 14 毫秒，RF100-VL 上 n 档为 57.7 mAP，高于对照的 52.0；架构采用 HGNetv2 骨干、CSP-PAFPN 颈部与解耦无锚头。项目此前以 MIT 许可维护代码库，这次强调模型从零训练，面向需要闭源分发权重的团队，但权重与代码的具体许可仍需以下载仓库为准。
[原文](https://github.com/LibreYOLO/libreyolo)

## 开源与工程

**5. Hindsight 开源 Flywheel：让代理团队围绕 KPI 连续跑数月**
Hindsight AI 在 12 月 29 日以 MIT 许可发布 Flywheel，定位是把任务换成结果：用户先设定 KPI，团队再写计划、执行、度量并调整，运行周期可以跨数周至数月。系统构建在其开源记忆层 Hindsight 上，官方称该层下载量已超过 700 万次；每次试验的度量记录为不可修改事实，更正以新增事实写入。默认安装在本地运行，要求 Node.js 22.19 及以上，代理需使用 Claude Code 或 Codex 的订阅或 API 密钥，与一次性提示相比，这种长周期代理的难点在于记忆、预算与人工审批边界。用户可限定工具与必须回传审批的决策。
[原文](https://github.com/hindsightai/flywheel)

**6. konyok：Rust 写的 Apple Silicon 推理引擎，64 并发下 1036 tok/s**
konyok 在 12 月 27 日发布 v0.1.0，Apache 2.0 许可，用 Rust 实现、面向 Apple Silicon Mac，提供 OpenAI 兼容服务、GGUF 加载、连续批处理与 MTP 投机解码。项目在 M5 Ultra 上用 Qwen4-35B-A3B 的 UD-Q4_K_XL 量化权重对比 llama.cpp 1.2.0：64 个并发请求合计 1036 tokens/s，对 492 tokens/s；只算生成阶段为 1535 对 624；单请求 172 tokens/s。GitHub 上 7 天新增约 781 星，对比中 llama.cpp 已开启或关闭 MTP 取最佳结果，konyok 取预热后的运行值。但仍是早期软件，Linux、Windows、CUDA 与 Vulkan 支持均标注为实验性。
[原文](https://github.com/oy-ai/konyok)

**7. smolagents 1.26.2 修会话串号：每个浏览器会话独立代理**
Hugging Face 在 12 月 24 日发布 smolagents 1.26.2，核心改动是 GradioUI 不再让所有访客共用一个代理对象，而是为每个浏览器会话复制独立的代理、记忆、执行器与上传目录，同时把 launch() 默认值从 share=True 改为 share=False。破坏性变更在于：使用 E2B、Docker、Modal、Blaxel 等远程沙箱或自定义执行器的代理会直接抛 ValueError，需要改为传入工厂函数；预设在代理上的 state 与执行器变量也不再复制进会话。依赖侧把 mcp extra 固定到 mcp<2，并排除 transformers==5.13.0。
[原文](https://github.com/huggingface/smolagents/releases/tag/v1.26.2)

**8. DeepSeek 搜索 API 加入图片搜索：千次 5 元，支持局部区域**
DeepSeek 在 12 月 25 日更新 API 文档，Search API 新增以文搜图、以图搜图与指定图片区域搜索，底层使用自研搜索引擎。两种模式共用 POST /v1/tools/search 与同一把 API 密钥；以图搜图可传 URL 或 Base64，解码后上限 32 MiB，region 用 0 到 1 的相对坐标圈定范围，返回图片与文本，默认 10 条、最多 50 条。计费与文本搜索相同，每 1000 次成功请求 5 元（约 0.75 美元），失败、空结果与超时不收费，文本与图片共享每账号 100 QPS 限额。
[原文](https://api-docs.deepseek.com/guides/search/)

**9. vLLM 0.36.0 发布：1055 次提交，Rust 前端加 Anthropic 兼容端点**
vLLM 在 12 月 25 日发布 0.36.0，包含 1055 次提交、427 名贡献者，其中 107 人为首次贡献。新增 Qwen4 MoE 在 NVIDIA、AMD ROCm 与 Intel XPU 上的支持，Hopper SM90 通过 FlashAttention 4 启用原生 FP8-KV 注意力，并给出 NVFP4 与 FP8 混合 KV 缓存；官方称 Humming WNA16 内核带来 1.1 到 3.4 倍吞吐，Triton 采样器约快 3 倍。Rust 前端加入 /v1/messages 与 /v1/messages/render，兼容 Anthropic Messages API，并支持 beam search；本次还移除了部分旧量化路径，并调整了若干默认行为，生产环境应先看迁移说明。
[原文](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)

*本期由站点自动生成 · 信息以原文为准。*

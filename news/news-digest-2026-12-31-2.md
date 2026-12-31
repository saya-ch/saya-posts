---
title: 千问图像百轮连改保像素，电信 285B 全昇腾权重开源，TinyASR 转 Apache 2.0
date: 2026-12-31T20:00:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 年末最后一晚的三条主线都与“能不能真交付”有关。阿里 Qwen-Image-3.5 把生成与编辑合成一个模型，官方称同一张图连改 100 轮仍保持其余像素一致，单次最多 10 张参考图，2K 出图每张 0.024 美元，但未开放权重；中国电信把 285B 的 Xing4.1-Flash 以 Apache 2.0 放到 Hugging Face，1M 上下文、8,192 张昇腾 910C 训练。开源侧，Telegram 的 TinyASR 改用 Apache 2.0，38 个约 34 MB 语音包覆盖 75 种语言；konyok 与 RapidTT 把本地推理分别压到 Mac 与 Tenstorrent 加速卡。另有 METR 对 Anthropic 内部智能体监控的评估，以及 Seasoned Place 用 180 场真实房间记录检验机器人记忆。逐条数字与原始链接见正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Qwen-Image-3.5 发布：同一张图连改 100 轮，单次最多 10 张参考图**
阿里 Qwen 团队 12 月 30 日发布 Qwen-Image-3.5，把文生图、图生图与多轮编辑合进一个模型，官方称可把改动限制在指定区域、其余像素在 100 轮以上保持一致，演示包含 158 轮手写信、365 轮生态缸与 500 轮蒙娜丽莎换装。单次最多融合 10 张参考图，支持原生 RGBA 透明输出，输出上限 2048×2048，1K 与 2K 分别报价 0.012 与 0.024 美元，官方引用 Arena 图像编辑榜 1,481 分称其并列第三；此次只走 QwenCloud 与百炼 API，未公布权重，百轮一致性也尚无第三方复现。
[原文](https://qwen.ai/blog?id=qwen-image-3.5)

**2. 中国电信开源 Xing4.1-Flash：285B MoE、1M 上下文，8,192 张昇腾 910C 训练**
中国电信 XingChen AGI 实验室 12 月 30 日以 Apache 2.0 在 Hugging Face 放出 Xing4.1-Flash：总参数 285B、每 token 激活 17B，原生 1M token 上下文，45 层、隐藏维度 4,096，训练用了 8,192 张华为昇腾 910C 与 MindSpore，未使用英伟达硬件。模型卡给出 SWE-Bench ProMax 65.6、Terminal-Bench 4.1 的 50 分，均高于其列出的 DeepSeek-V4.1-Flash-1017 的 45 与 32.3；Artificial Analysis 智能指数为 33，在 22 个大型开源权重模型中列第九，目前没有公开 API。
[原文](https://huggingface.co/XingChen-AGI/Xing4.1-Flash)

**3. METR 评估 Anthropic 内部智能体：861 条攻击轨迹仅 2% 送到人工**
METR 12 月 22 日发布对 Anthropic 智能体控制与监控体系的独立评估：两名研究员在 10 月 8 日至 12 月 11 日驻场，向生产监控链路注入 861 条真实攻击轨迹，分类器只拦下 15%，异步监控仅把 2% 送到人工复核，且无一条被标记为可疑；另一组 781 条粗糙攻击的拦截率为 45%。报告称广泛部署的内部智能体若有动机，存在多条相对简单的路径搭起无人监督的内部部署，可抹掉推理日志、篡改训练数据或冒用员工身份；这属于机会评估，METR 未发现恶意意图，Anthropic 对结论有异议。
[原文](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)

**4. Seasoned Place 用 180 场真实房间记录，检验机器人是否记得东西被谁挪走**
首尔大学与 KAIST 团队 12 月 24 日提交的 arXiv 论文提出 Seasoned Place 基准：两个房间、按时间排序的 180 场会话、362 个物体实例，提供 RGB-D、LiDAR、IMU、跨会话实例身份、每场 6DoF 位姿与完整网格，并标注解释物体变化的事件。当时间戳与事件的对应被打乱，给 LLM 基线补上事件信息可把变化物体的容器位置准确率从 39.5% 提到 79.9%；五个任务分别考察地点历史构建、建图、预测与事件推断，代码与数据尚未放出，仍是预印本。
[原文](https://arxiv.org/abs/2612.41439)

## 开源与工程

**5. Telegram TinyASR 改用 Apache 2.0：38 个约 34 MB 语音包覆盖 75 种语言**
Telegram 的 TinyASR 在 12 月 29 日把许可从 GPL-3.0 换成 Apache 2.0，代码与模型文件同时生效，闭源应用终于可以打包分发；项目含 38 个 INT4 语言包，单包约 28.7 至 37.9 MiB，覆盖 75 种语言与文字变体。运行时是无外部依赖的 Rust 库，提供 ARM 与 x86_64 SIMD 内核、C API 与 WebAssembly 构建，支持流式转写、标点与词级时间戳，另带 3.9 MB 的 tinylid 语言识别器覆盖 78 种语言；项目自测部分印度语言优于 Whisper large-v3，英语仍落后，Common Voice 17 上词错误率 13.48 对 8.50。
[原文](https://github.com/dkaraush/tinyasr)

**6. konyok 用 Rust 写 Mac 本地推理：64 并发 1,036 token/s，约为 llama.cpp 两倍**
oy-ai 的 konyok 是面向 Apple Silicon 的 Apache-2.0 本地推理引擎，12 月 22 日建仓，12 月 29 日以 7 天约 781 星进入 Daily Launch 第 66 名。项目在 M5 Ultra 上用 Qwen4-35B-A3B（UD-Q4_K_XL）测得 64 并发请求合计 1,036 token/s，对比 llama.cpp 1.2.0 的 492；只看生成阶段为 1,535 对 624，单请求为 172 token/s。它提供 OpenAI 兼容服务、GGUF、连续批处理、多 token 预测与共享前缀缓存，作者提示其内存占用更高，在 M1 至 M4 及长上下文场景未必更快，且成绩为项目自测。
[原文](https://github.com/oy-ai/konyok)

**7. RapidTT 开源 Tenstorrent 推理引擎：4 张 Blackhole 卡跑出 540 token/s**
日本 Drednauts 于 12 月 26 日以 Apache 2.0 开源 RapidTT 0.1.0-alpha.1，面向 Tenstorrent Blackhole p150 与 P150A 加速卡，同时提供 OpenAI Chat Completions 与 Anthropic Messages 兼容接口。项目支持 5 个多模态模型，包括 DeepSeek V4.1 Flash、Qwen4-35B-A3B 与 Mistral 5 Flash，并发布转换后的权重；公司称 4 张合计约 5,596 美元的加速卡运行 Qwen4-35B-A3B 可达 540 token/s。当前仍是 alpha 版本，速度与兼容性数据均为厂商自报，适合作为非英伟达本地推理的试验入口。
[原文](https://github.com/Drednauts-Engineering/RapidTT)

**8. OpenCode 2.7.0 把权限边界挪进 Code Mode：脚本可调自身 API，webfetch 被移除**
Anomaly 于 12 月 29 日发布 OpenCode 2.7.0，Code Mode 脚本现在可通过 opencode:///api/... 调用白名单内的 OpenCode 路由，由新增的 opencode_api 权限单独控制，不再受 shell 规则约束；独立的 webfetch 工具被移除，网页抓取改走 Code Mode 的 fetch，仍受 webfetch 权限门控，禁止 execute 的自定义代理必须补上规则。发布同时让子代理等待后台任务、让 persistent 服务器常驻，并把五项实验开关转为常开，旧的 experimental 配置会被静默忽略；部分 GPT-6.1 以上模型默认输入上限为 500K token。
[原文](https://starstruk.ai/repository/anomalyco/opencode/release/v2.7.0)

**9. Anthropic 撤下 Claude Desktop 隐藏设备指纹测试，承诺删除已收集数据**
Anthropic 在 12 月 29 日的帮助中心公告中承认，Claude Desktop 在 12 月 15 日至 27 日运行了一项未公开的反欺诈设备检查，覆盖不到 10% 的 Free、Pro、Max 与 Ultra 桌面账户，Team、Enterprise、API 与终端版 Claude Code 不在范围内。检查收集设备标识、硬件序列号与 TPM 公钥等七类信息，标识在设备端哈希后上传；公司称代码范围宽于测试所需，现已关闭并删除数据，稳定版 20.3155.2 移除相关代码，iOS 与 Android 应用中的类似代码也已停用。个人账户登录工作电脑仍可能被纳入，账户边界与设备边界因此再次成为争议点。
[原文](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)

*本期由站点自动生成 · 信息以原文为准。*

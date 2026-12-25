---
title: 腾讯 220B、智谱 754B 相继开源，Agent-Venus 把权限写进训练目标
date: 2026-12-25T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 12 月 23 日至 24 日，开源阵营连出两张旗舰牌：腾讯 Hy4.1 flash 以 220B 总参数、约 12B 激活和 1M 上下文开放权重，官方自测 OSWorld 2.1 任务成功率达 74.9%；智谱 GLM-5.4 把 754B 的 Loop Transformer 权重放上 Hugging Face，并给出 day-0 推理配方。Agent-Venus 则把权限边界写进 MoE 智能体的训练目标，两个尺寸均以 Apache-2.0 仓库发布。研究侧，Decision Assistants 用读者结果奖励后训练 594B 模型，以约 1/50 成本在后果预测上超过 Claude Opus 5.5 与 Gemini 4 Neon；RevLLM 把两阶段课程学习用于网络搜索相关性评判。这期适合关心开源权重、智能体安全与训练方法的人细读，下面逐条展开。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 腾讯 Hy4.1 flash 开放权重：220B 总参数、12B 激活、1M 上下文**
腾讯 12 月 24 日把 Hy4.1 flash 的 BF16 与 INT4 权重放上 Hugging Face、ModelScope 和 AtomGit，模型总参数 220B、每 token 约激活 12B，其中 63.5B 为 Engram 记忆表，42 层网络里有 41 层 MoE、512 个路由专家每次激活 16 个加 1 个共享专家，上下文 1,048,576 token。官方称其 OSWorld 2.1 任务成功率 74.9%，比 Hy4 flash 高 6.8 个百分点，公开测试中响应快约 25%、token 用量减少逾 30%；vLLM 与 SGLang 已提供 day-0 支持，权重采用 Tencent Hy License 1.0，大型 MaaS 需另签协议；对需要本地处理长文档与图片的团队，INT4 版本把显存门槛压低，也允许在自有 GPU 上继续后训练。
[原文](https://huggingface.co/tencent/Hy4.1-flash)

**2. 智谱 GLM-5.4 开源 754B Loop Transformer，78 层跑出 106 层**
智谱 12 月 23 日在 Hugging Face 发布 GLM-5.4 权重，754B 总参数量、约 42B 激活，Loop Transformer 让 78 个存储层按 106 层执行（中间 28 层跑两遍），支持 1M 上下文、128K 输出与文本、图像、视频输入；MXFP8 版约 726.7 GiB，BF16 版约 1.4 TB，vLLM、SGLang、TokenSpeed 与 Transformers 均给出 day-0 配方。这套权重把此前只在 API 与编码套餐里提供的旗舰能力带进自托管，许可证要求年收入超 10 亿美元的 MaaS 厂商先过安全审查，Z.ai API 定价为每百万 token 输入 1.40 美元、输出 4.40 美元；对要自建推理集群的团队，这份权重把选型从 API 价格带回硬件预算。
[原文](https://huggingface.co/zai-org/GLM-5.4)

**3. Decision Assistants：594B 模型学预测行动后果，成本约 1/50**
12 月 22 日提交 arXiv 的论文提出 Reader Outcome Rewards（ROR）：让读者模型用长篇预测回答可验证问题，以此作监督信号，后训练至 594B 参数（论文含 44 页、18 张图）。作者报告模型在后果预测上超过 Claude Opus 5.5 与 Gemini 4 Neon，成本仅约其 1/50，输出更简短，并更忠实地表达口头化不确定性；代码、数据与权重已在项目页放出，思路是把评估锚定在现实世界结果上，而不是让预测自我打分。
[原文](https://arxiv.org/abs/2612.37771)

**4. RevLLM：两阶段课程学习训练搜索相关性裁判**
同一批 12 月 22 日论文里，16 位作者的 RevLLM 用两阶段课程学习训练 LLM 裁判：先用大规模 LLM 生成监督，再转向按相关性指南标注的困难人工样本。作者把网页搜索的噪声监督、异构内容、数据覆盖不均与严格延迟要求一起纳入设计，报告其在相关性准确率、稳定性与区分度上均优于编码器模型、前沿 API 和普通 SFT LLM，并给出工业规模部署的提示设计与训练策略分析。
[原文](https://arxiv.org/abs/2612.37843)

## 开源与工程

**5. 蚂蚁 inclusionAI 开源 Agent-Venus：125B/35B 双尺寸 MoE 智能体**
蚂蚁集团 Venus 团队 12 月 22 日发布 Agent-Venus 系列，含 125B 总参/6B 激活与 35B 总参/3B 激活两个多模态 MoE 尺寸，分别基于 Qwen3.8-Flash-Next 与 Qwen4-35B-A3B，覆盖工具调用、文件处理、浏览器与桌面操作。论文称 125B 版在 20 项能力基准中 17 项单独第一、OSWorld-Verified 达 85.9（模型卡与元数据对参数口径另有差异）；项目仓库采用 Apache-2.0，训练时用反事实对照把意图、证据与权限边界写进监督信号，125B 权重沿用 Qwen 社区许可、35B 为 Apache-2.0；团队还公开了训练与评测方法，主张能力与安全在同一批可执行环境里一起验收。
[原文](https://github.com/inclusionAI/Agent-Venus)

**6. NVIDIA NOCA 0.0.2 登顶 GitHub 日榜，8 个代理跑隔离虚拟机**
NVIDIA 12 月 23 日发布 NOCA 0.0.2，新增对 Qwen、DeepSeek、Kimi、GLM、Gemma、Nemotron 与 Inkling 等模型的自动兼容设置，并可用一个 Go CLI 创建隔离虚拟机与 OpenShell 沙箱，把规划、执行与评估角色分给不同模型端点。官方演示 8 个代理在 8 台隔离虚拟机上并行完成任务，从照片定位到铁路行程规划；项目以 Apache-2.0 开源，当日冲上 GitHub Trending 第一、单日新增约 2,976 星，累计约 10.6k 星，但它仍定位为研究工具而非成品桌面助手。
[原文](https://github.com/NVIDIA/NOCA)

**7. Hermes Agent 两连更：v1.0.8 汇总 416 个 PR，v1.1.0 接入 49 个视频模型**
Nous Research 的 Hermes Agent 在 12 月 19 日至 23 日连续更新：v1.0.8 汇总 416 个合并 PR、2,058 个非合并提交和 154 个关闭 issue，横跨 CLI、桌面端、Microsoft Store、Docker 与 Hermes Cloud，加入错峰定时任务、Webhook 事件排队与更快的 CLI 流式输出；12 月 23 日的 v1.1.0 又加入 49 个 FAL 模型的有向视频生成、Python 插件 SDK beta 与多步电脑操作，并提供 macOS、Windows 与 Linux 安装包。
[原文](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)

**8. CrewAI 1.15.54 收尾：1.15 线补上原生 MCP 与 A2A 委派**
CrewAI 在 12 月为 1.15 线连发七个版本（1.15.48–1.15.54），加入通过 crewai-tools[mcp] 的原生 MCP 支持与 A2A 任务委派，并在此之前补上决策谓词护栏与置信度路由，让多智能体流程在工具调用前能按条件拦截。12 月 19 日的 1.15.54 专门修复默认安装下 crewai 与 crewai-tools 的导入问题，适合正在把原型团队迁到生产编排的开发者对照升级。
[原文](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54)

**9. reverse-api-engineer 冲上 GitHub 日榜：把网站流量变成类型化 API 客户端**
12 月 23 日，kalil0321/reverse-api-engineer 以单日 +324 星升至 GitHub 日榜第 4、累计约 7.9k 星。它用浏览器录制网站实际发出的请求并保存为 HAR，无论浏览者是用户本人还是 AI 代理，随后让模型只为真实用到的端点生成 Python、JavaScript 或 TypeScript 的类型化客户端；项目支持 Claude Code、Codex、Cursor 与 OpenCode 等编码代理，把网页逆向从手工抓包压缩成一次录制加生成。
[原文](https://github.com/kalil0321/reverse-api-engineer)

*本期由站点自动生成 · 信息以原文为准。*

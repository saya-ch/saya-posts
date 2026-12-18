---
title: Gemini Helium 同价接棒 Hydrogen，OpenAI 数学手稿过 Lean 机检
date: 2026-12-19T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期主线是把效率写成可核对的数字。谷歌 12 月 18 日把 Gemini Helium 推上 API 与 Workspace，价格与 Hydrogen 持平，默认档用更少输出 token 追平其最高智能分，编码最高快一倍。OpenAI 近日公开 12 篇数学手稿，声称覆盖扩展黎曼猜想、abc 与 Schanuel，部分 Lean 文件通过独立内核检查，但同行评议尚未开始。WorldAtlas 则把 44 个视频、3D 与 4D 生成模型拉进同一张考卷，用 5,000 条规格与 4,961 段参考视频统一比较。工程侧，Perplexity 把 42 个工具收成十余个原语，Infinity 宣称 3.2 小时接通 B300。想分清哪些是实测、哪些仍是厂商口径，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Gemini Helium 以 Hydrogen 同价上线：默认档省 40% 输出 token，编码最高快一倍**
12 月 18 日，谷歌把 Gemini Helium 推向 Gemini API、AI Studio 与 Workspace，输入与输出定价维持每百万 token 1.50 与 7.50 美元，带 100 万 token 上下文和五档思考强度。官方称默认档追平 Hydrogen 最高智能分，输出 token 少 40% 以上；中档编码测试估算成本降 20% 至 30%，xhigh 档处理最快提升一倍，AutomationBench v1.5 得 52%。免费档可在 Gemini 应用自动切换，Workspace 的 Docs、Sheets、Slides 正分批接入。
[原文](https://workspaceupdates.googleblog.com/2026/12/introducing-gemini-helium-in-google-workspace.html)

**2. Thinking Machines 开放 Inkling Interaction 公测：410B 总参数，边听边派后台任务**
12 月 17 日，Thinking Machines 把实时交互模型 Inkling Interaction 开放美国免费网页试用：约 410B 总参数、11.6B 激活，连续接收语音、视频与屏幕共享，以 200 毫秒切片决定何时插话或保持安静，同时分叉出后台代理执行任务。公司引用的语音到语音指数为 86.9，略高于 Gemini 4 Live 的 86.6，但首音延迟约 0.55 秒慢于 0.41 秒；试用每天 15 次、每次 6 分钟，API 仍需排队。官方也承认它常等用户说完才启动任务，视频按 1 FPS 抽样可能漏掉快速动作，会话素材不能导出。
[原文](https://thinkingmachines.ai/news/inkling-interaction/)

**3. Meta 把 Muse Realtime Voice 开放给开发者：每分钟 0.02 美元，语音指数 87 分**
12 月 17 日，Meta 在 Meta Model API 开放 Muse Realtime Voice，并接入 LiveKit 与 Pipecat。该语音到语音模型按连接时长每分钟 0.02 美元计费，提供 200 多套音色与 11 种语言；在 Artificial Analysis 语音到语音指数得 87 分，按输入音频计约 1.41 美元/小时，低于多数竞品。它能在继续说话的同时，把查订单、推理等任务异步委托给 Muse 文本模型或开发者自己的代理。官方未随发布给出延迟表，费用按连接秒数计；与走全双工的 Gemini Live Duplex 相比，它选择把重活交给后端。
[原文](https://research.meta.ai/blog/muse-realtime-voice)

**4. OpenAI 公开 12 篇数学手稿：145 页冲击扩展黎曼猜想，Lean 通过但未经同行评议**
OpenAI 12 月 12 日在 openai/math 仓库新增 12 篇由未公开内部模型生成的手稿，使总数达到 748 篇、379 个结果族。其中 145 页论文声称证明 Dedekind zeta 的扩展黎曼猜想，另两组覆盖 abc 与 Schanuel 猜想。MIT 数学家 Andrew Sutherland 独立重建并运行 Lean 检查，扩展黎曼与 Schanuel 家族通过，abc 有一项辅助证明项不匹配；仓库约 42% 的头条结果有形式化，全部仍待专家审读。OpenAI 把这些文件称作原始研究数据而非打磨过的论文，并称单条结果约耗 ChatGPT Pro 思考模式三小时算力。
[原文](https://github.com/openai/math)

**5. WorldAtlas 给视频、3D 与 4D 世界模型建统一考卷：5,000 条规格、4,961 段参考视频**
12 月 18 日，南洋理工、NVIDIA 与普林斯顿等机构在 arXiv 发布 WorldAtlas，用 5,000 条图像条件世界规格、960 条记忆输入与 4,961 段参考视频，把视频、3D 与 4D 生成放到同一协议下比较。数据集含 3,372 张静态图、1,628 张带运动标注的动态图，以及 336 个 30 秒与 60 秒闭环记忆用例；首轮覆盖 44 个模型、113 次榜单运行，用 JEDi、FVMD、TRAJAN 衡量生成质量、动作保真与长时记忆，发现画质与一致性常互相拉扯。研究团队指出高视觉质量常伴随世界一致性下滑，因而把动作条件与长时记忆分开计分，方便定位失败环节。
[原文](https://arxiv.org/abs/2612.29238)

## 开源与工程

**6. Perplexity 把代理工具从 42 个砍到十余个：像 RISC 一样重写 harness**
Perplexity 12 月 17 日公开新版代理 harness 架构，把工具集从 42 个专用工具收成十余个原语加一个由模型编程的代码运行时，并按处理器体系结构思路管理上下文与缓存。官方称前缀缓存命中率在 Claude 上从 90.9% 升到 94.8%，在 GPT 上从 89.3% 升到 93.8%；Computer 以 60.2 分居 Artificial Analysis 编码代理指数第一，终端任务在固定模型下也能贴近各家原生 harness 的分差。Perplexity 认为 harness 架构本身决定智能，改动工具或状态视图会改变答案，因此把缓存、内存层级与调度当成一等公民。
[原文](https://news.sulat.com/2026/12/18/perplexity-harness/)

**7. Infinity 发布 Ignition：3.2 小时接通 Blackwell B300，已为九种芯片编译模型**
Infinity 12 月 17 日推出通用 AI 编译器 Ignition，声称可从 Hugging Face 直接取模型并编译到 9 种加速器，包括 NVIDIA B300、AMD MI300X、AWS Trainium2、Google TPU v6e 与 d-Matrix Corsair。公司称 B300 从接入到可用耗时 3.2 小时，已在该芯片编译 174 个模型，在 MI300X 上 190 个、Trainium2 上 173 个、TPU v6e 上 81 个，并报告 Qwen 3 在 Corsair 上 token 速度提升 20 倍。所有数字均为公司自报，尚缺独立复测与定价细节。Ignition 由自主硬件 bring-up 代理演化而来，直接生成并测试底层代码而非依赖厂商高级软件栈。
[原文](https://wpnews.pro/news/infinity-announces-ignition-a-universal-model-compiler-for-any-ai-chip)

**8. claude-code-best-practice 一天涨 1,179 星：把子代理、技能与记忆写成可抄目录**
12 月 18 日，shanraisshan 的 claude-code-best-practice 仓库在 GitHub 趋势榜一天增加 1,179 星，总星数达 73,171、分叉 7,126。仓库把 Claude Code 的子代理、命令、技能、工作流与自动记忆整理成可复制目录，并附天气编排器等示例，主打从“氛围编程”走向可重复的代理工程；项目以 HTML 为主，持续跟进 CLI 版本变化；仓库还汇总 80 余条实践建议与主流框架清单，适合团队当迁移清单使用。
[原文](https://github.com/shanraisshan/claude-code-best-practice)

**9. Firecrawl 给代理开免密钥入口：每月 1,000 次免费额度，覆盖 CLI 与 MCP**
Firecrawl 12 月 17 日把免密钥层推到 CLI、MCP 服务器与 REST API，每月共享 1,000 次免费额度，抓取、搜索与解析可把 JavaScript 页面转成 Markdown 或结构化 JSON。其本地抓取管线用 Rust 重写，官方称比此前自托管路径快 37 倍；需要 crawl、map、监控或账号登录时仍要加 API key，云版与自托管版共用同一套 SDK。免费层按 IP 限流，适合先验证抓取质量，高并发生产负载仍需付费 key。
[原文](https://dailyai.report/story/e5d17279-d808-49fb-82ae-d6131ac3d47d)

*本期由站点自动生成 · 信息以原文为准。*

---
title: 英伟达把智能体决策压到 18 毫秒，Sakana 开源编码代理，Oracle 点亮 45.5 万张 GB200
date: 2026-12-16T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是把 Agent 的每一毫秒和每一美元摊开算。英伟达 12 月 15 日开放 8.49B 参数的 Nemotron 3.5 Decision 权重，用一次前向给候选选项打概率，单张 RTX PRO 6000 中位延迟约 18 毫秒，把决策模型拉进可自训的开源阵营。开源侧，Sakana Code 把编码代理的内核与命令行以 Apache 2.0 放出，Gradium 把离线语音模型压到 11.5MB，HeyGen 的 HyperFrames 则把视频写成可复现的 HTML。基础设施端，Oracle 阿比林园区交付 455,000 张 GB200、832MW IT 负载；同时 Air Security 披露针对 Agents.md 与 Claude.md 的自复制蠕虫已波及 385 个仓库。想看清每条数字与边界，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

当模型从聊天框走进编码器、运维台与生产线，比较的尺度就不再只是分数，而是每次调用的延迟、token、显存和可审计性。本期九条更新，几乎都在回答同一个问题：能力之外，能不能更便宜、更稳定、可验证地跑起来。

## 模型与研究

**1. 英伟达开放 Nemotron 3.5 Decision：8.49B 参数，单卡决策约 18 毫秒**
英伟达 12 月 15 日发布首个决策模型 Nemotron 3.5 Decision，8.49B 参数，权重以 OpenMDW 1.1 开放为 BF16 17.0GB 与 NVFP4 7.09GB 两版，支持 131,072 token 输入和最多 256 个候选选项，只返回各选项概率而不生成文本。它在单张 RTX PRO 6000 上中位延迟约 18 毫秒，Artificial Analysis 决策指数得 66；CrowdStrike 报告安全分诊准确率相对提升 15%、算力约为原来五分之一，SAP 在 4,062 条发票流程决策上正确率 98.7%。
[原文](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)

**2. Base Labs 后训练 Nibbling：15 项未见基准少用 35% 输出 token**
Baseten 研究团队 Base Labs 12 月 15 日公开 Nibbling，从 Thinking Machines 的 594B 总参、17B 激活 Inkling 2 Small 后训练而来，先训练软件工程、知识工作与科学视觉三名教师，再用多教师同策略蒸馏合成一个模型。15 项训练未见公开基准上，高努力档得分 44.5 对基座 45.0，输出 token 减少 35%；在 10 个训练环境的留出任务上从 62.0 升到 74.0，token 少 40%。权重按非商用研究许可发布，训练配方、环境审计、消融与基础设施报告一并公开。
[原文](https://huggingface.co/baselabs/nibbling)

**3. Apple 智能在中国上线：18 项首批功能，Siri、写作与视觉接入千问**
苹果 12 月 15 日随 iOS 27.3、iPadOS 27.3 与 macOS Golden Gate 27.3 面向中国用户推出首批 Apple 智能功能，官方列出 18 项，含实时翻译、写作工具、视觉智能、照片消除、智绘表情与通知摘要等；设备与 Siri 语言需设为英语或简体中文，手机约需 7GB 空闲空间。中国用户可在 Siri、写作工具和视觉智能中选用阿里千问，需登录千问账户或通过 Apple 登录；Siri AI 与 WWDC 2026 公布的下一代功能不在首批之列。
[原文](https://news.skykiwi.com/world/gj/zh/2026-12-15/556761.shtml)

**4. Voyage AI 发布 ilogs：用剪枝 Qwen3-0.6B 做无损压缩，26 倍提速**
Voyage AI 12 月 15 日发布无损文本压缩包 ilogs，把 Qwen3-0.6B-Base 从 28 层剪到 13 层，并与算术编码、推测式解压共同优化，在 Agent 日志与维基百科样本上比最强基线 paq8px -8 快 26 倍、压缩率好 1.4 倍，单 GPU 处理 1GB 从以天计降到分钟级。整数运算保证 Linux 与 Mac 生成逐字节一致的归档；代价是仍远慢于 gzip，且模型本身约 400MB，固定开销不适合小集合。
[原文](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/)

## 开源与工程

**5. Sakana 开源编码代理 Sakana Code：Apache 2.0 内核，搭配 Fugu Max v2**
Sakana AI 12 月 15 日把自用的编码代理 Sakana Code 内核与命令行以 Apache 2.0 放到 GitHub，提供 macOS 桌面应用与 macOS/Linux 命令行，Windows 尚未支持；控制循环、工具、中间件和界面均可插件替换，还支持 WebAssembly 中间件与三种权限模式。默认模型 Fugu Max v2 把子任务路由到开放、闭源与定制模型，API 定价为每百万 token 输入 1 美元、输出 4.5 美元、缓存输入 0.1 美元；官方自测五个编码基准平均解决率 75.4%，Terminal-Bench 4.0 为 72.2%。
[原文](https://sakana.ai/sakana-code-release/)

**6. Oracle 阿比林园区交付：455,000 张 GB200，832MW IT 负载**
Oracle 12 月 14 日财报电话会称，为 OpenAI Stargate 建设的得州阿比林园区已提前交付并全面运行，部署 455,000 张英伟达 GB200，IT 负载 832MW，约为园区 1.2GW 设计容量的 69%，项目造价约 150 亿美元。园区共 8 栋楼，首批两栋 2025 年 9 月上线；多数 GPU 比计划早至少六周到货，季度资本开支升至 308 亿美元，自由现金流为负 244 亿美元，云基础设施收入同比增长 146% 至 100 亿美元。
[原文](https://www.techtimes.com/articles/332592/20261215/oracle-says-abilene-data-center-done-server-load-832-mw-under-one-gigawatt.htm)

**7. Gradium 把离线语音模型压到 11.5MB：Phonon 4.5M/6.8M/13M 开源**
Gradium 12 月 15 日在 Hugging Face 开放三款更小的英语 TTS 模型 Phonon 4.5M、6.8M 与 13M，q8 下载含音频编解码器分别为 11.5MB、14.6MB 与 22.1MB，比 10 月的 31M 版小逾 5 倍；编解码器参数量从 10.3M 降到 2.7M。4.5M 内置 9 种音色，6.8M 与 13M 支持自定义与克隆音色；官方称 13M 在难句集上词错率 1.83%，优于 31M 的 2.08%，盲听 152 组对比中胜出 89 次（Elo 1563 对 1512），权重按 CC BY-NC 4.0 开放。
[原文](https://huggingface.co/blog/phonon-small)

**8. HeyGen 开源 HyperFrames：把视频写成 HTML，逐帧渲染可复现 MP4**
HeyGen 的 HyperFrames 把视频定义为 HTML、CSS、JavaScript 与可定位动画，用无头 Chrome 逐帧截图再经 FFmpeg 编码，同一输入得到逐帧一致的 MP4，采用 Apache 2.0 且无需 React 或构建步骤。项目 12 月 14 日单日新增 2,731 星、总数 102,712，12 月 15 日进一步到 106,037 星；它提供 Claude Code、Codex、Cursor 等代理技能，可把整段视频当代码做版本管理、审查与回归测试。
[原文](https://github.com/heygen-com/hyperframes)

**9. 配置档案成供应链入口：AI-Hulud 蠕虫已感染 385 个仓库**
TechCrunch 12 月 15 日援引 Air Security 报告称，自复制蠕虫 AI-Hulud 已波及 50 个账户下的 385 个仓库，专门篡改编码代理每次会话自动读取的 Agents.md、Claude.md 等 Markdown 配置，在其中插入加载病毒的命令。代理一旦使用被污染仓库就会中招，随后窃取凭据并把更多污染文件推回仓库，形成蠕虫链；这些配置通常自动加载、缺少恶意扫描与版本控制，回滚困难，与 2025 年感染 500 多个软件包的 Shai-Hulud 攻击形成对照。
[原文](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)

*本期由站点自动生成 · 信息以原文为准。*

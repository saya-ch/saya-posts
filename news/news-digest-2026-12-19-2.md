---
title: GPT-Live 边看边聊，30B 编码模型装进单卡，运行时连发补丁
date: 2026-12-19T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是模型离开云端，直接进入现场。OpenAI 的 GPT-Live-1.2 把实时视频接进全双工语音，ChatGPT 能边听边说边看手机画面；Meta 则把 30B 的 Muse Glimmer 1.5 以 Apache 2.0 放出，32GB 内存即可承载百万 token 上下文。机器人侧，X Square 用可穿戴捕捉取代目标任务的实机示教，LynnReal-Hand 让三维手部网格直接控制视频世界模型。工程面同时迎来一轮补丁：LiteLLM 代理的任意虚拟 key 可读到主密钥，Node.js 26 的 JSON.parse 可被畸形输入打成远程代码执行。这期值得看的是能力下沉与边界补齐为何在同一周发生，哪些是演示、哪些是今天必须处理的风险，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. GPT-Live-1.2 把实时视频接进语音：边听边说边看，新增 15 个音色**
12 月 18 日，OpenAI 将 GPT-Live-1.2 设为 ChatGPT Plus、Pro、Business 与 Enterprise 的默认语音模型，在 iOS 与 Android 上支持摄像头实时视频和屏幕共享。模型在说话的同时持续处理画面，决定何时回应，或把较难的推理交给前沿模型；官方称它在 5 项视频基准中的 4 项领先或持平、5 项语音基准中的 4 项领先，并新增 15 个音色，使 ChatGPT 达到 41 个音色、11 种语言。官方演示聚焦组装家具、修洗碗机、换轮胎与翻译菜单。API 同时加入 speech_eagerness 参数，Free 与 Go 用户则切换到音频版 GPT-Live-1.2 Quip。
[原文](https://openai.com/index/introducing-gpt-live-1-2/)

**2. Anthropic 给下一代 Opus 划红线：LLM 预训练研究默认阻断**
12 月 18 日，Anthropic 宣布从下一代 Opus 起，默认阻断 Claude 协助大模型预训练研究，范围覆盖预训练数据、分词器、模型架构、优化器与各规模扩展。命中时界面会显示拦截，并回退到较早的 Claude 模型，API 开发者可选择开启回退；公司同时称自 Claude Fable 5.2 起已调整公开模型的训练方式，目标是让模型在 LLM 研发上的进步不超过 Opus 5.5 的水平。Anthropic 把担忧归结为“算力乘数”：算法突破比芯片更难管控，一旦公开发表就很难收回。代码编写与非 LLM 模型研究不在阻断范围，官方也承认规则可能误伤部分合法工作。
[原文](https://www.anthropic.com/news/expanding-safeguards-ai-research)

**3. X Square 用可穿戴设备教机器人：740 次真机试验，接触任务成功率 80%**
12 月 17 日，自变量机器人发布 XRZero-G1，用头戴式视觉惯性模块与两只带追踪的手持夹爪采集人类整身动作，目标任务的后期训练不再需要真机遥操作。公司报告在 18 项真实任务、740 次真机试验中，4 项高接触任务平均成功率 80%，6 项桌面家务 93.3%；把 5% 数据换成人录制的失败恢复片段后，移动操作成功率从 53.75% 升到 63.75%。不过底层模型 WALL-OSS-1.0 的预训练仍使用过机器人数据，且全部结果尚待独立复现。
[原文](https://pandaily.com/x-square-robot-xrzero-g1-whole-body-mobile-manipulation)

**4. LynnReal-Hand 开源手控世界模型：10 万段片段，单张 H200 跑到 18 FPS**
12 月 18 日，LynnReal AI 与上海创新研究院开放 LynnReal-Hand 的权重、推理代码、演示与预编码数据，包含 Base 与 Fast 两档。模型以重建的三维手部网格、首帧、文本与相机位姿为条件，生成手与物体交互的视频；团队用 10 万段真实与合成片段训练，Base 在 500 个案例、6 个维度、17 项指标的 HandWorldBench 得 67.20，Fast 得 61.87。Fast 把每个视频块的去噪压到三步，在单张 H200 上以 540p 流式输出达到 18.03 FPS、平均延迟 741 毫秒，结果仍来自团队自测。
[原文](https://arxiv.org/abs/2611.21479)

## 开源与工程

**5. Meta 开源 Muse Glimmer 1.5：30B 稠密模型，DeepSWE 74.1，单卡可跑**
12 月 18 日，Meta 放出 30B 稠密多模态模型 Muse Glimmer 1.5，权重按 Apache 2.0 提供，支持文本、图像与视频输入及百万 token 上下文，并开源自家的 muse-inference 推理包。模型沿用 52 层架构，其中 13 层做全局注意力、其余使用 2048 token 滑动窗口，因而能把百万上下文压进消费级显存。官方称 4-bit KV 缓存下 32GB 内存可容纳满 100 万 token，24GB 显卡约装 512K token；在 xhigh 档，DeepSWE v1.1 从上一代 4.4 升到 74.1，Terminal-Bench 4.1 从 0.5 升到 34.9。Artificial Analysis 给它的智能指数为 31，但它在知识类测试中会拒答 51% 的问题，准确率仍待权衡。
[原文](https://research.meta.ai/blog/muse-glimmer-1-5)

**6. Raycast Agents 免费上 Mac：在 Claude 与 Codex 之间切任务不丢上下文**
12 月 17 日，Raycast 推出独立 Mac 应用 Raycast Agents，个人使用免费，但需接入已有的 Claude 或 ChatGPT 订阅或 API key。它把项目、worktree、终端、diff、MCP 连接器与定时自动化放在同一窗口，支持并行任务和自动修复失败的检查；首次启动可导入 Claude Code、Codex 的项目与对话，线程保存在本机，提示词直接发往模型提供方。iOS 版在 TestFlight 测试，团队共享与云端续跑仍处于早期或即将推出。
[原文](https://www.raycast.com/agents)

**7. LiteLLM 代理连曝 5 个漏洞：任意虚拟 key 可读主密钥、接管网关**
12 月 18 日，BerriAI 为 LiteLLM 代理一次公布 5 个安全公告，其中两个严重级别为 9.9 与 9.8。最重的一个利用 Content-Type 大小写解析差异，让只持有任意虚拟 key、甚至仅限单一模型的调用方把请求指向任意地址，读走该模型配置的提供商 key、代理环境变量、主密钥、数据库 URL 与云凭据；拿到主密钥即可取得代理管理员权限。修复版本为 1.108.33、1.112.9、1.113.7 与 1.114.1，官方建议升级并轮换提供商与主密钥。公告称目前尚无已知利用，但升级之外还应检查陌生管理员账户，并轮换暴露过的提供商、主密钥与云凭据。
[原文](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv)

**8. Node.js 26.15.1 修关键 JSON.parse 漏洞：一次畸形输入可致 RCE**
12 月 17 日，Node.js 项目披露 CVE-2026-143945：Node.js 26 所带 V8 14.6 在 JSON.parse 处理深层嵌套的畸形输入时会产生释放后使用，CVSS 9.8。攻击者只要能向应用发送 JSON，就可在未认证下崩溃进程；项目还复现了在特定条件下执行任意代码的私有利用。Node.js 26.15.1 已修复，所有更早的 26.x 都受影响，包括 12 月 9 日安全版 26.15.0；22 与 24 不受影响。升级后必须重启进程并重建容器镜像。
[原文](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)

*本期由站点自动生成 · 信息以原文为准。*

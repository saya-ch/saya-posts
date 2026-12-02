---
title: 4B 研究代理逼近 397B，开放权重下沉到实验室与机器人
date: 2026-12-02T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期把镜头对准“开放权重进了谁的机房”。Ai2 的 DR-Tulu2-4B 只用 4B 参数，在十项深研基准上平均 49.3 分，离 397B 的 Qwen3.5 只差 0.9 分，训练搜索账单从 4,548 美元压到 17.52 美元。Google DeepMind 的 CellGemma 把 5.64 亿个细胞状态装进 4.5B 有效参数，单张工作站显卡就能跑虚拟药筛，等于把筛选从集群拉回实验台。工程侧，MCP 服务器开始随工具发技能，Gemini 2.5 的两个模型名在 12 月 1 日被悄悄改道，LingBot-Map 2.0 把 5.2 公里轨迹误差从 31.12 米砍到 4.72 米。这些发布指向同一件事：开放权重正从“能跑”转向“能交付”。想核对每个数字的边界与许可证差异，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. CellGemma 把虚拟药筛压到单卡：5.64 亿细胞状态，32 项评测全超均值**
Google DeepMind 12 月 1 日以 Apache 2.0 开放 CellGemma，模型基于 Gemma 4 E4B、4.5B 有效参数，用 5.64 亿个细胞状态训练，覆盖小分子药物、细胞因子、CRISPR 与患者肿瘤四类干预；官方称它在 32 项基因响应评测中全部超过“总体平均”基线，捕捉到的真实生物信号比简单统计均值多近 50%，并在甲状腺癌细胞系上筛出能提高 GPNMB 表面表达、使 CAR T 清除肿瘤的药物。模型只需一张现代工作站显卡，但官方明确只限研究与药物发现，不能用于临床诊断或临床决策。
[原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma)

**2. Ai2 开源 4B 深研代理：十项基准平均 49.3，训练搜索费降到 17.52 美元**
Ai2 12 月 1 日开源 DR-Tulu2-4B，以 Qwen3.5-4B 为底、纯强化学习训练、Apache 2.0，不蒸馏任何教师模型。它在 10 项深研基准里 9 项领先同类开源代理，平均 49.3 分，与近 100 倍参数的 Qwen3.5-397B-A17B 只差 0.9 分；配套 DR-Anything 把网页提前抓成本地检索环境，单次训练搜索费从 4,548 美元降到 17.52 美元，检索等待从 186 秒降到 0.8 秒。训练上下文 128K、单题最多 150 次工具调用，官方称模拟环境迁到真实网页没有观察到落差。
[原文](https://allenai.org/blog/dr-tulu2)

**3. Mistral 开源 Clipstral：1.24B 参数把图片、16 帧视频与长文本压进同一空间**
Mistral 11 月 30 日发布 Clipstral（Mistral Multimodal Embed），1.24B 参数、Apache 2.0，把图片、16 帧视频片段与多语言文本压进同一个 1,024 维空间。视觉塔 409M、视频编码器 50M、文本塔 783M，图片按原始分辨率与长宽比输入，文本不设固定长度上限；官方在 37 项检索与分类基准上与 14 个开放编码器对比，称其在 4B 以下开放模型中图文与视频检索最强，单张 H100 或 H200 即可部署；在 36 种语言的 XM3600 上，它报告的平均 R@1 为 59.7，非英语与英语几乎持平。
[原文](https://mistral.ai/news/mistral-multimodal-embed)

**4. Seed Audio 1.5 单次生成拉到 6 分钟，30 多种语言视频翻配**
字节 Seed 11 月 30 日发布 Seed Audio 1.5，把单次生成时长从 2 分钟拉到 6 分钟，支持文本、音频与视频三种参考，单次最多 6 段参考音频，视频翻配覆盖 30 多种语言。它能把人声、音效、环境声拆成独立轨道，并把时间戳控制从对白扩展到音乐与音效；官方主观评测里，四类时间戳任务可用率均超 85%、优良率超 73%，分离人声可用率超 96%，但承认长音频仍会漏指令、分轨仍有泄漏。
[原文](https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production)

## 开源与工程

**5. MCP 服务器开始随工具发技能：按需加载，工具定义上下文省 85%**
Anthropic 11 月 24 日在 MCP 两周年把 Skills over MCP 推进公测：服务器可以在工具旁附带 SKILL.md 形式的技能，Claude 只在需要时加载，技能随服务器更新，用户不用单独安装；Tasks 与 Elicitation 同时转正，前者让服务器后台跑长任务，后者在花钱或删数据前弹表单确认，File Uploads 也已在路上。官方给出的规模是月 SDK 下载超 7 亿、Claude 连接器超 1 万个，工具检索在多服务器场景可把工具定义占用的上下文砍掉 85% 以上；对做 Agent 平台的团队，这相当于把权限边界与操作流程从提示词挪到了随服务器版本走的文件里。
[原文](https://claude.com/blog/skills-over-mcp-tasks-and-more)

**6. Gemini 2.5 两个模型名 12 月 1 日改道，采样参数与预填回合被移除**
Google 12 月 1 日按计划把 gemini-2.5-pro 的请求自动改道到 gemini-3.8-flash，gemini-2.5-flash 改道到 gemini-3.5-flash-lite，并按新模型计费；改道不是无损替换：thinking_level 取代 thinking_budget，temperature、top_p、top_k 与 candidate_count 被移除，函数调用缺 thought_signature 会直接返回 400，预填模型回合也不再支持，gemini-2.5-flash-lite 则不受影响。仍在硬编码旧模型名的服务，等于在没有改一行代码的情况下换了模型，Google 建议在 12 月 11 日前按迁移指南改完模型串与参数。
[原文](https://ai.google.dev/gemini-api/docs/deprecations)

**7. LingBot-Map 2.0 把 5.2 公里轨迹误差从 31.12 米压到 4.72 米**
蚂蚁集团旗下 Robbyant 11 月 27 日开源 LingBot-Map 2.0 与 LingBot-Navi：前者在 5.2 公里、近 1.9 万帧的城市轨迹上把平均轨迹误差从 31.12 米降到 4.72 米，降幅近 85%，在单张 RTX 5090 上跑到 27.51 FPS；后者把空间记忆跨任务保留，GOAT-Bench 子集成功率 68.60%，比六个对照中最好的高 10.36 个百分点。需要留意许可证：Map 2.0 的代码与权重是 CC BY-NC 4.0、不能直接商用，Navi 采用 Apache 2.0。
[原文](https://finance.yahoo.com/technology/ai/articles/robbyant-open-sources-lingbot-map-081000995.html)

**8. 2B 文档模型读 10 种非洲语言：字符错误率 2.9%，千页算力 0.22 美元**
Amini 11 月 25 日开源 Soma-1X Lite，2B 参数、Apache 2.0，基于 Qwen3.5，专读手写档案、表格与褪色纸张；官方称它在 olmOCR-Bench 拿到 84.7 分，在覆盖 10 种非洲语言的内部测试集上平均字符错误率 2.90%，其中 7 种语言表现最好。单张 RTX PRO 6000 每小时可处理约 1.5 万页，按每小时 3.36 美元的云算力折算，每千页约 0.22 美元；它已在巴巴多斯与博茨瓦纳的政府档案中试用，但榜单与成本均为自家口径，尚无独立复测。
[原文](https://www.amini.ai/blog-post/introducing-soma-1x-lite-a-2b-model-for-document-intelligence)

*本期由站点自动生成 · 信息以原文为准。*

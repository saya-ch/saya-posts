---
title: 150 页证明过了 Lean，欧洲 9B 连训练日志一起开源
date: 2026-12-14T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期把镜头对准“可复现”与“默认值”。OpenEuroLLM 12 月 8 日放出 Prelude 9B：9B 稠密基座、约 10 万亿 token、35 种语言，权重、中间检查点、训练数据、代码与日志全部 Apache 2.0，多语言均分 0.67 追平 Qwen3.5 9B。OpenAI 12 日公开 12 篇数学手稿，其中约 150 页的广义黎曼猜想证明通过了 MIT 学者的 Lean 检查，但形式化通过不等于同行评议。工程侧，Letta 默认 compose 把 PostgreSQL 超级用户口令设成 letta/letta，CVSS 9.3；GitHub Copilot 在 14 日一次性下架六个模型；NVIDIA Nanolize 用隔离的写码与测试代理把代码压掉近六成。哪些数字能复现、哪些默认值该改，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. OpenEuroLLM 放出 Prelude 9B：连训练数据与中间检查点一起开源**
欧洲 consortium OpenEuroLLM 12 月 8 日发布首个官方模型 Prelude 9B：9B 稠密、纯文本基座，沿用 Qwen3 的 36 层结构，在 CINECA 的 Leonardo 超算上用 1,024 张 GPU 训练约 10 万亿 token，覆盖 35 种语言，并自训 256k SentencePiece 词表。它把权重、pre-anneal 与 post-anneal 检查点、中间检查点、训练数据、配置、代码、W&B 日志和评测结果一并按 Apache 2.0 放出，19 个基座检查点都有公开分数。多语言基准七组平均 0.67，与 Qwen3.5 9B 持平，高于 Llama 3.1 8B 的 0.59；英文平均 0.68，仍低于 Qwen 的 0.75。该模型没有指令微调、对齐或安全过滤，官方明确说不能直接当聊天助手用。项目总预算 3,740 万欧元，其中 2,060 万来自欧盟 Digital Europe 计划，这条“全流程公开”的路线比分数更值得研究机构关注。
[原文](https://openeurollm.eu/blog/prelude-announcement)

**2. OpenAI 公开 12 篇数学手稿：150 页广义黎曼猜想证明通过 Lean 检查**
OpenAI 12 月 12 日在公开仓库上线 12 篇新数学手稿，其中一篇约 150 页，声称证明覆盖所有数域的 Dedekind zeta 函数的广义黎曼猜想；仓库目前收录 748 篇手稿、379 个家族。该证明依赖另外两篇 AI 生成论文，篇幅分别超过 200 页与 100 页。MIT 数学家 Andrew Sutherland 用 Claude Code 独立检查机器可读的 Lean 形式化：广义黎曼猜想部分通过了他跑的全部测试，几个版本的 abc 猜想也通过，另有一条陈述因辅助引理不一致而未过。关键边界是：Lean 只校验写进代码的陈述，并不能证明它与手稿主张一致，手稿也尚未经同行评议。数学家 Abhishek Saha 直言它“像超人类 AI 做的一场迷幻梦”，形式正确与人类可理解之间仍有距离。
[原文](https://dataist.ai/news/openai-publishes-a-riemann-hypothesis-proof-called-alien)

**3. Ataraxis Breast CTX 从病理切片算化疗获益：4,515 人里挑出 478 人**
12 月 9 日在圣安东尼奥乳腺癌研讨会（SABCS 2026，GS1-1）上，研究团队报告 Ataraxis Breast CTX 的 TAILORx 回顾分析：模型把常规病理切片的数字图像与临床数据一起输入，用因果模型估计同一患者“化疗”与“不化疗”的结局差异。在 4,515 名 Oncotype DX 中间评分患者中，它把 478 人（10.6%）划入“高预测获益”组；这组 5 年无病间期为化疗加内分泌治疗 95.2%、单用内分泌治疗 89.6%，相差 5.6 个百分点。其余 4,037 人两组均为 97.8%，没有观察到差异。要注意 TAILORx 的治疗是随机分配、并非由模型决定，这是一次回顾性分析；但它在预后与化疗获益上同时跑赢 21 基因复发评分，说明常规切片里还有未被读出的信息。
[原文](https://www.drozdogan.com/en/ai-identifies-who-is-likely-to-benefit-from-chemotherapy-in-breast-cancer-with-an-intermediate-oncotype-score-a-tailorx-analysis/)

## 开源与工程

**4. GitHub Copilot 今天下架六个模型：Kimi K3 没有指定替代**
GitHub 12 月 14 日从所有 Copilot 入口移除六款模型：Claude Fable 5、Claude Haiku 4.5、Gemini 3.8 Flash、Gemini 4 Argon、Grok 4.6 与 Kimi K3，覆盖 Chat、行内编辑、ask/agent 模式与代码补全。通知在 11 月 13 日发出，替代关系分别是 Fable 5.2、Haiku 5.5、Gemini 4 Hydrogen、Gemini 4 Carbon 与 Grok 4.7，只有 Kimi K3 还没公布继任者。价格并非中性：Haiku 5.5 每 token 约为 Haiku 4.5 的十分之一，Fable 5.2 比 Fable 5 便宜 20%，Gemini 4 Hydrogen 却是 3.8 Flash 促销价的两倍，Gemini 4 Carbon 自 12 月 1 日起涨到每百万 token 输入 4 美元、输出 20 美元。Business 与 Enterprise 默认会自动启用替代模型，但 Fable 家族不在默认启用范围，需要管理员手动打开并接受数据保留条款；把模型名写死在脚本里的团队，今天就会收到 404。
[原文](https://threatfrontier.com/articles/github-copilot-retires-six-models-december-14)

**5. Letta 默认配置把数据库交给公网：CVSS 9.3，口令就是 letta**
12 月 12 日公开的 CVE-2026-150649 影响 Letta 0.16.8 及以前版本：官方 compose.yaml 把 PostgreSQL 的 5432 端口发布到宿主机，init.sql 又建了一个用户名为 letta、密码同为 letta 的超级用户，任何能连到该端口的人都能读写所有租户的 agent、消息与密钥，还能借 COPY FROM PROGRAM 在容器里执行系统命令。CVSS 4.0 评分 9.3，3.1 评分 9.8。另一半问题更早：10 月 20 日的 CVE-2026-77936 指出，默认部署没有设置 LETTA_SERVER_SECURE，密码中间件根本不会挂载，8283 端口上的 POST /v1/tools/run 可直接跑任意 Python。项目约有 2.57 万星，目前没有补丁版本，Python 服务端已停止维护；仍在自托管的团队应先切断 5432 与 8283 的外部访问、轮换全部密钥，再迁移到受支持的分支。
[原文](https://hol.org/blog/letta-150649-default-database)

**6. NVIDIA Nanolize 让代理重写仓库：代码平均少 58.8%，1,318 项检查全过**
NVIDIA Research 12 月 13 日公开 Nanolize：它不是新模型，而是套在现有编码代理外面的 harness，把仓库按“调用方真正依赖的行为”重写成一个更小的 nano 版本，代码已上 GitHub，技术报告在 arXiv。关键设计是写代码与写测试彻底隔离：测试设计者先在原仓库上加强检查并冻结，且看不到新代码；作者在看不到测试的情况下重写；最后由确定性的验证器（不是模型）判定，并要求在新环境里干净安装。14 个项目、7 种语言平均少 58.8% 的 token，603 项检查全部通过；9 个完整 Python 仓库平均少 45.3%，715 项检查全过；23 个仓库合计 1,318 项检查通过。Detectron2 的代理任务 token 下降 36.5%。作者也提醒，测试只覆盖它检查到的函数，真实收益取决于项目与后续任务频率，换仓库前得先挑好测试。
[原文](https://wisevoter.com/world/2026/12/13/nvidia-nanolize-ai-agents-rebuild-code)

**7. Hindsight 把代理记忆做成四张网：同一 20B 基座从 39 涨到 83.6**
MIT 许可的 Hindsight 12 月 11 日冲到 GitHub Trending 首位，单日涨约 2,200 星，总量 6.45 万，近 30 天增加 6,700 星。它把记忆拆成世界事实、经历、观察与心智模型四类，配 retain、recall、reflect 三个操作：写入时由模型抽取自洽事实，召回时并行走向量、BM25、实体图与时间四种检索，再用 RRF 融合、交叉编码器重排。官方称在 LongMemEval 上，同一个 20B 基座接入记忆层后从 39 升到 83.6，提升 44.6 分，模型本身没换；该结果由弗吉尼亚理工 Sanghani 中心与《华盛顿邮报》的研究者复现。它支持一条 Docker 命令自托管、25 家以上模型供应商、MCP 服务与编码代理集成，但基准数字仍由维护者主导，换栈前最好用自己的长对话样本复跑。
[原文](https://github.com/hindsightai/hindsight)

**8. tela 用单个 C++ 二进制跑 MiniMax-H3：比 ComfyUI 快 81%，显存压到 3GB**
11 月 29 日建仓的 sfumato-ai/tela 在 12 月 12 日单日涨 201 星，一周增加约 1,466 星、总量约 1,600。它把 MiniMax-H3 系列（Ref2VA、FL2VA、H3-Image、pi-H3）从 Python 节点图里拽出来，做成 C++20/CUDA 单二进制：tela render、serve、doctor、quantize 四个子命令，外加 HTTP 服务与代理 skill，面向“代理直接跑代码”而不是人拖线。仓库提供 11.8GB INT4 与 12.8GB NVFP4 两套预校准权重，按加载设备自动选精度，并用 hugepage 流式加载把门槛压到 3GB 显存，支持原生 4–16MP 静帧。官方称比 ComfyUI 快 81%；第三方在 RTX 3080 Ti、0.8MP 下实测从 8 分 35 秒降到 4 分 17 秒。需要留意的是仓库没有 LICENSE 文件，默认不可自由复用，商用前必须先谈授权。
[原文](https://github.com/sfumato-ai/tela)

*本期由站点自动生成 · 信息以原文为准。*

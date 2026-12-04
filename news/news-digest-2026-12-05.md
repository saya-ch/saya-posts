---
title: 格密码论文撞上后量子迁移指引，8B 流模型一次解码 6.5 个 token
date: 2026-12-05T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期的主线是“标准被推了一下，但还没有倒”：Anthropic 11 月 30 日的四篇格密码论文给出针对 ML-KEM 与 ML-DSA 的“银河级”量子算法，最小参数集仍要超过 2^1000 次量子操作，同周 NSA、CISA 与八家科技公司发布后量子迁移指引，今天的数据并没有被破。研究侧，Black Forest Labs 的 FLUNG 8B 把流模型做成一次草拟 128 个 token 的语言模型，NeurIPS 的近 8,000 篇论文则暴露前沿实验室只占 0.3% 的作者份额。工程侧，llm-d 把 SGLang 升为一等后端，三级 KV 缓存把首字延迟压到 3.43 秒；AWS 的 Project C2 用自动推理在 22 个开源项目里挖出 800 多个并发缺陷；Baseten 以 300 亿美元估值说明推理正在变成真生意。这些数字背后的口径与边界，正文逐条展开。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Anthropic 四篇格密码论文：ML-KEM 与 ML-DSA 遭遇“银河级”量子算法**
Anthropic 11 月 30 日公开 4 篇格密码论文，主论文给出针对结构化格的准多项式量子算法，直指 NIST 的 ML-KEM 与 ML-DSA 两个标准；即便最小参数集 ML-KEM-512 与 ML-DSA-44，也要超过 2^1000 次量子操作，21 人评审组 CIRG 因此称其为“银河级”攻击。4 篇论文共 541 页，附 Lean 4 形式化，132 条主命题与 190 条补充命题全部机器校验，结果由未公开的 Claude 研究模型辅助发现。Anthropic 明确说它对今天的系统没有实际影响，但下调了对结构化格的长期信心，建议混合部署与加密敏捷。12 月 2 日，NSA、CISA 与 ONCD 另发“立即向后量子迁移”指引，亚马逊、苹果、谷歌、微软、OpenAI 等八家公司联署，三方同时强调当前不存在立即且广泛的威胁。
[原文](https://www.nature.com/articles/d41586-026-03913-3)

**2. Black Forest Labs 放出 FLUNG 8B：流模型一次草拟 128 个 token**
Black Forest Labs 12 月 4 日在 Hugging Face 发布 FLUNG 8B：一个 7.9B 参数（含嵌入 9.0B）的语言流模型，用变分流匹配在约 1T token 开源数据上从零训练，再做对话后训练。它一次并行草拟 128 个 token 再迭代精修，默认采样器每前向出 4.8 个 token，32 步加早停可到 6.5 个，官方称各基准与完整 64 步去噪相差不超过 2 分。权重以 CC BY-NC 4.0 开放，仅限非商业研究，单卡可跑，配套论文为《Towards Training Your Language Flow Model from Scratch》。
[原文](https://huggingface.co/black-forest-labs/flung-8b)

**3. NeurIPS 近 8,000 篇论文，OpenAI 与 Anthropic 只占 0.3% 作者**
下周开幕的 NeurIPS 2026 将接收近 8,000 篇论文，是十年前的 13 倍多；但据《自然》12 月 4 日报道，OpenAI 与 Anthropic 的研究者只出现在其中 0.3% 的作者名单里，谷歌（含 DeepMind）则有 330 篇入选。报道把落差归因于商业竞争与算力门槛：前沿实验室更愿意发博客与技术报告，而不是把核心工作交给同行评审。会议规模在涨，可复核的前沿工作在缩，这个反差比任何单篇论文都更能说明 2026 年的研究生态：模型细节往往先在博客里出现，几个月后才以论文形式补上，评审能校验的只是迟到的版本。
[原文](https://www.nature.com/articles/d41586-026-02726-8)

**4. 开放权重落后闭源前沿 93 到 177 天，差距在 12 月继续拉大**
Sebastian Raschka 12 月 3 日按 Artificial Analysis Progress Index v1 重算开放权重与闭源前沿的差距：Kimi K3.1 Pro 发布时相当于 64 天前的闭源水平，到 12 月 3 日已落后 93 天；亚马逊 Ergo 发布时落后 175 天，三天后扩大到 177 天。作为对照，Llama 3.1 405B 当年只落后 71 天，DeepSeek-R1 落后 130 天，Kimi K3 落后 95 天。结论不是“开源变慢了”，而是闭源前沿仍在加速，Claude Fable 5.2 已把该指数推到 368。Raschka 特意固定了指数版本，避免榜单换题造成的跳变，这也让“落后多少天”第一次有了可横向比较的口径。
[原文](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)

## 开源与工程

**5. llm-d 把 SGLang 升为一等后端：三级 KV 缓存把首字压到 3.43 秒**
llm-d 12 月初把 SGLang 升为与 vLLM 并列的一等后端，接进 GLM-5.2 的 Kubernetes 参考部署：SGLang 的 Wide-EP 运行时改由 llm-d 做前缀感知路由与预填充/解码分离，KV 缓存按 HBM、主机内存、共享存储分三级。16 卡 1P1D 实测中，把被驱逐的 KV 卸到主机内存后命中率维持 85%–95%，并发 128 的输出从 319 提到 1,257 tok/s（3.94 倍），中位首字从 174.2 秒降到 20.1 秒；扩到 32 张 H200 再降到 3.43 秒，输出 1,903 tok/s。共享 L3 还能在 Pod 故障时以 99.94% 命中率恢复 108 万 token 的会话。
[原文](https://llm-d.ai/blog/serving-glm-5-2-sglang-tiered-kv-cache-on-llm-d)

**6. AWS Project C2：代理写形式化规格，自动推理挖出 800 多个并发缺陷**
AWS 在 re:Invent 2026 端出 Project C2：让代理先写出代码“应该做什么”的形式化描述，再用自动推理在数百万种事件顺序里验证，每条可疑缺陷都附一个可复现测试。AWS 称已在 22 个常用开源项目里找到 800 多个 bug，集中在并发、时序与分布式系统问题，部分可导致数据丢失或服务整体不可用；同一套方法已用于 Aurora、DynamoDB 与 EBS。目前只开放受限预览，官方理由是担心被用来反向挖掘漏洞：能自动证明“这里有问题”的工具，同样能帮攻击者更快定位入口。
[原文](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)

**7. Baseten 30 亿美元 G 轮，估值半年从 130 亿翻到 300 亿**
Baseten 12 月 3 日完成 30 亿美元 G 轮，估值从 6 月的 130 亿美元跳到 300 亿：本轮分两笔交割，估值分别为 260 亿与 300 亿美元，由 Sands Capital 与 Altimeter 领投，英伟达、General Atlantic 等跟投。公司称年化收入自 6 月以来翻了三倍，累计融资超过 50 亿美元。它把推理铺在 20 多家云、100 个集群上，卖点不只是托管，还包括网关、护栏、代理沙箱，以及用客户数据后训练开放权重的 Loops——开放模型越流行，这类“替企业把权重跑起来”的生意越像基础设施。
[原文](https://www.generalatlantic.com/media-article/baseten-raises-3-billion-to-help-companies-build-durable-intelligence)

**8. Hermes Agent v0.23.6：586 个 PR 滚成稳定版，消息平台全部插件化**
Nous Research 12 月 1 日发布 Hermes Agent v0.23.6，把 v0.23.5 以来约 586 个 PR 滚成一个稳定版，覆盖 CLI、安装器、微软商店、Docker 与 Hermes Cloud。这一版把飞书/Lark、QQ Bot、钉钉、微信从内核拆成插件，老用户会自动装回、飞书默认安装但保持空闲；同时移除 ByteRover 与 RetainDB 两个记忆后端。完整整理版说明留到 v0.24.0，官方把它定位为补丁版，升级重点是插件化与记忆层收敛——消息平台的适配从此可以独立发版，不必再等主仓库的节奏。
[原文](https://github.com/NousResearch/hermes-agent/releases)

*本期由站点自动生成 · 信息以原文为准。*

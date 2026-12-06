---
title: AI 称证伪四维光滑庞加莱猜想，2.8 万篇论文被写成 Lean
date: 2026-12-07T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本周最值得看的是“AI 产出研究”从口号变成可核查的账本。OpenAI 12 月 4 日放出 6 篇共 465 页手稿，称内部模型构造出异种四维球、证伪光滑庞加莱猜想，但 Lean 证明并未完整覆盖，也尚无具名同行公开复核。DeepMind 则把 27,939 篇论文译成 Lean 4，1,109 篇被标出关键结论存疑，翻译本身同样未经人工核对。评测侧，Berkeley 的 FantasticML 让代理在 45/48 项 ML 任务上超过人类最好方法，Scale 的 RSI Bench 却显示最强模型只缩小 29.7% 的差距。工程侧，微软 Freehand 用 202 词提示和一把 shell 在 11/11 项测试中胜出，成本低 49%。这些数字该怎么读、边界在哪，正文逐条拆开。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. OpenAI 称内部模型证伪四维光滑庞加莱猜想，6 篇手稿共 465 页**
12 月 4 日，OpenAI 在 openai/math 仓库以“family 381”合并 6 篇手稿，主论文 177 页，用 Khovanov 同调与非阿贝尔单极子两条独立路线构造“异种四维球”，并给出 −8√2π 的 Yamabe 不变量；配套 Lean 4 形式化有 296 个文件，但发布时并未构建运行，也尚无具名拓扑学家公开复核。仓库自述这些是“原始研究数据”，736 篇手稿、376 个家族中绝大多数由未公开内部模型生成，平均每个结果消耗约 3 小时 ChatGPT Pro 级算力；若结论成立，这将是低维拓扑数十年来最重要的结果之一。
[原文](https://github.com/openai/math)

**2. DeepMind 把 27,939 篇论文译成 Lean 4，1,109 篇被标“关键结论存疑”**
12 月 2 日至 4 日，Google DeepMind 在 GitHub 连开 42 个按年代划分的仓库，发布 Formal Papers：27,939 篇数学与计算机论文被 Gemini 4 转写为可编译的 Lean 4 项目，底层 PaperLib 含 85,809 个 Lean 文件，约为 Mathlib 主目录 8,754 个文件的十倍，也是目前公开规模最大的 AI 形式化论文集合之一。项目用“Refuted Key Results”标出 1,109 篇（4.0%）在形式化后无法证明、甚至找到反例的结果，但 README 明确警告翻译由 AI 自主完成、未经人工审阅，“不匹配”不等于原论文错误。
[原文](https://github.com/google-deepmind/formal-papers)

**3. FantasticML：代理在 45/48 项 ML 研究任务上超过人类最好方法**
Berkeley 牵头的 FantasticML 论文 12 月 2 日挂上 arXiv，5 日经 BAIR 博客公开，48 道题覆盖 7 个 ML 子领域，每题至少两名专家复现基线；7 款前沿模型以编码代理方式运行 6 至 30 小时，至少一款在 45 题上超过人类 SOTA。Claude Fable 5.2 以 34.7 分居首、单独赢下 34 题，人类 SOTA 均分 28.9；但专家评审指出多数获胜方法只是把已有技术重新组合，完整跑一遍 48 题约需 3,000 H100 小时；作者同时放出轻量数据集 FanML-Alchemy，它与完整基准的相关系数为 0.92，用来低成本追踪模型进度。
[原文](https://arxiv.org/abs/2612.03329)

**4. Scale AI 的 RSI Bench：最强模型只缩小 29.7% 的自我改进差距**
Scale AI 12 月 2 日发布 RSI Bench，约 60 名研究者贡献 45 道题、覆盖 10 个 AI 研发环节，13 个模型各跑 3 次、每次最多 12 个 H100 小时。GPT-6.2 Astra 以 29.7 分领先，Claude Fable 5.2 为 27.4，四款开放权重模型只有 5 至 9 分；基础设施与系统类任务最强模型能缩小 39%–44%，但预训练环节没有任何模型平均超过 6.2%，7 道题上全体提升不足 10%；Scale 也提醒，每个模型只配一种 harness 与推理设置，分数同时反映模型和外壳。
[原文](https://labs.scale.com/rsi-benchmark/blog)

## 开源与工程

**5. MiniMax 公开 Forge V2.0：3T 参数、1M 上下文、万卡集群的 Agent RL**
MiniMax 12 月 4 日公开 Forge V2.0，把 M4 训练所用的 Agent 强化学习栈推到 3T 参数、1M 上下文与 10,000 张加速卡规模。新架构把预填充与解码拆成 Fast MegaEngine，用预测式调度削掉长尾 rollout，并把 Agent 接入、通信协议与任务编排外移到 AFlow；配合统一 Checkpoint 服务、按增量热切换专家的 MOPD 与 FP4 训练配方，支撑每天数十个领域专家 RL 任务并行。相比 V1.0 只回答“黑盒与白盒 Agent 能不能端到端训练”，这一代把重点换成了万卡规模下的稳定性、正确性与吞吐。
[原文](https://www.minimax.io/blog/forge-v2)

**6. 微软 Freehand：202 词提示、一把 shell，11 项测试全胜且便宜 49%**
微软研究院 12 月 1 日发布 MIT 许可的 Freehand，系统提示仅 202 词、约 0.35K token，而 Codex CLI、Gemini CLI、Claude Code 分别为 15.1K、9.5K、8.5K；它只给模型一个 bash 工具，让模型自行编辑 transcript.json 作为记忆。论文称在 5 个领域、3 个模型家族的 11 项设置中全部胜过各家官方 harness，平均高 5.1 分、成本低 49%，对手耗时多 17%–62%；GitHub 12 月 6 日已有 3,109 星，v0.1.3 仍是 alpha、无沙箱。
[原文](https://arxiv.org/abs/2612.02442)

**7. OpenAI 开源 mcpfs：把 MCP 服务器挂成只读文件系统**
12 月 1 日，OpenAI 以 Apache-2.0 发布 Rust 写的 mcpfs，用 FUSE 或 virtio-fs 把 MCP 服务器挂载为目录：resources 与 skills 是普通文件，每个 tool 是可执行 bash 脚本，--help 直接打印名称、描述与参数 schema。这样只带 shell 的编码代理用 ls、cat、grep 就能调 MCP，无需客户端库；但 README 明确称其为“开发者演示”，每次工具调用有 5 秒硬上限，且仅支持 Linux，不宜直接上生产，其定位更像是把 MCP 当成一种可挂载的形状与传输，而非必须塞进 harness 的协议。
[原文](https://github.com/openai/mcpfs)

**8. Vals AI 开源 Valkyrie，SWE-bench Verified 从 12 小时压到 1 小时内**
Vals AI 12 月 4 日把内部评测平台 Valkyrie 以 AGPL-3.0 开源，提供 CLI、终端 UI 与 Python SDK，可自由组合 agent、模型和数据集，由平台负责沙箱、凭证隔离、日志与评分。官方称过去跑完 500 题的 SWE-bench Verified 要占用一台 EC2 实例最多 12 小时，Valkyrie 通过把任务分发到云沙箱压到 1 小时以内，同一套设施已累计跑过数十万次评测，把过去每家 benchmark 各自的 runner、评分器与凭证管理收敛成一套。
[原文](https://www.vals.ai/blogs/valkyrie)

**9. Databricks 的自适应准入控制：无辜租户可用性从 91.43% 升到 99.79%**
Databricks 12 月 4 日披露 Adaptive Admission Control（AAC）：它不靠固定速率限制，而是按每个进程的实时健康度调整本地并发，并在过载时优先放行请求量小的租户。对比两次相似过载事故，未引发过载的租户可用性从 91.43% 升到 99.79%，p90 延迟从 327 ms 降到 52 ms；单 Pod 并发从约 100 提到 750，可同时处理 300 多个活跃请求，目前已默认覆盖 JVM、Rust、Go 与 Python 服务；它与原有分布式限流互补，补的是副本级健康度与请求成本差异造成的过载盲区。
[原文](https://welcome.ai/content/fair-and-adaptive-admission-control-for-multi-tenant-systems)

*本期由站点自动生成 · 信息以原文为准。*

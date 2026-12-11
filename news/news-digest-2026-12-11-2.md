---
title: 世界模型开始实时交互，vLLM 0.35 换代，记忆写入不再调用大模型
date: 2026-12-11T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“把能力放进可运行的系统里”。Runway 12 月 11 日发布 GWM-1，把世界模型做成可实时交互的三套后训练模型，官方演示为 720p、24fps，单段可延续约两分钟；DeepMind 的 AlphaFold Kinome 则把 1.5 亿条激酶预测写进 AlphaFold 数据库，已知激酶中位排名从湿实验的第 33 名提到第 12 名。工程侧，vLLM 0.35.0 一次并入 1,709 个提交并把镜像推到 Python 3.14，LongMemOS 用零大模型写入在 LongMemEval-S 上拿到 95.40%。另外还有 Meta 的五设备脑信号编码器、走出预览的 Claude Duet、NeurIPS 2026 最佳论文里的 14B 反超 671B，以及 Google Disco 与 IBM CUGA 两种“代理入口”的尝试。想看清哪些数字能直接拿来做选型，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Runway GWM-1 把世界模型做成实时交互：720p、24fps，单段约两分钟**
Runway 12 月 11 日发布首个通用世界模型 GWM-1，逐帧预测、实时运行，可用相机位姿、机器人指令与音频控制。首发拆成 Worlds、Avatars、Robotics 三套：Worlds 给定静态场景即可生成可无限探索、转身仍一致的空间；Robotics 充当学习型模拟器，为机械臂与机器人生成训练数据；Avatars 用音频驱动带表情与手势的虚拟人。官方演示为 720p、24fps、单段约两分钟，三套模型尚未统一到同一基座：更像三条仿真管线，而不是一个通用的“世界大脑”。
[原文](https://runwayml.com/research/introducing-runway-gwm-1)

**2. AlphaFold Kinome 把 1.5 亿条激酶预测写进数据库：已知激酶中位排名第 12**
DeepMind 与 EMBL-EBI 12 月 10 日发布 AlphaFold Kinome，基于 AlphaFold 3 把激酶、靶蛋白与辅因子放进同一三维结构，向 AlphaFold 数据库加入六种生物共 1.5 亿条磷酸化位点预测。在 372 个有活性的人类丝氨酸/苏氨酸激酶上，已知激酶中位排名第 12，多肽筛选为第 33；模型只用人和小鼠数据训练，在裂殖酵母 109 个激酶上仍把真激酶排到中位第 4。四档置信度覆盖约八成人类位点，最高档中位第 5；Crick 研究所的活细胞实验里，关闭 Ark1 后 14 个蛋白的 16 个位点失去磷酸标记，其中 11 个此前未与该激酶关联。预测免费开放给非商业研究，但权重未放出：能查答案不等于能复现。
[原文](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)

**3. Meta 用一个编码器读五种脑信号：11.3 万小时、NeuralBench 五项第一**
Meta FAIR 12 月 9 日发布 Universal Brain Model，用同一个 Transformer 编码器处理 EEG、MEG、颅内 EEG、fMRI 与 fNIRS 五类记录，预训练语料为 526 项公开研究、约 3.8 万名参与者、11.3 万小时，约合 13 年活动。每类设备保留独立输入层，记录被切成半秒级 token 后进入共享主干；预训练同时做掩码重建与刺激预测。Meta 自建的 NeuralBench 含 74 项任务、对比 60 个模型，它在五种设备上均排第一（EEG 92%、MEG 93%、iEEG 89%、fMRI 82%、fNIRS 81%），并在 132 个组合中 73% 进入前三。代码 MIT、权重 CC BY-NC 4.0，v0.1 提供 160 万到 8,500 万参数四档，3.08 亿参数的大模型尚未发布；官方也提醒，榜首成绩来自未公开的更大模型，首批使用者尚未看到解码精度的跃升。
[原文](https://github.com/facebookresearch/universal-brain)

**4. Claude Duet 走出预览：150 多个国家可用，审批次数少三分之一**
Anthropic 12 月 10 日把 Claude Duet 移出研究预览、取消等待名单，向 Pro、Max、Ultra 与 Team 订阅者开放 150 多国（帮助中心列为 153 个），EEA、英国与瑞士暂不在内，Team 版 12 月 17 日默认开启。它默认跑 Claude Opus 5.5，拥有独立云端电脑与浏览器，主动检查邮件、日历并接手任务，每天推送优先级简报；相比预览版，它在邮件、日历与文档任务上少问约三分之一审批，并可开启 Claude Code 会话。常规动作可设常驻规则，但付款、删除与对外发送仍需确认，企业版只能申请私有测试。它卖的不是新模型，而是“代理先开口”后权限该切在哪里。
[原文](https://claude.com/resources/articles/claude-duet-waitlist-lifted)

**5. NeurIPS 2026 最佳论文：14B 的 Nemotron-Cascade 在编码上反超 671B 教师**
NeurIPS 12 月 8 日公布 2026 年最佳论文：主赛道四篇最佳、两篇提名，评测与数据集赛道一篇最佳、两篇提名。NVIDIA 的 Nemotron-Cascade 最受关注：它把强化学习按人类偏好、指令、数学、代码、软件工程逐域训练，14B 学生在 LiveCodeBench v5 上得 77.5%，高于 671B 教师 DeepSeek-R1-0528 的 74.8%；v6 为 74.6% 对 73.3%，并在 2025 年信息学奥赛题上达到银牌水平。论文同时放出 8B/14B 模型与训练数据，作者称逐域训练的关键是后一阶段很少抹掉前一期的收益。另一篇获奖的 ACORN 把专家复核时间从每物种 217 小时压到 10 小时；说明数据顺序与复核预算正变得与参数规模同等重要。
[原文](https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/)

## 开源与工程

**6. vLLM 0.35.0 一次并入 1,709 个提交：镜像升到 Python 3.14，补 24 项安全修复**
vLLM 12 月 8 日发布 0.35.0，含 1,709 提交、571 位贡献者。最需提前排期的是运行环境：所有发布镜像默认从 Python 3.12 升到 3.14，CUDA 默认构建从 13.0 升到 13.2.1，ROCm 升到 10.1。模型侧新增 Kimi K3.1 Pro 在 Blackwell 与 MI355X 的完整服务、Tencent HY4/HY4 Flash、594B-A17B 且支持 1M 上下文的 Inkling 2 Small，并让 DeepSeek-V4.1 跑上 A100 与 H100；同时移除 Mamba1、DBRX 等八个模型家族及若干旧 flag。发布还含 24 项安全修复，包括 `--root-path` 的认证绕过；对生产集群，这是一次“先读破坏性变更再升级”的版本。
[原文](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)

**7. LongMemOS 把代理记忆写成确定性程序：LongMemEval-S 95.40%，写入不调用大模型**
12 月 8 日公开的 arXiv 论文 2612.04831 给出 LongMemOS：一个单文件 Rust 记忆系统，写入路径不调用大模型、也不用学习型嵌入。对话轮次追加到加密本地存储，按 32 KiB 的 UTF-8 边界切分，配单调序列号、SHA-256 校验与轻量图索引；冲突用显式版本链记录，检索与写入解耦。作者用一个冻结二进制在五个公开基准、10,957 次评测上得到 LongMemEval-S 95.40%（477/500）、LongMemEval-M 92.40%、LoCoMo Cat 1-4 92.86%，BEAM 1M/10M 子集通过率 71.22%；冷启动 167 毫秒，BEAM-10M 峰值内存约 195 MB，写入时模型费用为零。短板也很直白：LoCoMo Cat 5 只有 65.02%，MemoryAgentBench 的 CR-MH 仅 10.00%，且未与 LLM 写入管线做头对头比较。
[原文](https://arxiv.org/abs/2612.04831)

**8. Google Disco 用 Gemini 3 把标签页变成小应用：先给 macOS 等待名单**
Google Labs 12 月 11 日发布实验浏览器 Disco，首个功能 GenTabs 由 Gemini 3 驱动：它读取当前标签页与聊天记录，判断用户任务，再用自然语言生成可交互的小应用，之后还能用对话增删功能。官方举例包括把几十篇参考文献汇成带图表的资料库、把散落菜谱变成带购物清单的餐计划；页面元素会回链到原始来源，强调可追溯而非把网页吞进聊天框。Disco 建在 Chromium 上，保留地址栏与标签栏，定位是 Labs 实验而非 Chrome 替代品，首批仅向 macOS 开放等待名单。它真正提出的问题是：当浏览器开始现写工具，书签、标签页与网页应用的边界由谁定。
[原文](https://blog.google/innovation-and-ai/models-and-research/google-labs/gentabs-gemini-3/)

**9. IBM CUGA 让代理自己醒来：42 个内置触发器，结果直接回到群聊**
IBM Research 12 月 9 日介绍 CUGA 两层新组件：Events 支持 CRON 定时、PUSH webhook（42 个内置触发器或任意 webhook）与 POLL 轮询，Channels 把结果发回 Discord、Slack、WhatsApp、Telegram 或 CUGA 网页聊天的同一线程。示例 GitHub Watcher 每天 09:00 发日报，新 star 或 PR 约一分钟内经 webhook 播报，平时每 30 分钟轮询；无变化的检查约 1.5 秒且不调用模型，空闲时零模型调用。整个代理由三个 YAML 文件加一个小工具组成，演示用只读 token 与 watsonx.ai 的 gpt-oss-120b，企业部署要换成组织级 GitHub App、密钥管理与 SSO。CUGA 以 Apache 2.0 开源，官方称其在 AppWorld 第一、WebArena 第二；价值不在“更自主”，而在把触发、权限与播报拆成可审计的层。
[原文](https://github.com/cuga-project/cuga-agent)

*本期由站点自动生成 · 信息以原文为准。*

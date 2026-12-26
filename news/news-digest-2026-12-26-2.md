---
title: 26B 模型压进 4.8 GB，28B 决策模型一次读 128 问，BAAI 统一脑信号词表
date: 2026-12-26T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主角是把能力压进更小体积的三条路线：Fermion Research 把 26.4B 的 Inkling-2-Mini 压到 4.8 GB，九项基准均值保住 98.8%，代价是 GPQA-Diamond 掉到 78.79%；vLLM Semantic Router 的 MOBIUS-1 用 1.7M 读出层替代文本生成，一次读入回答 128 个带概率的问题；BAAI 的 BrainToken 把八类脑信号编进同一套 4,096 词表。工程侧，smolagents 1.26.2 堵上 Gradio 会话共享代理的内存口子，SteerGen 与 SkillSpector 分别把策略纠正和技能扫描做成可执行工具，Session Master Kit 则把长时编码代理的每请求上下文从 380K 压到 185K。这些更新共同指向一个判断：模型能力正在被拆成更小的专用件，而代理运行时开始补会话隔离、策略校验与技能供应链检查。想核对每个数字的口径、许可边界与升级注意事项，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Fermion Research 把 26.4B 推理模型压到 4.8 GB，九项基准均值保住 98.8%**
12 月 23 日发布的 Neutrino-2 基于 Thinking Machines Lab 的 Inkling-2-Mini，把 52.14 GB 的 16 位权重压到 4.80 GB，比官方 19.53 GB 版本小 4.07 倍；在 9 项基准、11,689 条提示上均值 86.97%，官方版 88.01%，MATH-500 打平、HumanEval+ 与 BFCL 反超，但 GPQA-Diamond 从 85.61% 降到 78.79%。模型在 16 GB M5 MacBook Air 上以 131 MB 草稿头跑到 102.1 tok/s，131K 上下文占 6.3 GB 内存；权重采用 Fermion 社区许可 1.1，营收与融资均低于 100 万美元可免费注册使用，且禁止蒸馏输出或激活。
[原文](https://huggingface.co/FermionResearch/Neutrino-2)

**2. BAAI 开源 BrainToken：四个模型、八类脑信号共用 4,096 词表**
12 月 25 日，北京智源研究院放出 BrainToken，覆盖人类、猕猴和小鼠的 EEG、iEEG、MEG、fNIRS、fMRI、脉冲、钙成像与行为八类记录，每段信号切成 patch 后由编码器量化成 8 个码字，每个码本 4,096 项。四个同构模型分别为 785M、783M、717M 和 650M，均以 Apache-2.0 发布；官方称训练数据约 1,000 个数据集、86,000 名个体、630 万个神经元、899,000 小时，但 BrainMU 1.0 的完整评测尚未公布。
[原文](https://huggingface.co/baai-brain/braintoken-1221-human)

**3. vLLM Semantic Router 开源 MOBIUS-1：一次读入回答 128 个带概率问题**
12 月 24 日发布的 MOBIUS-1 把 26.51B 语言模型、视觉塔和 1.7M 参数读出层拼成 28.4B 决策模型，支持 64K 上下文、单次最多 64 张图、10 分钟视频或 50 页 PDF，可在一次前向里回答 1 至 128 个选择、判断或打分问题并直接给出概率，不生成任何文本。BF16 版在单张 MI325X 上对 2,000 token 文本答 1 问中位 299 ms、8 问 333 ms、128 问 1.5 秒，FP8 下 128 问降到 542 ms；模型以 Apache-2.0 提供 BF16、FP8、INT4 权重，官方自报 Jev 决策指数 74.02、校准误差 0.03。
[原文](https://huggingface.co/vllm-sr/mobius-1)

**4. SteerGen 用可判定策略给代理纠错：拒绝时给出替代动作，任务完成率最高提 18 个百分点**
12 月 23 日提交的 arXiv 论文提出 WO-TDL 声明式策略语言，用来描述多步工具调用中动作的先后顺序与数据值关系，并证明对任意策略都能判定某个动作是否仍保留合规完成的可能，再把检查预计算成在线查表。动作被拒时，SteerGen 不只报错，还会给出替代参数、前置动作序列或不可行解释，并处理对抗性工具返回；作者称在 τ²-bench 与 MANTRA 上，使用前沿 GPT 和开源权重模型时，任务完成率比最强基线最多高 18 个百分点，但尚未在真实客户环境中验证。
[原文](https://arxiv.org/abs/2612.39241)

## 开源与工程

**5. Session Master Kit 让编码代理跨会话长跑：上下文从 380K 降到 185K**
12 月 23 日的 arXiv 论文公开开源协调工具包 Session Master Kit：一个长驻主控会话负责规划与审核，多个提供商的工人代理负责改代码，人类保留决策权；任务与问答写入仅追加账本，主控交接说明过期时钩子会阻止上下文压缩。作者在四个项目的 1,498 条任务中记录了 1,409 条完成，主会话每请求平均上下文从约 380K 降到 185K，搜索索引比代理自行文本搜索少返回 19% 的文档文本和 61% 的代码文本；独立审核代理在 21 次审核首轮报出 331 个候选缺陷与缺失测试。
[原文](https://arxiv.org/abs/2612.39690)

**6. SkillSpector 把代理技能的安全检查提前到发布前：64 条规则、16 类风险**
12 月 23 日提交的 SkillSpector 针对代理技能包同时含自然语言指令、激活元数据、权限声明、依赖和可执行代码的问题，把技能归一化后串联静态模式、AST 与污点分析、清单一致性、元数据投毒、供应链检查和可选的 LLM 语义分析。它输出终端、JSON、Markdown 与 SARIF 结果，给出 0 到 100 的风险分，规则库共 64 条、覆盖 16 类，分类框架对齐 OWASP、MITRE ATLAS 与 OSV.dev；确定性分析器是执行核心，LLM 只提供人工复核信号，论文还报告了 178 个真实技能的现场测试与 1,058 条内部 CI/CD 轨迹分析。
[原文](https://arxiv.org/abs/2612.38115)

**7. smolagents 1.26.2 堵上会话共享：每个浏览器会话独立代理，share 默认关闭**
Hugging Face 12 月 24 日发布的 smolagents 1.26.2 改了 GradioUI：此前所有浏览器会话共用一个代理对象，现在每个会话各自拥有代理、记忆、执行器和上传目录，launch() 的默认值也从 share=True 改成 share=False，避免演示页被公网访问时访客互相看到上下文与文件。升级有破坏性变化：带 E2B、Docker、Modal、Blaxel 等远程沙箱或自定义执行器的代理会直接抛 ValueError，需要改传返回新代理的工厂函数；此前设在代理上的 state 与执行器变量也不再复制进会话，mcp 依赖被限制在 2 以下。
[原文](https://github.com/huggingface/smolagents/releases/tag/v1.26.2)

**8. LiteLLM v1.115.1 修 Claude 多步工具调用 400，并补回 pip 安装的 Admin UI**
12 月 25 日的 LiteLLM v1.115.1 修复 Claude 在文本之后继续思考再发起工具调用时触发的 400“Invalid signature in thinking block”，覆盖 Anthropic、AWS Bedrock Converse 以及 /v1/responses 的多步调用，并补回 v1.114.0 在 pip 安装中缺失的 Admin UI 文件。升级注意点在于内置 PgBouncer 升到 1.26.2 后拒绝空密码，使用 spend-log collector sidecar 的部署必须让 DATABASE_URL 带密码；该版本没有数据库迁移，同时新增 SCIM userName 属性映射与 Azure 存储前缀开关。
[原文](https://docs.litellm.ai/release_notes/v1.115.1/v1-115-1)

**9. Horizon 登上 GitHub 日榜第一：自托管新闻雷达用评分档案生成中英双语简报**
12 月 26 日，Thysrael/Horizon 以单日约 950 星、累计 18,146 星冲到 GitHub 日榜第一；这个 MIT 许可的 Python 项目汇总 RSS、Hacker News、Reddit、Telegram、X、GitHub 等来源，用 LLM 按可编辑的 Processing Profiles 打分、去重并补背景，再生成中英双语 Markdown 简报，可推送到 Pages、邮件、飞书、微信或 Webhook。v2.0.0 把评分规则从统一阈值拆成按内容类型配置，仓库已有 76 位贡献者、约 2.8 万行代码，部署要求 Python 3.11.5 以上并自备模型密钥。
[原文](https://github.com/Thysrael/Horizon)

*本期由站点自动生成 · 信息以原文为准。*

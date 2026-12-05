---
title: DeepMind 把 2.8 万篇论文译成 Lean，被遗忘的事实只是藏了起来
date: 2026-12-06T07:00:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 把这一期串起来的是一个更朴素的问题：AI 产出越来越多，怎么证明它对、稳、真的被忘掉。DeepMind 把 27,940 篇论文译成 Lean 4，拆成 42 个仓库、逾 8.5 万个文件，却在 README 里写明“预料会有错”。Drift Monitor 用 3.35B 小模型给便宜代理打漂移分，AUROC 从 0.552 拉到 0.960，顾问调用只占逐轮复核的 29%；Erasure Index 审了 3 个模型家族、6 种遗忘方法，发现多数“已遗忘”的事实只是被藏起来，重学只需未见过这些事实的模型 16%–31% 的步数。工程侧，Qe 用 CPU 专用引擎把 Qwen3.8-Flash-Next 的生成速度做到 llama.cpp 的 2 倍，OpenAI 的 mcpfs 把 MCP 服务器挂成只读文件系统。每条数字都带着自己的测试边界，正文逐条拆开。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. DeepMind 公开 Formal Papers：27,940 篇论文的 Lean 4 形式化，全部由 AI 生成**
12 月 5 日公开的 google-deepmind/formal-papers 把 27,940 篇数学与计算机论文译成 Lean 4，按年代拆成 42 个伴生仓库，底层 PaperLib 含逾 85,000 个 Lean 文件；90% 以上论文发表于 2021 年以来，2026 年仓库就有近 5,500 篇。README 明确写着“预料会有错”：证明虽被内核检查，定义与定理陈述仍可能偏离原意，遇到缺失理论时用带私有公理的“megatheorem”兜底，作者可逐条追踪依赖。对需要机器复核证明的数学与形式化社区，这相当于把可检索的定理库一次性扩到万篇量级，但每条陈述是否忠实，仍要人来判断。
[原文](https://github.com/google-deepmind/formal-papers)

**2. Drift Monitor：3.35B 小模型给代理打漂移分，AUROC 从 0.552 升到 0.960**
12 月 3 日挂上 arXiv 的 Drift Monitor 微调 3.35B 的 tiny-aya-global，从会话外部读代理轨迹并输出 0–100 漂移分，超过阈值才叫更贵的顾问模型。训练集把 16 种漂移模式各配一个“只差用户授权范围”的孪生样本，再混入 1,902 段真实会话，共 90,365 行；在 770 段留出会话上 AUROC 从 0.552 升到 0.960，干净步骤误报率从 100% 降到 5.4%。真实代理的 256 场会话里，残留的未授权文件从每场 2.48 个降到 0，任务检查通过率从 84% 升到 99%，顾问调用只占逐轮复核的 29%。
[原文](https://arxiv.org/abs/2612.06122)

**3. Erasure Index：24 组“干净遗忘”里 15 组重学更快，事实更像被藏起来**
同样 12 月 3 日的 Erasure Index 不再只看模型是否还答得出目标事实，而是用“重学成本”区分删除与隐藏：把重学步数除以模型当初学虚构事实的步数。作者审了 3 个 4B–8B 模型家族、6 种遗忘方法和 3 个事实问答基准；在 TOFU 上，干净遗忘的检查点重学只需未见过这些事实的模型 16%–31% 的步数，只学一半被遗忘事实还能带出另一半中的一部分，重复提问把某个检查点的遗忘召回从 0.08 抬到 0.78。在 24 组每个随机种子都“忘干净”的配置里，15 组重学快于学一组小虚构集，其余也没有一组表现为真正删除。这对监管场景的意义很直接：模型答不出目标事实，不等于权重里已经没有它。
[原文](https://arxiv.org/abs/2612.05870)

**4. NetHack+：17 个难度开关，长程智能体环境吞吐提到 NLE 的 2.1 倍**
12 月 3 日的 NetHack+ 把 NetHack 改造成可配置的长程智能体环境：17 个难度设置、游戏状态存取、可替换的观测与动作接口，并接进 Gym 与 Prime Intellect 的 Verifiers；64 局/线程下吞吐是原 NLE 的 2.1 倍，还提出 BAL_min 指标，约束代理不能只往地下钻而不涨经验。初步实验里，接口与 harness 优化把 BAL_min 拉到约基线 1.5 倍，并放出 Prime-Agent-Exp 检查点供复跑。
[原文](https://arxiv.org/abs/2612.06161)

## 开源与工程

**5. Qe：给 Qwen3.8-Flash-Next 写 CPU 专用引擎，生成速度做到 llama.cpp 的 2 倍**
12 月 5 日登上 Hacker News 的 qe 是一个只跑 CPU 的 Qwen3.8-Flash-Next 推理引擎，目标机器是 Intel Core Ultra 7 265 加 128 GB DDR5，GGUF 读取、量化内核、路由、注意力索引、草稿头、视觉塔与 HTTP 服务全部自带，不依赖 libggml。作者自测 512 token 预填充 87–93 tok/s（llama.cpp 51.33），贪心生成 15.3–15.6 tok/s（7.65），640×480 图像编码 1.0 秒（2.1 秒）；代价是只针对这一台机器调优，换硬件未必复现。
[原文](https://github.com/haschka/qe)

**6. OpenAI 开源 mcpfs：把 MCP 服务器挂成只读文件系统**
12 月 2 日创建的 openai/mcpfs 用 Rust 写了一个开发用演示：本地通过 FUSE、虚机通过 vhost-user virtio-fs 挂载 MCP 服务器，把资源、技能与工具分别映射到 resources/、skills/、tools/，工具本身变成可执行 Bash 脚本，参数可用命名选项或 JSON 传入。一次挂载最多投影 262,144 个节点，所有服务器共享 64 MiB 目录预算；官方明确标注“非生产可用”，因为挂载时会立刻拉取服务器目录，慢或坏的服务器会拖住整个挂载。
[原文](https://github.com/openai/mcpfs)

**7. Transformers 5.26 接入 WeatherNext 2、Liquid Codec 与 Molmo3**
12 月 4 日的 Transformers v5.26.0 一次补进多类模型：DeepMind 的 WeatherNext 2 支持 0.25° 全分辨率与 1° Mini 权重，按六小时步长出集合预报；Liquid AI 的 Liquid Codec 把 24 kHz 音频压成 12 个码本、每码本 2,016 个码、12.5 Hz 的码流，支持批量与流式解码；Ai2 的 Molmo3 复用 SigLIP 2 视觉塔与 Qwen3 文本解码器，新增 grounding head，可输出指向、分割、深度、表面法线与 3D 框。三条接入分别落在天气预报、音频编解码与空间 grounding 上，都是推理与多模态侧的实际缺口，而不是单纯把模型名加进列表。
[原文](https://github.com/huggingface/transformers/releases/tag/v5.26.0)

**8. Orca 日更到 v1.4.291：158k star 的“bot 舰队”把订阅变成并发代理**
12 月 5 日的 Orca v1.4.291 继续按天发版：它让用户用自己的 Claude Code、Codex、Grok 等订阅跑一支 bot 舰队，可从 Slack、Linear、GitHub 派活，在桌面、手机或远程 runtime 接管，bot 的 SOUL.md 与 MEMORY.md 都是可读可改的 Markdown。仓库已有 158,191 star，本周新增 14,211；这一版补上消息回复、代理选择器、bot 任务转派与自动账号切换（实验性），并让无头会话在 orcad 重启后继续跑。
[原文](https://github.com/stablyai/orca/releases/tag/v1.4.291)

**9. OpenUI 1.2.1：用 67% 更少的 token 流式生成界面**
12 月 4 日发布的 OpenUI 1.2.1 把“生成式 UI”做成开放标准：模型不再只吐文本，而是按组件库生成可流式解析的 OpenUI Lang，官方称同等界面比 JSON 少用最多 67% 的 token。核心与 React、Vue、Svelte、Angular 四套 runtime 解耦，组件契约用 Zod 定义，渲染器在 token 到达时逐步挂载；仓库 18,152 star，本周新增 1,386，还提供 LangChain/LangGraph 与 A2UI 适配包。
[原文](https://github.com/thesysdev/openui/releases)

*本期由站点自动生成 · 信息以原文为准。*

---
title: 78 毫秒出图，3500 万 token 后代理记忆开始失真
date: 2026-12-09T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期把镜头从参数规模挪到落地边界：新加坡国立大学的 Jeveration 冻结 Qwen3.5-4B，在单张 H200 上以 78 毫秒生成 512×512 图像，比 Janus-Pro-7B 快 122 倍；DejaVuBench 把 9 个模型推进 600 万至 3500 万 token 的超长任务流，发现外挂记忆能省探索步数，却不保证成功率。端侧，Tether 的 850M 视觉模型在手机上用 1.2GB 内存拿到 26 项基准均值 69.30，Cohere 则把 2B 语音模型以 Apache 2.0 开放。开源侧，24 小时涨约 1300 星的 Game-Anything、16.8 万星的 Orca 与 8157 星的 ODS 展示了另一种热度与代价。它提醒读者，能力指标之外还有成本、许可与可运维性。哪些数字能当决策依据，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. DejaVuBench 把代理推过 1M 上下文：600 万到 3500 万 token 后，记忆机制仍不可靠**
研究团队 12 月 8 日公开 DejaVuBench，用数据科学、金融 API、运维工单、算法优化与软件工程等 6 类超长任务流测试 9 个前沿与开源模型，单次运行要处理 600 万至 3500 万新 token，并在中途插入规则变更与无关干扰。结论并不乐观：保留的早期经验会让不同随机种子跑出持续分差，外挂记忆能减少试错步数，却不稳定提升成功率；记忆型自我改进也未必优于独立多次采样；它把“上下文更长”与“经验可复用”拆成两个问题。
[原文](https://arxiv.org/abs/2612.10884)

**2. Jeveration 让冻结的 Qwen3.5-4B 单次前向出图：78 毫秒、122 倍**
论文把 Jev 式“系统一”并行决策搬到图像生成：完整冻结 Qwen3.5-4B 主干，加共享 LoRA 与 128 个并行图像决策 token，在单张 H200、Batch=1 且含解码的条件下，以 78 毫秒生成 512×512 图像，比 Janus-Pro-1B 快 98 倍、比 Janus-Pro-7B 快 122 倍，GenEval 为 0.74。同一套权重还覆盖文生图、图像编辑与分割、深度、法线等稠密预测；代价是画质仍属“可比”而非全面超越，单步生成也把多样性控制压在共享随机状态上。
[原文](https://arxiv.org/abs/2611.24738)

**3. LynnReal-Omni 2.0 用 27B 导演模型统筹 1080p 成片，单张 H100 延迟 0.479 秒**
框架让经 SFT 与 RLOO 微调的 27B Omni-Director 负责分镜、白盒 3D 与闭环工具调用，再驱动 32B Omni-Base 与 27B Omni-Flash 共享的多模态扩散管线。Omni-Refiner 一次前向就把 756p 草稿升到原生 1080p，并修补手部、姿态与结构缺陷；蒸馏后的 Omni-Flash 在单张 H100 上延迟 0.479 秒。团队称模型在 190TB 数据上训练，WorldDraft 432 项条件总分 66.81，并跑通 12 镜头、120 秒短片，更像一套制片流水线而非单点模型。
[原文](https://arxiv.org/abs/2612.11071)

**4. Tether 把视觉模型压到 850M：手机 1.2GB 内存，26 项基准均值 69.30**
Tether AI Research 12 月 3 日发布 VisionPsy2-850M 与 490M，两者都基于 Qwen3.5-0.8B，Apache 2.0 权重但限定研究与教育用途；850M 版本在 26 项多模态基准上平均 69.30，官方称高于其测试的所有 4B 以下视觉模型，在 Galaxy S26+ 上以 1.2GB 内存、4 秒内作答，490M 版本经深度、宽度与词表剪枝后保留约 88% 性能、2.9 秒、0.8GB。它的意义是让“截图理解”留在设备侧，但分数来自厂商自建评测，尚未被第三方复现。
[原文](https://tether.io/news/tethers-850m-vision-ai-model-outscored-larger-google-and-liquid-ai-models-in-tests/)

## 开源与工程

**5. Cohere 开源 Transcribe 2：2B 与 450M 双尺寸，14 种语言平均 WER 4.39%**
Cohere 12 月 7 日以 Apache 2.0 放出两档语音识别模型：2B 的 Transcribe 2 与 450M 的 Nano，覆盖 14 种语言，原生给到 10 毫秒级词级时间戳与自动语种检测，不再需要单独的强制对齐器。官方称 2B 版本在 Hugging Face Open ASR 榜单的 7 个公开英文集上平均 WER 4.39%，比 3 月版本相对下降约三成；Nano 为 5.22%，权重文件仅 0.93GB；第三方实测在单张 H100 上 2B 版本吞吐约 4,310 倍实时，适合把长录音转写从按分钟计费改成自托管。
[原文](https://cohere.com/blog/transcribe-2)

**6. Game-Anything 两天冲上 GitHub 热榜：把任意知识点生成可玩网页游戏**
HKUDS 12 月 6 日开源的 Game-Anything 用 AI 编码助手把一句学习目标变成浏览器游戏，规则本身承载概念，形成“学—建—玩—反思—改进”的循环；项目以 MIT 发布，主体是 JavaScript。上线 24 小时涨约 1,300 星，目前 3,952 星、412 个 fork，并一度登上 GitHub Rising 日榜前二；它把教育内容从“读与测”改成“做决策看反馈”，但生成质量依赖底层模型与提示，仓库本身也才 4 位贡献者，适合当模板而非开箱课程。
[原文](https://github.com/HKUDS/Game-Anything)

**7. Orca 一周涨 17,137 星：用自己的订阅跑一支机器人舰队**
stablyai/orca 以 MIT 开源，定位是把 Claude Code、Codex、Grok 等代理封装成可在桌面、手机和远程运行时调度的“机器人舰队”，凭据仍走用户自己的订阅。GitHub 目前 168,324 星、10,812 个 fork，单周新增 17,137 星，位列本周 GitHub 总榜前列；它切中的是多代理并行的编排与额度复用，而不是再训练一个模型；风险也直接：把订阅凭证交给调度层，等于把账号边界交给第三方代码，部署前需要先审计凭据存放与出网路径。
[原文](https://github.com/stablyai/orca)

**8. OpenUI 把生成式界面做成开放标准：一周 5,688 星，MIT 许可**
thesysdev/openui 以 TypeScript 实现一套“生成式 UI”规范，让模型输出的是可渲染、可交互的界面描述，而不是一段难以复用的 HTML；项目 MIT 许可，目前 21,905 星、1,716 个 fork，单周新增 5,688 星。它试图解决的是代理产品的最后一公里：同一份结构化输出要能跨前端框架、跨模型复用；标准能否被采纳仍取决于生态，但比起每家自造一套 JSON schema，至少给出了可对照的公共基线。
[原文](https://github.com/thesysdev/openui)

**9. ODS 用一条命令把 PC 变成私有 AI 服务器，8,157 星背后是 863 个未关 issue**
Osmantic 的 ODS 以 Apache 2.0 开源，把 llama-server、Open WebUI、Whisper、n8n、Qdrant、ComfyUI 等组件用一条安装脚本串成可用的本地栈，自动探测 GPU 并选择模型档位，支持 Linux、Apple Silicon 与 Windows/WSL2。GitHub 目前 8,157 星、1,162 个 fork，但未关闭 issue 达 863 个，约为星标数的十分之一。它说明“一条命令”能把采用门槛降到很低，也能把四五个活跃项目的兼容性问题集中到一个入口；生产环境仍要自己补备份、升级与权限边界。
[原文](https://github.com/Osmantic/ODS)

*本期由站点自动生成 · 信息以原文为准。*

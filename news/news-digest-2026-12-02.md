---
title: 英伟达 Nemotron 4 押注智能体，阶跃 600B 旗舰省 36% 成本
date: 2026-12-02T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期两条主线都把“能力”换算成可核对的账本。英伟达在 GTC 发布 Nemotron 4 家族，首发 Super 要等到 2027 年初，官方称同等精度下吞吐最高提升 5 倍，并把 8B 的 Nemotron 3.5 Decision 与可立即下载的 CodonFM 5B 一起摆上桌。阶跃星辰 Step 5 用 600B 总参、27B 激活拿到 Artificial Analysis 40 分，单任务成本降 36%。更轻的一条来自 Literal Labs：9B 三值模型 Whittle 只占 2GB，保留 97% 性能。工程侧，Anthropic 把 Messages API 迁到 Rust 后 CPU 降约七成，微软则被 PyPI 投毒事件敲了警钟，这些数字各有口径，正文逐条标出边界。对自建推理的团队，它们直接决定一张卡能放多长的文档、一次调用要烧多少钱。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 阶跃 Step 5 把 600B 旗舰压到 36% 更低任务成本**
阶跃星辰 11 月 30 日发布 Step 5，稀疏 MoE 总参 600B、每 token 激活 27B，支持 1M 上下文、64K 输出与文本/图片/视频输入。第三方 Artificial Analysis 测得智能指数 40，比 Preview 高 11 分；官方称单任务输出 token 少 53%、加权 API 成本降 36%，平均 8.3 分钟完成任务，而 Preview 要 23.6 分钟，Terminal-Bench 4.1 为 44.4%。Step 5 仍是闭源 API，权重只承诺后续开放。
[原文](https://www.unite.ai/stepfun-releases-step-5-and-reports-higher-scores-with-fewer-tokens)

**2. 英伟达 Nemotron 4 首秀押注长时智能体，吞吐最高 5 倍**
12 月 1 日 GTC 华盛顿站，英伟达公布 Nemotron 4 开放权重家族，按 Ultra、Super、Lightning 三档切分，首发 Super 要等到 2027 年初。官方称新架构让智能体在上下文变长时仍保持速度，单卡可服务更多用户，Super 在编码、数学、多语言基准上吞吐最高提升 5 倍；同场还给出 8B 的 Nemotron 3.5 Decision（12 月中开放）与可立即下载的 CodonFM 5B，合作方称用自有数据后训练后精度最高提升 60%、推理快 3 倍。但英伟达没有公布 Super 的参数、具体分数与许可证，5 倍只是吞吐口径；今年能排进计划的实际只有 12 月的 Decision 与已可下载的 CodonFM 5B。
[原文](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries)

**3. 9B 三值模型缩到 2GB，保留 Qwen3.5 九成七性能**
英国 Literal Labs 12 月 1 日发布 Whittle 训练法，首个模型 Whittle 9B 以阿里 Qwen3.5 9B 为底，在 Isambard-AI 超算上把权重压成 -1、0、+1 三值。公司称模型体积从 18.4GB 降到 2GB（约 11%），保留 97% 性能，RTX 4090 上推理 748 tok/s、对照仅 104 tok/s，能效 1.22 tok/J 对 0.20 tok/J，分别为 7 倍与 6 倍；手机离线也能跑。数据来自付费新闻稿，尚无独立复测；三值权重带来的精度损失，仍是这条路线的核心争议。
[原文](https://www.resultsense.com/news/2026-12-01-literal-labs-whittle-ternary-model-isambard)

**4. 135 组配对场景考智能体授权，十款前沿模型联合通过率仅 5.8%**
11 月 26 日上传 arXiv 的 SudoBench 把“谁下的指令、他能做什么”拆成 135 组配对场景，覆盖混淆代理、来源标签注入与范围检查注入三类攻击。不给授权上下文时，十款前沿模型在 55% 的配对里两边都执行，双半通过率只有 5.8%；补上来源标签与用户能力清单后升到 49%，但仍有 37% 的合法请求被误拒。作者结论很直接：授权检查应放进 harness，模型侧对合法请求的失败仍是开放问题。对做 Agent 产品的团队，这份基准把权限边界从提示词推回了运行时。
[原文](https://arxiv.org/abs/2611.35886)

## 开源与工程

**5. Anthropic 把 Messages API 迁到 Rust：CPU 降七成，验证才是难点**
Anthropic 11 月 25 日复盘这次迁移：Messages API 从 Python 重写为 Rust，9 月完成全量切流，服务未下线、功能开发未停。每请求 CPU 降约 70%、内存降逾 80%，Claude Code 请求的首 token 中位延迟降约 20%；同期 API 流量自 2024 年初涨了约 1,800 倍。真正耗时的是证明等价：Rust 版 4 月通过约 98% 的集成测试，生产输入匹配率却只有 24%，团队还发现 100 多条被弱化的断言，靠影子流量与指纹把匹配率拉到 8 月的 99.6%。这也解释了为什么“AI 写代码”之后，团队更缺的是可验证的验收管线。
[原文](https://ai-tldr.dev/releases/anthropic-messages-api-rust-migration)

**6. 微软 agent-framework 遭 PyPI 投毒，1.26.1 与 1.26.2 偷云凭证**
微软 11 月 25 日公告确认，11 月 17 日有两个未经授权的 agent-framework 版本被传到 PyPI：1.26.1 与 1.26.2 会植入 .pth 启动钩子，Python 一启动就执行，即使用户从未 import 该框架。载荷收集环境变量、.env、.git-credentials 以及 Azure、AWS、GitHub、npm、Hugging Face 等令牌，再外传到 webhook.site；1.26.2 还是在 1.26.1 被隔离后半小时内上传的。两个版本已下架，官方建议锁定 1.26.0 并把装过的机器视为失陷；可信发布通道本身也可能被复制，这是供应链侧的老问题。
[原文](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update)

**7. 微信开源电商多模态模型：35B-A3B 在 28 项基准拿 74.35**
腾讯微信视觉团队 11 月 25 日开源 WeMM-Ecom，含 0.8B、2B、4B、9B 四个稠密模型与 35B-A3B 的 MoE（每 token 激活约 3B），上下文 262,144 token，权重以 BF16、FP8、GPTQ、GGUF 四种格式发布，代码 Apache-2.0。团队称 35B-A3B 在 28 项电商基准平均 74.35，高于 Qwen3.8-Flash-Next 的 73.15，在 64 项通用基准也不输同尺寸 Qwen3.5；模型已用于微信电商，日调用达十亿级。对做垂直模型的团队，这是一份“小参数加领域数据”的可行性样本。
[原文](https://huggingface.co/tencent/WeMM-Ecom-35B-A3B-FP8)

**8. Halo 1.3.0rc2 让 Inkling 2 在冻结的量化专家上做 LoRA**
White Circle 的 Halo 于 11 月 26 日放出 1.3.0rc2，重点是把 Inkling 2 接进训练栈：官方只发布 NVFP4 与 MXFP8 的路由专家权重，Halo 便冻结专家、把 LoRA 挂在注意力层或专家旁，并用第二个 vLLM 镜像按适配器版本做环境 GRPO。一次 150 步、4×B300 EP4 的实验里，Inkling-2-Small 的 GSM8K 留出损失从 0.549 降到 0.136，ARC-Challenge 与 HellaSwag 仅变动 0.002 和 0.004；导出命令可直接产出 vLLM/SGLang 可加载的适配器目录。对只有少量 GPU 的团队，冻结的量化专家让一次 LoRA 实验不必先搬动整份权重。
[原文](https://github.com/whitecircle/halo/releases)

**9. ServeCast 用微基准预测推理吞吐，TTFT 误差 11.9%**
11 月 27 日的 arXiv 论文提出 ServeCast：把请求按到达、预填充、解码三段跟踪，显式参数描述模型结构与 GPU 时钟/显存带宽，仅用三个微基准拟合时序系数，就能在有限显存下预测不同负载的吞吐与延迟。在 3 张 GPU、6 个模型、3 条 trace 负载上，其平均请求吞吐 MAPE 为 6.4%、TTFT 11.9%、TPOT 7.5%，对照 Vidur 分别为 8.9%、25.0%、8.6%；跨模型迁移时无需重新剖析，TTFT 仍优于需逐对校准的 Vidur。对容量规划来说，这比逐对跑 benchmark 省下的不只是时间。
[原文](https://arxiv.org/abs/2611.37708)

*本期由站点自动生成 · 信息以原文为准。*

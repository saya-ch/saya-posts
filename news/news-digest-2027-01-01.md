---
title: River 开源 2.66 万亿参数，Xing4.1 用 8192 张昇腾训出 285B
date: 2027-01-01T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 年末最后一波开源权重集中在“超大稀疏 MoE”上：River AI 用 4 人团队、约 60 天和 2,304 张 GB300 训出 2.66 万亿参数的 River-1-Base，单 token 激活 52.8B，原生上下文 100 万 token；中国电信同日以 Apache 2.0 放出 285B/17B 激活的 Xing4.1-Flash，全程跑在 8,192 张昇腾 910C 上。模型侧还有 Agnes 3.1 Pro/Flash 与 WoRV-0，后者用 401 个 H200 小时把 9B 机器人模型推到 RoboMME 93.1%。开源工程侧，TinyASR 以 30–38MiB 语言包覆盖 75 种语言，VoxCPM2、yaaf 与 Robin Review 则分别补齐语音、Agent 运行时和 PR 审查。这组发布把训练成本、许可限制和部署门槛摆到同一张表上，值得逐条对照；想核对每条的口径与限制，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. River 开源 2.66 万亿参数基座：52.8B 激活、1M 上下文，4 人训练 60 天**
12 月 31 日，River AI 开源 River-1-Base：2.66 万亿总参数、单 token 激活 52.8B，稀疏度 50.4 倍，原生 1M 上下文，62 层 MoE 每层 1,536 个专家取 16 个再加 2 个共享专家。官方称 4 人团队用约 60 天、2,304 张 GB300 在 15.42T token 上完成预训练，MFU 57.3%，按 5.45 美元/卡时估算算力成本约 750 万美元；完整权重 4.96TiB、254 个分片，许可证要求下游模型保留 River-1 命名，并对用其输出训练的模型延伸命名义务。该模型是预训练基座，未做指令微调，官方建议团队自行后训练。
[原文](https://river.ai/river-1-base)

**2. 中国电信开源 Xing4.1-Flash：285B/17B 激活，8192 张昇腾 910C 训练**
中国电信星辰 AGI 12 月 30 日以 Apache 2.0 开源 Xing4.1-Flash：285B 总参数、17B 激活、原生 1M 上下文，45 层、隐藏维度 4,096，BF16 权重 572.3GB、46 个分片。官方称全程用 8,192 张昇腾 910C 与 MindSpore 训练，并以 MLA、DSA 与 IndexShare 降低长上下文 KV 开销；模型卡给出 Terminal-Bench 4.1 50 分、SWE-Bench ProMax 65.6 分、MMLU-Pro 86.8%，Artificial Analysis 智能指数 33，均需独立复现。仓库同时提供 vLLM/SGLang 接入说明，官方提示 BF16 权重需约 8 张 80GB GPU，消费级显卡需量化分片。
[原文](https://huggingface.co/XingChen-AGI/Xing4.1-Flash)

**3. Agnes 3.1 Pro/Flash 开放权重：Pro 约 198B，支持 1M 上下文与视频输入**
12 月 31 日，Agnes AI 同时开放 Agnes 3.1 Pro 与 Flash 权重：Pro 语言模型约 147B 参数、8.3B 激活，另有 51B n-gram 表与 0.45B 视觉编码器，合计约 198B，支持 1M 上下文与图文视频输入；Flash 为 42B/4.4B 激活，采用 Apache 2.0。官方自报 Pro 在 DeepSWE 1.1 得 79.6、GPQA-Diamond 94.42、HLE-Diamond 40.7，但 Terminal-Bench 4.1 仅 50.8，BF16 运行需约 345GB 显存，Flash 约 84GB。两档模型都支持可选推理强度与工具调用，Pro 的许可证为自定义文件，Flash 才采用 Apache 2.0；官方也承认分数为内部评测，与公开榜单口径不同。
[原文](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro)

**4. WoRV-0 用 401 个 H200 小时训练 9B 机器人模型，RoboMME 达 93.1%**
12 月 29 日公开的 arXiv 论文提出 WoRV-0：一个 9B 视觉语言模型，用 2.6 万条模拟演示和 401 个 H200 GPU 小时训练，在 RoboMME 上取得 93.1% 成功率，Mind2Act World Clean 33.8、LIBERO-PRO 71.5%。论文称其机器人训练 GPU 时数为 PEAR 的约 1/82，单个 LIBERO-PRO episode 的模型时间约为 1/84；作为对照，GPT-6 Astra 零样本 RoboMME 为 92.1%，三款开源机器人 VLM 仅 2.6%–18.5%，但 WoRV-0 目前只在模拟环境验证。它把记忆、规则推断与动作反馈压进文本接口，不依赖额外机器人专用头；作者称权重、代码与数据均已开放。
[原文](https://arxiv.org/abs/2612.47164)

**5. RASC 让 Agent 推测执行只跳过“可逆读取”，成功率最高回升 17 个百分点**
12 月 30 日公开的 arXiv 论文指出，工具型 Agent 的推测级联把约 30% 的卸载调用落在消息发送、记录修改、订单取消等不可逆写入上，置信度门会放大误差。作者提出 RASC：所有草稿写入仍交给目标模型，只有高置信度读取直接执行；在两个 τ²-bench 域上，任务成功率比仅按置信度过滤高 11.7 和 17.0 个百分点，恢复跳过目标所损失精度的 87%–89%。BFCL 多轮实验还显示，收益取决于保护了哪些步骤而非数量，弱目标模型受益、强目标模型可能受损。这给推测解码在 Agent 场景的落地提了个醒：省下的目标模型调用，可能换来不可回滚的环境副作用，保护写入比提高命中率更关键。
[原文](https://arxiv.org/abs/2612.47899)

## 开源与工程

**6. TinyASR 改用 Apache 2.0：34MB 语言包，75 种语言离线转写**
Telegram 12 月 29 日把 TinyASR 的代码与模型从 GPL-3.0 切到 Apache 2.0：38 个 INT4 语言包覆盖 75 种语言和文字变体，每包约 30–38MiB、加载内存约 46MB，用 Rust 运行时、C API 与 WebAssembly 在手机、桌面和浏览器离线运行。官方模型卡称，M5 Pro 四线程约 120 倍实时，Chrome 中约 60 倍，Z Fold7 约 39 倍；英文包 FLEURS WER 7.8%，简体中文 CER 10.0%，另配 4MiB、覆盖 78 种语言的 tinylid 语种识别器。它没有官方桌面 App 或命令行程序，最快用法是浏览器 Demo；仓库也提供 40 个 float32 检查点与训练、微调、量化脚本。
[原文](https://github.com/dkaraush/tinyasr)

**7. VoxCPM2 冲上 GitHub 日榜：2B 无分词器 TTS，支持 30 种语言与 48kHz 输出**
12 月 31 日 GitHub 趋势榜上，OpenBMB 的 VoxCPM2 以约 4.67 万星、单日新增 495 星进入日榜。该项目采用无分词器的扩散自回归架构，2B 参数、基于 MiniCPM-4 主干，在超过 200 万小时多语种语音上训练，支持 30 种语言、文本描述生成音色与参考音频克隆，输出 48kHz 音频；代码与权重为 Apache 2.0，RTX 4090 上报告 RTF 约 0.3，接入 Nano-vLLM 可到约 0.13。它把语音生成从离散 token 改成连续潜空间，官方称音色克隆只需短参考音频，并支持用文字描述指定性别、年龄、情绪和语速；目前没有托管 API。
[原文](https://github.com/OpenBMB/VoxCPM)

**8. yaaf 0.2.0-alpha.1：一份 Agent 定义切换五种模型 Harness**
12 月 26 日，Kimaya Tech 发布自托管 Agent 平台 yaaf 0.2.0-alpha.1：一份 Agent 定义可切换 Claude Agent SDK、OpenAI Agents SDK、Antigravity SDK、Pi 与 google-adk，MCP 工具、记忆、审批和 Slack/Teams 渠道保持不变，用户 OAuth token 不进入 Agent。控制面用 Go，Studio 用 React/Tailwind，存储为 Postgres+pgvector、Redis、MinIO；运行时与 SDK 为 Apache 2.0，控制面和 Studio 为 BSL 1.1，目前仅 Claude 适配器有真实模型测试。项目同时给出本地进程、Docker、GKE gVisor 以及 AWS Bedrock、Vertex AI、Azure AI Foundry 运行驱动，但云驱动目前只用模拟器测试；alpha 阶段 API、agent spec 与存储格式都可能变动。
[原文](https://github.com/kimayatech/yaaf)

**9. Robin Review：MIT 许可的 PR 审查 Action，自带 Key 跑在自家 CI**
12 月 31 日上线的 Robin Review 是 MIT 许可的 GitHub Action：在仓库自己的 CI 中调用任意 OpenAI 兼容端点，包括 OpenAI、Azure、Groq、OpenRouter 或本地 Ollama，只需配置 LLM_API_KEY、LLM_BASE_URL、LLM_MODEL 三个 secret。它把问题按 High、Medium、Suggestion 三档贴在 diff 上，给出摘要与一键修复建议，支持 /robin 重新审查和 /summary 生成 PR 摘要；没有 SaaS 账号与席位配额，费用只付给模型提供方。它把审查逻辑放在仓库的 GitHub Actions 里，不经过 Robin 服务器，适合不愿把代码上下文交给 SaaS 的团队；代价是模型 token 费用与 CI 时长需自担。
[原文](https://github.com/antongulin/robin)

*本期由站点自动生成 · 信息以原文为准。*

---
title: 电网过载算到毫秒，45 秒视频一镜生成，11.9B 权重全阶段开放
date: 2026-12-14T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期最值得看的主线是“把模型塞进真实流程后，账要怎么算”。谷歌 DeepMind 12 月 11 日的 CANOS 把图神经网络与可微潮流求解器绑在一起，在合成电网上把线路过载压低 31% 和 21%，耗时从秒级压到毫秒。阿里 HappyWan 把单次生成拉到 45 秒、最多 70 个参考素材，试图省掉拼接。开源侧，Aleph Alpha 将 11.9B 的 Bienenelfe-Mini 四个训练阶段全部以 Apache 2.0 放出，却明确不建议上生产；Cloudflare 开源 Rust 推理引擎 Infire，自测预填充快 44%。这些数字能不能落到你的流程里，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 谷歌 CANOS 把电网过载压到毫秒：PST 降 31%，开关降 21%**
Google DeepMind 12 月 11 日公开 CANOS-PST 与 CANOS-Switch：两者把图神经网络和可微潮流求解器绑在一起，一个预测移相变压器档位，一个预测变电站开关组合。移相变压器与站内开关都是电网上已经装好的硬件，改的是设定而不是新建线路。在合成但贴近真实的电网上，PST 版把线路总过载压低 31%，追平传统优化器，速度快两到三个数量级；开关版压低 21%，略优于慢速精确解。团队强调这仍是研究，离控制室还有距离，但美国 2025 年拥堵成本超过 170 亿美元、欧洲 2024 年约 89 亿欧元，已经说明了这条路的价码。
[原文](https://getaibook.com/news/deepmind-canos-pst-switch-grid-congestion-31-percent/)

**2. SPECTER3 把科学检索读到 32K，base 版召回率 82.4%**
Ai2 12 月 8 日发布 SPECTER3 与 SPECTER-Bench：四个嵌入模型覆盖 270M、0.6B、4B 与 0.6B late-interaction，全部 Apache 2.0。稠密版输入上限从 SPECTER2 的 512 token 提到 32,000，用任务指令替代适配器；在 48 个检索测试集上，base 版 Recall@100 为 82.4%，上一代是 67.1%。训练只用了约 74 个 A100 小时，权重、数据与评测代码一起放出。Ai2 称 small 与 base 各自都能压过比自己大一档的通用嵌入模型，这对预算有限的索引重建很关键，做文献综述与专利检索的团队可以直接换索引。
[原文](https://dailyaibrief.com/news/ai2-releases-specter3-models-scientific-patent-search-NANTFdpi)

**3. HappyWan 单次生成 45 秒视频，70 个参考素材不再拼接**
阿里 12 月 7 日（北京时间 8 日）发布第四代视频模型 HappyWan：单次生成最长 45 秒、1080p/24fps，对白、音乐与音效随画面同步，最多接收 70 个参考素材（50 张图、10 段视频、10 段音频），并支持按时间戳只改一段而不重生成整片。它同时覆盖文生视频、首尾帧、参考生视频、视频编辑与视频延长五种模式，目标是把一条完整镜头留在同一次请求里。发布前它以 Black Falcon 匿名参加 Higgsfield 竞技场，35,517 轮盲投拿到 Elo 1194、64% 胜率，排在 Seedance 2.5 之前；权重未开放，入口在千问云与 fal。
[原文](https://www.alibabacloud.com/blog/alibabas-new-video-model-can-generate-up-to-50%25-longer-outputs_603855)

**4. Tether 开源 TranscribePsy2：25 种欧洲语言，手机离线可跑**
Tether 的 QVAC 团队 12 月 10 日发布第二代开源语音识别 TranscribePsy2：0.6B 版 627M 参数覆盖 25 种欧洲语言，250M 版 254M 参数覆盖 8 种，权重开放，可离线跑在手机与笔记本上。两款都用 FastConformer 编码器加 TDT 解码器，输入固定 16 kHz 单声道，0.6B 默认逐字转写，另有一个 clean 模式。官方称 0.6B 在 Open ASR Leaderboard 的 25 个测试集上全部优于 NVIDIA Parakeet-TDT-0.6B-v3，英语错误率低 19%、多语低 17%；Common Voice 25.0 上平均低 20%。4-bit GGUF 分别只有 411 MiB 与 180 MiB，但许可写明限研究与教育用途，商用要先看清条款。
[原文](https://fosspost.org/tethers-qvac-releases-transcribepsy2-open-speech-recognition-models/)

## 开源与工程

**5. Bienenelfe-Mini 把四个训练阶段全放出：11.9B、Apache 2.0**
Aleph Alpha 12 月 12 日把 Bienenelfe-Mini 的四个阶段全部放到 Hugging Face：11.9B 总参数、每 token 激活 0.65B，50 层、384 个专家选 6 加 1 个共享专家，Apache 2.0。它沿用 Bienenelfe 1.0 的数据与配方，用 10T 预训练、2T 中训与 100B 长上下文扩展，把窗口拉到 262,144 token；base、SFT、RL 与从 1.1 蒸馏的版本都能下载。它比 Bienenelfe 1.0 窄约 2.5 倍，RL 训练能塞进单节点。官方明确说这是研究模型、不要上生产，Q4_K_M 约 8GB，单卡即可跑。
[原文](https://hol.org/blog/bienenelfe-mini)

**6. Cloudflare 开源 Infire：预填充快 44%，但只作研究参考**
Cloudflare 12 月 11 日以 Apache 2.0 开源 Rust 推理引擎 Infire。它在 8 张 H200 上跑 Kimi K2.7 Code、高并发时，预填充比 SGLang 0.5.18 快最多 44%，解码快 14%；把预填充与解码拆到两台服务器后，Workers AI 生产流量的 p90 每 token 时间降到约三分之一。Infire 的意义不在替代 SGLang，而在于把批处理、KV 缓存与 CUDA 内核的取舍摊开给后来者看。它同时承认 Infire 在模型适配上已落后一代，不会用于新模型部署，代码只作研究参考，团队后续回到 SGLang 与 vLLM 上做代理层。
[原文](https://blog.cloudflare.com/open-sourcing-infire)

**7. ADK 默认语音模型 12 月 13 日退役，升级还带 6 个新问题**
Google ADK 的 Python 版把默认 Live 模型硬编码为 gemini-live-2.5-flash-native-audio，而 Vertex AI 已在 12 月 13 日让该型号退役，替代者是 gemini-3.8-live；Issue 8589 指出 llm_agent.py 第 287 行和 LiveKitToolset 示例都没改。12 月 9 日同步发布的 python-genai/js-genai 3.9.0 与 adk-python 2.16.1 加了请求级 cache_control 与敏感字段脱敏，但也带来回车误开遥测、首轮语音慢约 1 秒、A2A 流式丢字等 6 个新问题。对还在用 ADK 跑实时语音代理的团队，升级前应先显式指定 model，再回归首轮延迟与流式输出。
[原文](https://digintoai.com/zh/articles/adk-12-13-google-genai-v3-9-0-6-bug-794a8f05ac1b)

**8. ARTEX 一天涨 1,501 星：把渗透测试拆成规划器与执行器**
12 月 12 日，自托管渗透测试平台 BaaRai/ARTEX 一天涨 1,501 星，总量 38,522、fork 13,928，用 Go 写、AGPL-3.0。它把任务拆给 planner，再由 worker 调真实工具执行，结果写进资产图与进度图两张关联图；每条发现都绑定原始 HTTP 请求与响应，并带人工审批、范围规则和预算上限。项目是 Autumn-27/ARTEX 的社区延续，仓库把攻击面与测试进度分开记录，避免把“扫到了”当成“打穿了”。对红队这是效率工具，对其他人则提醒：这类代理的能力边界，最终要靠授权与证据来兜。
[原文](https://blockchain.news/news/baarai-artex-github-trending)

**9. Ponytail 5 让编码代理少写一半代码，测试覆盖反升到 98%**
12 月 13 日，DietrichGebert/ponytail 一天涨 1,323 星、总量 211,217，核心是给编码代理用的 Ponytail 5 技能。作者称在 Claude Code 的 39 个任务上，它把代码量压 53%、开发时间压 41%、成本压 26%、token 压 45%，同时 98% 的风险逻辑带测试（不用时 68%）；SQL 注入、路径穿越与限流三类安全任务 30 次运行全部通过，盲评以 110 比 67 胜出。它把“少写代码”当成目标函数，而不是让模型一味堆实现；对审查者来说，测试覆盖的提升比省下的 token 更值得看。数字均来自作者，换仓库前值得自己复跑。
[原文](https://github.com/DietrichGebert/ponytail)

*本期由站点自动生成 · 信息以原文为准。*

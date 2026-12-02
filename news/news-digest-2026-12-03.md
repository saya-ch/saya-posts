---
title: Gemini 4 Live 语音延迟降到三分之一，亚马逊 1.1T 权重开放下载
date: 2026-12-03T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期两条主线都在把“实时”做成可交付的能力。Google 12 月 2 日放出 Gemini 4 Live 与 Live Translate，官方称音频延迟降到三分之一以下，覆盖 70 多种语言，并把可调思考档位带进语音对话；亚马逊则在 re:Invent 端出 1.1T 总参、55B 激活的 Ergo，DeepSWE 拿到 74.2%，每百万 token 输入 1 美元，权重直接放上 Hugging Face。文档侧，IBM 用 2B 与 500M 的 Granite Docling V2 把整页转换做到 96.5 分；腾讯 Hy3D 3.6 把默认面数抬到 200 万。开源生态这边，Hugging Face 秋季报告给出 300 万模型、17 万个 Qwen 衍生模型的底盘。想核对每个数字的口径与许可证边界，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Gemini 4 Live 把语音延迟压到三分之一，翻译覆盖 70 多种语言**
Google 12 月 2 日发布 Gemini 4 Live 与 Gemini 4 Live Translate，官方称音频延迟降到原来的三分之一以下，并首次在语音对话里给出可调思考档位：简单寒暄走低档，复杂任务切高档，调用工具时可先应答再并行处理。Live Translate 支持 70 多种语言，开发者可调用 2,000 多种预置音色与自定义声音复刻，并拿到主动视频能力。两款模型当天进入 Gemini 应用、Search Live、Google Translate 与 Meet，智能眼镜 12 月 10 日上架，AI Studio 与 Live API 仍为预览；Google 称开口只需 0.39 秒，但该数字尚缺独立复测。
[原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate)

**2. 亚马逊 Ergo 开放 1.1T 权重：55B 激活，DeepSWE 74.2**
亚马逊 12 月 1 日在 re:Invent 发布 Ergo，MoE 总参 1.1T、每 token 激活 55B（256 个路由专家取 8 个，另加 1 个共享专家），上下文 1M、单次最多输出 128K，知识截止 2026 年 6 月。官方称它在 DeepSWE 拿 74.2%、FrontierSWE v2 32.0%、Terminal-Bench 4.0 46.2%、GDPval 86.2%，在美国开放权重模型里七项编码基准全第一，但 Kimi K3.1 Pro 的 77.9% 仍更高。Bedrock 定价每百万 token 输入 1 美元、输出 3 美元，Trainium3 上 400+ tok/s；自托管最小 MXFP4 权重 626GB，用的是亚马逊自有许可而非 Apache 2.0。
[原文](https://www.aboutamazon.com/amazon-ergo)

**3. IBM 把整页文档转换压进 500M：96.5 分对旧版 79.4**
IBM Docling 团队 11 月 30 日发布 Granite Docling V2 的 2B 与 500M 两个版本，均为 Apache 2.0。两者一次生成 DocLang，保留标题、段落、合并单元格、LaTeX 公式、代码与阅读顺序，可导出 Markdown、HTML 或 JSON。在 16,205 页、九个基准的重标注集上，2B 得 96.5 分（单张 H100 3.8 页/秒），500M 得 94.9 分、18.49 页/秒，旧版 258M 只有 79.4 分。同批还放出 4B 的 Granite Vision 5.0，11 项基准平均 87.4，补上多面板图表与 12 种语言表格抽取。
[原文](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)

**4. 腾讯 Hy3D 3.6 把默认面数抬到 200 万，纹理到 8K**
腾讯混元 11 月 27 日发布原生 3D 生成模型 Hy3D 3.6，默认输出面数从上一代的 50 万提高到 200 万，支持 1,000 到 200 万面可调、2K/4K/8K 纹理与 PBR 材质，输入可以是文本、单图或最多 8 张多视角图，导出 GLB、OBJ、FBX、USDZ、STL。官方称在数百名专业 3D 艺术家的盲测里，几何、纹理与可用性三项领先，混元 3D 系列社区累计下载 653 万次。API 走腾讯云 Token Hub，模型名 hy-3d-3.6，权重未开源；高面数资产进游戏前仍需重拓扑与 LOD。
[原文](https://www.invenglobal.com/articles/29299/tencent-launches-3d-asset-generation-model-hy3d-36)

**5. 82 页综述把视频模型重新定义为“生成式渲染器”**
12 月 1 日上传 arXiv 的《Video Models as Generative Renderers》梳理 347 篇工作、72 个代表系统与 30 个基准，提出一条“规格阶梯”：第 0 层纯文本提示，第 1 层主体参考，第 2 层图像、片段、音频与定时文本的组合，第 3 层由程序、游戏引擎或模拟器给出的外部结构，又分固定片段与流式状态两种。作者认为视频生成正从“开放式内容发明”转向“忠实条件渲染”，并把持久程序化状态、原生 clay 参考与实时流式列为 2026 年系统区别于 2023 年管线的关键。
[原文](https://arxiv.org/abs/2612.02428)

## 开源与工程

**6. Hugging Face 秋季报告：300 万模型，Qwen 衍生模型超 17 万**
Hugging Face 11 月 30 日发布《State of Open Source》秋季版：公共 Hub 已有 300 多万个模型、约 100 万个数据集、150 万个 Space，2026 年前十个月新增约 200 万个仓库；全站累计下载 38 亿次，81% 的数据集由个人账号上传，组织拿走约一半下载。Qwen 以 17 万多个衍生模型继续当“公共底座”，Qwen3.8-27B 首月拿到 1.3 万赞、三个月逼近 1.9 万。报告称开放模型在编码与智能体上距闭源前沿只差几个月、价格约为十分之一，但科学推理仍是 32 分对 58 分。
[原文](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)

**7. huggingface_hub 2.5.0：泄露的 token 可当场吊销，沙箱能断网**
11 月 26 日发布的 huggingface_hub v2.5.0 加了 `hf auth revoke`：任何人拿着泄露 token 的原值就能吊销，不必登录，Python 侧 `revoke_tokens()` 按 1,000 个一批发送，token 主人会收到邮件。沙箱新增网络策略，`network="none"` 断掉全部出站，或传 allowlist 只放行指定 IP、端口与域名；策略由沙箱服务端用 seccomp 与 Landlock 执行，覆盖沙箱启动的每个进程，进去后连 root 也拆不掉。同版还支持用 DuckDB 直接对 Hub 数据集跑 SQL。
[原文](https://github.com/huggingface/huggingface_hub/releases/tag/v2.5.0)

**8. llama.cpp 把 AMD 本地推理成绩做成公开看板**
ggml-org 与 AMD 合作，11 月 26 日在 Hugging Face 上线 llama.cpp 基准看板，首发覆盖 Radeon 8060S（gfx1151）与 Radeon AI Pro R9700S（gfx1201）两块芯片。看板按硬件、模型、构建号三个维度切分，指标是 PP512 提示处理与 TG128 文本生成，支持 Q4_K_M、Q8_0、BF16、F16 四种 GGUF 格式与 Flash Attention 开关；每周用 llama-bench 跑 10 次取结果，原始数据全部公开，模型覆盖 Inkling 2 Mini、Qwen、Gemma、gpt-oss 与 LFM。对本地部署者，这比一张过时的跑分截图更能判断某次构建是提速还是倒退。
[原文](https://huggingface.co/blog/ggml-org/llamacpp-amd-bench)

**9. SafeWorld 与英伟达把机器人安全评测搬进 Isaac Lab**
12 月 1 日 GTC DC 上，SafeWorld 宣布与英伟达合作：用 Isaac Sim 搭安全测试工作流，用 Isaac Lab-Arena 做公开的物理 AI 安全基准与排行榜，再把 SafeWorld 的风险变异测试接进 NVIDIA OpenShell，由后者在文件与网络层执行策略。两层设计是先在仿真里从真实机器人数据生成风险变体，再由 OpenShell 在运行时拦截越界命令。双方没有公布基准的评分门槛、硬件最低配置与商业定价，也没有给出独立复测结果，实际约束力仍待验证。
[原文](https://www.webwire.com/ViewPressRel.asp?aId=364886)

*本期由站点自动生成 · 信息以原文为准。*

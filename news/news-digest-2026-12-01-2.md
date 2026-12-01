---
title: 708B 开源旗舰吃到 1M 上下文，小模型 64K 显存只要 1.55 GiB
date: 2026-12-01T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主角是把长上下文做成可付账单的两条路线。Sber 把 708B 的 GigaChat 4 以 MIT 协议开放，用 48 层 Gated DeltaNet 加 16 层稀疏注意力撑起 1,048,576 token，SWE-bench Verified 报 80.89%；Ai2 的 Olmicro 则用 4:1 混合层把 2.7B 在 64K 下的上下文显存压到 1.55 GiB，约为全注意力对照的五分之一。训练侧，字节与港大的 Laminar 把 rollout 与训练解耦，Qwen3-Coder-30B 在 SWE-bench Verified 上从 46.6% 升到 52.2%，样本少 33%、GPU 小时少 64%。数字之外，这些结果大多带着自家评测与硬件口径的边界，正文逐条标出了适用范围。对自建推理的团队，这些数字直接决定一张卡能放多长的文档、一次训练要烧多少卡时。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Sber 把 708B 的 GigaChat 4 以 MIT 开放，原生 1M 上下文**
Sber 11 月 26 日放出 GigaChat 4，旗舰是 708B 总参数、每 token 激活 41B 的 MoE，64 层里 48 层 Gated DeltaNet、16 层 MLA 加 DeepSeek 稀疏注意力，每次查询只选 2,048 个历史 token，上下文从 32K 经 128K 扩到 1,048,576。官方模型卡在推理模式下报 SWE-bench Verified 80.89%、Terminal-Bench 2.0 71.26%、LiveCodeBench v6 88.82%，但 HLE 纯文本只有 23.91%；FP8 权重需两个节点各 8 张 H100 才能起 SGLang。同批的 37B-A4B 对个人用户另有一套非商用许可，选型时得把两个尺寸分开看。
[原文](https://mlq.ai/news/sber-open-sources-gigachat-4-a-708b-model-with-a-1m-token-context)

**2. Ai2 开源 Olmicro：五个尺寸共用一套 4:1 混合层配方**
Ai2 11 月 30 日发布 Olmicro，275M、450M、810M、1.4B、2.7B 五个基座共用 80% Gated DeltaNet 加 20% 全注意力的架构，并去掉位置编码，原生 64K 上下文。2.7B 在 65,536 token 时上下文显存约 1.55 GiB，全注意力对照要 7.50 GiB；它在 OlmoBaseEval 上均分 56.5，与用两倍多 token 训练的 SmolLM3 3B（56.7）基本持平，400 步 RL 把 MATH-500 从 37.4% 拉到 77.3%、AIME 2026 从 1.5% 拉到 14.5%，1,707 个中间 checkpoint 一并公开。三阶段配方在中训练与长上下文扩展上各加 100B token，最小的 275M 在单台 8 卡 B300 上一天就能训完。
[原文](https://allenai.org/blog/olmicro)

**3. NVIDIA 让模型自己管上下文：32K 预算下 OfficeQA 从 21% 到 56%**
NVIDIA 11 月 25 日的论文在自研 harness NOOA 里加了 context API，让模型自己决定何时折叠、归档和取回历史，并在 8K 到 512K 的预算上跑文档研究与机器学习工程。GPT-6.1 在 32K 预算的 OfficeQA Pro v2 上从 21% 升到 56%，Kimi 在保持精度的同时最多少用 41% 输入 token；但模型差异极大，Claude Opus 5.5 只在 4% 的任务里调用该 API。作者还顺手把 SGLang 的后缀 KV 复用接上，单请求预填计算降了 4% 至 15%。这也说明 context API 眼下更像可选项，harness 仍要保留自动摘要兜底。四个模型之间的调用率差异，比那 35 个百分点的涨幅更值得记。
[原文](https://arxiv.org/abs/2611.34147)

**4. 超长回答会在跑完前变成亏损：SnowballCost 给出两条阈值**
这篇 11 月 27 日的测量论文把 vLLM、SGLang 等引擎在最长 1M token 输出下的账算了一遍：即使优化过的引擎，解码时间也随输出长度超线性增长，且少数超长请求会在正常流量结束后继续占着 GPU。作者从显存流量推出一个可迁移的成本模型，只要按模型、GPU 和引擎重标系数即可，并给出两条阈值——线性估计开始失效的长度，以及单条请求由盈转亏的长度；跨请求看，普通请求的 SLO 达标率几乎不受影响，问题集中在超长请求自身。对按 token 计费的服务，这类请求还会把整批账单拖长。论文同时公开了请求轨迹与分析脚本，方便按自己的引擎复算这两条线。
[原文](https://arxiv.org/abs/2611.37527)

## 开源与工程

**5. IBM 开源 Granite Docling V2：整页转成 DocLang，2B 版 96.5 分**
IBM 11 月 30 日按 Apache 2.0 放出 500M 与 2B 两档文档转换模型，不再把页面压成纯文本，而是输出 DocLang——每个标题、表格单元格、公式和图片都带元素类型、页面坐标与阅读顺序，再由 docling-core 转成 Markdown、HTML 或 JSON，DocLang 0.9 本身由 LF AI & Data 下的联合开发基金会托管。在自建的 16,000 多页、9 个基准上，2B 版得 96.5、单张 H100 每秒 3.8 页，500M 版得 94.9、每秒 6 页，官方称精度超过参数量最多十倍于它的对照模型，但速度与分数都来自自家重标注的评测集。同批还有 Granite Vision 5.0 4B 与 748M 的视觉嵌入模型，分别负责复杂图表抽取和页面检索。
[原文](https://research.ibm.com/blog/new-granite-models-help-agents-put-enterprise-documents-to-work)

**6. 字节与港大开源 Laminar：rollout 与训练解耦，GPU 小时少 64%**
Laminar 把采样、缓冲、训练和权重同步拆成四条独立循环，每条轨迹只在一个策略版本下跑完以保住前缀 KV cache，再用 Repack 把长尾轨迹集中到少数推理副本，让其余副本先拉新权重。用 Qwen3-Coder-30B-A3B（30.5B 总参、3.3B 激活）在 SWE-rebench 上训练后，SWE-bench Verified 从 46.6% 升到 52.2%，比同步基线少 33% 样本、少 64% GPU 小时，论文报出最高 5.48 倍吞吐；但对比混用了 H100 与 H800，仓库也只有一个提交、推理后端仅支持 vLLM。权重经每节点一个 CPU relay 在 RDMA 链上广播，72B 模型 1.6 秒内可铺到 128 个节点。
[原文](https://www.marktechpost.com/2026/11/24/bytedance-seed-laminar-async-rl-post-training-framework)

**7. Sber 再开 FRIDA V2：整页检索加不生成文本的判定模型**
11 月 28 日更新的 FRIDA V2 包含三款模型：2B 的 FRIDA-Embeddings V2 基于 Qwen3.5-2B、MIT 协议，能对含表格和图的整页文档同时给文档级与 token 级向量；1.8B 与 28B-A2.5B 的 FRIDA-Decisions V2 用 Apache 2.0，只对给定选项做选择、打分和重排，不自由生成，支持 32K 上下文与图像输入。28B 版在 Decision Index v0.3 上报 62.7 分，略高于商业模型 Jev 1.14 的 62.2；1.8B 版在短文本上峰值显存 4.6 GB，适合先在小机器上跑通链路；28B 版则要多卡才装得下。
[原文](https://github.com/ai-forever/FRIDA-Decisions)

**8. Hugging Face 秋季开源报告：300 万模型，科学数据集一年翻四倍**
11 月 30 日发布的报告显示，Hub 上已有超过 300 万个公开模型、100 万个数据集和 150 万个 Space，十个月新增约 200 万个仓库；1 月 1 日到 11 月 20 日新增 18,400 个科学数据集，是去年同期 4,200 个的四倍多，科学模型发布从约 6,200 增至 14,800。报告用 AI World 综合榜估算开放模型落后闭源前沿约 2 到 5 个月；DeepSWE 上 GLM-5.3 与 Kimi K3 各解出 69%、Claude Fable 5 为 70%，但 Terminal-Bench-Science 上 DeepSeek V4.1 Flash 1017 只有 13%、GPT-6 Astra 为 63%。报告还统计 Qwen 的衍生模型已超过 17 万个，组织账号贡献了全站下载量的一半。开放权重不等于开源，许可差异仍是选型时绕不开的变量。
[原文](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)

*本期由站点自动生成 · 信息以原文为准。*

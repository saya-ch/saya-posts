---
title: 26.4B 基座只发预训练权重，谷歌转写降价 36%，SVG 装下音视频
date: 2026-12-13T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“把未包装的能力交出来”。Thinking Machines 12 月 11 日开放 Inkling 2 Mini Base，26.4B 参数、Apache 2.0、512K 窗口，只到预训练阶段，给对齐研究一个没有 SFT 痕迹的起点。谷歌 12 月 10 日把转写拆成批量与实时两款，覆盖 93 与 88 种语言，批量价格降 36%。Qwen-SVG 则把图像、动画、字幕和语音塞进一个可编辑的 SVG 文件。工程侧，covex-neuron 用 16 颗 Trainium2 撑起 1.1T 模型，context-mode 把工具输出挡在上下文之外；同样的模型换一套内核与缓存，成本曲线就会变。这些数字能不能落到你的流程里，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Inkling 2 Mini Base 只交预训练权重，26.4B 参数放在 Apache 2.0 下**
Thinking Machines 12 月 11 日开放 Inkling 2 Mini 的预训练检查点：26.4B 总参数，单圈激活 3.4B，中间 12 层循环三次后每 token 合计 5.4B，支持 512K token 窗口与图文输入。权重放在 Hugging Face 与 Tinker 上，前者供下载，后者提供采样与 LoRA 微调；混合 NVFP4/MXFP8 的权重约 20GB，官方在单台 DGX Spark 上验证，建议 32GB 以上显存。它没有聊天模板、SFT 与拒绝策略，卖点是让研究者从干净分布出发做人格、midtraining 与对齐实验；同门还有 594B 的 Small，这条线把可本地实验的体量压到 20GB 级。
[原文](https://www.aichatdaily.com/ai-models/thinking-machines-releases-open-weight-inkling-2-mini-base)

**2. 谷歌把转写拆成批量与实时两款，批量价格降 36%**
12 月 10 日，Google 上线 Gemini Transcribe 1 与 Transcribe Live 1：前者吃最长 8 小时的录音，覆盖 93 种语言并返回词级时间戳；后者面向实时语音代理与电话，支持 88 种语言、单次会话 10 分钟；批量款不支持 Batch API 与上下文缓存，长音频要走后台模式。批量款词错率 2.2%、处理速度快约 30%，每千分钟 3.20 美元，比上代低 36%；实时款为 2.6%，流式错误减少 36%。两款都支持 1,000 个自定义词条，在 FLEURS 上 Google 称 25 种主要语言里有 19 种错误率低于 5%，并已进入 Gemini 应用与 YouTube 自动字幕。
[原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

**3. Qwen-SVG 用一份 SVG 装下图像、动画、字幕与语音**
Qwen 团队 12 月 10 日公开 Qwen-SVG 的报告与样例仓库，覆盖 9 类生成与转换任务、67 个案例：画面写成 `<path>` 路径，动画交给 CSS keyframes，字幕是 `<text>` 节点，语音经改进的离散余弦变换编码成 CodeAudio。报告由 Qwen-Image 团队完成，Chenfei Wu 为通讯作者，仓库公开一天就在 Hacker News 拿到 738 点。一段 7.3 万采样点的语音只占 107 行，4.4 秒的“喝茶说话”样例能在浏览器直接播放；但仓库没有权重、推理代码、许可证与基准分，目前更像表示层的可行性演示。
[原文](https://github.com/QwenLM/Qwen-SVG)

**4. WorldRender 把“回到原地还认得出”做成 3,699 条轨迹的基准**
腾讯 ARC 等团队 12 月 7 日提交的 WorldRender，用 461 张游戏地图生成 3,699 条局部回访轨迹，每条都配 RGB、三档精度的彩色与白模代理、深度、法线、光流及材质缓冲，覆盖第一与第三人称、长距离穿越。作者还给出几何引导的记忆机制，按深度找回历史视角作参考；其模型在回访一致性上超过闭源对照，但没有独立复现，数据集与适配器才是更可直接使用的部分。
[原文](https://arxiv.org/abs/2612.11702)

## 开源与工程

**5. covex-neuron 用 16 颗 Trainium2 撑起 1.1T 的 Ergo**
12 月 5 日才建仓的 covex-neuron，一周涨到 3,476 星：它在 vLLM 与 vllm-neuron 之上重写 NKI 内核、KV 缓存并行与调度，目标是在 AWS Trainium 上稳住每用户 token 速率；代码以 Apache 2.0 开放，但基准全部跑在自家内核与自家硬件上，换到 GPU 不能直接对比。示例把 1.1T 参数、每层 256 个专家的 Amazon Ergo 放到单台 trn2.48xlarge（16 颗 Trainium2、64 个 NeuronCore）上跑 512K 上下文，加载时把 MXFP4 专家转成 FP8；所有数字都来自作者，且并发升高后单用户速度会明显回落。
[原文](https://github.com/Covex-Code/covex-neuron)

**6. context-mode 把工具输出挡在上下文外，中位回包小 99.4%**
context-mode 用本地沙箱执行读文件、跑命令与抓网页，把完整输出写进 SQLite FTS5 索引，只把代理真正要的那一段回填上下文；它已接入 Claude Code、Codex、Gemini CLI 等 11 个编码代理，GitHub 星数 37,864；安装走 MCP server、hooks 或 npm 包，索引留在本机，默认不上传遥测。作者在 36 条原始输出超过 10KB 的测试行上测得中位回包小 99.4%，一个 1,039,898 字节的 JSON 在上下文里只占 254 字节；但许可证是 Elastic 2.0，属于 source-available 而非开源。
[原文](https://github.com/mksglu/context-mode)

**7. tela 把 MiniMax-H3 的推理压进 3GB 显存**
tela 是 11 月 29 日才出现的 C++20/CUDA 推理引擎，上线两周拿到 1,884 星：它绕过 ComfyUI 的节点图，直接跑 MiniMax-H3 的文生视频、图生视频、FL2VA 与无解码器 pi-H3 1.5，官方称比 ComfyUI 快 81%，并以 3GB 显存流式生成 4–16MP 静帧；它把显存上限与输出分辨率做成可调参数，适合在单卡上试 H3 的镜头与风格。仓库目前没有附许可证，代码默认不可自由复用；把它当性能参照可以，直接进生产要先解决授权。
[原文](https://github.com/sfumato-ai/tela)

**8. moss 把检索塞进低延迟推理，一周涨 2,600 星**
moss 是 BSD-2 许可的推理层，用 Python、TypeScript 与 OpenAI 兼容 API 把语音、网页和长任务代理的检索内置到生成路径，减少一次外挂向量库的往返；仓库已有 5,364 星，本周净增约 2,600。它的定位不是又一个模型服务器，而是让代理在低延迟循环里直接拿到相关上下文；对只有一台小机器、又想跑本地代理的团队，这种二合一比单独堆向量库更省一次往返。具体收益仍取决于索引规模与硬件。
[原文](https://github.com/usemoss/moss)

**9. LangChain 调查 1,100 名代理工程师：87% 跑评测，只有 12% 敢信**
LangChain 12 月 10 日发布 2027 状态报告，样本为 1,100 多名代理工程师与高管：87% 的团队已经跑评测，但只有 12% 很有信心能在生产里抓到质量回退；33% 把安全与合规列为部署首要障碍，去年这个数字是 16%。70% 用 LLM 当裁判；报告没有按公司规模拆分，也没给 LLM 裁判与人工评审的分歧率，这两个缺口决定了数字只能当方向。评测跑起来了、信任没跟上，是这份数据最刺眼的地方。
[原文](https://www.langchain.com/state-of-agent-engineering)

*本期由站点自动生成 · 信息以原文为准。*

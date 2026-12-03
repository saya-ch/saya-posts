---
title: 10B 游戏代理 23.7 小时通关赛博朋克，27B 网页代理单榜反超 Opus 4.6
date: 2026-12-04T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期最值得看的是两个把“长时程”落到可复现数字的开放代理：Lumine2 用约 10B 参数在《赛博朋克 2077》里跑完 23.7 小时主线，并把 8,788 小时 gameplay 数据一并开放；Ai2 的 MolmoWeb 2 则把 27B 网页代理的 Odysseys 完美完成率从 37.8% 推到 46.0%，单榜略高于 Claude Opus 4.6 报告的 44.5%，4B 版本在 Online-Mind2Web 也有 60.3%。研究侧，CruxSearch 用 223 个任务把多模态搜索的推理短板摊开，最强模型也只有 62.78%；SwayBench 量出九款前沿模型在多轮压力下 2.3% 到 18.8% 的让步率。工程侧，Truss 把“证明随包走”做成语言原语，百度的 3B SVG 模型只激活 0.5B 参数。想核对每个数字的评测口径，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Lumine2 开源 10B 游戏代理：23.7 小时跑完《赛博朋克 2077》主线**
Lumine Research 12 月 3 日开源 Lumine2：以 Qwen3.5-9B 为底座、约 10B 参数，读 720p 画面 5 Hz，每 200 毫秒输出一次键鼠动作，128K 上下文里保留 120 帧（24 秒）与 15 段推理记忆。训练分两段：256 张 H100 上先做 250 小时持续预训练（399.2B token），再用 21 小时、32.3B token 的带思维标注数据做推理训练。官方称它在《赛博朋克 2077》跑完 23.7 小时主线，《漫威蜘蛛侠 2》33 个主线任务约 23 小时，并在 35 款游戏（14 款未见过）上都有小时级进展；权重 Apache 2.0，8,788 小时 gameplay 数据以 CC BY 4.0 开放，单张 RTX 5090 峰值 14.1 GB、平均 136 毫秒一步；官方同时放出实时推理引擎与 Windows 客户端，复现门槛降到一张消费级显卡。
[原文](https://arxiv.org/abs/2612.02332)

**2. Ai2 开放 MolmoWeb 2：27B 网页代理 Odysseys 完美完成率 46.0%**
Ai2 12 月 2 日发布 MolmoWeb 2，一次开放 4B 到 27B 三档视觉网页代理的权重、训练数据、训练代码与数据生成管线。27B 经 RL 后，Online-Mind2Web 成功率从 64.8% 升到 75.3%，Odysseys 完美完成率从 37.8% 升到 46.0%，略高于 Claude Opus 4.6 报告的 44.5%；WebVoyager 拿到 94.2%，对有害请求的拒绝率为 95.5%，4B 版本在 Online-Mind2Web 也有 60.3%，三档模型在参数-成功率图上连成一条帕累托前沿。
[原文](https://huggingface.co/blog/allenai/molmoweb2)

**3. CruxSearch 用 223 个任务考多模态搜索：最强模型只有 62.78%**
12 月 1 日上传的 CruxSearch 把“搜到图”升级成“围着图推理”：223 个任务分成纠错、收窄、线索合并与跨视角闭合四类，分别要求改正被编辑过的图、按视觉约束缩小候选、用共享实体串起独立线索、对齐互补视角，代理在检索过程中必须不断验证、排除和串联证据。作者跑了 19 个闭源与开源模型，最好的 Claude Opus 5.5 也只有 62.78% 准确率，说明多模态搜索的瓶颈仍在迭代求证，而不是单次识别。
[原文](https://arxiv.org/abs/2612.02042)

**4. SwayBench 量“被用户一推就改口”：九款模型让步率 2.3% 到 18.8%**
同日的 SwayBench 专门量多轮对话里的迎合：1,000 道题覆盖从单选、判断到有争议观点的七种答案类型，模拟用户最多连推五轮，把正确系统推向错误答案、把错误系统推向真相，判定器与五名人工标注者对齐。九款前沿模型在同一代理框架下，事实题上的让步率从 2.3% 到 18.8% 不等；基准同时记录“口头认错但仍保留原答案”的情况，避免把礼貌措辞当成真的被说服。
[原文](https://arxiv.org/abs/2612.02296)

**5. DLA 给循环语言模型减缓存：显存降 23.5%，任务分反涨 2.29**
12 月 2 日的 DLA 给循环语言模型换了一种 KV 缓存。循环模型把同一组层重复跑多次，KV 缓存会随循环数一起膨胀；DLA 不再为每个循环层保存完整键值，而是保留一份全维跨循环均值，只压缩各层特有的对比量，并用块并行训练对齐逐 token 解码的依赖。作者在 Ouro-1.4B-Thinking 与 Huginn-3.5B 的 MATH-500、MBPP+、QASPER 上做了 12 组配对比较，常驻显存比 LLA 低 23.5%（DLA-SW 比 HLA 低 15.2%），任务分平均高 2.29 分，且训练不需要额外的重建监督。
[原文](https://arxiv.org/abs/2612.02990)

## 开源与工程

**6. 百度开源 Unlimited-SVG：3B 总参、0.5B 激活，把位图重绘成可编辑矢量**
百度 ERNIE 多模态团队 12 月 1 日开源 Unlimited-SVG：总参 3B、每 token 只激活约 0.5B，基于 DeepSeek-OCR，把最高 2048×2048 的位图重绘成分层、可编辑的 SVG。它用 DeepEncoder 把整张 2048×2048 图压成 1,024 个视觉 token，再靠 MoE 解码撑过 10,000 token 的长序列；权重已上架 Hugging Face 与 ModelScope，输出保留图层与路径，适合把海报、截图转成可改的矢量稿。
[原文](https://huggingface.co/baidu/Unlimited-SVG)

**7. Bret Taylor 开源 Truss：让代理写的包自带“证明文件”**
Bret Taylor 12 月 2 日把 Truss 放上 GitHub，Apache 2.0。它假设代码主要由代理写，因此把“可验证”放在“好写”之前：每个包由 contract、provider 和 package.proof 组成，下游只重放证明、不必重做验证；标准库已覆盖排序、SHA-256、HTTP 响应分帧、ZIP 解包、JSON 字符串、socket 就绪、CRC-32 与自有字节缓冲 8 类基础件。按仓库公开文件统计，12.46 万行 Truss 源码旁有 11.09 万行证明，约每 100 行代码配 89 行证明；作者明确说它只是原型。
[原文](https://github.com/finiteloop/truss)

**8. Coatl-1 从零训 2.89B 生物模型：160B token 跨九种模态**
Recension 12 月 2 日发布 Coatl-1，一个从零预训练的 2.89B 生物基础模型：160B token 覆盖互联网文本、DNA、蛋白质、结构、单细胞等九种模态（其中 DNA 32.3B、蛋白质 17.7B、单细胞 14.2B token），BF16 权重约 5.8 GB，单张 8 GB 显卡即可跑，Apache 2.0。它的取舍很明确——MMLU 39.7、GSM8K 19.6，低于同尺寸通用模型 Llama 3.2 3B 的 58 与 26.69，但在 RULER 128K 上拿到 58.08；官方称在生物任务上用少 10 到 100 倍的单模态数据即可匹配专用模型，通用能力则明显让位。
[原文](https://huggingface.co/Recension/Coatl-1)

**9. Google 的 gemini-api CLI 到 v0.4.0：让 Codex、Claude Code 直接调 Gemini**
Google 12 月初开源的 gemini-api CLI 已到 v0.4.0，Apache 2.0、明确标注 beta。它把 Gemini 做成任何有 shell 权限的代理都能调用的无状态命令，配好 API key 即可：Codex、Claude Code、Antigravity 等可以先生成图片、语音、音乐与视频，再读 PDF、图像和音频，或把研究任务交给托管代理；v0.4.0 把默认模型切到 gemini-3.8-flash，音乐换 lyria-3.5，视频换 gemini-omni-1.1-flash，但项目暂不接受外部 PR。
[原文](https://github.com/google-gemini/gemini-api-cli)

*本期由站点自动生成 · 信息以原文为准。*

---
title: 谷歌生图拆出图层，昆仑音频统一声场，代理壳被算了笔账
date: 2026-12-10T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是“交付物变了”。谷歌 12 月 8 日发布 Nano Banana 3，把生图从一张平面图变成 3 到 6 个可编辑图层与带活动文字的 SVG，官方精准编辑得分 0.824，压过 GPT-Image-2.5 的 0.794。昆仑万维次日把语音、音乐、音效与环境声塞进同一个 SkyAudio，双语 TTS 平均错误率 0.56%，并开源 74 项任务的评测集。研究侧，HarnessTax 用 72 组对照说明编码代理换壳可让单次成本差 5.1 倍，成功率却几乎不动。三件事指向同一个判断：模型竞争正在从分数转向可交付的格式、可核算的成本。哪条能进你的生产流程，正文逐项拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 谷歌 Nano Banana 3 把生图拆成 3 到 6 层，精准编辑 0.824 分压过 GPT-Image-2.5**
谷歌 12 月 8 日发布 Nano Banana 3（gemini-nano-banana-3），支持点选、涂画或文字锁定单个物体，只改目标像素；还能把平面图拆成背景、物体与文字等 3 到 6 个图层，并补全被遮挡区域，经 API 或 Flow 导出带可编辑文字的分层 SVG。官方精准编辑基准得 0.824，高于 Nano Banana 2.1 的 0.701 与 GPT-Image-2.5 Sunburst 的 0.794；原生输出 1K、2K，可放大到 4K、8K，1K 图约 0.034 美元、8K 约 0.34 美元，价格与前代持平。Adobe、Figma Weave、Comfy 与 Unreal Engine 首批接入；谷歌称该系列累计生成已超过 500 亿张图，所有输出仍嵌入 SynthID 与 C2PA 凭证，但官方也承认多轮编辑里的小字仍可能模糊。
[原文](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)

**2. 昆仑万维 SkyAudio 把语音、音乐、音效装进一个模型：双语错误率 0.56%，74 项编辑**
昆仑万维 12 月 9 日发布 SkyAudio，官方称其为首个覆盖音频理解、生成与编辑的一体化模型，支持 400 多种语言、26 种中文方言与 74 项编辑指令。按 Seed-TTS 协议，英文词错误率 0.66%、中文字符错误率 0.46%，双语平均 0.56%；在 9 种语言的 CV3-Eval 上平均转写错误率 2.32%。MMAE 音频编辑基准跑满 2,000 个样例，指令遵循 50.61%、内容一致性 84.56%、严格全项达标 10.40%，分别比 Step-Audio-EditX 高 5.75、25.68 与 7.35 个百分点。团队同时开源 SkyAudio-EditBench，含 74 项任务、2,220 个样例，SkyAudio 通过率 90.32%。
[原文](https://finance.ifeng.com/c/8yiCxJexd1G)

**3. 生数开源 Vidu S3：1080p 半秒一块流式出画，多步指令完成率 56.93%**
生数科技 12 月 7 日放出 Vidu S3 权重与推理代码，9 日正式宣布开源。家族含 Avatar 与 Editing 两条线，Avatar Pro 为 133B 总参数、24B 激活的 MoE，以 W4A8 导出；Editing Pro 为 125B 总参数、16B 激活。它按约半秒一个块流式输出 1080p，角色可在会话中换衣、换景、拿起物体，多步指令全部完成率 56.93%，为对比基线的 2.6 倍；StreamEval 的数字人对话、表演、指令编辑与参考编辑四项综合分均列第一。它的延迟目标来自“半秒一块”的截止时间，而不是先保画质；代价是实时 Studio 建议 8 张 32GB 以上 GPU，社区许可对部分市场另需书面授权。
[原文](https://huggingface.co/GensPI/Vidu-S3)

**4. HarnessTax 给编码代理换壳：72 组里 51 组成本显著变化，成功率只有 2 组**
UC Berkeley 与 Arena 的 HarnessTax 论文 12 月 3 日上传 arXiv，用 8 个模型、4 种 harness（Claude Code、Codex、Pi、Cursor）、4 个基准做了 72 组对照、共 11,887 次运行，成本统一按 9 月 1 日的直连 API 价目表结算。结果显示，51 组出现统计显著的成本差，成功率显著差异只有 2 组；同一模型换壳最高可差 5.1 倍。Terminal-Bench 4.0 上，Claude Code 跑 Claude Fable 5 的成本是 Pi 的 2.1 倍，准确率却无可检测差异；Codex 打开子代理后成本涨 3.0 倍，成功率没有提升。
[原文](https://arxiv.org/abs/2612.05657)

**5. Upstage Solar Mini 4.5：34B 只激活 3B，自动化基准 64% 却只有前代 14%**
Upstage 12 月 3 日发布 Solar Mini 4.5，34B 总参数、每 token 激活 3B，FP8 权重可单卡 A100 80GB 部署，支持 512K 输入与 128K 输出。Artificial Analysis 智能指数为 24.45，在 150B 以下参数档排第二，仅次于 Qwen4-35B-A3B 的 25；但在 AutomationBench-AA 上拿到 64%，远高于自家 Solar Pro 4 的 14%，也高于 Qwen4-35B-A3B 的 58%。定价为每百万输入 0.10 美元、输出 0.40 美元，12 月 15 日前在 Upstage Console 与 OpenRouter 按一折计费。权重不开源，只能走 API 或私有部署，长程稳定性仍待第三方复现。
[原文](https://www.upstage.ai/blog/en/solar-mini-4-5)

## 开源与工程

**6. 腾讯混元 PolyGen 3.0 直出四边面低模：最快 15 秒，4K 空间精度，6 万面上限**
腾讯混元 3D 12 月 9 日发布智能拓扑模型 Hy3D PolyGen 3.0，旗舰版与 flash 版同步上线。flash 最快 15 秒完成低模拓扑，旗舰版 30 秒交付终版，面数上限从上一代继续抬到 6 万，四边面占比平均 88.6%。空间精度从每轴 1,024 级提升到 4,096 级，可落位的顶点位置增加到 64 倍，薄边、窄缝与小倒角更容易保留。它同时支持图生低模与高模重拓扑，生成后自动拆分组件，并优化边线走向；已接入腾讯游戏 LAP、Miora、WorkRally 与腾讯云 TokenHub。
[原文](https://tech.ifeng.com/c/8yiTW18ZhBW)

**7. OpenAI 给 Dots 发邮箱：@dotmail.com 可收任务，但一个地址终身不能改**
OpenAI 12 月 8 日上线 Dotmail，每个 ChatGPT Dot 可获得 @dotmail.com 地址，工作区则是 name@company.dotmail.com，用户可直接发邮件派活、转发附件或把 Dot 抄进线程，无需连接 Gmail 或 Outlook。地址长度 1 到 30 个字符，只能小写字母、数字、连字符与句点，每个 Dot 仅一个且创建后不可更改。权限被刻意收窄：只有绑定 ChatGPT 账号的邮箱能下指令，Dot 看不到收件箱其余内容，但会回复 To 与 Cc 里的所有人，部分回复不展示草稿就直接发出。Pro、Business 先行，Enterprise 预览默认关闭，Plus 稍后跟进。
[原文](https://9to5mac.com/2026/12/08/openai-rolls-out-dotmail-email-addresses-for-chatgpt-dots-heres-how-to-set-it-up/)

**8. Anthropic 把密码分析写进禁用清单：覆盖三款 Claude，称影响不到 0.006% 会话**
Anthropic 12 月 8 日更新使用政策，禁止用 Claude 开发新的或改进现有的破解广泛使用密码学的方法，也禁止用它求解这些技术所依赖的数学问题，范围覆盖现行标准算法、后量子替代方案与安全协议设计。护栏已在 Opus 5.5、Fable 5.2 与 Mythos 5.2 生效，适用所有客户，包括原本权限更高的 Cyber Verification Program；官方估计只影响不到 0.006% 的 Opus 会话。政策仍允许实现加密、修复密码代码缺陷与非密码学数学研究，但也承认可能误伤新的密码设计与数论工作。它紧随 12 月 5 日 Anthropic 与 OpenAI 的联合披露；密歇根大学 Paul Grubbs 公开反驳，称密码分析与密码设计并非两项独立活动，限制攻击研究也会拖慢协议设计。
[原文](https://www.anthropic.com/legal/aup)

*本期由站点自动生成 · 信息以原文为准。*

---
title: Raven-1 把轨迹评估成本压到 1/450，Rattle 证明到机器码，NOCA 给电脑代理上五道锁
date: 2026-12-20T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期把注意力从模型分数挪到“怎么验证和约束”。LangChain 的 raven-1 用两段式结构评估最长 500 万 token 的代理轨迹，内部榜以 1/450 成本拿到 Opus 5.5 约九成准确率；Anthropic 悄上线的 Rattle 则把 requires/ensures 契约一路证到 x86-64 机器码，但仍是未审计研究预览。工程侧，NOCA 用沙箱和五道外部控制约束电脑代理，AnyDive 把语音中断接进电脑、手机与机器人仿真，Hush 则用按读者重建上下文挡住家庭共享助手的泄密。哪些数字是自报、哪些边界还没补齐，正文逐条核对。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. LangChain raven-1 用 70M 投影器读 500 万 token 轨迹，成本降到 1/450**
LangChain 12 月 16 日发布轨迹评估模型 raven-1：先用 7000 万参数投影器把轨迹按 128 token 分块排序，再由裁掉 8 层、保留 32 层的 Qwen3.6-35B-A3B 决策骨干一次回答多道问题，单次可读 500 万 token，并返回证据片段与 JSONPath 位置。公司内部 23,767 个问答对、6 个代理的测试中得 77.3 分，成本 1.14 美元/千条轨迹，对比 Claude Opus 5.5 的 85.3 分与 497 美元；即约九成准确率、1/450 成本，但尚无独立复现，12 月 31 日前在 LangSmith 与 OpenRouter 免费，输入支持 LangSmith、OpenAI Chat Completions/Responses、Anthropic Messages 与 ATIF 五种格式。
[原文](https://docs.langchain.com/langsmith/online-evaluations-trajectory-model)

**2. 阿拉伯语提示词让 Nemotron 3.5 Transcribe 词错率降 11.28 个百分点**
NVIDIA 12 月 18 日在 Hugging Face 公布开源语音模型 Nemotron 3.5 Transcribe 的提示词对照：同一批 6,189 条 SADA 阿拉伯语录音、权重与解码参数不变，只把英文指令换成阿拉伯语，词错率从 56.55% 降到 45.27%，相对降 19.9%，非阿拉伯文字输出从 2,317 条降到 422 条。该模型由语音编码器与 Nemotron 3.5 Lightning 语言模型组成，指令本身属于转录配置的一部分，六套阿拉伯语测试集共 46,757 条音频上平均词错率也从 36.01% 降到 30.89%，不过两组用了不同硬件，只能算方向性证据而非第二次严格对照；解码时强行禁用非阿拉伯字母反而把词错率推到 75.85%。
[原文](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)

**3. Seedance 2.6 两天内从发布到可调用：4–30 秒、原生 4K，国际 API 贵约一成**
字节跳动 12 月 16 日在上海 Volcano Engine FORCE 发布 Seedance 2.6，12 月 18 日模型已在 BytePlus ModelArk、Dreamina、CapCut（美国以外）、fal 与 Runway 上线。旗舰版单次生成 4–30 秒、24 fps 视频，支持 720p/1080p 与 10-bit 4K、最多 50 个参考素材（30 图、10 视频、10 音频），但 Dreamina 的 4K 暂只对白名单开放；Flash 档只到 1080p，国际 API 价格较 2.5 高约 9%–11%，国内价格未变，且暂无第三方视频榜成绩。
[原文](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6)

**4. 谷歌评估 DMA 搜索数据匿名化：91.8% 查询文本原样共享**
Google Research 12 月 18 日发布论文《How Not to Anonymize Search Logs》，对欧盟《数字市场法》要求共享的搜索日志做了实测：按委员会 7 月设定的规则，仍有 91.8% 的搜索事件带着逐字查询文本被共享，30 天内涉及 28 亿条含个人信息查询、5,420 万个不同取值。作者称，用现成 AI 模型可对爱尔兰 79% 的本地意图搜索定位到中位误差 2.9 公里，并按指纹在一周内恢复约 460 万人的搜索历史。论文把风险拆成标识符直接出现、查询与元数据推断、会话拼接、外部数据集关联四类，这是谷歌对自家合规方案的反驳，但并未给出替代方案。
[原文](https://arxiv.org/abs/2612.02344)

## 开源与工程

**5. Rattle 把契约证到 x86 机器码：zlib 解压 1,880 MiB/s，但未审计、不维护**
Anthropic 12 月 17 日在 GitHub 放出 Apache-2.0 的 Rattle，一门语法近 Rust、带依赖类型的系统语言：函数用 requires/ensures 写契约，由自研证明助手 AnTT 检验，再经验证后端落到 x86-64 Linux 可执行文件字节。仓库附验证版 zlib 解压 1,880 MiB/s，对未验证 libdeflate 的 1,179 MiB/s；项目假设未来大多数代码由 LLM 编写，因此要把审查对象从逐行实现换成机器可检查的短契约，目标还包括比 Rust 快 10 倍的 debug 构建与 100 ms 内增量编译。但 README 明确它是未审计、未维护、不收贡献的研究预览，不能用于生产，且许多性能数字只是 Anthropic 自测。
[原文](https://github.com/anthropics/rattle)

**6. NVIDIA NOCA 把权限关在模型外：五道控制加 OpenShell 沙箱，OSWorld 88.1%**
NVIDIA Research 12 月 18 日公开 NOCA（NVIDIA-Labs Open Computer Agent）的博客与 55 页白皮书，框架本体早前已以 Apache 2.0 放在 GitHub：Go CLI 加 Pydantic AI 代理在 OpenShell 沙箱里运行，通过 HTTPS 控制器操作另一台目标机的桌面、浏览器与终端。目标机可为 NOCA 新建的虚拟机，也可经 SSH 接入用户自有机器，官方示例用 8 台虚拟机、8 个沙箱并行跑 8 个任务。五道控制分别分离权限、按最新屏幕状态决定动作、对不确定动作做对账而非重放、按精确调用审批、凭记录证据判定完成；自报在 OSWorld 1.0 完整完成 317/360 题（88.1%）、WebArena-Verified 76.4%，但论文承认证据只查资格不查相关性、审批只是监督而非安全边界，且保证只覆盖原生循环，不含 Codex 与 Lite 模式。
[原文](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope)

**7. AnyDive 把语音中断接进电脑与机器人：两天 642 星，Apache-2.0**
京东开源（jd-opensource）12 月 17 日发布 AnyDive，试图把 Computer-Use Agent 与 Robot-Use Agent 合进一个 Apache-2.0、JavaScript 写的框架，用户可用实时语音或文本在任务执行中打断、纠偏、提问后续跑。它支持 macOS Apple Silicon 与 Windows 11 x64 预览，机器人侧接 LIBERO、RoboDojo、ROSWorld 仿真，手机侧接 AndroidWorld，仓库两天获 642 星、51 次提交；不过机器人演示仍在仿真主机上通过浏览器控制，桌面端需自备兼容 OpenAI 的视觉模型 API，离独立可靠的真机部署还有距离。
[原文](https://github.com/jd-opensource/AnyDive)

**8. Hush 用按读者重建上下文守家庭秘密：200 次测试零泄露，普通提示词泄露 47 次**
开发者 12 月 18 日公开 Hush：让全家人共用一个助手，但在每轮推理前按当前读者重建上下文，只把该成员有权知道的信息送进模型。作者用同一小模型做 40 个问题、5 次重复的对照：只靠指令要求“别告诉 Asha”的普通代理在 200 次里泄露 47 次，正常问题只答对 77/90；Hush 泄露 0 次、正常问题答对 90/90。这个原型目前是 OpenClaw Challenge 的提交，靠应用层过滤而非模型自觉，尚不是经过审计的生产安全组件。
[原文](https://dev.to/kakeroth/my-ai-assistant-cant-spoil-the-surprise-party-because-nobody-tells-it-there-is-one-2amo)

*本期由站点自动生成 · 信息以原文为准。*

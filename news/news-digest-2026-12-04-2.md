---
title: Qwen4 开源首秀押 35B 稀疏，M4 与 FLUX 3.1 把价格打下来
date: 2026-12-04T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期看“开放权重怎么落到可用价格”。阿里 12 月 4 日放开 Qwen4-35B-A3B，35B 总参、3B 激活、原生 1M 上下文，Apache 2.0；MiniMax 端出 2.74T 总参、66B 激活的 M4，每百万 token 输入 0.8 美元、输出 3.1 美元，权重却还要等。图像侧，FLUX 3.1 把 1MP 生成压到 3 秒、单张 0.015 美元；语音侧，微软 MAI Transcribe 2.5 以每小时 0.10 美元覆盖 65 种语言。工程侧五场发布都在补可靠性，从 OpenClaw 的更新修复到 llama.cpp 当天接住 Qwen4。四条模型消息其实指向同一件事：能力之外，价格、许可证与能不能在本地跑，正在被放进同一张选型表，细节与口径都在正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Qwen4 首个开放权重落地：35B 总参只激活 3B，原生 1M 上下文**
阿里 Qwen 团队 12 月 4 日把 Qwen4-35B-A3B 放上 Hugging Face 与 ModelScope，Apache 2.0，35B 主参数、每 token 激活 3B，另有 20B n-gram 嵌入与 2B 多 token 预测头，合计约 57B；256 个专家、8 路由加 1 共享，40 层，原生上下文 1,048,576 token。官方对比里 DeepSWE v1.1 报 61.8、Terminal Bench 4.1 报 21.2、APEX Agents v1.1 报 59.0，GPQA 86.9 略低于 Qwen3.8-27B 的 89.2；按 Unsloth 的量化说明，4-bit 版本约 21 到 25 GB，可在 24 GB 的 Mac 上跑。这是 Qwen4 系列第一次放出权重，此前只有 Qwen4-Max 走 API；对想在本地处理长文档的团队，1M 上下文与 3B 激活的组合，比总参数更能决定一张卡能放多少东西。
[原文](https://huggingface.co/Qwen/Qwen4-35B-A3B)

**2. MiniMax M4 用 2.74T 总参打价格：每百万输入 0.8 美元，权重仍未放出**
MiniMax 12 月 3 日发布 M4：2.74T 总参、66B 激活、1M 上下文，原生多模态 MoE，API 定价每百万 token 输入 0.80 美元、输出 3.10 美元、缓存读 0.05 美元，输入价约为自家 M3.1 Flash 的 5.3 倍，输出价却只有 GPT-6.2 Sol 的三分之一左右。官方 GitHub 仍写“weights soon”，技术报告称在 Ascend 950DT 上吞吐高于部分跑在 GB300 的小模型；第三方 Vals 首日给出 61.65%，与 Qwen4-Max 的 61.66% 基本打平。它的卖点不是参数规模，而是把旗舰模型压到非英伟达加速器上跑：MSA2 稀疏注意力加 MFlashKV 把 KV 缓存卸到 SSD，官方称这是为了绕开 HBM 容量限制。
[原文](https://github.com/MiniMax-AI/MiniMax-M4)

**3. FLUX 3.1 把 1MP 生成压到 3 秒：单张 0.015 美元，Elo 升 14 位**
Black Forest Labs 12 月 3 日发布 FLUX 3.1 Image：1MP 生成约 3 秒、16MP 不到 15 秒，支持最多 10 张参考图、1 到 32 个布局框和像素级局部编辑；fast 模式每张 0.015 美元，quality 模式 0.030 美元，输入图不计费。第三方 Artificial Analysis 的 T2I 与编辑榜上各升 14 位，分别到第 7 和第 8，官方称分数高于 Nano Banana 2.1；权重可授权用于微调与自托管，但没有公开技术报告。速度之外，BFL 这次把生成与编辑放进同一模型，多参考图的一致性才是主要卖点；不过 3 秒是 1MP 的口径，4K 输出与排队时间要另算。
[原文](https://bfl.ai/blog/flux-3-1)

**4. 微软 MAI Transcribe 2.5：65 种语言、每小时 0.10 美元，1 小时音频 6 秒转完**
微软 AI 12 月 3 日发布 MAI Transcribe 2.5，覆盖 65 种语言，支持自动语种检测、语码切换、说话人分离与词级时间戳，关键词偏置上限提高到 10,000 个词；官方称在原先 60 种语言上把词错率相对降低 23%，21 语种平均错误率 7.45%，20 个语种最低，英语 3.01% 仍略输 ElevenLabs Scribe v2 的 2.75%。价格维持每小时音频 0.10 美元，1 小时录音不到 6 秒转完，已在 Microsoft Foundry、OpenRouter 与 Vercel 上线。对会议记录、客服质检这类长音频，6 秒一小时的吞吐比单点准确率更能决定它是否值得接进流水线。
[原文](https://microsoft.ai/news/mai-transcribe-2-5)

## 开源与工程

**5. OpenClaw 2026.12.2：65 个 PR 修更新与长会话，补 Gemini、MiniMax 接入**
OpenClaw 12 月 3 日发布 2026.12.2，规模为 65 个 PR、43 个直接提交、38 位贡献者，主线是更新、长对话、记忆与模型登录的可靠性：文件型密钥读取遇到临时超时会重试，长会话的导出与恢复改成有界任务，就地更新最低要求 1.4 GB 空闲空间；模型侧扩展 Gemini、MiniMax、Z.AI 与 Antigravity 的支持，Web UI 补上账号识别与移动端桌面入口。这类补丁没有新模型抢眼，但更新失败、长会话 OOM、登录态丢失，正是自托管代理最容易卡住的地方。
[原文](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2)

**6. Hermes Agent v0.23.6 把四个 IM 渠道拆成插件，一次合并 586 个 PR**
Nous Research 12 月 1 日发布 Hermes Agent v0.23.6，这个补丁把 v0.23.5 以来的约 586 个 PR 收进稳定版：2,533 个非合并提交、4,998 个文件、+165,466/−103,936 行，关闭 974 个 issue。飞书/Lark、QQ Bot、钉钉与微信从核心移出改为插件，已有实例会自动安装，飞书默认装好但保持空闲；ByteRover 与 RetainDB 两个记忆后端被移除，升级前需要迁移。把渠道移出核心的好处是升级不必跟着 IM 平台改接口，代价是插件与主程序的版本要一起对齐。
[原文](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

**7. LiteLLM 1.108.24 LTS：16 个 PR，修 Anthropic 推理档位与 Bedrock 空值 schema**
LiteLLM 12 月 3 日发布 LTS 补丁 1.108.24，共 16 个 PR，3 项新增、7 项修复、1 项变更、1 项需要动作：在 Opus 5.5、Fable 与 Mythos 部署上，如果请求带 reasoning_effort 为 none，必须设 drop_params 为 true，否则返回 400；Claude 5 的 none 现在真正关闭思考而不再计费，Bedrock Converse 也不再从工具 schema 里剥掉 null，模型可以正常回答可空字段。对把多家模型放在同一网关后的团队，这类默认值变化比新功能更容易踩坑。LTS 线只收修复、不收功能，适合已经在生产里跑网关的团队按补丁升级。
[原文](https://github.com/BerriAI/litellm/releases/tag/v1.108.24)

**8. llama.cpp v1.1.1 当天接住 Qwen4 与 1.1T Ergo，ggml 升到 1.2.0**
llama.cpp 12 月 4 日发布 v1.1.1：新增 Qwen4-35B-A3B 的聊天模板、词表与解析器，加入 Amazon Ergo 1.1T MoE 的 MXFP4 转换、Apertus v1.5 的 8B/70B 文本支持、MiniCPM5 MoE 与 clef-omni，并把 ggml 升到 v1.2.0。API 侧把决策模型的批处理接口改成 pool span 与 attention scope，llama-server 的内置 shell 工具支持后台任务与 /tools/tasks 路由；同时修了共享 SWA 单元复用、KV 缓存轮转预算、温度 0 下的 checkpoint 重放和多 Origin CORS。从模型发布到运行时接住只隔几小时，这也是今年开源模型落地速度的一个侧写。
[原文](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1)

**9. LangGraph 1.2.25 修消息落库时序，工具事件可单独流式输出**
LangGraph 12 月 1 日发布 1.2.25，重点不是新功能而是两个容易静默出错的边界：add_messages 写入与 StateGraph 输入的消息 ID 现在会在保存前生成，避免先落库再补 ID 造成重复或对不上；stream_mode 为 tools 单独使用时也能实时吐出工具事件，不再依赖额外的 updates 流。该版本还补齐了公共 StreamMode 类型里的 tools，并合并 8 项依赖的小版本更新。对做人在环代理的团队，消息 ID 与工具事件正是恢复、重放和审计三条链路的地基。
[原文](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25)

*本期由站点自动生成 · 信息以原文为准。*

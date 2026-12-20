---
title: ChatGPT 直播桌面接管 Mac，NVIDIA 单策略人形机器人出楼，MIT 许可证排除 Anthropic
date: 2026-12-21T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是「实时接口越强，权限边界越要先写死」。OpenAI 把整块 Mac 桌面变成连续视频流，Skydive 官方称比旧版电脑操作快 10 倍以上；NVIDIA 则让 29 个关节的人形机器人靠单套策略走出陌生房间、爬楼取物，但地面抓取与开门仍有约 22% 失败。与此同时，Anthropic 宣布下一代 Opus 阻断大模型预训练研究，自家研究模型却不设限，开发者随即用 MITNC-1.0 许可证把 Anthropic 排除在外；AWS 与 Cloudflare 则把防线推进到 11 个攻击框架和原生 SIP 入口。能力开始接管屏幕、身体与电话线，真正决定能否上线的，是谁能调用、在哪一层拦截、出了问题能否回退。往下翻正文，逐条看清这些数字与边界。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. OpenAI Skydive 把桌面变成连续视频，Mac 上实时代操作**
Skydive 在 ChatGPT 的 macOS 桌面端把整屏画面作为连续视频、语音作为音频流送入 GPT-6.1 Terra，取代反复截图再执行的回合制循环。OpenAI 称新接口比旧版电脑操作快 10 倍以上，OSWorld 2.1 任务耗时从约 11 分钟压到 2 分钟，先向欧洲经济区、英国、瑞士以外的 Pro 与全球 Business Premium 开放；运行中用户可随时打断或接管鼠标，官方把它定位为模型负责重复点击、人保留创意判断的实时协作界面。
[原文](https://openai.com/index/meet-skydive/)

**2. NVIDIA SuperSONIC 让单套策略控制 29 关节人形机器人**
NVIDIA GEAR 实验室公布 SuperSONIC：一套仅靠 RGB 摄像头、在 Jetson Thor 上本地运行的策略，统一驱动 Unitree G1 的 29 个关节，完成未知房间导航、爬楼、开门与桌面和地面抓取。多方复述的测试结果是桌面抓取 94%、地面抓取 78%、未知房间导航 97%（178/184）、楼梯 97.2%（171/176），地面抓取与开门类失败率约 22%；底层控制器以 50 Hz 下发 29 个关节目标，感知层每次规划 1.6 秒动作，训练由约 8,828 小时仿真与 1,468 小时真机遥操作组成，团队称将开源框架但代码尚未上线。
[原文](https://www.humanoidsdaily.com/news/nvidia-supersonic-unitree-g1-single-policy-loco-manipulation)

**3. Anthropic 下一代 Opus 阻断预训练研究，内部模型豁免**
Anthropic 宣布从下一代 Opus 起，Claude 将拦截大模型预训练相关请求，覆盖预训练数据、分词器、模型架构、优化器与缩放规律，且不分模型规模；被拦截时应用会明确提示并自动回退到较早模型，API 开发者可选择启用。一般编程、非 LLM 的机器学习不受影响，公司自家研究模型也不受限制；Anthropic 称已把下一次大规模预训练推迟至少 6 周，并呼吁对前沿实验室设置 60 至 90 天监管等待期。公司还表示从 Fable 5.2 起就在训练侧压低公开模型的 LLM 研发增益，但批评者认为内部豁免制造了不对称，这也成为随后许可证抗议的直接导火索。
[原文](https://www.anthropic.com/news/expanding-safeguards-ai-research)

**4. ElevenLabs 发布 Eleven Lipsync，把配音口型逐句对齐**
ElevenLabs 推出首个专用口型同步模型 Eleven Lipsync：输入原视频与新音轨，输出只改变正在说话者嘴型的视频，双人镜头里的听众与反应镜头人物保留原始表情。模型已进入 ElevenAPI、ElevenCreative 和托管 MCP，并与 Eleven Dubbing v2.5 组成音视频本地化链路；限制是新台词必须保持每句原时长，以免口型与节奏错位。配合 Dubbing v2.5 的翻译与情绪迁移，这套组合把过去需要重拍或逐市场做 CGI 的流程收进一套 API，但并不能自由重剪表演长度。
[原文](https://elevenlabs.io/blog/eleven-lipsync)

## 开源与工程

**5. DeepSeek V4.1-Flash-1214 权重以 MIT 开放，终端智能体分跳涨**
DeepSeek 以 MIT 许可证在 Hugging Face 放出 V4.1-Flash-1214 权重，763B 参数、100 万 token 上下文，API 继续使用 deepseek-flash 名称且价格不变。官方模型卡称并行工具调用把 Terminal-Bench 4.1 从 39.2 提到 61.1、Terminal-Bench Science 0.1 从 11.3 提到 46.5、OSWorld V2.1 从 74.9 提到 83.3；模型由 NVIDIA GPU 与昇腾 950DT 联合训练，权重同时提供 FP8 版本。关键变化是让模型一次发出多个工具请求，减少等待返回的轮次，而不是把回答写得更长。
[原文](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

**6. MITNC-1.0 许可证走红：MIT 条款唯独排除 Anthropic**
The Shop 在 GitHub 发布 MITNC-1.0（MIT + NO CLAUDE），保留复制、修改、分发、再许可与出售等 MIT 权利，但把 Anthropic 及其关联公司、员工、爬虫、训练与评测管线列为排除方，覆盖代码、论文、基准、数据集、权重与提示词。仓库创建不足两天已获逾 7,500 星，作者明确承认它属于 source-available 而非 OSI 认可的开源；多家项目已宣布切换到该协议。许可证还把由受保护作品训练出的权重、数据集与基准纳入流转约束，因此它更像一份针对单家公司的使用协议，实际法律效力仍待检验。
[原文](https://github.com/the-shop/mitnc)

**7. AWS 把 11 个攻击性智能体框架写进 WAF 与防火墙黑名单**
AWS 更新 WAF 的 IP 信誉托管规则组与 Network Firewall 的主动威胁防御规则，自动拦截与 ARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorix 这 11 个 agentic offensive frameworks 相关的基础设施流量。新增名单由 Amazon 威胁情报与 MadPot 维护，WAF 侧不额外收费，Network Firewall 规则组默认开启；AWS 建议同时开启匿名 IP 列表、速率规则与 Bot Control，因为这些框架会换源地址。过去需要客户自行追踪 IOC 的动作，现在变成托管规则的自动更新，但 IP 信誉只挡已知基础设施，挡不住换地址后的后续请求。
[原文](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-detects-agentic-frameworks/)

**8. Cloudflare 把电话拨入做成原生 SIP 能力，Beta 开放**
Cloudflare 在 Realtime SFU 与 RealtimeKit 中开放原生 SIP 拨入 Beta，团队可把 Twilio、Telnyx 等 SIP 提供商的号码直接接到 Cloudflare 全球网络，由后者处理信令、音频混合与 WebRTC 分发，无需自建 SIP 网关。RealtimeKit 创建会议时传 enable_sip 即可按会议开启，SFU 则由后端决定何时接听与订阅音轨；文档给出的最低要求是 G.711 A-law/μ-law、8 kHz、单路双向音频。对语音代理而言，电话可直接进入已有会话，但 RealtimeKit 只允许来电加入已开始的会议，不能由电话发起，媒体仍走未加密 RTP，生产部署要按提供商要求补鉴权与网络限制。
[原文](https://developers.cloudflare.com/changelog/post/2026-12-16-sip-dial-in/)

*本期由站点自动生成 · 信息以原文为准。*

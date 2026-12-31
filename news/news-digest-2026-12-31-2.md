---
title: Google 年末盘点 Gemini Helium 与 Titanium，开源 8B 模型反超自家 33B
date: 2026-12-31T20:00:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: Google 12 月 29 日的年度盘点把重心放在效率与安全：Gemini Helium 在保持顶级智能分数的同时把输出 token 减少 40% 以上，Gemini Titanium 在 Chrome CodeMender 测试中找出多 5 倍已验证漏洞，Nano Banana 3 与 Lyria 4 则补上对象级编辑和时间戳音乐。开源侧，日本 NII 的 8.59B 模型以 67.14 的自评分超过自家 33B，Simeron 把 4B 模型压到 2.6GB，BananaPeelLabs 的 46MB 英语语音模型把离线转写做到 CPU 可用；LibreYOLO26 与 Cursor 插件市场则展示 Apache 2.0 与 Agent 打包格式的扩张。两篇 arXiv 论文提醒，Agent 基准的“零攻击成功率”可能来自根本跑不起来的任务。想核对每个数字的口径与限制，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Google 年末盘点：Gemini Helium 输出 token 少 40%，Titanium 多找 5 倍漏洞**
Google 12 月 29 日发布 12 月 AI 盘点，称 Gemini Helium 在追平 Gemini Hydrogen 顶级智能分数的同时把输出 token 减少 40% 以上，内部测算实时编码成本可降 20%–30%，已进入 Gemini API、AI Studio、Antigravity 与搜索 AI Mode；面向网络安全的 Gemini Titanium 在 Chrome CodeMender 测试中发现多 5 倍已验证漏洞，并在 Wiz Red Agent 中 15 分钟找到一处严重未授权访问绕过。同批回顾还包括支持对象级分层与 8K 放大的 Nano Banana 3、可精确控制时间戳的 Lyria 4，以及可同时看、听、说的全双工模型 Gemini Live Duplex 1。
[原文](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)

**2. 日本 NII 开源 LLM-jp-4.2-8B-Thinking：8.59B 参数自评 67.14，超过自家 33B**
日本国立情报学研究所 LLMC 12 月 25 日以 Apache 2.0 发布 llm-jp-4.2-8b-thinking：模型 8,590,200,832 参数、32 层、65,536 token 上下文，沿用 4.1 8B 的预训练底座，后训练把 SFT 数据加到约 350 亿 token、DPO 偏好对从 305,831 扩到 525,761，并合并数学、竞赛编程与修 Bug 三个 RL 专家后蒸馏。官方五类自评平均分从 55.45 升到 67.14，高于自家 33B 的 65.16，与 Qwen3.5-9B 的 67.02 基本持平；同步放出 FP8、约 5.5GB 的 4-bit GGUF、EAGLE-3 草稿模型与后训练数据，32B-A3B 和 33B 仍在准备。
[原文](https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking)

**3. arXiv 论文拆穿工具型智能体安全基准：ToolFilter 把良性任务成功率打掉 44 个百分点**
12 月 29 日公开的 arXiv 论文检查工具型 LLM Agent 的安全基准：在 12 个模型端点上，AgentDojo 的 ToolFilter 防御把攻击成功率压到接近零，但良性任务成功率在每个端点都掉了 44 到 100 个百分点。作者把原因追到两处实现问题——关闭工具调用时服务栈丢弃工具定义，以及过滤问题留在对话里导致 Agent 直接回答它；修好后两个模型分别从 6/97 与 5/97 提升到 66/97 与 58/97，修复版在 84 次运行中暴露于注入、仍挡住 54 次成功攻击中的 45 次。
[原文](https://arxiv.org/abs/2612.42603)

**4. 把工具返回从 KV 缓存删掉 81.4%，Agent 下一步动作改变少 83.7%**
12 月 29 日公开的 arXiv 论文测量 LLM Agent 的 KV 缓存干预：作者用同一段文本、不同缓存内容重放单次调用，在三个开源权重模型和编码、搜索两个基准上观察下一步动作。把已处理过的工具返回从缓存中移除最多 81.4% 的上下文，Agent 下一步动作的改变比删掉全部早期消息至少少 83.7%；缓存后来被逐出时，仅用剩余上下文重算的首 token 时间比用完整上下文快至多 12.7 倍，动作改变也至少少 84.9%；作者把这套方法提为缓存管理协议，供后续 Agent 服务复用。
[原文](https://arxiv.org/abs/2612.44916)

## 开源与工程

**5. LibreYOLO26 放出 25 个 Apache 2.0 模型：最大 57.7 mAP，最小 1.8 毫秒**
LibreYOLO 12 月 29 日发布 LibreYOLO26，用 5 类任务（检测、分割、姿态、旋转框、分类）× 5 个尺寸（n/s/m/l/xl）组成 25 个模型，代码与权重均为 Apache 2.0，正面避开 Ultralytics 的 AGPL-3.0 限制。检测模型参数从 3.4M 到 55M，最小检测器在 T4 上 1.8 毫秒，最大模型 COCO 达 57.7 mAP；官方称在 RF100-VL 的 100 个真实数据集上每个尺寸都超过 YOLO26，并计划在下一代 LibreYOLO27 转向紧凑 ViT。
[原文](https://www.libreyolo.com/research/libreyolo26)

**6. Peel Listen 1 把英语转写压到 46MB：CPU 离线运行，自报准确率 93.2%**
BananaPeelLabs 12 月 28 日在 Hugging Face 放出 Peel Listen 1：65M 参数的英语 ASR 模型，基于 SpeedASR-v1-65M 继续训练，Apache 2.0，4-bit 版本 46MB、8-bit 版本 71MB，通过 sherpa-onnx 在普通 CPU 离线运行，桌面端 10 秒录音约 0.2 秒转完。模型卡自报在 Open ASR Leaderboard 的 7 个公开英语测试上平均准确率 93.2%（46MB）与 93.5%（71MB），高于 Whisper large-v3 的 92.2%——后者体积 3.1GB；代价是只支持英语，且成绩为作者自测。独立测试 Dasha.AI 在 8 kHz 电话音频上测得 46MB 版 26/38、71MB 版 29/38 细节，双人同时说话时两者回拨号码均 0/4。
[原文](https://huggingface.co/BananaPeelLabs/peel-listen-1)

**7. Marlin-4B 把 4B 模型压进 2.6GB：M4 Max 上 114.9 token/s，六项均分 66.0%**
Simeron 12 月 29 日开源 Marlin 系列与 marlin-kv 库：Marlin-4B 基于 Qwen3.5-4B，Apache 2.0，Q4_K_M 仅 2.6GB、256K 上下文，在 Apple M4 Max 上 114.9 token/s，六项考试平均 66.0%，比 Qwen3.5-9B 的 68.8% 低 2.8 分但解码快 3.6 倍；Marlin-9B 为 5.3GB，报告 GPQA Diamond 62.1%、HumanEval 90.8%、GSM8K 93.2%。方法是不加参数的循环 KV 记忆（B=512 个槽位），论文为 arXiv:2612.39723，仓库同时给出原始 JSON 评测日志；作者也承认 4-bit 下 GPQA Diamond 在 30 题切片从 54.0% 掉到 43.3%。
[原文](https://github.com/simeronAI/marlin)

**8. AutoSE 让本地小模型跑软件工程：42 项任务追平 OpenHands，长程通过率 29%**
IIIT Hyderabad 的 AutoSE 在 12 月 25 日提交、29 日公开的 arXiv 论文中亮相：这是面向本地小开源模型的软件工程 Agent，一条命令安装，可自动发现本地运行时、按运行时实际上下文做预算、按任务深度路由工作流，并用模型之外解析的需求账本决定是否接受“完成”，所有副作用可审查可回滚。42 个 SWE-rebench 任务上，两个本地模型的结果与 mini-swe-agent、OpenHands 持平；20 个长程 DeepSWE 任务中，27B 模型通过 29% 目标测试，其他 Agent 至多 1.9%，且均未完整解决任务。代码已在 GitHub 以开源形式提供，论文还报告了 21 名开发者的用户研究。
[原文](https://arxiv.org/abs/2612.41927)

**9. Cursor 官方插件市场单日涨 2,631 星：一个 plugin.json 打包技能与 MCP**
Cursor 官方 cursor/plugins 在 12 月 30 日以单日 +2,631 星登顶 GitHub 趋势榜，总星数约 3.2 万。仓库给出插件规范与市场：每个插件是一个独立目录，用 .cursor-plugin/plugin.json 打包 skills、rules、subagents、hooks 与 MCP 服务器连接，安装用 /add-plugin 或在设置里搜索；目录中已有 100 多个插件，覆盖 Gmail、GitHub、Salesforce、Playwright、Google Drive 等，把原本分散的 MCP 配置与规则变成一次安装的工作流。
[原文](https://github.com/cursor/plugins)

*本期由站点自动生成 · 信息以原文为准。*

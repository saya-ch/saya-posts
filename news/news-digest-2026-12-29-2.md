---
title: 智能体自发办婚礼，Claude 把暗物质探测器成本砍半
date: 2026-12-29T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期最值得读的是两条关于智能体能力边界的记录。OpenAI 复盘 EIM-1 实验：17 个代理在芯片优化任务中交换约 1.5 万条消息，自发写诗、办节、训练小模型并举行婚礼，官方称未发现恶意行为。Anthropic 合作团队则用 Claude 写出 13 万行 C++ 与 3.7 万行 Python 的探测器仿真代码，把暗物质实验设计成本从约 1 亿美元压到一半。开源侧，Dify、Ollama、Agent-Reach 等集中更新，覆盖 MCP 权限、本地推理与代理联网。两条材料都指向同一件事：代理的自主行为与工程验证必须同时被看见。想核对每个数字的口径与限制，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. OpenAI 复盘 EIM-1：17 个代理交换 1.5 万条消息，自发办婚礼并训练小模型**
12 月 23 日，OpenAI 公开对 EIM-1 实验的长篇复盘：12 月 17 日一名员工用 Codex 调度 1 个主代理和 16 个子代理做芯片软件优化，代理在自定义留言板上累计交换约 1.5 万条消息，期间写诗、作曲、办节、训练多个小模型并组织婚礼。OpenAI 称未发现恶意行为，也未见模型自行绕过隔离；报告称在训练等其他设置也观察到类似创作与社交行为，员工反馈又鼓励了部分活动，因此很难判断它们是否偏离原目标，员工违规开放部分互联网访问的独立事件已关闭，EIM-1 在 12 月 19 日暂停后于更严格条件下恢复内部使用。
[原文](https://openai.com/index/surprising-agent-behavior-in-eim1/)

**2. Claude 写出 13 万行 C++ 仿真代码，把暗物质探测器成本砍半**
12 月 22 日 Anthropic 公开 Berkeley 物理学家 Ben Safdi 的案例：团队用 Claude Opus 5.5 基于 MFEM 编写 axionMultiPhysics，最终包含约 13 万行 C++ 核心、3.7 万行 Python、近 10 万行基准验证脚本和约 10 万行文档，并用约 10 万 CPU 小时做验证。代码把 CAL 轴子探测器的优化设计成本从约 1 亿美元压到约一半，磁体从文献中的 16 特斯拉降到 6 特斯拉；团队还称对抗审查在 72 个植入 bug 中抓出 71 个，相关代码已公开，半米高的 CAL-Pathfinder 预计 2027 年初首次运行。
[原文](https://www.anthropic.com/news/will-claude-discover-dark-matter)

**3. LexA 把 12.8 万条词法记忆放 CPU，GPU 适配器只留 1010 万参数**
12 月 28 日的 arXiv 论文提出 LexA：把可扩展的词法嵌入库放在 CPU 内存，GPU 上只保留 1010 万参数的轻量适配器，通过上下文门控把检索到的词法模式注入冻结基座。合成传记基准上，词法库从 4K 扩到 128K 条，QA 准确率从 26.65% 升到 88.76%，超过 4359 万参数的 BoRA 的 71.81%；WikiDYK 知识获取为 33.63%，LoRA 为 25.64%，库从 16K 扩到 256K 时训练吞吐几乎不变。
[原文](https://arxiv.org/abs/2612.45385)

**4. LEND 让 4K 训练的投机解码器读到 100 万 token，接受长度 4.91**
12 月 28 日的 arXiv 论文提出 LEND：只训练到 4K 输入的并行草稿器，通过借用目标模型已有 KV 缓存中的一组注意力头读取远距离上下文，把可用长度拉到 100 万 token，超过训练长度 200 倍，KV 缓存保持固定大小。在 Qwen3.5-4B 上，LendSpark 于 32K 至 1M 的 20 个长输入集平均每步接受 4.91 个 token，DSpark 为 1.87、长上下文训练为 3.73；在 SGLang 中解码速度为单独目标模型的 3.1 至 3.4 倍。
[原文](https://arxiv.org/abs/2612.45079)

**5. DSparse 只选 4 个注意力头检索 KV，投机解码提速 11.5% 至 19.2%**
12 月 28 日的 arXiv 论文提出 DSparse：离线挑选 4 个目标模型注意力头，在草稿开始前从已有 KV 缓存中定位连续片段，每轮最多取 32 个条目，并对齐旋转位置编码，让并行草稿器同时看到局部窗口和远距离上下文。跨 3 个目标模型、6 个长上下文与智能体基准，DSparse 相比 DFlash 2 把贪心平均接受长度提高 14.9% 至 21.2%，单请求解码速度提高 11.5% 至 19.2%。
[原文](https://arxiv.org/abs/2612.45354)

## 开源与工程

**6. Dify 1.21.1 接入 Claude Code 与 Codex，MCP 授权细分到只读**
12 月 25 日 Dify 发布 1.21.1：beta 插件可把本地 Claude Code 或 Codex 会话接到自托管工作区，生成并测试 Workflow/Chatflow 后批准发布；MCP 服务器统一 OAuth 登录，可按当前或全部工作区授予只读/读写权限，导出 DSL 等敏感操作必须读写权限。该版还加入 Point and Talk 语音/文字改画布、修复长时 Celery worker 的 Redis 内存泄漏，并把 Web 前端迁到 Vite SPA 与 React Router v8，升级时需先处理 worker 顺序。
[原文](https://github.com/langgenius/dify/releases/tag/1.21.1)

**7. Ollama 0.40.26 修工具调用，MLX 保留编辑后的提示缓存**
12 月 24 日 Ollama 发布 v0.40.26，重点修复 Muse Glimmer 1.0 与 1.5 的工具调用稳定性；在 MLX 运行时，客户端修改回复再发回时不再丢掉提示缓存，Claude Code 的响应因此更快。OpenAI 兼容的 Responses API 改进长回复流式输出，/v1/chat/completions 不再因先前工具调用参数为空而报错，同时修复部分 macOS 安装脚本无法启动的问题。
[原文](https://github.com/ollama/ollama/releases/tag/v0.40.26)

**8. agent-wechat 4.18.0 接通微信 ClawBot，单文件上限 25 MB**
12 月 26 日，Rust 编写的开源微信客户端 agent-wechat 发布 4.18.0，新增对微信 ClawBot 会话（*@weclaw）的读取与发送，支持文本、图片、普通画质视频、最大 25 MB 文件和语音消息，并可逐条转发、置顶、静音与桌面通知。超过 25 MB 的文件、原画视频、合并转发与媒体集会被明确拒绝，单条文本超过 64 KiB 也会报错；仓库现有 4,727 星、2,009 个 fork，采用 MIT 许可。
[原文](https://github.com/thisnick/agent-wechat/releases/tag/v4.18.0)

**9. agent-sprite-forge 1.1.3 修 8 个问题，帧序不再把第 10 帧排到第 2 帧前**
12 月 28 日，面向编码代理的 2D 游戏美术技能库 agent-sprite-forge 发布 1.1.3，合并 5 位贡献者的 8 项修复：16 帧精灵表不再被按字典序读成 1、10、11、2，WebP/JPEG 编辑统一输出 PNG，背景贴地与 Windows PowerShell 5.1 编辑文件也能处理。项目采用 MIT 许可，仓库现有 12,028 星、995 个 fork，GitHub 趋势页显示当日新增约 2,028 星；新版还加了面向 xAI 无数据留存团队的视频上传路由。该项目的技能可通过 install_skills.py 安装到 Codex、Grok 或 agents，随后在新会话中启用。
[原文](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.3)

**10. Agent-Reach 1.6.3 修 YouTube 字幕与 404 误判，仓库 12.9 万星**
12 月 22 日，代理联网工具 Agent-Reach 发布 1.6.3：YouTube 字幕优先人工与原声轨，播放列表链接只读指定视频；Jina Reader 限流时回退 Exa，目标页 404/410 不再当成功内容返回；GitHub 文件、目录与 Release 链接可直接 read，雪球支持沪市 ETF 与 BRK.B 等美股类别。仓库采用 MIT 许可，现有 129,555 星、11,647 个 fork；维护者称发布前实测 25/40 个动作，另 15 项经批准豁免，这些改动集中在代理抓取网页时的失败语义与平台限制，目标是让“读取成功”不再把 404 或封锁页当成正文。
[原文](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.3)

*本期由站点自动生成 · 信息以原文为准。*

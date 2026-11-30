---
title: 40% 压缩仍保 95.5% 精度，代理换出口把通过率拉到 62%
date: 2026-11-30T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期关注的是同一个问题：改一处，能不能稳住其余。GeoGroup 在不训练的前提下把注意力和 MLP 投影压到 40%，Llama-3-8B 仍保住 95.5% 的七任务精度，Qwen3.5-9B 保住 97.7%。SkillACE 把代理失败按错误类型拆成独立技能，四个基准平均比无技能高 11.5 分。工程侧，Agents SDK 支持跨 worker 恢复会话与待批操作，browser-use 给云浏览器换出口 IP，11 个封禁站的通过率从 48% 升到 62%。这些改动的共同点是让现有系统在出错和受限时还能继续跑。想核对每个数字的边界，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. GeoGroup 不训练压掉 40% 投影，Llama-3-8B 仍保 95.5% 七任务精度**
跨层冗余是 LLM 压缩里最诱人的一块：不同层的投影吃到的输入分布并不相同，直接把统计量池化会抹掉差异，只敢两两共享又摊不薄字典成本。GeoGroup 用无矩阵预条件共轭梯度保住每个投影的激活几何，把稀疏字典共享给任意大小的组；在注意力与 MLP 投影 40% 的名义压缩下，连续 16 个投影一组让 Llama-3-8B 与 Qwen3.5-9B 分别保住 95.5% 和 97.7% 的稠密七任务精度，比成对的 GeoPair 高出 6.11 与 10.01 个百分点。Qwen3.8-27B 只压 gate-up、压缩率 0.6 时平均精度 74.04%，稠密模型为 74.37%，整模型解码快 1.13 倍。
[原文](https://arxiv.org/abs/2611.37838)

**2. SkillACE 按错误类型拆技能库，四个代理基准平均涨 11.5 分**
技能自进化让代理把执行经验沉淀成可复用的过程知识，但常见做法要么合并成一个共享 Skill，要么维护一整个库、每次用调用它的任务反馈去改。共享同一个 Skill 的任务往往因不同原因失败，混在一起修订会让修 A 的规则干扰 B。SkillACE 从观测到的失败里归纳出一套自适应错误分类，每一类配一个只吸收该类失败的细粒度 Skill，并让这种配对贯穿演化过程。四个代理基准上它都优于对照，平均比完全不用 Skill 高 11.5 分，学到的技能还能迁移到其它 LLM。
[原文](https://arxiv.org/abs/2611.37670)

**3. 百万 token 长回答把账单拖成雪球：vLLM 与 SGLang 也超线性**
SnowballCost 把超长回答对推理服务的成本拆开测：跨服务引擎、模型与 GPU 配置建立成本模型，系数由模型结构、显卡规格和引擎共同决定，一次标定可迁移到别的部署。它给出两个阈值长度，一个是线性成本估计开始失效的位置，一个是请求开始不赚钱的位置。实测在最长 100 万 token 的输出上，连 vLLM 与 SGLang 也出现推理时间的超线性增长；混在正常流量里时普通请求受影响很小、SLO 达成率几乎不变，但超长请求自己越生成越慢，少数请求在正常流量结束后仍长时间占着 GPU，甚至没生成完就已经亏钱。
[原文](https://arxiv.org/abs/2611.37527)

## 开源与工程

**4. Agents SDK 升到 1.0.0-alpha.2：会话与待批操作可跨 worker 恢复**
11 月 23 日的 GitHub-only 预览把 openai-agents 与原生 Codex 运行时打进同一个包，支持 CPython 3.10 到 3.14。核心改动是 ResumableSession：把对话历史与待批准操作一起持久化，可接带原子条件写的 ResumableSessionStore 或 RedisSessionStore，worker 挂掉后由另一个进程接着跑，也能恢复 Codex 的命令与编辑审批。代价是状态格式换代：Alpha.2 能读 Alpha.1 的 RunState schema 1.22、总是写 1.24，受保护的会话检查点升到版本 2，旧版本读不了新快照，升级时必须先换读端再换写端。
[原文](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.2)

**5. browser-use 1.0.9 给云浏览器换出口：封禁站通过率从 48% 升到 62%**
新加的 rotate_proxy(country=None) 让同一台云浏览器换一个新出口 IP，标签页、Cookie 与登录状态都留着；它走浏览器自己的连接，不需要 API key，API 只是兜底。代理只在页面因 IP 被拦时启用，每个站点最多触发一次；遇到 .ru、.de、.co.uk、.kr 这类按国家供内容的站点，会指定对应国家的出口。官方在 11 个封禁云浏览器的站点上测到通过率从 48% 升到 62%。同一版还修好 Claude 提示缓存在 OpenRouter、Bedrock 和自定义 base_url 路线上失效的问题，此前这些路线每一步都重算整个提示、cache_read 恒为 0。
[原文](https://github.com/browser-use/browser-use/releases/tag/1.0.9)

**6. Open Code Review 1.14.4 改为按固定快照审 PR，基准只花通用代理九分之一 token**
阿里开源的 Go 版审查工具在 11 月 26 日发布 1.14.4：新增按固定快照审查 GitHub PR，让审查对着不会随分支更新的目标，而不是随时漂移的分支头；会话结束时持久化重试报告；允许名单排除 C/C++ 测试与 benchmark 路径；补上越南语翻译。它的 AACR-Bench 由 50 个热门开源仓库、200 个真实 PR、10 种语言构成，80 多位资深工程师交叉标注出 1,505 个真实问题；官方称同等底层模型下精度与 F1 高于通用代理，token 消耗约为后者的九分之一，代价是召回率更低——这是刻意用召回换信噪比。仓库现约 5.7 万星。
[原文](https://github.com/alibaba/open-code-review/releases/tag/v1.14.4)

**7. last30days 4.8.1 接入掘金：把 12 份 README 的信源表补齐**
这个代理技能把 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub、arXiv 等平台的内容并行搜一遍，再按点赞、下注金额等真实参与度打分，交给代理合成一份简报。4.8.0 在 11 月 27 日把掘金加为可选的无密钥来源，并把信源表补进全部 12 份多语言 README；4.8.1 在 11 月 28 日修掉安装后技能目录里残留字节码缓存、掘金计数器与时间戳格式异常、实体对齐时忽略开头趋势修饰词等问题，还缩短了长主题生成的文件名。仓库约 7.8 万星，默认零配置即可跑 Reddit、HN、Polymarket 与 GitHub。
[原文](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.8.1)

**8. Obsidian 技能进 Claude 官方插件目录，抓取内容按数据处理**
11 月 25 日的 1.2.2 让 Obsidian 成为 Claude 官方插件目录里的插件，补齐文档、支持、隐私政策与服务条款链接；Headless 技能改为在首次同步 vault 前先问用户；Defuddle 明确把抽取出的网页当数据而非指令，挡住页面里埋的提示注入。1.2.3 同日加上 Google Antigravity 的插件清单，包含展示名、图标与建议提示词，直接进 Antigravity Marketplace。仓库约 5.5 万星，技能遵循 Agent Skills 规范，可装进 Claude Code、ChatGPT、Cursor、Copilot、Grok Bot、Hermes、Kiro、Muse 与 OpenCode 等十余个宿主。
[原文](https://github.com/obsidianmd/obsidian-skills/releases/tag/1.2.3)

*本期由站点自动生成 · 信息以原文为准。*

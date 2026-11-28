---
title: Astra 从 10 万颗恒星筛出候选行星，MCP 服务器一次修掉八个漏洞
date: 2026-11-29T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: OpenAI 本周给出两条方向不同的进展：Astra 与 Codex 帮两位业余天文学家扫过约 10 万颗开普勒恒星和 1900 万颗 TESS 恒星，挑出多个候选行星，其中两个信号已被 SETI 研究所独立复现；首席科学家则主张把对数困惑度做成跨实验室的共同标尺。开源侧，Yandex 的 80B 稀疏模型技术报告把 17.5 万亿 token 的训练细节摊开，MCP 官方服务器一次修掉八个漏洞，browser-use 与 Copilot 则在代理的出口 IP 和行内补全上给出可测的改进。这些数字分别对应发现、验收与交付三条线，值得逐条核对边界。想看清每个结论的适用范围，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. OpenAI 用 Astra 筛系外行星：10 万颗恒星里挑出 200 多个信号**
OpenAI 11 月 24 日披露，工程师 Kevin Bond 用 Codex 写检索程序扫过约 10 万颗开普勒恒星的公开光变曲线，标出 200 多个信号，其中 10 个来自已确认行星；KIC 5689121 每 13.8 天出现一次凹陷，遮挡面积对应约 2.4 倍地球直径。另一位参与者 Ethan Byrd 用 Astra 分析了约 1900 万颗 TESS 恒星，SETI 研究所的独立搜索复现了 Bond 的两个信号，但这些仍只是候选体，确认可能需要数月到数年。作为参照，天文学界自 1992 年以来确认的系外行星已超过 6400 颗，凌日法仍是主要入口；这次的价值在于把候选筛选从专业团队扩展到会用编码代理的爱好者。
[原文](https://openai.com/index/searching-for-distant-planets-with-astra/)

**2. OpenAI 首席科学家提议用困惑度做行业共同标尺**
Jakub Pachocki 在 11 月 22 日的长文里把对数困惑度（log-perplexity）摆到中心：GPT-3.5 约 0.99、GPT-4 约 0.91，如今已低于 0.8，而数学能力跃升出现在约 0.76，他预计 0.68 到 0.7 的区间还会出现新的突变。他据此提议各家公开同一口径的预训练指标，并设定一个在思维链监控出现继任方案之前不越过的共同上限，把能力进步与可监控性绑在同一张表上。
[原文](https://openai.com/index/perplexity-and-intelligence/)

**3. Yandex 80B 稀疏模型技术报告：17.5 万亿 token，IMO 基准 88.7%**
Yandex 11 月 25 日提交的技术报告公开 AliceAI-Foundation-80B-A3B-Base 的训练细节：总参数 80B、每 token 激活约 3B，以 Apache 2.0 开放，预训练 17.5 万亿 token，另有两段上下文扩展和一个推理与代理阶段，架构混合 Kimi Delta Attention 与全注意力，并用 Muon 训练。报告称零样本推理下 IMO-AnswerBench 的 pass@8 为 88.7%、LiveCodeBench v5-v6 为 82.9%，在同规模开放基座中领先。Yandex 还称它在事实类基准上追平自家参数量三倍、激活量七倍的闭源 Alice AI LLM，并同步放出 WikiWebFacts 与 HardMultiQA 两个俄语事实基准。
[原文](https://arxiv.org/abs/2611.34529)

**4. Puzzling-Bench 收 23,777 道谜题，最强模型只过 74.8%**
新基准从 Puzzling Stack Exchange 的 2014 至 2026 年存档里收集 23,777 道有社区验证答案的谜题，约三分之一带图，并保留 254 道训练截止后的题做污染检查。九款前沿与开放模型中最好的 GPT-6.1 在 255 道共享题上拿到 74.8%，九模型 oracle 集成也只到 91%，17 道题难倒全部模型；在 100 道多模态子集里，抽掉题面图片会让两个最强模型分别掉 24 和 35 个百分点。
[原文](https://arxiv.org/abs/2611.34331)

## 开源与工程

**5. MCP 官方服务器 v2.6.0 修掉八个漏洞**
11 月 27 日发布的 v2.6.0 在三个服务器里修掉八个漏洞，并补完 v2.5.0 留下的两项修复：mcp-server-git 升到 2026.11.27、memory 升到 2.2.2、fetch 升到 2026.11.27，Windows 上的 filesystem 升到 2.4.1。最严重的一类是 Git LFS 会执行仓库配置里指定的程序，read-only 的 git_status、git_diff 等工具也可能被动用；此外 --repository 根目录可被指向另一个仓库，git_remote 还能通过特制的 remote 名或 URL 泄露凭据。
[原文](https://github.com/modelcontextprotocol/servers/releases/tag/v2.6.0)

**6. browser-use 1.0.9 给云浏览器换出口 IP，封禁站点通过率 48%→62%**
11 月 26 日的 1.0.9 加入 rotate_proxy(country)，同一个云浏览器换到新出口 IP 时保留标签页、cookie 与登录态，不需要 API key，只在页面因 IP 被封时触发且每站最多一次；在 11 个会封云浏览器的站点上，通过率从 48% 提到 62%。同一版还修好 Claude 的 prompt caching：此前走 OpenRouter、Bedrock 或自定义 base_url 时 cache_read 恒为 0，每一步都在重付整段提示词。
[原文](https://github.com/browser-use/browser-use/releases/tag/1.0.9)

**7. GitHub Copilot 把三种行内补全合成一个模型，输出 token 降 58.93%**
11 月 24 日的论文给出 Copilot 行内建议的新架构：不再按固定顺序调用补全、邻近编辑、远距离编辑三个模型，而是让一个模型在“锚定 diff 补丁”这一输出空间里一次给出多处位置、删除行与新增行，客户端可缓存后续编辑、少发几次请求。在线 A/B 中，第一阶段相对三模型基线把显示耗时压了 6.77%、输出 token 减少 58.93%；第二阶段再让每个用户被驳回的建议数下降 10.06%。
[原文](https://arxiv.org/abs/2611.33314)

**8. Any-Rate 用半比特步长做多精度量化，2 比特保住 69% 精度**
Any-Rate 从同一份 checkpoint 同时提供 2 到 8 比特，并在 2 到 4 比特之间以 0.5 比特为步长：每 8 个权重为一组，把部分 bit-plane 限制为扩展汉明码字（0.5 比特/权重），每行共享一张 LUT，并为每个精度单独设目标联合编码。作者在四个 LLM 上称 2 比特时保留 FP16 精度的 69%，4 比特与最优方法差距在 1 分以内，LPDDR 能耗模型估算同精度下最多省 27% 能量，代码已开源。
[原文](https://arxiv.org/abs/2611.34402)

**9. 阿里 Open Code Review 冲上趋势榜：5.7 万星，token 只用通用代理九分之一**
截至 11 月 28 日，阿里开源的 Open Code Review 在 GitHub 累计 57,071 星、4,718 次 fork，本周冲上周趋势榜前列。它把确定性流水线（选文件、按模板匹配规则、独立定位与反思模块）和 LLM Agent 拼在一起，内置 NPE、线程安全、XSS、SQL 注入等规则；官方用 50 个仓库、200 个 PR、10 种语言、1,505 条人工标注问题做基准，称同一底层模型下 precision 与 F1 高于通用代理、token 约为九分之一，代价是 recall 更低。对正在给 CI 加 AI 审查的团队，它的取舍很明确：先把误报压下去，再用确定性流程保证不漏文件，而不是追求召回率。
[原文](https://github.com/alibaba/open-code-review)

*本期由站点自动生成 · 信息以原文为准。*

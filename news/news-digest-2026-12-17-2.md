---
title: Gemini 决策模型零输出延迟 120 毫秒起，Claude Code 收紧 xargs 权限
date: 2026-12-17T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期的主线是“把判断做成可审计的接口”。Google 12 月 15 日的 Gemini Decision 2 不生成文本，直接在一次前向里给最多 1,000 个问题返回校准概率，官方称在 Artificial Analysis Decision Index 得 79 分、端到端延迟 120–170 毫秒；次日发布的 Gemini Titanium 把网络安全能力收进 Fairwind Beacon，只开放给通过额外审查的防御者，SEC-bench Pro 报 92.2%。工程侧同周集中收紧默认值：Claude Code 2.1.347 改写 xargs、TLS 与配置目录行为，OpenAI Agents SDK alpha.7 要求每次命令重试重新审批，LangChain 1.7.0 把 PII 脱敏挪到流式输出之前。再加上 NVIDIA 的表格模型 TLP、官方 Codex 插件示例 openai/plugins 与自托管安全运营中心 AiSOC，几条信息都指向同一个问题：能力越强，权限、审计与数据边界越要先写进产品。想看清每个数字与升级影响，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Gemini Decision 2 不再逐字输出：一次回答 1,000 个问题，延迟 120–170 毫秒**
Google DeepMind 12 月 15 日发布 Gemini Decision 2，输入文本、图像、音频、视频或 PDF 后，可在一次前向中回答最多 1,000 个是非题、选择题或量表题，直接返回校准概率与置信度，不生成任何输出 token。官方称其在 Artificial Analysis Decision Index 得 79 分、比初代高 13 分并并列第一，端到端延迟降至 120–170 毫秒，上下文 256K，价格维持每百万输入 token 0.10 美元、输出免费；即日起在 Google AI Studio 的 Gemini Decisions API 开放，并在 Gemini for business 公测。自 11 月上线该 API 以来，已累计完成超过 300 亿次决策评分。
[原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)

**2. Gemini Titanium 只给受审查的防御者：SEC-bench Pro 92.2%，Chrome 挖出 140 个未知漏洞**
Google DeepMind 12 月 16 日发布前沿网络安全模型 Gemini Titanium，不面向普通用户，只通过 Fairwind Beacon 层级开放给经过额外审查的关键基础设施运营方、盟国政府与授权红队及安全研究机构。它覆盖漏洞发现、利用验证、渗透测试、补丁、恶意软件逆向、安全运营与 AI 红队七类任务：官方报告 SEC-bench Pro pass@1 为 92.2%、ExploitBench PLUS 为 63.5%、SRE-Bench 为 99.2%，WebExploitBench v1.2 比 Gemini 4 Neon 高 14.6 个百分点；Chrome 用 CodeMender 在其上找到 5 倍于同类模型的已验证漏洞，其中 140 个此前未知，补丁质量在超过 97% 的案例中更好。定价为每百万输入 6 美元、输出 30 美元；五组外部研究者用 48 小时报告了 100 多个零日漏洞，均进入负责任披露。
[原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

**3. NVIDIA Kumo-Labs TLP 把 71,000 行表格压进 262K 上下文，少样本 AUROC 最高涨 22%**
NVIDIA 12 月 15 日发布开放研究模型 Kumo-Labs Tabular Language Prediction（TLP），把 Kumo Tabular 表格基础模型接到 Nemotron 3 Nano 上，中间用一个小型 projector 把查询行压成固定数量的 token，因此表格再大也不占 LLM 上下文：71,000 行写成文本要超过 2,100 万 token，约为 262K 窗口的 80 倍。模型只用超过 100 万条合成样本训练，权重放在 Hugging Face，代码放在 GitHub 的 structured-data-models 仓库，采用允许商用的 OpenMDW-1.1 许可。官方在 TabArena、BeyondArena 与 STRABLE 的 31 个数据集上报告：低样本下 AUROC 比表格基础模型最高高 22%、比单用 LLM 高 12%，用 2 行上下文即可达到基础模型需要 64–256 行的效果；代价是只支持最多 10 类的分类，且需要表与列的文本描述。
[原文](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)

## 开源与工程

**4. Claude Code 2.1.347 把 xargs、TLS 与 CLAUDE_CONFIG_DIR 列为破坏性变更**
Anthropic 12 月 14 日发布 Claude Code 2.1.347，五处标为破坏性：Bash(rm *) 这类允许规则不再覆盖经 xargs 调用的命令，会改为询问或在 claude -p 中直接拒绝；Agent SDK 与 GitHub Actions 里带 $ 或括号的只读 Bash 命令需要单独授权；TLS 会拒绝未标记为 CA 或用途受限的根与中间证书；设置 CLAUDE_CONFIG_DIR 后不再加载 ~/.claude 指令；自托管 runner 在 nested-model-access 下会拒绝旧版本嵌套会话。更新同时加入 rm 防误删检查，拒绝删除主目录、整块磁盘或顶层系统目录，脚本内也生效；另新增 /eval-builder 测试 /code-review 规则，以及自动模式拦下操作后的单次或永久放行提示。升级前最好先核对这几项默认行为。
[原文](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

**5. OpenAI Agents SDK alpha.7：命令重试要重新审批，MCP 结果先过 schema 与大小检查**
OpenAI 12 月 14 日发布 Python Agents SDK v1.0.0-alpha.7。Code Mode 现在支持 stored Responses，可以用 previous_response_id 或 provider conversation 续聊；新增 direct_only 函数工具，函数不会出现在代码单元的工具表里，并可在工具参数到达时显示进度，但官方提醒参数片段可能不完整或含敏感信息，不能拿来执行或审批调用。更关键的是审批模型改成“一次尝试一次审批”：重试即便复用 command ID 与命令文本，也会拿到新的 approval_id，应用不能再按命令文本缓存放行；MCP 适配器会在结果进入 transform 之前检查声明的输出 schema 与响应大小，超限或校验失败会报错，而失败结果可能已经产生副作用，不能盲目重试。
[原文](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7)

**6. LangChain 1.7.0 把 PII 脱敏提前到流式输出之前，代价是模型不再逐 token 流**
LangChain 12 月 15 日发布 1.7.0，修复 PIIMiddleware 的执行顺序：此前 apply_to_output=True 或 apply_to_tool_results=True 只在 after_model 与 before_model 里脱敏，此时模型或工具节点已经把原始消息写进图，导致 messages、updates、values、checkpoints、tools 五种 stream 模式都可能拿到未脱敏的个人信息。1.7.0 改为在 wrap_model_call 与 wrap_tool_call 中先脱敏再写出，checkpointer 也不再落原文。代价写在发布说明里：开启 apply_to_output 后模型不再流式吐 token，回复作为整条消息到达；开启 apply_to_tool_results 后 tools 流模式不再实时显示工具结果；另外 v3 事件流钩子被标为弃用，升级前要检查依赖这些事件的客户端。
[原文](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0)

**7. openai/plugins 冲上趋势榜：Codex 插件长什么样，官方给了一套可抄的目录**
OpenAI 的 openai/plugins 仓库 12 月 16 日排到 GitHub 趋势榜第 2，当天新增约 621 星、总量 9,725 星，到 17 日已超过 1.07 万星、1,303 个 fork。它收集了一批 Codex 插件示例：每个插件放在 plugins/<name>/ 下，必须有 .codex-plugin/plugin.json 清单，可选附带 skills/、.app.json、.mcp.json、插件级 agents/、commands/、hooks.json 与 assets/；默认市场清单放在 .agents/plugins/marketplace.json。示例覆盖 Figma 的 Code to Canvas、Notion 的规划与研究、iOS 与 macOS 及 Web 应用构建、Expo、Netlify、Remotion 与 Google Slides。对想把团队技能、MCP 服务器和命令打包进编码代理的团队，这比从零猜目录结构省事。
[原文](https://github.com/openai/plugins)

**8. AiSOC 自托管安全运营中心：7,409 条规则的库只执行 3,368 条，每次代理判断可回放**
beenuar/AiSOC 在 12 月 15 至 16 日 GitHub 趋势榜上升，当前约 9,059 星、1,006 个 fork，采用 AGPL-3.0，最新版本 v24.4.0 于 12 月 8 日发布。它把安全遥测归一化后跑 7,409 条规则库中的 3,368 条可执行规则，把命中的告警聚成事件，再交给 AI 代理调查；每个提示词、工具调用和结论都写入可回放的决策账本，任何处置动作都要人工批准后才发给安全设备。部署走 Docker Compose，make up 会生成本地密钥并拉起一个本地模型，不接 API key 也能跑；它同时提供 MCP server，可接入 Claude、Cursor 与 Continue。限制也很实在：需要 8GB 内存、20GB 磁盘，代理结论仍需人工复核，AGPL 对把它做成对外服务有约束。
[原文](https://github.com/beenuar/AiSOC)

*本期由站点自动生成 · 信息以原文为准。*

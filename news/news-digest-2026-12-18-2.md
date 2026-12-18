---
title: Mistral 开源 422B NemoChonk，Anthropic 1 亿美元押注生物猜想
date: 2026-12-18T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 验证与权限成了这一期的主轴，开放权重与科研线索也不例外。Mistral 12 月 17 日开放 95B 与 422B 两档权重预览，Flash 在 AA 智能指数拿到 40.4，Nano 可单卡 H100 运行，两者仍是预览；Anthropic 同日公开数百条 Claude 生成的生物猜想，并承诺最多 1 亿美元资助外部湿实验。LlamaIndex 的 OCRia-1.7 把 Agentic 档推过 ParseBench-2 的 90 分，Hugging Face 则用 4,119 条协作轨迹证明 4 个智能体可追平 16 个。工程侧，Google 的 Gemini skills、Arm 的硬件标准、NVIDIA 的 Auto-Ontology 与 Panzura 的只读 MCP 都在补接口、权限与审计边界。哪些数字真正可复现、哪些边界仍待审计，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Mistral 5 开放权重预览：95B 与 422B 两档，Nano 单卡 H100 可跑**
Mistral 12 月 17 日发布 NemoChonk 家族的两款模型 Mistral 5 Nano 与 Mistral 5 Flash，二者均为开放权重的 MoE 预览版，Nano 总参数 95.2B、每 token 激活 6.7B，Flash 为 422.1B/24.1B，均支持 1M token 上下文与图像输入。官方称 Flash 在 Artificial Analysis 智能指数得 40.4，Nano 可在单张 NVIDIA Hopper GPU 上运行，Flash 则需 8 张 H100、4 张 H200 或 2 张 B200/B300；模型由 Mistral 与 NVIDIA 在 Nemotron Coalition 下联合预训练，官方表示后续还会继续改进；对团队而言，Nano 适合高并发、成本敏感的调用，Flash 则面向更复杂的编码与代理任务。
[原文](https://mistral.ai/news/mistral-5/)

**2. Anthropic 开放数百条 Claude 生物猜想，单项目 12 万美元加 10 万美元额度**
Anthropic 12 月 17 日上线 Claude Conjectures：分子生物团队与 Claude agents 用两个月从公开基因组数据中筛出数万条候选，再整理成数百条可检索、带证据链的猜想，并配套最高 1 亿美元基金。每个入选项目提供 12 万美元现金与 10 万美元 Claude 使用额度，Anthropic 自己的实验室已对 4 条给出初步湿实验支持，但目录中的猜想均尚未被实验确认，官方也明确把它们与“假说”区分开；Anthropic 把候选、证据和后续实验路径一并公开，试图把“AI 出题、实验室验证”做成可申请的协作流程。
[原文](https://www.anthropic.com/conjectures)

**3. LlamaIndex OCRia-1.7 发布：4B/2B 两档，Agentic 首过 ParseBench-2 90 分**
LlamaIndex 12 月 17 日发布 OCRia-1.7 文档解析模型，Agentic 档使用 4B 版本、每页 10 credits，Cost Effective 档使用 2B 版本、每页 3 credits，均支持输出 Markdown/HTML。官方称 Agentic 在 ParseBench-2 从 87.49 升到 90.09，Cost Effective 从 86.02 升到 88.22，图表分分别提高 6.3 和 7.3 分；Agentic 还会把疑似合并的表格列送回模型二次读取，以修复复杂财务表，手写批注与边界框定位也有改进；两档的差异主要在复杂表格与图表重建，高价值文档可用 Agentic 二次校验，批量处理则用低价的 2B 档。
[原文](https://www.llamaindex.ai/blog/introducing-ocria-1-7)

**4. Hugging Face 开源 SmolSwarm：4 个 9B 智能体追平 16 个，少用 4.8 倍输出 token**
Hugging Face 12 月 17 日公开 SmolSwarm 训练配方：以 Qwen3.5-9B 为基础，从 4,703 道竞赛数学题中筛出 4,119 条成功协作轨迹，共 102.4M token，在单张 NVIDIA B300 上训练约 13 小时得到 SmolSwarm-9B。四个后训练智能体在 AoPS Bench 得 76.0%，接近十六个基座智能体的 74.6%，但平均输出 token 为 75,600 对约 360,000；模型、数据集、训练评估代码与 Pi Swarm 终端扩展均已开放，结果目前只覆盖可验证数学任务；作者强调，训练只用了四人团队的轨迹，但优势扩展到十六人，下一步要看代码、搜索等非数学任务能否复现。
[原文](https://huggingface.co/blog/smolswarm)

## 开源与工程

**5. Google 把 Gemini 开发知识做成 6 个 agent skills，仓库升至约 5,800 星**
Google 的 google-gemini/gemini-skills 在 12 月 17 日合并 gemini-embeddings-rag 技能，使官方技能增至 6 个，覆盖 API、CLI、Live、Omni Flash、Genie 4 与 RAG，采用 Apache 2.0 许可，仓库当日约 5,780 星。它把最新的 SDK 调用、模型名与检索管线写成可加载的 Markdown 技能，可直接装进 Claude Code、Codex、Cursor 等编码代理；Google 在 117 条提示的旧评测中报告，加载技能后正确 API 代码率从 6.8%/28% 提升到 87%/96%，但该测试主要衡量专用文档对旧 SDK 知识的补足；相较直接提示模型，技能把版本化的开发者文档变成可安装上下文，适合快速变化的 API 与多代理工作流。
[原文](https://github.com/google-gemini/gemini-skills)

**6. Arm 与 Anthropic 把 Model Hardware Standard 扩到机器人与工业设备**
Arm 12 月 16 日宣布与 Anthropic、HHMI Janelia 一起把 Model Hardware Standard 从科研仪器扩展到机器人、工业自动化和低功耗传感器，并贡献 Device Connect 以实现设备能力描述、网络发现与协调。该标准模型无关，设备所有者决定哪些 agent 可以连接、能请求哪些动作，安全限制由设备自身执行；它目前仍是研究预览，计划开源，AWS、Infineon、NXP、Oracle 与 Universal Robots 已在接入或测试；这补齐了 MCP 之后物理设备的接口层，代理不直接获得设备控制权，而是先向所有者声明的权限与设备级限值低头。
[原文](https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard)

**7. NVIDIA 开源 Auto-Ontology：从数据库元数据生成业务本体，再交给 MCP 与 SQL 代理**
NVIDIA 12 月 17 日发布 Auto-Ontology，作为 Agent Knowledge Foundation 的一部分，开放工具可从数据库元数据生成业务本体、供专家审核，并通过 MCP、CLI 与 REST 暴露给分析代理，还能用 Apache Ossie 在系统间交换定义。官方示例在 Wide World Importers 中返回 588.80 美元收入并附 SQL 与执行步骤；与 Claude Opus 5.5 搭配时，它报告 BIRD-Interact 成功率 24.9%、BEAVER 执行准确率 14.1%；NVIDIA 同时提醒，代理仍可能选错上下文或写出错误 SQL，团队应先用评估工具箱核对自家问题；对 analytics 团队来说，重点不是再做一个向量库，而是让“收入”“客户数”等指标在 SQL 生成前已有唯一、可审计的定义。
[原文](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)

**8. Panzura 推出只读 Nexus MCP Server，每次查询都重查当前权限**
Panzura 12 月 17 日发布 Nexus MCP Server，让任意 MCP 兼容代理以登录用户身份只读搜索 CloudFS 文件，并在每次查询时按 Microsoft Entra ID 映射的 ACL 重新校验权限，撤销访问会在下一次查询立即生效。服务器只返回带引用的源文档，不能创建、移动、重命名或分享文件，也无需迁移数据或重建索引；同日 Nexus Retrieval Engine 在 Microsoft Teams 与 Microsoft 365 Copilot 正式可用，二者都面向使用 CloudFS 的 Nexus 客户；它针对的是 MCP 常见的老问题，索引里的权限可能落后于真实 ACL，撤销访问后代理仍能读到旧文件。
[原文](https://panzura.com/newsroom/panzura-nexus-mcp-server)

*本期由站点自动生成 · 信息以原文为准。*

---
title: Apodex 200B 科学模型上线，Arcee 开源 426B 循环 MoE
date: 2027-01-02T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 新年第一天的两条模型发布把重点放在“更小的激活量”和“更长的训练”上：Apodex Flash 1.0 以 200B 总参数、约 7B 激活切入科学发现，AA 指数 31 分，API 输入价每百万 token 0.15 美元；Arcee 则开源 426B 的 Neo-Flash-Base 与 206B 的 Neo-Lite-Base，前者用约 19 天、2,016 张 GB300 训完 18T token，上下文到 512K。研究侧，SAVOR 把长程上下文的“留什么”做成在线保留策略，在三个记忆基准上把随机到 oracle 的差距补上 37.8% 到 59.4%；另一篇论文则量化了工具调用前的“第二眼”该看什么。开源工程侧，OpenCode 2.7、MinerU 4.5.8、Hermes 1.1.2 与显卡解锁工具集中在权限、文档解析和本地算力。想核对每个数字的口径与限制，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Apodex Flash 1.0 上线：200B MoE、约 7B 激活，主打科学发现**
Apodex 1 月 1 日开放 API，模型在生命科学、物理、地球科学和数学的百万级可执行研究环境中训练，AA 指数 31 分（强化学习前），Terminal-Bench 4.1 为 43%，比 DeepSeek V4.1 Flash（1017 Max）高 10.68 个百分点；输入每百万 token 0.15 美元、输出 0.60 美元，官方称与 DeepSeek V4.1 Flash 在 12 月 29 日的非高峰价持平。技术报告与完整评测将在 1 月发布，当前分数仍属预强化学习基线，适合先做有已知答案的受限试用。
[原文](https://www.apodex.com/flash)

**2. Arcee 开源 426B 与 206B 双基座：循环 24 层、512K 上下文**
Arcee 1 月 1 日放出 Neo-Flash-Base（426B，单次前向激活 7.04B，循环后 13.19B）和 Neo-Lite-Base（206B，激活 4.07B，训练 65T token），均以 OpenMDW-1.1 许可上传 Hugging Face。前者用 2,016 张 GB300 在约 19 天内训完 18T token，把 48 层循环成 96 层有效深度，上下文从 64K 中训到 512K，代码占预训练 token 约 40%；Neo-Lite 的 65T token 被 Arcee 称为公开报道中最大的开源权重训练预算。两者都只是基座，尚未做指令微调。
[原文](https://huggingface.co/arcee-ai/Neo-Flash-Base)

**3. SAVOR 把长程上下文压缩变成在线取舍，CPU 上 8–12 毫秒决策**
12 月 30 日提交的论文把“压缩时留什么”建模为固定预算下的在线保留问题：每来一条记忆，要么拒绝，要么驱逐一条旧记忆。方法在 LoCoMo、PersonaMem-v2、PerLTQA 三个基准上分别补上随机到 oracle 差距的 37.8%、39.3% 和 59.4%，比最强固定启发式高 19.3、1.6 和 23.2 个百分点；推理保持因果，CPU 单次决策 8–12 毫秒。对长跑 Agent 来说，这比单纯扩大窗口更接近可部署的答案。
[原文](https://arxiv.org/abs/2612.48925)

**4. 工具调用前的“第二眼”该看什么：补对调用比多看一眼更值钱**
同日的论文在 5 个开放权重模型、BFCL 与 τ-bench 上随机化检查时机和信息。BFCL 上，在即将出错的调用处增加一次“不提供新信息”的检查，任务成功率只升 3 个百分点；把错误调用替换成正确调用则升 39 个百分点。作者据此构造的检查把 Qwen3-8B 的 BFCL 成功率从 18.1% 拉到 39.3%，并在 ToolSandbox 与三个 τ² 域中的两个上提升官方分数。结论很直接：工具应把拒绝原因说清楚，检查应看“位置”和“信息”而不是只看次数。
[原文](https://arxiv.org/abs/2612.48948)

## 开源与工程

**5. OpenCode 2.7.0 把网页抓取搬进 Code Mode，权限模型随之改写**
12 月 29 日发布的 v2.7.0 用 Code Mode 里的 fetch() 取代独立 webfetch 工具，并新增 opencode_api 权限，允许脚本调用白名单内的 OpenCode API 路由；内置 explore 默认放开 execute，自定义 Agent 若拒绝 execute 将无法直接抓网页。子代理会等后台任务结束后再汇报，persistent: true 可让开发服务器继续存活，压缩检查点也会保留活跃子代理；Code Mode 的 shell 默认超时 10 分钟。官方在升级说明中列出多项破坏性改动，权限收窄会影响自定义 Agent；升级前最该检查的是配置里残留的 experimental 开关，它们现在会被忽略。
[原文](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)

**6. MinerU 4.5.8 补上横放表格与页码误读，核心 wheel 缩到 1.1 MB**
12 月 30 日的 4.5.8 针对混合方向扫描件：横放表格转正后回原图核对页码，减少把 089 读成 680；PDF 表格则用表格线、行底色和文字位置找回漏检行。此前 4.5.7 已支持把 WPS、Apple iWork 单文件和 8 MiB 内的 LaTeX 源码直接转成 Markdown/JSON，无需先转 PDF；核心 wheel 从 3.8 MB 降到 1.1 MB，WebUI 拆成可选包；4.5.7 还补了 Word 批注、Keynote 备注与离线预览。对做 RAG 入库的团队，这类版式修复比多接一个模型更能减少下游脏数据。
[原文](https://github.com/opendatalab/MinerU/releases)

**7. Hermes Agent 1.1.2 合入 343 个 PR，开始试探“把任务排成定时”**
Nous Research 12 月 27 日发布的 v1.1.2 是一次“补丁”，却合入 343 个 PR、1,128 个非合并提交，改动 2,583 个文件（+144,361/−38,416 行），关闭 169 个 issue，并同步到桌面端、CLI、Docker 与 Hermes Cloud。新功能会在任务适合重复时弹一张卡片，询问是否按计划重跑；不确认就不保存，每个会话最多一次，仅部分共享使用指标的新安装参与试验。已知问题是浏览器版跨机聊天窗口会回连到提供服务的 Hermes，官方称下个版本修复。
[原文](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)

**8. nv-uefi-unlocker 单日涨 1,777 星：在 UEFI 里解锁 RTX 张量算力**
1 月 1 日 GitHub Trending 上，physicsdolphin 的 Rust 项目 nv-uefi-unlocker 单日新增约 1,777 stars，总数约 8,000、561 forks，GPL-2.0。它在操作系统加载前从 U 盘运行，绕过 GeForce RTX 20/30/40 与 GTX 16 的 Tensor 路径限速，部分微基准可到 2.6 倍，且不刷 VBIOS、断电后恢复；它不依赖驱动补丁，但实际收益受显存带宽约束，必须逐卡核对兼容矩阵，部分型号只支持特定回收模式，拓扑改动与 S3 休眠不兼容；想长期稳定跑本地推理的机器，先读 FAQ 再动手。
[原文](https://github.com/physicsdolphin/nv-uefi-unlocker)

**9. DeerFlow 以约 8.8 万 stars 留在趋势榜，长任务 Harness 仍是开源焦点**
字节跳动的 DeerFlow 在 1 月 1 日 GitHub Trending 上仍居前列，仓库约 8.8 万 stars，MIT 许可。它在 2026 年 2 月发布 v2 时曾登上 GitHub Trending 第一，随后转向长时 SuperAgent harness：用 Docker 沙箱隔离执行环境，持久记忆与可扩展 Markdown skills 负责跨会话状态，子代理与消息网关把分钟级任务拆成小时级流程，模型侧兼容 OpenAI、Claude、Ollama 与 DeepSeek。它的热度说明，开源社区的注意力正从“再做一个模型”转向“如何让代理稳定跑完长任务”。
[原文](https://github.com/bytedance/deer-flow)

*本期由站点自动生成 · 信息以原文为准。*

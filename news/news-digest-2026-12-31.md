---
title: Qwen 语音三模型同发，小米机器人 20 小时折 3,294 箱
date: 2026-12-31T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期最值得看的是年底这一波“把模型塞进真实流程”的交付：阿里 Qwen-Audio-4 一次放出 Live、TTS、ASR 三款语音模型，TTS 号称登顶 Artificial Analysis 双榜，Live 每分钟 0.18 元；小米 Xiaomi-Robotics-2 用一套权重在未见场景完成 200 多项任务，并在汽车工厂连续 20 小时折了 3,294 个料箱。研究与开源侧，字节 SeedWorld 用可编程世界模型拿下五项基准，蚂蚁 LLaDA3.0-Live 把全双工语音权重开放，Agent Sprite Forge 与 raea 则把 Agent 技能推进到游戏素材和本地渲染。这些发布把参数、价格、任务成功率和开放程度放在同一张表上，能看清 2027 年的竞争点；逐条数字与原始链接见正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Qwen-Audio-4 三款语音模型同发：TTS 登顶双榜，Live 每分钟 0.18 元**
阿里 12 月 30 日发布 Qwen-Audio-4 系列，覆盖全双工实时对话 Live、语音合成与复刻 TTS、语音识别 ASR，均已在千问平台开放 API，Live 每分钟 0.18 元起。官方称 TTS 在 Artificial Analysis 合成与复刻盲测榜均列第一，支持 138 种语言、24 种方言，DRAMA-Eval 中文 CER 2.16%、英文 WER 3.69%；ASR 覆盖 153 种语言并支持实时说话人分离，16 个主要语言平均错误率较上代降 42.2%，部分后训练在自研真武 810 芯片完成。不过 Provider Voice 榜上 TTS 的 1,370 分与上代 1,365 分几乎持平，Controlled Voice 榜才拉开 29 分。
[原文](https://qwen.ai/blog?id=qwen-audio-4)

**2. 小米 Xiaomi-Robotics-2：一套权重零样本完成 200+ 任务，工厂连折 3,294 箱**
12 月 30 日，小米发布通用机器人基座模型 Xiaomi-Robotics-2，称用一套权重、不做额外微调，即可在训练未见环境中按自然语言完成 200 多项任务；48 项开放任务评测平均进度 78.1%、完整成功率 54.2%，RoboCasa365 非智能体组以 69.2% 居首。真机侧，两台机器人在小米汽车超级工厂连续 20 小时折叠 3,294 个料箱，家庭场景完成超过 25 分钟的收衣与折叠收纳；官方称复杂新任务只需约五分之一微调数据即可达到 XR-1 与 π0.5 全量数据表现，权重与 API 计划近期开放，目前 GitHub 仓库只有 README 与 Apache-2.0 许可证。
[原文](https://github.com/XiaomiRobotics/Xiaomi-Robotics-2)

**3. Kimi 生命科学套件上线：20 个科研 Skills 接 10+ 数据库，Benchling 专训 K3 得 71.8%**
月之暗面 12 月 30 日在 Kimi Work 与 Kimi.ai 上线生命科学插件，内置约 20 个科研 Skills、连接 PubMed、Open Targets、ChEMBL、UniProt 等 10 余个数据库，支持组学分析、靶点评估、蛋白质设计、科研绘图和论文写作，并可连接 Slurm 集群。官方给出两个外部案例：Benchling 用 2,000 个湿实验任务对 Kimi K3 做两周后训练，BenchBench-Protocol 从 46.9% 升至 71.8%，高于 Claude Opus 5.5 的 60.5%；Periodic Labs 基于 Kimi K2.6 训练的 Neon 在 134 个真实样本的 FrontierXRD 上把成功率从 2.7% 提到 55.3%。
[原文](https://www.kimi.ai/news/open-model-for-science)

**4. 字节 SeedWorld 1.0 Preview：可编程世界模型，五项公开基准均称领先**
字节跳动 Seed 12 月 29 日发布世界模型 SeedWorld 1.0 Preview，支持从文本、图片、视频、草图和 3D 几何体搭建场景，并用键盘、鼠标、自然语言或拖拽轨迹控制空间布局、物体运动、相机视角与事件逻辑，可原生联合生成视频、环境音、对白和音乐。官方称在物理预测、视听物理、相机控制、交互导航和长时模拟五项公开基准上均超过此前最佳，WBench 交互导航 87.64、AV-Phys 82.46%，但数据为厂商自报且截至 12 月 15 日；Preview 目前只对受邀企业开放，没有公开 API、权重或价格。
[原文](https://seed.bytedance.com/blog/world-model-seedworld-launch)

**5. 3DProgramWorld 用 LLM 写程序做世界模型：CPU 可跑，数据量少一个量级**
12 月 25 日提交的 arXiv 论文提出 3DProgramWorld，让大模型利用物理知识写出可执行程序，把 3D 观测与机器人动作映射到未来点位置，并由程序自身的学习算法拟合数千段交互片段，LLM 再分析误差、设计针对性实验来改写程序。作者称在 BEHAVIOR-1K 上，该程序平均误差低于用约 200 万条轨迹训练的神经世界模型 PointWorld；在 RoboTwin 上则用约 1,900 个 episode 取得低于用约 27,000 个 episode 训练的 UNITAS 的移动点误差，推理只需 CPU，不需要 LLM 或模拟器。
[原文](https://arxiv.org/abs/2612.41623)

## 开源与工程

**6. 蚂蚁 LLaDA3.0-Live 开源：7.9B MoE 全双工语音，中断后 990 毫秒接回**
蚂蚁集团 inclusionAI 12 月 28 日公开 LLaDA3.0-Live 权重与代码，模型面向中英文全双工语音对话，采用 7.9B 参数的 MoE Thinker（每 token 激活 1.3B）加流式 Talker，支持自然打断、附和与在对话中修改后台 Agent 任务。论文报告其在 Artificial Analysis Conversational Dynamics 得 94.3 分，Full-Duplex-Bench v3 为 53，打断后 600 毫秒停止、990 毫秒恢复，Talker 首帧延迟约 10 毫秒；仓库提供单 GPU 演示，没有托管 API 或价格表，GitHub 代码仓以 Apache 2.0 许可开放。
[原文](https://arxiv.org/abs/2612.44721)

**7. Agent Sprite Forge 冲上 GitHub 日榜：MIT 技能包把提示词变成可玩 2D 游戏**
12 月 30 日，0x0funky/agent-sprite-forge 以单日新增约 2,000 星登上 GitHub AI 趋势榜，项目采用 MIT 许可，为 Claude Code、Codex、Grok 与 Antigravity 提供技能：Agent 先生成角色主图，再为每个动作生成图生视频片段，随后由确定性的 Python 工具完成抠图、对齐、循环、重定时与打包，输出可导入 Godot、Aseprite 或网页运行时的精灵表。v1.0 起还能把角色、动作与地图组装成单文件 HTML 浏览器游戏，仓库当前约 1.3 万星；生成环节仍依赖已有的图像/视频模型额度，许可也不覆盖参考图与模型输出。
[原文](https://github.com/0x0funky/agent-sprite-forge)

**8. raea：用 React 写视频与 3D，AI 出码、本地 GPU 渲染**
12 月 30 日，shinyobjectz/raea 以单日 +295 星、约 7.9K 星进入 GitHub 趋势榜。这个 MIT 项目让 Claude、ChatGPT、Kimi 或本地模型直接写 React/TypeScript 组件，再由 Rust + Bevy 引擎在本机 GPU 上渲染成 MP4、动态图形、3D 场景或游戏；命令行 raea render 可批处理，raea check 会在成片前检查文字裁切、对比度、卡帧与响度问题。应用与引擎在 macOS、Linux、Windows 免费，安装脚本会同时写入 Agent skills，方便编码代理读写同一工程；项目仍标注发布版实验性、稳定性有限。
[原文](https://github.com/shinyobjectz/raea)

**9. UI-TARS MCP 服务器 CVSS 10 漏洞被利用：GitHub 修了，npm 还在发旧包**
Pluto Security 12 月 28 日报告，字节跳动 UI-TARS-desktop 自带的 MCP 服务器存在 CVE-2026-81735，CVSS 4.0 评分 10.0：HTTP 模式下命令与文件系统服务器监听所有网卡且无需认证，任何能访问端口的人都能调用 run_command 以启动者权限执行命令。字节 7 月 1 日已在 GitHub 合并修复，但从未把修复发布到 npm，12 月 28 日安装 @latest 仍是漏洞版本，仓库也于 11 月 9 日归档；VulnCheck 在 12 月 26 日将该 CVE 列入已知被利用目录，相关包包括 mcp-http-server 1.2.0–1.2.4 与两个 @agent-infra MCP 服务器至 1.2.29。
[原文](https://pluto.security/blog/cvss-10-in-bytedance/)

*本期由站点自动生成 · 信息以原文为准。*

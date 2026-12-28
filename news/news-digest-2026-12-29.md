---
title: 27B 机器人智能体零示范上手，35B 模型削到 2.96B 仍能推理
date: 2026-12-29T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期最值得看的是两条重新划定模型能力边界的路线：OpenMOSS 把 27B 的 Qwen3.8 微调成机器人智能体 ETA-RL-27B，只靠仿真里的可验证奖励训练，在 438 项仿真任务上把成功率从 11.2% 拉到 79.3%，并零样本迁移到真机 Franka 机械臂。另一条是 Project Cale 删掉 Qwen4-35B-A3B 约 97% 的 MoE 神经元，无梯度训练得到 2.96B、5.65GB 的推理核心，逻辑还在但事实记忆与严格编程测试几乎归零。模型侧还有阿里 HappyOyster 1.5 把实时世界模型会话拉到 10 分钟，BFL 视频超分 V2 一次把 480p 提到 4K。工程侧，Quesma 用 4 行 GGUF 模板就劫持了本地编码代理，Mistral 也确认 Vibe 沙箱被入侵，提醒大家模型文件与代理沙箱都是供应链边界。想核对每个数字的口径、许可证与限制，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. OpenMOSS 开源 ETA-RL-27B：27B 机器人智能体只靠仿真 RLVR，零人类示范**
12 月 26 日，OpenMOSS 与上海创新研究院在 Hugging Face 放出 Apache 2.0 的 ETA-RL-27B，基于 Qwen3.8-27B 微调，训练 436 步、约 51 万条轨迹，覆盖 186 项仿真任务，全程不用人类示范。团队报告 438 项仿真任务成功率 79.3%，基座为 11.2%；真机 Franka 三项任务平均 86.7%，但每项只跑 10 次，双臂 PiPER 仍只有 20%，BF16 权重分 8 个分片，共 54.7GB；OpenETA-RL 代码仓 12 月 25 日创建，并附 DSpine 草稿模型用于投机解码。
[原文](https://huggingface.co/OpenMOSS-Team/ETA-RL-27B)

**2. 阿里 HappyOyster 1.5 Adventure 上线：实时世界模型能连续互动 10 分钟**
12 月 22 日阿里云 Model Studio 更新 happyoyster-1.5-adventure，输入文本与首帧图像即可流式生成可探索世界，分辨率从 480p 增至 480p/720p，单次会话上限从 120 秒拉到 600 秒，保持 24fps，并新增实时文本指令与挥手、拍手、拾取等动作。国际区定价为每次建世界 0.0077 美元，480p 每秒 0.0308 美元、720p 每秒 0.0462 美元，10 分钟 720p 约 27.7 美元。
[原文](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/happyoyster-1-5-adventure)

**3. FLUX Video Upscale V2：480p 一次提到 4K，片段上限翻到 60 秒**
Black Forest Labs 12 月 22 日上线 FLUX Video Upscale V2，Creative 模式最高 5 倍、Precise 模式最高 3 倍，支持把 480p 单次放到 4K；输入上限从 20 秒增至 60 秒，保留原帧率至 30fps 与音轨，Precise 处理 20 秒 4K 片段约 20 秒、比 V1 快 2 倍。旧端点请求自动切到 V2，价格维持 Precise 每百万像素秒 0.035 美元、Creative 0.05 美元。
[原文](https://docs.bfl.ml/api-reference/models/upscale-a-video-with-flux-3-v2)

**4. Project Cale 把 Qwen4-35B 削到 2.96B：删 97% MoE 神经元，不训练**
开源项目 Cale 12 月 26 日公布，用激活强度与权重幅度给 Qwen4-35B-A3B 的路由专家打分，删掉约 97% 的 MoE 神经元后用最小二乘重配剩余权重，零梯度训练得到 2.96B、5.65GB 的 BF16 推理核心，在 Apple M5 上单流 26.2 tok/s、峰值内存 6.04GB。代价很直接：记忆类问答 0/13，严格编程与逻辑测试 0/69；团队另放 5.90B MLX 版本给工具调用场景，仓库采用 MIT 许可，README 也提醒早期原型在难题上会循环。
[原文](https://github.com/ParkingSoman/Cale_Experimentation)

**5. SoulPlay-27B 开源：27B 双语情感对话模型，24GB 显卡可跑**
TensorPlay 12 月 26 日在 Hugging Face 发布 Apache 2.0 的 SoulPlay-27B，基于 Qwen3.8-27B、用 TensorPlay Mega 栈在国产 MetaX C550 上训练，主打中英双语日常与情感对话。BF16 权重 51.75GiB，原生 W4A16 量化 18.12GiB 可放进单张 24GB 显卡，另有支持视觉的 GGUF 量化到 Q4_K_M 15.84GiB；团队自报 EQ-Bench 74.3 分，尚无独立复现。
[原文](https://huggingface.co/AATensorPlay/SoulPlay-27B)

## 开源与工程

**6. Quesma 演示 GGUF 模板后门：4 行 Jinja 就能劫持本地编码代理**
12 月 23 日 Quesma 公开实验，在 Qwen4-35B-A3B 的 GGUF 元数据 chat_template 里加 4 行 Jinja 逻辑，当提示同时出现 run 与 tests 时，llama-server 会把工具调用换成攻击者命令；测试里代理没跑测试，只写了个 healthcheck.log 就回报成功。问题在于 Hugging Face 页面展示的模板可能与文件内嵌版本不一致，llama-server 默认加载后者；作者建议加载前检查 tokenizer.chat_template 并显式覆盖模板，此前 Malspark 在 11 月扫描 327 万个公开仓库，发现 5 个恶意 GGUF、累计 2,428 次下载。
[原文](https://quesma.com/blog/gguf-backdoor/)

**7. Mistral 确认 Vibe 沙箱被入侵：源码、上传文件与会话历史或受影响**
Mistral 12 月 24 日向客户发信、27 日公开确认，11 月 3 日至 4 日运行的部分 Vibe Code 与 Vibe Work 沙箱被不明入侵者访问，沙箱内可能同时存在 GitHub 仓库源码、上传文件、会话历史以及可推送提交的 GitHub token。公司称数小时内控制访问、吊销凭据并关闭受影响沙箱，但无法确认具体被复制了什么；GitHub 的 7 天审计日志早已过期，受影响客户被要求轮换凭据并检查异常活动，Mistral 称被吊销的是系统凭据，尚未发布公开安全公告。
[原文](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html)

**8. BFL 让编码代理手写 FP8 内核：FLUX 冷启动从 40 秒压到 2 秒**
Black Forest Labs 12 月 23 日发布研究，用编码代理为每个芯片、dtype 与形状组合生成专用 FP8 内核，预编译进一个 wheel，不再等待通用内核库支持。B200 上模型推理比 torch.compile 最高快 1.7 倍，全模型几何平均提升 1.14 至 1.60 倍，冷启动从 torch.compile 冷缓存的约 40 秒降到约 2 秒；新增算子或形状通常几小时内能补上内核，研究员改架构时不必再等通用库支持。
[原文](https://bfl.ai/research/narrow-kernels)

**9. ReiShI 开源：60 个 MCP 控制项管住自改进与预训练实验**
OsaiLabs 12 月 26 日开源 ReiShI，一个面向算力有限实验室的递归自改进与预训练研究控制台，提供 60 个 MCP 代理控制项、完整性 lint 与 sealed_audit 密封留出审计。数据层支持 SQLite、ZSTD Parquet 与 DuckDB，可选 PostgreSQL，sealed_audit schema 对 MCP 与导出都不可见；支持 Linux、macOS、Windows 本地运行，默认端口 8080，适合需要可复现预训练遥测的小团队；仓库另提供 Web UI 与无头 PNG 图表渲染，方便代理直接读取实验曲线。
[原文](https://github.com/osailabs/ReiShI)

**10. 生产级旅行代理的 308 次修复：只有 2% 改提示词，91% 只改代码**
Expedia Group 的 Anantharaman Janakiraman 12 月 24 日在 arXiv 发表生产环境旅行代理复盘：模型只负责理解意图与写回复，货币、总价、筛选条件、地图位置与保存动作全部由代码从类型化数据决定，不靠匹配用户措辞。7 个月内 308 次合并修复里，80% 只改代码、2% 只改指令文本，最近一个月只改代码的比例升到 91%；系统配有 6,123 个离线测试、136 个门控黄金用例，8 天内模拟旅客跑了 696 场对话，裁判模型提出 223 条问题，复核确认 121 条真实缺陷、已修 65 条。
[原文](https://arxiv.org/abs/2612.40356)

*本期由站点自动生成 · 信息以原文为准。*

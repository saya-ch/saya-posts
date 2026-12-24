---
title: 95B MoE 压进 23 GiB，Hermes 一次规划 16 次输入
date: 2026-12-24T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期把镜头对准「把大模型塞进小机器」和「把代理放进真实工作流」两件事。Inferrax 用 Rust 与 Metal 把 95B-A7B MoE 压进 23 GiB 内存，给 32 到 36 GiB 的 Mac 提供了不靠整模加载的选项；Hermes Agent v1.1.0 则把一次电脑操作扩展到 16 次输入，并把语音首响压到 1.2 秒级。工程侧还有 NOCA v0.0.2 的八台隔离虚拟机、reverse-api-engineer 的 HAR 转类型化客户端，以及 Fortytwo 用多份 DeepSeek 并行换 token 的尝试。研究侧，L-IPG、LEAH 与 Delta3R 分别从连续强化学习、代理 harness 和流式 3D 重建切入。想看清这些数字背后的内存账、比较口径和许可证边界，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. L-IPG 论文：不靠回放数据，连续 RLVR 平均 Pass@1 最高提 9.77 分**
北京大学与同济大学团队 12 月 21 日上传的 arXiv 论文提出分层等温策略梯度 L-IPG，针对连续 RLVR 中的遗忘与探索坍塌：在 Qwen2.5 与 Llama-3.2 的 4 个 1.5B 至 7B 模型上，固定前缀的 token 级熵梯度跨任务余弦相似度在后期层比早期层高 1.05 至 2.63 倍，Qwen2.5-1.5B 最终 RMSNorm 达 0.668。按 Countdown-3、GSM8K、ARC-Challenge 顺序训练后，在 Qwen2.5-1.5B、Qwen2.5-3B 与 Llama-3.2-3B 上，L-IPG 相对 GRPO 的平均 Pass@1 分别提升 9.44、9.77 与 5.24 个百分点，且不需要回放数据或参考策略；这解释了连续训练后模型为何会在旧任务上变窄：熵梯度方向高度一致，投影后能在不保存旧数据的情况下保留探索，但每项配置只跑一个训练种子，结论仍需更多复现。
[原文](https://arxiv.org/abs/2612.34288)

**2. LEAH 论文：让代理边执行边改写 harness，ALFWorld 成功率达 96.43%**
LEAH 论文 12 月 22 日上传 arXiv，提出用分层强化学习同时训练代理「执行动作」和「在执行中改写 harness」：上层优势估计把 harness 修订的价值记到后续执行上，下层再按当前 harness 评估动作。作者在三个代理基准上报告 ALFWorld 成功率 96.43%、AppWorld Test-Normal 目标完成分 65.48、MedAgentGym 成功率 76.04%，均优于固定 harness 训练与不做分层信用分配的联合训练。harness 指提示、工具、中间件与记忆的组合，把修订动作纳入信用分配，是这篇论文与只调 prompt 或只调模型的做法最大的区别；论文尚未给出跨模型家族的独立复验。
[原文](https://arxiv.org/abs/2612.36154)

**3. Delta3R 用帧级 Delta Attention 做流式 3D 重建，峰值内存降约 40%**
中科院自动化所等团队 12 月 18 日上传的 Delta3R，用帧级 Delta Attention 在固定大小循环状态里更新视频流，模块级峰值内存比 token 级 KDA 低约 40%。在覆盖 16 个数据集、119 个场景的扩展 SpatialBench Dense 上，Direct 模式在 AUC@30、深度精度与点云 F-Score 上均超过对比的流式与优化方法，分别高出最强结果 2.6、9.7 与 4.6 个百分点。相比逐 token 更新的 KDA，帧级更新让同一帧内 token 可以双向交互，同时保持跨帧因果性，更适合长视频流；论文仍属预印本，真实长视频的误差累积需要更多验证。
[原文](https://arxiv.org/abs/2612.31363)

## 开源与工程

**4. Inferrax 用 Rust 与 Metal 把 95B-A7B MoE 压进 23 GiB 内存**
独立开发者 erfanzar 12 月 22 日创建、23 日发布 v0.1.0 的 Inferrax，以 MIT 许可开源，用 Rust 与 Metal 4.1 直接读取 MLX SafeTensors，不依赖 Python、MLX 运行时或 llama.cpp。它把 95B-A7B MoE 的 512 个路由专家留在 SSD，只在固定大小缓存里装入每 token 命中的 10 个，46.55 GiB 的检查点在 M5 Max 上以 23.19 GiB 内存解码 91.1 tok/s，作者称约为 Apple MLX 的 1.55 倍。项目同时提供 OpenAI 与 Anthropic 兼容的 HTTP/SSE 服务，可把现有 SDK 或 Claude Code 直接指向本地端口；但目前仅支持 Apple Silicon，性能数字也尚无独立复现。
[原文](https://github.com/erfanzar/inferrex)

**5. Hermes Agent v1.1.0：9,880 次提交，电脑操作一次规划 16 次输入**
Nous Research 12 月 23 日发布 Hermes Agent v1.1.0，自 v1.0.0 以来累积约 9,880 次提交、2,250 个合并 PR 与 850 多名贡献者，新增 Python 插件 SDK 测试版、可导演视频与多机 SSH 编排。Computer use 现在能一次规划最多 16 次点击或按键，匹配的 Linux 测试中绘画任务从 337.3 秒降到 132.1 秒；语音对话首响从 8.8 至 12.5 秒压到 1.2 至 2.2 秒，断网时最多暂停六小时而不是直接失败。插件 SDK 用单个装饰器把类型化函数注册成工具，TestHost 与 FakeServices 可在无网络环境下跑测试；旧式 register(ctx) 仍能加载，只是对新插件不再推荐。
[原文](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)

**6. NOCA v0.0.2 补模型自动兼容，一条终端并行拉起八台隔离 VM**
NVIDIA 12 月 23 日给 Apache-2.0 的 NOCA 发 v0.0.2，新增对 Qwen、DeepSeek、Kimi、GLM、Gemma、Nemotron 与 Inkling 的自动兼容设置、schema 拒绝后的恢复，以及共享任务存储的 Docker Codex harness。项目从一条终端并行拉起 8 台隔离 VM、8 个 OpenShell 沙箱与 8 个任务，演示了照片地理定位到铁路行程规划；仓库当日冲上 GitHub Trending 榜首，星标超过 9,000。v0.0.2 的 schema 恢复针对本地模型常见的工具调用格式偏差，CLI 还能用 noca task events --after 增量拉取事件，适合把长任务接进外部监控；但代理仍继承目标账户的全部权限，隔离与审批只在 Native 模式完整生效。
[原文](https://github.com/NVIDIA/NOCA)

**7. reverse-api-engineer 单日涨 851 星，把 HAR 抓包写成十种语言客户端**
kalil0321 的 reverse-api-engineer 12 月 23 日单日涨 851 星、累计约 8,700 星，MIT 许可。它让浏览器把站点实际发出的请求录成 HAR，再由编码代理生成 Python、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 或 JavaScript 的类型化客户端；manual、agent、engineer 三种模式覆盖手动浏览、代理驱动和重放已有抓包。它可安装为 Claude Code、Codex、Cursor、OpenCode 等代理的技能，也提供 --json 输出 run ID、HAR 路径与 token 成本，方便把抓包过程接进自动化脚本。README 提醒 Chrome 模式会复用真实登录会话与 Cookie，生成的代码也会在本地执行，使用前应确认目标站点的服务条款并审查凭据清理。
[原文](https://github.com/kalil0321/reverse-api-engineer)

**8. Fortytwo 的 Laser Blue：多份 DeepSeek 并行推理，称每任务省 90% token**
Fortytwo 12 月 23 日发布 Laser Blue，基于 DeepSeek V4.1 Flash 1214 加一个训练过的 Swarm Decoder，让多份模型并行探索、互相评估，再把判断合并成一条推理路径，上下文 1,048,576 token，提供 OpenAI 兼容 API 与本地部署。公司称 100 多项端到端软件任务中每成功任务最多省 90% token，KernelBench CUDA 归一化得分 1.00，高于 Google Neon 的 0.770。它并未从头训练模型，而是保留 DeepSeek 权重、叠加推理时适配器；这种「不改权重、只改推理路径」的路线成本更低，但效果高度依赖调度器与任务类型。完整分数未公开，Laser Blue 取多轮改写后的最好结果，对手用的是单次已发布分数，比较口径并不对称。
[原文](https://trustthebench.com/news/fortytwo-laser-blue-swarm-model)

*本期由站点自动生成 · 信息以原文为准。*

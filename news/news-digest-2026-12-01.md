---
title: 7B 模型 RL 只花 4.71 美元，cuDNN 把线性注意力核提速 15.9 倍
date: 2026-12-01T07:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期最硬的两条都在回答“大模型能不能塞进小机器”：PocketRL 用激活拟合的梯度基与 16 位权重，把 7B 模型的 RLVR 训练压到单张 RTX 5090，8 小时内完成，成本 4.71 美元；cuDNN 一次开源五种线性注意力融合核，GB200 上 Mamba-2 前向比 FLA 快 15.9 倍。研究侧还有 GMoE 用分组专家在 69B 规模上跑赢细粒度 MoE，以及 42 个被注入 bug 的网络组成的权重调试基准，最好的智能体也只恢复 80% 的性能。工程侧，pydantic-ai 2.77 补齐三种会话存储后端，crewAI 1.15.46 给会话代理加上类型化状态，transformers 5.24.1 修好与 vLLM 的兼容。想知道这些数字的边界，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. PocketRL 把 7B 模型 RL 训练压到一张 RTX 5090：8 小时、4.71 美元**
PocketRL 把 RLVR 的内存开销拆成两块：ActGRA 用每层输入激活拟合一组小基，再把梯度与优化器状态投影上去，比常见的随机投影保留更多梯度；权重用 16 位存储，另加半个字节记录舍入误差，小更新不会被直接抹掉。两者叠加后，7B 模型训练内存降 84%，单张 RTX 5090 上不到 8 小时即可跑完，成本 4.71 美元，不到同类方案的 9%；27B 模型只需四张卡，单步训练成本降超过 77%，代码库已开源。对只有一张消费级显卡的研究者，这相当于把 RLVR 的门槛从集群降到桌面；不过 4.71 美元只覆盖这一次特定训练，数据构造与评测成本仍要另算。
[原文](https://arxiv.org/abs/2611.37942)

**2. cuDNN 开源五种线性注意力融合核：Mamba-2 前向比 FLA 快 15.9 倍**
cuDNN 现在自带 Mamba-2、GDN、GDP、KDA 与 GDN-2 五种线性注意力的融合核，覆盖 Blackwell SM100/SM103 的训练前向与反向，代码随 cuDNN 一起开源。设计从每个 pass 一个 persistent kernel 起步，在 B·H 较小、一个 CTA 覆盖不满 SM 时改用卡内上下文并行或切分值维，并把 QK 的 L2 归一化、门控与写强度变换一起 fuse。GB200 上四种 delta-rule 变体前向比参考 Triton 快 7.1 倍、反向快 8.1 倍；Mamba-2 前向比 FLA 快 15.9 倍、比 mamba_ssm 快 4.2 倍。线性注意力用固定大小的循环状态替代 softmax，prefill 随长度线性增长、每步解码恒定，这正是混合架构最近密集出现的原因，而融合核的质量直接决定这条路线在真实训练里是否划算。
[原文](https://arxiv.org/abs/2611.36424)

**3. GMoE 把专家分成多组：69B 模型在 13 个基准上全胜细粒度 MoE**
GMoE 把隐藏状态投影成多个低维组，每组配独立路由与独立专家池，最后合并回残差流；配套的训练对齐参数化让现有细粒度 MoE 配方可以直接复用，不必重新调超参。幂律拟合显示，在同样验证损失下，细粒度 MoE 需要约 1.79 倍的稀疏比；扩到 69B 参数、5T token 后，它在 13 个基准上全部跑赢基线，1.4T token 时对 LatentMoE 拿下 10/13。系统侧把每组专家池放在单个 rank 上，dispatch 与 combine 留在本地，消掉跨 rank 的负载不均。
[原文](https://arxiv.org/abs/2611.36205)

**4. 智能体能不能反向调试权重：42 个坏网络，最好成绩恢复 80%**
这个基准包含 42 个公开预训练网络，覆盖 7 个领域、最大 2.3 亿参数；注入代理会放入 2 到 3 个定向 bug，最多触碰 3% 的权重，而且可以精确逆转。求解代理只有 25 分钟、50 次 CPU 前向，没有梯度，也不知道网络被改过，最终按隐藏测试集上找回的性能比例评分。19 个前沿模型中，Codex 里的 GPT-6.2 Astra 平均恢复 80%，42 题解出 30 到 31 题；多数模型只恢复 10% 到 38%。轨迹分析发现，代理通常能找到 bug，却常把尚未提分的正确修改又撤回去；Gemini 4 Neon 把时间放宽到两小时后，恢复率从 25% 升到 83%。
[原文](https://arxiv.org/abs/2611.37936)

## 开源与工程

**5. pydantic-ai 2.77 给会话存储补上 SQLite、Postgres 与 MongoDB**
pydantic-ai v2.77.0 在 11 月 27 日发布，给 ConversationStore 一次补上 SQLite、Postgres 与 MongoDB 三种后端，原 Pax 会话存储更名为 SqliteSessionStore，旧名仍可导入但会触发告警。统一 thinking 设置现在会向 Anthropic 与 Bedrock 上的 Claude 请求 summarized 思考，并新增 thinking_summary 字段；同时加入 compact_history 能力钩子、request_compaction() 与首方压缩事件。技能目录缺失或不可读时默认跳过并逐项告警，不再让整次运行失败。
[原文](https://github.com/pydantic/pydantic-ai/releases/tag/v2.77.0)

**6. crewAI 1.15.46 给会话代理加上类型化状态，登录链路改用 refresh token**
crewAI 1.15.46 在 11 月 30 日落地 12 项特性：新增 Jev Choice 决策工具，给会话代理加上类型化状态，并允许聊天调用方设置列出的状态字段；Flow 增加 install_persistence，支持后绑定的持久化后端。登录链路也一并重做：refresh token 让 crewai login 保持在线，评估在已登录时跳过共享问题，并记录登录为何打开浏览器、如何续期或结束。同一版本修了 13 个问题，包括调用方 headers 被改写、Bedrock Converse 用量字段读取、BraveSearchTool 的 api_key 以及 save_artifact 拒绝隐藏文件。
[原文](https://github.com/crewAIInc/crewAI/releases/tag/1.15.46)

**7. transformers 5.24.1 修复 vLLM 兼容与 Llama4 前向崩溃**
transformers 5.24.1 在 11 月 24 日作为补丁发布，主线是给 vLLM 解兼容：恢复 remote code 依赖的 modeling_attn_mask_utils，修正 cache 重命名后的向后兼容，并在 MBartDecoderLayer.forward 中暴露 past_key_values。模型侧修了 Llama4 缺 image_outputs 的前向崩溃与 dory 的 static cache；分布式侧允许 tp_plan={} 时单独启用专家并行，并修掉 PyTorch 2.9 上的跨步 checkpoint 读取。对把 transformers 当推理后端、又紧跟 vLLM 版本的团队，这一版属于升级前应当先看的补丁。
[原文](https://github.com/huggingface/transformers/releases/tag/v5.24.1)

**8. ollama 0.40.19 压缩长会话缓冲：inkling2 与 mlxrunner 各改一处**
ollama v0.40.19 在 11 月 26 日发布，改动集中在多轮会话的中间状态：inkling2 后端加快短历史、草稿提案与会话快照的处理，mlxrunner 压缩 Engram 历史缓冲，减少反复搬运的缓冲对象；同时升级内置 llama-server。对本地跑 agent 的机器，这类历史缓冲优化直接作用在首 token 延迟与内存峰值上，但这一版没有新增模型支持，升级前仍要按自己的量化格式与后端组合做回归，尤其是长上下文与草稿解码同时开启的场景。
[原文](https://github.com/ollama/ollama/releases/tag/v0.40.19)

*本期由站点自动生成 · 信息以原文为准。*

---
title: 分词器被证明无常数近似解，Ling 终端通过率从 0 升到 27%
date: 2026-11-30T07:00:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期先看一个反直觉的结论：分词器选择不存在多项式时间的常数近似解，除非 P=NP，连 PTAS 都拿不到，这解释了为什么“最优词表”只能靠评测逼近。开源侧，InclusionAI 的 Ling-3.2-air 以 124B 总参数、5.5B 激活开放权重，Terminal-Bench 4.0 通过率从 0 升到 27%，但加入材料幻觉检查后 Harvey 全通过率从 8.3% 掉到 0.8%。工程侧，OpenAI 与 Cisco 的 Shirudo 用 eBPF 在补丁空窗期挡下 Java4Shell，llama.cpp 补上 MiniCPM5 MoE 的 GGUF 推理。四篇论文和四条工程改动指向同一件事：能力之外的可靠性，才是上线门槛。想核对每个数字的边界，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. 分词器被证明没有常数近似解：除非 P≠NP，连 1.01 倍都做不到**
11 月 25 日挂上 arXiv 的论文把分词器选择放进了复杂度理论：无论直接分词还是自底向上分词，目标无论是压缩率还是 unigram 对数似然，只要 P≠NP，就不存在多项式时间算法能把结果做到最优的任意常数倍，因此分词不在 APX 里；即便字母表只有一个符号，直接分词仍是 APX-hard，没有 PTAS。对每天调 BPE 的团队，这意味着“最优词表”只能靠启发式和评测逼近；论文给出的这个下界，比再发一个分词器更值得记住：词表大小直接决定 embedding 与输出层参数，也直接影响长文档的 token 账单，工程上只能把候选词表放进同一套评测里横向比。
[原文](https://arxiv.org/abs/2611.34938)

**2. Mixture-of-Loops 把循环层之间的 KV 当记忆：700M 模型省 1.7 倍 token**
MoLT 让相邻循环共享键值：MoLA 选择性读取不同深度的 KV，U-MoLT 再把记忆构建与预测读出拆开，跳过不影响结果的解码段。400B token 预训练下，700M 稠密模型的验证交叉熵 token 效率达到 OLMo3 的 1.7 倍，3B MoE 的十域困惑度降 0.75、十任务准确率升 2.1 个百分点；在 Qwen3.5-0.8B 上续训 100B token，11 个领域交叉熵全部低于基线，平均效率 1.4 倍。推理端，约 113M 模型上与不循环的 OLMo3 延迟持平（996.6 对 1,000.6 毫秒），代码已放出。
[原文](https://arxiv.org/abs/2611.34923)

**3. 7,554 次试验重审 SkillsBench：技能平均提升 18.7 个百分点，负向差异不显著**
这篇审计没有提出新基准，而是把 SkillsBench 的源码与 7,554 次公开试验重新对齐，整理出 1,421 个“配置—任务”配对单元。重算后的技能平均提升为 18.7 个百分点，高于原论文的 16.6；三个受控验证任务平均提升 74.6 个百分点，但其中两个存在评分器依赖，另一个是操作定义缺口。按任务拆分的负向差异经多重检验校正后无一显著，58% 的单元在算术上不可能出现下降；用“无技能分数”做门控，在日志里看似提升 2 到 3 个百分点，打乱条件标签后反而提升 4 到 7，留出集上没有显著收益。结论很直接：别用噪声很大的单任务差值决定删不删技能。
[原文](https://arxiv.org/abs/2611.33943)

**4. DART 从被拒绝的推理链里挖数据：同预算多找回 37% 的题**
DART 不重新采样，而是从验证器拒绝的推理链里找信息：把失败链拆成步骤，按位置加权的不确定性排序，再用参考答案引导生成“刻意不同”的替代路径，并补一个元思考把链写完。在贪心解码解不出的 DeepMath-103K 题目上，同样生成预算下它比独立蒙特卡洛采样多找回 37% 的题，平均每条被接受轨迹的成本低 30%；用这些轨迹后训练 Llama-3.1-8B-Instruct，在 MATH-500 与 AIME 的六项评测中有五项拿到最高点估计。它提醒数据团队，失败样本不是废料，关键是定位该重写的那一步。
[原文](https://arxiv.org/abs/2611.34928)

## 开源与工程

**5. Ling-3.2-air 以 MIT 开放 124B 权重：激活 5.5B，终端通过率从 0 到 27%**
InclusionAI 在 11 月 23 日放出 Ling-3.2-air，ModelScope 提供权重，许可证为 MIT。模型 124B、每 token 激活 5.5B，采用 35 层 KDA 加 7 层 Gated MLA 的混合线性 MoE，512 个路由专家每次激活 8 个、另加 1 个共享专家，推荐 256K 上下文。官方对比集中在任务完成度：AutomationBench-AA 从 15.7% 升到 61%，GDP.pdf 全通过率从 8.4% 升到 16%，AA-Briefcase v1.1 的 Elo 从 987 升到 1,340（+353），Terminal-Bench 4.0 从 0% 升到 27%，AA Intelligence Index v5.0.1 为 23。但 Harvey LAB-AA 的全通过率在加入材料幻觉检查后从 8.3% 降到 0.8%——“能做事”和“每步都可靠”仍是两回事，SGLang 已给出 day-0 配方。
[原文](https://www.modelscope.cn/models/inclusionAI/Ling-3.2-air)

**6. OpenAI 与 Cisco 开源 Shirudo：用 eBPF 给运行中的 Linux 打临时盾**
两家公司在 11 月 23 日发布 Shirudo，一个用 eBPF 在运行中的 Linux 上加载临时“盾牌”的运行时，代码以 BSD-2-Clause 开源。它不替代补丁，而是在补丁窗口里拦截漏洞代码路径：受控测试中，Codex 生成的盾牌给 Java 的 Base64 解码器加了一条输入检查，挂到正在运行的 Elasticsearch 进程上，Java4Shell 的恶意输入被拒绝，服务没有重启。盾牌需要签名后由内核校验加载，TPM 记录加载与移除供运维核对；代价是生产环境需要带签名加载器 ABI 的内核补丁和 TPM 2.0，项目目前仍是 pre-release；由于盾牌要挂在具体代码路径上，误拦截和漏拦截都得逐案验证，这次公开的也只是受控环境下的单个案例。
[原文](https://openai.com/index/introducing-shirudo/)

**7. llama.cpp 补上 MiniCPM5 MoE：15B 总参数、2.5B 激活，Q4_K_M 可直接跑**
11 月 29 日的 b12847 构建加入 MiniCPM5 MoE 的 GGUF 推理，覆盖 gated GQA、前置稠密 FFN 以及路由与共享专家，并把每层输入暴露给现有的 DSpark 推测解码。作者在单张 H800 80GB 上把目标层全部放上 GPU，BF16、Q8_0 与 Q4_K_M 三种精度的普通生成和 DSpark 生成均通过；Q4_K_M 还额外跑了算术、中文、代码、665 token 预填充与重复请求回归，8 个分词样本与 HF tokenizer 一致。对一个 15B 总参数、2.5B 激活的 MoE 来说，本地量化部署不必再自己写转换脚本；但 Q4_K_M 里仍混有 Q6_K 与 F32 张量，并非均匀 4 比特。
[原文](https://github.com/ggml-org/llama.cpp/releases/tag/b12847)

**8. Gemini CLI 0.72 给 A2A 服务器补上 Bearer 认证：错误 token 返回 401**
11 月 24 日的 v0.72.0-preview.0 修掉了 A2A 服务器鉴权形同虚设的问题：这类服务器会把本地 coding agent 暴露给网络，鉴权缺口等于把工作区交出去。新版本改为从环境变量读取 token，启动时只读一次并用 timingSafeEqual 比较；请求不带正确 token 返回 401，服务端完全没有配置 token 则一律返回 500。服务器还要求 Host 为 localhost 或其它回环地址，Origin 头存在时也必须是回环地址，否则返回 403；创建任务时 workspacePath 要走校验，isTrusted 不再采信请求体，restore 也把检查点限制在目录内。代价是客户端必须在每个请求里带 Authorization 头，包括获取 agent card。
[原文](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0-preview.0)

*本期由站点自动生成 · 信息以原文为准。*

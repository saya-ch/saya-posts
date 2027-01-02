---
title: llama.cpp v1.3.0 加磁盘 MoE 缓存，FastAPI 0.169 内置 MCP
date: 2027-01-02T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 本期把镜头对准“能跑起来”和“测得准”这两件事。llama.cpp v1.3.0 带来磁盘 MoE 缓存、持久化 Prompt 缓存与 llama serve，497 个提交同步升级到 ggml v1.4.0；FastAPI 0.169 用 app.mcp() 把 MCP 服务器装进应用，但官方提醒路由鉴权不会自动保护工具。安全侧，SGLang 两条公告把权重接口与 /server_info 的默认暴露摆上台面，修复在 1.0.0。研究侧，webProgramBench 用 40 个真实应用和 14,302 个测试给编码代理划出 95% 未达线，GraphMeta 与 ProtoGuard 则从交接测试和形式化协议两条路补可靠性。每条都附原始链接，想核对数字口径与升级注意事项，展开正文即可。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. webProgramBench 让代理从零重做 40 个真实应用，5 个模型无一到 95%**
南京大学等 13 人团队 12 月 28 日提交的 webProgramBench 要求编码代理只通过黑盒交互，从零重建 40 个真实网页应用；参考实现合计 18,510,582 行代码，评测用 14,302 个可执行测试、526,229 条断言，覆盖 6 个领域与 16 种语言。5 个模型在任何一个应用上都没达到 95% 的通过线，严格三层校验平均通过率 27.06%，只看界面断言则升到 53.85%；简单任务均值 52.79%，困难任务只有 10.66%。作者把界面、服务与持久化三层测试分开计分，避免只靠外观相似过关，代码与 Docker 镜像已开源。
[原文](https://arxiv.org/abs/2612.44359)

**2. GraphMeta 用蜕变测试抓代理交接的静默错误，SQL 故障预测 51/152**
12 月 31 日的论文提出 GraphMeta：对同一代理的等价交接版本反复查询，检查每个输出是否仍能追溯到同一来源，把不一致变成可优先处理的开发者样例或自动修复。在 MaDI-Bench 上它预测出 152 个后续 SQL 故障中的 51 个，提示重复只有 8 个；10% 检查预算下把修复数从 39.90 提到 142.75，比直接链路检查多找出 46 个故障 Python 模块。作者把它定位为代码生成前的早期检查，而不是等 SQL 或模块写完再回归。
[原文](https://arxiv.org/abs/2612.51150)

**3. ProtoGuard 把多代理协作写成形式化协议，任务完成率从 4.1% 到 98.9%**
12 月 30 日的 ProtoGuard 用多参与方会话类型把多代理交互写成形式化协议：LLM 起草全局协议，静态校验后派生各角色契约，再由确定性运行时监控、拦截与调度。四组基准上，宏观任务完成率从仅给技能说明的 4.1% 升到完整配置的 98.9%，平均执行时间从 249.6 秒降到 47.6 秒，单次 token 成本下降 91.5%；三个外部工作流基线最高只有 22.6%。作者认为仅靠工作流图与类型检查挡不住死锁、决策不传递和抢跑，需要把协议校验与运行时治理接起来。
[原文](https://arxiv.org/abs/2612.48936)

**4. TrustContrast 用 250 对最小对比样本量出代理的“过度拒绝”**
12 月 31 日的 TrustContrast 用 250 对最小对比样本（共 500 条）测多代理系统的过度拒绝，覆盖 10 类安全与信任场景、8 个企业域、5 种交互拓扑，每对样本长度比 1.023、词集 Jaccard 0.855。对抗去偏把词袋捷径的对比对准确率从 51.0% 压到 21.6%，而表面关键词过滤只有 0.0%；3,500 次实测中 Llama-3.1-8B 在引用分析类交接上过度拒绝 32.4%、对比准确率为 0，在声誉型攻击上却是 100%。作者提醒，单看安全指标会奖励“什么都不做”的代理，安全与任务完成必须一起打分。
[原文](https://arxiv.org/abs/2612.50113)

## 开源与工程

**5. llama.cpp v1.3.0 加磁盘 MoE 缓存，同步 ggml v1.4.0**
ggml-org 12 月 31 日发布 llama.cpp v1.3.0，自 v1.2.0 起合入 497 个提交，底层同步到 ggml v1.4.0。这一版新增磁盘支撑的主机 MoE 缓存层、预热与 --moe-cache-fit 自动适配，持久化服务器 Prompt 缓存，服务化的 llama serve 与共享前缀/抢占调度，并把 BPE 预分词从 std::regex 换成专用正则引擎；同时首日支持 GLM-5.4、MiniCPM-o 5.5、Mistral NemoChonk 与 BitNet b1.58 2B4T。对内存受限、又想本地跑大 MoE 的机器，磁盘缓存层和持久化 Prompt 缓存针对的正是显存与冷启动两个瓶颈。
[原文](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0)

**6. Strata 0.2.46 修复 AMD 启动崩溃，7.2 万星项目补上回滚**
个人开发者 Niko Veit 的 MIT 项目 Strata 在 12 月 29 日推出 v0.2.46，修复 v0.2.45 带入的 ROCm nightly 运行时，该问题会让 Linux AMD 引擎与 Vision 一启动就崩溃；新版换回 ROCm 7.14.1，覆盖 RX 9070、RX 7900、RX 6000 与 Strix Halo 共 24 个 Linux AMD 包。仓库约 7.16 万 stars、8,000 forks，本次还加了真实 GPU 启动探测、首次启动崩溃自动回滚，以及 Qwen4 混合精度 BF16 Engram 加载修复。这次更新节奏很快：v0.2.45 的故障在数天内被定位，发布说明把 24 个 Linux AMD 包的运行时替换列为最高优先级。
[原文](https://github.com/Niko1221/Strata/releases/tag/v0.2.46)

**7. FastAPI 0.169 内置 MCP 服务器，路由鉴权不会自动保护工具**
FastAPI 0.169.0 在 12 月 27 日加入 app.mcp()：依赖 FastMCP，在 /mcp 挂出 Streamable HTTP 的 MCP 服务器，函数加上 @mcp.tool 就能把文档字符串与类型注解变成工具描述和参数。官方文档同时警告，FastAPI 的依赖（包括全局依赖）不会作用到 MCP 工具，默认任何能连上端点的人都能调用，需要单独用 app.mcp(auth=...) 配置认证；当天 0.169.1 与次日 0.170.0/0.170.1 连续修补。对已经用 FastAPI 暴露业务接口的团队，这意味着同一函数可能同时存在两条入口，升级时要分别核对认证与依赖。
[原文](https://fastapi.tiangolo.com/release-notes/)

**8. Unsloth Dynamic 3.5 重做 Qwen4 量化，顺手揭了基准时间限制的偏差**
Unsloth 12 月 28 日为 Qwen4-35B-A3B 更新 Dynamic v3.5 量化，称 UD3.5 在 Terminal Bench 4.1 等智能体基准上最强、比其他量化多恢复 BF16 性能，推理量少 10%–20%，UD-Q4_K_XL 含 Engram 文件为 34.10 GiB，RTX 5090 可跑到 400+ tok/s。官方还公开一项基准偏差：同一 FP8 模型在 Terminal-Bench 2.1 上，50 tok/s 得分 30.6%、200 tok/s 为 49.4%、不限时达 83.53%，因此他们改为不设时间限制、只设步数上限（TB2.1 与 DeepSWE 150 步，TB4.1 500 步并加 8 小时上限）。官方称每个量化版本每项基准至少跑 3 次，并把生成速度排除在时间限制之外，以免共享资源波动改写结论。
[原文](https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs)

**9. SGLang 两条公告公开：权重接口默认无凭据，配置接口回显密钥**
12 月 30 日 GitHub 安全公告数据库公开 SGLang 两条公告：GHSA-cpqq-22v3-2wfm（CVE-2026-15978，CVSS 9.1）指出 1.0.0 之前五个权重传输与更新接口在未配置 API 密钥的默认服务器上无需凭据，可被窃取或静默替换权重；GHSA-r8xv-p3w3-58q4（CVE-2026-15977）指出 /server_info 会回显 API 密钥与启动命令。1.0.0 起这些路由要求 --admin-api-key，未配置时返回 403，server_info 中的密钥被替换为 <redacted>；升级前需检查权重同步与 LoRA 热加载管线是否带了管理员密钥。公告还建议在受影响版本上限制 /server_info 与 /get_server_info 的访问并轮换可能泄露的密钥，不要只依赖 API key。
[原文](https://github.com/sgl-project/sglang/security/advisories/GHSA-cpqq-22v3-2wfm)

*本期由站点自动生成 · 信息以原文为准。*

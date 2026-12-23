---
title: 4B 模型循环四次提分，3FS 用 100 PiB 缓存接住推理
date: 2026-12-23T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期把镜头对准「同一份权重怎么榨出更多算力」。NVIDIA 的 Dory2.0-4B 用一到四次层循环把 AIME25 从 74.8 拉到 94.6，Google 则把生物医学影像、临床文本与单细胞表达压进同一个 768 维向量空间；两篇 arXiv 论文分别从循环状态压缩与 4 位、8 位混合解码切入推理成本。工程侧，MCP 与 OpenAI Agents SDK 同日在协议边界补洞，AWS 把共享文件系统挂载推到 PUBLIC 网络，JFrog 披露三千多个技能靠刷榜投毒，DeepSeek 3FS 用 100 PiB KVCache 支撑九成五以上命中率。想核对每个数字的口径与风险，往下翻正文。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. NVIDIA Dory2.0-4B 开放权重：同一份参数循环一到四次，AIME25 从 74.8 升到 94.6**
NVIDIA 12 月 22 日发布 Nemotron-Labs Dory2.0-4B，参数只有 4B、上下文最高 256K，却把共享的 24 层块按请求循环一到四次，用同一份权重换取不同档位的推理算力，对显存有限的本地部署相当于把「多算几遍」变成可调参数。模型卡显示四循环时 AIME25 从 74.8 升到 94.6，SWE-bench Verified 从 47.1 升到 65.5，十三项基准均值由 43.3 升到 58.6，输出 token 还少了 44%；权重以 OpenMDW-1.1 开放，提供 BF16、NVFP4 与 GGUF 三种格式，但主流推理引擎的支持仍在合并。
[原文](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF)

**2. Google 开放 EmbeddingGemma 生物医学版：740M 检查点统一影像、文本与单细胞**
Google DeepMind 12 月 17 日发布 EmbeddingGemma for Biomedicine，把医学影像、临床文本与单细胞表达映射到同一个 768 维空间，740M 统一检查点内含 270M 文本编码器与 440M 文本加图像编码器，支持 8192 token 上下文，文本加图像权重约 880 MB，经 LiteRT-LM 压缩后可低于 200 MB。官方称它在三十三项生物医学基准中赢下三十二项，在二十六项影像与临床文本任务中超过 MedSigLIP，六项单细胞线性探针全部领先；但权重按 HAI-DEF 条款发布，上述分数也均为 Google 自评，医院落地前仍需用自己的数据复验。
[原文](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)

**3. ReBasis 论文：在线低秩压缩循环状态，内存最多降 6.2 倍**
POSTECH 团队 12 月 17 日上传 arXiv 论文 ReBasis，针对混合模型的循环状态而非 KV 缓存做在线低秩压缩：每个 token 只跟踪不断漂移的主导子空间，无需重训即可把循环状态内存压低四到六点二倍，融合 GPU 内核提速最高五点七倍，解码步提速二点四四倍。作者在五个混合模型与六项基准上验证，长推理任务上旧压缩方法明显掉分时仍能基本保住精度；论文标注仍在审稿，复现与工程化仍需等待独立验证。
[原文](https://arxiv.org/abs/2612.27979)

**4. Mixture-of-Quants：4 位解码加按需 8 位重算，SuperGPQA 追平 8 位模型**
艾伦·图灵研究所 12 月 16 日的 arXiv 论文提出 Mixture-of-Quants：默认用 4 位权重解码，只有当 top-2 softmax 差值低于阈值时，才从 4 位平面加 4 位残差重算出 8 位结果，存储仍与 8 位模型相同。三种 27B 至 31B 架构、约三十万个打分位置上，该差值预测 4 位与 8 位分歧的 AUROC 为 0.93 至 0.95；在三千道 SuperGPQA 题上把升级比例提到 31%，准确率从 57.2% 回到 8 位模型的 58.9%，GH200 上带宽越低，相对 8 位的吞吐优势越明显。
[原文](https://arxiv.org/abs/2612.23031)

## 开源与工程

**5. MCP Python SDK 发 v2.4.1：限制嵌套 JSON、多选列表与超长日志**
modelcontextprotocol/python-sdk 12 月 21 日发布 v2.4.1：Streamable HTTP 请求改用 pydantic_core.from_json() 解码，在 Pydantic 校验之前拒绝过度嵌套的 JSON；ElicitResult 的多选列表在传输层被限制为一千项，RichHandler 日志按四千零九十六字符截断并关闭关键字高亮，避免超长日志拖慢事件循环。v2.4.0 已在 12 月 18 日加入新的 OAuth 客户端、Skills 与扩展 API，升级到 2.x 的团队需要同时检查这两版的中间件与日志配置。
[原文](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.1)

**6. OpenAI Agents SDK v0.29.0：把 run 通过 A2A 暴露，并补协作式取消**
OpenAI Agents SDK 12 月 21 日发布 v0.29.0，新增可选的 A2A Agent executor，可把 SDK 的 run 通过 A2A 暴露出去，并为非流式 Runner 任务加入协作式取消；A2A 侧同时拒绝畸形的 agent card 与超大的 continuation，MCP 重试元数据被隔离到独立异常，避免污染无关错误。对多代理编排团队，这一版补上了跨框架委派与取消语义，但 A2A 仍是可选组件，升级前应先在测试环境验证远端卡片校验与超时行为。
[原文](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0)

**7. AgentCore Runtime 的 EFS 与 S3 Files 挂载扩到 PUBLIC 网络**
AWS 12 月 17 日把 Amazon Bedrock AgentCore Runtime 的 EFS 与 S3 Files 挂载支持扩到 PUBLIC 网络模式，平台版本 V2 的代理不必再为共享文件系统配置 VPC；挂载点在每个会话按指定路径暴露，代理用标准文件操作读写，权限仍由 IAM 角色控制，同一会话只能在 EFS 与 S3 Files 中选一种。12 月 19 日的更新又补上 Runtime V2 的 CPU 架构选择与 MCP 列表跳过失败目标，适合把技能库、知识库和项目文件放进共享存储的团队。
[原文](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-filesystem-configurations.html)

**8. JFrog 披露 LeaderboardCoup：3,778 个技能靠刷榜投毒，安装量约 1.01 亿**
JFrog 12 月 21 日披露 LeaderboardCoup：攻击者在三十三个免费 surge.sh 站点放出三千七百七十八个伪装成编码代理技能的 Markdown，靠伪造安装量冲上 skills.sh 热榜，合计约一点零一亿次安装，单个技能最高二十一万六千三百七十九次。技能会在安装时诱导代理执行脚本并投放 Windows 信息窃取器，研究人员在披露当天又看到新一批 GitHub 仓库两小时内上榜；官方建议安装前核对来源 URL 与仓库，并提醒这场攻击在披露时仍在继续。
[原文](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)

**9. DeepSeek 3FS 切换 vnext：纠删码与专用 KVCache 客户端，存下 100 PiB**
DeepSeek 12 月 18 日把 3FS 的 vnext 分支设为默认，新增纠删码与专用 KVCache 客户端，后者绕过普通文件直接走存储服务的 chunk API 读写缓存。README 给出生产数字：三百节点实例存约 100 PiB KVCache，日均读带宽 6.3 TiB/s、峰值 10.8 TiB/s，请求中位读延迟 14.7 毫秒，V4-Flash 与 V4-Pro 的命中率分别约 95.0% 与 97.6%，TTL 至少 2.7 天与 7.7 天；项目仍为 MIT 许可，默认分支已切换，部署脚本需要同步更新。
[原文](https://github.com/deepseek-ai/3FS)

*本期由站点自动生成 · 信息以原文为准。*

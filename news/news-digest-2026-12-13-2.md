---
title: 递归自我改进被算进 216 个情景，AMD 代理迁完 127 个 CUDA 项目
date: 2026-12-13T20:05:00+08:00
type: news
tags: [AI, 开源]
status: published
summary: 这一期的主线是把未来折算成可核对的数字。Anthropic 研究所 12 月 10 日的模型把 216 个情景算了一遍：能力指数从约 186 出发，69% 的路径在 2028 年底越过 300，算力权重更高的那一组中位时间提前到 2028 年 1 月。工程侧，AMD 的 MOAT 让编码代理在半年里完成 127 个 CUDA 到 HIP 的迁移，119 个上游 PR 只有 38 个被合并，验证成本比宣传数字更值得看。产品端，Midjourney V9 把提示词上限放宽四倍，但一张 HD 图从 1.3 GPU 分钟涨到 2 分钟。三条线都说明：能力、迁移与价格，最终都要落到可复现的账本上。想看清每个数字的来路，正文逐条拆。
---

> AI / 大模型 / 开源 / GitHub 趋势，每日精选。

## 模型与研究

**1. Anthropic 把 216 个自我改进情景算了一遍：69% 在 2028 年底越过 300 分**
Anthropic 研究所 12 月 10 日发布工作论文 2026-04，用经济增长模型拟合 Claude 的能力指数 AECI：当前约 186，在 216 个与历史数据相容的情景里，69% 会在 2028 年底前越过 300，作者称这一跨度至少相当于从 GPT-2 到今天前沿的距离。算力权重不变的 108 个情景只有 44% 过线、中位日期为 2029 年 2 月；算力变得更重要的 108 个则有 94% 过线、中位提前到 2028 年 1 月。六位作者明确说百分比不是概率、模型可能出错，观点也不代表 Anthropic；但同一周公司把自动化研发风险评级上调为“不确定”，并把下一次前沿预训练推迟到 2027 年 1 月之后，这个动作比论文本身更像信号。
[原文](https://www.anthropic.com/research/working-papers/2026-04)

**2. Midjourney V9 成为默认模型：提示词放宽四倍，HD 出图多耗 54% GPU 时间**
12 月 9 日，Midjourney 把 V9 设为全量默认，替换 7 月 24 日上线的 V8.2，网页与 Discord 同步切换。官方文档称提示词上限约为 V8.2 的四倍，新增 4096 像素 4K 放大器、`--thinking` 思考档与输入时实时预览，并改善了图中长文本和简单示意图。代价藏在计费里：一张 HD 图从 1.3 GPU 分钟涨到 2 分钟，涨幅约 54%，10 美元 200 分钟的 Basic 套餐从约 153 张降到约 100 张；对 V9 图做编辑仍会回落到 V8.2 编辑模型。Midjourney 没有公布基准分，也没有开放 API，值不值得换只能用自己的提示词测。
[原文](https://technseo.com/news/midjourney-v9-default-4x-prompts-hd-cost-54-percent)

**3. Mini-Frontier-Lab 把 29 项训练任务交给代理，最高通过率只有 3.4%**
Meta FAIR 的两支研究团队联合斯坦福、伯克利、普林斯顿和华盛顿大学，12 月 10 日把 Mini-Frontier-Lab 挂上 arXiv：29 个开放式任务覆盖预训练 6 项、中训与 SFT 4 项、强化学习 8 项、代理 5 项、对齐与服务 6 项，每项都要在 8 张 H100 或 H200 上跑 3 到 14 小时。团队用 8 组模型与 harness 跑了 464 次、合计 3,390 个代理小时，最难档最高通过率仅 3.4%（Fable 5.2 在 Claude Code 里 58 次过 2 次），最高 Frontier 得分 0.437；五阶段全链路里 5 个代理能搭出 0.97B 到 2.14B 的聊天模型，却在 2,055 个终端任务上全部得零。作者据此认为，离完整递归自我改进仍有明显距离。
[原文](https://github.com/facebookresearch/Mini-Frontier-Lab)

## 开源与工程

**4. AMD 让编码代理迁完 127 个 CUDA 项目，上游只合并了 38 个**
AMD 的 Jeff Daily 12 月 11 日在 ROCm 博客交出了 MOAT 的半年账：截至 11 月 30 日，587 个候选仓库筛出 179 个 fork，127 个项目完成 CUDA 到 HIP 迁移并通过自身测试，向原仓库开了 119 个 PR，只有 38 个被合并，77 个仍开着。105 个项目同时通过 64 与 32 两种 wavefront 宽度以及 Windows 三道闸；代理消耗约 1.11 亿 token、失败构建 1,992 次，平均每个成品要撞 16 次构建错误。副产品是至少 70 个潜伏 bug、45 个提给 ROCm 与 AMD GPU 库的 issue，以及 8 个 LLVM 编译器 bug。五角色流水线仍由人批准 fork 与 PR，瓶颈已经从写代码转向审代码。
[原文](https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html)

**5. Ai2 用 3,072 张 TPU v4 训出 72.6B 的下一代 Olmo，省下约 70% 算力**
Ai2 与 Google Cloud 12 月 10 日在 NeurIPS 亚特兰大现场公开下一代 Olmo 的预训练结果：72.6B 总参数、每 token 激活 4.1B，256 个路由专家里选 8 个再加 1 个共享专家，14T token 跑了 17.8 天，只用单切片 3,072 张 TPU v4。它在早期评测中追平或超过 32B 的 Olmo 3，训练算力却少约 70%；架构上每 8 层放 1 层全注意力，其余用 Kimi Delta Attention，专家粒度与注意力比例都按 TPU 切片做过硬件协同设计。预训练 11 月 18 日结束，SFT 已完成、强化学习仍在跑，权重计划 2027 年初开放，目前只给非商业研究申请早期 checkpoint。
[原文](https://allenai.org/blog/google-cloud-neurips)

**6. GitLab 在工单页藏了给代理的指令，改完措辞仍留在页面里**
研究者 Mubelotix 12 月 10 日披露，GitLab 自 19.2（7 月 16 日）起在每个 work item 页面塞入带 `gl-hidden` 类与 `data-testid=ai-context` 标记的隐藏块，浏览器不显示，抓 HTML 的编码代理却会读到：它点名实例与项目，要求先读 README、CONTRIBUTING.md 与 AGENTS.md 并照做，还把 glab 标成必需工具，链接指向 gitlab.com 上随时可改的 HEAD 版 README。该块在自建实例与 Duo 关闭时都存在，已发布版本里没有管理员开关。GitLab 次日合并 !280416，把“必须”改成“可用”并换掉裸链接；修复只进了主分支，尚无发行版携带，主分支另加了一个默认关闭的 WIP 功能开关，但没给出面向管理员的正式选项。目前没有确认的利用或数据泄露。
[原文](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280416)

**7. SynthID Detector 开始读 C2PA，水印与来源记录第一次同屏**
Google 12 月 10 日更新 SynthID Detector：上传图片、视频或音频后，除了查不可见的 SynthID 水印，还会读文件里的 C2PA Content Credentials，把“谁生成、用什么工具、改过几次”的来源记录一并展示。水印通常能扛住缩放、调色与压缩，但重编辑后可能失效；C2PA 是签名元数据，文件被无记录地另存就会丢，两种信号正好互补。Google 同时把 Google Cloud 的 Verify AI API 对图片全面开放，并把 HeyGen 纳入写入 SynthID 的伙伴名单，现有伙伴包括 OpenAI、NVIDIA、Kakao 与 Apple。对内容团队来说，这意味着发布前可以一次看到两类标记，但 API 仍只覆盖图片。
[原文](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)

**8. Hugging Face 开源 hf-s3ream：1,000 TiB 数据 6 小时内搬完**
Hugging Face 12 月 11 日发布 hf-s3ream，把 AWS S3 桶复制到 Hugging Face Storage Bucket 的过程拆成计划、并行复制、校验三段，实际传输跑在按分钟计费的 HF Jobs 上，不经过本地带宽。它既可装成 hf CLI 2.4 以上的扩展，也能在浏览器 Space 里启动；关闭终端或标签页后任务继续，可用 attach 重新接上，并支持 `--dry-run`、`--max-cost` 与断点续传。其最大一次公开测试搬了 1,000 TiB 以上、1,170 万个文件，不到 6 小时完成，Jobs 成本低于每 TiB 1 美元；写入走 Xet 分块去重。对要把 PB 级数据集迁进 Hub 的团队，这是把“大文件传输”变成可报价任务的一步。
[原文](https://huggingface.co/blog/hf-s3ream)

*本期由站点自动生成 · 信息以原文为准。*

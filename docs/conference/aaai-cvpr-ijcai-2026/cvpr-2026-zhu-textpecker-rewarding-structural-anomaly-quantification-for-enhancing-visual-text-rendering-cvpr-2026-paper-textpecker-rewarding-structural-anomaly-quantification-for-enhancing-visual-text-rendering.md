---
title: "TextPecker: Rewarding Structural Anomaly Quantification for Enhancing Visual Text Rendering"
title_zh: TextPecker：以结构异常量化奖励提升视觉文本渲染
authors: "Zhu, Hanshen, Liu, Yuliang, Wu, Xuecheng, Wang, An-Lan, Feng, Hao, Yang, Dingkang, Feng, Chao, Huang, Can, Tang, Jingqun, Bai, Xiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_TextPecker_Rewarding_Structural_Anomaly_Quantification_for_Enhancing_Visual_Text_Rendering_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: MLLM与OCR模型难以感知文字扭曲、模糊等细粒度结构异常
tldr: 该文指出当前多模态大模型与专用OCR模型难以察觉文本图像中的扭曲、模糊与错位等结构性异常，成为视觉文本渲染评估与优化中的关键瓶颈。为此作者提出TextPecker，一种可插拔的结构异常感知强化学习奖励策略，用于量化细粒度异常并抑制噪声奖励信号。实验表明该策略可适配任意文生图模型并显著提升渲染文字的忠实度，为细粒度视觉文本感知与奖励建模提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 479, \"height\": 377}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 411, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 411, \"height\": 410}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 411, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 451, \"height\": 450}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 410, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 451, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 451, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 988, \"height\": 992}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 667, \"height\": 331}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 678, \"height\": 199}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 680, \"height\": 259}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 1947, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 680, \"height\": 274}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 4, \"index\": 20, \"width\": 989, \"height\": 992}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 680, \"height\": 189}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 680, \"height\": 210}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 717, \"height\": 325}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 613, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 664, \"height\": 664}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 613, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 512, \"height\": 513}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 7, \"index\": 31, \"width\": 512, \"height\": 513}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 7, \"index\": 32, \"width\": 512, \"height\": 513}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 7, \"index\": 33, \"width\": 612, \"height\": 613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 7, \"index\": 34, \"width\": 612, \"height\": 613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 7, \"index\": 35, \"width\": 500, \"height\": 501}]"
motivation: 现有MLLM与OCR模型对文字扭曲、模糊、错位等细粒度结构异常感知能力不足。
method: 提出可插拔的结构异常感知强化学习奖励策略TextPecker，量化细粒度文本结构异常。
result: 该策略可配合任意文生图模型，缓解噪声奖励并提升生成文字的结构忠实度。
conclusion: 揭示了多模态模型细粒度文本感知短板，并为视觉文本渲染优化提供通用奖励方案。
---

## Abstract
Visual Text Rendering (VTR) remains a critical challenge in text-to-image generation, where even advanced models frequently produce text with structural anomalies such as distortion, blurriness, and misalignment. However, we find that leading MLLMs and specialist OCR models largely fail to perceive these structural anomalies, creating a critical bottleneck for both VTR evaluation and RL-based optimization. As a result, even state-of-the-art generators (e.g., SeedDream4.0, Qwen-Image) still struggle to render structurally faithful text. To address this, we propose TextPecker, a plug-and-play structural anomaly perceptive RL strategy that mitigates noisy reward signals and works with any text-to-image generator. To enable this capability, we construct a recognition dataset with character-level structural-anomaly annotations and develop a stroke-editing synthesis engine to expand structural-error coverage. Experiments show that TextPecker consistently improves diverse text-to-image models; even on the well-optimized Qwen-Image, it significantly yields average gains of 4% in structural fidelity and 8.7% in semantic alignment for Chinese text rendering, establishing a new state-of-the-art in high-fidelity VTR. Our work fills a gap in VTR optimization, providing a foundational step towards reliable and structural faithful visual text generation.

---

## 论文详细总结（自动生成）

## 论文总结：TextPecker

### 1. 核心问题与整体含义
- **研究背景**：视觉文本渲染（VTR）是文生图生成中的关键难题，现有先进生成模型仍常产生扭曲、模糊、错位、缺笔/多笔等结构异常文本。
- **核心问题**：作者发现当前主流 MLLM 与专用 OCR 模型普遍**无法感知细粒度结构异常**，表现为：
  - **误读/幻觉修正**：过度依赖语言先验，把结构错误文本“纠正”为语义合理文本；
  - **忽视低置信区域**：对模糊、扭曲文本直接忽略或判为不存在。
- **整体含义**：这导致 VTR 评估不可靠、RL 奖励信号噪声大，成为 VTR 评估与基于 RL 的优化中的关键瓶颈。论文提出 TextPecker，试图把“结构异常感知”引入奖励建模，提升生成文本的结构忠实度与语义对齐。

### 2. 方法论
- **核心思想**：提出可插拔的**结构异常感知 RL 策略**，用结构感知的复合奖励替代传统 OCR 字符串奖励，联合优化语义对齐与结构质量。
- **奖励函数**：
  - **结构质量分数 SQ**：  
    `SQ = clip(1 - ω·Na/NP, 0, 1)`，其中 `Na` 为被判定结构异常的字符数，`NP` 为生成文本总字符数，`ω>1` 用于放大稀有但严重的结构错误惩罚；训练时 `ω=5`，评估时 `ω=1`。
  - **语义对齐分数 SE**：基于词级 Hungarian 最优匹配与归一化编辑距离，并惩罚未匹配词：  
    `SE = 1 - [ΣNED(ti,pj) + Penalty(T,P,M)] / max(|T|,|P|)`。
  - **复合奖励**：`R = wE·SE + wQ·SQ`，`wE + wQ = 1`，实验中取 `wE=wQ=0.5`。
- **结构感知数据构建**：
  1. **文本丰富图像生成**：英文使用 TextAtlas5M、Lex-10k 等提示，多模型生成；中文从 WanJuan1.0 采样语料，并用 Qwen3-235B-A22B 生成字体风格描述。
  2. **字符级结构异常标注**：OCR 初标 + 人工修正，用特殊标记标注结构异常字符；严重粘连词使用占位符。
  3. **笔画编辑合成增强**：将汉字表示为笔画序列和采样点，定义**笔画删除、笔画交换、笔画插入**三种操作，基于 SynthTIGER 渲染合成文本图像。
- **RL 流程**：采用 Flow-GRPO，将 flow-matching 确定性过程转为随机微分方程；对每个 prompt 采样多个候选输出，经结构感知识别器提取文本与异常标记，计算复合奖励，组内归一化得到相对优势，再优化策略并约束与参考模型 KL 距离。
- **识别器基座**：Qwen3-VL-8B 与 InternVL3-8B，进行全监督微调。

### 3. 实验设计
- **数据集/场景**：
  - 自建结构异常识别数据集：约 **1.4M** 样本，含人工标注与合成异常/正常文本，提供 box 级和 image 级标注。
  - VTR 评估基准：OneIG-Bench、CVTG-2K、LongText-Bench，并整合为 **GenTextEval**，含 **314 条英文 prompt、417 条中文 prompt**。
- **任务与指标**：
  - **TSAP**：文本结构异常感知，报告 Precision/Recall/F1，容差 `δ=0.7`；
  - **CTR**：规范文本识别，报告 Recall 与 NED；
  - VTR 优化报告结构质量 `Qua.` 与语义对齐 `Sem.`。
- **对比方法**：
  - OCR 专家模型：PPOCRv5、GOT-OCR-2.0、MonkeyOCR；
  - MLLM：Gemini-2.5-Pro、Doubao-Seed-1.6、Doubao-Seed-1.6-think、GPT-5、Qwen3-VL-8B、InternVL3-8B；
  - RL 基线：原始生成模型、OCR 奖励基线、TextPecker 奖励。
- **生成模型**：SD3.5-M、Flux.1[dev]、Qwen-Image；英文覆盖三者，中文 RL 主要展示 Qwen-Image。

### 4. 资源与算力
- 文中明确：识别器训练与 VTR 优化均在 **32 张 NVIDIA H20 GPU** 上完成。
- 训练细节：识别器 SFT 使用 batch size 2、梯度累积 32、学习率 `5e-6`、warm-up 0.05、训练 2 epochs。
- **未明确说明**：总训练时长、各模型具体 GPU 分配、RL 阶段迭代步数/耗时、能耗等。

### 5. 实验数量与充分性
- 实验组数较多，至少包括：
  - 中英文 TSAP/CTR 主实验，覆盖 OCR 与 MLLM 多类基线；
  - 3 个生成模型 × 4 个 benchmark 的 RL 对比；
  - 数据组成消融：2 个基座模型 × 3 种数据设置；
  - 奖励组件消融：Pair-wise Matching、SQ、OCR/TextPecker 识别器逐步组合；
  - 定性对比与多模型可视化。
- **充分性**：主实验覆盖中英文、图像级/框级、识别与生成优化，整体较全面；但附录未在给定文本中，无法核验全部补充实验。
- **公平性**：RL 对比使用同一评估器计算指标，并与 OCR 奖励基线对照，具有可比性；但所有指标由 TextPecker 自身评估，存在“自评估”偏置风险。文中也出现局部指标矛盾，如 SD3.5-M 在 CVTG-2K 上平均词准确率提升但 Sem. 下降，说明评估器与指标敏感性仍需谨慎解读。

### 6. 主要结论与发现
- 现有 OCR 模型和 MLLM 在 TSAP 上接近失败，框级识别尤其弱；结构异常感知是 VTR 评估与 RL 优化的关键缺口。
- TextPecker 识别器显著提升 TSAP 与 CTR：英文/中文 TSAP F1 可达约 **0.86–0.93**，CTR NED 显著降低。
- TextPecker 奖励在多个生成模型和基准上稳定提升：
  - Flux.1[dev] 英文相对基座提升约 **+38.3% Sem.、+31.6% Qua.**；
  - Qwen-Image 中文渲染相对原 SOTA 提升约 **+4% 结构保真、+8.7% 语义对齐**；
  - 相对 OCR 奖励基线，Qwen-Image 中文 `Qua.` 提升约 +2.0%、`Sem.` 提升约 +2.3%。
- 定性结果显示：TextPecker 优化后文本更清晰、对齐更好、离题字符串更少，尤其在密集小字和段落渲染中改善明显。

### 7. 优点
- **问题定位准确**：明确指出 OCR/MLLM 的“结构盲”是 VTR 评估与 RL 奖励的共同瓶颈，视角有价值。
- **方法可插拔**：奖励策略不依赖特定生成架构，可接入 Flow-GRPO 等 RL 框架。
- **奖励设计细粒度**：同时建模字符级结构异常与词级语义对齐，并惩罚未匹配词，较传统编辑距离更全面。
- **数据构建有特色**：人工标注 + 笔画编辑合成引擎，缓解结构异常标注稀缺，尤其针对中文二维字形复杂性。
- **实验较系统**：覆盖识别评估、RL 优化、多模型、多基准、消融与定性分析。

### 8. 不足与局限
- **评估自偏置风险**：VTR 指标与奖励均依赖 TextPecker 识别器，可能高估自身奖励优化效果；需更多独立人工评估或第三方评估验证。
- **人工标注主观性**：结构异常定义和字符级标注依赖人工判断，存在一致性、成本与可扩展性问题。
- **合成数据域差距**：笔画编辑合成虽扩展覆盖，但与真实生成伪影分布可能不一致；中文笔画数据与渲染引擎也限制异常类型覆盖。
- **实验覆盖限制**：中文 RL 优化主要展示 Qwen-Image，其他生成模型中文效果证据较少；部分补充实验在附录，给定文本无法核验。
- **奖励超参敏感性**：`ω`、`wE/wQ` 固定为 5 和 0.5，缺少充分敏感性分析；存在奖励黑客或过度惩罚风险。
- **异常粒度有限**：主要关注字符级结构异常，对行级布局、排版美学、阅读顺序、遮挡等更复杂结构问题覆盖有限。
- **资源报告不完整**：仅报告 GPU 型号与数量，未给出训练时长、迭代成本与能耗。

（完）

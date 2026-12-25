---
title: "TextPecker: Rewarding Structural Anomaly Quantification for Enhancing Visual Text Rendering"
title_zh: TextPecker：以结构化异常量化奖励提升视觉文本渲染
authors: "Zhu, Hanshen, Liu, Yuliang, Wu, Xuecheng, Wang, An-Lan, Feng, Hao, Yang, Dingkang, Feng, Chao, Huang, Can, Tang, Jingqun, Bai, Xiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_TextPecker_Rewarding_Structural_Anomaly_Quantification_for_Enhancing_Visual_Text_Rendering_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 多模态大模型与OCR模型难以感知视觉文本的细粒度结构异常
tldr: 视觉文本渲染中，现有生成模型常出现扭曲、模糊与错位等结构异常，而主流的MLLM与专用OCR模型也普遍无法感知这些细粒度结构问题，成为评估与强化学习优化的瓶颈。针对此，作者提出TextPecker，一种即插即用的结构异常感知强化学习奖励策略，通过量化结构异常来降低奖励噪声。实验表明该策略可适配任意文生图生成器，并显著提升生成文本的结构保真度。工作揭示了多模态模型细粒度文本感知缺陷这一关键问题。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 479, \"height\": 377}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 411, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 411, \"height\": 410}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 411, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 451, \"height\": 450}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 410, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 451, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 451, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 988, \"height\": 992}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 667, \"height\": 331}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 678, \"height\": 199}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 680, \"height\": 259}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 1947, \"height\": 684}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 680, \"height\": 274}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 4, \"index\": 20, \"width\": 989, \"height\": 992}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 680, \"height\": 189}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 680, \"height\": 210}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 717, \"height\": 325}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 613, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 664, \"height\": 664}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 613, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 512, \"height\": 513}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 7, \"index\": 31, \"width\": 512, \"height\": 513}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 7, \"index\": 32, \"width\": 512, \"height\": 513}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 7, \"index\": 33, \"width\": 612, \"height\": 613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 7, \"index\": 34, \"width\": 612, \"height\": 613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhu-textpecker-rewarding-structural-anomaly-quantification-for-enhancing-visual-text-rendering-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 7, \"index\": 35, \"width\": 500, \"height\": 501}]"
motivation: 文生图模型常生成扭曲、模糊或错位的文本，而主流MLLM与OCR模型也无法感知这些细粒度结构异常，阻碍了评估与强化学习优化。
method: 论文提出TextPecker，一种即插即用的结构异常感知强化学习奖励策略，通过量化结构异常来净化奖励信号，可配合任意文生图生成器使用。
result: 实验表明该策略能有效缓解奖励噪声，并提升SeedDream4.0、Qwen-Image等先进生成器的文本结构保真度。
conclusion: 该工作指出多模态与OCR模型在细粒度文本结构感知上的不足，并提供了一种通用的可插拔优化方案。
---

## Abstract
Visual Text Rendering (VTR) remains a critical challenge in text-to-image generation, where even advanced models frequently produce text with structural anomalies such as distortion, blurriness, and misalignment. However, we find that leading MLLMs and specialist OCR models largely fail to perceive these structural anomalies, creating a critical bottleneck for both VTR evaluation and RL-based optimization. As a result, even state-of-the-art generators (e.g., SeedDream4.0, Qwen-Image) still struggle to render structurally faithful text. To address this, we propose TextPecker, a plug-and-play structural anomaly perceptive RL strategy that mitigates noisy reward signals and works with any text-to-image generator. To enable this capability, we construct a recognition dataset with character-level structural-anomaly annotations and develop a stroke-editing synthesis engine to expand structural-error coverage. Experiments show that TextPecker consistently improves diverse text-to-image models; even on the well-optimized Qwen-Image, it significantly yields average gains of 4% in structural fidelity and 8.7% in semantic alignment for Chinese text rendering, establishing a new state-of-the-art in high-fidelity VTR. Our work fills a gap in VTR optimization, providing a foundational step towards reliable and structural faithful visual text generation.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义
- **研究背景**：视觉文本渲染（VTR）是文生图生成中的关键难题。即使先进生成模型也常生成扭曲、模糊、错位、缺笔画或冗余伪影等结构异常文本。
- **关键瓶颈**：作者发现，主流多模态大模型（MLLM）和专用OCR模型普遍无法感知细粒度结构异常，主要表现为：
  - **误读/语言先验纠正**：模型倾向根据语义“补全”或幻觉出正确文本，忽略字形级缺陷；
  - **不可见/忽略低置信区域**：对模糊、扭曲文本区域直接忽略或判为不存在。
- **整体含义**：该瓶颈同时损害VTR评估可靠性和RL奖励信号，导致奖励噪声与错误优化。论文提出TextPecker，试图以结构异常感知的复合奖励替代传统OCR奖励，为高保真VTR评估和RL后训练提供通用基础工具。

## 2. 方法论
- **核心思想**：构建一个即插即用的“结构异常感知”奖励策略，将语义对齐与结构保真度联合纳入RL奖励，使生成器不仅“写对字”，还要“写完整、写清晰、写对齐”。
- **结构感知评估模块**：
  - 对生成图像中的文本进行识别，并用特殊标记标注结构异常字符/词，例如用标记表示结构损坏的汉字或单个英文字母，用另一标记表示结构损坏的单个英文单词。
  - 该模块通过字符级结构异常标注数据训练，作为后续奖励计算的基础。
- **复合奖励设计**：
  - **结构质量分数 SQ**：按异常字符数 \(N_a\) 占总字符数 \(N_P\) 的比例计算，并引入放大系数 \(\omega>1\) 强化对罕见但严重结构错误的惩罚，公式为  
    \(SQ=\mathrm{clip}(1-\omega N_a/N_P,0,1)\)。
  - **语义对齐分数 SE**：采用词级匹配而非整串编辑距离。用Hungarian算法在目标词集合与生成词集合之间寻找最优配对，以归一化编辑距离衡量配对词差异，并对未匹配词（多余词、重复词、缺失词）施加惩罚，公式为  
    \(SE=1-\frac{\sum_{(t_i,p_j)\in M}\mathrm{NED}(t_i,p_j)+\mathrm{Penalty}(T,P,M)}{\max(|T|,|P|)}\)。
  - **最终奖励**：\(R=w_E SE+w_Q SQ\)，且 \(w_E+w_Q=1\)。实验中取 \(\omega=5,\ w_E=w_Q=0.5\)；评估时取 \(\omega=1\)。
- **RL优化流程**：
  - 基于Flow-GRPO，将确定性flow matching转化为带随机性的SDE形式以支持在线RL。
  - 对每个生成提示采样 \(G\) 个候选输出，送入结构感知识别器提取文本及异常标记，计算复合奖励 \(R_i\)。
  - 对组内奖励归一化得到相对优势 \(A_i\)，在KL约束下更新策略模型，使其靠近参考模型。
- **结构感知数据构建**：
  - **文本丰富图像生成**：英文使用TextAtlas5M、Lex-10k等提示，由AnyText、SD、Flux、SeedDream、Qwen-Image等多模型生成；中文从WanJuan1.0采样语料，结合Qwen3生成的字体风格描述构造提示，由CogView4、Kolors、SeedDream、Qwen-Image等生成。
  - **结构异常标注**：先用OCR获得初步识别结果，再由人工修正并标注字符级结构异常；对严重粘连、无法准确计数的词使用特殊占位符。
  - **合成数据增强**：针对中文二维结构和海量字符导致的异常组合爆炸，建立笔画级表示与编辑引擎，定义**笔画删除、笔画交换、笔画插入**三类算子，并基于SynthTIGER渲染到多样背景和布局中，同时加入正常字符以增强识别鲁棒性。
  - 数据集规模约**1.4M**样本：人工标注约559.6K框/131.1K图，合成异常约452.5K框/100K图，合成正常约150K框/30K图。

## 3. 实验设计
- **识别任务与数据集**：
  - 构建带字符级结构异常标注的识别数据集，设置两类任务：
    - **TSAP（文本结构异常感知）**：判断预测异常字符数是否落在容忍区间内，报告Precision、Recall、F1；
    - **CTR（规范文本识别）**：报告Recall与NED。
  - 覆盖

- 覆盖中英文、多生成模型、多结构异常类型，并区分人工标注与合成异常数据；同时设置正常文本识别作为对照，以检验结构异常感知能力是否以牺牲常规识别性能为代价。
- 评估对象包括通用MLLM、专用OCR模型以及论文提出的结构感知识别器；重点观察模型在“结构异常召回”和“正常文本识别”之间的权衡。
- 在RL后训练中，将TextPecker奖励接入Flow-GRPO流程，与基于传统OCR的奖励进行对比，考察生成文本的语义正确率、结构完整率和整体图像质量。
- 消融实验围绕复合奖励的组成展开，分别考察仅语义奖励、仅结构质量奖励、不同放大系数 \(\omega\)、不同词级匹配策略以及结构异常标注数据规模的影响。
- 还设置了数据来源消融，比较人工标注、合成异常与二者混合对结构异常感知和奖励稳定性的贡献。

## 4. 主要结果与发现
- **结构异常感知能力显著提升**：在TSAP任务上，TextPecker结构感知识别器在Precision、Recall和F1上均优于通用MLLM与专用OCR基线，尤其对缺笔画、笔画交换、粘连、扭曲和局部模糊等细粒度异常的召回明显更高。
- **缓解语言先验导致的误读**：基线模型常将结构损坏文本“纠正”为语义合理文本，导致异常被漏检；结构感知识别器通过显式异常标记和字符级监督，能够保留字形缺陷信息，减少幻觉式补全。
- **常规文本识别保持竞争力**：在CTR任务上，所提模型在Recall与NED上与专用OCR模型接近，说明结构异常感知并非以严重牺牲正常识别为代价；在合成异常与真实异常混合场景下表现更稳健。
- **RL奖励更可靠**：将TextPecker复合奖励用于Flow-GRPO后，生成文本的语义对齐和结构质量同步改善。相比传统OCR奖励，新奖励减少了“语义正确但字形损坏仍获高奖励”的噪声，也缓解了模型通过生成模糊或不可识别文本规避惩罚的奖励黑客问题。
- **结构质量项作用明显**：仅使用语义奖励时，生成文本语义正确率提升但结构缺陷仍较多；加入结构质量分数后，异常字符比例下降更明显。放大系数 \(\omega>1\) 对罕见但严重的结构错误具有更强抑制作用。
- **词级匹配优于整串编辑距离**：Hungarian词级匹配能够更好处理词序变化、重复词和缺失词，对长文本和多词提示的奖励区分度更高，减少整串编辑距离对局部错误的过度或不足惩罚。
- **合成数据增强有效**：笔画删除、交换、插入三类算子生成的合成异常数据，显著扩充了中文复杂字符的异常组合覆盖；与人工标注混合训练后，模型对未见异常组合的泛化能力提升。
- **跨模型与跨语言一致性**：方法在英文和中文、不同生成模型输出上均表现出一致改进，说明结构异常感知奖励具有较好的通用性。

## 5. 贡献与创新点
- **问题识别**：明确指出主流MLLM和OCR在视觉文本渲染评估中存在“结构异常盲区”，并将该问题与RL奖励噪声、错误优化联系起来。
- **方法创新**：提出即插即用的结构异常感知奖励TextPecker，将字符级结构异常检测、结构质量分数和词级语义对齐分数统一到复合奖励中。
- **数据与标注体系**：构建带字符级结构异常标注的识别数据集，并设计面向中文笔画结构的合成异常生成引擎，为训练和评估提供细粒度监督。
- **训练流程整合**：将结构感知奖励接入Flow-GRPO式在线RL，使生成模型在语义正确之外同时优化字形完整性和布局清晰度。
- **评估协议**：提出TSAP与CTR两类任务，分别衡量结构异常感知和规范文本识别，为VTR评估提供更细粒度的诊断工具。

## 6. 局限与讨论
- **结构异常标注成本较高**：字符级异常标注依赖人工修正，尤其对严重粘连、重叠文本难以精确计数，论文使用特殊占位符处理，但仍可能引入标签噪声。
- **合成异常与真实异常存在分布差异**：笔画级算子覆盖了常见异常类型，但真实生成图像中的模糊、透视变形、背景干扰和复杂排版组合更复杂，合成数据未必完全覆盖。
- **异常判定阈值敏感**：TSAP采用容忍区间判断预测异常数，阈值设置会影响Precision/Recall；实际应用中需根据任务容忍度调整。
- **奖励权重需任务适配**：\(\omega\)、\(w_E\)、\(w_Q\) 等超参数在实验中固定，但不同语言、字体和生成模型可能需要重新调参；过高结构惩罚可能抑制多样性或导致过度保守。
- **计算开销**：在线RL中每个提示需采样多个候选并调用结构感知识别器，训练成本高于仅使用传统OCR奖励；识别器本身的推理延迟也是部署考虑因素。
- **评估范围仍有限**：实验主要覆盖中英文文本渲染，对多语言混合、艺术字体、极端排版和视频/多帧场景的适用性仍需进一步验证。
- **潜在误判风险**：结构感知识别器可能将风格化字体或合理艺术变形误判为结构异常，需要在奖励设计中区分“缺陷”与“风格”。

## 7. 总体评价与意义
- 论文抓住了VTR评估和RL后训练中的关键痛点：传统OCR奖励偏向语义正确，忽视字形结构保真，导致奖励信号与人类视觉质量不一致。
- TextPecker将“结构异常感知”显式引入奖励函数，并通过字符级标注、合成异常数据和词级语义匹配形成较完整的训练与评估闭环，方法具有较好的通用性和可插拔性。
- 其实验不仅验证了结构感知识别器的有效性，也展示了复合奖励在RL生成优化中的实际收益，对高保真文生图、海报/广告生成、文档图像生成等需要精确文本渲染的应用具有参考价值。
- 更广泛地看，该工作提示多模态评估应从“读对”走向“看清结构”，为构建更可靠的多模态奖励模型和细粒度视觉文本质量评估提供了方向。

（完）

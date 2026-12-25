---
title: Predictive Regularization Against Visual Representation Degradation in Multimodal Large Language Models
title_zh: 用预测正则化抑制多模态大模型中的视觉表征退化
authors: "Wang, Enguang, Wang, Qiang, Wu, Yuanchen, Yan, Ke, Yuan, Xinbin, Ding, Shouhong, Liu, Xialei, Cheng, Ming-Ming"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Predictive_Regularization_Against_Visual_Representation_Degradation_in_Multimodal_Large_Language_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 诊断多模态大模型中视觉表征退化导致的感知缺陷
tldr: 多模态大模型在视觉语言任务上表现优异，但其语言驱动的训练对内部视觉基础能力的损害尚不清楚。作者通过诊断分析发现普遍存在视觉表征退化：相比初始视觉特征，语言模型中层的视觉表征在全局功能与补丁结构上同时退化，并将其归因于单一文本生成目标下的视觉牺牲。为此提出预测正则化方法，约束中层表征保持视觉保真度。实验表明该方法缓解了退化并提升视觉任务表现，强调了鲁棒多模态模型需兼顾视觉与语言能力。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-predictive-regularization-against-visual-representation-degradation-in-multimodal-large-language-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 1869, \"height\": 1385}]"
motivation: 语言驱动的训练可能牺牲多模态大模型内部的视觉基础能力，该代价尚未被量化。
method: 诊断中层视觉表征的全局与补丁结构退化，并提出预测正则化约束视觉保真度。
result: 揭示视觉表征退化现象并证明正则化能缓解退化、提升视觉任务表现。
conclusion: 鲁棒多模态模型需同时保持视觉保真与文本生成能力。
---

## Abstract
While Multimodal Large Language Models (MLLMs) excel at vision-language tasks, the cost of their language-driven training on internal visual foundational competence remains unclear. In this paper, we conduct a detailed diagnostic analysis to unveil a pervasive issue: visual representation degradation in MLLMs. Specifically, we find that compared to the initial visual features, the visual representation in the middle layers of LLM exhibits both a degradation in global function and patch structure. We attribute this phenomenon to a visual sacrifice driven by the singular text-generation objective, where the model compromises its visual fidelity to optimize for answer generation. We argue that a robust MLLM requires both strong cross-modal reasoning and core visual competence, and propose Predictive Regularization (PRe) to force degraded intermediate features to predict initial visual features, thereby maintaining the inherent visual attributes of the MLLM's internal representations. Extensive experiments confirm that mitigating this visual degradation effectively boosts vision-language performance, underscoring the critical importance of fostering robust internal visual representations within MLLMs for comprehensive multimodal understanding.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
诊断多模态大模型中视觉表征退化导致的感知缺陷。

### 2. 核心内容
多模态大模型在视觉语言任务上表现优异，但其语言驱动的训练对内部视觉基础能力的损害尚不清楚。作者通过诊断分析发现普遍存在视觉表征退化：相比初始视觉特征，语言模型中层的视觉表征在全局功能与补丁结构上同时退化，并将其归因于单一文本生成目标下的视觉牺牲。为此提出预测正则化方法，约束中层表征保持视觉保真度。实验表明该方法缓解了退化并提升视觉任务表现，强调了鲁棒多模态模型需兼顾视觉与语言能力。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Predictive_Regularization_Against_Visual_Representation_Degradation_in_Multimodal_Large_Language_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Predictive_Regularization_Against_Visual_Representation_Degradation_in_Multimodal_Large_Language_CVPR_2026_paper.html)

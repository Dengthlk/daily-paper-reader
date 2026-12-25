---
title: "b-CLIP: Text-Conditioned Contrastive Learning for Multi-Granular Vision-Language Alignment"
title_zh: b-CLIP：文本条件对比学习的多粒度视觉-语言对齐
authors: "Zohra, Fatimah, Zhao, Chen, Itani, Hani, Ghanem, Bernard"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zohra_b-CLIP_Text-Conditioned_Contrastive_Learning_for_Multi-Granular_Vision-Language_Alignment_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 面向细粒度区域理解的多粒度视觉-语言对齐
tldr: CLIP虽在零样本图文检索上表现优异，但只做全局对齐，即使使用长描述微调仍在细粒度任务上落后。本文提出b-CLIP多粒度文本条件对比学习框架，对完整描述、句子与短语等不同文本粒度分别用交叉注意力动态池化图像块，并设计上下文对比对齐损失处理层级间的语义重叠。实验表明该框架在细粒度视觉-语言任务上取得更好的区域级对齐效果，为多粒度视觉感知提供了通用表征基础。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zohra-b-clip-text-conditioned-contrastive-learning-for-multi-granular-vision-language-alignment-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 1724, \"height\": 892}]"
motivation: CLIP仅对齐全局图文表征，在细粒度区域级任务上性能落后，难以刻画层级语义。
method: 提出b-CLIP，用交叉注意力按文本粒度动态池化图像块，并设计上下文对比对齐损失。
result: 在多种文本粒度上实现图像区域与短语、句子的层级对齐，细粒度任务表现提升。
conclusion: 为细粒度视觉-语言对齐提供可迁移的多粒度对比学习框架。
---

## Abstract
CLIP achieves strong zero-shot image-text retrieval by aligning global vision and text representations, yet it falls behind on fine-grained tasks even when fine-tuned on long, detailed captions. In this work, we propose b-CLIP, a multi-granular text-conditioned contrastive learning framework designed to achieve hierarchical alignment between multiple textual granularities--from full captions to sentences and phrases--and their corresponding visual regions. For each level of granularity, b-CLIP uses cross-attention to dynamically pool image patches into contextualized visual embeddings. To address the semantic overlap inherent in this hierarchy, we introduce the b-Contextualized Contrastive Alignment Loss (b-CAL), which parameterizes the trade-off between query-specific matching and intra-image contextualization under both Cross-Entropy and Binary Cross-Entropy formulations. Through extensive experiments, we demonstrate that b-CLIP significantly improves dense alignment, achieving 91.8% T2I 92.3% I2T at R@1 on Urban1K and 30.9% on FG-OVD (Hard), setting state-of-the-art among methods trained without hard negatives. b-CLIP establishes a robust, adaptive baseline for dense vision-language correspondence. The code and models are released at \href https://github.com/fzohra/B-CLIP https://github.com/fzohra/B-CLIP .

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向细粒度区域理解的多粒度视觉-语言对齐。

### 2. 核心内容
CLIP虽在零样本图文检索上表现优异，但只做全局对齐，即使使用长描述微调仍在细粒度任务上落后。本文提出b-CLIP多粒度文本条件对比学习框架，对完整描述、句子与短语等不同文本粒度分别用交叉注意力动态池化图像块，并设计上下文对比对齐损失处理层级间的语义重叠。实验表明该框架在细粒度视觉-语言任务上取得更好的区域级对齐效果，为多粒度视觉感知提供了通用表征基础。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Zohra_b-CLIP_Text-Conditioned_Contrastive_Learning_for_Multi-Granular_Vision-Language_Alignment_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Zohra_b-CLIP_Text-Conditioned_Contrastive_Learning_for_Multi-Granular_Vision-Language_Alignment_CVPR_2026_paper.html)

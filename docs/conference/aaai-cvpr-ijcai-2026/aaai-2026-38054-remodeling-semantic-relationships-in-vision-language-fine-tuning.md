---
title: Remodeling Semantic Relationships in Vision-Language Fine-Tuning
title_zh: 重塑视觉-语言微调中的语义关系
authors: "Xiangyang Wu, Liu Liu, Baosheng Yu, Jiayan Qiu, Zhenwei Shi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38054/42016"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 利用语义关系改进视觉与语言的对齐和融合，属于跨模态信息融合范畴
tldr: 现有视觉语言微调方法在对齐视觉与语言时忽视了文本上下文所揭示的图像内部语义关系，导致性能受限。本文提出一种基于语义与关系的对齐融合方法，先从多个视觉编码器提取多层次语义特征，再学习将视觉特征投影并按关系分组，最后融合视觉特征与文本语义。实验表明该方法能同时改善多模态对齐与融合效果，为跨模态信息融合提供了新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有视觉语言微调在对齐视觉与语言时忽视文本上下文所揭示的图像内部语义关系，导致性能次优。
method: 从多个视觉编码器提取多层次语义特征，学习将视觉特征投影并按关系分组，再融合视觉与文本语义。
result: 实验表明该方法在语义与关系两个层面同时改善了多模态对齐与融合效果。
conclusion: 为跨模态对齐与信息融合提供了一种利用语义关系的微调范式。
---

## Abstract
Vision-language fine-tuning has emerged as an efficient paradigm for constructing multimodal foundation models. While textual context often highlights semantic relationships within an image, existing fine-tuning methods typically overlook this information when aligning vision and language, thus leading to suboptimal performance. Toward solving this problem, we propose a method that can improve multimodal alignment and fusion based on both semantics and relationships.Specifically, we first extract multilevel semantic features from different vision encoder to capture more visual cues of the relationships. Then, we learn to project the vision features to group related semantics, among which are more likely to have relationships. Finally, we fuse the visual features with the textual by using inheritable cross-attention, where we globally remove the redundant visual relationships by discarding visual-language feature pairs with low correlation. We evaluate our proposed method on eight foundation models and two downstream tasks, visual question answering and image captioning, and show that it  outperforms all existing methods.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用语义关系改进视觉与语言的对齐和融合，属于跨模态信息融合范畴。

### 2. 核心内容
现有视觉语言微调方法在对齐视觉与语言时忽视了文本上下文所揭示的图像内部语义关系，导致性能受限。本文提出一种基于语义与关系的对齐融合方法，先从多个视觉编码器提取多层次语义特征，再学习将视觉特征投影并按关系分组，最后融合视觉特征与文本语义。实验表明该方法能同时改善多模态对齐与融合效果，为跨模态信息融合提供了新思路。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/38054](https://ojs.aaai.org/index.php/AAAI/article/view/38054)

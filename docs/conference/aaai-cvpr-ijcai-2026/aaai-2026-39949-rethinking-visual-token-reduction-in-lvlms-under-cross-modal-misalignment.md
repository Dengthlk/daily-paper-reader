---
title: Rethinking Visual Token Reduction in LVLMs Under Cross-Modal Misalignment
title_zh: 重新审视跨模态错位下的LVLM视觉token缩减
authors: "Rui Xu, Yunke Wang, Yong Luo, Bo Du"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39949/43910"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 跨模态错位下的视觉token缩减
tldr: 大型视觉语言模型以稠密patch级视觉token编码图像，视觉token数量远超文本造成巨大计算开销，而现有缩减方法多依赖文本条件交互判断视觉token重要性。本文重新审视这一假设，揭示出因果、语义与空间三种跨模态错位形式，说明文本并不能可靠反映视觉token的重要性。作者据此提出对错位更鲁棒的视觉token缩减策略，在降低计算量的同时保持性能。该工作为高效LVLM的视觉token压缩与跨模态路由提供了新视角。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉token数量远超文本带来巨大开销，而文本条件式的缩减方法隐含假设文本能可靠反映视觉token重要性。
method: 揭示因果、语义与空间三种跨模态错位形式，并据此设计对错位更鲁棒的视觉token缩减策略。
result: 分析表明这些错位削弱了文本引导的重要性估计，改进后的缩减方法在降计算的同时保持性能。
conclusion: 强调跨模态对齐对视觉token压缩的关键作用，为高效LVLM与跨模态路由提供新设计准则。
---

## Abstract
Large Vision-Language Models (LVLMs) encode visual inputs as dense sequences of patch-level tokens to capture fine-grained semantics. These visual tokens often outnumber their textual counterparts by a large margin, leading to substantial computational overhead and limiting the scalability of LVLMs in practice. Previous efforts have explored visual token reduction either prior to or within the large language models (LLMs). However, most in-LLM reduction approaches rely on text-conditioned interactions, implicitly assuming that textual tokens can reliably capture the importance of visual tokens. In this work, we revisit this assumption and reveal causal, semantic, and spatial forms of cross-modal misalignment. These misalignments undermine the effectiveness of text-guided visual token reduction. To address this, we introduce VisionDrop, a training-free, visual-only pruning framework that selects informative visual tokens based on intra-modal (visual-to-visual) attention, without relying on textual signals. To further suppress redundancy throughout the model hierarchy, we treat the visual encoder and the LLM as a unified system and design a progressive pruning pipeline. Our method performs dominant token selection and lightweight contextual merging at multiple stages, enabling fine-grained visual information to be retained even under aggressive token budgets. Extensive experiments across diverse benchmarks show that VisionDrop achieves consistent improvements over existing approaches, despite requiring no additional training or complex modifications. Notably, when integrated with LLaVA-NeXT-7B, VisionDrop achieves a 2.7x reduction in inference latency and 6x in FLOPs, while retaining 95.71% of the original performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
跨模态错位下的视觉token缩减。

### 2. 核心内容
大型视觉语言模型以稠密patch级视觉token编码图像，视觉token数量远超文本造成巨大计算开销，而现有缩减方法多依赖文本条件交互判断视觉token重要性。本文重新审视这一假设，揭示出因果、语义与空间三种跨模态错位形式，说明文本并不能可靠反映视觉token的重要性。作者据此提出对错位更鲁棒的视觉token缩减策略，在降低计算量的同时保持性能。该工作为高效LVLM的视觉token压缩与跨模态路由提供了新视角。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39949](https://ojs.aaai.org/index.php/AAAI/article/view/39949)

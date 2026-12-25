---
title: Rethinking Visual Token Reduction in LVLMs Under Cross-Modal Misalignment
title_zh: 重新审视跨模态错位下的LVLM视觉Token削减
authors: "Rui Xu, Yunke Wang, Yong Luo, Bo Du"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39949/43910"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 从跨模态错位角度重新审视视觉Token削减
tldr: 该文针对LVLM中视觉Token数量远超文本Token带来的计算开销，指出现有模型内削减方法依赖文本条件交互、隐含假设文本能可靠反映视觉重要性。作者揭示因果、语义与空间三类跨模态错位现象，说明这些错位会削弱文本引导的Token筛选效果。基于此提出改进的视觉Token削减策略，在多项基准上兼顾效率与细粒度理解，为大视觉语言模型的可扩展推理提供了修正性方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有视觉Token削减方法假设文本能可靠指示视觉重要性，忽视跨模态错位问题。
method: 揭示因果、语义与空间三类跨模态错位，并据此设计更稳健的视觉Token削减策略。
result: 实验表明修正后的削减方式在保持效率的同时缓解了细粒度信息损失。
conclusion: 该研究提示跨模态对齐质量是视觉Token压缩能否奏效的关键前提。
---

## Abstract
Large Vision-Language Models (LVLMs) encode visual inputs as dense sequences of patch-level tokens to capture fine-grained semantics. These visual tokens often outnumber their textual counterparts by a large margin, leading to substantial computational overhead and limiting the scalability of LVLMs in practice. Previous efforts have explored visual token reduction either prior to or within the large language models (LLMs). However, most in-LLM reduction approaches rely on text-conditioned interactions, implicitly assuming that textual tokens can reliably capture the importance of visual tokens. In this work, we revisit this assumption and reveal causal, semantic, and spatial forms of cross-modal misalignment. These misalignments undermine the effectiveness of text-guided visual token reduction. To address this, we introduce VisionDrop, a training-free, visual-only pruning framework that selects informative visual tokens based on intra-modal (visual-to-visual) attention, without relying on textual signals. To further suppress redundancy throughout the model hierarchy, we treat the visual encoder and the LLM as a unified system and design a progressive pruning pipeline. Our method performs dominant token selection and lightweight contextual merging at multiple stages, enabling fine-grained visual information to be retained even under aggressive token budgets. Extensive experiments across diverse benchmarks show that VisionDrop achieves consistent improvements over existing approaches, despite requiring no additional training or complex modifications. Notably, when integrated with LLaVA-NeXT-7B, VisionDrop achieves a 2.7x reduction in inference latency and 6x in FLOPs, while retaining 95.71% of the original performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
从跨模态错位角度重新审视视觉Token削减。

### 2. 核心内容
该文针对LVLM中视觉Token数量远超文本Token带来的计算开销，指出现有模型内削减方法依赖文本条件交互、隐含假设文本能可靠反映视觉重要性。作者揭示因果、语义与空间三类跨模态错位现象，说明这些错位会削弱文本引导的Token筛选效果。基于此提出改进的视觉Token削减策略，在多项基准上兼顾效率与细粒度理解，为大视觉语言模型的可扩展推理提供了修正性方案。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39949](https://ojs.aaai.org/index.php/AAAI/article/view/39949)

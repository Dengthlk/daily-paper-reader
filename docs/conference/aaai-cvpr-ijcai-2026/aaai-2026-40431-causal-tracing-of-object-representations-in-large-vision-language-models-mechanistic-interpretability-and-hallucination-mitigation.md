---
title: "Causal Tracing of Object Representations in Large Vision Language Models: Mechanistic Interpretability and Hallucination Mitigation"
title_zh: 大型视觉语言模型中物体表征的因果追踪：机制可解释性与幻觉缓解
authors: "Qiming Li, Zekai Ye, Xiaocheng Feng, Weihong Zhong, Weitao Ma, Xiachong Feng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40431/44392"
tags: ["query:mllm-percept"]
score: 10.0
evidence: 对视觉与文本 token、模型组件及全部层进行细粒度跨模态因果追踪
tldr: 现有大型视觉语言模型的机制可解释性分析不够全面，往往只覆盖部分 token、组件或层，难以指导幻觉缓解。本文提出细粒度跨模态因果追踪框架 FCCT，系统量化视觉与文本 token 在全部层和模型组件上对物体感知的因果效应。分析揭示了关键的跨模态信息路由路径，并据此实现幻觉缓解，为机制可解释性与忠实输出改进提供了可操作工具。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有大型视觉语言模型的机制可解释性分析覆盖不全，难以提供可操作的改进依据。
method: 提出细粒度跨模态因果追踪框架，系统量化视觉与文本 token 在各层各组件的因果效应。
result: 框架揭示了物体感知的跨模态因果路径，并支持有效的幻觉缓解。
conclusion: 该工作把机制可解释性分析转化为提升模型输出忠实性的实用手段。
---

## Abstract
Despite the remarkable advancements of Large Vision-Language Models (LVLMs), the mechanistic interpretability remains underexplored. Existing analyses are insufficiently comprehensive and lack examination covering visual and textual tokens, model components, and the full range of layers. This limitation restricts actionable insights to improve the faithfulness of model output and the development of downstream tasks, such as hallucination mitigation. To address this limitation, we introduce Fine-grained Cross-modal Causal Tracing (FCCT) framework, which systematically quantifies the causal effects on visual object perception. FCCT conducts fine-grained analysis covering the full range of visual and textual tokens, three core model components including multi-head self-attention (MHSA), feed-forward networks (FFNs), and hidden states, across all decoder layers. Our analysis is the first to demonstrate that MHSAs of the last token in middle layers play a critical role in aggregating cross-modal information, while FFNs exhibit a three-stage hierarchical progression for the storage and transfer of visual object representations. Building on these insights, we propose Intermediate Representation Injection (IRI), a training-free inference-time technique that reinforces visual object information flow by precisely intervening on cross-modal representations at specific components and layers, thereby enhancing perception and mitigating hallucination. Consistent improvements across five widely used benchmarks and LVLMs demonstrate IRI achieves state-of-the-art performance, while preserving inference speed and other foundational performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
对视觉与文本 token、模型组件及全部层进行细粒度跨模态因果追踪。

### 2. 核心内容
现有大型视觉语言模型的机制可解释性分析不够全面，往往只覆盖部分 token、组件或层，难以指导幻觉缓解。本文提出细粒度跨模态因果追踪框架 FCCT，系统量化视觉与文本 token 在全部层和模型组件上对物体感知的因果效应。分析揭示了关键的跨模态信息路由路径，并据此实现幻觉缓解，为机制可解释性与忠实输出改进提供了可操作工具。

### 3. 对应检索需求
activation patching and causal tracing for interpreting multimodal model behavior。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40431](https://ojs.aaai.org/index.php/AAAI/article/view/40431)

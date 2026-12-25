---
title: "Causal Tracing of Object Representations in Large Vision Language Models: Mechanistic Interpretability and Hallucination Mitigation"
title_zh: 大型视觉语言模型中物体表示的因果追踪：机制可解释性与幻觉缓解
authors: "Qiming Li, Zekai Ye, Xiaocheng Feng, Weihong Zhong, Weitao Ma, Xiachong Feng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40431/44392"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 对LVLM的视觉/文本词元、组件与全层进行细粒度跨模态因果追踪
tldr: 现有针对大型视觉语言模型的机制可解释性分析不够全面，缺少对视觉与文本词元、模型组件以及全部层级的系统考察，限制了幻觉缓解等下游应用。为此论文提出细粒度跨模态因果追踪框架FCCT，系统量化各词元与组件对视觉物体感知的因果效应。实验在全层范围内定位了关键因果路径，并基于这些可操作的洞见实现了物体幻觉的有效缓解。该工作为LVLM的因果解释与忠实性提升提供了完整分析工具。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: LVLM的机制可解释性研究尚不充分，缺乏覆盖视觉与文本词元、模型组件及全部层级的因果分析，难以指导幻觉缓解。
method: 论文提出细粒度跨模态因果追踪框架FCCT，系统量化不同词元、组件与层级对视觉物体感知的因果影响。
result: 全层范围的因果分析定位了关键的跨模态因果路径，并据此实现了对物体幻觉的有效缓解。
conclusion: 该框架提供了可操作的机制洞见，推动了LVLM忠实性提升与因果可解释性研究。
---

## Abstract
Despite the remarkable advancements of Large Vision-Language Models (LVLMs), the mechanistic interpretability remains underexplored. Existing analyses are insufficiently comprehensive and lack examination covering visual and textual tokens, model components, and the full range of layers. This limitation restricts actionable insights to improve the faithfulness of model output and the development of downstream tasks, such as hallucination mitigation. To address this limitation, we introduce Fine-grained Cross-modal Causal Tracing (FCCT) framework, which systematically quantifies the causal effects on visual object perception. FCCT conducts fine-grained analysis covering the full range of visual and textual tokens, three core model components including multi-head self-attention (MHSA), feed-forward networks (FFNs), and hidden states, across all decoder layers. Our analysis is the first to demonstrate that MHSAs of the last token in middle layers play a critical role in aggregating cross-modal information, while FFNs exhibit a three-stage hierarchical progression for the storage and transfer of visual object representations. Building on these insights, we propose Intermediate Representation Injection (IRI), a training-free inference-time technique that reinforces visual object information flow by precisely intervening on cross-modal representations at specific components and layers, thereby enhancing perception and mitigating hallucination. Consistent improvements across five widely used benchmarks and LVLMs demonstrate IRI achieves state-of-the-art performance, while preserving inference speed and other foundational performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
对LVLM的视觉/文本词元、组件与全层进行细粒度跨模态因果追踪。

### 2. 核心内容
现有针对大型视觉语言模型的机制可解释性分析不够全面，缺少对视觉与文本词元、模型组件以及全部层级的系统考察，限制了幻觉缓解等下游应用。为此论文提出细粒度跨模态因果追踪框架FCCT，系统量化各词元与组件对视觉物体感知的因果效应。实验在全层范围内定位了关键因果路径，并基于这些可操作的洞见实现了物体幻觉的有效缓解。该工作为LVLM的因果解释与忠实性提升提供了完整分析工具。

### 3. 对应检索需求
activation patching and causal tracing for interpreting multimodal model behavior。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40431](https://ojs.aaai.org/index.php/AAAI/article/view/40431)

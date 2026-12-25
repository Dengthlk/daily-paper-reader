---
title: Uncovering and Mitigating Transient Blindness in Multimodal Model Editing
title_zh: 揭示并缓解多模态模型编辑中的瞬态失明
authors: "XiaoQi Han, Ru Li, Ran Yi, Hongye Tan, Zhuomin Liang, Victor Gutierrez Basulto, Jeff Z. Pan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40352/44313"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 瞬态失明现象表明编辑偏向文本而忽略视觉输入，并给出词元层面分析
tldr: 现有多模态模型编辑评测沿用文本编辑设定，依赖低相似度或随机输入，掩盖了过拟合问题并高估编辑成功率。论文提出涵盖随机图像、无图像与一致图像三个维度的局部性评测框架，并构造动态视觉问答评测De-VQA。实验揭示了名为瞬态失明的现象：模型过拟合于与编辑相似的文本而忽略视觉信息，词元分析显示编辑不成比例地影响文本相关表示。该工作为多模态模型的知识修正与跨模态信息路由提供了新的诊断工具。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态模型编辑评测沿用文本设定，使用低相似度或随机输入掩盖过拟合，导致编辑成功率被高估。
method: 论文构建覆盖随机图像、无图像与一致图像三个维度的局部性评测框架，并提出动态视觉问答评测De-VQA与词元层面的分析。
result: 实验揭示了瞬态失明现象，即编辑过拟合于相似文本而忽略视觉信息，词元分析显示编辑不成比例地影响文本表示。
conclusion: 该工作暴露了多模态模型编辑中视觉被忽视的问题，为更可靠的多模态知识修正评测提供了框架。
---

## Abstract
Multimodal Model Editing (MMED) aims to correct erroneous knowledge in multimodal models. Existing evaluation methods, adapted from textual model editing, overstate success by relying on  low-similarity or random inputs, obscure overfitting. We propose a comprehensive locality evaluation framework, covering three key dimensions: random-image locality, no-image locality, and consistent-image locality, operationalized through seven distinct data types, enabling a detailed and structured analysis of multimodal edits. We introduce De-VQA, a dynamic evaluation for visual question answering, uncovering a phenomenon we term transient blindness,  overfitting to edit-similar text while ignoring visuals. Token analysis shows edits disproportionately affect textual tokens. We propose locality-aware adversarial losses to balance cross-modal  representations. Empirical results demonstrate that our approach consistently outperforms existing baselines, reducing transient blindness and improving locality  by  17% on average.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
瞬态失明现象表明编辑偏向文本而忽略视觉输入，并给出词元层面分析。

### 2. 核心内容
现有多模态模型编辑评测沿用文本编辑设定，依赖低相似度或随机输入，掩盖了过拟合问题并高估编辑成功率。论文提出涵盖随机图像、无图像与一致图像三个维度的局部性评测框架，并构造动态视觉问答评测De-VQA。实验揭示了名为瞬态失明的现象：模型过拟合于与编辑相似的文本而忽略视觉信息，词元分析显示编辑不成比例地影响文本相关表示。该工作为多模态模型的知识修正与跨模态信息路由提供了新的诊断工具。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40352](https://ojs.aaai.org/index.php/AAAI/article/view/40352)

---
title: Uncovering and Mitigating Transient Blindness in Multimodal Model Editing
title_zh: 揭示并缓解多模态模型编辑中的瞬时失明现象
authors: "XiaoQi Han, Ru Li, Ran Yi, Hongye Tan, Zhuomin Liang, Victor Gutierrez Basulto, Jeff Z. Pan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40352/44313"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 模型过拟合编辑文本而忽视视觉输入
tldr: 现有多模态模型编辑评测沿用文本方法，依靠低相似或随机输入，掩盖了过拟合问题。本文构建覆盖随机图像、无图像与一致图像三类局部性的评测框架，并提出动态VQA评测De-VQA。分析发现模型会过拟合编辑文本而忽略视觉信息，即瞬时失明现象，为多模态知识编辑的可靠评估提供了新视角。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态模型编辑的现有评测高估成功率，无法暴露模型对文本过拟合的问题。
method: 提出含七类数据的三维局部性评测框架，并设计动态视觉问答评测De-VQA。
result: 实验揭示模型编辑后出现忽视图像的瞬时失明现象，Token分析显示编辑影响不均。
conclusion: 指出多模态编辑需重视视觉依赖，并提供了更严格的评测工具。
---

## Abstract
Multimodal Model Editing (MMED) aims to correct erroneous knowledge in multimodal models. Existing evaluation methods, adapted from textual model editing, overstate success by relying on  low-similarity or random inputs, obscure overfitting. We propose a comprehensive locality evaluation framework, covering three key dimensions: random-image locality, no-image locality, and consistent-image locality, operationalized through seven distinct data types, enabling a detailed and structured analysis of multimodal edits. We introduce De-VQA, a dynamic evaluation for visual question answering, uncovering a phenomenon we term transient blindness,  overfitting to edit-similar text while ignoring visuals. Token analysis shows edits disproportionately affect textual tokens. We propose locality-aware adversarial losses to balance cross-modal  representations. Empirical results demonstrate that our approach consistently outperforms existing baselines, reducing transient blindness and improving locality  by  17% on average.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
模型过拟合编辑文本而忽视视觉输入。

### 2. 核心内容
现有多模态模型编辑评测沿用文本方法，依靠低相似或随机输入，掩盖了过拟合问题。本文构建覆盖随机图像、无图像与一致图像三类局部性的评测框架，并提出动态VQA评测De-VQA。分析发现模型会过拟合编辑文本而忽略视觉信息，即瞬时失明现象，为多模态知识编辑的可靠评估提供了新视角。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40352](https://ojs.aaai.org/index.php/AAAI/article/view/40352)

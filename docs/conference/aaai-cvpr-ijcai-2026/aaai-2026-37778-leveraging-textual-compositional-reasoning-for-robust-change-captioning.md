---
title: Leveraging Textual Compositional Reasoning for Robust Change Captioning
title_zh: 利用文本组合推理实现鲁棒变化描述
authors: "Kyu Ri Park, Jiyoung Park, Seong Tae Kim, Hong Joo Lee, Jung Uk Kim"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37778/41740"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 面向图像对细微差异的变化描述
tldr: 针对图像对变化描述中仅依赖视觉特征难以捕捉细微而有意义变化的问题，本文提出CORTEX框架，将像素级差异线索与视觉语言模型提供的场景级文本知识相结合，以引入组合推理信息。框架包含三个关键模块，用于融合文本组合推理与视觉变化特征。实验表明该方法能更稳健地描述图像对之间的细微变化，提升了变化理解的准确性。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有变化描述方法仅依赖视觉特征，难以显式表示对象关系和组合语义，因而容易漏掉图像对中的细微变化。
method: 提出CORTEX框架，融合像素级差异与VLM场景文本知识，通过三个模块引入文本组合推理以增强变化理解。
result: 实验表明该方法能更稳健地捕捉图像对间的细微变化并提升变化描述质量。
conclusion: 说明引入文本组合推理可有效弥补纯视觉变化特征的不足。
---

## Abstract
Change captioning aims to describe changes between a pair of images. However, existing works rely on visual features alone, which often fail to capture subtle but meaningful changes because they lack the ability to represent explicitly structured information such as object relationships and compositional semantics. To alleviate this, we present CORTEX (COmpositional Reasoning-aware TEXt-guided), a novel framework that integrates complementary textual cues to enhance change understanding. In addition to capturing cues from pixel-level differences, CORTEX utilizes scene-level textual knowledge provided by Vision Language Models (VLMs) to extract richer image text signals that reveal underlying compositional reasoning. CORTEX consists of three key modules: (i) an Image-level Change Detector that identifies low-level visual differences between paired images, (ii) a Reasoning-aware Text Extraction (RTE) module that use VLMs to generate compositional reasoning descriptions implicit in visual features, and (iii) an Image-Text Dual Alignment (ITDA) module that aligns visual and textual features for fine-grained relational reasoning. This enables CORTEX to reason over visual and textual features and capture changes that are otherwise ambiguous in visual features alone.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向图像对细微差异的变化描述。

### 2. 核心内容
针对图像对变化描述中仅依赖视觉特征难以捕捉细微而有意义变化的问题，本文提出CORTEX框架，将像素级差异线索与视觉语言模型提供的场景级文本知识相结合，以引入组合推理信息。框架包含三个关键模块，用于融合文本组合推理与视觉变化特征。实验表明该方法能更稳健地描述图像对之间的细微变化，提升了变化理解的准确性。

### 3. 对应检索需求
Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models.

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37778](https://ojs.aaai.org/index.php/AAAI/article/view/37778)

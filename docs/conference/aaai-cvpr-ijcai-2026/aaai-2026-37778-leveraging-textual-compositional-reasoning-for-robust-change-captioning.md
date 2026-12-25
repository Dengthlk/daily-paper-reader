---
title: Leveraging Textual Compositional Reasoning for Robust Change Captioning
title_zh: 利用文本组合推理实现鲁棒的变化描述
authors: "Kyu Ri Park, Jiyoung Park, Seong Tae Kim, Hong Joo Lee, Jung Uk Kim"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37778/41740"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 针对图像对之间细微有意义的变化进行描述，面向多图细微差异理解
tldr: 现有变化描述方法仅依赖视觉特征，难以刻画图像对之间细微但有意义的变化，且缺乏对物体关系与组合语义的显式建模。作者提出CORTEX框架，在像素级差异线索之外引入视觉语言模型提供的场景级文本知识，通过三个关键模块实现组合推理感知的文本引导融合。实验表明该方法能更准确地识别并描述细粒度变化，提升了变化描述任务的鲁棒性。该工作说明显式结构化文本语义可弥补纯视觉特征在细微差异理解上的不足。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有变化描述方法仅依赖视觉特征，难以捕捉图像对之间细微但重要的变化，缺乏对物体关系与组合语义的显式表达。
method: 提出CORTEX框架，结合像素级差异线索与视觉语言模型提供的场景级文本知识，通过三个模块进行组合推理感知的文本引导融合。
result: 实验显示引入文本组合推理线索可提升对细微变化的识别与描述能力，在变化描述任务上取得更优表现。
conclusion: 表明显式结构化文本语义补充能有效弥补纯视觉特征在细粒度变化理解上的不足。
---

## Abstract
Change captioning aims to describe changes between a pair of images. However, existing works rely on visual features alone, which often fail to capture subtle but meaningful changes because they lack the ability to represent explicitly structured information such as object relationships and compositional semantics. To alleviate this, we present CORTEX (COmpositional Reasoning-aware TEXt-guided), a novel framework that integrates complementary textual cues to enhance change understanding. In addition to capturing cues from pixel-level differences, CORTEX utilizes scene-level textual knowledge provided by Vision Language Models (VLMs) to extract richer image text signals that reveal underlying compositional reasoning. CORTEX consists of three key modules: (i) an Image-level Change Detector that identifies low-level visual differences between paired images, (ii) a Reasoning-aware Text Extraction (RTE) module that use VLMs to generate compositional reasoning descriptions implicit in visual features, and (iii) an Image-Text Dual Alignment (ITDA) module that aligns visual and textual features for fine-grained relational reasoning. This enables CORTEX to reason over visual and textual features and capture changes that are otherwise ambiguous in visual features alone.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
针对图像对之间细微有意义的变化进行描述，面向多图细微差异理解。

### 2. 核心内容
现有变化描述方法仅依赖视觉特征，难以刻画图像对之间细微但有意义的变化，且缺乏对物体关系与组合语义的显式建模。作者提出CORTEX框架，在像素级差异线索之外引入视觉语言模型提供的场景级文本知识，通过三个关键模块实现组合推理感知的文本引导融合。实验表明该方法能更准确地识别并描述细粒度变化，提升了变化描述任务的鲁棒性。该工作说明显式结构化文本语义可弥补纯视觉特征在细微差异理解上的不足。

### 3. 对应检索需求
Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models.

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37778](https://ojs.aaai.org/index.php/AAAI/article/view/37778)

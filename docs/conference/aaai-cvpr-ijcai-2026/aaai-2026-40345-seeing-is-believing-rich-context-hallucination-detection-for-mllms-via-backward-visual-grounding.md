---
title: "Seeing Is Believing: Rich-Context Hallucination Detection for MLLMs via Backward Visual Grounding"
title_zh: 眼见为实：通过反向视觉定位进行MLLM富上下文幻觉检测
authors: "Pinxue Guo, Chongruo Wu, Xinyu Zhou, Lingyi Hong, Zhaoyu Chen, Jinglun Li, Kaixun Jiang, Sen-Ching Samson Cheung, Wei Zhang, Wenqiang Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40345/44306"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 通过反向视觉定位与分割进行无参考幻觉检测
tldr: 该文针对多模态大模型仍频繁产生幻觉、亟需可靠检测的问题，提出无参考幻觉检测框架VBackChecker，借助具备推理与指代分割能力的像素级定位大模型，反向验证模型回答与视觉输入的一致性。该框架可处理富上下文场景，并提供可解释的视觉证据定位。实验表明其在幻觉检测上有效，为MLLM视觉忠实性评估与细粒度视觉定位提供新工具。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: MLLM存在幻觉，需准确检测回答与视觉输入的不一致。
method: 提出VBackChecker，利用像素级定位大模型反向验证回答与视觉输入一致性。
result: 实验显示该框架在富上下文场景下能有效检测幻觉并给出可解释定位。
conclusion: 为MLLM幻觉检测提供无参考且可解释的视觉定位方案。
---

## Abstract
Multimodal Large Language Models (MLLMs) have unlocked powerful cross-modal capabilities, but still significantly suffer from hallucinations. As such, accurate detection of hallucinations in MLLMs is imperative for ensuring their reliability in practical applications. To this end, guided by the principle of “Seeing is Believing”, we introduce VBackChecker, a novel reference-free hallucination detection framework that verifies the consistency of MLLM-generated responses with visual inputs, by leveraging a pixel-level Grounding LLM equipped with reasoning and referring segmentation capabilities. This referencefree framework not only effectively handles rich-context scenarios, but also offers interpretability. To facilitate this, an innovative pipeline is accordingly designed for generating instruction-tuning data (R-Instruct), featuring richcontext descriptions, grounding masks, and hard negative samples. We further establish R 2 -HalBench, a new hallucination benchmark for MLLMs, which, unlike previous benchmarks, encompasses real-world, rich-context descriptions from 18 MLLMs with high-quality annotations, spanning diverse object-, attribute-, and relationship-level details. VBackChecker outperforms prior complex frameworks and achieves state-of-the-art performance on R^2 -HalBench, even rivaling GPT-4o’s capabilities in hallucination detection. It also surpasses prior methods in the pixel-level grounding task, achieving over a 10% improvement.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过反向视觉定位与分割进行无参考幻觉检测。

### 2. 核心内容
该文针对多模态大模型仍频繁产生幻觉、亟需可靠检测的问题，提出无参考幻觉检测框架VBackChecker，借助具备推理与指代分割能力的像素级定位大模型，反向验证模型回答与视觉输入的一致性。该框架可处理富上下文场景，并提供可解释的视觉证据定位。实验表明其在幻觉检测上有效，为MLLM视觉忠实性评估与细粒度视觉定位提供新工具。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40345](https://ojs.aaai.org/index.php/AAAI/article/view/40345)

---
title: "STEP-Nav: Spatial-Temporal Efficient Visual Token Pruning for Vision-and-Language Navigation with Large Language Models"
title_zh: STEP-Nav：面向大语言模型视觉语言导航的时空高效视觉Token剪枝
authors: "Yantao Lu, Shiqi Sun, Ning Liu, Bo Jiang, Ying Zhang, Jinchao Chen, Chenglie Du"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39588/43549"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 面向VLM的视觉Token剪枝，但用于导航而非OCR或文档理解
tldr: 该文针对大语言模型视觉语言导航中密集视觉Token带来高计算开销的问题，指出自中心视角含导航无关区域且高帧率序列存在时间冗余，提出时空高效视觉Token剪枝方法STEP-Nav。方法同时裁剪空间无关区域与时间冗余Token，在保持导航性能的同时降低计算量。其实验场景为具身导航，而非OCR、场景文本或文档理解，因此对目标主题主要提供Token剪枝的可迁移思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: VLN中密集视觉Token带来高计算开销，源于无关区域与时间冗余。
method: 提出STEP-Nav，对自中心视角进行空间无关区域与时间冗余Token的联合剪枝。
result: 实验显示该方法在保持导航性能的同时显著降低视觉Token计算开销。
conclusion: 为VLN提供高效视觉Token剪枝方案，但与OCR和文档理解场景不同。
---

## Abstract
Vision-and-Language Navigation (VLN) plays a critical role in tasks of embodied AI, particularly in unseen environments following natural language instructions. Recent advancements leverage large language models (LLMs) to improve the accuracy and generalizability of VLN systems by encoding image sequences as dense token representations. However, this tokenization approach incurs substantial computational overhead due to two key inefficiencies: 1) ego-centric camera views often include navigation-irrelevant re-
gions (e.g., sky or distant backgrounds), and 2) high-frame-rate image sequences introduce temporal redundancy. To address these challenges, we propose Spatial-Temporal Efficient Visual Token Pruning (STEP-Nav), a unified frame-
work that simultaneously prunes redundant visual tokens and fine-tunes VLN models to preserve navigation performance. In particular, STEP-Nav incorporates a distance- and content-aware token evaluation mechanism to remove irrelevant tokens at the spatial level, along with temporal level similarity-based filtering to reduce redundancy across sequential frames. To ensure pruning does not harm task performance, we introduce a distortion-aware fine-tuning strategy that aligns pruned-token representations with their full-token
counterparts while maintaining navigation accuracy. Experiments on the R2R and RxR benchmarks using Navid-CE and
NavGPT-2 as base models demonstrate that STEP-Nav preserves over 95% of the performance while reducing 66.7% of tokens, outperforming existing token pruning baselines.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向VLM的视觉Token剪枝，但用于导航而非OCR或文档理解。

### 2. 核心内容
该文针对大语言模型视觉语言导航中密集视觉Token带来高计算开销的问题，指出自中心视角含导航无关区域且高帧率序列存在时间冗余，提出时空高效视觉Token剪枝方法STEP-Nav。方法同时裁剪空间无关区域与时间冗余Token，在保持导航性能的同时降低计算量。其实验场景为具身导航，而非OCR、场景文本或文档理解，因此对目标主题主要提供Token剪枝的可迁移思路。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39588](https://ojs.aaai.org/index.php/AAAI/article/view/39588)

---
title: "STEP-Nav: Spatial-Temporal Efficient Visual Token Pruning for Vision-and-Language Navigation with Large Language Models"
title_zh: STEP-Nav：面向大语言模型视觉语言导航的空间-时序高效视觉Token剪枝
authors: "Yantao Lu, Shiqi Sun, Ning Liu, Bo Jiang, Ying Zhang, Jinchao Chen, Chenglie Du"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39588/43549"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 面向大模型导航的空间-时序视觉Token剪枝
tldr: 视觉语言导航中密集图像Token带来巨大计算开销，且自中心视角含大量无关区域、连续帧存在时序冗余。本文提出STEP-Nav，从空间与时序两个维度高效剪除无关视觉Token。实验表明该方法在保持导航性能的同时显著降低计算成本，为多模态大模型的视觉Token压缩提供了可迁移思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 大模型驱动的视觉语言导航将图像序列编码为密集Token，导致严重计算开销与信息冗余。
method: 提出空间-时序高效视觉Token剪枝方法，剔除无关空间区域并压缩时序冗余帧。
result: 在导航任务上以更少视觉Token取得与密集编码相当的性能并降低计算量。
conclusion: 验证了视觉Token剪枝对多模态大模型效率提升的有效性。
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
面向大模型导航的空间-时序视觉Token剪枝。

### 2. 核心内容
视觉语言导航中密集图像Token带来巨大计算开销，且自中心视角含大量无关区域、连续帧存在时序冗余。本文提出STEP-Nav，从空间与时序两个维度高效剪除无关视觉Token。实验表明该方法在保持导航性能的同时显著降低计算成本，为多模态大模型的视觉Token压缩提供了可迁移思路。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39588](https://ojs.aaai.org/index.php/AAAI/article/view/39588)

---
title: "MoDES: Accelerating Mixture-of-Experts Multimodal Large Language Models via Dynamic Expert Skipping"
title_zh: MoDES：通过动态专家跳过加速混合专家多模态大模型
authors: "Huang, Yushi, Wang, Zining, Yuan, Zhihang, Ding, Yifu, Gong, Ruihao, Guo, Jinyang, Liu, Xianglong, Zhang, Jun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_MoDES_Accelerating_Mixture-of-Experts_Multimodal_Large_Language_Models_via_Dynamic_Expert_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 4.0
evidence: 面向多模态大模型高效推理的模态感知动态专家跳过
tldr: 混合专家多模态大模型推理开销高，而直接沿用面向纯文本模型的专家跳过方法会带来明显性能退化，原因在于各层专家贡献不均且不同模态 token 行为差异大。本文提出 MoDES，一个免训练框架，按模态和 token 动态决定跳过哪些专家。实验表明该方法在加速 MoE 多模态大模型推理的同时较好地保持了视觉语言任务性能。这为多模态场景下兼顾效率与精度的模型压缩提供了新的设计依据。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 直接套用单模态大模型的专家跳过方法会使混合专家多模态大模型出现明显性能退化。
method: 提出免训练框架 MoDES，考虑专家跨层贡献差异与 token 模态特异性，动态决定跳过哪些专家。
result: 实验显示该方法在加速 MoE 多模态大模型推理的同时较好保持视觉语言任务性能。
conclusion: 表明模态感知的专家级动态跳过是兼顾多模态模型效率与精度的有效途径。
---

## Abstract
Mixture-of-Experts (MoE) Multimodal large language models (MLLMs) excel at vision-language tasks, but they suffer from high computational inefficiency. To reduce inference overhead, expert skipping methods have been proposed to deactivate redundant experts based on the current input tokens. However, we find that applying these methods--originally designed for unimodal large language models (LLMs)--to MLLMs results in considerable performance degradation. This is primarily because such methods fail to account for the heterogeneous contributions of experts across MoE layers and modality-specific behaviors of tokens within these layers. Motivated by these findings, we propose MoDES, the first training-free framework that adaptively skips experts to enable efficient and accurate MoE MLLM inference. It incorporates a globally-modulated local gating (GMLG) mechanism that integrates global layer-wise importance into local routing probabilities to accurately estimate per-token expert importance. A dual-modality thresholding (DMT) method is then applied, which processes tokens from each modality separately, to derive the skipping schedule. To set the optimal thresholds, we introduce a frontier search algorithm that exploits monotonicity properties, cutting convergence time from several days to a few hours. Extensive experiments for 3 model series across 13 benchmarks demonstrate that MoDES far outperforms previous approaches. For instance, when skipping 88% experts for Qwen3-VL-MoE-30B-A3B-Instruct, the performance boost is up to **10.67%** (97.33% vs. 86.66%). Furthermore, MoDES significantly enhances inference speed, improving the prefilling time by **2.16x** and the decoding time by **1.26x**.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态大模型高效推理的模态感知动态专家跳过。

### 2. 核心内容
混合专家多模态大模型推理开销高，而直接沿用面向纯文本模型的专家跳过方法会带来明显性能退化，原因在于各层专家贡献不均且不同模态 token 行为差异大。本文提出 MoDES，一个免训练框架，按模态和 token 动态决定跳过哪些专家。实验表明该方法在加速 MoE 多模态大模型推理的同时较好地保持了视觉语言任务性能。这为多模态场景下兼顾效率与精度的模型压缩提供了新的设计依据。

### 3. 对应检索需求
multimodal large language model efficiency and accuracy under input reduction。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MoDES_Accelerating_Mixture-of-Experts_Multimodal_Large_Language_Models_via_Dynamic_Expert_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MoDES_Accelerating_Mixture-of-Experts_Multimodal_Large_Language_Models_via_Dynamic_Expert_CVPR_2026_paper.html)

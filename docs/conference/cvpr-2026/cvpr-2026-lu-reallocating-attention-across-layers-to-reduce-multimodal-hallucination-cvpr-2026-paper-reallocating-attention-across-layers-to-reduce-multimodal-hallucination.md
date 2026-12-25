---
title: Reallocating Attention Across Layers to Reduce Multimodal Hallucination
title_zh: 跨层重分配注意力以减少多模态幻觉
authors: "Lu, Haolang, Chu, Bolun, Fu, WeiYe, Nan, Guoshun, Liu, Junning, Pan, Minghui, Li, Qiankun, Yu, Yi, Wang, Hua, Wang, Kun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Reallocating_Attention_Across_Layers_to_Reduce_Multimodal_Hallucination_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 分析各层感知头与推理头的注意力分配以解释并缓解幻觉
tldr: 多模态大推理模型的幻觉不仅来自视觉接地不足，也来自感知与推理过程在层间的注意力分配失衡。作者基于层间注意力分阶段划分的可解释性发现，分析了浅层感知偏差与深层推理漂移两类互补失效模式，并提出功能性头识别与类别条件重缩放这一免训练插件，自动识别感知头与推理头并重平衡其逐层贡献。实验表明该方法提升了推理一致性并减少幻觉，为从注意力路由视角理解和修复多模态幻觉提供了轻量方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 486, \"height\": 291}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 482, \"height\": 497}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1482, \"height\": 198}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1235, \"height\": 1103}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 1232, \"height\": 1115}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 486, \"height\": 285}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 483, \"height\": 291}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 486, \"height\": 276}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 506, \"height\": 488}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 848, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 848, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 848, \"height\": 848}]"
motivation: 多模态大推理模型的幻觉不仅源于视觉接地不足，也源于感知与推理在层间注意力分配失衡。
method: 基于层间注意力分阶段的可解释性发现，提出免训练插件功能性头识别与类别条件重缩放，重平衡感知头与推理头贡献。
result: 缓解了浅层感知偏差与深层推理漂移两类失效模式，提升了推理一致性与幻觉抑制效果。
conclusion: 为从注意力分配与跨模态路由视角理解和修复多模态幻觉提供了轻量可复用方案。
---

## Abstract
Multimodal large reasoning models (MLRMs) often suffer from hallucinations that stem not only from insufficient visual grounding but also from imbalanced allocation between perception and reasoning processes. Building upon recent interpretability findings suggesting a staged division of attention across layers, we analyze how this functional misalignment leads to two complementary failure modes: perceptual bias in shallow layers and reasoning drift in deeper layers. To alleviate these issues, we propose Functional Head Identification and Class-Conditioned Rescaling, a lightweight, training-free plugin that identifies perception- and reasoning-oriented heads and adaptively rebalances their layerwise contributions. Our method improves reasoning consistency and visual faithfulness without retraining or any architectural modification. Evaluations across three representative MLRMs and five multimodal reasoning benchmarks show an average 4.2 percentage-point gain, with less than 1% additional computation and only 9% baseline latency. Beyond empirical improvements, our study provides an interpretable perspective on regulating cross-layer functional dynamics to enhance the reliability of multimodal reasoning.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
分析各层感知头与推理头的注意力分配以解释并缓解幻觉。

### 2. 核心内容
多模态大推理模型的幻觉不仅来自视觉接地不足，也来自感知与推理过程在层间的注意力分配失衡。作者基于层间注意力分阶段划分的可解释性发现，分析了浅层感知偏差与深层推理漂移两类互补失效模式，并提出功能性头识别与类别条件重缩放这一免训练插件，自动识别感知头与推理头并重平衡其逐层贡献。实验表明该方法提升了推理一致性并减少幻觉，为从注意力路由视角理解和修复多模态幻觉提供了轻量方案。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Reallocating_Attention_Across_Layers_to_Reduce_Multimodal_Hallucination_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Reallocating_Attention_Across_Layers_to_Reduce_Multimodal_Hallucination_CVPR_2026_paper.html)

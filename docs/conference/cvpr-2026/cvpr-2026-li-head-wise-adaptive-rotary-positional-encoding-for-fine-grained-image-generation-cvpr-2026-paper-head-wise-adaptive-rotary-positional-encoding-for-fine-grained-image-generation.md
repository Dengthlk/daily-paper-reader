---
title: Head-wise Adaptive Rotary Positional Encoding for Fine-Grained Image Generation
title_zh: 头级自适应旋转位置编码用于细粒度图像生成
authors: "Li, Jiaye, Chen, Baoyou, Li, Hui, Dong, Zilong, Wang, Jingdong, Zhu, Siyu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Head-wise_Adaptive_Rotary_Positional_Encoding_for_Fine-Grained_Image_Generation_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 头级自适应旋转位置编码改进多维RoPE的细粒度空间建模
tldr: 旋转位置编码在图像任务中面临频率分配僵化、轴间独立与各头处理一致等问题，难以刻画细粒度空间关系、颜色线索与物体计数。本文提出HARoPE，在旋转映射前插入由SVD参数化的可学习线性变换，实现头级自适应的频率分配与动态空间建模。该轻量改动在细粒度图像生成任务上改善了结构一致性，但面向的是生成而非MLLM原生分辨率视觉编码。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-head-wise-adaptive-rotary-positional-encoding-for-fine-grained-image-generation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 5454, \"height\": 2452}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-head-wise-adaptive-rotary-positional-encoding-for-fine-grained-image-generation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1240, \"height\": 820}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-head-wise-adaptive-rotary-positional-encoding-for-fine-grained-image-generation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 5463, \"height\": 4789}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-head-wise-adaptive-rotary-positional-encoding-for-fine-grained-image-generation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 1359, \"height\": 840}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-head-wise-adaptive-rotary-positional-encoding-for-fine-grained-image-generation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 2168, \"height\": 874}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-head-wise-adaptive-rotary-positional-encoding-for-fine-grained-image-generation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 1536, \"height\": 704}]"
motivation: 现有多维旋转位置编码在图像任务中存在频率分配僵化、轴间独立与头间同质化问题，限制细粒度空间关系建模。
method: 提出HARoPE，在旋转映射前加入基于奇异值分解参数化的可学习线性变换，实现头级自适应频率分配。
result: 该轻量修改改善了细粒度空间关系、颜色线索与物体计数的建模效果，提升图像生成质量。
conclusion: 为视觉Transformer中的位置编码设计提供了自适应改进思路，但与MLLM原生分辨率编码场景不同。
---

## Abstract
Transformers rely on explicit positional encoding to model structure in data. WhileRotary Position Embedding (RoPE) excels in 1D domains, its application to image generation reveals significant limitations such as fine-grained spatial relationmodeling, color cues, and object counting. This paper identifies key limitationsof standard multi-dimensional RoPE--rigid frequency allocation, axis-wise independence, and uniform head treatment--in capturing the complex structural biasesrequired for fine-grained image generation. We propose HARoPE, a head-wiseadaptive extension that inserts a learnable linear transformation parameterized viasingular value decomposition (SVD) before the rotary mapping. This lightweightmodification enables dynamic frequency reallocation, semantic alignment of rotaryplanes, and head-specific positional receptive fields while rigorously preservingRoPE's relative-position property. Extensive experiments on class-conditional ImageNet and text-to-image generation (Flux and MMDiT) demonstrate that HARoPEconsistently improves performance over strong RoPE baselines and other extensions. The method serves as an effective drop-in replacement, offering a principledand adaptable solution for enhancing positional awareness in transformer-basedimage generative models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
头级自适应旋转位置编码改进多维RoPE的细粒度空间建模。

### 2. 核心内容
旋转位置编码在图像任务中面临频率分配僵化、轴间独立与各头处理一致等问题，难以刻画细粒度空间关系、颜色线索与物体计数。本文提出HARoPE，在旋转映射前插入由SVD参数化的可学习线性变换，实现头级自适应的频率分配与动态空间建模。该轻量改动在细粒度图像生成任务上改善了结构一致性，但面向的是生成而非MLLM原生分辨率视觉编码。

### 3. 对应检索需求
native-resolution visual encoding with 2D rotary position embeddings and window attention。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_Head-wise_Adaptive_Rotary_Positional_Encoding_for_Fine-Grained_Image_Generation_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Head-wise_Adaptive_Rotary_Positional_Encoding_for_Fine-Grained_Image_Generation_CVPR_2026_paper.html)

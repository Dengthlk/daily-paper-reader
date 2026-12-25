---
title: "GA-VLN: Geometry-Aware BEV Representation for Efficient Vision-Language Navigation"
title_zh: GA-VLN：面向高效视觉语言导航的几何感知BEV表示
authors: "Yang, Jiahao, Wang, Zihan, Li, Xiangyang, Zhu, Xing, Shen, Yujun, Xu, Yinghao, Jiang, Shuqiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_GA-VLN_Geometry-Aware_BEV_Representation_for_Efficient_Vision-Language_Navigation_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 5.0
evidence: 通过紧凑几何感知BEV特征压缩MLLM中的冗余视觉token
tldr: 视觉语言导航现有方法依赖密集RGB视频，产生大量冗余patch token且缺乏显式空间结构，导致计算开销高、空间推理受限。作者提出几何感知BEV表示GA-BEV，将RGB-D视觉特征投影到三维空间并聚合为以智能体为中心的布局，在保持几何一致性的同时压缩冗余token。基于该表示构建的MLLM导航系统在降低输入token规模的同时提升了空间推理的效率与效果，为高效多模态导航提供了紧凑的三维接地特征方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 756, \"height\": 434}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 8, \"index\": 2, \"width\": 763, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 8, \"index\": 3, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 764, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 521, \"height\": 511}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 521, \"height\": 511}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 521, \"height\": 511}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 520, \"height\": 511}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-ga-vln-geometry-aware-bev-representation-for-efficient-vision-language-navigation-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 520, \"height\": 511}]"
motivation: 视觉语言导航依赖密集RGB视频，产生大量冗余patch token且缺乏显式空间结构，计算开销高、空间推理受限。
method: 提出几何感知BEV表示GA-BEV，将RGB-D视觉特征投影到三维空间并聚合为以智能体为中心、几何一致的紧凑布局。
result: 在显著减少视觉token数量的同时保持了导航所需的空间几何信息，提升了MLLM导航的效率与空间推理能力。
conclusion: 表明紧凑的三维接地BEV表示可在多模态导航中同时缓解token冗余与空间结构缺失。
---

## Abstract
Despite significant progress in Vision-Language Navigation (VLN), existing approaches still rely on dense RGB videos that produce excessive patch tokens and lack explicit spatial structure, resulting in substantial computational overhead and limited spatial reasoning. To address these issues, we introduce the Geometry-Aware BEV (GA-BEV) --a compact, 3D-grounded feature representation that integrates both explicit and implicit geometric cues into multimodal large language model (MLLM)-based navigation systems. We construct BEV spatial maps from RGB-D inputs by projecting visual features into 3D space and aggregating them into an agent-centric layout that preserves geometric consistency while reducing token redundancy. To further enrich geometric understanding, we incorporate features from a pretrained 3D foundation model into the BEV space, injecting structural priors learned from large-scale 3D reconstruction tasks. Together, these complementary cues--explicit depth-based projection and implicit learned priors--yield compact yet spatially expressive representations that substantially improve navigation efficiency and performance. Experiments show that our method achieves state-of-the-art results using only navigation data, without DAgger augmentation or mixed VQA training, demonstrating the robustness and data efficiency of the proposed GA-VLN framework.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过紧凑几何感知BEV特征压缩MLLM中的冗余视觉token。

### 2. 核心内容
视觉语言导航现有方法依赖密集RGB视频，产生大量冗余patch token且缺乏显式空间结构，导致计算开销高、空间推理受限。作者提出几何感知BEV表示GA-BEV，将RGB-D视觉特征投影到三维空间并聚合为以智能体为中心的布局，在保持几何一致性的同时压缩冗余token。基于该表示构建的MLLM导航系统在降低输入token规模的同时提升了空间推理的效率与效果，为高效多模态导航提供了紧凑的三维接地特征方案。

### 3. 对应检索需求
multimodal large language model efficiency and accuracy under input reduction。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Yang_GA-VLN_Geometry-Aware_BEV_Representation_for_Efficient_Vision-Language_Navigation_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_GA-VLN_Geometry-Aware_BEV_Representation_for_Efficient_Vision-Language_Navigation_CVPR_2026_paper.html)

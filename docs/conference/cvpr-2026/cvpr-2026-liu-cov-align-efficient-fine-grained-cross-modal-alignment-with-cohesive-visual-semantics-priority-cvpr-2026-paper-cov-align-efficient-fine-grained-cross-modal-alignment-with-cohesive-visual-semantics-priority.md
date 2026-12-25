---
title: "CoV-Align: Efficient Fine-grained Cross-Modal Alignment with Cohesive Visual Semantics Priority"
title_zh: CoV-Align：以凝聚视觉语义优先的高效细粒度跨模态对齐
authors: "Liu, Hengqi, Zhou, Wanting, Kong, Longteng, Feng, Fangxiang, Ren, Lei, Chen, Wei, Wang, Xiaojie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_CoV-Align_Efficient_Fine-grained_Cross-Modal_Alignment_with_Cohesive_Visual_Semantics_Priority_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 无需文本引导即可聚合视觉patch的高效细粒度跨模态对齐
tldr: 针对现有跨模态对齐方法依赖文本引导聚合、存在冗余的patch-词相关且计算开销高的问题，本文提出CoV-Align细粒度对齐框架。该方法采用语义收敛注意力机制，以无文本方式逐步聚合有意义的视觉patch，并设计结合可变形注意力与一致性分配注意力的粗粒度视觉语义提取器对patch分组。实验表明该方法在提升细粒度对齐效果的同时显著降低了计算成本。该工作为视觉token层面的跨模态语义对齐与冗余抑制提供了高效方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2144, \"height\": 976}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 446, \"height\": 432}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 335, \"height\": 416}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 349, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 316, \"height\": 395}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 620, \"height\": 194}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-cov-align-efficient-fine-grained-cross-modal-alignment-with-cohesive-visual-semantics-priority-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 384, \"height\": 384}]"
motivation: 现有细粒度跨模态对齐依赖文本引导聚合，存在冗余的patch-词对应关系且计算成本高。
method: 本文提出CoV-Align框架，通过语义收敛注意力以无文本方式聚合视觉patch，并设计粗粒度视觉语义提取器。
result: 实验表明该方法在保持细粒度跨模态对齐效果的同时降低了计算开销与冗余对应。
conclusion: 该工作为高效、低冗余的细粒度视觉-文本语义对齐提供了可复用的方法路径。
---

## Abstract
Cross-modal alignment aims to learn semantically consistent latent representations across diverse modalities. Prevailing methods rely on a text-guided aggregation paradigm to achieve fine-grained alignment, while they suffer from redundant patch-word correlations and high computational costs. To address these issues, we propose CoV-Align, an effective and efficient fine-grained cross-modal alignment framework with cohesive visual semantics priority. Through a semantically convergent attention mechanism, it progressively aggregates meaningful visual patches in a text-free manner. We design a coarse visual semantic feature extractor that integrates deformable attention and consistent assign attention to group patches with semantic consistency. A cohesive and discriminative feature optimization is presented to enhance intra-semantic cohesion and inter-semantic discriminability of visual region features, resulting in explicit improvements in cross-modal alignment. Extensive experiments demonstrate that CoV-Align achieves state-of-the-art performance on the Flickr30K and MS-COCO benchmarks. Notably, it delivers a 3-5xcomputational speedup compared to pioneer approaches, offering compelling advantages for large-scale multi-modal tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
无需文本引导即可聚合视觉patch的高效细粒度跨模态对齐。

### 2. 核心内容
针对现有跨模态对齐方法依赖文本引导聚合、存在冗余的patch-词相关且计算开销高的问题，本文提出CoV-Align细粒度对齐框架。该方法采用语义收敛注意力机制，以无文本方式逐步聚合有意义的视觉patch，并设计结合可变形注意力与一致性分配注意力的粗粒度视觉语义提取器对patch分组。实验表明该方法在提升细粒度对齐效果的同时显著降低了计算成本。该工作为视觉token层面的跨模态语义对齐与冗余抑制提供了高效方案。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CoV-Align_Efficient_Fine-grained_Cross-Modal_Alignment_with_Cohesive_Visual_Semantics_Priority_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CoV-Align_Efficient_Fine-grained_Cross-Modal_Alignment_with_Cohesive_Visual_Semantics_Priority_CVPR_2026_paper.html)

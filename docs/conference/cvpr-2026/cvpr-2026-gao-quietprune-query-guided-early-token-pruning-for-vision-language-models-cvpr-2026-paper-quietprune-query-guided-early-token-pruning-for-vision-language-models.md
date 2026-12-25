---
title: "QuietPrune: Query-Guided Early Token Pruning for Vision-Language Models"
title_zh: QuietPrune：面向视觉语言模型的查询引导早期Token剪枝
authors: "Gao, Tianxiao, Zhao, Shanwei, Fang, Shuo, Zhu, Shiai, Ma, Chenguang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Gao_QuietPrune_Query-Guided_Early_Token_Pruning_for_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 以查询引导的早期剪枝移除冗余视觉token并保持精度
tldr: 该文针对视觉语言模型中大量视觉token带来高昂计算开销的问题，指出现有方法多在较晚阶段剪枝，难以同时获得延迟降低与精度保持。作者提出QuietPrune，在视觉Transformer内部执行查询引导的早期token剪枝，并设计轻量适配器对投影器做逆变换，把上下文查询映射到视觉域以缓解早期剪枝的语义损失。实验表明该方法在显著降低视觉token数量与推理延迟的同时保持了下游任务精度，为多模态模型的视觉token压缩与剪枝提供了有效方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3556, \"height\": 2365}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 3000, \"height\": 3600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 3000, \"height\": 3600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 628, \"height\": 608}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 628, \"height\": 608}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 628, \"height\": 606}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 2988, \"height\": 996}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 1202, \"height\": 404}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 1200, \"height\": 404}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 7200, \"height\": 2400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 7200, \"height\": 2400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 7200, \"height\": 2400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-gao-quietprune-query-guided-early-token-pruning-for-vision-language-models-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 2718, \"height\": 1898}]"
motivation: 视觉语言模型中视觉token数量庞大导致计算开销高，而现有晚期剪枝方法难以兼顾延迟下降与精度保持。
method: 提出查询引导的早期剪枝方法，在ViT内部移除冗余token，并用投影器逆变换的轻量适配器缓解语义损失。
result: 实验显示该方法在显著减少视觉token与推理延迟的同时维持了较好的下游任务精度。
conclusion: 在视觉编码早期引入查询引导剪枝可同时实现效率提升与精度保持，为视觉token压缩提供新思路。
---

## Abstract
Vision-language models (VLMs) demonstrate powerful capabilities in multimodal tasks. However, the large number of visual tokens imposes a significant computational cost. In this paper, we propose QuietPrune, a QUery-guIded Early Token Pruning method to remove redundant visual tokens within VLMs, thereby enhancing computational efficiency. Unlike previous late pruning methods, we recognize that implementing early pruning within the vision transformer (ViT) can achieve benefits in both latency reduction and accuracy maintenance. To address the semantic loss problem in early pruning, we design a lightweight adapter by performing an inverse transformation of the projector in VLMs. The proposed adapter converts the contextual query into a visual domain [Q-CLS] (Query [CLS]) token, providing textual guidance for ViT pruning. During pruning, we further introduce a semi-structured pruning scheme based on visual-textual relevance. Specifically, we group spatially adjacent 2 x2 tokens to accommodate the visual token merging operation prevalent in mainstream VLMs. We use the mean attention scores between the [Q-CLS] token and the visual tokens as the relevance metric for each group, avoiding additional computation. Pruning is then applied at the group level based on the relevance score, preserving positional continuity. After pruning, we aggregate the redundant tokens into a single token to maintain context cues. Our method achieves up to 19.0% reduction in prefill latency while outperforming 4.2% in accuracy on the recent Qwen3-VL and InternVL3 series compared to existing late pruning methods.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以查询引导的早期剪枝移除冗余视觉token并保持精度。

### 2. 核心内容
该文针对视觉语言模型中大量视觉token带来高昂计算开销的问题，指出现有方法多在较晚阶段剪枝，难以同时获得延迟降低与精度保持。作者提出QuietPrune，在视觉Transformer内部执行查询引导的早期token剪枝，并设计轻量适配器对投影器做逆变换，把上下文查询映射到视觉域以缓解早期剪枝的语义损失。实验表明该方法在显著降低视觉token数量与推理延迟的同时保持了下游任务精度，为多模态模型的视觉token压缩与剪枝提供了有效方案。

### 3. 对应检索需求
What performance loss occurs when reducing visual input tokens in multimodal large language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Gao_QuietPrune_Query-Guided_Early_Token_Pruning_for_Vision-Language_Models_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Gao_QuietPrune_Query-Guided_Early_Token_Pruning_for_Vision-Language_Models_CVPR_2026_paper.html)

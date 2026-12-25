---
title: Cross Modal Fine-grained Alignment via Granularity-aware and Region-uncertain Modeling
title_zh: 基于粒度感知与区域不确定性建模的跨模态细粒度对齐
authors: "Jiale Liu, Haoming Zhou, Yishu Liu, Bingzhi Chen, Yuncheng Jiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39544/43505"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 粒度感知的跨模态令牌重要性与区域-文本对应建模
tldr: 细粒度图文对齐要求局部视觉区域与文本令牌精确对应，但现有方法存在注意力噪声大、跨模态关系建模过于简化的问题。作者指出模态内令牌重要性评估机制缺失与细粒度不确定性建模不足两大局限，提出粒度感知与区域不确定性建模的跨模态对齐方法。实验表明该方法在复杂场景下泛化更好、对齐更精确，为细粒度跨模态对应关系建模提供了新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 细粒度图文对齐受限于注意力噪声大与跨模态关系建模过于简化，难以精确对应局部区域与文本。
method: 引入模态内令牌重要性评估机制与细粒度区域不确定性建模，实现粒度感知的跨模态对齐。
result: 在复杂场景下取得更好的泛化能力与细粒度对齐精度。
conclusion: 为跨模态细粒度对应关系与不确定性建模提供新思路。
---

## Abstract
Fine-grained image-text alignment is a pivotal challenge in multimodal learning, underpinning key applications such as visual question answering, image captioning, and vision-language navigation. Unlike global alignment, fine-grained alignment requires precise correspondence between localized visual regions and textual tokens, often hindered by noisy attention mechanisms and oversimplified modeling of cross-modal relationships. In this work, we identify two fundamental limitations of existing approaches: the lack of robust intra-modal mechanisms to assess the significance of visual and textual tokens, leading to poor generalization in complex scenes; and the absence of fine-grained uncertainty modeling, which fails to capture the one-to-many and many-to-one nature of region-word correspondences. To address these issues, we propose a unified approach that incorporates significance-aware and granularity-aware modeling and region-level uncertainty modeling. Our method leverages modality-specific biases to identify salient features without relying on brittle cross-modal attention, and represents region features as a mixture of Gaussian distributions to capture fine-grained uncertainty. Extensive experiments on Flickr30K and MS-COCO demonstrate that our approach achieves state-of-the-art performance across various backbone architectures, significantly enhancing the robustness and interpretability of fine-grained image-text alignment.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
粒度感知的跨模态令牌重要性与区域-文本对应建模。

### 2. 核心内容
细粒度图文对齐要求局部视觉区域与文本令牌精确对应，但现有方法存在注意力噪声大、跨模态关系建模过于简化的问题。作者指出模态内令牌重要性评估机制缺失与细粒度不确定性建模不足两大局限，提出粒度感知与区域不确定性建模的跨模态对齐方法。实验表明该方法在复杂场景下泛化更好、对齐更精确，为细粒度跨模态对应关系建模提供了新思路。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39544](https://ojs.aaai.org/index.php/AAAI/article/view/39544)

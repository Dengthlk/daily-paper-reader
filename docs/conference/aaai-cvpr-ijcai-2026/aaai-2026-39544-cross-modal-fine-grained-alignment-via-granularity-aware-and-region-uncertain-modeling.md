---
title: Cross Modal Fine-grained Alignment via Granularity-aware and Region-uncertain Modeling
title_zh: 通过粒度感知与区域不确定性建模的跨模态细粒度对齐
authors: "Jiale Liu, Haoming Zhou, Yishu Liu, Bingzhi Chen, Yuncheng Jiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39544/43505"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 细粒度区域-文本对齐与跨模态Token对应
tldr: 该文针对细粒度图像-文本对齐中视觉与文本Token重要性评估不足、跨模态关系建模过于简化的问题，提出粒度感知与区域不确定性建模方法，通过评估模态内Token显著性并显式建模区域级不确定性来建立局部视觉区域与文本Token的精确对应。实验在视觉问答、图像描述等任务上验证了该方法对复杂场景对齐的有效性，为细粒度跨模态理解提供可迁移的对齐机制。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 细粒度对齐需要局部视觉区域与文本Token精确对应，但现有注意力噪声大且关系建模简化。
method: 提出粒度感知与区域不确定性建模，评估模态内Token显著性并建模区域级不确定性。
result: 在视觉问答、图像描述和视觉语言导航等任务上取得更优的细粒度对齐表现。
conclusion: 该工作表明显式建模Token显著性与区域不确定性可提升跨模态细粒度对齐。
---

## Abstract
Fine-grained image-text alignment is a pivotal challenge in multimodal learning, underpinning key applications such as visual question answering, image captioning, and vision-language navigation. Unlike global alignment, fine-grained alignment requires precise correspondence between localized visual regions and textual tokens, often hindered by noisy attention mechanisms and oversimplified modeling of cross-modal relationships. In this work, we identify two fundamental limitations of existing approaches: the lack of robust intra-modal mechanisms to assess the significance of visual and textual tokens, leading to poor generalization in complex scenes; and the absence of fine-grained uncertainty modeling, which fails to capture the one-to-many and many-to-one nature of region-word correspondences. To address these issues, we propose a unified approach that incorporates significance-aware and granularity-aware modeling and region-level uncertainty modeling. Our method leverages modality-specific biases to identify salient features without relying on brittle cross-modal attention, and represents region features as a mixture of Gaussian distributions to capture fine-grained uncertainty. Extensive experiments on Flickr30K and MS-COCO demonstrate that our approach achieves state-of-the-art performance across various backbone architectures, significantly enhancing the robustness and interpretability of fine-grained image-text alignment.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
细粒度区域-文本对齐与跨模态Token对应。

### 2. 核心内容
该文针对细粒度图像-文本对齐中视觉与文本Token重要性评估不足、跨模态关系建模过于简化的问题，提出粒度感知与区域不确定性建模方法，通过评估模态内Token显著性并显式建模区域级不确定性来建立局部视觉区域与文本Token的精确对应。实验在视觉问答、图像描述等任务上验证了该方法对复杂场景对齐的有效性，为细粒度跨模态理解提供可迁移的对齐机制。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39544](https://ojs.aaai.org/index.php/AAAI/article/view/39544)

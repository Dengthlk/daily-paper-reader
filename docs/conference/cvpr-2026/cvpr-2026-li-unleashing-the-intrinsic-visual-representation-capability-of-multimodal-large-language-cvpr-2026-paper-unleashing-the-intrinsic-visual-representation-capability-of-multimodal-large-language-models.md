---
title: Unleashing the Intrinsic Visual Representation Capability of Multimodal Large Language Models
title_zh: 释放多模态大模型内在的视觉表征能力
authors: "Li, Hengzhuang, Zhang, Xinsong, Peng, Qiming, Luo, Bin, Hu, Han, Jiang, Dengyang, Ye, Han-Jia, Zhang, Teng, Jin, Hai"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Unleashing_the_Intrinsic_Visual_Representation_Capability_of_Multimodal_Large_Language_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 深层视觉信息被文本压制导致幻觉与跨模态失衡
tldr: 针对多模态大模型中视觉信息在深层被文本表征压制、导致视觉性能下降与幻觉的模态失衡问题，本文提出潜在视觉重建训练框架 LaVer。该方法通过引入直接的视觉监督信号，促使模型学习更具判别性的视觉表征，缓解视觉表示逐层同质化。作者指出这一失衡源于训练过度依赖下一文本 token 预测。该工作为缓解跨模态失衡提供了新的训练范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 809, \"height\": 809}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 809, \"height\": 809}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 809, \"height\": 809}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 809, \"height\": 809}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 1500, \"height\": 1500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 1500, \"height\": 1500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-unleashing-the-intrinsic-visual-representation-capability-of-multimodal-large-language-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 1000, \"height\": 1000}]"
motivation: 多模态大模型存在模态失衡，视觉信息在深层被文本表征压制，导致视觉性能下降和幻觉，根源在于缺乏直接视觉监督。
method: 提出潜在视觉重建训练框架 LaVer，通过直接视觉监督信号增强模型学习判别性视觉表征的能力。
result: 该框架缓解了视觉表示的逐层同质化，提升了多模态大模型的视觉表征与细粒度视觉任务表现。
conclusion: 该工作表明引入视觉监督可有效释放多模态大模型内在的视觉能力。
---

## Abstract
Multimodal Large Language Models (MLLMs) have demonstrated remarkable proficiency in multimodal tasks.Despite their impressive performance, MLLMs suffer from the modality imbalance issue, where visual information is often underutilized compared to textual representations in deeper layers, leading to degraded visual performance or hallucinations.This issue stems from the predominant reliance on next-text-token-prediction during training, which fails to provide direct visual supervisory signals, resulting in progressive homogenization of visual representations throughout the layers.To this end, we propose Latent Visual Reconstruction (LaVer), a novel training framework that facilitates MLLMs in learning more discriminative visual representations via masked image modeling in the joint latent semantic space of LLM.Our method offers direct visual activation to MLLMs, which exhibit increased visual attention allocation, indicating enhanced utilization of visual information.Extensive experiments across diverse benchmarks prove the superiority of our approach in various scenarios, especially those requiring dense visual capabilities.Code will be publicly available upon publication.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
深层视觉信息被文本压制导致幻觉与跨模态失衡。

### 2. 核心内容
针对多模态大模型中视觉信息在深层被文本表征压制、导致视觉性能下降与幻觉的模态失衡问题，本文提出潜在视觉重建训练框架 LaVer。该方法通过引入直接的视觉监督信号，促使模型学习更具判别性的视觉表征，缓解视觉表示逐层同质化。作者指出这一失衡源于训练过度依赖下一文本 token 预测。该工作为缓解跨模态失衡提供了新的训练范式。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_Unleashing_the_Intrinsic_Visual_Representation_Capability_of_Multimodal_Large_Language_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Unleashing_the_Intrinsic_Visual_Representation_Capability_of_Multimodal_Large_Language_CVPR_2026_paper.html)

---
title: "Breaking the Illusion: When Positive Meets Negative in Multimodal Decoding"
title_zh: 打破幻觉：当正向与负向在 multimodal 解码中相遇
authors: "Jiang, Yubo, An, Yitong, Yang, Xin, Wuerkaixi, Abudukelimu, Cheng, Xuxin, Xie, Fengying, Jiang, Zhiguo, Liu, Cao, Zeng, Ke, Zhang, Haopeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_Breaking_the_Illusion_When_Positive_Meets_Negative_in_Multimodal_Decoding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 通过注意力分析揭示视觉特征被低估，进而导致物体幻觉
tldr: 该文关注视觉语言模型因过度依赖语言先验而频发物体幻觉的问题，并通过分析发现模型对视觉特征的注意力权重存在系统性不足。为此提出免训练的PNP解码框架，在解码阶段以双路对比进行干预：正向路径用多层注意力放大显著视觉证据，负向路径识别并压制幻觉源头。实验表明该方法在多个基准上明显降低幻觉率并提升视觉忠实度。其意义在于从注意力分配角度解释了幻觉成因并给出推理时修正方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 2891, \"height\": 2299}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 3458, \"height\": 1377}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 5943, \"height\": 3543}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 6299, \"height\": 2696}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 8192, \"height\": 2537}]"
motivation: 视觉语言模型过度依赖语言先验，视觉特征注意力被低估，从而产生物体幻觉。
method: 提出免训练的正负解码框架，正向路径放大视觉证据，负向路径抑制幻觉来源。
result: 实验表明该双路对比解码能显著降低物体幻觉并提升描述与视觉的一致性。
conclusion: 注意力层面的视觉证据不足是幻觉的重要成因，可通过解码干预加以修正。
---

## Abstract
Vision-Language Models (VLMs) are frequently undermined by object hallucination--generating content that contradicts visual reality--due to an over-reliance on linguistic priors. We introduce Positive-and-Negative Decoding (PND), a training-free inference framework that intervenes directly in the decoding process to enforce visual fidelity. PND is motivated by our key finding of a critical attention deficit in VLMs, where visual features are empirically under-weighted. Our framework corrects this via a dual-path contrast: The positive path amplifies salient visual evidence using multi-layer attention to encourage faithful descriptions, directly counteracting the attention deficit. Simultaneously, the negative path identifies and degrades the core object's features to create a strong counterfactual, which penalizes ungrounded, prior-dominant generation. By contrasting the model's outputs from these two perspectives at each step, PND steers generation towards text that is not just linguistically probable, but visually factual. Extensive experiments on benchmarks like POPE, MME, and CHAIR show that PND achieves state-of-the-art performance with up to 6.5% accuracy improvement, substantially reducing object hallucination while also enhancing descriptive detail--all without requiring any model retraining. The method generalizes effectively across diverse VLM architectures including LLaVA, InstructBLIP, InternVL, and Qwen-VL.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过注意力分析揭示视觉特征被低估，进而导致物体幻觉。

### 2. 核心内容
该文关注视觉语言模型因过度依赖语言先验而频发物体幻觉的问题，并通过分析发现模型对视觉特征的注意力权重存在系统性不足。为此提出免训练的PNP解码框架，在解码阶段以双路对比进行干预：正向路径用多层注意力放大显著视觉证据，负向路径识别并压制幻觉源头。实验表明该方法在多个基准上明显降低幻觉率并提升视觉忠实度。其意义在于从注意力分配角度解释了幻觉成因并给出推理时修正方案。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_Breaking_the_Illusion_When_Positive_Meets_Negative_in_Multimodal_Decoding_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_Breaking_the_Illusion_When_Positive_Meets_Negative_in_Multimodal_Decoding_CVPR_2026_paper.html)

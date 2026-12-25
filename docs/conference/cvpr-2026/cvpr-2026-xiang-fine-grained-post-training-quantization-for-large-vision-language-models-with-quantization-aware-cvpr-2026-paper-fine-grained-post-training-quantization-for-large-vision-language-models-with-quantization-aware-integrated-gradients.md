---
title: Fine-Grained Post-Training Quantization for Large Vision Language Models with Quantization-Aware Integrated Gradients
title_zh: 基于量化感知积分梯度的大型视觉语言模型细粒度后训练量化
authors: "Xiang, Ziwei, Zeng, Fanhu, Fang, Hongjian, Wang, Rui-Qi, Chen, Renxing, Zhu, Yanan, Chen, Yi, Yang, Peipei, Zhang, Xu-Yao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_Fine-Grained_Post-Training_Quantization_for_Large_Vision_Language_Models_with_Quantization-Aware_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 5.0
evidence: 面向大型视觉语言模型压缩的token级敏感性分析
tldr: 针对大型视觉语言模型计算与显存开销大、而现有后训练量化方法只在模态层面衡量token敏感性、无法刻画跨token复杂交互的问题，本文提出细粒度量化方法。该方法引入量化感知的积分梯度来定量衡量token级量化误差，从而更准确识别模型内部跨模态token交互中的敏感单元。实验表明该方案在压缩模型的同时更好地保持了多模态下游任务性能。该工作为视觉语言模型的低比特压缩与token级误差分析提供了新的量化视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 472, \"height\": 368}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 472, \"height\": 367}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 590, \"height\": 580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 590, \"height\": 580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 596, \"height\": 580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 598, \"height\": 580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 591, \"height\": 580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 590, \"height\": 580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 592, \"height\": 580}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-fine-grained-post-training-quantization-for-large-vision-language-models-with-quantization-aware-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 591, \"height\": 580}]"
motivation: 大型视觉语言模型部署开销大，而现有量化方法只在模态层面衡量敏感性，忽略token间交互。
method: 本文提出基于量化感知积分梯度的细粒度后训练量化方法，在token层面定量衡量量化误差。
result: 实验表明该方法在压缩模型规模的同时更好地保持了多模态任务的性能表现。
conclusion: 该工作为视觉语言模型的高效低比特压缩与token级误差分析提供了新思路。
---

## Abstract
Large Vision Language Models (LVLMs) have achieved remarkable success in a wide range of downstream tasks that require multimodal interaction, but their powerful capabilities come with substantial computational and memory overhead, which hinders practical deployment. Among numerous acceleration techniques, post-training quantization is a popular and effective strategy for reducing memory cost and accelerating inference. However, existing LVLM quantization methods typically measure token sensitivity at the modality level, which fails to capture the rich and complex cross-token interactions and falls short in quantitatively measuring the quantization error at the token level. As tokens interact within the model, the distinction between modalities gradually diminishes, suggesting the need for fine-grained calibration. Inspired by axiomatic attribution in mechanistic interpretability, we introduce a fine-grained quantization strategy based on Quantization-aware Integrated Gradients (QIG), which leverages integrated gradients to quantitatively evaluate token sensitivity and push the granularity from modality level to token level, reflecting both inter-modality and intra-modality dynamics. Extensive experiments on multiple LVLMs under both W4A8 and W3A16 settings show that our method consistently improves accuracy across models and benchmarks with negligible latency overhead. For example, under 3-bit weight-only quantization, our method improves the average accuracy of LLaVA-onevision-7B by 1.60%, reducing the gap to its full-precision counterpart to only 1.33%. The code is available at https://github.com/ucas-xiang/QIG.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向大型视觉语言模型压缩的token级敏感性分析。

### 2. 核心内容
针对大型视觉语言模型计算与显存开销大、而现有后训练量化方法只在模态层面衡量token敏感性、无法刻画跨token复杂交互的问题，本文提出细粒度量化方法。该方法引入量化感知的积分梯度来定量衡量token级量化误差，从而更准确识别模型内部跨模态token交互中的敏感单元。实验表明该方案在压缩模型的同时更好地保持了多模态下游任务性能。该工作为视觉语言模型的低比特压缩与token级误差分析提供了新的量化视角。

### 3. 对应检索需求
multimodal large language model efficiency and accuracy under input reduction。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Fine-Grained_Post-Training_Quantization_for_Large_Vision_Language_Models_with_Quantization-Aware_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Fine-Grained_Post-Training_Quantization_for_Large_Vision_Language_Models_with_Quantization-Aware_CVPR_2026_paper.html)

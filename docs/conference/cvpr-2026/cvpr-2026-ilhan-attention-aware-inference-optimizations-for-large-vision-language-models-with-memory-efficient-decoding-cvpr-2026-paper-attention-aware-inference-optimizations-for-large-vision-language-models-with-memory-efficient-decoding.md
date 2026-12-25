---
title: Attention-aware Inference Optimizations for Large Vision-Language Models with Memory-efficient Decoding
title_zh: 面向大型视觉语言模型的注意力感知推理优化与显存高效解码
authors: "Ilhan, Fatih, Liu, Gaowen, Kompella, Ramana Rao, Tekin, Selim Furkan, Huang, Tiansheng, Yahn, Zachary, Xu, Yichang, Liu, Ling"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ilhan_Attention-aware_Inference_Optimizations_for_Large_Vision-Language_Models_with_Memory-efficient_Decoding_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 6.0
evidence: 面向大量视觉token与高分辨率图像的注意力感知优化
tldr: 针对大型视觉语言模型在解码阶段因视觉与文本token序列过长而产生严重显存开销的问题，本文提出AttentionPack这一自适应、注意力感知的推理优化框架。该方法面向多高分辨率图像或视频的长上下文任务，围绕大量视觉输入及其交互带来的挑战设计显存高效解码策略。实验表明该框架能在保持多模态推理性能的同时显著降低解码显存占用并提升效率。该工作为视觉token规模增长场景下的部署效率提供了可行方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 2414, \"height\": 1244}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1080, \"height\": 805}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 511, \"height\": 655}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 700, \"height\": 300}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 2000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 1172, \"height\": 482}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 2125, \"height\": 797}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 1466, \"height\": 766}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ilhan-attention-aware-inference-optimizations-for-large-vision-language-models-with-memory-efficient-decoding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 1438, \"height\": 475}]"
motivation: 大型视觉语言模型在多模态推理时，长视觉与文本token序列导致解码阶段显存开销巨大。
method: 本文提出AttentionPack自适应注意力感知优化框架，针对大量视觉输入设计显存高效解码机制。
result: 该方法在多高分辨率图像与视频的长上下文任务中降低了显存占用并提升了解码效率。
conclusion: AttentionPack为视觉输入规模庞大的视觉语言模型推理部署提供了高效的显存优化途径。
---

## Abstract
Large Vision-Language Models (VLMs) have achieved remarkable success in multi-modal reasoning, but their inference time efficiency remains a significant challenge due to the memory overhead during decoding, especially when the query and answer of VLMs consist of long sequences of visual and text tokens. This paper presents AttentionPack, an adaptive and attention-aware optimization framework tailored for large vision-language models with improving memory-efficiency during decoding, focusing on addressing the challenges due to the increased high number of visual inputs and interactions, particularly in long-context tasks with multiple high-resolution images or videos. AttentionPack is novel in two aspects: (i) We introduce a multi-head attention compaction method for economically storing key and value matrices by exploiting the implicit low-rank structure, and (ii) we develop a token-specific attention-aware decompression mechanism to reduce latency overhead. Experimental results on multiple benchmarks demonstrate that AttentionPack improves memory efficiency by up to 8x, enabling higher batch sizes and faster batch inference while preserving the model output quality or longer context lengths for superior retrieval performance. We also report the effectiveness of AttentionPack combined with eviction, quantization and kernel fusion, showing further efficiency gains for resource-limited environments.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向大量视觉token与高分辨率图像的注意力感知优化。

### 2. 核心内容
针对大型视觉语言模型在解码阶段因视觉与文本token序列过长而产生严重显存开销的问题，本文提出AttentionPack这一自适应、注意力感知的推理优化框架。该方法面向多高分辨率图像或视频的长上下文任务，围绕大量视觉输入及其交互带来的挑战设计显存高效解码策略。实验表明该框架能在保持多模态推理性能的同时显著降低解码显存占用并提升效率。该工作为视觉token规模增长场景下的部署效率提供了可行方案。

### 3. 对应检索需求
multimodal large language model efficiency and accuracy under input reduction。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Ilhan_Attention-aware_Inference_Optimizations_for_Large_Vision-Language_Models_with_Memory-efficient_Decoding_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Ilhan_Attention-aware_Inference_Optimizations_for_Large_Vision-Language_Models_with_Memory-efficient_Decoding_CVPR_2026_paper.html)

---
title: "Revisiting Multimodal KV Cache Compression: A Frequency-Domain-Guided Outlier-KV-Aware Approach"
title_zh: 重审多模态 KV 缓存压缩：频域引导的离群 KV 感知方法
authors: "Yang, Yaoxin, Ye, Peng, Tan, Xudong, Tu, Chongjun, Zhao, Maosen, Hao, Jia, Chen, Tao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Revisiting_Multimodal_KV_Cache_Compression_A_Frequency-Domain-Guided_Outlier-KV-Aware_Approach_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 5.0
evidence: 压缩多模态视觉 KV 缓存以降低推理开销
tldr: 针对多模态大模型因视觉输入长度增长而使 KV 缓存开销巨大的问题，本文从 KV 矩阵分布角度重新审视多模态缓存压缩。作者发现多模态 KV 矩阵的频域能量主要集中在低频，于是用低通滤波提取主能量，并结合离群 KV 感知的压缩策略。该方法兼容 FlashAttention 等高效注意力内核，同时考虑值向量对注意力输出的贡献。实验表明可在保持性能的同时显著降低多模态推理开销。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-revisiting-multimodal-kv-cache-compression-a-frequency-domain-guided-outlier-kv-aware-approach-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 668, \"height\": 370}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-revisiting-multimodal-kv-cache-compression-a-frequency-domain-guided-outlier-kv-aware-approach-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 668, \"height\": 370}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-revisiting-multimodal-kv-cache-compression-a-frequency-domain-guided-outlier-kv-aware-approach-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 666, \"height\": 553}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-revisiting-multimodal-kv-cache-compression-a-frequency-domain-guided-outlier-kv-aware-approach-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 663, \"height\": 553}]"
motivation: 多模态大模型的 KV 缓存随视觉输入长度线性增长带来巨大推理开销，现有基于注意力分数的压缩方法不兼容高效内核。
method: 从 KV 矩阵分布入手，用低通滤波提取低频主能量并结合离群 KV 感知策略压缩多模态缓存。
result: 该方法兼容 FlashAttention 等高效注意力实现，并在压缩视觉缓存的同时保持模型性能。
conclusion: 频域视角为多模态 KV 缓存压缩提供了兼顾效率与兼容性的新方案。
---

## Abstract
Multimodal large language models suffer from substantial inference overhead since multimodal KV Cache grows proportionally with the visual input length. Existing multimodal KV cache compression methods mostly rely on attention score to reduce cache size, which makes them are incompatible with established efficient attention kernels (e.g., FlashAttention) and ignores the contribution of value vectors to the attention output. In this work, we revisit multimodal KV cache compression from the perspective of the KV matrices' distribution. First, we observe that frequency-domain energy of multimodal KV matrices is predominantly concentrated in low-frequency and extract this principal energy via a low-pass filter. Further, we find that removing KV pairs that deviate substantially from this principal energy leads to a pronounced performance drop, which we define as Outlier KVs. Considering Outlier KVs are more likely to encode features critical for inference, we propose FlashCache, a frequency-domain-guided, Outlier-KV-aware KV Cache compression framework. First, we introduce an Outlier KV Recognition Module that models the principal component of multimodal KV matrices in the frequency domain and preferentially retains KV pairs that significantly deviate from it. Furthermore, Dynamic Budget Allocation Module is designed to adaptively determine the per-layer KV cache size to retain more Outlier KVs. Experiments on multiple MLLMs and benchmarks demonstrate that FlashCache outperforms state-of-the-art multimoal KV compression methods, achieving up to 1.69x faster decoding with 80% lower KV memory usage while maintaining task performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
压缩多模态视觉 KV 缓存以降低推理开销。

### 2. 核心内容
针对多模态大模型因视觉输入长度增长而使 KV 缓存开销巨大的问题，本文从 KV 矩阵分布角度重新审视多模态缓存压缩。作者发现多模态 KV 矩阵的频域能量主要集中在低频，于是用低通滤波提取主能量，并结合离群 KV 感知的压缩策略。该方法兼容 FlashAttention 等高效注意力内核，同时考虑值向量对注意力输出的贡献。实验表明可在保持性能的同时显著降低多模态推理开销。

### 3. 对应检索需求
performance degradation from input compression in multimodal large language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Revisiting_Multimodal_KV_Cache_Compression_A_Frequency-Domain-Guided_Outlier-KV-Aware_Approach_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Revisiting_Multimodal_KV_Cache_Compression_A_Frequency-Domain-Guided_Outlier-KV-Aware_Approach_CVPR_2026_paper.html)

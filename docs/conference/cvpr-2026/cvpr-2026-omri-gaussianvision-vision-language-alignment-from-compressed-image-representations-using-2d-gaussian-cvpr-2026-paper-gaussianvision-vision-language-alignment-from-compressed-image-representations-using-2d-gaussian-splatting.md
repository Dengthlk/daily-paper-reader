---
title: "GaussianVision: Vision-Language Alignment from Compressed Image Representations using 2D Gaussian Splatting"
title_zh: GaussianVision：基于二维高斯泼溅压缩图像表示的视觉语言对齐
authors: "Omri, Yasmine, Ding, Connor, Weissman, Tsachy, Tambe, Thierry"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Omri_GaussianVision_Vision-Language_Alignment_from_Compressed_Image_Representations_using_2D_Gaussian_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 5.0
evidence: 用压缩图像表示避免 patch 化 token 序列暴涨并降低输入开销
tldr: 针对视觉语言流程中密集 RGB 传输代价高且 patch 化 tokenization 导致序列长度爆炸的问题，本文探索以二维高斯泼溅作为新的视觉基底，用一组彩色各向异性高斯参数化图像，形成紧凑且空间自适应的表示，并构建可扩展的对齐流程。实验显示该压缩表示能在降低传输与注意力开销的同时完成视觉语言对齐，为高分辨率输入下的效率与精度平衡提供了替代方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-omri-gaussianvision-vision-language-alignment-from-compressed-image-representations-using-2d-gaussian-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 802, \"height\": 543}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-omri-gaussianvision-vision-language-alignment-from-compressed-image-representations-using-2d-gaussian-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 466, \"height\": 607}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-omri-gaussianvision-vision-language-alignment-from-compressed-image-representations-using-2d-gaussian-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 2660, \"height\": 609}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-omri-gaussianvision-vision-language-alignment-from-compressed-image-representations-using-2d-gaussian-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 735, \"height\": 334}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-omri-gaussianvision-vision-language-alignment-from-compressed-image-representations-using-2d-gaussian-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 2400, \"height\": 1254}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-omri-gaussianvision-vision-language-alignment-from-compressed-image-representations-using-2d-gaussian-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 1224, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-omri-gaussianvision-vision-language-alignment-from-compressed-image-representations-using-2d-gaussian-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 7766, \"height\": 2610}]"
motivation: 像素域视觉语言流程存在密集 RGB 传输成本高和 patch 化 token 序列过长两大结构性低效。
method: 采用二维高斯泼溅将图像参数化为紧凑、空间自适应的各向异性高斯集合，并构建可扩展的视觉语言对齐流程。
result: 在压缩图像表示下实现视觉语言对齐，显著降低传输与序列长度开销。
conclusion: 为视觉语言模型提供了紧凑、空间自适应的视觉输入表示替代方案。
---

## Abstract
Modern vision-language pipelines are driven by RGB vision encoders trained on massive image-text corpora. While these pipelines have enabled impressive zero-shot capabilities and strong transfer across tasks, they still inherit two structural inefficiencies from the pixel domain: (i) transmitting dense RGB images from edge devices to the cloud is energy-intensive and costly, and (ii) patch-based tokenization explodes sequence length, stressing attention budgets and context limits. We explore 2D Gaussian Splatting (2DGS) as an alternative visual substrate for alignment: a compact, spatially adaptive representation that parameterizes images by a set of colored anisotropic Gaussians. We develop a scalable 2DGS pipeline with structured initialization, luminance-aware pruning, and batched CUDA kernels, achieving over 90x faster fitting and 97% GPU utilization compared to prior implementations. We further adapt contrastive language-image pre-training (CLIP) to 2DGS by reusing a frozen RGB-based transformer backbone with a lightweight splat-aware input stem and a perceiver resampler, training only 9.7 - 13.8% of the total parameters. On a 12.8M dataset from DataComp, GS encoders yield competitive zero-shot performance on 38 datasets from the CLIP benchmark while compressing inputs 3-23.5x relative to pixels. When integrated into a full end-to-end LLaVA-style visual-language model (VLM), GS encoders consistently outperform the RGB VLM baseline across six VQA benchmarks, often with reduced token counts, demonstrating that a transmission-efficient, structured Gaussian representation can match or surpass pixel-based models in downstream multimodal reasoning. Our codebase can be found at https://github.com/ Tambe-Lab/GaussianVision.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用压缩图像表示避免 patch 化 token 序列暴涨并降低输入开销。

### 2. 核心内容
针对视觉语言流程中密集 RGB 传输代价高且 patch 化 tokenization 导致序列长度爆炸的问题，本文探索以二维高斯泼溅作为新的视觉基底，用一组彩色各向异性高斯参数化图像，形成紧凑且空间自适应的表示，并构建可扩展的对齐流程。实验显示该压缩表示能在降低传输与注意力开销的同时完成视觉语言对齐，为高分辨率输入下的效率与精度平衡提供了替代方案。

### 3. 对应检索需求
multimodal large language model efficiency and accuracy under input reduction。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Omri_GaussianVision_Vision-Language_Alignment_from_Compressed_Image_Representations_using_2D_Gaussian_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Omri_GaussianVision_Vision-Language_Alignment_from_Compressed_Image_Representations_using_2D_Gaussian_CVPR_2026_paper.html)

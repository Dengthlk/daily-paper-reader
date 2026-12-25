---
title: "UltraFlux: Data-Model Co-Design for High-quality Native 4K Text-to-Image Generation across Diverse Aspect Ratios"
title_zh: UltraFlux：面向多长宽比高质量原生4K文生图的数据-模型协同设计
authors: "Ye, Tian, Fei, Song, Zhu, Lei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ye_UltraFlux_Data-Model_Co-Design_for_High-quality_Native_4K_Text-to-Image_Generation_across_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 原生4K生成并采用二维旋转位置编码
tldr: 扩散Transformer在约1K分辨率表现良好，但直接扩展到多长宽比的原生4K时会同时暴露位置编码、VAE压缩与优化三方面的耦合失效。作者提出UltraFlux，构建含百万张4K图像的多长宽比数据集，并将Resonance二维RoPE与YaRN、分辨率感知采样结合进行数据-模型协同设计。实验表明该方案在多种长宽比下显著提升原生4K生成质量。该工作说明位置编码与分辨率缩放需协同处理，对高分辨率视觉编码具有参考价值。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3840, \"height\": 3840}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 3840, \"height\": 3840}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 3840, \"height\": 3840}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1920, \"height\": 3840}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 3840, \"height\": 1920}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 3840, \"height\": 1920}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 3840, \"height\": 7680}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 295, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 900, \"height\": 1200}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1599, \"height\": 1199}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 4845, \"height\": 969}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 4845, \"height\": 969}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ye-ultraflux-data-model-co-design-for-high-quality-native-4k-text-to-image-generation-across-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 4845, \"height\": 969}]"
motivation: 扩散模型扩展到原生4K时位置编码、VAE压缩与优化相互耦合，单独改进任一项效果有限。
method: 提出UltraFlux，构建百万级4K多长宽比数据集，并将Resonance二维RoPE与YaRN及分辨率感知采样结合。
result: 在多种长宽比的原生4K生成任务上取得更高质量，验证了协同设计的必要性。
conclusion: 高分辨率视觉生成需位置编码、压缩与数据分布协同设计，而非单点修补。
---

## Abstract
Diffusion transformers have recently delivered strong text-to-image generation around 1K resolution, but we show that extending them to native 4K across diverse aspect ratios exposes a tightly coupled failure mode spanning positional encoding, VAE compression, and optimization. Tackling any of these factors in isolation leaves substantial quality on the table. We therefore take a data--model co-design view and introduce UltraFlux, a Flux-based DiT trained natively at 4K on MultiAspect-4K-1M, a 1M-image 4K corpus with controlled multi-AR coverage, bilingual captions, and rich VLM/IQA metadata for resolution- and AR-aware sampling. On the model side, UltraFlux couples (i) Resonance 2D RoPE with YaRN for training-window-, frequency-, and AR-aware positional encoding at 4K; (ii) a simple, non-adversarial VAE post-training scheme that improves 4K reconstruction fidelity; (iii) an SNR-Aware Huber Wavelet objective that rebalances gradients across timesteps and frequency bands; and (iv) a Stage-wise Aesthetic Curriculum Learning strategy that concentrates high-aesthetic supervision on high-noise steps governed by the model prior. Together, these components yield a stable, detail-preserving 4K DiT that generalizes across wide, square, and tall ARs. On the Aesthetic-Eval@4096 benchmark and multi-AR 4K settings, UltraFlux consistently outperforms strong open-source baselines across fidelity, aesthetic, and alignment metrics, and--with a LLM prompt refiner--matches or surpasses the proprietary Seedream 4.0.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
原生4K生成并采用二维旋转位置编码。

### 2. 核心内容
扩散Transformer在约1K分辨率表现良好，但直接扩展到多长宽比的原生4K时会同时暴露位置编码、VAE压缩与优化三方面的耦合失效。作者提出UltraFlux，构建含百万张4K图像的多长宽比数据集，并将Resonance二维RoPE与YaRN、分辨率感知采样结合进行数据-模型协同设计。实验表明该方案在多种长宽比下显著提升原生4K生成质量。该工作说明位置编码与分辨率缩放需协同处理，对高分辨率视觉编码具有参考价值。

### 3. 对应检索需求
native-resolution visual encoding with 2D rotary position embeddings and window attention。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Ye_UltraFlux_Data-Model_Co-Design_for_High-quality_Native_4K_Text-to-Image_Generation_across_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Ye_UltraFlux_Data-Model_Co-Design_for_High-quality_Native_4K_Text-to-Image_Generation_across_CVPR_2026_paper.html)

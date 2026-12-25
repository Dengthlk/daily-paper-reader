---
title: "LacTokGen: Latent Consistency Tokenizer for 1024-pixel Image Generation by 256 Tokens"
title_zh: LacTokGen：用256个Token生成1024像素图像的潜在一致性分词器
authors: "Xie, Qingsong, Zhang, Luyuan, Zhang, Zhao, Li, Siyuan, Huang, Zhe, Yang, Zhenyu, Lu, Haonan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xie_LacTokGen_Latent_Consistency_Tokenizer_for_1024-pixel_Image_Generation_by_256_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 面向自回归生成的高分辨率图像Token化与16倍压缩
tldr: 高分辨率图像生成常需大量Token，而减少Token又会损失细节。本文提出潜在一致性分词器LacTokGen，将离散视觉Token与预训练潜在扩散模型的紧凑潜空间连接，用256个Token表示1024×1024图像，实现相对VQGAN约16倍压缩。该工作为高分辨率图像生成中的效率与细节平衡提供了新思路，也对多模态建模的视觉Token化具有参考价值。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 8192, \"height\": 7560}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 4022, \"height\": 1423}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 2821, \"height\": 2239}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 5283, \"height\": 2465}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 13, \"index\": 5, \"width\": 4198, \"height\": 2138}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 13, \"index\": 6, \"width\": 1345, \"height\": 1345}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 13, \"index\": 7, \"width\": 1345, \"height\": 1345}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 13, \"index\": 8, \"width\": 1345, \"height\": 1345}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 13, \"index\": 9, \"width\": 1345, \"height\": 1345}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 13, \"index\": 10, \"width\": 1345, \"height\": 1345}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xie-lactokgen-latent-consistency-tokenizer-for-1024-pixel-image-generation-by-256-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 13, \"index\": 11, \"width\": 1345, \"height\": 1345}]"
motivation: 高分辨率图像生成要么需要过多Token，要么在压缩时损失关键细节。
method: 提出LacTok，将离散视觉Token映射到预训练扩散模型的紧凑潜空间，并用256个Token表示1024×1024图像。
result: 实现相对VQGAN约16倍Token压缩，同时保持高分辨率图像生成质量。
conclusion: 为生成式视觉Token化在效率与细节之间取得平衡提供了新方案。
---

## Abstract
Image tokenization has significantly advanced visual generation and multimodal modeling, particularly when paired with autoregressive models. However, current methods face challenges in balancing efficiency and quality: high-resolution image generation either requires an excessive number of tokens or compromises critical details through token reduction. To resolve this, we propose Latent Consistency Tokenizer (LacTok) that bridges discrete visual tokens with the compact latent space of pretrained latent diffusion models (LDMs), enabling efficient representation of 1024x1024 images using only 256 tokens--a 16xcompression over VQGAN. LacTok integrates a transformer encoder, a quantized codebook, and a latent consistency decoder. Direct application of LDM as the decoder results in color and brightness discrepancies; thus, we convert it to latent consistency decoder, reducing multi-step sampling to 1-2 steps for direct pixel-level supervision. To endow LacTok with text-to-image generation capabilities, we seamlessly integrate it with an autoregressive transformer, forming LacTokGen. This transformer is trained by predicting compact token sequences conditioned on text instructions. Experiments demonstrate LacTok's superiority in high-fidelity reconstruction, with 10.8 reconstruction Frechet Inception Distance on MSCOCO-2017 5K benchmark for 1024x1024 image reconstruction. LacTokGen achieves 0.73 score on GenEval benchmark and 0.304 HPSv2 on MSCOCO-2017 dataset.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向自回归生成的高分辨率图像Token化与16倍压缩。

### 2. 核心内容
高分辨率图像生成常需大量Token，而减少Token又会损失细节。本文提出潜在一致性分词器LacTokGen，将离散视觉Token与预训练潜在扩散模型的紧凑潜空间连接，用256个Token表示1024×1024图像，实现相对VQGAN约16倍压缩。该工作为高分辨率图像生成中的效率与细节平衡提供了新思路，也对多模态建模的视觉Token化具有参考价值。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Xie_LacTokGen_Latent_Consistency_Tokenizer_for_1024-pixel_Image_Generation_by_256_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Xie_LacTokGen_Latent_Consistency_Tokenizer_for_1024-pixel_Image_Generation_by_256_CVPR_2026_paper.html)

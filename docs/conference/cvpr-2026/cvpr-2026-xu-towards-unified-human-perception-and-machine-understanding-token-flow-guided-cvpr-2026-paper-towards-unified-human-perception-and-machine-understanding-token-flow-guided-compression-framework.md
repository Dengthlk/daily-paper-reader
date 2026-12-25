---
title: "Towards Unified Human Perception and Machine Understanding: Token Flow Guided Compression Framework"
title_zh: 走向统一的人类感知与机器理解：token流引导的压缩框架
authors: "Xu, Li, Zhang, Yingfu, Xu, Kepeng, He, Gang, Li, Yunsong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_Towards_Unified_Human_Perception_and_Machine_Understanding_Token_Flow_Guided_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 4.0
evidence: 面向机器语义理解的低码率token化灵活图像压缩
tldr: 随着视觉语言模型用于图像理解，图像压缩的目标正从人类视觉感知转向机器语义理解，但传统学习式压缩只优化像素级保真且码率固定，在超低码率下难以保留语义相关内容。本文提出基于token流的灵活压缩框架，利用token化表征在不同码率下分离语义信息与冗余视觉细节，实现语义一致性与灵活码率控制。实验表明该方法在超低码率下更好地支撑下游机器理解任务，为面向模型输入的压缩提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-towards-unified-human-perception-and-machine-understanding-token-flow-guided-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1354, \"height\": 1354}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-towards-unified-human-perception-and-machine-understanding-token-flow-guided-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 7, \"index\": 2, \"width\": 640, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-towards-unified-human-perception-and-machine-understanding-token-flow-guided-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 640, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-towards-unified-human-perception-and-machine-understanding-token-flow-guided-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 640, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-towards-unified-human-perception-and-machine-understanding-token-flow-guided-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 640, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-towards-unified-human-perception-and-machine-understanding-token-flow-guided-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 640, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-towards-unified-human-perception-and-machine-understanding-token-flow-guided-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 640, \"height\": 378}]"
motivation: 传统学习式图像压缩只优化像素保真且码率固定，与视觉语言模型的语义理解需求错位，超低码率下尤甚。
method: 提出基于token流的灵活压缩框架，按码率分离语义内容与冗余视觉细节，实现语义一致性控制。
result: 在超低码率区间更好地保留语义信息，提升下游机器理解任务表现。
conclusion: 压缩目标应从像素保真转向面向模型的语义保真，为输入压缩研究提供新方向。
---

## Abstract
With the rapid rise of Large Vision Language Models (LVLMs) for image understanding, the objective of image compression is gradually shifting from human visual perception to machine-oriented semantic understanding. However, conventional learned compression techniques are optimized for pixel-level fidelity and typically operate at fixed or rigid bitrate points, misaligned with the semantic consistency and flexible bitrate control. This gap becomes critical in ultra-low-bitrate regimes, where latent representations often ignore semantic relevance and struggle to disentangle meaningful content from redundant visual details as the bitrate varies. To address these challenges, we develop a token-based flexible compression framework, Token Flow Guided Compression (TFGC), which unifies human- and machine-oriented objectives. TFGC supports variable bitrate control in ultra-low bitrate regimes and enables LVLMs to directly process compressed token without image reconstruction. Specifically, we explore token flow phenomenon in 1D token sequences and exploit it to design token flow propagation, which predicts missing tokens by propagating contextual information from unmasked tokens. Moreover, token semantic guidance aligns compressed representations with LVLM semantic space, while a progressive semantic alignment training strategy further bridges the gap between perceptual reconstruction and semantic reasoning. Experiments show that our framework achieves state-of-the-art LVLMs understanding at comparable bitrates while maintaining satisfactory perceptual quality.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向机器语义理解的低码率token化灵活图像压缩。

### 2. 核心内容
随着视觉语言模型用于图像理解，图像压缩的目标正从人类视觉感知转向机器语义理解，但传统学习式压缩只优化像素级保真且码率固定，在超低码率下难以保留语义相关内容。本文提出基于token流的灵活压缩框架，利用token化表征在不同码率下分离语义信息与冗余视觉细节，实现语义一致性与灵活码率控制。实验表明该方法在超低码率下更好地支撑下游机器理解任务，为面向模型输入的压缩提供了新思路。

### 3. 对应检索需求
performance degradation from input compression in multimodal large language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Xu_Towards_Unified_Human_Perception_and_Machine_Understanding_Token_Flow_Guided_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_Towards_Unified_Human_Perception_and_Machine_Understanding_Token_Flow_Guided_CVPR_2026_paper.html)

---
title: Token Reduction via Local and Global Contexts Optimization for Efficient Video Large Language Models
title_zh: 通过局部与全局上下文优化实现高效视频大模型的Token缩减
authors: "Li, Jinlong, Jiang, Liyuan, Zhang, Haonan, Sebe, Nicu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Token_Reduction_via_Local_and_Global_Contexts_Optimization_for_Efficient_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 6.0
evidence: 通过最优传输锚点剪枝冗余视觉token并保留细微上下文
tldr: 视频大语言模型因冗余视觉token而效率受限，现有剪枝方法多针对帧内空间冗余或在LLM内部浅层剪枝，时空压缩不充分且会丢弃被合并或剪除token中的细微但关键的上下文。作者提出基于局部与全局上下文优化的token聚合方法AOT，在帧内与帧间建立局部和全局感知的token锚点，并用最优传输全面聚合信息上下文。实验在多个视频理解基准上以更少token取得优于现有剪枝方法的性能，说明保留细粒度上下文的视觉token压缩能更好平衡效率与准确率。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 433, \"height\": 577}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 8, \"index\": 2, \"width\": 1374, \"height\": 802}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 8, \"index\": 3, \"width\": 1270, \"height\": 802}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 495, \"height\": 381}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 497, \"height\": 381}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 497, \"height\": 381}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 497, \"height\": 381}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 495, \"height\": 381}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 497, \"height\": 381}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 497, \"height\": 381}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-token-reduction-via-local-and-global-contexts-optimization-for-efficient-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 497, \"height\": 381}]"
motivation: 视频大语言模型因冗余视觉token效率低下，现有剪枝忽视被合并token中的细微上下文信息。
method: 提出局部-全局最优传输的token聚合方法AOT，在帧内与帧间构建token锚点以聚合有信息的上下文。
result: 在多个视频理解基准上以更少token取得优于现有剪枝方法的性能，减少细微信息丢失。
conclusion: 说明保留细粒度上下文的视觉token压缩可在效率与准确率间取得更好平衡。
---

## Abstract
Video Large Language Models (VLLMs) demonstrate strong video understanding but suffer from inefficiency due to redundant visual tokens. Existing pruning primary targets intra-frame spatial redundancy or prunes inside the LLM with shallow-layer overhead, yielding suboptimal spatiotemporal reduction and underutilizing long-context compressibility. All of them often discard subtle yet informative context from merged or pruned tokens. In this paper, we propose a new perspective that elaborates token Anchors within intra-frame and inter-frame to comprehensively aggregate the informative contexts via local-global Optimal Transport (AOT). Specifically, we first establish local- and global-aware token anchors within each frame under the attention guidance, which then optimal transport aggregates the informative contexts from pruned tokens, constructing intra-frame token anchors. Then, building on the temporal frame clips, the first frame within each clip will be considered as the keyframe anchors to ensemble similar information from consecutive frames through optimal transport, while keeping distinct tokens to represent temporal dynamics, leading to efficient token reduction in a training-free manner. Extensive evaluations show that our proposed AOT obtains competitive performances across various short- and long-video benchmarks on leading video LLMs, obtaining substantial computational efficiency while preserving temporal and visual fidelity.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过最优传输锚点剪枝冗余视觉token并保留细微上下文。

### 2. 核心内容
视频大语言模型因冗余视觉token而效率受限，现有剪枝方法多针对帧内空间冗余或在LLM内部浅层剪枝，时空压缩不充分且会丢弃被合并或剪除token中的细微但关键的上下文。作者提出基于局部与全局上下文优化的token聚合方法AOT，在帧内与帧间建立局部和全局感知的token锚点，并用最优传输全面聚合信息上下文。实验在多个视频理解基准上以更少token取得优于现有剪枝方法的性能，说明保留细粒度上下文的视觉token压缩能更好平衡效率与准确率。

### 3. 对应检索需求
What performance loss occurs when reducing visual input tokens in multimodal large language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_Token_Reduction_via_Local_and_Global_Contexts_Optimization_for_Efficient_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Token_Reduction_via_Local_and_Global_Contexts_Optimization_for_Efficient_CVPR_2026_paper.html)

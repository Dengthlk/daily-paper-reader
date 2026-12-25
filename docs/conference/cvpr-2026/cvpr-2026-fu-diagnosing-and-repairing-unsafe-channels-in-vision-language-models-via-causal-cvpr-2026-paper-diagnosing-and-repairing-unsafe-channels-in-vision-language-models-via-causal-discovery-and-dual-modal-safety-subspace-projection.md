---
title: Diagnosing and Repairing Unsafe Channels in Vision-Language Models via Causal Discovery and Dual-Modal Safety Subspace Projection
title_zh: 通过因果发现与双模态安全子空间投影诊断并修复视觉语言模型中的不安全通道
authors: "Fu, Jinhu, Lou, Yihang, Si, Qingyi, Zhang, Shudong, Su, Sen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Fu_Diagnosing_and_Repairing_Unsafe_Channels_in_Vision-Language_Models_via_Causal_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 用因果中介分析定位对LVLM行为负责的神经元与层
tldr: 大型视觉语言模型的内部安全机制仍不透明且难以控制。本文提出诊断与修复不安全通道的框架，先用因果中介分析定位对不安全行为起因果作用的神经元与层，再通过良性激活与恶意激活的广义特征分解学习视觉与文本双模态安全子空间，并在推理时进行子空间投影。实验表明该方法在保持通用多模态理解能力的同时有效抑制不安全行为，为LVLM内部机制的可解释诊断与因果干预提供了可复用路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fu-diagnosing-and-repairing-unsafe-channels-in-vision-language-models-via-causal-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 474, \"height\": 474}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fu-diagnosing-and-repairing-unsafe-channels-in-vision-language-models-via-causal-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fu-diagnosing-and-repairing-unsafe-channels-in-vision-language-models-via-causal-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 512}]"
motivation: 大型视觉语言模型内部安全机制不透明且缺乏控制，需要定位导致不安全行为的内部神经元与层。
method: 先做因果中介分析定位因果相关的神经元与层，再基于良性/恶意激活的广义特征分解学习视觉与文本双模态安全子空间并在推理时投影。
result: 在保持通用多模态理解性能的前提下，有效识别并修复了模型内部的不安全通道，降低了不安全输出。
conclusion: 说明因果分析与子空间干预结合可为视觉语言模型的安全控制与机制解释提供统一框架。
---

## Abstract
Large Vision-Language Models (LVLMs) have achieved impressive performance across multimodal understanding and reasoning tasks, yet their internal safety mechanisms remain opaque and poorly controlled. In this work, we present a comprehensive framework for diagnosing and repairing unsafe channels within LVLMs. We first perform causal mediation analysis to identify neurons and layers that are causally responsible for unsafe behaviors. Based on these findings, we introduce a dual-modal safety subspace projection method that learns generalized safety subspaces for both visual and textual modalities through generalized eigen-decomposition between benign and malicious activations. During inference, activations are dynamically projected toward these safety subspaces via a hybrid fusion mechanism that adaptively balances visual and textual corrections, effectively suppressing unsafe features while preserving semantic fidelity.Extensive experiments on multiple LVLM safety benchmarks demonstrate that our causal-subspace repair framework significantly enhances safety robustness without degrading general multimodal capabilities, outperforming prior activation steering and alignment-based baselines. Moreover, our approach demonstrates robust transferability, effectively defending against unseen and adaptive attacks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用因果中介分析定位对LVLM行为负责的神经元与层。

### 2. 核心内容
大型视觉语言模型的内部安全机制仍不透明且难以控制。本文提出诊断与修复不安全通道的框架，先用因果中介分析定位对不安全行为起因果作用的神经元与层，再通过良性激活与恶意激活的广义特征分解学习视觉与文本双模态安全子空间，并在推理时进行子空间投影。实验表明该方法在保持通用多模态理解能力的同时有效抑制不安全行为，为LVLM内部机制的可解释诊断与因果干预提供了可复用路径。

### 3. 对应检索需求
activation patching and causal tracing for interpreting multimodal model behavior。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Fu_Diagnosing_and_Repairing_Unsafe_Channels_in_Vision-Language_Models_via_Causal_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Fu_Diagnosing_and_Repairing_Unsafe_Channels_in_Vision-Language_Models_via_Causal_CVPR_2026_paper.html)

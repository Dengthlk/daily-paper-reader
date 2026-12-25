---
title: Leveraging Image as Compressed Visual Prompt and Hierarchical Visual Knowledge for Effective Image Utilization in MLLMs
title_zh: 以压缩视觉提示与分层视觉知识实现MLLM中的高效图像利用
authors: "Shezheng Song, Kangcheng Ding, Shan Zhao, Shasha Li, Xiaopeng Li, Chengyu Wang, Qian Wan, Bin Ji, Jie Yu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39751/43712"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 以压缩视觉提示与分层视觉知识减少冗余视觉token
tldr: 多模态大模型中整图视觉特征会带来大量冗余token并干扰文本表达，而把图像完全转为视觉知识存储又会削弱图像相关知识的激活。本文提出将图像作为压缩视觉提示，并结合分层视觉知识建模视觉感知的层次过程，从而在保留细粒度细节的同时控制视觉token开销。实验显示该方法在多种多模态任务上兼顾了效率与图像利用效果，为视觉token压缩与视觉知识融合提供了新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 整图视觉特征带来冗余token干扰文本，而纯视觉知识存储又会阻碍图像相关知识激活。
method: 将图像处理为压缩视觉提示，并构建体现视觉感知层次性的分层视觉知识用于按需检索。
result: 在控制视觉token数量的同时提升图像信息利用率，在多项多模态任务上取得更优效果。
conclusion: 压缩提示与分层知识的结合为MLLM高效利用图像提供了兼顾效率与感知细节的路径。
---

## Abstract
Multimodal Large Language Models (MLLMs) integrate text and images for complex reasoning tasks, but efficiently utilizing image remains a challenge due to redundancy and noise. 
Traditional methods take the entire image features as visual prompt into the MLLMs, leading to excessive visual tokens that disrupt textual information expression. Thus, recent studies treat image features as visual knowledge, storing them in the feed-forward network for retrieval when needed. These methods, completely removing images from the input, may hinder the activation of image-related knowledge.
Besides, current visual knowledge focuses on fine-grained details but overlooks the hierarchical process of visual perception. As described in feature integration theory, global structure is first processed before details are integrated.
Ignoring this process may lead to a fragmented visual understanding, making it difficult to capture high-level semantic relationships.
To overcome these issues, we propose a novel image utilization mechanism in MLLMs. We leverage a compression-based attention mechanism to generate the compressed visual prompt, which not only mitigates the interference of excessively long visual prompts but also preserves crucial visual information necessary for activating knowledge in the MLLM.
Furthermore, we extract hierarchical visual features as visual knowledge using wavelet transforms, allowing the model to capture both global structures and fine-grained details. 
Experiments show that our method achieves state-of-the-art performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以压缩视觉提示与分层视觉知识减少冗余视觉token。

### 2. 核心内容
多模态大模型中整图视觉特征会带来大量冗余token并干扰文本表达，而把图像完全转为视觉知识存储又会削弱图像相关知识的激活。本文提出将图像作为压缩视觉提示，并结合分层视觉知识建模视觉感知的层次过程，从而在保留细粒度细节的同时控制视觉token开销。实验显示该方法在多种多模态任务上兼顾了效率与图像利用效果，为视觉token压缩与视觉知识融合提供了新思路。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39751](https://ojs.aaai.org/index.php/AAAI/article/view/39751)

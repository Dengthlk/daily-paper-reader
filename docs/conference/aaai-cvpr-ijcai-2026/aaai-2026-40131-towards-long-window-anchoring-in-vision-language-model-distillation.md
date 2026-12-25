---
title: Towards Long-window Anchoring in Vision-Language Model Distillation
title_zh: 面向视觉语言模型蒸馏的长窗口锚定
authors: "Haoyi Zhou, Shuo Li, Tianyu Chen, Qi Song, Chonghan Gao, Jianxin Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40131/44092"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 旋转位置编码响应增益调制与长窗口注意力迁移
tldr: 小型视觉语言模型分支受限于注意力窗口长度，在长程语言-图像对齐上表现不佳。作者发现知识蒸馏与旋转位置编码在特定窗口上具有互补性，据此提出 LAid，包含渐进距离加权注意力匹配与可学习 RoPE 响应增益调制两个组件，显式迁移长程注意力机制。实验表明该方法能提升学生模型的长窗口对齐能力，为位置编码与蒸馏结合提供了新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 小型视觉语言模型分支因注意力窗口受限而在长程语言-图像对齐上表现不足。
method: 提出 LAid，采用渐进距离加权注意力匹配与可学习 RoPE 响应增益调制迁移长程注意力。
result: 蒸馏后学生模型的长窗口对齐与长程注意力迁移能力得到提升。
conclusion: 揭示蒸馏与旋转位置编码的互补性，为长程注意力迁移提供方案。
---

## Abstract
While large vision-language models (VLMs) demonstrate impressive long-context understanding, their prevalent small branches fails on linguistics-photography alignment for limited window size. We discover that knowledge distillation improve students capability as compelementary to Rotary Position Embeddings (RoPE) on certain windows size (anchored from large models). Building on this insight, we propose LAid, which explicitly targets the transfer of long-range attention mechanisms through two complementary components: (1) a progressive distance-weighted attention matching that dynamically emphasizes longer position differences during training, and (2) a learnable RoPE response gain modulation that selectively amplifies position sensitivity where needed. Extensive experiments across multiple model families demonstrate that LAid-distilled models achieve up to 3.2× longer effective context windows compared to baseline small models, while maintaining or improving performance on standard VL benchmarks. Spectral analysis also suggests that LAid successfully preserves crucial low-frequency attention components that conventional methods fail to transfer. Our work not only provides practical techniques for building more efficient long-context VLMs but also offers theoretical insights into how positional understanding emerges and transfers during distillation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
旋转位置编码响应增益调制与长窗口注意力迁移。

### 2. 核心内容
小型视觉语言模型分支受限于注意力窗口长度，在长程语言-图像对齐上表现不佳。作者发现知识蒸馏与旋转位置编码在特定窗口上具有互补性，据此提出 LAid，包含渐进距离加权注意力匹配与可学习 RoPE 响应增益调制两个组件，显式迁移长程注意力机制。实验表明该方法能提升学生模型的长窗口对齐能力，为位置编码与蒸馏结合提供了新思路。

### 3. 对应检索需求
native-resolution visual encoding with 2D rotary position embeddings and window attention。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40131](https://ojs.aaai.org/index.php/AAAI/article/view/40131)

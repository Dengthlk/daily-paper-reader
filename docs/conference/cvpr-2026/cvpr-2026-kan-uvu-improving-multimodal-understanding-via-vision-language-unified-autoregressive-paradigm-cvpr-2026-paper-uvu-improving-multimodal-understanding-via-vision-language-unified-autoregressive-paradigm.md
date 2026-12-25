---
title: "UVU: Improving Multimodal Understanding via Vision-Language Unified Autoregressive Paradigm"
title_zh: UVU：通过视觉语言统一自回归范式提升多模态理解
authors: "Kan, Zhehan, Jiang, Xinghua, Liu, Yanlin, Yang, Xiaochen, Wei, Zhixiang, Liu, Shifeng, Zhu, Yubo, Liao, Qingmin, Yang, Wenming, Li, Xin, Liu, Yinsong, Jiang, Deqiang, Sun, Xing"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kan_UVU_Improving_Multimodal_Understanding_via_Vision-Language_Unified_Autoregressive_Paradigm_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 重塑感知主干以改善多模态大模型细粒度视觉理解
tldr: 多模态大模型的细粒度视觉理解受限于稀疏的文本监督，已有工作多在训练后期才引入视觉监督，此时视觉表征已基本固化，难以真正改善感知能力。本文提出 UVU，将像素级图像块与文本 token 置于统一的自回归预训练范式中，在预训练阶段就注入视觉监督。实验表明该范式能重塑模型的感知主干并提升细粒度多模态理解表现。这为从预训练层面解决视觉感知瓶颈提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 754, \"height\": 403}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 4167, \"height\": 2365}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 2419, \"height\": 1282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 2952, \"height\": 528}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 2241, \"height\": 1316}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 3284, \"height\": 814}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1408, \"height\": 610}]"
motivation: 多模态大模型细粒度视觉理解受限于稀疏文本监督，且现有视觉监督只在后训练阶段加入。
method: 提出 UVU，把像素级图像块与文本 token 统一到自回归预训练框架中，从预训练重塑感知主干。
result: 实验表明该统一自回归范式有效提升细粒度多模态理解，改善视觉表征质量。
conclusion: 证明在预训练阶段引入视觉监督是增强多模态细粒度感知的有效路径。
---

## Abstract
Despite remarkable advancements in multimodal large language models (MLLMs), their fine-grained visual understanding is constrained by a primary reliance on sparse textual supervision. Existing efforts to introduce visual supervision typically do so during post-training, when visual representations have already been largely fixed, causing such signals to act mainly as auxiliary constraints rather than as a primary force for shaping perceptual features. In this paper, we aim to fundamentally reshape the model's perceptual backbone by incorporating vision supervision directly into the pre-training stage. We observe that pixel-level image patches and textual tokens naturally coexist in a shared, raw high-dimensional space characterized by an inherent input symmetry. Leveraging this insight, we propose UVU, a novel vision-language unified autoregressive framework that eschews vector quantization. It uniquely employs continuous visual encoding for lossless representation of visual inputs and proposes a large-scale iterative hierarchical clustering algorithm to construct a pixel-level visual codebook, thereby extending the vocabulary for unified supervision and enabling autoregressive generation of pixel-level image tokens alongside textual tokens. UVU effectively synergizes pixel-level visual perception with semantic-level visual understanding, internalizing visual reconstruction capabilities and unlocking the facilitative role of visual supervision in enhancing understanding in the pre-training stage. Extensive experiments across multiple tasks demonstrate that MLLMs are capable of achieving superior multimodal understanding performance under the supervised learning paradigm of UVU.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
重塑感知主干以改善多模态大模型细粒度视觉理解。

### 2. 核心内容
多模态大模型的细粒度视觉理解受限于稀疏的文本监督，已有工作多在训练后期才引入视觉监督，此时视觉表征已基本固化，难以真正改善感知能力。本文提出 UVU，将像素级图像块与文本 token 置于统一的自回归预训练范式中，在预训练阶段就注入视觉监督。实验表明该范式能重塑模型的感知主干并提升细粒度多模态理解表现。这为从预训练层面解决视觉感知瓶颈提供了新思路。

### 3. 对应检索需求
How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Kan_UVU_Improving_Multimodal_Understanding_via_Vision-Language_Unified_Autoregressive_Paradigm_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Kan_UVU_Improving_Multimodal_Understanding_via_Vision-Language_Unified_Autoregressive_Paradigm_CVPR_2026_paper.html)

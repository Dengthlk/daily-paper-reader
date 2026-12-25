---
title: "Prompt Yourself: Awakening Textual Semantics in 1D Visual Tokenizers"
title_zh: 自我提示：唤醒一维视觉分词器中的文本语义
authors: "Wang, Hualiang, Fu, Siming, Jia, Weinan, Lu, Yuning, Liu, Mu, Jiang, Jidong, Li, Xiaomeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Prompt_Yourself_Awakening_Textual_Semantics_in_1D_Visual_Tokenizers_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 一维视觉分词器丢失细粒度内容，关注分词设计与细节
tldr: 一维视觉分词器因丢弃局部空间先验而具有语义紧凑性，但在保留细粒度视觉内容上存在明显不足，简单增大网络或token数量只能带来表面缓解。作者提出VLTok，一种一维混合分词器，通过自提示训练范式在共享token空间中统一视觉与语言表示：训练时同时生成一维视觉token与文本token，并将文本token与预训练语言模型嵌入对齐。实验表明该跨模态对齐显著提升了细节重建能力，说明分词设计对细粒度视觉信息保真至关重要。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 798, \"height\": 776}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 547, \"height\": 372}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 740, \"height\": 735}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 360, \"height\": 340}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 401, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 800, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1652, \"height\": 979}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 1652, \"height\": 979}]"
motivation: 一维视觉分词器丢弃空间先验，难以保留细粒度视觉内容且简单扩容收效有限。
method: 提出VLTok一维混合分词器，用自提示训练同时生成视觉与文本token并做跨模态对齐。
result: 跨模态语义对齐显著改善细节保留与重建质量，优于简单增加token数。
conclusion: 将语言语义注入一维分词可有效缓解细粒度信息丢失问题。
---

## Abstract
One-dimensional (1D) visual tokenizers offer notable semantic compactness by discarding local spatial priors, and have become increasingly popular for image reconstruction and generation tasks. However, such global and sequential representations struggle to preserve fine-grained visual content; simply increasing network size or token count offers only superficial mitigation. To address this, we introduce VLTok, a novel 1D hybrid tokenizer that unifies visual and language representations in a shared token space through a self-prompted training paradigm. During training, VLTok simultaneously generates 1D visual and textual tokens from images, aligning the textual tokens with embeddings from a pre-trained language model. This cross-modal alignment infuses implicit linguistic cues into the tokenizer, enhancing fine-grained image encoding. At inference, the self-prompted paradigm eliminates the need for external text, maintaining the simplicity of the image-only framework while benefiting from multi-modal guidance. Extensive experiments on the ImageNet benchmark demonstrate that VLTok achieves state-of-the-art performance in both image reconstruction and image generation. For example, under the same model parameter budget, our method yields relative reduction of 11.1% in rFID and 18.7% in gFID compared to GigaTok.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
一维视觉分词器丢失细粒度内容，关注分词设计与细节。

### 2. 核心内容
一维视觉分词器因丢弃局部空间先验而具有语义紧凑性，但在保留细粒度视觉内容上存在明显不足，简单增大网络或token数量只能带来表面缓解。作者提出VLTok，一种一维混合分词器，通过自提示训练范式在共享token空间中统一视觉与语言表示：训练时同时生成一维视觉token与文本token，并将文本token与预训练语言模型嵌入对齐。实验表明该跨模态对齐显著提升了细节重建能力，说明分词设计对细粒度视觉信息保真至关重要。

### 3. 对应检索需求
impact of image resolution and visual tokenization on scene text recognition。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Prompt_Yourself_Awakening_Textual_Semantics_in_1D_Visual_Tokenizers_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Prompt_Yourself_Awakening_Textual_Semantics_in_1D_Visual_Tokenizers_CVPR_2026_paper.html)

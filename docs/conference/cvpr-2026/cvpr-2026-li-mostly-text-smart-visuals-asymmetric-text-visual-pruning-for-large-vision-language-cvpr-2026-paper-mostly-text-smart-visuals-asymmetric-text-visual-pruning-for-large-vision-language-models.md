---
title: "Mostly Text, Smart Visuals: Asymmetric Text-Visual Pruning for Large Vision-Language Models"
title_zh: 以文为主、智选视觉：大视觉语言模型的非对称文本-视觉剪枝
authors: "Li, Sijie, Qian, Biao, Han, Jungong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Mostly_Text_Smart_Visuals_Asymmetric_Text-Visual_Pruning_for_Large_Vision-Language_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 6.0
evidence: 对视觉与文本令牌进行模态区分的剪枝
tldr: 现有大视觉语言模型剪枝方法对文本与视觉模态采用统一的校准方式，忽视了不同模态令牌在剪枝敏感性上的差异。本文通过解耦两类权重系统分析视觉与文本令牌的敏感性，发现文本通路需以文本令牌校准且更敏感。据此提出非对称文本-视觉剪枝方法，在保持多模态性能的同时实现模型轻量化。该工作为模态感知的模型压缩提供了实证依据与方法。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有剪枝方法统一处理多模态校准数据，忽视文本与视觉令牌在敏感性上的模态差异。
method: 解耦文本与视觉权重通路分析剪枝敏感性，并提出非对称的文本-视觉剪枝策略。
result: 实验表明区分模态的剪枝校准能在轻量化后更好地保持多模态性能。
conclusion: 该工作揭示了模态敏感度差异并给出更准确的轻量视觉语言模型剪枝方案。
---

## Abstract
Network pruning is an effective technique for enabling lightweight Large Vision-Language Models (LVLMs), which primarily incorporates both weights and activations into the importance metric. However, existing efforts typically process calibration data from different modalities in a unified manner, overlooking modality-specific behaviors. This raises a critical challenge: how to address the divergent behaviors of textual and visual tokens for accurate pruning of LVLMs. To this end, we systematically investigate the sensitivity of visual and textual tokens to the pruning operation by decoupling their corresponding weights, revealing that: (i) the textual pathway should be calibrated via text tokens, since it exhibits higher sensitivity than the visual pathway; (ii) the visual pathway exhibits high redundancy, permitting even 50% sparsity. Motivated by these insights, we propose a simple yet effective Asymmetric Text-Visual Weight Pruning method for LVLMs, dubbed ATV-Pruning, which establishes the importance metric for accurate weight pruning by selecting the informative tokens from both textual and visual pathways. Specifically, ATV-Pruning integrates two primary innovations: first, a calibration pool is adaptively constructed by drawing on all textual tokens and a subset of visual tokens; second, we devise a layer-adaptive selection strategy to yield important visual tokens. Finally, extensive experiments across standard multimodal benchmarks verify the superiority of our ATV-Pruning over state-of-the-art methods.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
对视觉与文本令牌进行模态区分的剪枝。

### 2. 核心内容
现有大视觉语言模型剪枝方法对文本与视觉模态采用统一的校准方式，忽视了不同模态令牌在剪枝敏感性上的差异。本文通过解耦两类权重系统分析视觉与文本令牌的敏感性，发现文本通路需以文本令牌校准且更敏感。据此提出非对称文本-视觉剪枝方法，在保持多模态性能的同时实现模型轻量化。该工作为模态感知的模型压缩提供了实证依据与方法。

### 3. 对应检索需求
What performance loss occurs when reducing visual input tokens in multimodal large language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_Mostly_Text_Smart_Visuals_Asymmetric_Text-Visual_Pruning_for_Large_Vision-Language_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Mostly_Text_Smart_Visuals_Asymmetric_Text-Visual_Pruning_for_Large_Vision-Language_CVPR_2026_paper.html)

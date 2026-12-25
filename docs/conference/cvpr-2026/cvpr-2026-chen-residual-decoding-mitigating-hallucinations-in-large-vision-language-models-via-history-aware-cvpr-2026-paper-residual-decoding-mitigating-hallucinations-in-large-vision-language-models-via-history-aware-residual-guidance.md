---
title: "Residual Decoding: Mitigating Hallucinations in Large Vision-Language Models via History-Aware Residual Guidance"
title_zh: 残差解码：通过历史感知残差引导缓解大视觉语言模型幻觉
authors: "Chen, Xinrong, Chu, Xu, Qiu, Yingmin, Zhang, Hengyuan, Xiong, Jing, Tang, Shiyu, Liu, Shuai, Yang, Shaokang, Yang, Cheng, So, Hayden Kwok-Hay, Wong, Ngai"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Residual_Decoding_Mitigating_Hallucinations_in_Large_Vision-Language_Models_via_History-Aware_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 缓解大视觉语言模型由语言先验导致的幻觉
tldr: 大视觉语言模型虽在多模态任务上表现良好，却易受语言先验影响而生成与图像不符的幻觉内容。本文提出免训练的残差解码方法ResDec，利用历史信息与令牌对数几率演化机制，对解码过程中的偏置进行校正。大量实验表明该方法能有效抑制多种任务中的幻觉现象。其贡献在于从解码层面提供了一种无需重训练即可缓解语言先验偏差的通用策略。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-chen-residual-decoding-mitigating-hallucinations-in-large-vision-language-models-via-history-aware-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1819, \"height\": 188}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-chen-residual-decoding-mitigating-hallucinations-in-large-vision-language-models-via-history-aware-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 762, \"height\": 235}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-chen-residual-decoding-mitigating-hallucinations-in-large-vision-language-models-via-history-aware-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-chen-residual-decoding-mitigating-hallucinations-in-large-vision-language-models-via-history-aware-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 302, \"height\": 760}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-chen-residual-decoding-mitigating-hallucinations-in-large-vision-language-models-via-history-aware-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 640, \"height\": 426}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-chen-residual-decoding-mitigating-hallucinations-in-large-vision-language-models-via-history-aware-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 640, \"height\": 364}]"
motivation: 大视觉语言模型受语言先验影响，常生成与视觉输入不符的幻觉内容。
method: 提出免训练的ResDec方法，利用历史信息与令牌对数几率演化校正解码偏置。
result: 实验证明ResDec能有效抑制大视觉语言模型中的幻觉生成。
conclusion: 该工作提供了无需重训练的解码级幻觉缓解方案。
---

## Abstract
Large Vision-Language Models (LVLMs) can reason from image-text inputs and perform well in various multimodal tasks. Despite this success, they are affected by language priors and often produce hallucinations. Hallucinations denote generated content that is grammatically and syntactically coherent, yet bears no match or direct relevance to visual input. To address this problem, we propose Residual Decoding (ResDec). It is a novel training-free method that uses historical information to aid decoding. The method relies on the internal implicit reasoning mechanism and token logits evolution mechanism of LVLMs to correct biases. Extensive experiments demonstrate that ResDec effectively suppresses hallucinations induced by language priors, significantly improves visual grounding, and reduces object hallucinations. In addition to mitigating hallucinations, ResDec also performs exceptionally well on comprehensive LVLM benchmarks, highlighting its broad applicability.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
缓解大视觉语言模型由语言先验导致的幻觉。

### 2. 核心内容
大视觉语言模型虽在多模态任务上表现良好，却易受语言先验影响而生成与图像不符的幻觉内容。本文提出免训练的残差解码方法ResDec，利用历史信息与令牌对数几率演化机制，对解码过程中的偏置进行校正。大量实验表明该方法能有效抑制多种任务中的幻觉现象。其贡献在于从解码层面提供了一种无需重训练即可缓解语言先验偏差的通用策略。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Residual_Decoding_Mitigating_Hallucinations_in_Large_Vision-Language_Models_via_History-Aware_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Residual_Decoding_Mitigating_Hallucinations_in_Large_Vision-Language_Models_via_History-Aware_CVPR_2026_paper.html)

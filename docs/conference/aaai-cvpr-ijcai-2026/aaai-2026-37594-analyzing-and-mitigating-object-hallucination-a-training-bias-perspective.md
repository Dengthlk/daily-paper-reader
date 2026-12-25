---
title: "Analyzing and Mitigating Object Hallucination: A Training Bias Perspective"
title_zh: 分析与缓解目标幻觉：训练偏差视角
authors: "Yifan Li, Kun Zhou, Xin Zhao, Lei Fang, Jirong Wen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37594/41556"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 训练偏差与反事实基准解释目标幻觉
tldr: 针对大型视觉语言模型仍频繁产生与图像不符的目标幻觉问题，本文从训练数据角度系统考察其成因。作者构建POPEv2反事实基准，对训练图像中的目标进行掩蔽，并评估模型在已见图像反事实版本上的表现。结果发现模型存在训练偏差，对训练中见过的图像反而更容易幻觉，且未能充分利用训练数据。该工作揭示了训练分布偏差是幻觉的重要来源，并为分析和缓解幻觉提供了新基准。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 大型视觉语言模型即使扩大训练数据仍会出现目标幻觉，但训练数据本身如何导致幻觉尚缺乏系统分析。
method: 构建POPEv2反事实基准，对训练图像中的目标进行掩蔽，并评估模型在已见图像反事实版本上的幻觉表现。
result: 实验发现模型存在训练偏差，对训练中见过的图像反而更容易产生幻觉，且未充分利用训练数据。
conclusion: 揭示训练分布偏差是目标幻觉的重要来源，并为幻觉分析提供了新基准。
---

## Abstract
As scaling up training data has significantly improved the general multimodal capabilities of Large Vision-Language Models (LVLMs), they still suffer from the hallucination issue, generating text that is inconsistent with the visual input. This phenomenon motivates us to systematically investigate the role of training data in hallucination. We introduce a new benchmark, POPEv2, which consists of counterfactual images collected from the training data of LVLMs with certain objects masked. Through comprehensive evaluation on POPEv2, we find that current LVLMs suffer from training bias: they fail to fully leverage their training data and hallucinate more frequently on images seen during training. Specifically, they perform poorly on counterfactual images, often incorrectly answering “Yes” to questions about masked objects. To understand this issue, we conduct probing experiments on the models’ internal components, revealing that this training bias is primarily located in the language modeling (LM) head, which fails to correctly translate accurate visual representations into textual outputs. Based on these findings, we propose Obliviate, an efficient and lightweight unlearning method designed to mitigate object hallucination via training bias unlearning. Obliviate identifies the discrepancy between ground-truth labels and model outputs on the training data as a proxy for bias and adopts a parameter- and data-efficient fine-tuning strategy that only updates the LM head. Extensive experiments demonstrate the effectiveness of our approach. While only reusing the training data and updating approximately 2% of the parameters, Obliviate significantly reduces hallucination across both discriminative and generative tasks. Furthermore, it demonstrates strong scalability with respect to both model size (2B to 72B) and training data volume, and exhibits promising generalization to hallucination types beyond object-level hallucination.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
训练偏差与反事实基准解释目标幻觉。

### 2. 核心内容
针对大型视觉语言模型仍频繁产生与图像不符的目标幻觉问题，本文从训练数据角度系统考察其成因。作者构建POPEv2反事实基准，对训练图像中的目标进行掩蔽，并评估模型在已见图像反事实版本上的表现。结果发现模型存在训练偏差，对训练中见过的图像反而更容易幻觉，且未能充分利用训练数据。该工作揭示了训练分布偏差是幻觉的重要来源，并为分析和缓解幻觉提供了新基准。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37594](https://ojs.aaai.org/index.php/AAAI/article/view/37594)

---
title: "Analyzing and Mitigating Object Hallucination: A Training Bias Perspective"
title_zh: 分析与缓解对象幻觉：训练偏差视角
authors: "Yifan Li, Kun Zhou, Xin Zhao, Lei Fang, Jirong Wen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37594/41556"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 训练偏差与训练-测试分布不匹配导致LVLM对象幻觉
tldr: 大型视觉语言模型虽在多模态能力上进步显著，仍会生成与视觉输入不一致的幻觉内容。论文从训练数据视角系统研究该问题，构建POPEv2基准，用掩码对象后的反事实图像评估模型在训练见过图像上的表现。结果显示模型存在训练偏差，未能充分利用训练数据，在反事实图像上更容易产生对象幻觉。该工作揭示了训练分布与测试分布不匹配对视觉感知失败的影响，并为缓解幻觉提供数据视角的分析基础。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: LVLM仍会产生与图像不一致的幻觉，需从训练数据角度理解其成因。
method: 构建POPEv2反事实图像基准，掩码训练图像中的对象以系统评估训练偏差。
result: 发现模型在训练见过的反事实图像上幻觉更频繁，表明其未充分利用训练数据。
conclusion: 揭示训练偏差与分布不匹配对幻觉的影响，为数据侧缓解提供依据。
---

## Abstract
As scaling up training data has significantly improved the general multimodal capabilities of Large Vision-Language Models (LVLMs), they still suffer from the hallucination issue, generating text that is inconsistent with the visual input. This phenomenon motivates us to systematically investigate the role of training data in hallucination. We introduce a new benchmark, POPEv2, which consists of counterfactual images collected from the training data of LVLMs with certain objects masked. Through comprehensive evaluation on POPEv2, we find that current LVLMs suffer from training bias: they fail to fully leverage their training data and hallucinate more frequently on images seen during training. Specifically, they perform poorly on counterfactual images, often incorrectly answering “Yes” to questions about masked objects. To understand this issue, we conduct probing experiments on the models’ internal components, revealing that this training bias is primarily located in the language modeling (LM) head, which fails to correctly translate accurate visual representations into textual outputs. Based on these findings, we propose Obliviate, an efficient and lightweight unlearning method designed to mitigate object hallucination via training bias unlearning. Obliviate identifies the discrepancy between ground-truth labels and model outputs on the training data as a proxy for bias and adopts a parameter- and data-efficient fine-tuning strategy that only updates the LM head. Extensive experiments demonstrate the effectiveness of our approach. While only reusing the training data and updating approximately 2% of the parameters, Obliviate significantly reduces hallucination across both discriminative and generative tasks. Furthermore, it demonstrates strong scalability with respect to both model size (2B to 72B) and training data volume, and exhibits promising generalization to hallucination types beyond object-level hallucination.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
训练偏差与训练-测试分布不匹配导致LVLM对象幻觉。

### 2. 核心内容
大型视觉语言模型虽在多模态能力上进步显著，仍会生成与视觉输入不一致的幻觉内容。论文从训练数据视角系统研究该问题，构建POPEv2基准，用掩码对象后的反事实图像评估模型在训练见过图像上的表现。结果显示模型存在训练偏差，未能充分利用训练数据，在反事实图像上更容易产生对象幻觉。该工作揭示了训练分布与测试分布不匹配对视觉感知失败的影响，并为缓解幻觉提供数据视角的分析基础。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37594](https://ojs.aaai.org/index.php/AAAI/article/view/37594)

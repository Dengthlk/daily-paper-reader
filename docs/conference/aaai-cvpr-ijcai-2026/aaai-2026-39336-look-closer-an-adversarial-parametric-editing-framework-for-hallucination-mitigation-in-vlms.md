---
title: "Look Closer! An Adversarial Parametric Editing Framework for Hallucination Mitigation in VLMs"
title_zh: 走近看！一种用于缓解视觉语言模型幻觉的对抗参数编辑框架
authors: "Jiayu Hu, Beibei Li, Jiangwei Xia, Yanjun Qin, Bing Ji, Zhongshi He"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39336/43297"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 激活-定位-编辑的对抗参数编辑缓解VLM幻觉
tldr: 针对视觉语言模型因过度依赖语言先验和视觉特征整合不足而产生幻觉的问题，本文提出一种对抗式参数编辑框架，遵循激活-定位-编辑范式，定位并编辑与幻觉相关的参数。方法无需依赖不可训练的启发式解码校准，提升了干预的可优化性。实验表明该框架能有效缓解幻觉并保持模型能力，为VLM幻觉的因果式参数干预提供了新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉语言模型常因过度依赖语言先验和视觉特征整合不足而产生与图像不符的幻觉，现有解码校准策略不可训练、优化受限。
method: 提出对抗式参数编辑框架，按激活-定位-编辑范式定位幻觉相关参数并实施对抗编辑，以增强视觉证据利用。
result: 实验显示该框架能有效降低视觉语言模型幻觉，同时保持其通用多模态能力。
conclusion: 表明参数级对抗编辑可作为缓解VLM幻觉的可优化干预途径。
---

## Abstract
While Vision-Language Models (VLMs) have garnered increasing attention in the AI community due to their promising practical applications, they exhibit persistent hallucination issues, generating outputs misaligned with visual inputs. Recent studies attribute these hallucinations to VLMs' over-reliance on linguistic priors and insufficient visual feature integration, proposing heuristic decoding calibration strategies to mitigate them. However, the non-trainable nature of these strategies inherently limits their optimization potential. To this end, we propose an adversarial parametric editing framework for Hallucination mitigation in VLMs, which follows an Activate-Locate-Edit Adversarially paradigm. Specifically, we first construct an activation dataset that comprises grounded responses (positive samples attentively anchored in visual features) and hallucinatory responses (negative samples reflecting LLM prior bias and internal knowledge artifacts). Next, we identify critical hallucination-prone parameter clusters by analyzing differential hidden states of response pairs. Then, these clusters are fine-tuned using prompts injected with adversarial prefixes optimized via prompt tuning to maximize visual neglect, thereby forcing the model to prioritize visual evidence over inherent parametric biases. Evaluations on both generative and discriminative VLM tasks demonstrate the significant effectiveness of ALEAHallu in alleviating hallucinations.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
激活-定位-编辑的对抗参数编辑缓解VLM幻觉。

### 2. 核心内容
针对视觉语言模型因过度依赖语言先验和视觉特征整合不足而产生幻觉的问题，本文提出一种对抗式参数编辑框架，遵循激活-定位-编辑范式，定位并编辑与幻觉相关的参数。方法无需依赖不可训练的启发式解码校准，提升了干预的可优化性。实验表明该框架能有效缓解幻觉并保持模型能力，为VLM幻觉的因果式参数干预提供了新思路。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39336](https://ojs.aaai.org/index.php/AAAI/article/view/39336)

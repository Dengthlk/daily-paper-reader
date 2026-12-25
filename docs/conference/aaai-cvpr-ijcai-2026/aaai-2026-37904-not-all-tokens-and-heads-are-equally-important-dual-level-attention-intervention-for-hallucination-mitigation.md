---
title: "Not All Tokens and Heads Are Equally Important: Dual-Level Attention Intervention for Hallucination Mitigation"
title_zh: 并非所有token与注意力头都同等重要：用于幻觉缓解的双层注意力干预
authors: "Lexiang Tang, Xianwei Zhuang, Bang Yang, Zhiyuan Hu, Hongxiang Li, Lu Ma, Jinghan Ru, Yuexian Zou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37904/41866"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 分析LVLM中异常的注意力行为与注意力头，以干预视觉幻觉
tldr: 大视觉语言模型虽在多模态任务上表现出色，却常生成与视觉内容不符的自信幻觉，根源在于视觉注意力不足与语言先验主导。作者提出VisFlow，一个轻量免训练框架，发现token与注意力头对幻觉的贡献并不均等，并识别出三类异常注意力行为，进而在token与注意力头双层级直接调制注意力分配。实验显示该干预显著缓解视觉幻觉并保持模型通用多模态能力。该工作表明细粒度注意力模式分析是理解与改善LVLM幻觉的有效途径。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 大视觉语言模型易产生视觉幻觉，主要源于视觉注意力不足与语言先验主导等注意力分配失衡问题。
method: 提出免训练框架VisFlow，识别三类异常注意力行为，并在token与注意力头两个层级直接调制注意力模式。
result: 实验显示该注意力干预显著降低视觉幻觉，同时保持模型的通用多模态性能。
conclusion: 证明精细的注意力分配干预是缓解LVLM幻觉的轻量且有效手段。
---

## Abstract
Large vision-language models (LVLMs) have demonstrated impressive capabilities across diverse multimodal tasks, yet they remain highly susceptible to visual hallucinations (VH), often producing confident but inaccurate descriptions of visual content. Building on the insight that not all tokens and attention heads contribute equally to VH mitigation, we introduce VisFlow, a lightweight and training-free framework that alleviates hallucinations by directly modulating attention patterns during inference. To address two primary challenges of VH, namely insufficient visual attention and the dominance of language priors, we identify three problematic attention behaviors in LVLMs: (1) disproportionate allocation of attention to uninformative or trailing visual tokens, (2) over-dependence on the previously generated token, and (3) excessive fixation on system prompts that hinders multimodal integration. To overcome these issues, VisFlow introduces a dual-level Attention Intervention, consisting of Token-level Attention Intervention (TAI), which reinforces attention to salient visual regions, and Head-level Attention Intervention (HAI), which suppresses undue focus on system prompts and adjacent text tokens. Together, these interventions strengthen visual alignment while reducing linguistic bias. Extensive experiments across diverse models and benchmarks demonstrate that VisFlow effectively mitigates hallucinations with minimal computational overhead.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
分析LVLM中异常的注意力行为与注意力头，以干预视觉幻觉。

### 2. 核心内容
大视觉语言模型虽在多模态任务上表现出色，却常生成与视觉内容不符的自信幻觉，根源在于视觉注意力不足与语言先验主导。作者提出VisFlow，一个轻量免训练框架，发现token与注意力头对幻觉的贡献并不均等，并识别出三类异常注意力行为，进而在token与注意力头双层级直接调制注意力分配。实验显示该干预显著缓解视觉幻觉并保持模型通用多模态能力。该工作表明细粒度注意力模式分析是理解与改善LVLM幻觉的有效途径。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37904](https://ojs.aaai.org/index.php/AAAI/article/view/37904)

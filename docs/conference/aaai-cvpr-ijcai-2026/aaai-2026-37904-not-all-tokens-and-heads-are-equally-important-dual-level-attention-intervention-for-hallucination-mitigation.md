---
title: "Not All Tokens and Heads Are Equally Important: Dual-Level Attention Intervention for Hallucination Mitigation"
title_zh: 并非所有Token和注意力头都同等重要：用于幻觉缓解的双层次注意力干预
authors: "Lexiang Tang, Xianwei Zhuang, Bang Yang, Zhiyuan Hu, Hongxiang Li, Lu Ma, Jinghan Ru, Yuexian Zou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37904/41866"
tags: ["query:mllm-percept"]
score: 8.0
evidence: Token与注意力头双层次干预缓解幻觉
tldr: 针对大型视觉语言模型易产生视觉幻觉的问题，本文发现不同视觉Token和注意力头对幻觉的贡献并不均衡，并识别出视觉注意力不足与语言先验主导等异常注意力行为。为此提出VisFlow，一种无需训练的推理期双层次注意力干预框架，直接调制Token与注意力头模式。实验表明该方法能有效缓解幻觉且保持通用能力，为从注意力路由角度理解和干预VLM幻觉提供了轻量方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 大型视觉语言模型虽具备强多模态能力，但仍易产生视觉幻觉，且不同Token和注意力头对幻觉的贡献并不均衡。
method: 提出VisFlow训练无关框架，在推理期识别并调制异常Token与注意力头模式，以纠正视觉注意力不足和语言先验主导。
result: 实验表明该双层次注意力干预能有效降低视觉幻觉，同时保持模型通用多模态性能。
conclusion: 说明从Token和注意力头层面干预注意力路由是缓解LVLM幻觉的轻量有效途径。
---

## Abstract
Large vision-language models (LVLMs) have demonstrated impressive capabilities across diverse multimodal tasks, yet they remain highly susceptible to visual hallucinations (VH), often producing confident but inaccurate descriptions of visual content. Building on the insight that not all tokens and attention heads contribute equally to VH mitigation, we introduce VisFlow, a lightweight and training-free framework that alleviates hallucinations by directly modulating attention patterns during inference. To address two primary challenges of VH, namely insufficient visual attention and the dominance of language priors, we identify three problematic attention behaviors in LVLMs: (1) disproportionate allocation of attention to uninformative or trailing visual tokens, (2) over-dependence on the previously generated token, and (3) excessive fixation on system prompts that hinders multimodal integration. To overcome these issues, VisFlow introduces a dual-level Attention Intervention, consisting of Token-level Attention Intervention (TAI), which reinforces attention to salient visual regions, and Head-level Attention Intervention (HAI), which suppresses undue focus on system prompts and adjacent text tokens. Together, these interventions strengthen visual alignment while reducing linguistic bias. Extensive experiments across diverse models and benchmarks demonstrate that VisFlow effectively mitigates hallucinations with minimal computational overhead.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
Token与注意力头双层次干预缓解幻觉。

### 2. 核心内容
针对大型视觉语言模型易产生视觉幻觉的问题，本文发现不同视觉Token和注意力头对幻觉的贡献并不均衡，并识别出视觉注意力不足与语言先验主导等异常注意力行为。为此提出VisFlow，一种无需训练的推理期双层次注意力干预框架，直接调制Token与注意力头模式。实验表明该方法能有效缓解幻觉且保持通用能力，为从注意力路由角度理解和干预VLM幻觉提供了轻量方案。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37904](https://ojs.aaai.org/index.php/AAAI/article/view/37904)

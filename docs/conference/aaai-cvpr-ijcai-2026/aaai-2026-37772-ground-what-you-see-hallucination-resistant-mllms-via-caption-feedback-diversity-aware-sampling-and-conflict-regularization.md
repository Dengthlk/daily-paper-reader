---
title: "Ground What You See: Hallucination-Resistant MLLMs via Caption Feedback, Diversity-Aware Sampling, and Conflict Regularization"
title_zh: 眼见为实：通过描述反馈、多样性感知采样与冲突正则化构建抗幻觉多模态大模型
authors: "Miao Pan, Wangjie Gan, Jintao Chen, Wenqi Zhang, Sun Bing, Jianwei Yin, Xuhong Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37772/41734"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 分析多模态大模型幻觉成因并缓解训练中的视觉感知错误
tldr: 该文针对强化学习训练中多模态大模型幻觉频发的问题，系统分析了链式视觉推理中的错误传播、采样多样性不足与奖励冲突三类成因。作者提出结合描述反馈、多样性感知采样与冲突正则化的训练策略，抑制不准确视觉描述对后续推理的锚定效应。实验表明该方法能有效降低幻觉并提升视觉推理可靠性，为MLLM的可靠优化提供了可复用方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 强化学习优化过程中多模态大模型的幻觉问题尤为突出，错误视觉描述会锚定后续推理。
method: 分析幻觉三大成因，并提出描述反馈、多样性感知采样与冲突正则化相结合的RL训练策略。
result: 实验显示该策略显著抑制了视觉推理中的错误传播，降低了幻觉发生率并保持推理性能。
conclusion: 为MLLM在强化学习训练中的幻觉成因分析与可靠优化提供了系统性诊断与可复用方法。
---

## Abstract
Multimodal large language models (MLLMs) have achieved significant results in various tasks, but their practical application is still severely constrained by hallucination issues, which are particularly prominent in reinforcement learning (RL) optimization processes. This paper systematically analyzes the causes of hallucinations in MLLM under RL training, identifying three key factors: (1) The model relies heavily on chained visual reasoning to guide decision-making during RL training. Thus, error and irrelevant information in visual reasoning can easily cause hallucinations, including inaccurate initial visual descriptions that anchor subsequent inferences to incorrect information, as well as redundant and broad inferential information; (2) Insufficient exploration diversity during the policy optimization phase, causing the model to output overly confident results; (3) The destructive conflict between different samples during optimization is a key factor that leads to false associations and unstable parameter updates. To address these issues, we propose a solution framework comprising three core modules. First, to improve the accuracy of visual localization, we add planning and caption stages before thinking and answer stages. To enhance initial visual descriptions ability, we allow LLMs to respond based solely on the caption and provide corresponding caption reward based on the quality of the response. Second, to enhance exploration capabilities, we classify samples based on the mean and variance of the reward distribution and select samples with high reward variance for training, thereby increasing the model's focus on diverse samples. Finally, to mitigate conflicts between training samples, we identify neural tangent kernel (NTK) similarity as the key factor. Rather than minimizing it uniformly, we regulate NTK similarity by grouping sample pairs based on a similarity threshold. An InfoNCE loss is then applied to pull dissimilar pairs closer and push overly similar ones apart, guiding interactions toward a balanced range. The experimental results demonstrate that the proposed method significantly reduces the hallucination rate and effectively improves the inference accuracy of MLLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
分析多模态大模型幻觉成因并缓解训练中的视觉感知错误。

### 2. 核心内容
该文针对强化学习训练中多模态大模型幻觉频发的问题，系统分析了链式视觉推理中的错误传播、采样多样性不足与奖励冲突三类成因。作者提出结合描述反馈、多样性感知采样与冲突正则化的训练策略，抑制不准确视觉描述对后续推理的锚定效应。实验表明该方法能有效降低幻觉并提升视觉推理可靠性，为MLLM的可靠优化提供了可复用方案。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37772](https://ojs.aaai.org/index.php/AAAI/article/view/37772)

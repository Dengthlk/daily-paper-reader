---
title: "Ground What You See: Hallucination-Resistant MLLMs via Caption Feedback, Diversity-Aware Sampling, and Conflict Regularization"
title_zh: 看清你所见：以描述反馈、多样性采样与冲突正则化构建抗幻觉MLLM
authors: "Miao Pan, Wangjie Gan, Jintao Chen, Wenqi Zhang, Sun Bing, Jianwei Yin, Xuhong Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37772/41734"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 分析强化学习训练中MLLM幻觉成因并提出反馈与正则化抑制方法
tldr: 多模态大模型在强化学习优化过程中幻觉问题尤为突出，错误或不相关的视觉推理会锚定后续推断。本文系统分析RL训练下幻觉产生的三类关键因素，包括不准确的初始视觉描述与依赖链式视觉推理带来的误差累积。为此提出基于描述反馈、多样性感知采样与冲突正则化的方法，引导模型以可靠视觉证据为依据进行推理。实验表明该方案在RL训练中显著降低幻觉并提升回答的视觉忠实度。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: MLLM在强化学习训练中易因错误的链式视觉推理与不准确初始描述而产生幻觉。
method: 提出描述反馈、多样性感知采样与冲突正则化相结合的训练策略，强化可靠视觉证据的引导作用。
result: 在强化学习训练场景下显著降低幻觉率并提升视觉推理的忠实度。
conclusion: 从训练动态角度定位幻觉成因并给出可操作的缓解方案，为抗幻觉MLLM训练提供参考。
---

## Abstract
Multimodal large language models (MLLMs) have achieved significant results in various tasks, but their practical application is still severely constrained by hallucination issues, which are particularly prominent in reinforcement learning (RL) optimization processes. This paper systematically analyzes the causes of hallucinations in MLLM under RL training, identifying three key factors: (1) The model relies heavily on chained visual reasoning to guide decision-making during RL training. Thus, error and irrelevant information in visual reasoning can easily cause hallucinations, including inaccurate initial visual descriptions that anchor subsequent inferences to incorrect information, as well as redundant and broad inferential information; (2) Insufficient exploration diversity during the policy optimization phase, causing the model to output overly confident results; (3) The destructive conflict between different samples during optimization is a key factor that leads to false associations and unstable parameter updates. To address these issues, we propose a solution framework comprising three core modules. First, to improve the accuracy of visual localization, we add planning and caption stages before thinking and answer stages. To enhance initial visual descriptions ability, we allow LLMs to respond based solely on the caption and provide corresponding caption reward based on the quality of the response. Second, to enhance exploration capabilities, we classify samples based on the mean and variance of the reward distribution and select samples with high reward variance for training, thereby increasing the model's focus on diverse samples. Finally, to mitigate conflicts between training samples, we identify neural tangent kernel (NTK) similarity as the key factor. Rather than minimizing it uniformly, we regulate NTK similarity by grouping sample pairs based on a similarity threshold. An InfoNCE loss is then applied to pull dissimilar pairs closer and push overly similar ones apart, guiding interactions toward a balanced range. The experimental results demonstrate that the proposed method significantly reduces the hallucination rate and effectively improves the inference accuracy of MLLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
分析强化学习训练中MLLM幻觉成因并提出反馈与正则化抑制方法。

### 2. 核心内容
多模态大模型在强化学习优化过程中幻觉问题尤为突出，错误或不相关的视觉推理会锚定后续推断。本文系统分析RL训练下幻觉产生的三类关键因素，包括不准确的初始视觉描述与依赖链式视觉推理带来的误差累积。为此提出基于描述反馈、多样性感知采样与冲突正则化的方法，引导模型以可靠视觉证据为依据进行推理。实验表明该方案在RL训练中显著降低幻觉并提升回答的视觉忠实度。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37772](https://ojs.aaai.org/index.php/AAAI/article/view/37772)

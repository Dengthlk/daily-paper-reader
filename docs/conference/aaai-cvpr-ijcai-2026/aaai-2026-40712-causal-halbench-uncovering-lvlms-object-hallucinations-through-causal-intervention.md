---
title: "Causal-HalBench: Uncovering LVLMs Object Hallucinations Through Causal Intervention"
title_zh: Causal-HalBench：通过因果干预揭示大型视觉语言模型的物体幻觉
authors: "Zhe Xu, Zhicai Wang, Junkang Wu, Jinda Lu, Xiang Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40712/44673"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 用因果干预与结构因果模型分析 LVLM 物体幻觉背后的共现虚假相关
tldr: 大型视觉语言模型常出现物体幻觉，本文认为其根源在于训练中高度共现物体形成的虚假相关。作者将因果分析引入 LVLM 物体识别场景，建立结构因果模型，形式化定义并量化由共现引发的虚假相关，并据此构建 Causal-HalBench 基准。实验通过因果干预揭示了视觉上下文对幻觉的影响，为幻觉诊断与缓解提供了可解释的因果评测框架。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 大型视觉语言模型的物体幻觉多源于训练中高度共现物体形成的虚假相关，但现有基准缺乏形式化刻画。
method: 将因果分析引入 LVLM 物体识别，建立结构因果模型形式化定义虚假相关，并构建 Causal-HalBench 基准。
result: 通过因果干预定量评估共现引发的虚假相关，揭示了视觉上下文对物体幻觉的因果影响。
conclusion: 为 LVLM 物体幻觉提供了可解释的因果评测与诊断框架。
---

## Abstract
Large Vision-Language Models (LVLMs) often suffer from object hallucination, making erroneous judgments about the presence of objects in images. We propose this primarily stems from spurious correlations arising when models strongly associate highly co-occurring objects during training, leading to hallucinated objects influenced by visual context. Current benchmarks mainly focus on hallucination detection but lack a formal characterization and quantitative evaluation of spurious correlations in LVLMs. To address this, we introduce causal analysis into the object recognition scenario of LVLMs, establishing a Structural Causal Model (SCM). Utilizing the language of causality, we formally define spurious correlations arising from co-occurrence bias. To quantify the influence induced by these spurious correlations, we develop Causal-HalBench, a benchmark specifically constructed with counterfactual samples and integrated with comprehensive causal metrics designed to assess model robustness against spurious correlations. Concurrently, we propose an extensible pipeline for the construction of these counterfactual samples, leveraging the capabilities of proprietary LVLMs and Text-to-Image (T2I) models for their generation. Our evaluations on mainstream LVLMs using Causal-HalBench demonstrate these models exhibit susceptibility to spurious correlations, albeit to varying extents.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用因果干预与结构因果模型分析 LVLM 物体幻觉背后的共现虚假相关。

### 2. 核心内容
大型视觉语言模型常出现物体幻觉，本文认为其根源在于训练中高度共现物体形成的虚假相关。作者将因果分析引入 LVLM 物体识别场景，建立结构因果模型，形式化定义并量化由共现引发的虚假相关，并据此构建 Causal-HalBench 基准。实验通过因果干预揭示了视觉上下文对幻觉的影响，为幻觉诊断与缓解提供了可解释的因果评测框架。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40712](https://ojs.aaai.org/index.php/AAAI/article/view/40712)

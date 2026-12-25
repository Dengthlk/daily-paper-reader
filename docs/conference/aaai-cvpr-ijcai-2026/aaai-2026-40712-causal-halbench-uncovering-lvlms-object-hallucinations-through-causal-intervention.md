---
title: "Causal-HalBench: Uncovering LVLMs Object Hallucinations Through Causal Intervention"
title_zh: Causal-HalBench：通过因果干预揭示LVLM的物体幻觉
authors: "Zhe Xu, Zhicai Wang, Junkang Wu, Jinda Lu, Xiang Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40712/44673"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 用结构因果模型对LVLM物体幻觉进行因果干预分析
tldr: 大视觉语言模型常因训练中物体共现的伪相关而错误地虚构物体。本文引入因果分析建立结构因果模型，形式化定义共现导致的伪相关并提出量化评测基准Causal-HalBench，并通过因果干预揭示幻觉产生的机制。该工作为幻觉的因果解释与诊断提供了系统化工具，推动了可解释评估的发展。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有幻觉评测多停留在检测层面，缺乏对LVLM伪相关的形式化刻画与定量分析。
method: 引入因果分析构建结构因果模型，定义共现伪相关并提出因果干预式的评测基准。
result: 基准量化揭示了视觉上下文伪相关与物体幻觉之间的因果关系。
conclusion: 为LVLM幻觉提供了因果层面的解释与可复用的诊断评测框架。
---

## Abstract
Large Vision-Language Models (LVLMs) often suffer from object hallucination, making erroneous judgments about the presence of objects in images. We propose this primarily stems from spurious correlations arising when models strongly associate highly co-occurring objects during training, leading to hallucinated objects influenced by visual context. Current benchmarks mainly focus on hallucination detection but lack a formal characterization and quantitative evaluation of spurious correlations in LVLMs. To address this, we introduce causal analysis into the object recognition scenario of LVLMs, establishing a Structural Causal Model (SCM). Utilizing the language of causality, we formally define spurious correlations arising from co-occurrence bias. To quantify the influence induced by these spurious correlations, we develop Causal-HalBench, a benchmark specifically constructed with counterfactual samples and integrated with comprehensive causal metrics designed to assess model robustness against spurious correlations. Concurrently, we propose an extensible pipeline for the construction of these counterfactual samples, leveraging the capabilities of proprietary LVLMs and Text-to-Image (T2I) models for their generation. Our evaluations on mainstream LVLMs using Causal-HalBench demonstrate these models exhibit susceptibility to spurious correlations, albeit to varying extents.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用结构因果模型对LVLM物体幻觉进行因果干预分析。

### 2. 核心内容
大视觉语言模型常因训练中物体共现的伪相关而错误地虚构物体。本文引入因果分析建立结构因果模型，形式化定义共现导致的伪相关并提出量化评测基准Causal-HalBench，并通过因果干预揭示幻觉产生的机制。该工作为幻觉的因果解释与诊断提供了系统化工具，推动了可解释评估的发展。

### 3. 对应检索需求
activation patching and causal tracing for interpreting multimodal model behavior。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40712](https://ojs.aaai.org/index.php/AAAI/article/view/40712)

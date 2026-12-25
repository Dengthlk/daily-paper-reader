---
title: "Taming the Phantom: Token-Asymmetric Filtering for Hallucination Mitigation in Large Vision-Language Models"
title_zh: 驯服幻影：面向大型视觉语言模型幻觉缓解的Token非对称过滤
authors: "Shuyi Ouyang, Hongyi Wang, Gongfan Fang, Xinyin Ma, Lanfen Lin, Xinchao Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37768/41730"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 从Token层面分析视觉激活层中的跨模态交互以缓解幻觉
tldr: 针对大型视觉语言模型幻觉成因多停留在模态层面、缺乏更细粒度交互分析的问题，本文在Token层面考察视觉激活层中的跨模态信息流，发现少量文本Token对视觉理解产生不成比例的影响，且模型虽能识别关键视觉线索却关注不足。为此提出Token非对称过滤方法，对文本与视觉Token进行差异化调控，抑制误导性文本信号并强化关键视觉线索。实验表明该方法能有效降低幻觉、提升生成可靠性，为从Token交互角度理解和缓解LVLM幻觉提供了新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有LVLM幻觉研究多停留在模态层面，缺乏对Token级跨模态交互模式的深入分析。
method: 通过Token级分析定位视觉激活层中影响过大的文本Token，并提出非对称过滤策略以差异化调控文本与视觉Token。
result: 分析发现少量文本Token可超越视觉模态影响理解，过滤后能减少对关键视觉线索的忽视并缓解幻觉。
conclusion: 表明Token级跨模态交互是幻觉的重要来源，非对称过滤为LVLM幻觉缓解提供了有效且可解释的途径。
---

## Abstract
Hallucination in Large Vision-Language Models (LVLMs) remains a critical challenge, undermining their reliability in real-world applications. Existing studies have investigated the causes of hallucination at the modality level  and proposed effective strategies. However,  interaction patterns beyond the modality level remain insufficiently explored. In this paper, we conduct a token-level analysis and identify two key phenomena: (1) a small subset of textual tokens in LVLMs exert disproportionate influence in the visual-active layers, surpassing that of the visual modality and potentially misleading visual understanding; (2) while LVLMs can correctly identify key visual information, insufficient focus on these cues can sometimes lead to hallucinations. Based on such observation, we attribute hallucinations in LVLMs to two token-level causes: the disproportionate influence of certain textual tokens (phantom tokens) and the underutilization of critical visual cues (anchor tokens).  To mitigate these issues, we introduce Token-Asymmetric Filtering (TAF)—a training-free, plug-and-play method that modulates intermediate attention maps in LVLMs. TAF isolates the influence of phantom tokens and emphasizes the influence of anchor tokens in the visual-active layers. Experimental results across multiple benchmarks demonstrate that TAF significantly mitigates hallucinations across a range of state-of-the-art LVLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
从Token层面分析视觉激活层中的跨模态交互以缓解幻觉。

### 2. 核心内容
针对大型视觉语言模型幻觉成因多停留在模态层面、缺乏更细粒度交互分析的问题，本文在Token层面考察视觉激活层中的跨模态信息流，发现少量文本Token对视觉理解产生不成比例的影响，且模型虽能识别关键视觉线索却关注不足。为此提出Token非对称过滤方法，对文本与视觉Token进行差异化调控，抑制误导性文本信号并强化关键视觉线索。实验表明该方法能有效降低幻觉、提升生成可靠性，为从Token交互角度理解和缓解LVLM幻觉提供了新思路。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37768](https://ojs.aaai.org/index.php/AAAI/article/view/37768)

---
title: "Taming the Phantom: Token-Asymmetric Filtering for Hallucination Mitigation in Large Vision-Language Models"
title_zh: 驯服幻影：面向大型视觉语言模型幻觉缓解的令牌非对称过滤
authors: "Shuyi Ouyang, Hongyi Wang, Gongfan Fang, Xinyin Ma, Lanfen Lin, Xinchao Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37768/41730"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 令牌级分析视觉活跃层中的跨模态信息主导与路由失衡
tldr: 该文针对大视觉语言模型的幻觉问题，指出现有研究多停留在模态层面而忽视令牌级交互模式。作者在令牌粒度分析中发现少数文本令牌在视觉活跃层的影响超过视觉模态，且模型对关键视觉线索关注不足。据此提出令牌非对称过滤策略，在解码时抑制过度主导的文本令牌并强化视觉线索。实验表明该方法能有效降低幻觉，为从跨模态信息路由角度缓解幻觉提供了可解释依据。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有幻觉研究多停留在模态层面，缺乏对视觉活跃层内令牌级跨模态交互模式的探索。
method: 通过令牌级分析识别文本令牌过度主导与视觉线索关注不足两类现象，并提出令牌非对称过滤策略进行解码干预。
result: 分析显示少数文本令牌在视觉活跃层影响超过视觉模态，过滤后幻觉显著降低。
conclusion: 从令牌粒度揭示跨模态信息路由失衡，为幻觉缓解提供可解释的干预依据。
---

## Abstract
Hallucination in Large Vision-Language Models (LVLMs) remains a critical challenge, undermining their reliability in real-world applications. Existing studies have investigated the causes of hallucination at the modality level  and proposed effective strategies. However,  interaction patterns beyond the modality level remain insufficiently explored. In this paper, we conduct a token-level analysis and identify two key phenomena: (1) a small subset of textual tokens in LVLMs exert disproportionate influence in the visual-active layers, surpassing that of the visual modality and potentially misleading visual understanding; (2) while LVLMs can correctly identify key visual information, insufficient focus on these cues can sometimes lead to hallucinations. Based on such observation, we attribute hallucinations in LVLMs to two token-level causes: the disproportionate influence of certain textual tokens (phantom tokens) and the underutilization of critical visual cues (anchor tokens).  To mitigate these issues, we introduce Token-Asymmetric Filtering (TAF)—a training-free, plug-and-play method that modulates intermediate attention maps in LVLMs. TAF isolates the influence of phantom tokens and emphasizes the influence of anchor tokens in the visual-active layers. Experimental results across multiple benchmarks demonstrate that TAF significantly mitigates hallucinations across a range of state-of-the-art LVLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
令牌级分析视觉活跃层中的跨模态信息主导与路由失衡。

### 2. 核心内容
该文针对大视觉语言模型的幻觉问题，指出现有研究多停留在模态层面而忽视令牌级交互模式。作者在令牌粒度分析中发现少数文本令牌在视觉活跃层的影响超过视觉模态，且模型对关键视觉线索关注不足。据此提出令牌非对称过滤策略，在解码时抑制过度主导的文本令牌并强化视觉线索。实验表明该方法能有效降低幻觉，为从跨模态信息路由角度缓解幻觉提供了可解释依据。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37768](https://ojs.aaai.org/index.php/AAAI/article/view/37768)

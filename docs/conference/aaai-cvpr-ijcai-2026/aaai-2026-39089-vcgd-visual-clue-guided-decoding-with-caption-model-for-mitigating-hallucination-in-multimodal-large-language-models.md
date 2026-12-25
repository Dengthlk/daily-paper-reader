---
title: "VCGD: Visual Clue Guided Decoding with Caption Model for Mitigating Hallucination in Multimodal Large Language Models"
title_zh: VCGD：借助描述模型与视觉线索引导解码缓解多模态大模型幻觉
authors: "Guoqing Chen, Fu Zhang, Bingqian Liu, Chenglong Lu, Jingwei Cheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39089/43051"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 视觉线索引导解码缓解幻觉
tldr: 多模态大模型仍受幻觉困扰，现有方法多依赖对视觉或指令输入的人工扰动并以输出差异为参考，易受模型自身能力限制而产生幻觉传播。论文提出视觉线索引导解码策略VCGD，引入辅助描述模型生成可靠视觉线索来约束解码过程。实验显示该方法在保持生成流畅性的同时显著提升回答与图像的一致性，为推理期幻觉缓解提供了更可靠的参考来源设计。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有幻觉缓解依赖人工扰动输入与模型自生成参考，易受能力限制并造成幻觉传播。
method: 提出视觉线索引导解码VCGD，引入辅助描述模型生成可靠视觉线索约束解码。
result: 在保持生成流畅性的同时提升回答与图像的一致性。
conclusion: 外部可靠视觉线索可更稳健地缓解推理期幻觉。
---

## Abstract
Multimodal large language models (MLLMs) demonstrate strong capabilities in multimodal understanding, reasoning, and interaction but still face the fundamental limitation of hallucinations, where they generate erroneous or fabricated information. Most existing research induces hallucinations by manually perturbing visual or instruction inputs, then uses output differences or model-generated descriptions as references to mitigate hallucinations and improve responsevisual consistency. However, these methods are constrained by model capabilities and prone to hallucination propagation. We propose Visual Clue Guided Decoding (VCGD), a novel decoding strategy that introduces an auxiliary Caption Model to generate precise visual clues during decoding for guiding model generation. It further incorporates image confidence constraints to critically suppress hallucination propagation during generation, thereby significantly improving content reliability and visual consistency. Specifically, VCGD leverages high-quality visual descriptions to guide MLLMs in correcting perceptual biases while generating answers. Furthermore, we introduce a Reinforcement Learning-based training paradigm for the Caption Model, in which a Reward Agent provides feedback on the quality of visual clues, further enhancing the accuracy of visual information. Extensive experiments across multiple benchmark datasets and state-of-the-art MLLMs demonstrate that VCGD significantly reduces hallucination rates and improves cross-modal consistency. Our method exhibits strong generalizability and scalability, offering an effective decoding enhancement strategy that can be seamlessly integrated into existing multimodal frameworks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
视觉线索引导解码缓解幻觉。

### 2. 核心内容
多模态大模型仍受幻觉困扰，现有方法多依赖对视觉或指令输入的人工扰动并以输出差异为参考，易受模型自身能力限制而产生幻觉传播。论文提出视觉线索引导解码策略VCGD，引入辅助描述模型生成可靠视觉线索来约束解码过程。实验显示该方法在保持生成流畅性的同时显著提升回答与图像的一致性，为推理期幻觉缓解提供了更可靠的参考来源设计。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39089](https://ojs.aaai.org/index.php/AAAI/article/view/39089)

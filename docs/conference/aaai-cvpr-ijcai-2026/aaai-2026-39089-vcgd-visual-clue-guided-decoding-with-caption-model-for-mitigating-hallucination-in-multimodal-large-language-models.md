---
title: "VCGD: Visual Clue Guided Decoding with Caption Model for Mitigating Hallucination in Multimodal Large Language Models"
title_zh: VCGD：借助字幕模型视觉线索引导解码以缓解多模态大模型幻觉
authors: "Guoqing Chen, Fu Zhang, Bingqian Liu, Chenglong Lu, Jingwei Cheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39089/43051"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 以视觉线索引导解码缓解多模态大模型幻觉并提升视觉一致性
tldr: 多模态大模型仍易产生幻觉，现有方法多通过人工扰动输入或模型自生成描述来构造参考，受限于模型能力且容易传播幻觉。作者提出视觉线索引导解码 VCGD，引入辅助字幕模型生成视觉线索，并在解码过程中以其引导回答生成，从而增强输出与视觉内容的一致性。实验表明该策略可有效降低幻觉并提升视觉一致性，为推理期幻觉缓解提供了可插拔的解码方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有幻觉缓解方法依赖人工扰动输入或模型自生成描述，受模型能力限制且易传播幻觉。
method: 引入辅助字幕模型生成视觉线索，并用这些线索引导多模态大模型的解码过程。
result: 实验表明该解码策略有效降低幻觉并提升回答与视觉内容的一致性。
conclusion: 提供了一种可插拔的推理期解码策略用于缓解多模态大模型幻觉。
---

## Abstract
Multimodal large language models (MLLMs) demonstrate strong capabilities in multimodal understanding, reasoning, and interaction but still face the fundamental limitation of hallucinations, where they generate erroneous or fabricated information. Most existing research induces hallucinations by manually perturbing visual or instruction inputs, then uses output differences or model-generated descriptions as references to mitigate hallucinations and improve responsevisual consistency. However, these methods are constrained by model capabilities and prone to hallucination propagation. We propose Visual Clue Guided Decoding (VCGD), a novel decoding strategy that introduces an auxiliary Caption Model to generate precise visual clues during decoding for guiding model generation. It further incorporates image confidence constraints to critically suppress hallucination propagation during generation, thereby significantly improving content reliability and visual consistency. Specifically, VCGD leverages high-quality visual descriptions to guide MLLMs in correcting perceptual biases while generating answers. Furthermore, we introduce a Reinforcement Learning-based training paradigm for the Caption Model, in which a Reward Agent provides feedback on the quality of visual clues, further enhancing the accuracy of visual information. Extensive experiments across multiple benchmark datasets and state-of-the-art MLLMs demonstrate that VCGD significantly reduces hallucination rates and improves cross-modal consistency. Our method exhibits strong generalizability and scalability, offering an effective decoding enhancement strategy that can be seamlessly integrated into existing multimodal frameworks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以视觉线索引导解码缓解多模态大模型幻觉并提升视觉一致性。

### 2. 核心内容
多模态大模型仍易产生幻觉，现有方法多通过人工扰动输入或模型自生成描述来构造参考，受限于模型能力且容易传播幻觉。作者提出视觉线索引导解码 VCGD，引入辅助字幕模型生成视觉线索，并在解码过程中以其引导回答生成，从而增强输出与视觉内容的一致性。实验表明该策略可有效降低幻觉并提升视觉一致性，为推理期幻觉缓解提供了可插拔的解码方案。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39089](https://ojs.aaai.org/index.php/AAAI/article/view/39089)

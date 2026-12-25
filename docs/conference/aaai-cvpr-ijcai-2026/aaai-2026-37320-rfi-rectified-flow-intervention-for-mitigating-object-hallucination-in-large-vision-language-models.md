---
title: "RFI: Rectified Flow Intervention for Mitigating Object Hallucination in Large Vision-Language Models"
title_zh: RFI：用于缓解大型视觉语言模型目标幻觉的整流流干预
authors: "Junyu Cheng, Zhibiao Liang, Yidong Chen, Shuangyin Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37320/41282"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 用整流流干预缓解目标幻觉
tldr: 针对大型视觉语言模型产生与图像不一致的目标幻觉，且现有动态注意力或静态干预各有局限，本文提出RFI整流流干预方法，利用整流流在生成过程中注入自适应干预。方法兼顾语言先验保留与图像相关灵活性。实验表明RFI能有效缓解目标幻觉并保持多模态能力，为幻觉干预提供了新路径。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 大型视觉语言模型常出现目标幻觉，现有动态干预可能压制语言先验，静态干预又难以适应不同图像和问题。
method: 提出RFI整流流干预方法，在生成过程中利用整流流注入随输入自适应的干预向量，以缓解目标幻觉。
result: 实验显示RFI在降低目标幻觉的同时能够保持模型的多模态理解能力。
conclusion: 表明整流流干预可在灵活性与语言先验保留之间取得更好平衡。
---

## Abstract
Large Vision-Language Models (LVLMs) have demonstrated remarkable capabilities in multimodal understanding and generation by integrating visual and textual data. However, these models frequently exhibit object hallucination problems: generating outputs that are inconsistent with the input image. Existing improved methods for mitigating hallucinations still suffer from two key limitations: dynamic approaches based on logits or attention mechanisms risk suppressing valuable linguistic priors, whereas static methods that employ fixed intervention vectors lack the flexibility to adapt to diverse images and questions. To address these issues, we propose RFI (Rectified Flow Intervention), a novel approach that harnesses the linear trajectory design of rectified flow for input-specific adaptation and employs gradient correction to ensure coherent generation, effectively combining the adaptability of dynamic methods with the stability of static ones. RFI dynamically predicts latent-space intervention vectors while requiring only a single forward pass in LVLMs per question, achieving computational efficiency (1.09x latency overhead for 100 new tokens). Extensive experiments show RFI significantly reduces hallucinations, achieving superior performance compared to existing advanced methods, highlighting its effectiveness as a lightweight plug-and-play method for reducing LVLM's hallucination in practical applications.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用整流流干预缓解目标幻觉。

### 2. 核心内容
针对大型视觉语言模型产生与图像不一致的目标幻觉，且现有动态注意力或静态干预各有局限，本文提出RFI整流流干预方法，利用整流流在生成过程中注入自适应干预。方法兼顾语言先验保留与图像相关灵活性。实验表明RFI能有效缓解目标幻觉并保持多模态能力，为幻觉干预提供了新路径。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37320](https://ojs.aaai.org/index.php/AAAI/article/view/37320)

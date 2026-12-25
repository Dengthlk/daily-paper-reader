---
title: "FAM: Fine-Grained Alignment Matters in Multimodal Embedding Learning with Large Vision-Language Models"
title_zh: FAM：细粒度对齐在多模态嵌入学习中的重要性
authors: "Tianhang Xiang, Yirui Li, Lizhao Liu, Hongyan Zhi, Chuanshen Chen, Qing Du, Mingkui Tan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39918/43879"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 利用LVLM进行多模态嵌入的细粒度视觉-文本对齐
tldr: 该文针对将大视觉语言模型直接适配为多模态嵌入模型时视觉表示不足、跨模态对齐粗糙的问题，提出细粒度对齐方法FAM，以增强视觉Token表示并建立更精细的视觉-文本对应关系。实验在视觉-文本检索等任务上验证了该方法相对分离编码器和直接适配LVLM的改进。其核心贡献在于细粒度跨模态表示学习，可为VLM内部跨模态融合提供方法借鉴。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 直接适配LVLM做嵌入时视觉表示不足且多模态对齐粗糙。
method: 提出FAM，通过增强视觉表示与细粒度对齐改进多模态嵌入学习。
result: 在视觉-文本检索等任务上取得优于分离编码器和直接适配LVLM的效果。
conclusion: 表明细粒度对齐是多模态嵌入质量的关键，并具跨模态融合借鉴意义。
---

## Abstract
Learning multimodal representation is a fundamental task that supports a wide range of applications such as visual-text retrieval. While pioneering approaches e.g., CLIP paves the way by learning separated encoders for different modalities, they struggle to model complex interactions between modalities, resulting in inferior vision and language representation. Recently, researchers have begun to leverage powerful Large Vision-Language Models (LVLMs) for unimodal or multimodal encoding, showing substantial improvement over separated encoder methods. However, we find that directly adapting LVLMs to embedding models suffers from insufficient visual representation and coarse multimodal alignment. To address these issues, we propose a simple yet effective Fine-grained Alignment Matters (FAM) method to achieve fine-grained vision-language embedding learning with LVLMs. First, to close the gap between the pure generation and multimodal embedding using LVLMs, we propose Multi-granularity Aligned Contrastive (MAC) to explicitly learn and align fine-grained modality representations at multiple granularity levels using image-text pairs. Second, to mitigate the insufficiency of visual representation during adapting LVLMs to downstream embedding tasks, we propose a Vision Embedding Inversion Training (VEIN) strategy to encourage the extracted embeddings to preserve fine-grained visual features. Extensive experiments demonstrate the effectiveness of our method, which achieves superior performance on various downstream multimodal datasets.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用LVLM进行多模态嵌入的细粒度视觉-文本对齐。

### 2. 核心内容
该文针对将大视觉语言模型直接适配为多模态嵌入模型时视觉表示不足、跨模态对齐粗糙的问题，提出细粒度对齐方法FAM，以增强视觉Token表示并建立更精细的视觉-文本对应关系。实验在视觉-文本检索等任务上验证了该方法相对分离编码器和直接适配LVLM的改进。其核心贡献在于细粒度跨模态表示学习，可为VLM内部跨模态融合提供方法借鉴。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39918](https://ojs.aaai.org/index.php/AAAI/article/view/39918)

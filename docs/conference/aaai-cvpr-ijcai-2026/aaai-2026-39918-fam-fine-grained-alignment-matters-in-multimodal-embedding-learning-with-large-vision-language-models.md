---
title: "FAM: Fine-Grained Alignment Matters in Multimodal Embedding Learning with Large Vision-Language Models"
title_zh: FAM：大视觉语言模型多模态嵌入学习中细粒度对齐至关重要
authors: "Tianhang Xiang, Yirui Li, Lizhao Liu, Hongyan Zhi, Chuanshen Chen, Qing Du, Mingkui Tan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39918/43879"
tags: ["query:mllm-percept"]
score: 5.0
evidence: LVLM嵌入存在视觉表征不足与跨模态对齐粗糙问题
tldr: 现有CLIP式双塔难以建模模态间复杂交互，而直接改造大视觉语言模型做嵌入又面临视觉表征不足与跨模态对齐粗糙的问题。本文提出FAM，在嵌入学习中引入细粒度视觉与语义对齐。实验在多模态检索等任务上取得提升，说明细粒度对齐是释放LVLM表征能力的关键。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 直接将大视觉语言模型改造为嵌入模型会导致视觉表征不足和跨模态对齐粗糙。
method: 提出FAM细粒度对齐方法，强化视觉细节表征与视觉-文本的细粒度匹配。
result: 在视觉-文本检索等任务上，FAM优于基于分离编码器与朴素LVLM适配的基线。
conclusion: 强调细粒度视觉对齐对高质量多模态表示学习的重要作用。
---

## Abstract
Learning multimodal representation is a fundamental task that supports a wide range of applications such as visual-text retrieval. While pioneering approaches e.g., CLIP paves the way by learning separated encoders for different modalities, they struggle to model complex interactions between modalities, resulting in inferior vision and language representation. Recently, researchers have begun to leverage powerful Large Vision-Language Models (LVLMs) for unimodal or multimodal encoding, showing substantial improvement over separated encoder methods. However, we find that directly adapting LVLMs to embedding models suffers from insufficient visual representation and coarse multimodal alignment. To address these issues, we propose a simple yet effective Fine-grained Alignment Matters (FAM) method to achieve fine-grained vision-language embedding learning with LVLMs. First, to close the gap between the pure generation and multimodal embedding using LVLMs, we propose Multi-granularity Aligned Contrastive (MAC) to explicitly learn and align fine-grained modality representations at multiple granularity levels using image-text pairs. Second, to mitigate the insufficiency of visual representation during adapting LVLMs to downstream embedding tasks, we propose a Vision Embedding Inversion Training (VEIN) strategy to encourage the extracted embeddings to preserve fine-grained visual features. Extensive experiments demonstrate the effectiveness of our method, which achieves superior performance on various downstream multimodal datasets.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
LVLM嵌入存在视觉表征不足与跨模态对齐粗糙问题。

### 2. 核心内容
现有CLIP式双塔难以建模模态间复杂交互，而直接改造大视觉语言模型做嵌入又面临视觉表征不足与跨模态对齐粗糙的问题。本文提出FAM，在嵌入学习中引入细粒度视觉与语义对齐。实验在多模态检索等任务上取得提升，说明细粒度对齐是释放LVLM表征能力的关键。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39918](https://ojs.aaai.org/index.php/AAAI/article/view/39918)

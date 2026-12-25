---
title: "ModalSyncSum: Synchronizing Image and Text for Reliable Summary Generation"
title_zh: ModalSyncSum：同步图像与文本的可靠摘要生成
authors: "Xuanqi Chen, Ziying Rong, Xinfeng Liao, Yiqian Wu, Bowei Zhang, Pengfei Fu, Shengyi Jiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40282/44243"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 缓解多模态摘要中的幻觉与图文对齐薄弱问题
tldr: 该工作面向多模态摘要生成中模型易产生幻觉、图文对齐薄弱的问题，提出ModalSyncSum统一框架。方法包括图像感知信息抽取以缓解图文错位、基于问答的描述验证以检测并纠正幻觉，以及命名实体引导的细化以保证事实与实体对齐。实验表明该框架能增强语义一致性和视觉忠实度，减少生成摘要中的不实图像描述。其意义在于为多模态摘要提供可验证、可纠错的可靠生成流程。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态摘要模型常出现幻觉和图文对齐薄弱，影响摘要的语义一致性与视觉忠实度。
method: 提出ModalSyncSum，结合图像感知信息抽取、问答式描述验证和命名实体引导细化来纠正幻觉。
result: 框架通过检测并修正幻觉图像描述，提升摘要的语义一致性与视觉忠实度。
conclusion: 为多模态摘要提供兼顾事实准确与图文对齐的统一生成方案。
---

## Abstract
Multimodal summarization with multimodal output (MSMO) aims to generate coherent textual summaries while selecting the most semantically relevant images to enhance expressiveness. Despite the advancements of large multimodal models like GPT-4o, LLaMA-3, and Grok-3, these models often exhibit hallucination and weak visual-text alignment when applied to MSMO tasks. To address these challenges, we propose ModalSyncSum, a unified framework that enhances semantic consistency and visual faithfulness.    It incorporates image-aware information extraction to mitigate visual-text misalignment, QA-based description verification to detect and correct hallucinated image descriptions, and named entity-guided refinement to ensure factual accuracy and entity alignment across modalities.   Furthermore, we introduce a new evaluation metric M3AS, which jointly considers image content coverage, text-image alignment, and summary consistency, filling the gap in evaluating multimodal summary quality. Experimental results show that our model outperforms prompt-based baselines across multiple datasets, achieving significant gains on ROUGE, BLEU, and BERTScore, with BLEU improving by 21.95%.  In human evaluation, M3AS exhibits stronger correlation with human judgments in consistency, image-summary relevance, and focus, surpassing existing automatic metrics.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
缓解多模态摘要中的幻觉与图文对齐薄弱问题。

### 2. 核心内容
该工作面向多模态摘要生成中模型易产生幻觉、图文对齐薄弱的问题，提出ModalSyncSum统一框架。方法包括图像感知信息抽取以缓解图文错位、基于问答的描述验证以检测并纠正幻觉，以及命名实体引导的细化以保证事实与实体对齐。实验表明该框架能增强语义一致性和视觉忠实度，减少生成摘要中的不实图像描述。其意义在于为多模态摘要提供可验证、可纠错的可靠生成流程。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40282](https://ojs.aaai.org/index.php/AAAI/article/view/40282)

---
title: "ELV-Halluc: Benchmarking Semantic Aggregation Hallucinations in Video Understanding"
title_zh: ELV-Halluc：视频理解中语义聚合幻觉的基准评测
authors: "Lu, Hao, Wang, Jiahao, Zhang, Yaolun, Wang, Ruohui, Zheng, Xuanyu, Tang, Yepeng, Lin, Dahua, Lu, Lewei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 多模态大模型幻觉与视觉编码器偏差及语义聚合错误
tldr: 针对视频多模态大模型幻觉成因解释不足的问题，本文从语义聚合视角重新审视视频幻觉，指出即使帧级语义正确，聚合为事件级理解时仍会产生错误，并称之为语义聚合幻觉。作者构建了首个面向该现象的细粒度评测基准 ELV-Halluc，并在复杂多事件视频任务上系统评测。实验表明该幻觉在富含时间依赖的场景中尤为普遍，且与语义因素相关。该工作为视频幻觉的归因与诊断提供了新的评测工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1750, \"height\": 788}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1890, \"height\": 475}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 1507, \"height\": 827}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 445, \"height\": 282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 445, \"height\": 282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 444, \"height\": 281}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 444, \"height\": 282}]"
motivation: 现有视频幻觉研究多归因于语言先验、帧缺失或视觉编码器偏差，忽视了正确帧级语义在聚合成事件级理解时产生的错误。
method: 提出语义聚合幻觉概念，并构建首个细粒度评测语义聚合错误的基准 ELV-Halluc，用于系统诊断多事件视频理解中的幻觉。
result: 实验显示语义聚合幻觉在具有丰富时间依赖的复杂多事件视频任务中愈发普遍，并与语义因素显著相关。
conclusion: 该工作为视频多模态大模型的幻觉归因与细粒度评测提供了新视角和公开基准。
---

## Abstract
We revisit video hallucination in multimodal large language models (Video-MLLMs) from a semantic aggregation perspective. While prior work attributes hallucinations to language priors, missing frames, or visual encoder biases, these explanations overlook errors arising during the aggregation of correct frame-level semantics into event-level interpretations. We term this phenomenon Semantic Aggregation Hallucination (SAH), which becomes increasingly prevalent in complex, multi-event video understanding tasks with rich temporal dependencies. To systematically study SAH, we introduce ELV-Halluc, the first benchmark designed for fine-grained evaluation of semantic aggregation errors. Our experiments reveal that SAH correlates with both semantic complexity and rapid semantic transitions. We further propose mitigation strategies: improved positional encoding preserves temporal structure, and reinforcement learning such as DPO enhances the model's ability to distinguish semantics within and across events. Using a curated 8K adversarial video-text pair dataset, our approach achieves consistent gains across benchmarks, including a 27.7% reduction in SAH rate on ELV-Halluc and Video-MME. Data and code are available at https://github.com/hlsv02/ELV-Halluc.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多模态大模型幻觉与视觉编码器偏差及语义聚合错误。

### 2. 核心内容
针对视频多模态大模型幻觉成因解释不足的问题，本文从语义聚合视角重新审视视频幻觉，指出即使帧级语义正确，聚合为事件级理解时仍会产生错误，并称之为语义聚合幻觉。作者构建了首个面向该现象的细粒度评测基准 ELV-Halluc，并在复杂多事件视频任务上系统评测。实验表明该幻觉在富含时间依赖的场景中尤为普遍，且与语义因素相关。该工作为视频幻觉的归因与诊断提供了新的评测工具。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.html)

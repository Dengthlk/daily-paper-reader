---
title: "M3DocDep: Multi-modal, Multi-page, Multi-document Dependency Chunking with Large Vision-Language Models"
title_zh: M3DocDep：基于大型视觉语言模型的多模态多页多文档依赖分块
authors: "Shin, Joongmin, Park, Jeongbae, Seo, Jaehyung, Lim, Heuiseok"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Shin_M3DocDep_Multi-modal_Multi-page_Multi-document_Dependency_Chunking_with_Large_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 利用复杂多页文档的视觉与结构布局线索进行分块与 OCR 感知检索
tldr: 针对工业文档场景中现有文本中心分块器忽略视觉与结构线索、导致检索块冗余或歧义的问题，本文提出 M3DocDep，整合 SharedDet 统一文档解析与 OCR 输出、带边界感知 SoftROI 的多模态块嵌入、基于双仿射打分的文档树重建以及结构感知依赖分块。实验显示该方法能生成更一致的文档块并提升检索与问答准确率，说明布局与结构信息的引入对文档理解类 RAG 具有重要价值。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-shin-m3docdep-multi-modal-multi-page-multi-document-dependency-chunking-with-large-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 8, \"index\": 1, \"width\": 645, \"height\": 322}]"
motivation: 现有以文本为中心的文档分块方法忽略真实文档中的视觉与结构线索，造成块冗余与检索歧义。
method: 融合统一文档解析与 OCR 归一化、边界感知 SoftROI 多模态块嵌入、双仿射文档树重建和结构感知依赖分块。
result: 在多页多文档工业场景中生成更一致的块，提升检索与回答准确率。
conclusion: 表明利用视觉布局信息进行结构化分块能显著改善文档 RAG 效果。
---

## Abstract
In large-scale industrial documents with scanned images, complex layouts, and multiple pages, the effectiveness of retrieval-augmented generation (RAG) is highly dependent on chunking quality. However, existing text-centric chunkers overlook the visual and structural cues present in real-world documents, leading to redundant or ambiguous chunks that impair retrieval and answer accuracy. To address this problem, we propose \ours which integrates (i) SharedDet for normalizing document parsing and OCR outputs into a document-level frame, (ii) Multi-modal block embeddings with boundary-aware SoftROI, (iii) global document-tree reconstruction via biaffine scoring, and (iv) structure-aware dependency chunking that preserves boundaries and reduces redundancy. \ours achieves consistent gains across both Document Hierarchical Parsing (DHP) and corpus-level RAG evaluations, improving STEDS by +28.5--39.6%, retrieval nDCG by +1.1--15.3%, and QA ANLS by +4.5--15.3%. These results demonstrate that modeling document-level dependencies with Multi-modal, structure-aware chunking improves RAG performance on long, multi-page industrial documents.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用复杂多页文档的视觉与结构布局线索进行分块与 OCR 感知检索。

### 2. 核心内容
针对工业文档场景中现有文本中心分块器忽略视觉与结构线索、导致检索块冗余或歧义的问题，本文提出 M3DocDep，整合 SharedDet 统一文档解析与 OCR 输出、带边界感知 SoftROI 的多模态块嵌入、基于双仿射打分的文档树重建以及结构感知依赖分块。实验显示该方法能生成更一致的文档块并提升检索与问答准确率，说明布局与结构信息的引入对文档理解类 RAG 具有重要价值。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Shin_M3DocDep_Multi-modal_Multi-page_Multi-document_Dependency_Chunking_with_Large_Vision-Language_Models_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Shin_M3DocDep_Multi-modal_Multi-page_Multi-document_Dependency_Chunking_with_Large_Vision-Language_Models_CVPR_2026_paper.html)

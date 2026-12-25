---
title: "Imagine with Layout and Sketch: Enhancing Vision-Language Retrieval with Dual-Stream Multi-Modal Query Refinement"
title_zh: 以布局与草图想象：双流多模态查询细化增强视觉语言检索
authors: "GuangHao Meng, Jinpeng Wang, Qian-Wei Wang, XuDong Ren, Dan Zhao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37742/41704"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 面向多实体查询理解的布局空间排布编码
tldr: 传统视觉语言检索依赖数据驱动的浅层语义对齐，难以理解多实体布局与细粒度实体特征，导致复杂查询检索效果不佳。作者提出布局感知与草图增强框架 LASE，用布局知识编码实体的空间排布，用草图知识细化实体感知，从而优化查询表示。实验表明该方法在多实体布局与困难实体查询上取得更好的检索性能，说明结构化布局信息有助于多模态理解。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 传统视觉语言检索依赖浅层语义对齐，难以理解多实体布局与细粒度实体特征。
method: 提出布局感知与草图增强框架，用布局知识编码实体排布、用草图知识细化实体感知以优化查询表示。
result: 在多实体布局与困难实体查询场景下检索性能得到提升。
conclusion: 表明结构化布局与草图信息可增强多模态查询的结构化理解能力。
---

## Abstract
Vision-Language Retrieval (VLR) aims to retrieve relevant visual or textual information from multimodal data using language or image queries. However, traditional VLR methods often rely on data-driven shallow semantic alignment and fail to understand the deeper structural and fine-grained entity features of queries, resulting in poor performance on multi-entity layouts and challenging entities. In this paper, we propose the Layout-Aware and Sketch-Enhanced (LASE) VLR framework, which refines query representations by incorporating multimodal layout and sketch knowledge. Specifically, layout knowledge encodes the spatial arrangement of entities, while sketch knowledge refines entity perception by capturing essential structural details. To extract these knowledge representations, we leverage Large Language Models' (LLMs) powerful semantic understanding for layout generation, and Diffusion Models' (DMs) fine-grained cross-modal generative capabilities for sketch generation. However, integrating  knowledge into queries may introduce biases and query-specific preferences due to varying visual content and knowledge demands. To address this, we propose the Gated Dual-Stream Knowledge Module (GDKM), which consists of a multi-instance fusion network with a sample-aware gating network. The fusion network aggregates diverse knowledge using multi-head attention to reduce bias, while the gating network adjusts knowledge weights based on query characteristics. Extensive experiments demonstrate that the LASE significantly enhances VLR performance across multiple benchmarks, with superior generalization and transferability.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多实体查询理解的布局空间排布编码。

### 2. 核心内容
传统视觉语言检索依赖数据驱动的浅层语义对齐，难以理解多实体布局与细粒度实体特征，导致复杂查询检索效果不佳。作者提出布局感知与草图增强框架 LASE，用布局知识编码实体的空间排布，用草图知识细化实体感知，从而优化查询表示。实验表明该方法在多实体布局与困难实体查询上取得更好的检索性能，说明结构化布局信息有助于多模态理解。

### 3. 对应检索需求
fine-grained layout and element understanding of GUI and webpage screenshots。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/37742](https://ojs.aaai.org/index.php/AAAI/article/view/37742)

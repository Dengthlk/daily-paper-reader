---
title: "ROSE: Rotate Your Large Language Model to See"
title_zh: ROSE：旋转你的大语言模型使其看见
authors: "Yue, Tongtian, Gao, Xuange, Guo, Longteng, Zhao, Zijia, Liu, Zikang, Jiang, Jie, Huang, Hua, Liu, Jing"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Yue_ROSE_Rotate_Your_Large_Language_Model_to_See_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 以参数空间注入视觉信息实现跨模态融合
tldr: 现有大多数多模态大模型将视觉信息注入大语言模型的输入空间，导致上下文长度与计算开销剧增，并可能破坏预训练的语言先验。本文提出基于旋转的视觉注入范式ROSE，将视觉语义编码为旋转矩阵直接作用于预训练参数，从而在参数空间完成跨模态融合。该方法避免了长输入序列及其二次复杂度。实验表明该范式能在保持语言能力的同时实现视觉理解，为跨模态信息注入提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 将视觉信息注入输入空间会拉长上下文、增加开销并破坏预训练语言先验。
method: 提出旋转式视觉注入范式，将视觉语义编码为旋转矩阵直接作用于模型参数。
result: 该参数空间注入方式避免了长序列开销，并在保持语言能力的同时实现视觉理解。
conclusion: 工作为多模态模型的跨模态信息注入与融合提供了参数空间的新路径。
---

## Abstract
Recent advances in multimodal large language models (MLLMs) have shown impressive progress in integrating visual and linguistic understanding. However, most existing MLLMs inject visual information into the input space of large language models (LLMs), which substantially increases context length and computational overhead, while often disrupting pretrained linguistic priors by forcing the LLM to optimize on vision-dominant multimodal sequences. In this work, we propose a rotation-based vision injection paradigm that aligns visual information with the parameter space of LLMs. Visual semantics are encoded as rotation matrices and applied directly to the pretrained parameters. This parameter-space injection eliminates the need for long input sequences, thus avoiding the quadratic computational overhead inherent in input-space injection. Besides, it preserves the linguistic competence of the LLM by maintaining the intrinsic geometric structure of the pretrained parameters. Building upon this paradigm, we develop ROSE, a 7B MLLM that achieves fine-grained vision-language alignment with remarkable computational efficiency. Extensive experiments across 12 multimodal benchmarks show that ROSE delivers superior or competitive performance compared with leading models.At comparable accuracy, ROSE reduces FLOPs by 80.7% and inference latency by 56.4% relative to Qwen2.5-VL-7B, demonstrating the effectiveness and scalability. The code and model weights will be publicly released.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以参数空间注入视觉信息实现跨模态融合。

### 2. 核心内容
现有大多数多模态大模型将视觉信息注入大语言模型的输入空间，导致上下文长度与计算开销剧增，并可能破坏预训练的语言先验。本文提出基于旋转的视觉注入范式ROSE，将视觉语义编码为旋转矩阵直接作用于预训练参数，从而在参数空间完成跨模态融合。该方法避免了长输入序列及其二次复杂度。实验表明该范式能在保持语言能力的同时实现视觉理解，为跨模态信息注入提供了新思路。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Yue_ROSE_Rotate_Your_Large_Language_Model_to_See_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Yue_ROSE_Rotate_Your_Large_Language_Model_to_See_CVPR_2026_paper.html)

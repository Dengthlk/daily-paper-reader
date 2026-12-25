---
title: Synthesizing Visual Concepts as Vision-Language Programs
title_zh: 将视觉概念合成为视觉语言程序
authors: "Wüst, Antonia, Stammer, Wolfgang, Shindo, Hikaru, Helff, Lukas, Dhami, Devendra Singh, Kersting, Kristian"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wust_Synthesizing_Visual_Concepts_as_Vision-Language_Programs_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: VLM系统化视觉推理失败，用神经符号程序合成可解释视觉概念
tldr: 视觉语言模型虽在多模态任务上表现良好，却在归纳推理等系统性视觉推理上频繁失败，而现有神经符号方法依赖僵硬的领域专用感知模块。本文提出视觉语言程序VLP，让模型输出结构化视觉描述并编译为神经符号程序，程序直接在图像上执行并满足任务约束，同时提供可解释性。实验表明该框架兼顾VLM的感知灵活性与符号推理的系统性，为可解释视觉推理提供新路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉语言模型在系统性视觉推理尤其是归纳推理上表现不佳，现有神经符号方法又依赖僵化的领域专用感知模块。
method: 提出视觉语言程序VLP，由模型生成结构化视觉描述并编译为可执行神经符号程序，而非把推理嵌入模型内部。
result: 生成的程序可直接在图像上执行、保持任务约束一致，并提供人类可读的中间推理过程。
conclusion: 该工作把VLM的感知灵活性与符号程序合成的系统性结合，提升了可解释的视觉推理能力。
---

## Abstract
Vision-Language models (VLMs) achieve strong performance on multimodal tasks but often fail at systematic visual reasoning, especially in inductive reasoning problems. Neuro-symbolic methods promise to address this by inducing interpretable logical programs from images, though they usually rely on rigid, domain-specific perception modules for this. We propose Vision-Language Programs (VLP), which combine the perceptual flexibility of VLMs with the systematic reasoning of symbolic program synthesis. Rather than embedding reasoning inside the VLM, VLP leverages the model to produce structured visual descriptions that are compiled into neuro-symbolic programs. The resulting programs execute directly on images, remain consistent with task constraints, and provide human-interpretable explanations that enable easy shortcut mitigation. Our experiments across synthetic and real-world datasets demonstrate that VLPs outperform both direct and structured prompting of VLMs, particularly on tasks that require complex logical reasoning.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
VLM系统化视觉推理失败，用神经符号程序合成可解释视觉概念。

### 2. 核心内容
视觉语言模型虽在多模态任务上表现良好，却在归纳推理等系统性视觉推理上频繁失败，而现有神经符号方法依赖僵硬的领域专用感知模块。本文提出视觉语言程序VLP，让模型输出结构化视觉描述并编译为神经符号程序，程序直接在图像上执行并满足任务约束，同时提供可解释性。实验表明该框架兼顾VLM的感知灵活性与符号推理的系统性，为可解释视觉推理提供新路径。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Wust_Synthesizing_Visual_Concepts_as_Vision-Language_Programs_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Wust_Synthesizing_Visual_Concepts_as_Vision-Language_Programs_CVPR_2026_paper.html)

---
title: Leveraging Image as Compressed Visual Prompt and Hierarchical Visual Knowledge for Effective Image Utilization in MLLMs
title_zh: 利用图像作为压缩视觉提示与层级视觉知识以提升多模态大模型中的图像利用
authors: "Shezheng Song, Kangcheng Ding, Shan Zhao, Shasha Li, Xiaopeng Li, Chengyu Wang, Qian Wan, Bin Ji, Jie Yu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39751/43712"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 将图像压缩为视觉提示与层级视觉知识，减少冗余视觉Token
tldr: 该文针对多模态大模型中整图特征作为视觉提示导致Token过多、干扰文本表达，而纯视觉知识检索又难以激活图像相关知识的问题，提出图像压缩视觉提示与层级视觉知识相结合的方案。方法强调视觉感知的层级性，在压缩视觉信息的同时保留由粗到细的细节。实验表明该方案能在控制视觉Token数量的同时更有效地利用图像信息，为视觉Token压缩与知识融合提供了新的设计思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 整图视觉提示带来过多冗余Token，而纯视觉知识检索又难以激活图像相关信息。
method: 提出压缩视觉提示与层级视觉知识相结合的图像利用框架，体现由粗到细的感知过程。
result: 在减少视觉Token冗余的同时更有效激活图像知识并提升推理表现。
conclusion: 为MLLM中视觉Token压缩与层级视觉知识融合提供了可行路径。
---

## Abstract
Multimodal Large Language Models (MLLMs) integrate text and images for complex reasoning tasks, but efficiently utilizing image remains a challenge due to redundancy and noise. 
Traditional methods take the entire image features as visual prompt into the MLLMs, leading to excessive visual tokens that disrupt textual information expression. Thus, recent studies treat image features as visual knowledge, storing them in the feed-forward network for retrieval when needed. These methods, completely removing images from the input, may hinder the activation of image-related knowledge.
Besides, current visual knowledge focuses on fine-grained details but overlooks the hierarchical process of visual perception. As described in feature integration theory, global structure is first processed before details are integrated.
Ignoring this process may lead to a fragmented visual understanding, making it difficult to capture high-level semantic relationships.
To overcome these issues, we propose a novel image utilization mechanism in MLLMs. We leverage a compression-based attention mechanism to generate the compressed visual prompt, which not only mitigates the interference of excessively long visual prompts but also preserves crucial visual information necessary for activating knowledge in the MLLM.
Furthermore, we extract hierarchical visual features as visual knowledge using wavelet transforms, allowing the model to capture both global structures and fine-grained details. 
Experiments show that our method achieves state-of-the-art performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
将图像压缩为视觉提示与层级视觉知识，减少冗余视觉Token。

### 2. 核心内容
该文针对多模态大模型中整图特征作为视觉提示导致Token过多、干扰文本表达，而纯视觉知识检索又难以激活图像相关知识的问题，提出图像压缩视觉提示与层级视觉知识相结合的方案。方法强调视觉感知的层级性，在压缩视觉信息的同时保留由粗到细的细节。实验表明该方案能在控制视觉Token数量的同时更有效地利用图像信息，为视觉Token压缩与知识融合提供了新的设计思路。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/39751](https://ojs.aaai.org/index.php/AAAI/article/view/39751)

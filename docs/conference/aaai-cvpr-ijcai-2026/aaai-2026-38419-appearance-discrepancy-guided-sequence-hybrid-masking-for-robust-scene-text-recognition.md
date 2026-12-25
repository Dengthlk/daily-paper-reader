---
title: Appearance Discrepancy-guided Sequence Hybrid Masking for Robust Scene Text Recognition
title_zh: 面向鲁棒场景文本识别的外观差异引导序列混合掩码
authors: "Shihao Zou, Wei Wei, Leyang Xu, Kaihe Xu, Wenfeng Xie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38419/42381"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 面向场景文本识别的块级外观差异掩码
tldr: 掩码图像建模是通用视觉表示学习的有力范式，但基于随机掩码的标准做法在场景文本识别这类领域任务上表现不佳，因为文本图像存在信息稀疏以及遮挡、畸变导致的外观差异。作者提出外观差异引导的序列混合掩码预训练框架DSHM，并设计外观差异度量量化每个图像块偏离各向同性的程度，据此构造混合掩码策略。该框架为场景文本识别学到更鲁棒的表示。工作说明块级差异建模可提升自监督预训练对文本识别的适配性。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 随机掩码的掩码图像建模在场景文本识别上表现不佳，源于信息稀疏与遮挡、畸变造成的外观差异。
method: 提出外观差异度量量化每个图像块偏离各向同性的程度，并设计序列混合掩码的预训练框架DSHM。
result: 该预训练框架为场景文本识别学习到更鲁棒的表示，优于标准随机掩码的MIM方法。
conclusion: 表明针对文本图像的块级差异建模能提升自监督预训练对场景文本识别的适配性。
---

## Abstract
Masked Image Modeling (MIM) has been widely recognized as a powerful self-supervised paradigm for learning general-purpose visual representations. However, standard MIM based on random masking tends to underperform in domain-specific tasks like Scene Text Recognition (STR), due to challenges such as information sparsity and appearance discrepancies caused by partial occlusion or distortion. To address this issue, we propose a novel pre-training framework called Appearance Discrepancy-guided Sequence Hybrid Masking (DSHM), specifically designed to learn robust representations for STR. To this end, we introduce an Appearance Discrepancy Metric that quantifies the discrepancy level of each image patch by measuring its deviation from anisotropic local discrepancy and intra-instance global style discrepancy. The resulting discrepancy scores are utilized in two key components: (1) A Sequence Hybrid Masking strategy, which prioritizes masking high-discrepancy patches in coherent block forms, thereby elevating the pretext task from simple pixel-level completion to more complex structural reasoning; (2) Discrepancy-Conditioned Tokens (DC-Tokens), which encode prior knowledge about patch difficulty into the decoder, enabling an adaptive reconstruction process and improving the model robustness under scenarios with partial occlusion or text distortion. We achieve competitive performance on multiple benchmark datasets, including common benchmarks, Union14M benchmarks, and Chinese benchmarks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向场景文本识别的块级外观差异掩码。

### 2. 核心内容
掩码图像建模是通用视觉表示学习的有力范式，但基于随机掩码的标准做法在场景文本识别这类领域任务上表现不佳，因为文本图像存在信息稀疏以及遮挡、畸变导致的外观差异。作者提出外观差异引导的序列混合掩码预训练框架DSHM，并设计外观差异度量量化每个图像块偏离各向同性的程度，据此构造混合掩码策略。该框架为场景文本识别学到更鲁棒的表示。工作说明块级差异建模可提升自监督预训练对文本识别的适配性。

### 3. 对应检索需求
impact of image resolution and visual tokenization on scene text recognition。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/38419](https://ojs.aaai.org/index.php/AAAI/article/view/38419)

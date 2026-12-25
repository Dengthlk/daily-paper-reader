---
title: "SAVER: Mitigating Hallucinations in Large Vision-Language Models via Style-Aware Visual Early Revision"
title_zh: SAVER：通过风格感知视觉早期修正缓解大型视觉语言模型幻觉
authors: "Zhaoxu Li, Chenqi Kong, Yi Yu, Qiangqiang Wu, Xinghao Jiang, Ngai-Man Cheung, Bihan Wen, Alex Kot, Xudong Jiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40873/44834"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 摄影图像到风格化图像的分布偏移导致视觉语言模型幻觉
tldr: 该文针对大型视觉语言模型幻觉缓解方法主要面向摄影图像、忽视风格化图像分布偏移风险的问题，构建摄影图像与对应风格化图像及标注的数据集。作者在判别与生成任务上比较模型表现，并提出风格感知视觉早期修正方法，在视觉编码早期调整风格相关表征以降低幻觉。实验表明该方法能缓解风格化场景中的幻觉，提升模型在游戏、艺术和医学等场景的可靠性。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有幻觉缓解方法主要针对摄影图像，忽视风格化图像带来的分布偏移和视觉风险。
method: 构建摄影与风格化配对数据，并提出风格感知视觉早期修正以调整风格相关视觉表征。
result: 在判别和生成任务上比较并验证该方法可降低风格化图像中的幻觉。
conclusion: 表明考虑风格分布偏移对提升视觉语言模型真实场景可靠性十分重要。
---

## Abstract
Large Vision-Language Models (LVLMs) recently achieve significant breakthroughs in understanding complex visual-textual contexts. However, hallucination issues still limit their real-world applicability. Although previous mitigation methods effectively reduce hallucinations in photographic images, they largely overlook the potential risks posed by stylized images, which play crucial roles in critical scenarios such as game scene understanding, art education, and medical analysis. In this work, we first construct a dataset comprising photographic images and their corresponding stylized versions with carefully annotated caption labels. We then conduct head-to-head comparisons on both discriminative and generative tasks by benchmarking 13 advanced LVLMs on the collected datasets. Our findings reveal that stylized images tend to induce significantly more hallucinations than their photographic counterparts. To address this issue, we propose Style-Aware Visual Early Revision (SAVER), a novel mechanism that dynamically adjusts LVLMs' final outputs based on the token-level visual attention patterns, leveraging early-layer feedback to mitigate hallucinations caused by stylized images. Extensive experiments demonstrate that SAVER achieves state-of-the-art performance in hallucination mitigation across various models, datasets, and tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
摄影图像到风格化图像的分布偏移导致视觉语言模型幻觉。

### 2. 核心内容
该文针对大型视觉语言模型幻觉缓解方法主要面向摄影图像、忽视风格化图像分布偏移风险的问题，构建摄影图像与对应风格化图像及标注的数据集。作者在判别与生成任务上比较模型表现，并提出风格感知视觉早期修正方法，在视觉编码早期调整风格相关表征以降低幻觉。实验表明该方法能缓解风格化场景中的幻觉，提升模型在游戏、艺术和医学等场景的可靠性。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40873](https://ojs.aaai.org/index.php/AAAI/article/view/40873)

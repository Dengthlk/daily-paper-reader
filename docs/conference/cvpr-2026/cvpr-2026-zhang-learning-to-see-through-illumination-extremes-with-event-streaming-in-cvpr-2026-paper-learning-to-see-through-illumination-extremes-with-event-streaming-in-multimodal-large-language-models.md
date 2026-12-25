---
title: Learning to See through Illumination Extremes with Event Streaming in Multimodal Large Language Models
title_zh: 在极端光照下借助事件流让多模态大模型看得见
authors: "Zhang, Baoheng, Liu, Jiahui, Zhao, Gui, Zhang, Weizhou, Ma, Yixuan, Jiang, Jun, Chen, Yingxian, Fok, Wilton W.T., Qi, Xiaojuan, So, Hayden Kwok-Hay"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Learning_to_See_through_Illumination_Extremes_with_Event_Streaming_in_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 在多模态大模型中动态融合事件流与RGB帧
tldr: 多模态大语言模型在标准条件下视觉语言推理能力强，但在极端光照下RGB输入会不可逆地丢失结构与语义而失效。作者提出Event-MLLM，通过DINOv2分支学习表示曝光退化的光照指示信号，自适应调制事件流与RGB特征的跨模态融合，并引入光照校正损失使融合特征在潜空间对齐正常光照语义。在自建的极端光照数据集上，该模型实现了全光照条件下的视觉推理并明显优于仅使用RGB的基线，说明跨模态融合可补偿退化输入。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 2614, \"height\": 796}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-learning-to-see-through-illumination-extremes-with-event-streaming-in-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 2614, \"height\": 796}]"
motivation: 多模态大模型在极端光照下因RGB输入丢失结构与语义而失效，需要额外视觉信息源进行补偿。
method: 提出Event-MLLM，用DINOv2分支学习光照指示信号自适应调制事件流与RGB融合，并加入光照校正损失对齐正常光照语义。
result: 在自建极端光照数据集上实现了全光照视觉推理，性能显著优于仅使用RGB的多模态模型。
conclusion: 表明事件流与RGB的跨模态融合能有效弥补退化输入下的感知信息缺失。
---

## Abstract
Multimodal Large Language Models (MLLMs) perform strong vision-language reasoning under standard conditions but fail in extreme illumination, where RGB inputs lose irrevocable structure and semantics. We propose Event-MLLM, an event-enhanced model that performs all-light visual reasoning by dynamically fusing event streams with RGB frames. Two key components drive our approach: an Illumination Indicator -- a learnable signal derived from a DINOv2 branch that represents exposure degradation and adaptively modulates event-RGB fusion -- and an Illumination Correction Loss that aligns fused features with non-degraded (normal-light) semantics in the latent space, compensating for information lost in extreme lighting. We curate the first multi-illumination event-instruction corpus for MLLMs, with 2,241 event-RGB samples (around 6 QA pairs each) across diverse scenes and 17 brightness rates (0.05x - 20x), plus an instruct-following benchmark for reasoning, counting, and fine-grained recognition under extreme lighting. Experiments show that Event-MLLM markedly outperforms general-purpose, illumination-adaptive, and event-only baselines, setting a new state of the art in robust multimodal perception and reasoning under challenging illumination.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
在多模态大模型中动态融合事件流与RGB帧。

### 2. 核心内容
多模态大语言模型在标准条件下视觉语言推理能力强，但在极端光照下RGB输入会不可逆地丢失结构与语义而失效。作者提出Event-MLLM，通过DINOv2分支学习表示曝光退化的光照指示信号，自适应调制事件流与RGB特征的跨模态融合，并引入光照校正损失使融合特征在潜空间对齐正常光照语义。在自建的极端光照数据集上，该模型实现了全光照条件下的视觉推理并明显优于仅使用RGB的基线，说明跨模态融合可补偿退化输入。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Learning_to_See_through_Illumination_Extremes_with_Event_Streaming_in_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Learning_to_See_through_Illumination_Extremes_with_Event_Streaming_in_CVPR_2026_paper.html)

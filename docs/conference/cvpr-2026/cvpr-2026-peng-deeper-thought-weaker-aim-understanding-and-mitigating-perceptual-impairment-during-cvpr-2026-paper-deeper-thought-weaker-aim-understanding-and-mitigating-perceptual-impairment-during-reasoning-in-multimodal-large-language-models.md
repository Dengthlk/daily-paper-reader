---
title: "Deeper Thought, Weaker Aim: Understanding and Mitigating Perceptual Impairment during Reasoning in Multimodal Large Language Models"
title_zh: 思考越深、瞄准越偏：理解并缓解多模态大模型推理过程中的感知受损
authors: "Peng, Ruiying, Wu, Xueyu, Lei, Jing, Hou, Lu, Ma, Yuanzheng, Li, Xiao-Hui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Peng_Deeper_Thought_Weaker_Aim_Understanding_and_Mitigating_Perceptual_Impairment_during_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 注意力分散导致多模态大模型在细粒度视觉问答推理中感知退化
tldr: 多模态大模型在长链条推理模式下常出现感知退化，在视觉问答任务中容易偏离图像关键区域。本文通过分析注意力图发现，推理提示会使模型对关键区域的注意力显著下降，并把这种视觉注意力分散与漂移认定为性能受损的根因。基于此作者提出了缓解该现象的干预策略，使注意力重新聚焦于问题相关区域。实验显示该策略可在推理模式下提升问答准确率，为理解并修复多模态感知失效提供了机制层面的解释。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1012, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 2681, \"height\": 1843}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 3803, \"height\": 1297}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 3739, \"height\": 1656}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 5047, \"height\": 2623}]"
motivation: 多模态大模型在长推理模式下视觉注意力分散、偏离关键区域，导致细粒度视觉问答性能下降。
method: 通过分析注意力图定位注意力分散现象，并提出使注意力重新聚焦问题相关区域的缓解策略。
result: 实验证明视觉注意力与空间分散度密切相关，所提策略可提升推理模式下的问答准确率。
conclusion: 揭示了推理引发感知退化的机制，并给出可落地的注意力干预修复方案。
---

## Abstract
Multimodal large language models (MLLMs) often suffer from perceptual impairments under extended reasoning modes, particularly in visual question answering (VQA) tasks. We identify attention dispersion as the underlying cause: during multi-step reasoning, model's visual attention becomes scattered and drifts away from question-relevant regions, effectively "losing focus" on the visual input. To better understand this phenomenon, we analyze the attention maps of MLLMs and observe that reasoning prompts significantly reduce attention to regions critical for answering the question. We further find a strong correlation between model's overall attention on image tokens and the spatial dispersiveness of model's attention within the image. Leveraging this insight, we propose a training-free Visual Region-Guided Attention (VRGA) framework that selects visual heads based on an entropy-focus criterion and reweights their attention, effectively guiding the model to focus on question-relevant regions during reasoning. Extensive experiments on vision-language benchmarks demonstrate that our method effectively alleviates perceptual degradation, leading to improvements in visual grounding and reasoning accuracy, while offering interpretable insights into how MLLMs process visual information.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
注意力分散导致多模态大模型在细粒度视觉问答推理中感知退化。

### 2. 核心内容
多模态大模型在长链条推理模式下常出现感知退化，在视觉问答任务中容易偏离图像关键区域。本文通过分析注意力图发现，推理提示会使模型对关键区域的注意力显著下降，并把这种视觉注意力分散与漂移认定为性能受损的根因。基于此作者提出了缓解该现象的干预策略，使注意力重新聚焦于问题相关区域。实验显示该策略可在推理模式下提升问答准确率，为理解并修复多模态感知失效提供了机制层面的解释。

### 3. 对应检索需求
How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Peng_Deeper_Thought_Weaker_Aim_Understanding_and_Mitigating_Perceptual_Impairment_during_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Peng_Deeper_Thought_Weaker_Aim_Understanding_and_Mitigating_Perceptual_Impairment_during_CVPR_2026_paper.html)

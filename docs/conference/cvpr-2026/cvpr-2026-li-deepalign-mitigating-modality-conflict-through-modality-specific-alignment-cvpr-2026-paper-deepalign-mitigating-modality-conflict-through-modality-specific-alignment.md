---
title: "DeepAlign: Mitigating Modality Conflict through Modality-Specific Alignment"
title_zh: DeepAlign：通过模态特异的对齐缓解模态冲突
authors: "Li, Shuo, Miao, Bingchen, Bu, Wendong, Li, Juncheng, Zhang, Hanwang, Wu, Fei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_DeepAlign_Mitigating_Modality_Conflict_through_Modality-Specific_Alignment_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 针对多模态大模型内部模态冲突与跨模态对齐的表征干预
tldr: 该文指出多模态大模型中的模态失配源于模态特有表征未对齐以及模态细节被耗损，是制约跨模态理解的关键障碍。作者提出DeepAlign框架，通过表征干预与结构诱导的知识蒸馏来保护模态特有信息、缓解模态冲突。实验表明该方法显著减轻了模态冲突并提升多模态理解性能。其贡献在于从表征层面揭示并修复了视觉与文本信息的融合路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 682, \"height\": 682}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 1423, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 435, \"height\": 434}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 1441, \"height\": 989}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 1441, \"height\": 988}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 1458, \"height\": 1011}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 1160, \"height\": 1010}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 1441, \"height\": 989}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-deepalign-mitigating-modality-conflict-through-modality-specific-alignment-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 1441, \"height\": 988}]"
motivation: 多模态大模型存在模态表征失配与模态细节耗损，导致视觉与文本信息难以有效融合。
method: 提出DeepAlign，采用表征干预与结构诱导知识蒸馏来保护模态特有信息。
result: 实验显示该方法显著缓解模态冲突并提升多模态理解任务表现。
conclusion: 从模态特异的表征层面对齐可有效改善跨模态信息融合质量。
---

## Abstract
Multimodal Large Language Models (MLLMs) have demonstrated promising advancements in augmenting the capabilities of LLMs to comprehend visual input. However, modality misalignment between vision and text remains a key challenge in MLLM, which can be attributed to two aspects: misalignment of modality-specific representations and depletion of modality-specific details. To address the issue of modality misalignment, we propose DeepAlign, a novel multimodal alignment framework to mitigate modality conflict, which employs representation intervention and structure-induced knowledge distillation to prevent the misalignment and depletion of modality-specific information. Extensive experiments demonstrate that DeepAlign significantly mitigates modality conflicts, leading to substantial performance improvements compared to backbone models across multiple vision-language tasks. It also stimulates some emergent abilities in MLLMs, such as multimodal in-context learning on interleaved text-image sequences.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
针对多模态大模型内部模态冲突与跨模态对齐的表征干预。

### 2. 核心内容
该文指出多模态大模型中的模态失配源于模态特有表征未对齐以及模态细节被耗损，是制约跨模态理解的关键障碍。作者提出DeepAlign框架，通过表征干预与结构诱导的知识蒸馏来保护模态特有信息、缓解模态冲突。实验表明该方法显著减轻了模态冲突并提升多模态理解性能。其贡献在于从表征层面揭示并修复了视觉与文本信息的融合路径。

### 3. 对应检索需求
cross-modal information routing and fusion inside vision-language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_DeepAlign_Mitigating_Modality_Conflict_through_Modality-Specific_Alignment_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_DeepAlign_Mitigating_Modality_Conflict_through_Modality-Specific_Alignment_CVPR_2026_paper.html)

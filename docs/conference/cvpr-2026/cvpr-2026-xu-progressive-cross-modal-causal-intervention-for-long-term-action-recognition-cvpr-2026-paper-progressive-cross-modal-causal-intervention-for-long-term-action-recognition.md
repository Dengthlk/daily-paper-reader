---
title: Progressive Cross-Modal Causal Intervention for Long-Term Action Recognition
title_zh: 面向长时动作识别的渐进式跨模态因果干预
authors: "Xu, Shaowu, Jia, Xibin, Fan, Chao, Gao, Junyu, Chang, Jing, Sun, Qianmei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_Progressive_Cross-Modal_Causal_Intervention_for_Long-Term_Action_Recognition_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 对跨模态交互进行因果干预以消除共现幻觉
tldr: 长时动作识别中原子动作间复杂相关与视觉混杂因素长期存在，基于视觉语言模型标签文本监督的方法依赖统计关联而非因果机制，容易与共现视觉特征产生伪对齐并误读动作共依赖。作者提出渐进式跨模态因果干预PCMCI，通过因果干预消除共现幻觉并校正动作间依赖关系。实验在长时动作识别基准上验证了该方法能缓解伪对齐与幻觉、获得更稳健的识别结果，说明因果干预可提升跨模态交互的可靠性。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-progressive-cross-modal-causal-intervention-for-long-term-action-recognition-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 456, \"height\": 446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-progressive-cross-modal-causal-intervention-for-long-term-action-recognition-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 453, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-progressive-cross-modal-causal-intervention-for-long-term-action-recognition-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 608, \"height\": 361}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-progressive-cross-modal-causal-intervention-for-long-term-action-recognition-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 378, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xu-progressive-cross-modal-causal-intervention-for-long-term-action-recognition-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 1024, \"height\": 508}]"
motivation: 长时动作识别中原子动作相关性与视觉混杂因素导致伪相关，基于统计关联的视觉语言监督易产生共现幻觉。
method: 提出渐进式跨模态因果干预PCMCI，通过因果干预消除共现幻觉并校正动作之间的错误依赖关系。
result: 在长时动作识别基准上缓解了伪对齐与共现幻觉，取得更稳健的动作识别性能。
conclusion: 说明因果干预能够提升视觉语言跨模态交互的可靠性与抗混杂能力。
---

## Abstract
Intricate correlations among atomic actions and inherent visual confounders in long-term action recognition (LTAR) contribute to the persistent challenges in this domain. While methods based on vision-language models that employ label text for supervision offer potential for handling visual confounders, their reliance on statistical correlations rather than causal mechanisms introduces two vulnerabilities: (1) spurious alignments with non-causal co-occurring visual features during cross-modal interaction, and (2) misinterpretation of codependencies among actions. To address these limitations, this paper introduces Progressive Cross-Modal Causal Intervention (PCMCI). PCMCI first mitigates co-occurrence hallucination via causal intervention grounded in optimal transport theory. Subsequently, an action relation-aware mechanism counters the backdoor path induced by codependency illusion, enabling the derivation of deconfounded text embeddings. Finally, these deconfounded embeddings serve as mediator to implement front-door adjustment to remove visual confounders. This progressive causal intervention framework facilitates learning robust representations for LTAR. Experiments on three long-term action benchmarks demonstrate the effectiveness of the proposed model.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
对跨模态交互进行因果干预以消除共现幻觉。

### 2. 核心内容
长时动作识别中原子动作间复杂相关与视觉混杂因素长期存在，基于视觉语言模型标签文本监督的方法依赖统计关联而非因果机制，容易与共现视觉特征产生伪对齐并误读动作共依赖。作者提出渐进式跨模态因果干预PCMCI，通过因果干预消除共现幻觉并校正动作间依赖关系。实验在长时动作识别基准上验证了该方法能缓解伪对齐与幻觉、获得更稳健的识别结果，说明因果干预可提升跨模态交互的可靠性。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Xu_Progressive_Cross-Modal_Causal_Intervention_for_Long-Term_Action_Recognition_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_Progressive_Cross-Modal_Causal_Intervention_for_Long-Term_Action_Recognition_CVPR_2026_paper.html)

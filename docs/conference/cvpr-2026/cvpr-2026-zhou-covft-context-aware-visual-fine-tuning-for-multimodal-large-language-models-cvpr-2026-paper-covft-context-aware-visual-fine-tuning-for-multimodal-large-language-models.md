---
title: "CoVFT: Context-aware Visual Fine-tuning for Multimodal Large Language Models"
title_zh: CoVFT：面向多模态大模型的上下文感知视觉微调
authors: "Zhou, Nan, Wang, Huiqun, Zheng, Yaoyan, Huang, Di"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhou_CoVFT_Context-aware_Visual_Fine-tuning_for_Multimodal_Large_Language_Models_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 上下文无关的视觉编码器导致偏好冲突与更新分歧
tldr: 多模态大模型应微调还是冻结视觉编码器这一问题长期未有定论，既有方法设计不一致导致结论难以统一。作者构建配置对齐的基准进行系统比较，发现现有视觉微调方法并不能稳定优于冻结基线，并将这种不稳定性归因于视觉偏好冲突：视觉编码器本身上下文无关，在不同多模态语境下产生相互冲突的参数更新。为此提出上下文感知的视觉微调方法CoVFT。实验显示其能在多种多模态任务上取得更稳定一致的提升，为视觉编码器训练策略提供了统一视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1697, \"height\": 1179}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 677, \"height\": 492}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 1370, \"height\": 1100}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 1107, \"height\": 693}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 743, \"height\": 465}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 696, \"height\": 593}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1202, \"height\": 679}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 699, \"height\": 593}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 723, \"height\": 473}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1437, \"height\": 286}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 1133, \"height\": 1129}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 7, \"index\": 12, \"width\": 1204, \"height\": 1152}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 741, \"height\": 487}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 504, \"height\": 331}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 504, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhou-covft-context-aware-visual-fine-tuning-for-multimodal-large-language-models-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 504, \"height\": 331}]"
motivation: 视觉编码器应微调还是冻结缺乏统一结论，现有方法在多样语境下表现不稳定。
method: 通过配置对齐基准分析视觉偏好冲突，并提出上下文感知的视觉微调方法CoVFT。
result: 现有视觉微调难以稳定超越冻结基线，CoVFT在多模态任务上取得更一致提升。
conclusion: 视觉编码器的上下文无关性是训练不稳定根源，需上下文感知的微调策略。
---

## Abstract
Multimodal large language models (MLLMs) achieve remarkable progress in cross-modal perception and reasoning, yet a fundamental question remains unresolved: should the vision encoder be fine-tuned or frozen? Despite the success of models such as LLaVA and Qwen-VL, inconsistent design choices and heterogeneous training setups hinder a unified understanding of visual fine-tuning (VFT) in MLLMs. Through a configuration-aligned benchmark, we find that existing VFT methods fail to consistently outperform the frozen baseline across multimodal tasks. Our analysis suggests that this instability arises from visual preference conflicts, where the context-agnostic nature of vision encoders induces divergent parameter updates under diverse multimodal context. To address this issue, we propose the Context-aware Visual Fine-tuning (CoVFT) framework, which explicitly incorporates multimodal context into visual adaptation. By integrating a Context Vector Extraction (CVE) and a Contextual Mixture-of-Experts (CoMoE) module, CoVFT decomposes conflicting optimization signals and enables stable, context-sensitive visual updates. Extensive experiments on 12 multimodal benchmarks demonstrate that CoVFT achieves state-of-the-art performance with superior stability. Notably, fine-tuning a 7B MLLM with CoVFT surpasses the average performance of its 13B counterpart, revealing substantial untapped potential in visual encoder optimization within MLLMs. Code is available at https://github.com/weeknan/CoVFT.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
上下文无关的视觉编码器导致偏好冲突与更新分歧。

### 2. 核心内容
多模态大模型应微调还是冻结视觉编码器这一问题长期未有定论，既有方法设计不一致导致结论难以统一。作者构建配置对齐的基准进行系统比较，发现现有视觉微调方法并不能稳定优于冻结基线，并将这种不稳定性归因于视觉偏好冲突：视觉编码器本身上下文无关，在不同多模态语境下产生相互冲突的参数更新。为此提出上下文感知的视觉微调方法CoVFT。实验显示其能在多种多模态任务上取得更稳定一致的提升，为视觉编码器训练策略提供了统一视角。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_CoVFT_Context-aware_Visual_Fine-tuning_for_Multimodal_Large_Language_Models_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_CoVFT_Context-aware_Visual_Fine-tuning_for_Multimodal_Large_Language_Models_CVPR_2026_paper.html)

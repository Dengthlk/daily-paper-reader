---
title: "TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model"
title_zh: TransPrune：面向高效大型视觉语言模型的Token转移剪枝
authors: "Li, Ao, Duan, Yuxiang, Zhang, Jinghui, Ma, Congbo, Xie, Yutong, Carneiro, Gustavo, Yaqub, Mohammad, Wang, Hu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 基于token转移的视觉token剪枝以提升效率
tldr: 大型视觉语言模型因输入大量视觉token而计算开销高昂，需要token剪枝，但关键在于判断哪些token真正重要。现有基于注意力或相似度的重要性估计存在任务无关与位置偏置等局限。作者从token转移这一新视角出发，将token在模型各模块传播中的表征变化定义为转移量，据此设计剪枝策略TransPrune。实验表明该方法在保持性能的同时显著降低计算成本，为视觉token压缩提供了更可靠的重要性度量。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-transprune-token-transition-pruning-for-efficient-large-vision-language-model-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 984, \"height\": 717}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-transprune-token-transition-pruning-for-efficient-large-vision-language-model-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 2062, \"height\": 825}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-transprune-token-transition-pruning-for-efficient-large-vision-language-model-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 2062, \"height\": 689}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-transprune-token-transition-pruning-for-efficient-large-vision-language-model-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 2062, \"height\": 689}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-transprune-token-transition-pruning-for-efficient-large-vision-language-model-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 984, \"height\": 358}]"
motivation: 大型视觉语言模型视觉token过多导致高计算成本，现有重要性判据任务无关且有位置偏置。
method: 以token在各模块传播中的表征变化即token转移来度量重要性并据此剪枝。
result: 在保持性能的同时显著降低视觉token数量与推理成本。
conclusion: token转移为视觉token剪枝提供了更可靠且任务自适应的判据。
---

## Abstract
Large Vision-Language Models (LVLMs) have advanced multimodal learning but face high computational cost issues due to the input of large number of visual tokens, motivating token pruning to improve inference efficiency.The key challenge lies in identifying which tokens are truly important.Most existing approaches rely on attention- or similarity-based criteria to estimate token importance.However, they inherently suffer from certain limitations, such as being task-agnostic and exhibiting positional bias.In this work, we explore a new perspective on token importance assignment based on token transitions in LVLMs, where token transitions are defined as the changes in token representations occurring as they propagate through the model's modules.We observe that the transition of token representations provides a meaningful signal of semantic information.Based on this insight, we propose TransPrune, a training-free and efficient token pruning method.Specifically, TransPrune progressively prunes tokens by assessing their importance through a combination of Token Transition Variation (TTV), which measures changes in both the magnitude and direction of token representations; as well as Instruction-Guided Attention (IGA), which measures how strongly the instruction attends to visual tokens via attention.Extensive experiments on various LVLM architectures, such as LLaVA-v1.5, LLaVA-Next and Qwen2.5-VL, demonstrate that TransPrune maintains comparable multimodal performance while reducing inference TFLOPs by more than half. The code is available at https://github.com/liaolea/TransPrune.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于token转移的视觉token剪枝以提升效率。

### 2. 核心内容
大型视觉语言模型因输入大量视觉token而计算开销高昂，需要token剪枝，但关键在于判断哪些token真正重要。现有基于注意力或相似度的重要性估计存在任务无关与位置偏置等局限。作者从token转移这一新视角出发，将token在模型各模块传播中的表征变化定义为转移量，据此设计剪枝策略TransPrune。实验表明该方法在保持性能的同时显著降低计算成本，为视觉token压缩提供了更可靠的重要性度量。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html)

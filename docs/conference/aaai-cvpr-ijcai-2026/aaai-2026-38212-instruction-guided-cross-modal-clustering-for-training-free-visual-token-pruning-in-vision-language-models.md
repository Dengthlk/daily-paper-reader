---
title: Instruction-Guided Cross-Modal Clustering for Training-Free Visual Token Pruning in Vision-Language Models
title_zh: 指令引导的跨模态聚类：面向视觉语言模型的免训练视觉 token 剪枝
authors: "Yunqian Yu, Biao Chen, Yunya Zhang, Tonglan Xie, Mengmeng Jing, Lin Zuo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38212/42174"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 基于指令引导跨模态聚类的免训练视觉 token 剪枝，直接影响视觉 token 压缩效率
tldr: 大型视觉语言模型中视觉 token 数量远超文本 token，带来冗余与高推理成本；现有剪枝方法依赖单模态信息或跨模态注意力，前者忽视指令与视觉的语义对齐，后者易出现注意力漂移。本文提出指令引导的跨模态聚类方法，在免训练条件下利用文本引导对视觉 token 聚类与剪枝。实验表明该方法在高剪枝率下仍能保持性能，同时显著降低推理开销，为视觉 token 压缩提供了有效方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: LVLM 视觉 token 数量远超文本 token 造成冗余，现有剪枝方法忽视指令语义或易发生注意力漂移。
method: 提出指令引导的跨模态聚类方法，在免训练条件下利用文本引导对视觉 token 聚类并剪枝。
result: 实验表明该方法在高剪枝率下仍保持性能，同时显著降低推理开销。
conclusion: 为视觉 token 压缩提供了一种兼顾指令语义的高效剪枝方案。
---

## Abstract
Large vision-language models (LVLMs) have demonstrated remarkable capabilities in understanding multimodal data such as images and text. However, the number of visual tokens in these models often far exceeds that of textual tokens, resulting in substantial redundancy and high inference costs. Existing pruning methods primarily rely on either unimodal information or cross-modal attention mechanisms. The former often overlooks the semantic alignment between instructions and visual representations in the multimodal space, while the latter is prone to attention drift and dispersion, leading to significant performance degradation under high pruning ratios. All the above issues stem from the lack of effective textual guidance during the pruning process. To identify effective informational cues for guiding pruning, we conduct an in-depth analysis of the interaction between language instructions and visual features based on the cross-modal information bottleneck attribution (CIBA) method, revealing the presence of noun anchors. Based on this analysis, we propose the Instruction-Guided Cross-Modal Clustering Token Pruning (ICCTP) method, a plug-and-play, training-free pruning paradigm. Specifically, ICCTP first leverages global attention to retain a small set of visual tokens that preserve global context. It then extracts nouns from the instruction as clustering centers to perform cross-modal clustering over the remaining visual tokens. To balance semantic diversity and global relevance while reducing intra-cluster redundancy, we design an importance scoring mechanism. Finally, visual tokens within each cluster are pruned according to a specified pruning ratio. We evaluate ICCTP on multiple VLM architectures, including LLaVA-1.5-7B, LLaVA-1.5-13B, and LLaVA-NeXT-7B. Experimental results show that ICCTP maintains strong performance across various pruning rates without requiring retraining. Notably, even under an extreme setting where 94.4% of visual tokens are removed, ICCTP retains 90.02% of the original accuracy while reducing TFLOPs by 82.36%.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于指令引导跨模态聚类的免训练视觉 token 剪枝，直接影响视觉 token 压缩效率。

### 2. 核心内容
大型视觉语言模型中视觉 token 数量远超文本 token，带来冗余与高推理成本；现有剪枝方法依赖单模态信息或跨模态注意力，前者忽视指令与视觉的语义对齐，后者易出现注意力漂移。本文提出指令引导的跨模态聚类方法，在免训练条件下利用文本引导对视觉 token 聚类与剪枝。实验表明该方法在高剪枝率下仍能保持性能，同时显著降低推理开销，为视觉 token 压缩提供了有效方案。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/38212](https://ojs.aaai.org/index.php/AAAI/article/view/38212)

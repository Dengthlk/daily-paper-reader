---
title: "Decoupling Vision and Language: Codebook Anchored Visual Adaptation"
title_zh: 解耦视觉与语言：码本锚定的视觉适配
authors: "Wu, Jason, Zhao, Tianchen, Liu, Chang, Cai, Jiarui, Zhang, Zheng, Li, Zhuowei, Singh, Aaditya, Xu, Xiang, Srivastava, Mani, Wu, Jonathan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wu_Decoupling_Vision_and_Language_Codebook_Anchored_Visual_Adaptation_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 视觉编码器表征误差在细粒度任务中级联导致错误回答
tldr: 针对大型视觉语言模型的视觉编码器在医学诊断、细粒度分类等领域任务上表征不足、误差会经语言模型级联放大这一问题，本文提出CRAFT方法，用离散码本作为锚点对编码器进行轻量微调，从而将视觉适配与投影器解耦，避免编码器变化后反复重对齐。实验表明该适配方式在领域细粒度任务上提升了编码器表征质量并改善下游回答，为视觉感知缺陷的根源性修复提供了低成本路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-decoupling-vision-and-language-codebook-anchored-visual-adaptation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 555, \"height\": 693}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-decoupling-vision-and-language-codebook-anchored-visual-adaptation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-decoupling-vision-and-language-codebook-anchored-visual-adaptation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 500, \"height\": 375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-decoupling-vision-and-language-codebook-anchored-visual-adaptation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 2293, \"height\": 1720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wu-decoupling-vision-and-language-codebook-anchored-visual-adaptation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 800, \"height\": 500}]"
motivation: 视觉语言模型的编码器在医学图像、细粒度分类等领域任务上表征能力不足，误差会级联传播到语言模型造成错误回答。
method: 提出CRAFT，用离散码本作为锚点对视觉编码器做轻量微调，将视觉适配与投影器解耦。
result: 编码器改变时无需重新对齐，领域细粒度任务的表征质量与下游回答正确率均得到提升。
conclusion: 将适配重心从连续特征接口转移到编码器本身，为修复视觉感知缺陷提供了轻量可复用的方案。
---

## Abstract
Large Vision-Language Models (LVLMs) use their vision encoders to translate images into representations for downstream reasoning, but the encoders often underperform in domain-specific visual tasks such as medical image diagnosis or fine-grained classification, where representation errors can cascade through the language model, leading to incorrect responses. Existing adaptation methods modify the continuous feature interface between encoder and language model through projector tuning or other parameter-efficient updates, which still couples the two components and requires re-alignment whenever the encoder changes. We introduce CRAFT (Codebook RegulAted Fine-Tuning), a lightweight method that fine-tunes the encoder using a discrete codebook that anchors visual representations to a stable token space, achieving domain adaptation without modifying other parts of the model. This decoupled design allows the adapted encoder to seamlessly boost the performance of LVLMs with different language architectures, as long as they share the same codebook. Empirically, CRAFT achieves an average gain of 13.51% across 10 domain-specific benchmarks such as VQARAD and PlantVillage, while preserving the LLM's linguistic capabilities and outperforming peer methods that operate on continuous tokens.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
视觉编码器表征误差在细粒度任务中级联导致错误回答。

### 2. 核心内容
针对大型视觉语言模型的视觉编码器在医学诊断、细粒度分类等领域任务上表征不足、误差会经语言模型级联放大这一问题，本文提出CRAFT方法，用离散码本作为锚点对编码器进行轻量微调，从而将视觉适配与投影器解耦，避免编码器变化后反复重对齐。实验表明该适配方式在领域细粒度任务上提升了编码器表征质量并改善下游回答，为视觉感知缺陷的根源性修复提供了低成本路径。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Wu_Decoupling_Vision_and_Language_Codebook_Anchored_Visual_Adaptation_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_Decoupling_Vision_and_Language_Codebook_Anchored_Visual_Adaptation_CVPR_2026_paper.html)

---
title: "VES-RFT: Rewarding Visual Evidence Sensitivity to Mitigate Hallucinations in Large Vision-Language Models"
title_zh: VES-RFT：以奖励视觉证据敏感性来缓解大视觉语言模型幻觉
authors: "Hou, Xuehe, Li, Wenshuo, Li, Yali, Shu, Han, Wang, Yuan, Chen, Xinghao, Wang, Shengjin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Hou_VES-RFT_Rewarding_Visual_Evidence_Sensitivity_to_Mitigate_Hallucinations_in_Large_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 过度依赖语言先验导致幻觉，度量视觉证据依赖
tldr: 针对视觉语言模型即使提供图像仍过度依赖语言先验而产生物体幻觉的问题，本文从视觉证据如何塑造模型不确定性出发，定义视觉证据敏感性信号，即有无图像时决策熵的变化。基于该连续且无需标注的信号，作者提出强化微调方法 VES-RFT，奖励模型依赖正确的视觉证据，并结合可验证奖励保证事实性。实验表明该方法能有效缓解物体幻觉。该工作为幻觉抑制提供了新的训练信号视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 728, \"height\": 446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1083, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 500, \"height\": 309}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 475, \"height\": 272}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 960, \"height\": 274}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 700, \"height\": 400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 640, \"height\": 426}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 960, \"height\": 640}]"
motivation: 视觉语言模型在提供图像时仍过度依赖语言先验，从而产生物体幻觉，需要量化并强化对视觉证据的依赖。
method: 定义图像引起的决策熵变化为视觉证据敏感性信号，并据此提出强化微调方法 VES-RFT，联合可验证奖励进行训练。
result: 实验表明该方法能有效奖励正确视觉证据的使用并显著减少物体级幻觉。
conclusion: 该工作提供了一种无需标注的视觉证据信号用于幻觉缓解与视觉依赖增强。
---

## Abstract
Vision-Language Models (VLMs) often over-rely on linguistic priors even when images are provided, leading to object hallucinations. We revisit object-wise hallucination from the perspective of how visual evidence shapes the model's uncertainty. For each input, we measure decision uncertainty with and without the image, and define a Visual Evidence Sensitivity (VES) signal as the image-attributable change in entropy. Building on this signal, we introduce Visual Evidence Sensitivity Reinforcement Fine-Tuning (VES-RFT), a training-time reinforcement fine-tuning method that explicitly rewards reliance on correct visual evidence. We pair this continuous, annotation-free signal with a verifiable reward that enforces factual object correctness by automatically checking generated object mentions against the image, yielding a computable objective without human annotations. We optimize the dual objective using critic-free GRPO with KL regularization, requiring only parallel image and no-image passes during training while preserving single-pass inference. Across multiple VLM families and benchmarks, VES-RFT consistently suppresses object hallucinations and improves robustness under ambiguity. Specifically, on LLaVA-7B, VES-RFT reduces 12.8 and 1.8 on CHAIR_S/CHAIR_I of MS-COCO, and increases POPE accuracy by 4.92%. Extensive experiments indicate that turning uncertainty into a learnable reward, paired with verifiable correctness signals, provides a scalable mechanism for training-time hallucination mitigation and stronger visual grounding.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
过度依赖语言先验导致幻觉，度量视觉证据依赖。

### 2. 核心内容
针对视觉语言模型即使提供图像仍过度依赖语言先验而产生物体幻觉的问题，本文从视觉证据如何塑造模型不确定性出发，定义视觉证据敏感性信号，即有无图像时决策熵的变化。基于该连续且无需标注的信号，作者提出强化微调方法 VES-RFT，奖励模型依赖正确的视觉证据，并结合可验证奖励保证事实性。实验表明该方法能有效缓解物体幻觉。该工作为幻觉抑制提供了新的训练信号视角。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Hou_VES-RFT_Rewarding_Visual_Evidence_Sensitivity_to_Mitigate_Hallucinations_in_Large_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Hou_VES-RFT_Rewarding_Visual_Evidence_Sensitivity_to_Mitigate_Hallucinations_in_Large_CVPR_2026_paper.html)

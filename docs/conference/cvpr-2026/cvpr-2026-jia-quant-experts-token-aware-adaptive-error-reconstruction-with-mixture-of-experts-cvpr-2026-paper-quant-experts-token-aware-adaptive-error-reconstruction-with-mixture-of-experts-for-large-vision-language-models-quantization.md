---
title: "Quant Experts: Token-aware Adaptive Error Reconstruction with Mixture of Experts for Large Vision-Language Models Quantization"
title_zh: Quant Experts：面向大型视觉语言模型量化的 token 感知自适应误差重建混合专家方法
authors: "Jia, Chenwei, Li, Baoting, Zhang, Xuchong, Wei, Mingzhuo, Lin, Bochen, Sun, Hongbin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Jia_Quant_Experts_Token-aware_Adaptive_Error_Reconstruction_with_Mixture_of_Experts_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 4.0
evidence: 面向视觉语言模型跨模态 token 的自适应量化压缩
tldr: 现有视觉语言模型后训练量化方法静态识别敏感通道并做全局补偿，忽视了重要通道分布在不同模态与不同 token 间的差异，导致量化精度不足。本文提出 Quant Experts，引入混合专家结构对每个 token 的重要性通道进行自适应误差重建。实验显示该方法在压缩权重与激活的同时显著缓解了量化带来的性能下降。其贡献在于为多模态模型低比特部署提供了更细粒度的补偿思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jia-quant-experts-token-aware-adaptive-error-reconstruction-with-mixture-of-experts-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1084, \"height\": 308}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jia-quant-experts-token-aware-adaptive-error-reconstruction-with-mixture-of-experts-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1084, \"height\": 308}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jia-quant-experts-token-aware-adaptive-error-reconstruction-with-mixture-of-experts-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 8, \"index\": 3, \"width\": 461, \"height\": 461}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jia-quant-experts-token-aware-adaptive-error-reconstruction-with-mixture-of-experts-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 461, \"height\": 461}]"
motivation: 现有视觉语言模型后训练量化忽视重要通道在不同模态和 token 间的分布差异，造成量化后性能下降。
method: 提出 Quant Experts，用混合专家对 token 级别的重要性通道做自适应误差重建以完成量化补偿。
result: 实验表明该方法在压缩权重与激活的同时有效缓解量化精度损失，优于依赖静态通道识别的基线。
conclusion: 为多模态大模型低比特高效部署提供了更细粒度的量化补偿方案。
---

## Abstract
Post-Training Quantization (PTQ) has emerged as an effective technique for alleviating the substantial computational and memory overheads of Vision-Language Models (VLMs) by compressing both weights and activations without retraining the full model. Existing PTQ methods primarily rely on static identification and global compensation of sensitive or outlier channels, yet they often overlook the distributional differences of these important channels across inputs, leading to unsatisfactory quantization. In this work, we observe that the distributions and occurrence frequencies of important channels vary significantly both across modalities and among tokens, even within the same modality. Accordingly, we propose Quant Experts (QE), a token-aware adaptive error compensation with mixture-of-experts for VLMs quantization. QE divides the important channels into token-independent and token-dependent groups. For the former, a shared expert is designed for most tokens to compensate for global quantization error using a low-rank adapter. For the latter, routed experts including multiple routed low-rank adapters are elaborated to compensate for local quantization error related to specific tokens. Extensive experiments demonstrate that QE consistently enhances task accuracy across various quantization settings and model scales, ranging from 2B to 70B parameters, while maintaining performance comparable to full-precision models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向视觉语言模型跨模态 token 的自适应量化压缩。

### 2. 核心内容
现有视觉语言模型后训练量化方法静态识别敏感通道并做全局补偿，忽视了重要通道分布在不同模态与不同 token 间的差异，导致量化精度不足。本文提出 Quant Experts，引入混合专家结构对每个 token 的重要性通道进行自适应误差重建。实验显示该方法在压缩权重与激活的同时显著缓解了量化带来的性能下降。其贡献在于为多模态模型低比特部署提供了更细粒度的补偿思路。

### 3. 对应检索需求
multimodal large language model efficiency and accuracy under input reduction。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Jia_Quant_Experts_Token-aware_Adaptive_Error_Reconstruction_with_Mixture_of_Experts_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Jia_Quant_Experts_Token-aware_Adaptive_Error_Reconstruction_with_Mixture_of_Experts_CVPR_2026_paper.html)

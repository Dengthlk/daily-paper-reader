---
title: Hybrid Token Compression for Vision-Language Models
title_zh: 面向视觉语言模型的混合Token压缩
authors: "Zhang, Jusheng, Guo, Xiaoyang, Cai, Kaitong, Lv, Qinhan, Fan, Yijia, Chai, Wenhao, Wang, Jian, Wang, Keze"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Hybrid_Token_Compression_for_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 7.0
evidence: 压缩视觉patch token同时保留细粒度细节
tldr: 视觉语言模型需要向语言模型输入数百个视觉patch token，带来平方级计算开销并挤压上下文。现有压缩方法存在两难：连续压缩会稀释物体身份等高层语义，离散量化则丢失纹理等细粒度细节。作者提出HTC-VLM混合框架，用连续通路承载ViT细粒度细节、离散通路以量化符号锚点承载语义，二者融合为混合序列并进一步压缩。实验表明该方法在显著压缩token数量的同时保持了语义与细节，缓解了效率与精度之间的权衡。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 375, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 3137, \"height\": 1891}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 676, \"height\": 518}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 4160, \"height\": 2914}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 3920, \"height\": 2674}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 3920, \"height\": 2674}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 553, \"height\": 455}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-hybrid-token-compression-for-vision-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 553, \"height\": 455}]"
motivation: 视觉patch token数量庞大带来高开销，而现有压缩方法难以兼顾语义与细粒度细节。
method: 提出HTC-VLM，用连续通路保留细节、离散量化通路保留语义，并融合后进一步压缩。
result: 在显著压缩token数量的同时保持高层语义与细粒度纹理细节，缓解效率精度权衡。
conclusion: 语义与外观分离的双通道路线可实现高压缩率且少损失的视觉token表示。
---

## Abstract
Vision-language models (VLMs) have transformed multimodal reasoning, but feeding hundreds of visual patch tokens to LLMs incurs quadratic computational costs, straining memory and context windows. Traditional approaches face a trade-off: continuous compression dilutes high-level semantics like object identities, while discrete quantization loses granular details such as textures. We challenge this by introducing **HTC-VLM**, a hybrid framework that disentangles semantics and appearance through dual channels, i.e., a continuous pathway for fine-grained details via ViT patches and a discrete pathway for symbolic anchors using MGVQ quantization projected to four tokens. These are fused into a 580-token hybrid sequence and compressed to one token via a disentanglement attention mask and a `<voco>` bottleneck, ensuring efficient, grounded representations.HTC-VLM achieves an average performance retention of **87.2%** across seven benchmarks (GQA, VQAv2, MMBench, MME, POPE, SEED-Bench, ScienceQA-Image), outperforming the leading continuous baseline at **81.0%** with a 580-to-1 compression ratio. Attention analyses show the compressed token prioritizes the discrete anchor, validating its semantic guidance. Our work demonstrates that a minimalist hybrid can resolve the efficiency-fidelity dilemma, advancing scalable VLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
压缩视觉patch token同时保留细粒度细节。

### 2. 核心内容
视觉语言模型需要向语言模型输入数百个视觉patch token，带来平方级计算开销并挤压上下文。现有压缩方法存在两难：连续压缩会稀释物体身份等高层语义，离散量化则丢失纹理等细粒度细节。作者提出HTC-VLM混合框架，用连续通路承载ViT细粒度细节、离散通路以量化符号锚点承载语义，二者融合为混合序列并进一步压缩。实验表明该方法在显著压缩token数量的同时保持了语义与细节，缓解了效率与精度之间的权衡。

### 3. 对应检索需求
performance degradation from input compression in multimodal large language models。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Hybrid_Token_Compression_for_Vision-Language_Models_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Hybrid_Token_Compression_for_Vision-Language_Models_CVPR_2026_paper.html)

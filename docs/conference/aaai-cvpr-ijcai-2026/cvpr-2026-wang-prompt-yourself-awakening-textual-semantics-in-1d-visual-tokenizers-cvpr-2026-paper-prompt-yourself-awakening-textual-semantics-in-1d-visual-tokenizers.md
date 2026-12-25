---
title: "Prompt Yourself: Awakening Textual Semantics in 1D Visual Tokenizers"
title_zh: 自我提示：唤醒一维视觉Tokenizer中的文本语义
authors: "Wang, Hualiang, Fu, Siming, Jia, Weinan, Lu, Yuning, Liu, Mu, Jiang, Jidong, Li, Xiaomeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Prompt_Yourself_Awakening_Textual_Semantics_in_1D_Visual_Tokenizers_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 一维视觉Tokenizer难以保留细粒度内容，通过跨模态Token对齐改进
tldr: 该文指出一维视觉Tokenizer虽语义紧凑，却因丢弃局部空间先验而难以保留细粒度视觉内容，简单增大网络或Token数量收效有限。作者提出VLTok混合Tokenizer，通过自提示训练同时生成一维视觉Token与文本Token，并将文本Token对齐到预训练语言模型嵌入以注入语义。实验表明跨模态对齐显著改善了细粒度重建与生成质量，为视觉Token化与语义融合提供了新方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 798, \"height\": 776}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 547, \"height\": 372}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 740, \"height\": 735}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 360, \"height\": 340}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 401, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 800, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1652, \"height\": 979}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 1652, \"height\": 979}]"
motivation: 一维视觉Tokenizer丢弃空间先验，难以保留细粒度视觉内容。
method: 提出自提示训练的混合Tokenizer，同时生成视觉与文本Token并对齐语言模型嵌入。
result: 跨模态语义对齐显著改善了细粒度视觉内容的保留与重建生成质量。
conclusion: 该工作说明引入文本语义可缓解序列化视觉Token化的细粒度损失。
---

## Abstract
One-dimensional (1D) visual tokenizers offer notable semantic compactness by discarding local spatial priors, and have become increasingly popular for image reconstruction and generation tasks. However, such global and sequential representations struggle to preserve fine-grained visual content; simply increasing network size or token count offers only superficial mitigation. To address this, we introduce VLTok, a novel 1D hybrid tokenizer that unifies visual and language representations in a shared token space through a self-prompted training paradigm. During training, VLTok simultaneously generates 1D visual and textual tokens from images, aligning the textual tokens with embeddings from a pre-trained language model. This cross-modal alignment infuses implicit linguistic cues into the tokenizer, enhancing fine-grained image encoding. At inference, the self-prompted paradigm eliminates the need for external text, maintaining the simplicity of the image-only framework while benefiting from multi-modal guidance. Extensive experiments on the ImageNet benchmark demonstrate that VLTok achieves state-of-the-art performance in both image reconstruction and image generation. For example, under the same model parameter budget, our method yields relative reduction of 11.1% in rFID and 18.7% in gFID compared to GigaTok.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义

- **研究背景**：1D 视觉 tokenizer（如 TiTok）通过丢弃 2D 空间网格先验，将图像压缩为短序列 token，具有较高的语义紧凑性，已用于图像重建与生成。
- **核心问题**：1D 序列化表示缺乏局部空间先验，难以保留细粒度视觉内容；简单增大网络规模或 token 数量只能缓解表面问题，且显著增加训练/推理成本。
- **整体含义**：论文提出 **VLTok**，在同一个 1D token 序列中统一视觉与语言表示，通过“自提示”训练让文本 token 从图像自身生成并对齐预训练语言嵌入，从而把隐式语言语义注入 tokenizer。推理阶段不需要外部文本或文本编码器，保持纯图像输入框架的简洁性。

### 2. 方法论

- **核心思想：1D 混合 token**
  - 将原本的 1D token 序列功能性地划分为 **视觉子序列** 和 **文本子序列**。
  - 视觉 token 编码“图像长什么样”，文本 token 编码“图像传达什么语义”，二者共同进入 VQ 和去 tokenizer，以语言语义补偿 1D 视觉表示的信息损失。
  - 文本 token 由图像直接生成，因此称为 **self-prompted**，而非依赖外部 caption 输入。

- **模型架构**
  - 沿用 GigaTok 的 CNN-Transformer 混合架构，图像编码器/解码器为 CNN，2D-to-1D 与 1D-to-2D 模块为 Q-Former。
  - 输入图像经 CNN 编码器下采样 16 倍得到 2D 特征 \(f^{2d}\)。
  - 2D-to-1D Q-Former 的查询由 \(N_v\) 个视觉查询和 \(N_t\) 个文本查询组成，输出视觉 token \(z_v\) 与文本 token \(z_t\)。
  - 所有 token 经最近邻 VQ 离散化，码本大小 \(C=16{,}384\)，特征维度 \(d=8\)。
  - 1D-to-2D Q-Former 将离散化后的视觉/文本 token 与 2D 查询一起解码为 2D 特征，再由 CNN 解码器重建图像。

- **自提示对齐（SPA）**
  - 离线使用视觉语言模型（默认 Qwen2.5-VL-7B）为 ImageNet 图像生成描述文本。
  - 使用预训练文本编码器（默认 SigLIP2 文本编码器）提取文本嵌入 \(e_t\)。
  - 引入辅助 Text Q-Former \(E_{aux}\)：将图像生成的文本 token \(z_t\) 投影后与可学习查询一起输入，预测文本嵌入 \(\hat e_t\)。
  - 对齐损失为嵌入空间 L2 距离：\(\mathcal{L}_{sp}=\|\hat e_t-e_t\|_2\)，权重设为 1。
  - 训练总损失还包括图像重建损失、VQ 重建损失、PatchGAN 对抗损失和 DINOv2 语义正则化损失；辅助 Text Q-Former 仅训练时使用，推理时移除。

- **推理流程**
  - 仅需输入图像，经编码器生成 1D 混合 token，再经 VQ 与解码器重建；不需要外部文本、captioner 或文本编码器。

### 3. 实验设计

- **数据集与场景**
  - 主实验：ImageNet-1K 训练与验证，分辨率 \(256\times256\)。
  - 重建任务：评估 rFID、LPIPS、PSNR、线性探测准确率。
  - 生成任务：类条件图像生成，使用 MaskGIT-UViT-L（约 287M）和 LlamaGen（约 111M）两种离散 token 生成框架，评估 gFID。
  - 域外泛化：COCO、AFHQ-Dog/Cat/Wild、FFHQ，共 5 个 OOD 验证集。

- **对比方法**
  - 连续 token 建模：VAE、LDM、DiT、SiT、VA-VAE、LightningDiT 等。
  - 2D 离散 token：VQGAN、MaskGIT、ViT-VQGAN、VAR、LlamaGen、ImageFolder 等。
  - 1D 离散 token：TiTok、FlexTok、TexTok、GigaTok 等。
  - 统一理解-生成 tokenizer：VILA-U、UniTok（表 5 中引用原论文结果）。

- **消融与分析**
  - SPA 模块有效性：w/o SPA vs w/ SPA。
  - 文本编码器选择：CLIP-B-16、SigLIP2-so-400m、T5-XL、Qwen2.5-VL-7B。
  - Captioner 质量敏感性：LLaVA-Next-3B、Qwen2.5-VL-7B、InternVL3-8B、GPT-4o，并结合 HallBench、MMBv1.1。
  - 全局对比学习 vs 细粒度 SPA：w/ CL vs w/ SPA。
  - 文本 token 数量：16、32、64、128、256。
  - OOD 泛化实验与文本-视觉注意力可视化。

### 4. 资源与算力

- **文中明确给出的训练配置**
  - Tokenizer 训练：batch size 256，100 epochs。
  - 图像生成训练：batch size 2048，300 epochs。
  - 优化器 AdamW，学习率 \(1\times10^{-4}\)，权重衰减 \(1\times10^{-4}\)，余弦学习率调度。
- **额外开销**
  - Caption 生成：Qwen2.5-VL-7B 在单张 NVIDIA H20 GPU 上平均约 1.03 秒/图，生成 2–3 句描述。
  - SPA 新增辅助 Q-Former 约增加主架构 2% FLOPs。
- **未明确说明**
  - 未报告训练 VLTok 所用 GPU 型号、数量、总训练时长、总能耗或总 GPU 小时数；因此无法从论文直接评估完整训练成本。

### 5. 实验数量与充分性

- **实验规模**
  - 主表同时覆盖图像重建与类条件生成，并跨两种生成框架。
  - 包含约 6 类消融/分析：SPA、文本编码器、captioner、全局对比 vs 细粒度对齐、文本 token 数量、OOD 泛化；另有注意力可视化。
  - OOD 覆盖 5 个数据集；文本 token 数量覆盖 5 档；文本编码器覆盖 4 种；captioner 覆盖 3–4 种。
- **充分性**
  - 在 ImageNet 重建、生成、线性探测、OOD 和可视化方面较全面，能支撑“文本语义注入改善细粒度

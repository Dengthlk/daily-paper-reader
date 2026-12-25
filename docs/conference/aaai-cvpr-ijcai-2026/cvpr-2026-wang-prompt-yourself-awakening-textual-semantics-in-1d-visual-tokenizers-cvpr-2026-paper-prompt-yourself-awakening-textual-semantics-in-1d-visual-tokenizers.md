---
title: "Prompt Yourself: Awakening Textual Semantics in 1D Visual Tokenizers"
title_zh: 自我提示：唤醒一维视觉分词器中的文本语义
authors: "Wang, Hualiang, Fu, Siming, Jia, Weinan, Lu, Yuning, Liu, Mu, Jiang, Jidong, Li, Xiaomeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Prompt_Yourself_Awakening_Textual_Semantics_in_1D_Visual_Tokenizers_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 一维视觉分词难以保留细粒度视觉内容，提出视觉-文本混合词元空间
tldr: 一维视觉分词器因舍弃局部空间先验而具备语义紧凑性，但其全局顺序表示难以保留细粒度视觉内容，单纯增大网络或增加token数量只能带来表面缓解。作者提出VLTok，一种一维混合分词器，在自提示训练范式下同时从图像生成一维视觉token与文本token，并将文本token与预训练语言模型嵌入对齐，从而在共享词元空间中注入语言语义。该跨模态对齐显著改善了重建与生成中的细节保真度。该工作揭示了视觉分词方式对细粒度视觉信息保留的关键影响。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 798, \"height\": 776}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 547, \"height\": 372}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 740, \"height\": 735}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 360, \"height\": 340}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 401, \"height\": 376}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 800, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1652, \"height\": 979}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-prompt-yourself-awakening-textual-semantics-in-1d-visual-tokenizers-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 1652, \"height\": 979}]"
motivation: 一维视觉分词器舍弃局部空间先验，其全局顺序表示难以保留细粒度视觉内容，简单扩容只能表面缓解。
method: 提出VLTok一维混合分词器，在自提示训练下同时生成视觉与文本token并与语言模型嵌入对齐，实现共享词元空间。
result: 实验显示该跨模态对齐能提升重建与生成任务中的细粒度视觉保真度。
conclusion: 表明向视觉分词注入文本语义可有效缓解一维分词对细节的损失。
---

## Abstract
One-dimensional (1D) visual tokenizers offer notable semantic compactness by discarding local spatial priors, and have become increasingly popular for image reconstruction and generation tasks. However, such global and sequential representations struggle to preserve fine-grained visual content; simply increasing network size or token count offers only superficial mitigation. To address this, we introduce VLTok, a novel 1D hybrid tokenizer that unifies visual and language representations in a shared token space through a self-prompted training paradigm. During training, VLTok simultaneously generates 1D visual and textual tokens from images, aligning the textual tokens with embeddings from a pre-trained language model. This cross-modal alignment infuses implicit linguistic cues into the tokenizer, enhancing fine-grained image encoding. At inference, the self-prompted paradigm eliminates the need for external text, maintaining the simplicity of the image-only framework while benefiting from multi-modal guidance. Extensive experiments on the ImageNet benchmark demonstrate that VLTok achieves state-of-the-art performance in both image reconstruction and image generation. For example, under the same model parameter budget, our method yields relative reduction of 11.1% in rFID and 18.7% in gFID compared to GigaTok.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义

- **研究背景**：一维（1D）视觉分词器（如 TiTok、FlexTok、GigaTok）通过放弃 2D 空间网格先验，将图像压缩为短序列 token，在图像重建与生成中具有较高的语义紧凑性。但其全局、顺序化的表示难以保留细粒度视觉内容，容易出现物体属性混淆、姿态错误、数字错误、物体缺失或多余等问题。
- **核心问题**：单纯增大网络规模或增加 token 数量只能“表面缓解”1D 分词器的细节损失；现有文本引导方案（如 TexTok、TA-TiTok）又依赖推理阶段的外部文本和重型文本编码器，2D 对比学习方案（VILA-U、UniTok）则多采用全局池化，文本监督较粗。
- **论文主张**：将图像视为类文本序列，使视觉与语言信息在同一个 1D token 空间内统一；提出 **VLTok**，通过“自提示”训练范式让模型从图像自身生成视觉 token 与文本 token，并将文本 token 对齐到预训练语言模型嵌入。推理时无需外部文本，保持纯图像输入框架的简洁性，同时获得多模态语义引导。
- **整体含义**：该工作强调“分词方式”本身对细粒度视觉信息保留的关键影响，试图在不增加推理阶段外部文本依赖的前提下，把隐式语言语义注入 1D 视觉分词器。

### 2. 方法论：核心思想、关键技术与流程

- **核心概念：1D 混合 token（1D hybrid tokens）**
  - 将原本的 1D token 序列功能性划分为**视觉 token 子序列**和**文本 token 子序列**。
  - 文本 token 不是实际自然语言词，而是从图像直接生成、经语言嵌入对齐的离散 latent token，用于捕捉图像内容中的语言语义线索。
  - 训练时同时生成视觉与文本 token；推理时只输入图像，不需要外部文本或文本编码器。

- **模型架构**
  - 采用与 GigaTok 相同的 CNN-Transformer 混合架构，保持参数规模与结构可比。
  - 图像编码器：CNN 块逐步下采样，默认下采样倍率 16。
  - 2D-to-1D 编码器：基于 Q-Former，输入包括 \(N_v\) 个视觉查询、\(N_t\) 个文本查询以及展平后的 2D 视觉特征，输出视觉 token \(z_v\) 与文本 token \(z_t\)。
  - 向量量化器：最近邻 VQ，码本大小默认 \(C=16,384\)，token 特征维度 \(d=8\)；对 \(z_v\) 和 \(z_t\) 均进行离散化。
  - 1D-to-2D 解码器：基于 Q-Former，将量化后的混合 token 与 \(N_s\) 个 2D 查询一起输入，恢复 2D 视觉特征。
  - 图像解码器：CNN 上采样重建图像。

- **前向流程（文字化公式）**
  1. 输入图像 \(X\) 经图像编码器得到 2D 特征 \(f_{2d}\)。
  2. 将视觉查询 \(q_v\)、文本查询 \(q_t\) 与展平的 \(f_{2d}\) 拼接后送入 2D-to-1D Q-Former，输出视觉 token \(z_v\) 和文本 token \(z_t\)。
  3. 对混合 token 做最近邻向量量化，得到离散码 \(\hat z_v\) 与 \(\hat z_t\)。
  4. 将量化后的混合 token 与 2D 查询 \(q_{2d}\) 拼接，送入 1D-to-2D Q-Former，得到重建 2D 特征 \(\hat f_{2d}\)。
  5. 图像解码器从 \(\hat f_{2d}\) 重建图像 \(\hat X\)。

- **自提示对齐（Self-Prompted Alignment, SPA）**
  - 离线阶段：使用预训练文本编码器 \(E_T\)（默认 SigLIP2 的文本编码器）从图像配对描述 \(T\) 中提取文本嵌入 \(e_t\)。
  - 训练阶段：辅助文本 Q-Former \(E_{aux}\) 以 \(N_e\) 个查询 token 和由图像生成的文本 token \(z_t\) 为输入，预测对齐后的文本嵌入 \(\hat e_t\)。
  - 对齐损失：\(\mathcal{L}_{sp}=\|\hat e_t-e_t\|_2\)，默认权重为 1。
  - 总训练损失还包括图像重建损失、VQ 重建损失、PatchGAN 对抗损失和 DINOv2 语义正则（REPA）损失，其余权重与 GigaTok 保持一致。
  - 关键点：文本监督只在训练阶段使用；推理阶段只保留图像前向流程，因此不需要外部文本和文本编码器。

- **训练数据构造**
  - ImageNet-1K 本身缺少图像描述，论文默认使用 Qwen2.5-VL-7B 自动生成每张图像 2–3 句的描述，构造图像-文本配对数据。
  - 文本嵌入离线提取，训练时通过 SPA 蒸馏到文本 token 中。

- **实现配置**
  - 分辨率默认 \(256\times256\)。
  - 256 token 配置：\(N_v=224\)、\(N_t=32\)；128 token 配置：\(N_v=96\)、\(N_t=32\)。
  - 重建训练：batch size 256，100 epochs；生成训练：batch size 2048，300 epochs；AdamW，学习率 \(1\times10^{-4}\)，权重衰减 \(1\times10^{-4}\)，余弦调度。
  - 生成框架：MaskGIT-UViT-L（约 287M 参数）与 LlamaGen（约 111M 参数）。

### 3. 实验设计：数据集、Benchmark 与对比方法

- **主要数据集与场景**
  - 训练与评估：ImageNet-1K 训练集训练，ImageNet-1K 验证集评估，分辨率 \(256\times256\)。
  - 任务：图像重建、类条件图像生成。
  - 额外泛化实验：在 COCO、AFHQ-Dog、AFHQ-Cat、AFHQ-Wild、FFHQ 验证集上做零样本重建评估。

- **Benchmark 指标**
  - 重建：rFID、LPIPS，部分对比含 PSNR。
  - 生成：gFID。
  - 表示能力：线性探测准确率（linear probing accuracy）。
  - 其他分析：文本 token 数量敏感性、文本编码器选择、captioner 质量敏感性、OOD rFID、文本-视觉注意力可视化。

- **对比方法**
  - 连续 token 建模：VAE、LDM、DiT、SiT、VA-VAE、LightningDiT 等。
  - 2D 离散 token 建模：VQGAN、MaskGIT、ViT-VQGAN、VIM、VAR、ImageFolder、LlamaGen 等。
  - 1D 离散 token 建模：TiTok、FlexTok、TexTok、GigaTok。
  -

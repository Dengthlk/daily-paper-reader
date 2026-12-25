---
title: "UVU: Improving Multimodal Understanding via Vision-Language Unified Autoregressive Paradigm"
title_zh: UVU：以视觉-语言统一自回归范式提升多模态理解
authors: "Kan, Zhehan, Jiang, Xinghua, Liu, Yanlin, Yang, Xiaochen, Wei, Zhixiang, Liu, Shifeng, Zhu, Yubo, Liao, Qingmin, Yang, Wenming, Li, Xin, Liu, Yinsong, Jiang, Deqiang, Sun, Xing"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kan_UVU_Improving_Multimodal_Understanding_via_Vision-Language_Unified_Autoregressive_Paradigm_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 在预训练中引入视觉监督重塑感知主干以提升细粒度视觉理解
tldr: 多模态大模型的细粒度视觉理解受限于稀疏的文本监督，已有视觉监督多在视觉表征已固定后的后训练阶段引入，只能起辅助约束作用。本文提出视觉-语言统一自回归范式UVU，利用像素级图像块与文本token共处同一高维空间的特点，在预训练阶段直接注入视觉监督以重塑感知主干。实验显示该范式显著提升细粒度多模态理解能力，说明感知能力需要在预训练阶段从根本上塑造。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 754, \"height\": 403}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 4167, \"height\": 2365}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 2419, \"height\": 1282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 2952, \"height\": 528}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 2241, \"height\": 1316}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 3284, \"height\": 814}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1408, \"height\": 610}]"
motivation: MLLM细粒度视觉理解受限于稀疏文本监督，后训练阶段引入的视觉监督作用有限。
method: 提出视觉-语言统一自回归范式，在预训练阶段直接以像素级图像块监督重塑视觉感知主干。
result: 在多项多模态理解基准上提升细粒度感知表现，验证早期视觉监督的有效性。
conclusion: 视觉监督应前移至预训练阶段，为构建更强感知能力的MLLM提供新范式。
---

## Abstract
Despite remarkable advancements in multimodal large language models (MLLMs), their fine-grained visual understanding is constrained by a primary reliance on sparse textual supervision. Existing efforts to introduce visual supervision typically do so during post-training, when visual representations have already been largely fixed, causing such signals to act mainly as auxiliary constraints rather than as a primary force for shaping perceptual features. In this paper, we aim to fundamentally reshape the model's perceptual backbone by incorporating vision supervision directly into the pre-training stage. We observe that pixel-level image patches and textual tokens naturally coexist in a shared, raw high-dimensional space characterized by an inherent input symmetry. Leveraging this insight, we propose UVU, a novel vision-language unified autoregressive framework that eschews vector quantization. It uniquely employs continuous visual encoding for lossless representation of visual inputs and proposes a large-scale iterative hierarchical clustering algorithm to construct a pixel-level visual codebook, thereby extending the vocabulary for unified supervision and enabling autoregressive generation of pixel-level image tokens alongside textual tokens. UVU effectively synergizes pixel-level visual perception with semantic-level visual understanding, internalizing visual reconstruction capabilities and unlocking the facilitative role of visual supervision in enhancing understanding in the pre-training stage. Extensive experiments across multiple tasks demonstrate that MLLMs are capable of achieving superior multimodal understanding performance under the supervised learning paradigm of UVU.

---

## 论文详细总结（自动生成）

## 一、核心问题与整体含义

- **研究动机**：多模态大语言模型（MLLM）的细粒度视觉理解仍主要依赖稀疏的文本监督，视觉表征多在文本主导的目标下学习，难以获得直接、细粒度的视觉感知信号。
- **现有做法的局限**：已有工作虽尝试引入视觉监督（视觉-文本对齐、重建视觉 tokenizer 特征、MIM、DiT 预测图像特征等），但大多在**后训练阶段**引入。此时视觉表征已在大规模预训练中基本定型，视觉监督只能作为辅助约束，难以从根本上重塑感知主干。
- **核心问题**：能否把显式视觉监督前移到**预训练阶段**，使其成为塑造视觉表征的主要力量，从而提升 MLLM 的细粒度多模态理解？
- **整体含义**：论文主张视觉监督不应只是后训练对齐的“补丁”，而应成为预训练阶段的核心监督信号；并提出一种不依赖向量量化（VQ）的视觉-语言统一自回归范式 **UVU**，试图统一像素级视觉感知与语义级视觉理解。

## 二、方法论

### 1. 核心思想

- 观察到**像素级图像块**与**文本 token**可共存于原始高维空间，具有“输入对称性”。
- 因此不采用传统 AR+VQ 的“输入离散化 + 外部视觉解码器”路线，而是：
  - 输入侧使用**连续视觉编码**，避免 VQ 离散化造成的信息损失；
  - 输出侧通过**像素级视觉码本**把图像块聚类中心作为扩展词表，让模型像生成文本 token 一样自回归生成像素级图像 token；
  - 将视觉重建能力**内化**到 MLLM 中，不依赖外部视觉 decoder。

### 2. 对 AR+VQ 问题的诊断

论文指出传统 AR+VQ 视觉监督存在三类问题：

1. **输入视觉特征离散化**导致信息损失，尤其影响高层语义细节；
2. **图像与文本损失梯度正交/冲突**：图像 token 位于低维 VQ 后空间，文本 token 位于高维语义空间，图像损失偏向低维重建，文本损失偏向高维语义一致性，导致优化路径冲突；
3. **依赖外部视觉解码器**，视觉重建能力外置，难以端到端学习。

作者用图像损失梯度与文本损失梯度的夹角量化冲突：

- 定义 \(\cos\theta = \frac{\nabla_i \cdot \nabla_t}{\|\nabla_i\|\|\nabla_t\|}\)；
- 实验观察到 AR+VQ 基线中夹角持续 \(\ge 90^\circ\)，而 UVU 保持在 \(90^\circ\) 以下，说明优化方向更协同。

### 3. 像素级视觉码本构建

- **码本单元**：将 \(32\times32\times3\) 图像块展平为 3072 维向量，码字维度为 3072。
- **码本规模**：最终构建 **200K** 码字；消融也测试 50K、100K、500K。
- **数据规模**：从 100 万张图像中裁剪约 **20 亿** 个 \(32\times32\times3\) 图像块。
- **质量指标**：
  - **PSC（Pixel Space Coverage）**：以各簇最大距离的最小值除以活跃簇数，衡量码本对自然图像流形的覆盖效率；
  - **PRP（Pixel Representation Precision）**：以最近码字重建的归一化 MSE 补数衡量表示精度；
  - 优化目标为 \(\max_C (\text{PSC}+\text{PRP})\)。
- **大规模迭代层次聚类算法**：
  - 对 3072 维特征加入**正弦位置编码**，弥补原始像素向量缺乏空间归纳偏置的问题；
  - 随机初始化 200K 聚类中心，分配样本到最近中心；
  - 在簇内按距离去重，保留唯一距离样本，进行初始 K-means；
  - 每轮采样约 2000 万图像块，统计簇样本数，过滤长尾簇（\(|S_k|<\delta\)）并缓存；
  - 对有效距离分布做层次采样，保证训练样本分布均匀；
  - 缓存样本累计到阈值 \(\alpha\) 后重新聚类更新中心，迭代至收敛；
  - 基于 Faiss 做分布式流式计算，支持增量优化和领域特定微调。
- **设计目的**：提高码本覆盖率和精度，同时支持直接使用、领域微调和持续增量优化。

### 4. 视觉-语言统一自回归框架

- **视觉编码**：使用 SigLIP-2 提取连续视觉特征，经投影层后与文本 embedding 序列拼接，不做 VQ 离散化。
- **语言骨干**：Qwen2.5-3B-Instruct。
- **统一自回归目标**：
  - 模型同时预测文本 token 和像素级图像 token；
  - 损失为 \(L = 0.5 \cdot L_{\text{image}} + L_{\text{text}}\)；
  - 图像 token 通过像素级码本索引回对应图像块，实现像素级重建。
- **长尾 token 采样**：
  - 统计 5 亿图像 token 频率，发现明显长尾分布，高频 token 多对应低自由度背景区域；
  - 以频率倒数作为采样概率 \(p_k = \frac{1/f_k}{\sum_j 1/f_j}\)，平衡不同图像 token 的学习概率；
  - 预训练阶段对每个 batch 做动态阈值采样，平衡图像与文本 token 数量；
  - SFT 阶段停止对图像 token 的损失监督，以更专注于指令理解。

## 三、实验设计

### 1. 训练数据与模型组件

- **训练数据总量**：约 **1.04 万亿 tokens**，覆盖纯文本、图文、图文交错三类数据。
- **数据来源**：LLaVA-OneVision、FineVision、Cauldron、Cambrian-7M 及专有数据集。
- **视觉编码器**：SigLIP2-so400m-patch16-naflex。
- **语言骨干**：Qwen2.5-3B-Instruct。
- **码本**：200K 码字，由 20 亿个 \(32\times32\times3\) 图像块聚类得到。
- **训练配置**：每 GPU batch size 为 1，序列长度 32K；AdamW，学习率 \(2\times10^{-5}\)，warmup ratio 0.01。

### 2. 评测 benchmark

论文在 12 个多模态理解基准上评测：

- SEED-Bench、VisuLogic、MMStar、MME；
- CVBench-2D、CVBench-3D、VLMBlind；
- RefCOCO、LISA-Grounding；
- ScienceQA、BLINK、HallusionBench。

### 3. 对比方法

主表对比了：

- Qwen2.5-VL 3B；
- GLM-4v 9B；
- InternVL2 2B；
- LLaVA-OV 7B；
- DeepSeek-VL 7B；
- ShareGPT4V 13B；
- LLaVA-v1.5 13B；
- UVU* 3B（同架构但无视觉监督）；
- UVU 3B（本文方法）。

### 4. 消融与定性实验

- **视觉监督方式消融**：无视觉监督、AR+VQ 视觉监督、UVU，比较 MMStar、RefCOCO、MMB。
- **码本大小消融**：50K、100K、200K、500K，比较 MMB、RefCOCO、PSC、PRP。
- **码本构建方法消融**：K-means、加位置编码、加迭代层次聚类，比较 PSC、PRP、RefCOCO、MMB。
- **梯度正交性分析**：比较图像损失与文本损失梯度夹角随训练步数的变化。
- **定性结果**：重建图像可视化、视觉注意力热图对比。

## 四、资源与算力

- 论文**未明确说明**使用的 GPU 型号、GPU 数量、训练时长或总 GPU 小时数。
- 文中仅给出部分训练配置：
  - 总训练 tokens 约 1.04 万亿；
  - 每 GPU batch size 为 1；
  - 序列长度 32K；
  - AdamW，学习率 \(2\times10^{-5}\)，warmup ratio 0.01；
  - 码本构建使用 20 亿图像块、每轮约 2000 万样本，并基于 Faiss 做分布式流式计算。
- 因此，无法从论文中直接评估其训练成本、推理延迟和复现所需算力规模；论文也未报告码本构建的耗时与硬件开销。

## 五、实验数量与充分性

- **实验组数概略**：
  - 1 个主实验表，覆盖 12 个 benchmark、约 9 个模型/变体；
  - 3 组消融实验：视觉监督方式、码本大小、码本构建方法；
  - 1 组梯度夹角分析；
  - 2 组定性分析：重建可视化、注意力热图。
- **充分性评价**：
  - 消融实验覆盖了论文最核心的三个设计点：视觉监督是否有效、码本规模、聚类算法组件，且使用相同训练数据和设置，内部对照较清晰；
  - UVU* 与 UVU 的同架构对照是最直接的因果证据，能较好说明视觉监督带来的增益；
  - 但实验覆盖仍偏中等：仅验证 3B 规模模型，未验证更大模型上的可扩展性；未系统评估图像生成质量、重建指标、推理延迟和训练成本；未报告多次运行的方差或统计显著性；也未做“预训练阶段引入 vs 后训练阶段引入”的直接对照。
- **公平性评价**：
  - 消融实验内部设置一致，较为公平；
  - 主表与不同参数规模、不同训练数据、不同训练预算的模型比较，不能视为严格控制变量的公平比较；
  - 论文结论中“surpasses SOTA”表述偏强。实际主表中 UVU 在 RefCOCO、LISA、CVBench-3D、MME、BLINK、HallusionBench 等感知/定位相关任务上优势明显，但在 SEED-Bench、MMStar、ScienceQA 等任务上并非全面最优，部分仍低于 LLaVA-OV、GLM-4v 或 InternVL2。

## 六、主要结论与发现

- **视觉监督前移到预训练阶段有效**：UVU 相比同架构无视觉监督版本 UVU*，在多数 benchmark 上均有提升，尤其在 RefCOCO、LISA、CVBench、BLINK、HallusionBench 等强调细粒度视觉感知的任务上提升明显。
- **AR+VQ 视觉监督会损害理解性能**：表 1 中 AR+VQ 相比无视觉监督明显下降，说明传统离散 VQ 监督与文本监督存在冲突；UVU 则反向提升。
- **梯度冲突得到缓解**：UVU 的图像/文本损失梯度夹角保持在 \(90^\circ\) 以下，而 AR+VQ 持续超过 \(90^\circ\)，支持“高维空间统一可减少优化冲突”的解释。
- **码本越大，细粒度表示与下游性能总体越好**：50K→200K 时 PRP、MMB、RefCOCO 持续提升；200K 与 500K 收益接近，故选择 200K 平衡质量与效率。
- **聚类算法组件均有效**：位置编码和迭代层次聚类显著提升 PSC、PRP 及下游性能。
- **重建能力可内化**：UVU 不依赖外部视觉 decoder 即可在训练过程中重建视觉细节；注意力热图也更集中于语义相关区域。
- **

- **重建能力可内化**：UVU 不依赖外部视觉 decoder 即可在训练过程中重建视觉细节；注意力热图也更集中于语义相关区域。
- **长尾图像 token 的处理被认为是必要的工程环节**：论文统计显示图像 token 频率高度偏斜，高频 token 多落在低自由度背景区域，若不做频率平衡采样，模型容易偏向易预测的背景块而忽略稀有但信息量高的前景细节；该设计虽未被单独列为消融项，但构成了其训练流程的重要组成。
- **SFT 阶段关闭图像 token 监督**：这一选择暗示作者认为像素级重建目标主要服务于表征塑造，而非最终对话能力；进入指令微调后若继续施加图像损失，可能与指令跟随目标产生新的权衡。

## 七、局限性、风险与未解问题

- **规模验证不足**：仅在 3B 参数、单一语言骨干（Qwen2.5-3B-Instruct）和单一视觉编码器（SigLIP-2）上验证，未展示随模型规模、数据规模扩大时视觉监督收益是否持续、是否会被更强语言先验稀释。
- **未直接验证“预训练 vs 后训练”的核心主张**：论文的立论是“视觉监督应前移到预训练阶段”，但实验中没有设置“相同视觉监督放在后训练阶段”的对照臂，因此“前移优于后移”这一关键因果论断目前更多依赖文献推理与间接证据（UVU 优于 UVU*、AR+VQ 劣于 UVU*），而非直接的受控比较。
- **码本构建成本与可复现性**：200K 码字、20 亿图像块、3072 维聚类，依赖 Faiss 分布式流式计算，论文未报告耗时、硬件与内存开销；同时 3072 维码字的存储与检索开销、推理时图像 token 解码的延迟均未量化，复现门槛较高。
- **重建质量缺乏定量评估**：定性可视化展示了重建效果，但没有给出 PSNR/SSIM/LPIPS 等重建指标，也没有与外部视觉 decoder（如 VQ-GAN、扩散解码器）做定量对比，因此“重建能力内化”的强度难以精确衡量。
- **评测覆盖的结构性偏差**：所选取的 12 个 benchmark 中感知、定位、幻觉类任务占比偏高，与论文主张的“细粒度视觉感知”高度一致，容易放大方法的相对优势；而知识密集型、推理密集型任务（如 ScienceQA、MMStar）上优势并不稳定，存在“选择性呈现”的风险。
- **统计严谨性**：未报告多次运行的均值/方差、置信区间或显著性检验；消融实验多为单点结果，码本大小在 200K 与 500K 之间“收益接近”的判断缺少误差条支撑。
- **长尾采样的副作用未讨论**：频率倒数采样会显著提升稀有 token 权重，可能引入对噪声块、压缩伪影块的过拟合，也可能改变生成分布的自然性；论文未分析该采样策略对训练稳定性与下游任务的具体贡献。
- **安全性/偏差风险**：像素级码本从大规模网络图像聚类而来，可能继承数据中的分布偏差；论文未讨论生成或重建内容可能带来的隐私与偏差问题。

## 八、对领域的影响与启示

- **范式层面的启示**：论文把“视觉监督的位置”而非“视觉监督的形式”作为核心变量，提示多模态预训练的一个可能方向——将感知信号作为预训练主目标之一，而不是后训练的对齐补丁。这一视角对“理解与生成统一”的路线具有方法论价值。
- **工程层面的启示**：像素级码本 + 无 VQ 输入编码的组合，提供了一条绕开离散化信息损失的可行路径；用梯度夹角量化多任务冲突，是一种轻量且可复用的诊断工具，可推广到其他多目标预训练场景。
- **对统一模型的启示**：UVU 展示了“理解与重建共享同一自回归目标、且重建在 SFT 阶段可关闭”的灵活性，为后续按阶段调整监督组合提供了参考。
- **待推进方向**：直接做“预训练监督 vs 后训练监督”的受控对照；在 7B/更大规模上验证可扩展性；引入重建定量指标与推理开销报告；探索码本与视觉编码器的端到端联合优化，而非两阶段分离构建。

## 九、总体评价

- **贡献定位**：论文的核心贡献不在于提出全新的架构组件，而在于提出并系统化了一个论点——显式视觉监督应作为预训练阶段的主要监督力量，并给出了一个自洽、可落地的实现方案（连续视觉输入 + 像素级码本自回归输出 + 长尾 token 平衡采样 + 迭代层次聚类码本）。
- **证据强度**：内部对照（UVU* vs UVU vs AR+VQ）清晰有力，梯度夹角分析为机制解释提供了可量化支撑；但核心因果主张缺少直接对照实验，外部比较也非严格控制变量，因此结论的普适性仍需更多验证。
- **表述审慎度**：论文“surpasses SOTA”一类表述强于实际证据，实际结果呈现为“在感知/定位类任务上显著领先、在知识与推理类任务上互有胜负”的格局，读者应据此解读。
- **可复现性**：训练配置给出较完整（tokens 量、序列长度、优化器、学习率），但算力规模、码本构建耗时、硬件型号均缺失，完整复现难度较高。
- **综合判断**：这是一篇观点鲜明、方法设计有巧思、内部对照较扎实的工作，其最大价值在于提出了一个值得被后续工作直接检验的研究问题（视觉监督应放在哪个阶段），而非已经给出该问题的最终答案。

（完）

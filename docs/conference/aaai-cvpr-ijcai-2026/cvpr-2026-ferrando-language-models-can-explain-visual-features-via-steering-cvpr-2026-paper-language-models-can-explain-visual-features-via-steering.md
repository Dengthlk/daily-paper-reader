---
title: Language Models Can Explain Visual Features via Steering
title_zh: 语言模型可通过特征引导解释视觉特征
authors: "Ferrando, Javier, Lopez-Cuena, Enrique, Martin-Torres, Pablo Agustin, Hinjos, Daniel, Arias-Duart, Anna, Garcia-Gasulla, Dario"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ferrando_Language_Models_Can_Explain_Visual_Features_via_Steering_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 通过因果干预操纵视觉编码器中的SAE特征并诱发语言模型解释
tldr: 该文针对稀疏自编码器发现的视觉特征难以自动解释的问题，指出基于最高激活样本的相关性解释存在局限。作者利用视觉-语言模型的结构，在输入空白图像后对视觉编码器中的单个SAE特征进行因果引导干预，再让语言模型描述其看到的视觉概念。结果表明这种因果干预式解释具有良好可扩展性，可作为样本相关性解释的互补新轴，为多模态模型机制可解释性提供了工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 4500, \"height\": 4500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 834, \"height\": 468}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 2548, \"height\": 1404}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 1120, \"height\": 516}]"
motivation: 稀疏自编码器发现的视觉特征数量庞大，却缺乏无需人工介入的可扩展解释方法。
method: 在视觉编码器中因果引导单个SAE特征，并让语言模型描述其看到的视觉概念。
result: 实验表明因果引导式解释可扩展且有效，能补充基于激活样本的相关性解释。
conclusion: 为视觉-语言模型的机制可解释性提供了因果干预这一新维度。
---

## Abstract
Sparse Autoencoders uncover thousands of features in vision models, yet explaining these features without requiring human intervention remains an open challenge. While previous work has proposed generating correlation-based explanations based on top activating input examples, we present a fundamentally different alternative based on causal interventions. We leverage the structure of Vision-Language Models and steer individual SAE features in the vision encoder after providing an empty image. Then, we prompt the language model to explain what it "sees", effectively eliciting the visual concept represented by each feature. Results show that Steering offers an scalable alternative that complements traditional approaches based on input examples, serving as a new axis for automated interpretability in vision models. Moreover, the quality of explanations improves consistently with the scale of the language model, highlighting our method as a promising direction for future research. Finally, we propose Steering-informed Top-k, a hybrid approach that combines the strengths of causal interventions and input-based approaches to achieve state-of-the-art explanation quality without additional computational cost.

---

## 论文详细总结（自动生成）

# 论文总结：Language Models Can Explain Visual Features via Steering

## 1. 核心问题与整体含义

- **研究动机**：稀疏自编码器（SAE）已能在大规模视觉模型中揭示成千上万个可解释特征，但当特征数量达到数千量级时，逐一人工解释不可行，自动化可解释性成为瓶颈。
- **现有方法的局限**：此前主流做法是"基于输入"的相关性解释——先找出对某特征激活最强的 top-k 图像，再让解释器模型总结这些图像的共同模式。该路线存在三方面问题：
  - 高度依赖预先定义的评估图像集；
  - 本质上是**相关性**而非**因果性**的，容易把共现上下文误当作特征本身（论文称之为"contextual bias"）；
  - 计算成本较高。
- **整体含义**：论文提出一条全新的"输出中心/因果干预"解释轴——利用视觉-语言模型（VLM）的结构，直接对视觉编码器中的单个 SAE 特征做**引导（steering）干预**，再让语言模型描述它"看到"了什么。该工作为视觉模型自动化可解释性提供了与样本相关性方法互补的新维度，并展示了随语言模型规模扩大而持续提升的前景。

## 2. 方法论

### 2.1 基础工具：TopK SAE
- 使用 TopK SAE 将模型表示 $z \in \mathbb{R}^d$ 映射到高维稀疏潜空间 $\mathbb{R}^{d_{SAE}}$，编码器为 $f(z)=\mathrm{TopK}(zW_{enc}+b_{enc})$，解码器为 $SAE(z)=f(z)W_{dec}+b_{dec}$。
- 论文将"SAE 特征"定义为解码字典 $W_{dec}$ 中的一行向量（即表示空间中的一个方向）。在 ImageNet 上训练，$d_{SAE}=8192$。

### 2.2 传统 Top-k 解释（基线）
- 对每张图提取残差流表示，计算每个 SAE 维度在所有位置上的聚合激活分数（通常取均值），选出激活最高的 top-k 图像 $T_i^k$。
- 让解释器模型在提示 $P$ 与 top-k 图像条件下生成解释 $e_i \sim m_{exp}(e \mid P, T_i^k)$。
- 论文还探索两种强调激活区域的变体：**Masks**（遮挡非激活 patch）和 **Heatmaps**（叠加激活热力图）。

### 2.3 本文方法一：Steering 解释
- **核心思想**：给模型输入一张信息为空的**白色图像** $\tilde{I}$，在视觉编码器第 $l$ 层所有位置上加上该特征的解码向量，用 do-算子形式化表示为：
  $$e_i \sim m_{exp}\big(e \mid P, \tilde{I}, do(m_{sub}^l(\tilde{I}) \leftarrow m_{sub}^l(\tilde{I}) + \alpha W_{dec}[i,:])\big)$$
  其中 $\alpha$ 为干预强度系数（在 500 个特征的验证集上选取）。
- **优势**：无需任何评估图像集，仅需一次前向传播，天然可扩展；因输入为空图，模型只能依据注入的特征方向作答，从而避免上下文共现偏差。
- 论文也试验了黑图、随机噪声等其他空图形式，结果相近。

### 2.4 本文方法二：Steering-informed Top-k（混合方法）
- 将上述因果干预与 top-k 图像条件结合：
  $$e_i \sim m_{exp}\big(e \mid P, T_i^k, do(m_{sub}^l(T_i^k) \leftarrow m_{sub}^l(T_i^k) + \alpha W_{dec}[i,:])\big)$$
- 直觉是：top-k 图像把解释器聚焦到显著概念上，因果干预则注入特征本身的方向信号，二者互补且不增加额外计算开销。

## 3. 实验设计

- **被测模型/编码器**：
  - Gemma 3 的 SigLIP 编码器（400M 参数，896×896 输入，4096 token），在中间层和 3/4 深度层分别训练 SAE；
  - InternVL3-14B 的 InternViT-300M-448px-V2.5 编码器（448×448，256 token），在中间层训练 SAE。
- **数据集**：SAE 在 ImageNet 上训练；解释质量评估使用 50k 张 ImageNet 测试集（与提取解释所用的图像分离，避免数据泄露）。
- **评估指标（四项互补）**：
  1. **IoU Score**：用 SAM 2 依据解释文本生成分割掩码，与特征真实激活掩码计算 IoU；
  2. **CLIP Score**：解释文本嵌入与掩码后 top-k 图像 CLIP 嵌入的余弦相似度；
  3. **Synthetic Activation Score**：用 Stable Diffusion 3.5 Medium 依据解释生成 N 张正样本图像，计算平均特征激活分数；
  4. **AUROC**：上述合成正样本与随机测试集负样本的激活分数排序可分性。
- **对比方法**：Steering、Top-k（Masks/Heatmaps 两种变体）、Steering-informed Top-k；并加入随机范数匹配向量与置换方向作为对照基线。
- **额外实验**：
  - 语言模型规模缩放实验（Gemma 3 的 4B / 12B / 27B）；
  - 评估集规模缩放实验（1k / 5k / 15k / 35k / 50k）；
  - Top-k 与 Steering 解释语义相似度与解释质量的关系分析；
  - 上下文偏差量化（用 Gemma 3 27B 将解释分类为 background / animal / other）；
  - SAE 特征空间 UMAP 可视化与 k-means 聚类（k=30）、基于排名的解释优选、DinoV2 特有特征（深度、透视）检索。

## 4. 资源与算力

- 正文**未明确给出** GPU 型号、数量、训练时长等算力细节（仅在附录 A 提及 SAE 训练细节，但提取文本中未包含具体数值）。
- 可推断的计算开销信息：SAE 潜空间维度 8192、在 ImageNet 上训练；Steering 每次解释仅需一次前向传播，作者强调其"无需额外计算成本"；混合方法相对 Top-k 不增加额外计算。具体硬件与时长无法从给定文本确认。

## 5. 实验数量与充分性

- **实验规模**：覆盖 2 个 VLM、3 个 SAE 层位置（Gemma 中间层/后层、InternVL3 中间层）、2 种视觉强调方式（Masks/Heatmaps）、4 项评估指标、3 种解释方法 + 2 类随机对照基线；另有 LM 规模（3 档）、评估集规模（5 档）等消融式实验，以及语义空间聚类与跨模型特征检索等分析性实验，整体组数较多。
- **客观性与公平性**：
  - 评估集与解释提取集分离，避免泄露；
  - 采用两两统计显著性检验（p<0.05），并以随机范数匹配向量和置换方向作为因果性对照，设计较严谨；
  - 混合方法与基线使用相同提示以保持一致性。
- **充分性**：对核心主张（因果解释有效性、可扩展性、互补性、抗上下文偏差）均有对应实验支撑，实验设计较为充分；但部分分析（如上下文偏差分类、DinoV2 特征检索）依赖单一模型（Gemma 3 27B）或为定性/anecdotal 证据。

## 6. 主要结论与发现

- **Steering 单独使用**：在 IoU 指标上具竞争力（尤其在后层 SAE），但在 AUROC、合成激活分数、CLIP 分数上明显落后于 Top-k；其解释确实来自特征本身而非随机性（随机/置换对照显著更差）。
- **Steering 是有效的质量信号**：Top-k 解释与 Steering 解释的语义相似度越高，Top-k 解释的质量（归一化合成激活、AUROC）越高，可作为一种筛选/验证机制。
- **抗上下文偏差**：在 IoU 差异最大的 300 个特征中，Top-k 常把背景特征误归因为"动物"（Heatmaps 下达 47.7%），而 Steering 能正确识别背景类解释；混合方法把该误归因率降到约 38.6%。
- **可扩展性**：解释质量随语言模型规模（4B→12B→27B）单调提升，提示随 LM 能力增强，Steering 解释将更精确。
- **混合方法最优**：Steering-informed Top-k 在所有模型、所有层、所有指标上均取得最佳成绩，并克服了单纯扩大评估数据集带来的收益递减（15k 之后趋于饱和）。
- **揭示低层特征**：Steering 更常被选中用于低层/感知类特征（如纹理、重复图案），并在 SigLIP SAE 中发现了此前被认为 DinoV2 独有的深度与透视特征。

## 7. 优点

- **范式创新**：把 LLM 领域的"输出中心/因果"解释思想系统性地迁移到视觉 SAE，提出与相关性方法正交的新解释轴。
- **高效可扩展**：Steering 无需评估图像集、仅一次前向传播；混合方法在保持与 Top-k 相同计算开销下提升质量。
- **评估体系扎实**：四项互补指标（IoU、CLIP、合成激活、AUROC），合成图像评估用扩散模型生成正负样本，设计有创新性。
- **对照严谨**：随机范数匹配向量、置换方向、统计显著性检验，有效排除伪解释。
- **发现丰富**：揭示上下文偏差、LM 规模缩放规律、混合方法克服数据收益递减、跨模型特征对齐（DinoV2 深度/透视）等多项可复用的洞见。
- **开源**：提供代码库（vision-interp）。

## 8. 不足与局限

- **Steering 单方法性能有限**：在 AUROC、合成激活、CLIP 等指标上显著落后于 Top-k，实际使用中需依赖与 Top-k 的混合，因果解释的"独立可用性"受限。
- **算力信息缺失**：正文未报告训练 SAE 的 GPU 型号/数量/时长，难以评估复现成本与可扩展性的量化边界。
- **评估依赖模型与工具链**：IoU 依赖 SAM 2 分割、合成评估依赖 SD 3.5、语义相似度依赖句向量模型，评估结果可能受这些外部组件偏差影响。
- **上下文偏差量化较窄**：仅以"background→animal"一类错归因做人工/LLM 分类统计，未覆盖更广泛的偏差类型。
- **跨模型证据偏定性**：DinoV2 特有特征的发现被作者自述为"anecdotal"；语义空间分析仅基于 Gemma 3 中间层 SAE。
- **特征定义假设**：将特征视为解码字典中的方向（单向量干预），对多方向/非线性特征的表征能力有限；$\alpha$ 系数需在验证集上单独选取。
- **域局限**：SAE 仅在 ImageNet 上训练，对更开放域、视频、多模态任务上的泛化未做验证。
- **提示词敏感性**：Steering 效果可能依赖提示设计（提示见附录 G），不同提示的鲁棒性未系统考察。
- **未探索训练式自解释**：作者在相关工作中指出可训练模型更好"verbalize"内部表示，但本文未开展该方向的实验。

（完）

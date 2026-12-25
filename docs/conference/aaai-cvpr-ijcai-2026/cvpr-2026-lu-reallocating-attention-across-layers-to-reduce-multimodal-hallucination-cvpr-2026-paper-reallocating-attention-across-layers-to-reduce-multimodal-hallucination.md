---
title: Reallocating Attention Across Layers to Reduce Multimodal Hallucination
title_zh: 跨层重分配注意力以减少多模态幻觉
authors: "Lu, Haolang, Chu, Bolun, Fu, WeiYe, Nan, Guoshun, Liu, Junning, Pan, Minghui, Li, Qiankun, Yu, Yi, Wang, Hua, Wang, Kun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Reallocating_Attention_Across_Layers_to_Reduce_Multimodal_Hallucination_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 通过跨层注意力分配分析与头重缩放减少多模态幻觉
tldr: 该文针对多模态大推理模型中的幻觉问题，指出其不仅源于视觉定位不足，还来自感知与推理在层间的注意力分配失衡。作者分析浅层感知偏置与深层推理漂移两种失败模式，并提出功能头识别与类别条件重缩放插件，无需训练即可重平衡各层贡献。实验表明该方法能改善推理一致性和幻觉表现，为从注意力分配机制理解并缓解幻觉提供可解释路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 486, \"height\": 291}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 482, \"height\": 497}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1482, \"height\": 198}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1235, \"height\": 1103}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 1232, \"height\": 1115}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 486, \"height\": 285}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 483, \"height\": 291}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 486, \"height\": 276}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 506, \"height\": 488}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 848, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 848, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 848, \"height\": 848}]"
motivation: 多模态大推理模型的幻觉与层间注意力在感知和推理功能上的分配失衡密切相关。
method: 分析浅层感知偏置与深层推理漂移，提出功能头识别和类别条件重缩放的无训练插件。
result: 该方法重平衡各层注意力贡献，提升推理一致性并减少多模态幻觉。
conclusion: 说明注意力跨层功能对齐是理解和缓解多模态幻觉的重要机制抓手。
---

## Abstract
Multimodal large reasoning models (MLRMs) often suffer from hallucinations that stem not only from insufficient visual grounding but also from imbalanced allocation between perception and reasoning processes. Building upon recent interpretability findings suggesting a staged division of attention across layers, we analyze how this functional misalignment leads to two complementary failure modes: perceptual bias in shallow layers and reasoning drift in deeper layers. To alleviate these issues, we propose Functional Head Identification and Class-Conditioned Rescaling, a lightweight, training-free plugin that identifies perception- and reasoning-oriented heads and adaptively rebalances their layerwise contributions. Our method improves reasoning consistency and visual faithfulness without retraining or any architectural modification. Evaluations across three representative MLRMs and five multimodal reasoning benchmarks show an average 4.2 percentage-point gain, with less than 1% additional computation and only 9% baseline latency. Beyond empirical improvements, our study provides an interpretable perspective on regulating cross-layer functional dynamics to enhance the reliability of multimodal reasoning.

---

## 论文详细总结（自动生成）

# 论文总结：Reallocating Attention Across Layers to Reduce Multimodal Hallucination

## 1. 核心问题与整体含义

- **研究背景**：多模态大推理模型（MLRMs）在视觉-语言推理中仍频繁产生幻觉，表现为结论与视觉证据冲突，或与自身推理链矛盾。
- **核心问题**：现有研究多将幻觉归因于“视觉信息利用不足”，但本文认为幻觉还源于**感知与推理过程在层间的注意力分配失衡**。
- **整体含义**：论文从可解释性角度提出，MLRM 的注意力存在“分层分工”：浅层偏向视觉感知，深层偏向文本推理。若这种分工被破坏，会出现两类互补失败：
  - **感知偏置（Perceptual Bias）**：浅层对视觉 token 的注意力弥散，关键证据被稀释；
  - **推理漂移（Reasoning Drift）**：深层注意力未能保持中间推理步骤，导致结论偏离前提。
- **目标**：在不重训练、不修改架构的前提下，识别并增强具有感知或推理功能倾向的注意力头，重新平衡跨层贡献，从而减少多模态幻觉。

## 2. 方法论

### 核心思想

- 采用**最小编辑原则**：只对注意力头的输出进行轻量级重缩放，不改变注意力权重计算和模型结构。
- 将方法拆为两步：
  1. **Functional Head Identification（功能头识别）**：识别浅层感知头和深层推理头；
  2. **Class-Conditioned Rescaling（类别条件重缩放）**：对两类头分别施加放大增益。

### 关键技术细节

- **模态注意力比例**：对每个层 ℓ、头 h，计算其注意力分配到视觉 token 集合 \(T_v\) 的比例 \(S_v^{(ℓ)}(h)\)；文本比例为 \(S_t=1-S_v\)。
- **层边界与阈值筛选**：
  - 设感知层边界 \(\ell_{perc}\) 和推理层边界 \(\ell_{reas}\)；
  - 设视觉注意力比例阈值 \(\tau_{perc}\) 和 \(\tau_{reas}\)，且 \(\tau_{reas}<\tau_{perc}\)；
  - 感知头集合：\(\ell \le \ell_{perc}\) 且 \(S_v^{(ℓ)}(h)\ge \tau_{perc}\)；
  - 推理头集合：\(\ell \ge \ell_{reas}\) 且 \(S_v^{(ℓ)}(h)\le \tau_{reas}\)；
  - 其余头不标注、不干预。
- **重缩放方式**：
  - 对感知头施加增益 \(g_{perc}\ge1\)，对推理头施加增益 \(g_{reas}\ge1\)，其他头增益为 1；
  - 在每个注意力头的输出 \(O^{(h,\ell)}\) 计算后、输出投影前乘以对应增益，再拼接并投影：
    \[
    Y^{(ℓ)}_{out}=\mathrm{Concat}(g^{(1,\ell)}O^{(1,\ell)},\dots,g^{(H,\ell)}O^{(H,\ell)})W_O^{(ℓ)}
    \]
  - 缩放后的输出替换原层输出进入残差路径，从而影响后续层表示。
- **默认配置**：论文最终采用 \(\ell_{perc}=7\)、\(\ell_{reas}=3\)；图 5 默认设置为 \(g_{reas}=1.30\)、\(\tau_{reas}=0.01\)、\(g_{perc}=1.16\)、\(\tau_{perc}=0.22\)。
- **理论解释**：论文将幻觉强度概念化为感知偏差与推理偏差的加权和，方法通过增强功能头来降低两类偏差的跨层累积。但公式中的“理想特征/理想推理链”是概念性定义，实际不可直接计算。

## 3. 实验设计

- **模型**：3 个代表性 MLRM：
  - Kimi-VL A3B-Thinking；
  - Ocean-R1 7B-Instruct；
  - R1-Onevision 7B。
- **数据集/基准**：5 个多模态推理 benchmark，覆盖三类任务：
  - 数学推理：MathVista mini、MathVision mini；
  - 视觉推理：HallusionBench；
  - 多模态整合：MMStar、SEED-Bench。
- **评价指标**：Accuracy 和 F1。
- **对比方法**：
  - Vanilla 原始模型；
  - VCD：视觉对比解码；
  - AGLA：全局/局部注意力融合；
  - CGD：CLIP 引导解码；
  - 本文方法（Ours）。
- **额外分析**：
  - 感知头/推理头单独增强的消融；
  - 层边界 \((\ell_{perc},\ell_{reas})\) 扫描；
  - 增益 \((g_{perc},g_{reas})\) 与阈值 \((\tau_{perc},\tau_{reas})\) 敏感性分析；
  - 推理效率对比；
  - 人工检查 200 个幻觉案例，统计感知偏置、推理漂移及共现比例。

## 4. 资源与算力

- 文中明确提到：
  - Ocean-R1 实验使用 **24 核 Xeon CPU + A40 GPU**；
  - R1-Onevision 和 Kimi-VL 实验使用 **16 核 Xeon CPU + A800 GPU**。
- **未明确说明**：GPU 数量、总训练时长、完整实验运行总时长。由于方法为 training-free 插件，不需要训练，但推理评测的完整算力消耗未详细报告。
- 效率测量中，HallusionBench 200 个样本上 vanilla 平均约 101 秒，本文方法约 103 秒；基线方法总推理时间为 1.2×–6.6×。

## 5. 实验数量与充分性

- **主实验规模**：3 个模型 × 5 个 benchmark × 5 种方法（Vanilla、VCD、AGLA、CGD、Ours），构成主结果表。
- **消融实验**：对 3 个模型分别做“w/o reasoning”和“w/o perception”消融，覆盖 5 个 benchmark。
- **参数分析**：
  - 识别阶段评估超过 150 组边界配置；
  - 重缩放阶段评估超过 24 种缩放策略；
  - 图 4 展示层边界扫描；
  - 图 5 展示增益和比例阈值的影响及被选头数量。
- **案例与效率分析**：人工检查 200 个幻觉案例；效率对比使用 HallusionBench 200 个样本。
- **充分性评价**：
  - 优点：多模型、多任务、多基线，包含消融、敏感性、效率和案例分析，整体较完整。
  - 局限：部分 benchmark 为 mini 版本，样本量有限；未报告统计显著性检验；超参数默认值来自实验选择，可能存在 benchmark 适配风险；模型数量仍有限，跨架构泛化性需进一步验证。

## 6. 主要结论与发现

- 本文方法在 5 个 benchmark、3 个 MLRM 上平均提升约 **4.2 个百分点**，在最困难任务上最高提升约 7%。
- 方法在近 95% 的任务设置中取得最佳结果，且能同时改善数学推理和视觉推理，而非只在单一能力上取舍。
- **感知与推理联合优化优于单边增强**：单独增强感知头或推理头效果任务偏斜，二者结合在部分设置中产生非加性收益。
- 不同模型对感知/推理的依赖不同，说明需要模型特定的平衡。
- 层边界表现为**任务依赖的过渡带**而非单一清晰切分；浅层和中深层均可能存在推理相关模块，但深层推理对交互和任务类型更敏感。
- 比例阈值控制干预稀疏性：约选择 50–150 个头（约全部头的 6.4%）时效果较好；选择过多头会稀释功能头贡献并导致性能下降。
- 增益总体呈温和放大最优；过强或不当放大可能引入噪声。
- 方法额外计算开销低于 1%，延迟增加很小，具备 plug-and-play 部署潜力。

## 7. 优点

- **训练-free、即插即用**：无需重训练、无需架构修改，适合已有 MLRM 部署。
- **可解释性强**：将幻觉拆解为浅层感知偏置和深层推理漂移，并通过功能头识别建立可解释干预路径。
- **双阶段联合调控**：同时增强感知头和推理头，避免只“补偿视觉”或只“强化推理”的片面做法。
- **实验覆盖较广**：3 个模型、5 个 benchmark、3 类任务、4 个基线，并辅以消融、边界扫描、阈值/增益分析和效率分析。
- **效率优势明显**：与 VCD、CGD、AGLA 等推理时方法相比，额外开销极小。
- **分析较细致**：提供 200 个幻觉案例统计、150+ 边界配置和 24 种缩放策略评估，增强了方法动机和经验支撑。

## 8. 不足与局限

- **超参数依赖**：层边界、比例阈值和增益需按模型/任务选择；默认配置虽在较宽范围内稳定，但仍存在调参和 benchmark 过拟合风险。
- **理论指标不可直接优化**：感知偏差和推理偏差中的“理想视觉特征/理想推理链”是概念变量，实际方法并非直接最小化该目标。
- **模型与数据覆盖有限**：仅 3 个 MLRM、5 个 benchmark，且部分为 mini 版本；对更多架构、更大规模模型和真实开放场景的泛化性尚不充分。
- **统计严谨性不足**：未报告显著性检验、置信区间细节或多次运行的完整统计；部分结果波动较大。
- **存在反例和任务依赖**：例如 R1-Onevision 的 MathVision mini 上单组增强出现下降，Ocean-R1 的 MMStar 上仅增强推理也出现负收益，说明方法效果并非普遍稳定。
- **干预策略较简单**：仅使用全局增益放大功能头，未对错误功能头进行抑制，也未考虑样本自适应增益；可能放大噪声头或错误推理路径。
- **人工案例分析规模有限**：200 个案例的统计只能提供趋势性证据，不能完全代表所有幻觉类型。
- **资源报告不完整**：未说明 GPU 数量、完整推理总时长和训练/评测总成本；效率测量仅基于 200 个样本。

（完）

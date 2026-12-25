---
title: "Hi-Lo Prune: Look at What You'll Lose before Pruning with Hierarchical Token Selection"
title_zh: Hi-Lo Prune：剪枝前先看会损失什么的分层 token 选择方法
authors: "Sun, Zixun, Dong, Yubo, Fan, Hehe, Yang, Yi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_Hi-Lo_Prune_Look_at_What_Youll_Lose_before_Pruning_with_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 多模态大模型中基于损失评估的免训练分层视觉 token 剪枝
tldr: 多模态大模型处理长视觉 token 序列代价高昂，现有在视觉编码器后丢弃或在 LLM 前几层剪枝的做法会丢失信息并损害下游推理。本文提出免训练的 Hi-Lo Prune，遵循先看会损失什么再剪枝的原则，通过分层 token 选择在移除前评估每个视觉 token 的贡献。实验表明该方法在大幅削减视觉 token 的同时更好保持了下游推理性能。这为视觉 token 压缩中的精度损失控制提供了新方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 6268, \"height\": 2027}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 2934, \"height\": 949}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 2934, \"height\": 947}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 900, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 454, \"height\": 982}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 940, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1405, \"height\": 222}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 581, \"height\": 387}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 434, \"height\": 1504}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1184, \"height\": 1075}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 7716, \"height\": 6109}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 7706, \"height\": 6109}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 361, \"height\": 334}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 292, \"height\": 415}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 672, \"height\": 1008}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 672, \"height\": 1008}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 672, \"height\": 1008}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 672, \"height\": 1008}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 672, \"height\": 1008}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-hi-lo-prune-look-at-what-youll-lose-before-pruning-with-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 672, \"height\": 1008}]"
motivation: 现有视觉 token 剪枝直接丢弃信息，容易造成多模态大模型下游推理性能明显下降。
method: 提出免训练的 Hi-Lo Prune，通过分层 token 选择在剪除前先估计每个视觉 token 的损失。
result: 实验显示该方法在显著压缩视觉 token 数量的同时更好保持下游推理精度，优于直接丢弃策略。
conclusion: 说明剪枝前做损失预估是缓解视觉 token 削减精度退化的有效原则。
---

## Abstract
Multimodal Large Language Models (MLLMs) have achieved remarkable progress in vision-language understanding, yet processing long visual token sequences remains computationally expensive. Existing approaches mitigate this cost by reducing image tokens, either by discarding them after the visual encoder or by pruning them in the early Transformer layers of the LLM. While these strategies improve efficiency, they inevitably discard informative visual content and risk degrading downstream reasoning performance. To address this challenge, we introduce Hi-Lo Prune, a training-free pruning strategy that is built on a simple principle: look at what you will lose before you remove it. Instead of directly dropping tokens, Hi-Lo Prune first identifies which tokens are safe to prune through a coarse-to-fine selection process, and then encourages the model to absorb their information before pruning occurs. Specifically, the framework consists of three stages: (1) Hierarchical Pruning Token Selection. After visual encoding, we apply a coarse-to-fine process that identifies tokens to retain and selects a critical set of pruning candidates from redundant ones. (2) Attention-Guided Candidate Token Merge. Before removing selected tokens, an attention mechanism is applied to the early LLM layers, which explicitly transfers information from these candidates to the retained tokens. (3) Low-informative Candidate Token Removal. At a designated Transformer layer, the pruned tokens are removed, reducing computation for all subsequent layers. This design enables aggressive early-layer pruning while preserving critical visual cues. Experiments on Qwen2-VL, Qwen2.5-VL, and Qwen3-VL demonstrate that Hi-Lo Prune consistently outperforms existing pruning methods across multiple benchmarks, achieving strong performance even under high pruning ratios without any fine-tuning.

---

## 论文详细总结（自动生成）

# Hi-Lo Prune 论文结构化总结

## 1. 核心问题与研究背景

- **问题根源**：多模态大模型（MLLM）处理高分辨率图像或长视频时会产生数以万计的视觉 token，Transformer 的二次复杂度带来极高的计算与显存开销，严重限制实际部署。
- **现有方案的缺陷**：主流免训练剪枝方法（如 FastV、DivPrune、CDPruner 等）通常在 LLM 浅层直接丢弃 token，但此时模型尚未充分处理视觉内容，被丢弃 token 的信息无法被吸收，因此在高剪枝率下不可避免地出现性能退化。渐进式多层剪枝虽能缓解部分问题，但引入额外计算开销，且仍无法阻止早期信息损失。
- **核心主张**：论文提出一个被忽视的原则——“**剪枝前先看会损失什么**”（look at what you'll lose before pruning）。即不是直接丢弃，而是先识别可安全剪除的 token，并在剪除前把其关键信息转移给保留 token，从而支持**早期、激进**的剪枝。
- **整体含义**：将视觉 token 压缩从“事后补救”（如 SparseVLM 的剪除后融合）转变为“**事前信息吸收**”，在不微调的前提下兼顾效率与精度。

## 2. 方法论

### 2.1 核心思想
Hi-Lo Prune 是一个**免训练、可插拔**的三阶段剪枝框架，整体流程为：分层选择 → 剪枝感知融合（PA-Fusion）→ 单层剪枝移除。

### 2.2 关键技术细节

- **阶段一：分层 Token 选择（Hierarchical Token Selection）**
  - **粗选（Coarse）**：将图像划分为 $p\times p$ 的非重叠 patch，得到像素级纹理特征 $P\in\mathbb{R}^{N\times D_p}$，用贪心最大多样性算法（基于余弦距离 $d(x_i,x_j)=1-\frac{x_i\cdot x_j}{\|x_i\|\|x_j\|}$）选出 $\alpha K$ 个候选 token（$\alpha>1$ 为松弛因子），滤除全局冗余区域。
  - **细选（Fine）**：在视觉编码器 + 投影器得到的语义级特征 $V\in\mathbb{R}^{N\times D}$ 上再次用同样的贪心算法从粗选集合中选出最终保留集 $K=(1-r)\cdot N$。
  - **融合集 $F$**：定义为“粗选中入选、细选中被淘汰”的 token 集合，约占原始 token 的 **30%**，代表被丢弃 token 中信息量最高的一部分，后续用于信息转移。

- **阶段二：剪枝感知融合（Prune-Aware Fusion, PA-Fusion）**
  - 在剪枝层之前的早期 LLM 层修改注意力机制，对“保留 token $i\notin K$（含文本 token）”与“待剪枝 token $j\in F$”之间的注意力 logit 做自适应增强：
    $$\tilde{A}_{ij}=A_{ij}+\lambda\cdot A_{ij}\cdot\mathbf{1}\big[\mathrm{softmax}(A)_{ij}>\tau\ \wedge\ j\in\mathrm{Top}\text{-}k_i\big]$$
  - 其中 $\lambda$ 为融合强度，$\tau$ 为自适应阈值，$\mathrm{Top}\text{-}k_i$ 为查询 $i$ 的 top-k 键集合。仅对高亲和度 token 对加强连接，无关 token 对保持原模式。
  - 实现上可与 FlashAttention 并行计算，避免额外开销。

- **阶段三：低信息候选 token 移除**
  - 在指定 Transformer 层一次性剪除 $F$ 及其余冗余 token，仅保留 $K$，使后续所有层计算量下降。

### 2.3 算法流程（Algorithm 1）
输入图像 $I$、目标 token 数 $K$、松弛因子 $\alpha$；输出保留索引 $S$ 与融合索引 $F$。对 $(P,\alpha K)$ 和 $(V_S, K)$ 依次执行贪心最大-最小距离选择；最终 $F\leftarrow S_{\text{coarse}}\setminus S$。

## 3. 实验设计

- **数据集 / Benchmark**（9 个，覆盖多样视觉推理）：
  - VQA 类：SQA、ChartQA、VizWiz
  - 高分辨率 / 文本密集：DocVQA、TextVQA
  - 视觉幻觉：POPE
  - 高层推理：MME、MMB、MMB-CN
  - 效率指标：FLOPs、总推理时间、prefill 时间
- **模型**：Qwen2-VL-2B、Qwen2.5-VL-7B、Qwen3-VL-8B、LLaVA 1.5-7B。
- **剪枝设置**：单层剪枝在第 2 层；多层剪枝在第 4、8、16 层；剪枝率 80%（retain 20%）与 90%（retain 10%）；PA-Fusion 作用于前两个剪枝层。
- **对比方法**：
  - 单层免训练：FastV（ECCV'24）、DART（EMNLP'25）、DivPrune（CVPR'25）、CDPruner（NeurIPS'25）
  - 多层：PyramidDrop、SparseVLM
  - 基线：Vanilla（不剪枝）

## 4. 资源与算力

- 文中**仅明确说明**效率实验在**单块 NVIDIA L40S GPU** 上完成，用于测量总时间与 prefill 时间。
- 由于方法是**免训练**的，不涉及训练时长；但论文**未明确报告**其余精度实验所使用的 GPU 数量、型号与总计算量，也未给出多次运行的方差或置信区间，这一点属于信息缺失。

## 5. 实验数量与充分性

- **主要实验组数**（粗略统计）：
  - Table 1：3 个 Qwen 模型 × 2 种剪枝率 × 6 种方法（Vanilla + 5 基线）≈ 36 组配置，8 个 benchmark。
  - Table 3：多层剪枝对比（Qwen2-VL-2B，4 benchmark × 2 剪枝率 × 3 方法）。
  - Table 4：LLaVA 1.5-7B 上的泛化验证（4 benchmark × 2 剪枝率 × 5 方法）。
  - Table 5：效率对比（Qwen3-VL-8B + MME）。
  - Table 6：PA-Fusion 的消融（跨 CDPruner / DivPrune / Hi-Lo Prune × 2 剪枝率 × 4 指标）。
  - Table 2 + 图 3/4：logit 分布 L2 距离、余弦相似度与 PCA 轨迹分析（4 benchmark）。
  - 图 5：定性可视化对比。
- **充分性评价**：
  - 覆盖模型（Qwen 系列 + LLaVA）、任务（VQA、文档、幻觉、推理）、剪枝率（80%/90%）、剪枝方式（单层/多层）以及效率维度，**整体较全面**。
  - 对 PA-Fusion 的**跨方法迁移性**做了额外验证，增强了结论可信度。
  - **公平性**：作者明确声明多层对比中“使用固定剪枝层和剪枝率以保证公平”；单层对比同样在固定层（第 2 层）进行，具有一定可比性。
  - **不足**：未报告多次运行的方差/显著性检验；未与训练型方法（如 TokenPacker、LVPruning 等）对比；缺少对超参（$\alpha$、$\lambda$、$\tau$、$F$ 占比 30%）的敏感性分析；未报告剪枝层位置的消融（例如为何固定第 2 层）。

## 6. 主要结论与发现

- **精度保持**：在 90% 剪枝下，Hi-Lo Prune 在 Qwen2.5-VL-7B 上平均保留 **93.51%** 的基线性能（Vanilla 归一化），显著优于所有对比方法；在 Qwen2-VL-2B、Qwen3-VL-8B、LLaVA 1.5-7B 上均取得最佳平均分。
- **泛化性**：方法在 Qwen2-VL / Qwen2.5-VL / Qwen3-VL / LLaVA 1.5 多种架构上一致有效，无需任何微调。
- **效率收益**：在 Qwen3-VL-8B + MME 上，剪除 90% 视觉 token 后 FLOPs 从 2.576 T 降至 0.377 T（**减少 85.35%**），总推理时间减少 **43.75%**，prefill 时间减少 **49.79%**，同时 MME 得分仍达 2042.58（高于 DivPrune 的 1896.92 与 CDPruner 1967.56）。
- **PA-Fusion 机制有效**：logit 分布分析显示，PA-Fusion 使 L2 距离降低 **4.09%–12.29%**，余弦相似度提升 0.18%–1.38%，说明其使模型输出更接近全 token 基线；且该模块作为插件迁移到 CDPruner/DivPrune 时普遍带来提升（例如 DivPrune 在 MME 上 +67.96 分）。
- **原则验证**：“剪枝前先看会损失什么”这一理念在实验上被证明能有效缓解激进剪枝的信息损失。

## 7. 优点与亮点

- **理念新颖且直观**：把“剪枝”重新表述为“**先吸收、再移除**”，与 SparseVLM 的事后恢复形成对比，逻辑清晰。
- **免训练、可插拔**：不依赖任务数据微调，跨模型架构（Qwen / LLaVA）直接适用。
- **分层选择设计合理**：粗选用像素级纹理特征过滤冗余区域，细选用语义级特征精挑，兼顾效率与语义完整性。
- **PA-Fusion 通用性强**：作为独立模块可嫁接到其他剪枝方法（CDPruner、DivPrune）上并稳定增益，具有方法学价值。
- **工程友好**：明确支持与 FlashAttention 并行计算，融合过程不显著增加开销。
- **效率-精度权衡好**：在 90% 极端剪枝下仍维持较高精度，且实测 prefill 时间几乎减半，具备实际部署意义。
- **分析较深入**：除精度表外，还提供了 logit 空间轨迹、L2 距离、定性可视化等多角度证据。

## 8. 不足与局限

- **超参敏感性缺失**：融合集 $F$ 固定约 30%、松弛因子 $\alpha$、融合强度 $\lambda$、阈值 $\tau$、top-$k$ 等关键超参未给出敏感性分析或选取依据。
- **剪枝层位置未消融**：固定在第 2 层剪枝（PA-Fusion 作用于前两层），未讨论剪枝层深度对性能/效率的影响。
- **未与训练型方法对比**：仅对比免训练方法，未与 TokenPacker、LVPruning 等训练型压缩方案比较，全面性略有欠缺。
- **统计严谨性不足**：未报告多随机种子运行的均值/方差或显著性检验，无法评估结果的稳定性。
- **算力报告不完整**：仅说明效率实验使用单块 L40S，未给出其余实验的 GPU 数量与总计算量，复现成本难以估计。
- **定性分析的偏差风险**：图 5 为挑选后的典型案例，可能存在展示选择性偏差。
- **应用限制**：方法依赖视觉编码器输出的像素级 patch 特征做粗选，对非 patch 式视觉编码器（如部分卷积式架构）的适配性未讨论；同时 $F$ 的固定比例假设在极端分辨率或极端剪枝率下是否稳健尚需验证。
- **语言/表述层面**：结论部分提到“Qwen2.5-VL-7B 保留 93.51%”，而摘要中泛称“consistently outperforms”，需注意个别结论的适用边界。

（完）

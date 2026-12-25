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
evidence: 分析感知与推理注意力头的层级分工，并重分配注意力以减少幻觉
tldr: 多模态大推理模型的幻觉不仅源于视觉 grounding 不足，也源于感知与推理过程之间的注意力分配失衡。作者基于跨层注意力分工的可解释性发现，分析出浅层感知偏置与深层推理漂移两种互补失效模式，并提出功能头识别与类别条件重缩放方法，自动识别感知型与推理型注意力头并自适应重平衡其层级贡献。实验显示该免训练插件提升了推理一致性与视觉忠实度，降低幻觉。该工作说明层级注意力路由分析是理解与缓解多模态幻觉的有效手段。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 486, \"height\": 291}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 482, \"height\": 497}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 464, \"height\": 464}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1482, \"height\": 198}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1235, \"height\": 1103}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 1232, \"height\": 1115}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 486, \"height\": 285}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 483, \"height\": 291}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 486, \"height\": 276}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 506, \"height\": 488}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 848, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 848, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-reallocating-attention-across-layers-to-reduce-multimodal-hallucination-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 848, \"height\": 848}]"
motivation: 多模态大推理模型的幻觉源于视觉 grounding 不足以及感知与推理之间注意力分配失衡，导致浅层感知偏置与深层推理漂移。
method: 基于跨层注意力分工的可解释性分析，提出功能头识别与类别条件重缩放，自动识别感知与推理头并重平衡其层级贡献。
result: 实验显示该免训练插件能改善推理一致性并减少多模态幻觉。
conclusion: 表明层级注意力分配分析可用于解释并缓解多模态模型的幻觉失效模式。
---

## Abstract
Multimodal large reasoning models (MLRMs) often suffer from hallucinations that stem not only from insufficient visual grounding but also from imbalanced allocation between perception and reasoning processes. Building upon recent interpretability findings suggesting a staged division of attention across layers, we analyze how this functional misalignment leads to two complementary failure modes: perceptual bias in shallow layers and reasoning drift in deeper layers. To alleviate these issues, we propose Functional Head Identification and Class-Conditioned Rescaling, a lightweight, training-free plugin that identifies perception- and reasoning-oriented heads and adaptively rebalances their layerwise contributions. Our method improves reasoning consistency and visual faithfulness without retraining or any architectural modification. Evaluations across three representative MLRMs and five multimodal reasoning benchmarks show an average 4.2 percentage-point gain, with less than 1% additional computation and only 9% baseline latency. Beyond empirical improvements, our study provides an interpretable perspective on regulating cross-layer functional dynamics to enhance the reliability of multimodal reasoning.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义

- **研究背景**：多模态大推理模型（MLRM）在视觉—语言推理中仍易产生幻觉，即结论与视觉证据冲突或与自身推理链矛盾。
- **核心问题**：论文认为幻觉不仅来自“视觉信息利用不足”，还来自模型内部**感知与推理的跨层注意力分配失衡**。浅层可能出现**感知偏置**（Perceptual Bias），即视觉注意力弥散、关键证据被稀释；深层可能出现**推理漂移**（Reasoning Drift），即注意力未保持中间推理步骤，导致结论偏离前提。
- **整体含义**：论文基于“浅层偏感知、深层偏推理”的分层注意力分工视角，提出一种轻量、免训练、可解释的插件，通过识别并放大感知型/推理型注意力头来重平衡跨层贡献，从而减少多模态幻觉。

### 2. 方法论

- **核心思想**：不重新训练、不修改模型架构，仅在多头注意力中各头输出之后、输出投影之前，对特定功能头施加乘性增益，使其更可能成为主导头。
- **形式化分析**：
  - 将 token 分为视觉 token 集 \(T_v\) 与文本 token 集 \(T_t\)。
  - 对每层 \(\ell\)、每头 \(h\)，计算**模态注意力比例** \(S_v^{(\ell)}(h)\)，即该头分配给视觉 token 的注意力质量；\(S_v\) 越大表示越偏视觉，越小表示越偏文本。
  - 引入层边界 \(\ell_{\text{perc}}\)、\(\ell_{\text{reas}}\) 与比例阈值 \(\tau_{\text{perc}}\)、\(\tau_{\text{reas}}\)：
    - 感知头 \(H_{\text{perc}}^{(\ell)}\)：位于浅层 \(\ell \le \ell_{\text{perc}}\) 且 \(S_v \ge \tau_{\text{perc}}\)；
    - 推理头 \(H_{\text{reas}}^{(\ell)}\)：位于深层 \(\ell \ge \ell_{\text{reas}}\) 且 \(S_v \le \tau_{\text{reas}}\)；
    - 其余头不干预。
- **类别条件重缩放**：
  - 为感知头设全局增益 \(g_{\text{perc}} \ge 1\)，为推理头设 \(g_{\text{reas}} \ge 1\)，其他头增益为 1。
  - 对每个头输出 \(O^{(h,\ell)}\) 乘以对应增益 \(g^{(h,\ell)}\)，再拼接并做输出投影：
    \[
    Y_{\text{out}}^{(\ell)}=\mathrm{Concat}(g^{(1,\ell)}O^{(1,\ell)},\ldots,g^{(H,\ell)}O^{(H,\ell)})W_O^{(\ell)}
    \]
  - 该缩放结果替换原层输出并进入残差路径，从而影响后续层表示；但不改变注意力权重计算与 value 投影。
- **默认超参**：文中采用 \(\ell_{\text{perc}}=7\)、\(\ell_{\text{reas}}=3\)；图 5 默认设置为 \(g_{\text{reas}}=1.30\)、\(\tau_{\text{reas}}=0.01\)、\(g_{\text{perc}}=1.16\)、\(\tau_{\text{perc}}=0.22\)。论文称中等增益约 1.14 在早期扫描中较优，但最终实验采用上述默认值。

### 3. 实验设计

- **模型**：3 个代表性 MLRM：
  - Kimi-VL A3B-Thinking；
  - Ocean-R1 7B-Instruct；
  - R1-Onevision 7B。
- **数据集 / 基准**：5 个多模态推理基准，覆盖三类任务：
  - 数学推理：MathVista mini、MathVision mini；
  - 视觉推理：HallusionBench；
  - 多模态整合：MMStar、SEED-Bench。
- **指标**：主表报告 Accuracy 与 F1（不同基准对应 Acc/F1 列）。
- **对比方法**：
  - Vanilla 原模型；
  - VCD（视觉对比解码）；
  - CGD（CLIP 引导解码）；
  - AGLA（全局/局部注意力融合）；
  - 论文方法（Ours）。
- **消融与参数分析**：
  - 消融：`w/o Reasoning`（仅增强感知头）与 `w/o Perception`（仅增强推理头）；
  - 层边界扫描：超过 150 组边界配置；
  - 增益与阈值分析：超过 24 种缩放策略，并分析 \(g_{\text{perc}}\)、\(g_{\text{reas}}\)、\(\tau_{\text{perc}}\)、\(\tau_{\text{reas}}\) 的影响；
  - 效率测试：HallusionBench 200 个样本，比较平均推理时间；
  - 人工案例分析：检查 200 个幻觉案例，统计感知偏置约 16%、推理漂移约 20%、二者共现约 10%。

### 4. 资源与算力

- **硬件配置**：
  - Ocean-R1 实验：24 核 Xeon CPU + 1 张 A40 GPU；
  - R1-Onevision 与 Kimi-VL 实验：16 核 Xeon CPU + 1 张 A800 GPU。
- **训练时长**：论文方法为免训练插件，未报告训练时长或总 GPU 小时。
- **推理开销**：HallusionBench 200 样本上，Vanilla 平均约 101 秒，论文方法约 103 秒，增加约 2 秒；基线方法总推理时间为 1.2×–6.6×。摘要另称“少于 1% 额外计算、仅 9% baseline latency”，与正文约 +2 秒的口径存在一定表述差异。

### 5. 实验数量与充分性

- **实验规模**：
  - 主实验：3 个模型 × 5 个基准 × 5 种方法（Vanilla + 3 基线 + Ours），并报告多指标；
  - 消融：3 个模型 × 3 种变体（Vanilla、w/o Reason、w/o Percept、Ours）× 5 个基准；
  - 参数分析：超过 150 组层边界配置、超过 24 种缩放策略、增益/阈值网格分析；
  - 效率实验：200 个 HallusionBench 样本；
  - 人工分析：200 个幻觉案例。
- **充分性判断**：
  - **较充分之处**：覆盖多种 MLRM、多类任务、多个推理时基线，并包含消融、边界敏感性、阈值/增益敏感性和效率分析，实验链条较完整。
  - **仍需谨慎之处**：模型和基准数量仍有限；部分基准为 mini 版本；统计重复次数、显著性检验和基线调参细节未充分说明；参数分析主要基于少数数据集；人工案例规模为 200，统计代表性有限。

### 6. 主要结论与发现

- **总体性能**：论文方法在 5 个基准、3 个模型上平均提升约 **4.2 个百分点**，在最困难任务上最高提升约 **7%**；主表中近 95% 的任务取得最佳结果。
- **感知与推理需联合优化**：仅增强感知头或仅增强推理头均呈任务偏斜，且效果非加性。例如 R1-OneVision 的 MathVision mini 上，单组增强出现约 **−3.91%** 下降，而联合增强获得约 **+5.58%** 提升。
- **模型依赖性强**：不同架构对感知/推理的依赖不同。例如 Kimi-VL 在 MMStar 上仅增强感知

头时性能下降，说明感知型头的增益必须与推理型头协同，否则可能放大浅层视觉噪声、挤压深层推理信号；联合增强后该任务表现恢复并超过原模型。类似地，不同模型在层边界、视觉注意力比例阈值和增益幅度上的响应并不一致，表明“感知—推理”分工具有架构依赖性，论文的默认超参是一种经验性折中，而非普适最优配置。

- **注意力重分配的可解释性**：论文通过模态注意力比例识别功能头，并直接对头输出做乘性缩放，使干预位置、对象和强度均可追踪。相比解码阶段的对比搜索类方法，该插件更接近“对内部注意力分工做诊断式校正”，便于分析某一层、某一类头对幻觉的影响。
- **对幻觉类型的针对性**：人工案例分析显示，感知偏置、推理漂移及二者共现分别占一定比例，联合增强对两类问题均有缓解；但论文并未声称完全消除幻觉，而是降低由跨层注意力失衡诱发的部分错误。
- **效率优势**：由于不改变注意力权重计算和 value 投影，也不引入额外模型或搜索过程，推理开销较小；但摘要中“少于 1% 额外计算、约 9% baseline latency”的表述与正文约 +2 秒的实验口径存在差异，读者应结合具体硬件、样本和实现方式理解其开销结论。

### 7. 局限与启示

- **局限**：
  - 实验仅覆盖 3 个 MLRM 和 5 个基准，部分为 mini 版本，结论的跨模型、跨任务泛化性仍需更大规模验证；
  - 层边界 \(\ell_{\text{perc}}\)、\(\ell_{\text{reas}}\) 与阈值、增益主要依赖经验扫描，缺少自动选择机制，部署到新模型时可能需要重新调参；
  - 未报告多次运行的方差、显著性检验及基线调参细节，部分提升的统计稳健性尚不明确；
  - 方法仅针对推理阶段的注意力头输出缩放，未验证与训练阶段微调、其他解码策略或更多模态任务（视频、多图、长文档）的结合效果；
  - 人工案例规模为 200，幻觉类型占比和归因分析的代表性有限。
- **启示**：
  - 多模态幻觉不仅可通过“看得更清楚”缓解，也可通过“让感知与推理在正确层上各司其职”缓解；
  - 注意力头级的功能分化可作为轻量、可解释的干预接口，为免训练模型修复提供新思路；
  - 未来可探索自适应识别功能头、按样本动态调节增益，以及与训练式方法结合，以提升跨架构稳定性。

### 8. 总体评价

论文以“浅层感知偏置—深层推理漂移”的跨层注意力失衡为解释框架，提出一种头级、乘性、免训练的注意力重缩放插件。其贡献主要在于：将多模态幻觉归因从单一视觉利用不足扩展到感知与推理的跨层协同问题；给出可解释、低开销的干预方式；并通过多模型、多基准、消融和参数分析验证其有效性。总体而言，方法思路清晰、实验链条较完整、工程可用性较强，但泛化性、调参依赖和统计稳健性仍需后续工作补强。

（完）

---
title: Where Does Vision Meet Language? Understanding and Refining Visual Fusion in MLLMs via Contrastive Attention
title_zh: 视觉在何处与语言相遇？基于对比注意力理解并改进MLLM中的视觉融合
authors: "Song, Shezheng, Li, Shasha, Zhao, Shan, Li, Xiaopeng, Wan, Qian, Wang, Chengyu, Yan, Tianwei, Jun, Ma, Yu, Jie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Song_Where_Does_Vision_Meet_Language_Understanding_and_Refining_Visual_Fusion_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 逐层掩码分析MLLM内部图文融合并提出对比注意力修正
tldr: 该文针对多模态大模型内部如何融合视觉与文本信息仍不清楚的问题，对多种架构开展逐层掩码分析，发现融合并非均匀分布，而是出现在若干特定层，部分模型还存在输出前的晚期视觉信号回看现象。作者进一步分析逐层注意力演化，观察到无关区域上持续存在高注意力噪声，并据此提出对比注意力修正方法以净化视觉融合。实验验证了该方法能提升图文理解表现，为内部跨模态路由机制提供了可解释证据。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1024, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 1003, \"height\": 958}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 1055, \"height\": 1056}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 1003, \"height\": 959}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 3, \"index\": 25, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 3, \"index\": 26, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 3, \"index\": 27, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 3, \"index\": 28, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 3, \"index\": 29, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 3, \"index\": 30, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 3, \"index\": 31, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 3, \"index\": 32, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 3, \"index\": 33, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 3, \"index\": 34, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 3, \"index\": 35, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 3, \"index\": 36, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 3, \"index\": 37, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 6, \"index\": 38, \"width\": 1408, \"height\": 695}]"
motivation: 多模态大模型内部视觉与文本如何融合尚不明确，缺乏逐层的机制性分析。
method: 对多架构做逐层掩码分析与注意力演化观察，并提出对比注意力以修正视觉融合。
result: 发现融合集中于特定层并存在晚期回看现象与无关区域注意力噪声，所提方法提升理解性能。
conclusion: 该工作刻画了跨模态融合的层次规律，为可解释与可改进的视觉融合提供依据。
---

## Abstract
Multimodal Large Language Models (MLLMs) have achieved remarkable progress in vision-language understanding, yet how they internally integrate visual and textual information remains poorly understood. To bridge this gap, we perform a systematic layer-wise masking analysis across multiple architectures, revealing how visual-text fusion evolves within MLLMs. The results show that fusion emerges at several specific layers rather than being uniformly distributed across the network, and certain models exhibit a late-stage "review" phenomenon where visual signals are reactivated before output generation. Besides, we further analyze layer-wise attention evolution and observe persistent high-attention noise on irrelevant regions, along with gradually increasing attention on text-aligned areas. Guided by these insights, we introduce a training-free contrastive attention framework that models the transformation between early fusion and final layers to highlight meaningful attention shifts. Extensive experiments across various MLLMs and benchmarks validate our analysis and demonstrate that the proposed approach improves multimodal reasoning performance.Code will be released.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：多模态大模型（MLLM）在视觉-语言理解上表现突出，但其内部如何逐步融合视觉与文本信息仍不清楚。
- **核心问题**：视觉信息在哪些层被整合？每层的融合如何影响任务性能？模型注意力是否存在系统性偏差？
- **整体含义**：论文试图从“层间融合机制”角度解释 MLLM 的跨模态行为，并据此设计无需训练的可解释性增强方法，以提升视觉定位和推理表现。

## 2. 方法论

### 2.1 层间视觉融合分析

- **逐层视觉掩码**：在特定 transformer 层将图像 token 的隐藏特征置零，观察模型在各 VQA 数据集上的准确率变化。
- **判据**：若掩码后准确率显著下降，说明该层对视觉信息融合关键；若影响小，说明该层对视觉输入依赖较弱。
- **辅助分析**：
  - 计算每层注意力图与最终层注意力图之间的 **Hellinger 距离**，衡量注意力分布随深度的演化。
  - 进行 **早期输出实验**：从中间层直接输出 logits，观察模型在何时开始产生视觉 grounded 答案。

### 2.2 对比注意力框架

- **核心思想**：不依赖单一静态注意力图，而是对比“预融合层”与“最终层”的注意力变化，提取文本引导下真正有意义的视觉关注转移。
- **预融合层选择**：
  - 将最终层视为 post-integrated layer；
  - 在候选层集合 \(C\) 中，选择与最终层注意力分布 Hellinger 距离最大的层作为 pre-integrated layer：
    \[
    i^* = \arg\max_{i\in C} H(A^{(i)}, A^{(k)})
    \]
  - Hellinger 距离定义为：
    \[
    H(P,Q)=\frac{1}{\sqrt{2}}\sqrt{\sum_{j=1}^{d}(\sqrt{p_j}-\sqrt{q_j})^2}
    \]
- **对比注意力计算**：
  \[
  I_A = A^{(k)} - A^{(i^*)}
  \]
  用于突出在融合过程中注意力显著增强的区域。
- **图像精炼与再输入**：
  - 根据对比注意力对原图进行区域分割；
  - 选取高对比注意力 patch，与原始图像组合后再次输入 MLLM；
  - 使模型在保留全局上下文的同时重新关注任务相关视觉区域。
- **候选层策略**：比较无约束、深层、浅层、融合层集合四种选择范围，最终发现约束到融合层集合效果最好。

## 3. 实验设计

### 3.1 模型与数据集

- **分析的 MLLM**：LLaVA-1.5、LLaVA-Next、InstructBLIP、VIP-LLaVA、LLaVA-OneVision、Qwen2-VL、Qwen2.5-VL。
- **主要 benchmark**：VQAv2、GQA、TextVQA、OKVQA、VizWiz、DocVQA；对比实验中还加入 MMBench。
- **注意力量化分析**：从 TextVQA 随机选取 1,000 个样本，人工标注目标区域和高注意力噪声区域，统计 32 层平均归一化注意力。

### 3.2 对比方法

- **CD**：对比专家/业余语言模型 log-probability。
- **DoLA**：对比早期与晚期层 logits。
- **OPERA**：惩罚过度自信的注意力分配。
- **ViCrop**：基于特定 MLLM 层进行图像裁剪/掩码再输入。
- **Ours**：对比注意力引导的图像区域精炼与再输入。

### 3.3 评估指标

- 各 VQA 数据集准确率、MMBench 准确率及平均准确率；
- 层间 Hellinger 距离；
- 推理时间开销。

## 4. 资源与算力

- 论文明确提到在 **RTX A6000 GPU** 上评估推理时间，并报告了 GQA 上的单次推理耗时对比。
- 未明确说明使用的 GPU 数量、总训练时长或总实验算力。
- 方法本身为 **training-free**，不涉及额外训练；但需要二次推理和注意力计算，因此存在推理开销。

## 5. 实验数量与充分性

- **层掩码实验**：覆盖 7 个 MLLM × 6 个多模态数据集，规模较大，用于识别融合层和 review 现象。
- **注意力分析**：包含单样本可视化、1,000 样本 TextVQA 量化统计、Hellinger 距离分析。
- **主对比实验**：在 LLaVA、LLaVA-Next、Qwen2.5-VL 三个模型上，与 CD、DoLA、OPERA、ViCrop 对比，覆盖 GQA、VQAv2、OKVQA、VizWiz、TextVQA、DocVQA、MMBench。
- **消融实验**：比较 pre-integrated layer 的四种候选范围，并统计不同任务下自动选择层的分布。
- **效率实验**：比较 SAM、CLIP、CD、ViCrop、OPERA 与本文方法的推理时间。
- **充分性评价**：
  - 优点：机制分析、主实验、消融和效率分析较完整，多架构验证增强了结论可信度。
  - 局限：主对比表只覆盖 3 个模型；未报告多次运行的方差、置信区间或显著性检验；部分对比方法的超参调优细节未充分说明；对分割阈值、再输入策略等关键超参的敏感性分析较少。

## 6. 主要结论与发现

- **融合并非均匀分布**：视觉-文本融合集中在若干特定层，而非所有层平均发生。
- **浅层到中层融合模式**：掩码浅层视觉 token 会造成显著性能下降；约在 18–20 层后性能趋于稳定，模型转向文本主导推理。
- **融合层分布一致**：不同架构的融合层分布高度相似，说明跨模态融合存在较稳定的层间组织规律。
- **晚期“review”现象**：LLaVA-1.5、LLaVA-Next、InstructBLIP、VIP-LLaVA 等模型在深层（如第 29 层）再次对视觉信息敏感，表现为视觉信号在输出前被重新激活。
- **持续高注意力噪声**：无关区域在多个层中持续获得高注意力，且这种偏差会沿网络传播，干扰任务相关区域关注。
- **对比注意力有效**：对比预融合层与最终层注意力可抑制共享噪声、突出文本引导的注意力转移，并通过区域再输入提升多模态推理。
- **性能提升**：平均准确率上，LLaVA 从 56.34 提升至 59.16，LLaVA-Next 从 66.22 提升至 68.65，Qwen2.5-VL 从 75.15 提升至 77.66。
- **效率可接受**：在 GQA 上推理时间约 1.392 秒，与 ViCrop 等方法接近，优于部分对比方法。

## 7. 优点

- **机制解释与算法设计结合紧密**：先通过逐层掩码、注意力距离和早期输出分析定位融合规律，再据此设计对比注意力方法。
- **无需训练**：方法为 training-free，便于直接应用于现有 MLLM。
- **动态选择融合层**：相比 ViCrop 依赖人工指定模型/数据集特定层，本文通过 Hellinger 距离动态选择预融合层，更具通用性。
- **多架构验证**：层掩码分析覆盖 7 个代表性 MLLM，结论不局限于单一模型。
- **可解释性较强**：对比注意力直接对应“早期噪声注意力 → 最终任务相关注意力”的转移，可视化与量化分析较充分。
- **实验维度较全**：包含主性能、层选择消融、层分布统计和推理时间分析。

## 8. 不足与局限

- **主对比模型覆盖有限**：表 1 仅展示 LLaVA、LLaVA-Next、Qwen2.5-VL，未在 VIP-LLaVA、InstructBLIP、LLaVA-OneVision 等模型上给出完整性能对比。
- **统计严谨性不足**：未报告多次运行的均值/方差、显著性检验或置信区间，部分提升幅度较小，需谨慎解读。
- **超参与分割敏感性未充分分析**：对比注意力阈值、区域分割策略、再输入方式等对性能的影响缺少系统消融。
- **二次推理带来额外开销**：虽然推理时间与部分方法接近，但仍需额外注意力计算和图像再输入，实际部署成本需考虑。
- **review 现象解释偏推测**：论文将其类比为“回看”，但机制层面的因果解释仍有限。
- **应用限制**：方法依赖注意力图质量和图像区域分割效果；在文档、细小文字、噪声图像等场景中的鲁棒性仍需更多验证。
- **评估范围有限**：主要聚焦 VQA 类任务，未充分覆盖生成式多模态任务、幻觉评估、安全性和跨域泛化。
- **算力信息不完整**：仅说明推理使用 RTX A6000，未给出实验总 GPU 数量、总时长等资源细节。

（完）

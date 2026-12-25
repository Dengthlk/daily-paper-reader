---
title: Where Does Vision Meet Language? Understanding and Refining Visual Fusion in MLLMs via Contrastive Attention
title_zh: 视觉与语言在哪里相遇？通过对比注意力理解并改进多模态大模型中的视觉融合
authors: "Song, Shezheng, Li, Shasha, Zhao, Shan, Li, Xiaopeng, Wan, Qian, Wang, Chengyu, Yan, Tianwei, Jun, Ma, Yu, Jie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Song_Where_Does_Vision_Meet_Language_Understanding_and_Refining_Visual_Fusion_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 逐层分析MLLM内部视觉与文本信息如何融合
tldr: 针对多模态大模型内部视觉与文本信息如何整合仍不清楚的问题，本文在多种架构上进行系统的逐层掩码分析，刻画视觉-文本融合在网络中的演化规律。结果发现融合并非均匀分布，而集中在若干特定层，部分模型还在输出前出现视觉信号被重新激活的后期复核现象。作者进一步分析逐层注意力演化并发现对无关区域的持续高注意力噪声，据此提出基于对比注意力的视觉融合改进方法。该工作为理解跨模态信息路由与融合提供了机制性证据。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1024, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 1003, \"height\": 958}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 1055, \"height\": 1056}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 1003, \"height\": 959}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 3, \"index\": 25, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 3, \"index\": 26, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 3, \"index\": 27, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 3, \"index\": 28, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 3, \"index\": 29, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 3, \"index\": 30, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 3, \"index\": 31, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 3, \"index\": 32, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 3, \"index\": 33, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 3, \"index\": 34, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 3, \"index\": 35, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 3, \"index\": 36, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 3, \"index\": 37, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 6, \"index\": 38, \"width\": 1408, \"height\": 695}]"
motivation: 多模态大模型虽已取得显著进展，但其内部如何整合视觉与文本信息仍缺乏清晰理解。
method: 本文对多种架构进行系统的逐层掩码分析，并观察逐层注意力演化，进而提出对比注意力机制改进视觉融合。
result: 实验显示融合集中在若干特定层，部分模型存在输出前的后期复核现象，且对无关区域存在持续高注意力噪声。
conclusion: 该研究揭示了跨模态融合的层级规律，为分析和改进多模态大模型的视觉信息路由提供了依据。
---

## Abstract
Multimodal Large Language Models (MLLMs) have achieved remarkable progress in vision-language understanding, yet how they internally integrate visual and textual information remains poorly understood. To bridge this gap, we perform a systematic layer-wise masking analysis across multiple architectures, revealing how visual-text fusion evolves within MLLMs. The results show that fusion emerges at several specific layers rather than being uniformly distributed across the network, and certain models exhibit a late-stage "review" phenomenon where visual signals are reactivated before output generation. Besides, we further analyze layer-wise attention evolution and observe persistent high-attention noise on irrelevant regions, along with gradually increasing attention on text-aligned areas. Guided by these insights, we introduce a training-free contrastive attention framework that models the transformation between early fusion and final layers to highlight meaningful attention shifts. Extensive experiments across various MLLMs and benchmarks validate our analysis and demonstrate that the proposed approach improves multimodal reasoning performance.Code will be released.

---

## 论文详细总结（自动生成）

# 论文中文总结：Where Does Vision Meet Language? Understanding and Refining Visual Fusion in MLLMs via Contrastive Attention

## 1. 核心问题与整体含义（研究动机与背景）

- **研究动机**：多模态大模型（MLLMs）在视觉-语言理解任务上已取得显著进展，但其**内部如何整合视觉与文本信息**仍缺乏清晰理解。已有工作多聚焦于FFN、记忆、视觉特征演化、冗余token削减等单点分析，或仅在单一数据集（如GQA）上初步探究视觉信息贡献，缺少对"视觉信息在各层如何渐进注入与转化"的系统理解。
- **核心问题**：视觉信息在MLLM的**哪些层**被整合？各层的整合如何影响任务性能？视觉-文本融合在层级上是如何随时间/深度演化的？
- **整体含义**：作者希望通过机制性分析提升MLLM的**可解释性、可靠性与性能**，并据此提出无需训练的改进方法。该研究同时揭示了视觉注意力中的**持续性高注意力噪声**与部分模型的**后期"复核（review）"现象**，为跨模态信息路由提供了机制性证据。

## 2. 方法论

### 2.1 分析工具：逐层视觉掩码（Layer-wise Visual Masking）
- 在MLLM中，图像token位于序列固定位置。作者在**特定层将图像token的隐藏状态置零**，观察模型输出准确率的变化。
- 若掩码后性能**显著下降**，说明该层高度依赖视觉信息，是关键融合层；若影响微弱，说明该层视觉依赖弱（已转向文本主导推理）。
- 在VQAv2、GQA、TextVQA、OKVQA、VizWiz、DocVQA六个数据集上跨模型系统评测。

### 2.2 注意力演化与Hellinger距离分析
- 计算每层注意力图与**最终层注意力图之间的Hellinger距离**，量化各层与最终融合表示的偏离程度；距离越大表示该层融合程度越低。
- 发现浅层距离大、随深度递减（融合逐渐完成），部分模型在深层（如layer 29）距离回升，对应"review"现象。
- 还进行了**早输出实验**：从中间层直接输出logits，考察图像-文本融合何时完成。

### 2.3 核心方法：对比注意力（Contrastive Attention，Training-Free）
- **核心思想**：不依赖单层静态注意力图，而是**对比"预整合层（pre-integrated layer）"与"最终层（post-integrated layer）"的注意力**，捕捉文本引导下的注意力转移，抑制跨层传播的持续性噪声。
- **预整合层选择**：在候选层集合 C 中，选取与最终层（第k层，如28）注意力分布Hellinger距离最大的层：

  $$i^* = \arg\max_{i \in C} H\left(A^{(i)}, A^{(k)}\right)$$

  其中Hellinger距离定义为：

  $$H(P,Q) = \frac{1}{\sqrt{2}}\sqrt{\sum_{j=1}^{d}(\sqrt{p_j}-\sqrt{q_j})^2}$$

- **对比注意力计算**：$I_A = A^{(k)} - A^{(i^*)}$，突出在融合过程中注意力变化最大的区域。
- **图像精炼与再输入**：基于 $I_A$ 对原图进行分割，保留高对比注意力patch，得到 $I_{seg}$，与原始图像 $I_{orig}$ 一起**再次输入MLLM**进行第二遍推理，使模型显式重访任务相关区域，同时保留全局上下文。
- **候选层集合 C 的四种策略**：无约束（all）、仅深层（deep）、仅浅层（shallow）、仅融合层集合S（fusion，依据3.3.2节经验识别的融合层）。
- 与ViCrop的区别：ViCrop需为每个模型/数据集手动指定固定提取层；本文方法**动态自适应**模型与数据集的融合动态。

## 3. 实验设计

- **数据集/基准（7个）**：VQAv2、GQA、TextVQA、OKVQA、VizWiz、DocVQA、MMBench。
- **评测模型（7个代表性MLLM）**：LLaVA-1.5、LLaVA-Next、InstructBLIP、VIP-LLaVA、LLaVA-OneVision、Qwen2-VL、Qwen2.5-VL。
- **对比方法（5种training-free方法）**：
  - CD（Contrastive Decoding，对比专家/业余LM的log-prob）
  - DoLA（对比早晚层logits增强事实性）
  - OPERA（惩罚自注意力过度信任）
  - ViCrop（基于特定层掩码裁剪图像并再输入）
  - 基线（Base，无增强）
- **定量注意力分析**：从TextVQA随机抽取1000个样本，人工标注关键区域（红框）与高注意力噪声区域（黄框），统计32层上的平均归一化注意力。
- **主要结果**：在LLaVA、LLaVA-Next、Qwen2.5VL上做完整对比（Table 1），方法平均准确率分别为59.16、68.65、77.66，均优于Base与各对比方法。
- **消融实验**：4种预整合层选择策略（All/Deep/Shallow/Fusion）的性能对比；无约束条件下各数据集所选层的分布分析；推理时间对比。

## 4. 资源与算力

- 文中**仅明确提及推理阶段使用一块RTX A6000 GPU**进行GQA上的推理时间测试（各方法耗时约1.3–4.2秒）。
- 由于方法为**training-free**，不涉及训练，因此**未说明训练算力、GPU数量或训练时长**。
- 论文未给出模型规模、总实验运行时间等更细粒度资源信息，属于资源披露较简略的情况。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 逐层掩码分析：7个MLLM × 6个VQA数据集（覆盖不同架构与任务类型）；
  - 主对比实验：3个模型 × 7个基准 × 6种方法（含Base）；
  - 消融：4种层选择策略 × 7个基准；
  - 预整合层分布分析：6个数据集上的选层频率统计；
  - 早输出实验、Hellinger距离分析、推理时间对比各1组；
  - 定性可视化（注意力演化、对比注意力效果）。
- **充分性评价**：分析部分覆盖模型与数据集较广，机制性证据链较完整（掩码+注意力距离+早输出相互印证），消融与分布分析支撑了层选择策略的合理性，整体**较为充分**。
- **公平性**：对比方法均为公开的training-free方法，在同一模型与基准上比较，主表结构清晰，较为客观。但完整主对比仅在3个模型上展开，其余模型只参与掩码分析，覆盖不完全对称。

## 6. 主要结论与发现

- **融合并非均匀分布**：视觉-文本融合在若干**特定层**集中出现（浅层至中层为主，约在18–20层前完成），跨架构分布高度相似。
- **两阶段融合模式**：浅层掩码导致性能骤降（强视觉依赖）；超过18–20层后性能趋于稳定（转向文本主导推理）。
- **"Review"现象**：LLaVA-1.5、LLaVA-Next、InstructBLIP、VIP-LLaVA等模型在深层（如layer 29）出现视觉信号被**重新激活**的二次融合现象；Qwen2-VL/Qwen2.5-VL则无此现象。
- **持续性高注意力噪声**：模型对与问题无关区域（如飞机尾翼）在多层保持高注意力，噪声在早期形成并跨层传播，最终层仍受干扰；而正确区域注意力随深度逐渐增强。
- **对比注意力有效**：对比预整合层与最终层注意力可抑制共享噪声、突出文本引导的注意力转移，经图像分割再输入后**一致提升多模态推理性能**，平均准确率优于CD、DoLA、OPERA、ViCrop。
- **预整合层选择**：layer 2被高频选中（如DocVQA超过86%），且限制在融合层集合S的策略性能最佳。

## 7. 优点

- **机制性分析扎实**：层掩码、Hellinger距离、早输出实验三线互证，结论跨7个模型、6个数据集一致，可解释性强。
- **方法无需训练**：对比注意力框架为training-free，部署成本低，且推理时间与ViCrop、OPERA等相当（约1.39秒），性能更优。
- **动态层选择优于固定层**：相比ViCrop需逐模型/数据集手动调层与超参，本文基于Hellinger距离的自动选层更具通用性与可扩展性。
- **问题洞察新颖**：明确指出"持续性高注意力噪声"与"review现象"，并分别用跨层对比与深层掩码加以验证，概念清晰。
- **消融系统**：对四种候选层选择策略做了对比，并统计了实际选层分布，论证充分。

## 8. 不足与局限

- **完整对比覆盖有限**：主对比实验（Table 1）仅在LLaVA、LLaVA-Next、Qwen2.5VL三个模型上完成，其余四个模型仅用于掩码分析，方法的跨架构泛化性验证尚不充分。
- **二次推理的开销**：方法需将分割图像与原图一起再次输入模型，带来额外推理成本（约1.39秒/样本），在实时或大规模场景下受限。
- **依赖注意力图与分割质量**：对比注意力信号的质量取决于注意力图本身与图像分割的精度，噪声较大时可能引入偏差；文中对分割方法细节描述较简略。
- **融合层先验依赖**：最优策略（fusion）需事先通过掩码实验识别融合层集合S，对全新架构可能需要额外的层探查步骤。
- **标注规模与偏差风险**：定量注意力分析仅基于1000个TextVQA样本的人工标注，样本规模有限，存在标注主观性与任务分布偏差的可能。
- **"review"现象的机理解释较浅**：仅观察到现象并给出与人类"回看"行为的类比，缺乏更深入的因果机制验证。
- **资源信息不完整**：未披露模型规模、完整实验运行成本等，复现与横向比较的透明度有限。

（完）

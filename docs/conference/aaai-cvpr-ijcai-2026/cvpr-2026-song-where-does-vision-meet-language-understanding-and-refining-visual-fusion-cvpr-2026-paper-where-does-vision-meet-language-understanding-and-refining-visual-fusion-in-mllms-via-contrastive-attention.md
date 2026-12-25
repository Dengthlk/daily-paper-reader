---
title: Where Does Vision Meet Language? Understanding and Refining Visual Fusion in MLLMs via Contrastive Attention
title_zh: 视觉与语言在何处相遇？通过对比注意力理解并改进MLLM中的视觉融合
authors: "Song, Shezheng, Li, Shasha, Zhao, Shan, Li, Xiaopeng, Wan, Qian, Wang, Chengyu, Yan, Tianwei, Jun, Ma, Yu, Jie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Song_Where_Does_Vision_Meet_Language_Understanding_and_Refining_Visual_Fusion_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 逐层掩码与对比注意力揭示图文融合层并改进跨模态路由
tldr: 多模态大模型在视觉语言理解上进展显著，但其内部如何融合视觉与文本信息仍不清楚。论文对多种架构进行系统性逐层掩码分析，发现图文融合并非均匀分布，而是出现在若干特定层，部分模型还表现出输出前视觉信号被重新激活的晚期回看现象。进一步分析注意力演化，发现无关区域存在持续高注意力噪声。基于此提出对比注意力细化视觉融合，为理解与改进MLLM跨模态信息路由提供了机制视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1024, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 1003, \"height\": 958}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 1055, \"height\": 1056}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 1003, \"height\": 959}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 3, \"index\": 25, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 3, \"index\": 26, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 3, \"index\": 27, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 3, \"index\": 28, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 3, \"index\": 29, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 3, \"index\": 30, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 3, \"index\": 31, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 3, \"index\": 32, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 3, \"index\": 33, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 3, \"index\": 34, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 3, \"index\": 35, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 3, \"index\": 36, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 3, \"index\": 37, \"width\": 501, \"height\": 501}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-where-does-vision-meet-language-understanding-and-refining-visual-fusion-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 6, \"index\": 38, \"width\": 1408, \"height\": 695}]"
motivation: MLLM内部如何整合视觉与文本信息仍缺乏机制性理解。
method: 对多种架构做逐层掩码分析，并结合层间注意力演化与对比注意力研究视觉融合。
result: 发现融合集中在特定层、存在晚期视觉回看现象，且无关区域有持续高注意力噪声。
conclusion: 揭示MLLM视觉融合的层间规律，并为改进跨模态融合提供对比注意力方法。
---

## Abstract
Multimodal Large Language Models (MLLMs) have achieved remarkable progress in vision-language understanding, yet how they internally integrate visual and textual information remains poorly understood. To bridge this gap, we perform a systematic layer-wise masking analysis across multiple architectures, revealing how visual-text fusion evolves within MLLMs. The results show that fusion emerges at several specific layers rather than being uniformly distributed across the network, and certain models exhibit a late-stage "review" phenomenon where visual signals are reactivated before output generation. Besides, we further analyze layer-wise attention evolution and observe persistent high-attention noise on irrelevant regions, along with gradually increasing attention on text-aligned areas. Guided by these insights, we introduce a training-free contrastive attention framework that models the transformation between early fusion and final layers to highlight meaningful attention shifts. Extensive experiments across various MLLMs and benchmarks validate our analysis and demonstrate that the proposed approach improves multimodal reasoning performance.Code will be released.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **核心问题**：多模态大模型（MLLM）内部究竟在哪些层、以何种方式逐步融合视觉与文本信息，仍缺乏机制性理解。
- **研究背景**：现有工作多关注 FFN/记忆、视觉特征演化、视觉 token 压缩、因果追踪或单层注意力分析，但较少系统回答“视觉信息在哪些层被注入、各层融合如何影响任务性能”。
- **整体含义**：论文通过逐层掩码、注意力演化和早期输出分析，揭示 MLLM 的视觉—文本融合并非均匀分布，而是集中在若干特定层，并存在持续高注意力噪声和部分模型的晚期“回看”现象；在此基础上提出一种**免训练**的对比注意力视觉细化方法，以提升多模态推理性能。

## 2. 方法论

### 2.1 逐层视觉掩码分析

- 在 MLLM 的特定 Transformer 层，将图像 token 对应隐状态置零，观察下游任务准确率变化。
- 若某层掩码后性能显著下降，说明该层对视觉信息融合关键；若影响很小，说明模型对该层视觉输入依赖较弱。
- 据此识别“融合层”集合 \(S\)，并分析浅层、中层、深层及晚期“review”行为。

### 2.2 层间注意力演化与 Hellinger 距离

- 可视化并定量分析各层视觉注意力，发现目标区域注意力随深度逐渐增强，但无关区域存在持续高注意力噪声。
- 计算每层注意力图与最终层注意力图之间的 Hellinger 距离：
  \[
  H(P,Q)=\frac{1}{\sqrt{2}}\sqrt{\sum_j(\sqrt{p_j}-\sqrt{q_j})^2}
  \]
- 距离越大，表示该层注意力分布与最终融合状态差异越大；距离随深度下降反映融合逐步完成。

### 2.3 对比注意力框架

- **核心思想**：不依赖单层静态注意力，而是对比“预融合层”和“最终层”的注意力变化，突出文本引导下真正发生注意力转移的区域，抑制跨层持续传播的噪声。
- **预融合层选择**：在候选层集合 \(C\) 中，选择与最终层注意力 Hellinger 距离最大的层：
  \[
  i^*=\arg\max_{i\in C} H(A^{(i)},A^{(k)})
  \]
  其中 \(A^{(k)}\) 为最终/后融合层注意力，文中示例 \(k=28\)。
- **候选集策略**：无约束全部层、浅层（16 层前）、深层（17 层后）、融合层集合 \(S\)。实验显示约束到融合层效果最好。
- **对比注意力**：
  \[
  IA=A^{(k)}-A^{(i^*)}
  \]
  用该差异定位在融合过程中注意力显著增强的图像区域。
- **图像细化与重输入**：根据对比注意力对原图进行区域分割，保留高对比注意力 patch，生成细化图像 \(I_{\text{seg}}\)，再与原图 \(I_{\text{orig}}\) 一起输入 MLLM 进行第二次推理，使模型重新关注任务相关视觉证据，同时保留全局上下文。
- **与 ViCrop 的区别**：ViCrop 需按模型/数据集手动选择固定层和超参数；本文方法动态选择预融合层，并利用融合层约束，更具模型无关性。

## 3. 实验设计

- **分析模型**：7 个代表性 MLLM，包括 LLaVA-1.5、LLaVA-Next、InstructBLIP、VIP-LLaVA、LLaVA-OneVision、Qwen2VL、Qwen2.5VL。
- **数据集/基准**：VQAv2、GQA、TextVQA、OKVQA、VizWiz、DocVQA，主表还包含 MMBench。
- **主要实验类型**：
  - 7 模型 × 6 数据集的逐层视觉掩码实验；
  - 1,000 个 TextVQA 样本的目标区域/噪声区域注意力定量分析；
  - Hellinger 距离层间分析；
  - Qwen2.5VL 的早期输出实验；
  - 预融合层选择策略消融；
  - 自动选择层的分布统计；
  - 推理时间对比。
- **对比方法**：Base、CD、DoLA、OPERA、ViCrop，均为免训练/训练-free 类方法；主表在 LLaVA-1.5、LLaVA-Next、Qwen2.5VL 上比较。
- **评价指标**：各 VQA/MMBench 任务准确率及平均准确率；推理时间。

## 4. 资源与算力

- 论文方法是**免训练**的，不需要额外训练。
- 推理时间分析在 **RTX A6000 GPU** 上进行，用于 GQA 数据集上的方法耗时比较。
- 文中**未明确说明 GPU 数量、总推理时长、逐层掩码实验的总算力消耗**；也未报告训练时长（因无训练阶段）。

## 5. 实验数量与充分性

- **实验规模较大**：
  - 逐层掩码覆盖 7 个模型、6 个数据集、约 28–32 层，配置数量约上千组；
  - 主性能表覆盖 3 个模型 × 7 个基准 × 6 种方法；
  - 另有层选择策略、层分布、早期输出、推理时间、注意力定量等分析。
- **充分性**：
  - 机制分析跨架构、跨数据集，证据链较完整；
  - 主结果验证了方法在不同模型和任务上的平均提升；
  - 但主性能验证仅覆盖 3 个模型，未在所有 7 个分析模型上验证方法；
  - 分割阈值、patch 选择、重输入拼接方式等实现细节在正文中较简略；
  - 未报告多次运行的方差、置信区间或显著性检验；
  - 人工标注 1,000 个 TextVQA 样本的目标/噪声区域存在一定主观性。
- **公平性**：
  - 对比方法均为免训练方法，使用相同模型和基准，整体比较较公平；
  - 但 ViCrop 等基线的最优层/超参设置是否充分调优，文中说明有限；本文方法也依赖候选集和分割策略，需注意超参差异。

## 6. 主要结论与发现

- **融合集中于特定层而非均匀分布

- **融合集中于特定层而非均匀分布**：逐层掩码结果显示，性能下降并非随层数单调累积，而是在若干浅—中层和部分深层出现明显“敏感窗口”；不同模型、不同任务的融合层集合 \(S\) 不完全一致，但整体呈现“早期初步注入—中层集中融合—深层任务适配”的渐进模式。
- **持续高注意力噪声普遍存在**：目标区域注意力随深度增强，但无关背景区域在各层仍保持不可忽视的注意力权重；这类噪声不是单层异常，而会在层间传播，说明仅依赖最终层或单层注意力图容易把背景伪相关误判为视觉证据。
- **层间注意力演化可用 Hellinger 距离刻画**：注意力分布与最终层之间的距离随深度总体下降，反映视觉—文本融合逐步收敛；距离较大的层更适合作为“预融合层”，用于对比最终层以定位真正发生注意力转移的区域。
- **晚期“回看”与早期输出现象**：部分模型在较深层仍出现对视觉区域的重新关注，表明融合并非在中层一次性完成；早期输出实验显示部分中间层已能产生一定比例的正确预测，但完整任务性能仍依赖后续融合层，复杂样本尤其如此。
- **对比注意力优于静态注意力**：用 \(A^{(k)}-A^{(i^*)}\) 突出“文本引导下注意力显著增强”的区域，可抑制跨层持续传播的背景噪声；将高对比注意力 patch 细化后与原图共同重输入，能在保留全局上下文的同时促使模型重新关注任务相关证据。
- **预融合层应动态选择并受融合层约束**：消融表明，将候选层限制在融合层集合 \(S\) 内通常优于无约束全层、仅浅层或仅深层策略；自动选择的预融合层在不同模型/样本间存在分布差异，支持“模型无关、按样本动态选择”的设计动机。
- **性能与代价**：在 LLaVA-1.5、LLaVA-Next、Qwen2.5VL 等模型及 VQAv2、GQA、TextVQA、OKVQA、VizWiz、DocVQA、MMBench 等基准上，方法相对 Base 及 CD、DoLA、OPERA、ViCrop 等免训练基线取得平均准确率提升或可比表现；由于需要第二次推理，推理时间高于单次前向，但仍属免训练后处理，开销与同类重输入方法同量级。
- **机制分析与方法验证之间的衔接**：论文先通过掩码、注意力演化和早期输出定位融合层，再将“预融合层—最终层”的注意力差异用于视觉细化，形成了“机制发现—免训练干预”的闭环；但主性能验证仅覆盖 3 个模型，跨全部 7 个分析模型的泛化性仍需补强。

## 7. 局限与可改进方向

- **实现细节与可复现性**：分割阈值、patch 选择比例、细化图像与原图的拼接/输入方式、候选层集合 \(C\) 的具体构造等正文描述较简略，可能影响复现与超参敏感性判断。
- **统计显著性不足**：未报告多次运行的方差、置信区间或显著性检验；1,000 个 TextVQA 样本的目标/噪声区域人工标注也带有主观性。
- **基线调优公平性**：ViCrop 等基线的最优层与超参数是否充分调优说明有限；本文方法同样依赖候选集和分割策略，需注意超参差异对比较的影响。
- **计算与工程代价**：第二次推理带来额外延迟；若能将预融合层选择与 patch 选择进一步轻量化，或与单次前向的注意力修正结合，可能更利于实际部署。
- **任务覆盖**：当前以 VQA/文档理解/多模态基准为主，对更复杂的多图、视频、长上下文或多轮交互场景的适用性仍待验证。

## 8. 总体评价与启示

论文的核心贡献在于把“视觉信息在哪些层被融合”这一机制问题转化为可操作的免训练视觉细化方法：一方面用逐层掩码、Hellinger 距离和早期输出给出跨模型、跨数据集的融合层证据；另一方面用预融合层与最终层的对比注意力抑制持续噪声、强化任务相关区域。其启示是，多模态融合并非均匀发生，针对关键融合层做轻量干预可能比全层均匀处理更有效；后续工作可在更多模型上验证方法、补充统计显著性，并进一步探索融合层选择的自适应性与计算效率。

（完）

---
title: "VISion On Request: Enhanced VLLM efficiency with sparse, dynamically selected, vision-language interactions"
title_zh: 按需视觉：通过稀疏动态选择的视觉-语言交互提升VLLM效率
authors: "Bulat, Adrian, Baldrati, Alberto, Metaxas, Ioannis Maniadis, Ouali, Yassine, Tzimiropoulos, Georgios"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Bulat_VISion_On_Request_Enhanced_VLLM_efficiency_with_sparse_dynamically_selected_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 在不丢弃高分辨率视觉词元的前提下稀疏化图文交互，避免词元压缩瓶颈
tldr: 现有大型视觉语言模型的高效化方法多依赖视觉词元压缩，但这会形成信息瓶颈，损害需要细粒度理解与推理的任务。论文挑战该范式，提出VISOR方法，不压缩图像，而是稀疏化图像与文本词元之间的交互，让语言模型按需关注完整高分辨率视觉词元中的一小部分关键位置。这样在降低推理成本的同时保留细粒度视觉信息，为高分辨率多模态理解提供了不同于词元剪枝的效率优化思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 2925, \"height\": 3137}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 536, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 528, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 528, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1228, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 846, \"height\": 748}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 1024, \"height\": 768}]"
motivation: 视觉词元压缩会造成信息瓶颈，损害细粒度理解与推理任务。
method: 提出VISOR，不压缩图像而稀疏化图文词元交互，按需选择高分辨率视觉词元。
result: 在降低推理成本的同时保留完整高分辨率视觉信息，避免词元压缩带来的性能损失。
conclusion: 为高效LVLM提供按需交互路线，区别于传统视觉词元剪枝。
---

## Abstract
Existing approaches for improving the efficiency of Large Vision-Language Models (LVLMs) are largely based on the concept of visual token reduction. This approach, however, creates an information bottleneck that impairs performance, especially on challenging tasks that require fine-grained understanding and reasoning. In this work, we challenge this paradigm by introducing VISion On Request (VISOR), a method that reduces inference cost without discarding visual information. Instead of compressing the image, VISOR improves efficiency by sparsifying the interaction between image and text tokens. Specifically, the language model attends to the full set of high-resolution visual tokens through a small, strategically placed set of attention layers: general visual context is provided by efficient cross-attention between text-image, while a few well-placed and dynamically selected self-attention layers refine the visual representations themselves, enabling complex, high-resolution reasoning when needed. Based on this principle, we first train a single universal network on a range of computational budgets by varying the number of self-attention layers, and then introduce a lightweight policy mechanism that dynamically allocates visual computation based on per-sample complexity. Extensive experiments show that VISOR drastically reduces computational cost while matching or exceeding state-of-the-art results across a diverse suite of benchmarks, and excels in challenging tasks that require detailed visual understanding.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）通常将高分辨率图像编码为大量视觉 token，再与文本 token 一起送入 LLM。由于视觉 token 数量远大于文本 token，标准自注意力计算量随总序列长度平方增长，推理成本很高。
- **现有范式的问题**：主流高效化方法主要采用**视觉 token 减少/压缩**，包括动态剪枝、合并或学习式压缩。这类方法会形成信息瓶颈，在需要细粒度视觉理解与复杂推理的任务上性能明显下降。
- **论文的核心主张**：不通过丢弃视觉信息来降本，而是**稀疏化视觉-语言交互**。即保留完整高分辨率视觉 token，但只在少量关键层中让语言模型访问和更新视觉信息。
- **整体含义**：VISOR 提出了一条与 token 压缩正交的效率优化路线：减少“执行哪些层、何时交互”，而不是减少“保留多少视觉 token”。这使得模型在降低计算量的同时，仍能在需要时访问完整视觉细节。

## 2. 方法论

### 2.1 核心思想

- 将 LVLM 层中的交互分解为：
  - **文本-文本交互**：普通 LLM 层即可完成；
  - **文本-图像交叉交互**：用交叉注意力让文本查询视觉 token；
  - **图像-图像交互**：用少量自注意力层更新视觉表示。
- 大部分 LLM 层只处理文本 token；仅在少量层中插入交叉注意力或完整自注意力。
- 交叉注意力负责提供通用视觉上下文，不修改视觉 token；少量自注意力层负责细化视觉表示，支持细粒度推理。

### 2.2 关键技术细节

- **交叉注意力层**：设视觉 token 为 \(V\)，文本 token 为 \(T\)。对于层 \(l\)：
  - 若 \(l \in L_{CA}\)，文本 token 通过 CrossAttn 查询视觉 token，输出残差加入文本流；
  - 否则仅执行文本 token 的普通 Transformer 层；
  - 视觉 token 在交叉注意力-only 变体中始终不变，即 \(V^{(l)}=V^{(0)}\)。
- **选择性自注意力层**：若 \(l \in L_{SA}\)，则执行标准 Transformer 层，同时处理视觉与文本 token，并更新视觉表示 \(V^{(l)}\)。后续交叉注意力层可使用更新后的视觉特征。
- **完整更新规则**：
  - \(l \in L_{SA}\)：执行完整自注意力层，更新视觉和文本；
  - \(l \in L_{CA}\)：执行交叉注意力，文本查询视觉，视觉不更新；
  - 其他层：仅文本自注意力与 FFN。
- **位置信息**：为视觉 token 引入一维深度可分离卷积实现的条件位置嵌入，卷积核大小 7、padding 3，以保留空间位置信息。
- **通用模型训练**：
  1. 先确定最大配置，经验上取交叉注意力层数和自注意力层数各为总层数的 \(1/3\)，预训练一个参考网络；
  2. 系统评估不同自注意力层数量/位置子集，筛选可行配置；
  3. 进行通用微调：每个优化步随机采样一个可行配置，使单一模型支持多种计算预算。
- **自适应推理**：
  - 在问题后追加一个路由 token；
  - 在第一个可跳过自注意力层之前放置 MLP，预测后续应执行的自注意力配置；
  - 采用离线伪标签训练策略：先用通用模型在训练子集上记录各配置的正确性与 token 级损失；筛选达到完整模型准确率至少 99% 的配置，再选择层数最少、聚合损失最低者作为伪标签；用交叉熵训练策略网络；
  - 多问题时保守选择计算成本最高的配置。
- **与 token 压缩结合**：VISOR 与现有 token 剪枝/压缩方法正交，可与 VisionZip、VisPruner 等结合；论文还提出简单 token packing 策略 VISOR-TR。

## 3. 实验设计

- **基础模型**：LLaVA-OV 0.5B，视觉编码器为 SigLIP-400M，语言模型为 Qwen2，2 层 MLP connector。
- **训练数据**：
  - LLaVA-OV 的 4M 预训练知识数据，包括 CC3M、COCO118K、BLIP558K、SynthDog、Evol-Instruct 等；
  - LLaVA-OV Single-Image 3.2M 高质量混合数据；文中指出部分分区未公开，因此实际使用较小集合。
- **训练流程**：两阶段训练。第一阶段冻结其余模型，仅微调新增注意力层；第二阶段全模型微调。共 3 个 epoch，AdamW，无 weight decay，batch size 128，学习率分别为 \(1e-4\) 和 \(1e-5\)。
- **评测数据集**：
  - 粗粒度/“easy”类：RealWorldQA、ScienceQA、GQA、MME、MMSTAR、POPE、TextVQA、AI2D；
  - 细粒度/“hard”类：ChartQA、OCRBench、InfoVQA、DocVQA；
  - 文中还提到 MMBench 等基准，但主表主要展示上述 12 个数据集。
- **对比方法**：
  - 基线 LLaVA-OV；
  - Downsample；
  - VisionZip、VisionZip†；
  - VisPruner；
  - SparseVLM；
  - PyramidDrop；
  - M3；
  - HiRED。
- **统一评测设置**：由于许多方法原为 LLaVA-1.5 或低分辨率任务设计，作者在统一 LLaVA-OV 架构和可用训练数据下重新实现并评测。
- **效率指标**：报告相对 LLaVA-OV 的 FLOPs 节省倍数，主要统计 Transformer 层，不包含视觉编码器 FLOPs；另在 MI300X 上报告实际推理速度。

## 4. 资源与算力

- 文中明确说明训练使用 **16 张 MI300X GPU**，基于 PyTorch 和 DeepSpeed。
- 训练共 3 个 epoch，batch size 128。
- **未明确说明**具体训练总时长、总 GPU 小时数、能耗或推理部署硬件配置细节。
- 模型规模方面，VISOR 的交叉注意力层带来小于 7.5% 的额外参数开销，主要集中在新增线性投影层。

## 5. 实验数量与充分性

- **主实验**：在 12 个视觉语言基准上，与约 9 个代表性基线比较，覆盖 easy 与 hard 两类任务，并报告 FLOPs 节省。
- **组合实验**：评估 VISOR 与 VisionZip、VisPruner、VISOR-TR 在不同 token 压缩率下的组合效果。
- **消融实验**：
  - 不同交叉注意力层数与自注意力层数配置的精度对比；
  - 独立训练模型与通用多配置模型的对比；
  - FLOPs 与真实硬件速度分析；
  - 视觉 token 丢弃敏感性分析、注意力模式与 CKA 特征演化分析。
- **补充实验**：文中提到补充材料包含更大骨干 LLaVA-OV 1.5B 的结果及更多实现细节。
- **充分性评价**：
  - 实验覆盖较广，兼顾粗粒度与细粒度任务，且进行了统一架构重实现，公平性较好；
  - 消融较完整，能支撑“交叉注意力提供上下文、自注意力细化视觉特征”的核心论点；
  - 但主表主要基于 0.5B 模型，更大模型结果放在补充材料；训练数据存在未公开分区，可能影响完全复现；
  - 对比方法的重实现细节和调参公平性仍需结合补充材料判断；
  - FLOPs 指标排除了视觉编码器，实际端到端加速还受实现和硬件影响。

## 6. 主要结论与发现

- **交互具有稀疏性和任务依赖性**：粗粒度任务中图文交互较少，视觉特征变化小；细粒度任务中模型在全网络持续关注图像，并逐步细化视觉表示。
- **交叉注意力单独即可支持粗粒度任务**：约 8 层交叉注意力后性能趋于饱和，并在 easy 任务上匹配或超过部分 token 压缩方法。
- **细粒度任务需要视觉特征更新**：仅交叉注意力不足；加入少量自注意力层后，hard 任务性能显著提升，7 层自注意力配置接近完整模型。
- **通用模型有效**：单一通用 VISOR 模型可支持多种计算预算，性能匹配甚至超过独立训练模型，并支持按样本自适应推理。
- **效率与精度兼顾**：VISOR 单独实现最高约 8.6× FLOPs 节省；与 token reduction 结合可达 18× 甚至约 35–39× 节省，但更激进的 token 压缩会带来 hard 任务性能下降。
- **真实硬件速度提升**：在 MI300X 上，完整 LLaVA-OV 约 0.0738 秒/样本；VISOR 8CA-7SA 约 0.0384 秒/样本，8CA-2SA 约 0.0261 秒/样本；与 token pruning 方法速度接近。
- **总体结论**：VISOR 在多种视觉语言基准上匹配或超过 SOTA，尤其在需要详细视觉理解的困难任务上优势明显，同时显著降低计算成本。

## 7. 优点

- **避免信息瓶颈**：不丢弃视觉 token，保留完整高分辨率视觉信息，区别于 token 剪枝/压缩范式。
- **方法具有正交性**：可与现有 token reduction 方法组合，进一步提升效率。
- **架构设计有针对性**：交叉注意力负责低成本视觉上下文注入，自注意力负责必要的视觉特征细化，分工清晰。
- **单一通用模型支持多预算**：通过配置采样训练，一个模型可覆盖多种计算预算，避免存储多个专用模型。
- **自适应推理**：轻量策略网络按样本复杂度分配视觉计算，符合“按需视觉”的思想。
- **实验较扎实**：覆盖多类基准、easy/hard 分类、消融、真实硬件速度，并在统一架构下重实现对比方法。
- **参数开销较小**：新增交叉注意力层带来的模型规模开销小于 7.5%。

## 8. 不足与局限

- **需要架构修改与训练**：VISOR 不是完全 training-free 方法，需要新增注意力层并进行两阶段微调，部署成本高于纯推理期剪枝方法。
- **自适应策略依赖离线伪标签**：路由策略需要训练子集和伪标签生成，策略泛化到分布外样本或多任务场景仍需验证。
- **多问题场景保守策略可能过度计算**：多问题时选择最高计算成本配置，可能牺牲部分效率。
- **实验覆盖仍有边界**：主实验以 LLaVA-OV 0.5B 为主，更大模型在补充材料；未充分覆盖视频、多图、超长文档或极高分图像等场景。
- **训练数据复现限制**：部分 LLaVA-OV 数据分区未公开，实际训练使用较小集合，可能影响与原始模型及其他方法的严格可比性。
- **效率指标口径**：FLOPs 统计排除视觉编码器；实际加速受 FlashAttention、批大小、内存和实现细节影响。
- **

配置选择与层位置敏感性**：VISOR 的性能依赖交叉注意力层与自注意力层的数量、位置及组合方式；论文虽给出经验比例和系统筛选流程，但最优配置可能随骨干模型、视觉编码器、任务分布和输入分辨率变化，迁移到新模型时通常需要重新搜索配置。
- **理论解释仍以经验分析为主**：论文通过注意力模式、CKA 特征演化和消融实验说明“交叉注意力提供上下文、自注意力细化视觉特征”，但对“为何少量层已足够”“层位置如何影响信息流”的理论刻画仍较有限。
- **自适应路由存在误判风险**：策略网络基于离线伪标签训练，若路由 token 表示或策略网络对分布外样本泛化不足，可能将困难样本分配到计算不足的配置；多问题场景的保守策略可缓解但会增加计算。
- **端到端加速仍受视觉编码器与实现影响**：FLOPs 统计主要覆盖 Transformer 层，视觉编码器计算未纳入；实际部署中还需考虑视觉编码、内存访问、批处理、FlashAttention 和 kernel 实现等因素，因此报告的理论节省倍数不等同于端到端延迟同比例下降。
- **与 token 压缩组合存在性能—效率折中**：VISOR 与 token reduction 方法正交，但更激进的 token 压缩会在细粒度任务上带来明显性能下降，说明组合收益并非无限制叠加。
- **评测范围仍以单图视觉语言任务为主**：主实验集中在单图 VQA、OCR、文档和图表类基准，对视频、多图交错、长文档、超高分辨率图像和交互式多轮场景的覆盖不足。
- **安全性与鲁棒性未充分讨论**：论文主要关注效率与精度，未系统评估稀疏交互是否会影响幻觉、对抗鲁棒性、偏差或安全对齐等属性。

## 9. 可复现性与工程启示

- **可复现性中等偏上**：论文给出了基础模型、训练数据来源、两阶段训练流程、学习率、batch size、GPU 型号和主要超参数；但部分 LLaVA-OV 数据分区未公开，且对比方法的重实现细节、配置搜索空间和伪标签生成细节可能需要结合补充材料才能完全复现。
- **工程启示**：VISOR 表明，在 LVLM 中“保留完整视觉 token 但稀疏化图文交互”是 token 压缩之外的有效降本路径；其模块化设计便于与 token pruning/merging 组合，也适合通过配置采样训练单一多预算模型。
- **部署启示**：若实际场景以粗粒度问答为主，可优先使用较少自注意力层的配置；若包含 OCR、图表、文档等细粒度任务，则需要保留一定数量的自注意力层，并可结合按样本自适应路由。

## 10. 总体评价

VISOR 的核心贡献在于将效率优化从“减少视觉 token 数量”转向“稀疏化视觉—语言交互”，在保留高分辨率视觉信息的同时显著降低 LLM 侧计算量。方法设计清晰、与现有 token 压缩方法正交，实验覆盖较广，尤其在细粒度视觉理解任务上展示了相较 token 压缩范式的优势。其主要局限在于需要架构修改与训练、配置和路由策略依赖经验搜索与离线伪标签、端到端加速受视觉编码器和实现影响，且评测仍以单图任务和 0.5B 规模为主。总体而言，这是一篇问题意识明确、方法有针对性、实验较扎实的高效 LVLM 研究，对后续“按需视觉计算”和多预算推理研究具有较强参考价值。

（完）

---
title: "EvoComp: Learning Visual Token Compression for Multimodal Large Language Models via Semantic-Guided Evolutionary Labeling"
title_zh: EvoComp：通过语义引导进化标签学习多模态大模型的视觉 token 压缩
authors: "Song, Jiafei, Zhou, Fengwei, Qu, Jin, Li, Wenjin Jason, Wu, Tong, Xue, Gengjian, Zhao, Zhikang, Wei, Daomin, Lu, Yichao, Na, Bailin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Song_EvoComp_Learning_Visual_Token_Compression_for_Multimodal_Large_Language_Models_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 9.0
evidence: 面向多模态大模型的视觉 token 压缩，在降低 token 数的同时保持精度
tldr: 针对多模态大模型在高分辨率和多图输入下视觉 token 数量庞大、推理效率受限的问题，本文提出 EvoComp 视觉 token 压缩框架，使用轻量编码器式 Transformer 压缩器联合视觉与文本上下文挑选信息量大且不冗余的 token，并用语义引导的进化标签解决压缩器的有效监督难题。实验表明该方法在显著减少 token 数量的同时保持了任务精度，为 MLLM 高效推理提供了可复用的压缩方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 2390, \"height\": 1980}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 7, \"index\": 2, \"width\": 1000, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 1000, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-song-evocomp-learning-visual-token-compression-for-multimodal-large-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 1000, \"height\": 800}]"
motivation: 多模态大模型在高分辨率和多图场景下视觉 token 数量过多，推理效率成为瓶颈。
method: 提出轻量编码器式 Transformer 压缩器，结合视觉与文本上下文筛选信息量大且不冗余的视觉 token，并用语义引导的进化标签提供监督。
result: 在显著降低视觉 token 数量的同时保持了下游视觉语言任务的准确率。
conclusion: 为高分辨率多图场景下的 MLLM 推理加速提供了保精度的 token 压缩路径。
---

## Abstract
Recent Multimodal Large Language Models (MLLMs) have demonstrated strong performance on vision-language understanding tasks, yet their inference efficiency is often hampered by the large number of visual tokens, particularly in high-resolution or multi-image scenarios. To address this issue, we propose EvoComp, a visual token compression framework that significantly reduces token count while preserving task accuracy. EvoComp introduces a lightweight encoder-only transformer-based compressor that selects the most informative and non-redundant visual tokens by jointly considering visual and textual contexts. A core challenge lies in providing effective supervision for training the compressor. To this end, we design an evolutionary labeling strategy that searches for token subsets minimizing the MLLM's output loss, while enforcing semantic diversity through vocabulary-based token grouping. We further train the compressor using a tailored loss function combining the GHM loss to mitigate class and difficulty imbalance, and a cosine similarity regularization to encourage semantic separation between retained and discarded tokens. Extensive experiments across multiple vision-language benchmarks show that EvoComp outperforms existing methods based on attention or similarity heuristics. Notably, it retains 99.3% of the original accuracy under 3x token compression and delivers up to 1.6x speedup on mobile devices.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：多模态大模型（MLLM）在视觉语言理解、高分辨率图像、多图推理和视频理解等任务上表现突出，但视觉 token 数量常达数百至数千，导致注意力计算、显存占用和推理延迟显著增加，尤其在移动端/边缘设备上成为部署瓶颈。
- **核心问题**：视觉表示存在大量冗余，如何在不显著损失任务精度的前提下压缩视觉 token，并让 token 选择同时具备**任务相关性**和**非冗余性**。
- **现有方法局限**：
  - 基于注意力分数的方法存在位置偏差，且可能与 FlashAttention 等高效算子不兼容；
  - 基于相似度的方法能去冗余，但可能保留“多样但不重要”的 token；
  - 文本条件方法虽引入 prompt 信息，但仍多依赖注意力启发式，未直接优化 MLLM 输出正确性。
- **整体含义**：论文提出 **EvoComp**，用轻量压缩器联合视觉与文本上下文学习 token 保留决策，并通过“语义引导的进化标签”构造高质量监督，使 token 选择直接对齐 MLLM 的任务损失，实现可插拔、保精度、可迁移的视觉 token 压缩。

## 2. 方法论

### 2.1 核心思想

- 在 MLLM 的**对齐模块与 LLM 之间**插入一个轻量压缩器，输入对齐后的视觉 token 和文本 token，输出每个视觉 token 的保留概率。
- 压缩器不修改视觉编码器、对齐模块或 LLM 本身，支持 **plug-and-play** 部署。
- 关键挑战是缺少 token 级重要性标签，因此用**进化算法搜索二值保留掩码**，以 MLLM 任务损失为目标构造监督信号。
- 为消除语义冗余，引入**基于词表嵌入的语义分组策略**，限制每组只保留一个 token，从而缩小搜索空间并提升多样性。

### 2.2 语义引导的进化标签构建

- 给定视觉 token 集合 \(V=\{v_i\}_{i=1}^n\) 和文本 token 集合 \(T=\{t_i\}_{i=1}^m\)，目标是搜索二值掩码 \(m\in\{0,1\}^n\)，使保留视觉 token 与全部文本 token 输入 LLM 后，响应 token 上的任务损失最小。
- **语义分组**：
  - 使用 LLM 词表嵌入 \(E=\{e_j\}_{j=1}^c\) 作为语义锚点；
  - 计算每个视觉 token 与词表嵌入的余弦相似度；
  - 若两个视觉 token 的最近词表嵌入相同，则归入同一语义组；
  - 每个组内只允许保留一个 token，即子掩码为 one-hot，组合成全局掩码。
- **进化搜索流程**：
  - 初始化种群大小 \(q=48\) 的候选掩码；
  - 并行评估每个掩码对应的 LLM 任务损失；
  - 选择损失最低的 top-\(p=12\) 个作为父代；
  - 交叉概率 0.9：取一个父代前半部分子掩码和另一个父代后半部分子掩码组合；
  - 变异概率 0.2：对每个子掩码，将其中唯一的 1 向左或右移动一位；
  - 迭代 \(L=10\) 轮，最终选择损失最低的掩码作为该样本的监督标签。
- 该搜索不依赖反向传播，可适配不同任务、约束和 MLLM 架构；论文称评估可批处理并跨 GPU 扩展。

### 2.3 压缩器结构与训练损失

- **压缩器结构**：单层 encoder-only Transformer + 线性分类器；使用双向注意力建模视觉与文本 token 交互，并加入输入到输出的 skip connection。
- 输入视觉 token 和文本 token（训练标签构建时不含 gold response），输出视觉 token 的保留概率。
- **损失函数**：
  - **GHM 损失**：针对保留/丢弃 token 的类别不平衡和难度不平衡，按梯度密度动态降权易分负样本和极端困难样本；
  - **余弦相似度损失**：惩罚被保留 token 与被丢弃 token 表示之间的余弦相似度，促使压缩器区分语义相似但重要性不同的 token；
  - 总损失为 \(L = L_{\text{GHM-C}} + \alpha L_{\text{CS}}\)，\(\alpha\) 为平衡系数。
- **推理阶段**：压缩器单次前向输出保留概率，按目标压缩率选择 top-\(r\) 个 token；剪枝可放在 LLM 之前（\(l=0\)）或 LLM 第 2 层之后（\(l=2\)），以权衡速度与精度。

## 3. 实验设计

- **评估模型**：
  - LLaVA-1.5-7B、LLaVA-1.5-13B；
  - LLaVA-NeXT-7B，用于高分辨率场景；
  - Qwen2.5-VL-7B，用于跨模型压缩器迁移验证。
- **训练数据**：使用 LLaVA-1.5 指令微调混合数据集的子集构造标签并训练压缩器；针对每个目标 MLLM 构造对应标签数据集。
- **评测基准**：GQA、MMBench/MMBench-CN、POPE、VQAv2、VizWiz，共 6 个视觉语言理解基准。
- **对比方法**：
  - 注意力类：FastV、HiRED、GlobalCom2；
  - 相似度/冗余类：PruMerge、VisionZip、DART；
  - 文本条件类：SparseVLM、PyramidDrop、MustDrop；
  - 另对比 DART 的 LLM 前剪枝版本 \(l=0\)。
- **主要实验设置**：
  - LLaVA-1.5-7B：保留 192/128/64 个 token，对应约 3×/4.5×/9× 压缩；
  - LLaVA-NeXT-7B：从 2880 个 token 压缩到 160 个，约 18× 压缩；
  - 跨模型 token 选择迁移：LLaVA-1.5-7B 选择结果迁移到 13B；
  - 跨模型压缩器迁移：LLaVA-1.5-7B 训练压缩器迁移到 Qwen2.5-VL-7B；
  - GPU 推理加速：A100-80G 上测 LLaVA-NeXT-7B 的 POPE 延迟；
  - 移动端推理：智能手机 NPU 上测 LLaVA-1.5-7B 总延迟；
  - 消融：标签质量、文本输入、损失函数组合。

## 4. 资源与算力

- 论文**未明确说明训练压缩器或构造进化标签所使用的 GPU 型号、数量、训练时长和能耗**。
- 文中明确提到的硬件资源包括：
  - 推理测速使用 **NVIDIA A100-80G GPU**；
  - 移动端部署使用带专用 NPU 的智能手机，并按标准端侧优化与编译流程执行。
- 标签构建需要大量 LLM 前向评估：每个样本初始种群 48、迭代 10 轮，论文强调可批处理并跨 GPU 扩展，但未给出实际 wall-clock 成本或总算力开销。
- 训练细节称见 Appendix A，但提供的正文中未包含具体算力信息。

## 5. 实验数量与充分性

- **实验数量概览**：
  - 主实验表 1：LLaVA-1.5-7B 在 3 种保留 token 数下对比约 10 种方法；
  - 表 2：LLaVA-NeXT-7B 极端压缩对比约 8 种方法；
  - 表 3：LLaVA-1.5-7B 到 13B 的 token 选择迁移；
  - 图 3：压缩器从 LLaVA-1.5-7B 迁移到 Qwen2.5-VL-7B；
  - 图 4：GPU 上精度-延迟权衡；
  - 表 4：移动端延迟；
  - 表 5：多组消融，包括随机标签、DPC-KNN、无文本输入、不同损失组合等。
- **充分性判断**：
  - 覆盖多个模型、6 个基准、多种压缩率、跨模型迁移、GPU/移动端加速和消融，整体较充分；
  - 但未报告多次运行的方差、置信区间或统计显著性；
  - 部分基线结果可能直接取自原论文，未说明是否在完全相同实现和硬件条件下复现；
  - 迁移实验主要展示部分基准或曲线，覆盖范围有限；
  - 标签搜索和压缩器训练的总成本未量化，难以评估实际训练开销。

## 6. 主要结论与发现

- EvoComp 在多个压缩率下平均优于注意力、相似度和文本条件启发式方法。
- LLaVA-1.5-7B 上：
  - 保留 192 token（约 3× 压缩）时，EvoComp \(l=2\) 平均保留 **99.3%** 原始精度；
  - 保留 64 token（约 9× 压缩）时，EvoComp \(l=0\) 平均保留 **94.9%** 原始精度。
- LLaVA-NeXT-7B 上，从 2880 压缩到 160 token（约 18×）仍保留 **92.1%** 基线精度。
- 压缩器选择的 token 具有跨模型迁移性：LLaVA-1.5-7B 的选择结果用于 13B 仍有效；压缩器迁移到 Qwen2.5-VL-7B 也保持竞争力。
- 推理加速显著：
  - A100 上 LLaVA-NeXT-7B 的 prefill 从 175 ms 降至 43 ms，约 **4.1×**；总运行时间从 246 ms 降至 93 ms，约 **2.6×**；
  - 手机端总延迟最高约 **2.0×** 加速，视觉编码+压缩+LLM prefill 组合约 **2.2×** 加速。
- 消融表明：进化标签优于随机标签和 DPC-KNN 标签；文本上下文有增益；GHM 损失和余弦相似度损失均重要，去掉 GHM 损失影响更大。

## 7. 优点

- **监督信号直接对齐任务目标**：用 MLLM 输出损失搜索 token 掩码，而非仅依赖注意力或相似度代理指标。
- **语义分组兼顾多样性与搜索效率**：用词表嵌入锚点分组，每组只保留一个 token，既减少冗余又缩小搜索空间。
- **损失设计针对性强**：GHM 缓解正负样本和难度不平衡，余弦损失强化保留/丢弃 token 的表示分离。
- **可插拔部署**：压缩器位于对齐模块与 LLM 之间，不修改原 MLLM，支持 \(l=0\) 或中间层剪枝。
- **跨模型迁移能力**：token 选择和压缩器均展示一定跨模型泛化性，有利于实际系统复用。
- **端侧验证**：除 GPU 外还在手机 NPU 上测速，强调实际部署价值。

## 8. 不足与局限

- **标签构造成本可能较高**：

- **标签构造成本可能较高**：每个训练样本需在初始种群 48、迭代 10 轮的设置下多次评估 MLLM 任务损失，虽可批处理并跨 GPU 扩展，但总体前向次数仍远高于普通监督训练；论文未给出 wall-clock 时间、GPU 数量和总算力，实际复现与大规模扩展成本不透明。
- **标签质量依赖搜索超参数与任务损失**：种群规模、迭代轮数、交叉/变异概率、语义分组粒度等均可能影响最终掩码；论文虽做了标签来源消融，但未系统分析这些超参数对精度和成本的影响。
- **语义分组依赖词表嵌入的适用性**：用 LLM 词表嵌入作为视觉 token 的语义锚点是一种启发式近似，可能对细粒度视觉差异、非物体中心场景或词表覆盖不足的领域不够敏感；每组仅保留一个 token 也可能在需要多 token 表达同一语义区域时造成信息损失。
- **压缩器仍引入额外模块与训练流程**：虽然推理时轻量且可插拔，但需要为不同目标 MLLM 构造标签并训练压缩器，部署链路比纯训练-free 剪枝方法更复杂；跨模型迁移虽有效，但论文主要展示部分基准，泛化边界仍需更多验证。
- **评测统计严谨性有限**：未报告多次运行的方差、置信区间或显著性检验；部分基线结果可能来自原论文，未说明是否在完全相同实现、提示模板和硬件条件下复现，因此方法间微小差异的稳健性需谨慎解读。
- **实验覆盖仍有扩展空间**：主要集中在 LLaVA 系列和 Qwen2.5-VL-7B，缺少对更多架构、视频理解、多图推理、文档/OCR 高分辨率场景以及更大规模模型的系统验证；移动端仅报告延迟，未充分展示端侧精度与功耗权衡。
- **中间层剪枝的机制解释有限**：论文比较了 \(l=0\) 与 \(l=2\) 剪枝位置，但对为何不同压缩率下最优剪枝位置不同、压缩器决策与 LLM 中间层表示如何交互，分析仍偏实验性。
- **潜在伦理与部署风险**：token 压缩可能放大对细粒度视觉信息的遗漏，在医疗、安防、无障碍等高风险场景中，平均基准精度保持并不等于关键细节可靠保留；论文未讨论此类失效模式与安全评估。

## 9. 总体评价与适用场景

- **总体评价**：EvoComp 的核心贡献在于把视觉 token 选择从“注意力/相似度启发式”推进到“以 MLLM 任务损失为监督的可学习压缩器”，并通过语义分组进化搜索缓解 token 级标签缺失问题。方法设计完整，兼顾非冗余性、任务相关性和部署可插拔性，在多个压缩率和模型上取得有竞争力的精度保持与加速效果。
- **适用场景**：适合需要在高分辨率图像、多图或视频输入下降低视觉 token 开销的 MLLM 推理系统，尤其是希望不改动原模型权重、可在 LLM 前或中间层插入剪枝模块的 GPU/端侧部署场景。
- **使用前提**：需要为目标模型准备一定规模的标签构造与压缩器训练流程；若任务对细粒度视觉细节高度敏感，或训练算力受限，应结合更高保留率、任务特定验证集和失败案例分析谨慎采用。

（完）

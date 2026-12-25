---
title: "VISion On Request: Enhanced VLLM efficiency with sparse, dynamically selected, vision-language interactions"
title_zh: 按需而视：以稀疏动态选取的视觉-语言交互提升VLLM效率
authors: "Bulat, Adrian, Baldrati, Alberto, Metaxas, Ioannis Maniadis, Ouali, Yassine, Tzimiropoulos, Georgios"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Bulat_VISion_On_Request_Enhanced_VLLM_efficiency_with_sparse_dynamically_selected_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 不做视觉Token压缩，而是稀疏化图文交互以保留高分辨率Token
tldr: 该文指出主流视觉Token削减方法会造成信息瓶颈，损害需要细粒度理解与推理的任务表现。作者提出VISOR，不再压缩图像，而是保留全部高分辨率视觉Token，仅让语言模型通过少量动态挑选的视觉Token与之交互，从而稀疏化图文交互。实验表明该方法在显著降低推理成本的同时保持了高分辨率细粒度理解能力，为大视觉语言模型的效率与精度平衡提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 2925, \"height\": 3137}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 536, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 528, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 528, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1228, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 846, \"height\": 748}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 1024, \"height\": 768}]"
motivation: 视觉Token削减会造成信息瓶颈，损害细粒度理解与推理任务的表现。
method: 保留完整高分辨率视觉Token，仅让语言模型与动态选取的少量视觉Token交互。
result: 在降低推理成本的同时维持了高分辨率细粒度任务的理解性能。
conclusion: 稀疏交互可作为替代Token压缩的效率方案，避免视觉信息丢失。
---

## Abstract
Existing approaches for improving the efficiency of Large Vision-Language Models (LVLMs) are largely based on the concept of visual token reduction. This approach, however, creates an information bottleneck that impairs performance, especially on challenging tasks that require fine-grained understanding and reasoning. In this work, we challenge this paradigm by introducing VISion On Request (VISOR), a method that reduces inference cost without discarding visual information. Instead of compressing the image, VISOR improves efficiency by sparsifying the interaction between image and text tokens. Specifically, the language model attends to the full set of high-resolution visual tokens through a small, strategically placed set of attention layers: general visual context is provided by efficient cross-attention between text-image, while a few well-placed and dynamically selected self-attention layers refine the visual representations themselves, enabling complex, high-resolution reasoning when needed. Based on this principle, we first train a single universal network on a range of computational budgets by varying the number of self-attention layers, and then introduce a lightweight policy mechanism that dynamically allocates visual computation based on per-sample complexity. Extensive experiments show that VISOR drastically reduces computational cost while matching or exceeding state-of-the-art results across a diverse suite of benchmarks, and excels in challenging tasks that require detailed visual understanding.

---

## 论文详细总结（自动生成）

# VISOR 论文结构化中文总结

## 1. 核心问题与整体含义（研究动机与背景）

- **背景**：大型视觉语言模型（LVLM，如 LLaVA-OV）的推理成本主要由海量视觉 token 驱动；高分辨率图像（例如 384×384 切块，每块 729 个 token）使自注意力计算量随序列长度二次增长。
- **现有范式及其问题**：主流效率方案是**视觉 token 削减/压缩**，即在测试时动态剪枝、合并 token，或训练专用压缩器。这类方法在粗粒度理解任务上有效，但会造成**信息瓶颈**，在需要细粒度视觉理解与推理的困难任务（如 DocVQA、ChartQA、InfoVQA、OCRBench）上性能明显下降。
- **核心转向**：论文挑战 token 削减范式，提出 **VISOR（VISion On Request）**——**不丢弃任何视觉信息**，而是**稀疏化图像 token 与文本 token 之间的交互**，即减少执行视觉相关计算的层数，而非减少视觉 token 数量。
- **核心观察**（基于对 LLaVA-OV 内部机制的分析）：
  - 文本与图像的跨模态交互是**稀疏的**，呈**锯齿状（saw-tooth）** 分布，且**高度依赖任务**（SQA 等简单任务交互稀疏，DocVQA 等困难任务贯穿全网）。
  - 视觉特征在简单任务中几乎不变（CKA > 0.9），在困难任务中**逐步细化**（CKA 降至 0.6），且细化呈**分阶段聚类**。
  - 丢弃视觉 token 的敏感性实验显示数据集自然分为“**简单/粗粒度**”与“**困难/视觉敏感**”两类，说明**一刀切的计算预算并非最优**。

## 2. 方法论

### 2.1 核心思想
- 将标准 LVLM 层分解为 **图像-图像（image-image）** 与 **文本-图像（cross-modal）** 交互；大多数 LLM 层只处理文本 token，仅在少量战略位置插入**跨注意力（CA）层**与**自注意力（SA）层**，使模型仍可访问**完整高分辨率视觉 token**，但计算开销大幅降低。

### 2.2 关键技术细节
- **跨注意力（Cross-Attention）提供高效视觉上下文**：
  - 设 $L_{CA}$ 为执行跨注意力的层集合。文本 token 作为 query，视觉 token 作为 key/value，输出残差加入文本流；视觉 token **从不被更新**（$V^{(l)} = V^{(0)}$）。
  - 计算复杂度由 $O((N_v+N_t)^2 d)$ 降至 $O(N_t N_v d)$，且文本自注意力层完全独立于 $N_v$。
  - 为保留视觉 token 的空间位置信息，采用 **1D 深度可分离卷积（kernel=7, padding=3）** 实现条件位置编码（借鉴 CPVT 思想）。
- **选择性自注意力（Selective Self-Attention）细化视觉特征**：
  - 设 $L_{SA}$ 为执行完整自注意力的层集合。在 $l \in L_{SA}$ 时，标准 Transformer 层同时更新视觉与文本 token；后续 CA 层可访问**更新后的高层视觉特征**，从而实现从低层到高层的视觉特征渐进细化。
  - 完整更新规则（Eq. 3）：$l \in L_{SA}$ 时执行完整 TL；$l \in L_{CA}$ 时执行 CrossAttn + 文本 TL；其余仅执行文本 TL。
- **通用模型训练（多预算单模型）**：
  1. **限定配置空间**：经验上设 $|L_{CA}| = |L_{SA}| = L/3$ 为性能上界，先预训练最大配置模型作为参考。
  2. **识别可行子网络**：系统评估不同 SA 层数与子集组合（CA 层始终执行），筛除导致性能崩溃的配置。
  3. **通用微调**：借鉴 Once-for-All 思路，每步随机采样一个可行配置进行训练，得到可适配多计算预算的单一通用模型。
- **自适应推理（Adaptive Inference）**：
  - 在问题后附加**路由 token（routing token）**，在首个可跳过 SA 块之前放置 MLP 策略网络，预测应执行多少个 SA 层。
  - 采用**离线伪标签**训练策略网络：先运行通用模型记录各配置正确性与 token 级 loss；筛选达到完整模型 **99% 准确率**的配置；从中选**层数最少且 loss 最低**者作为伪标签；用交叉熵训练策略网络。
  - 多问题时保守选择**计算成本最高**的预测配置。
- **与 token 削减正交结合**：可叠加 VisionZip、VisPruner，或自研 token packing 策略（VISOR-TR）。

## 3. 实验设计

- **基座模型**：LLaVA-OV（0.5B），SigLIP-400M 视觉编码器 + Qwen2 LLM + 2 层 MLP 连接器；384×384 切块，729 视觉 token；CA/SA 层各最多 1/3。
- **训练数据**：LLaVA-OV 原配数据——4M 预训练知识数据（CC3M、COCO118K、BLIP558K、SynthDog、Evol-Instruct 合成标注）+ 3.2M 高质量单图数据（80+ 数据集混合）；因部分分区未公开，实际使用较小集。
- **评测数据集（13 个）**：
  - **Easy（8 个）**：RealWorldQA、ScienceQA、GQA、MME、MMSTAR、POPE、TextVQA、AI2D。
  - **Hard（4 个）**：ChartQA、OCRBench、InfoVQA、DocVQA。
  - 分类依据为第 3 节的视觉敏感度实验。
- **对比方法**：Downsample、VisionZip（含带 † 微调版）、VisPruner、SparseVLM、PyramidDrop、M3、HiRED；均在同一 LLaVA-OV 架构与数据下**重新实现**以公平对比。
- **指标**：各数据集准确率（MME 为分数，除以 20 归一化）+ 相对 LLaVA-OV 的**平均 FLOPs 节省**（不含视觉编码器）。

## 4. 资源与算力

- **硬件**：16 张 **MI300X GPU**。
- **训练框架**：PyTorch + DeepSpeed；AdamW 优化器（无 weight decay），batch size 128。
- **训练流程**：两阶段——第一阶段冻结其余部分、仅微调新注意力层，学习率 $10^{-4}$；第二阶段全模型微调，学习率 $10^{-5}$；共 3 个 epoch。
- **推理测速**：在 MI300X 上实测——LLaVA-OV 为 0.0738 s/sample，VisionZip/VisPruner（8×）为 0.0274 s/sample，VISOR（8CA-7SA）0.0384 s/sample，VISOR（8CA-2SA）0.0261 s/sample。
- **未明确说明**：论文未给出训练总时长（小时/天）或总 GPU-hours，仅给出 GPU 型号与数量。

## 5. 实验数量与充分性

- **主要实验组数**：
  - 表 1：13 个数据集 × 9 种方法的主对比。
  - 表 2：VISOR 与 3 种 token 削减方法（含 VISOR-TR 2×/4×）的 5 组组合实验。
  - 表 3：SA/CA 层数配置消融（6 组：0CA/6CA/8CA/10CA × 0/2/4/7SA）。
  - 表 4：独立训练 vs 通用模型对比（2 配置 × 2 训练方式）。
  - 图 1：FLOPs–准确率帕累托曲线；图 2：3 个数据集的跨模态注意力分布；图 3：3 个数据集的 CKA 演化；图 4：层丢弃敏感性（数据集分布 + 相关性）。
  - 补充材料：含 LLaVA-OV 1.5B 更大 backbone 结果、消融可视化与更多分析。
- **充分性评估**：
  - **优点**：覆盖粗/细粒度两类任务、13 个数据集、多维度消融（架构、组合、训练方式、效率），且对既有方法做了统一架构重实现，**公平性较好**。
  - **局限**：主实验仅基于 0.5B 规模（1.5B 仅在补充材料）；未系统报告训练总时长与能耗；对 policy 网络自身的准确率/校准分析较简略。

## 6. 主要结论与发现

- **跨模态交互稀疏、锯齿状、任务依赖**；粗任务可依赖静态视觉特征，复杂任务需在 LLM 内部动态细化视觉特征。
- **仅跨注意力（CA）** 足以支撑粗粒度任务（8 层左右性能饱和），但在困难任务上明显不足；加入少量 **SA 层（7 层）** 即可接近完整模型，验证“视觉特征细化”的必要性。
- VISOR 实现 **8.6× FLOP 节省**，Easy 平均 63.6 / Hard 平均 58.4，优于所有 token 削减基线；VISOR-TR 达 **18× FLOP 节省**（叠加 token 削减最高约 35–39×），仍保持 SOTA 精度。
- 在困难任务（ChartQA 65.2、OCRBench 61.8、DocVQA 68.9）上显著超越 VisionZip、HiRED、M3 等方法，体现“无信息瓶颈”的优势。
- **通用模型匹配甚至超过独立训练模型**，且兼具自适应推理灵活性；通用训练还起到正则化作用。
- 模型大小开销：CA 层引入 **< 7.5%** 的额外参数（集中于线性投影层）。
- FLOPs 节省与实测速度提升相关性良好，兼容 FlashAttention 等高效实现。

## 7. 优点

- **视角新颖且正交**：从“削减 token”转向“稀疏化交互层”，保留完整高分辨率视觉信息，从根本上规避信息瓶颈，可与既有 token 压缩方法叠加。
- **动机分析扎实**：通过注意力分布、CKA 特征演化、层丢弃敏感性三组分析，为方法设计提供清晰的经验依据，并提出“简单/困难”任务分类的量化支撑。
- **单一通用模型 + 自适应路由**：避免为每个预算单独训练/存储模型；离线伪标签策略较稳定，解决在线路由训练不稳定的问题。
- **效率报告完整**：同时报告 FLOPs 与真实 GPU 时延，并明确排除视觉编码器开销，较为透明。
- **公平对比**：将不同架构的基线在统一 LLaVA-OV 设置下重实现，减少“跨架构比较”偏差。

## 8. 不足与局限

- **模型规模覆盖有限**：主实验仅 0.5B，1.5B 结果放在补充材料，更大规模（7B+）的泛化性未验证。
- **训练成本不低**：仍需两阶段全模型微调，且需要预先枚举可行子网络配置；未报告总训练时长/能耗，实际部署成本不易评估。
- **显存问题未充分讨论**：虽然 FLOPs 大幅下降，但**全部高分辨率视觉 token 仍保留在内存中**，显存峰值与长上下文场景下的收益可能受限；论文主要报告 FLOPs 与时延，未系统分析显存。
- **自适应路由的偏差风险**：伪标签基于训练子集、以 99% 准确率为阈值，可能在分布外样本上过于保守或激进；多问题保守策略可能牺牲平均效率。
- **实验覆盖**：基准集中在单图 VQA/OCR/Doc 类任务，未涉及多图、视频、长文本多轮对话等场景；缺少与最新同类工作（如 AVG-LLaVA 等自适应粒度方法）在同等条件下的直接对比。
- **“简单/困难”分类依赖人工设定**：分类基于层丢弃敏感性实验的经验划分，可能存在任务边界模糊、泛化到新数据集需重新标定的问题。

（完）

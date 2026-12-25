---
title: "VISion On Request: Enhanced VLLM efficiency with sparse, dynamically selected, vision-language interactions"
title_zh: 按需视觉：以稀疏动态选择的视觉-语言交互提升视觉大模型效率
authors: "Bulat, Adrian, Baldrati, Alberto, Metaxas, Ioannis Maniadis, Ouali, Yassine, Tzimiropoulos, Georgios"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Bulat_VISion_On_Request_Enhanced_VLLM_efficiency_with_sparse_dynamically_selected_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 在保留高分辨率视觉token的前提下提升效率，指出视觉token压缩的瓶颈
tldr: 该文指出主流的视觉token削减方法会形成信息瓶颈，损害需要细粒度理解与推理的任务表现。作者提出VISOR，不压缩图像，而是让语言模型通过少量动态选取的交互位与完整高分辨率视觉token交互，从而降低推理开销。实验表明该方法在保持甚至提升细粒度任务精度的同时显著减少计算成本。其意义在于为多模态大模型效率与精度的权衡提供了新范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 2925, \"height\": 3137}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 690, \"height\": 490}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 536, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 528, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 528, \"height\": 422}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1228, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 846, \"height\": 748}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-bulat-vision-on-request-enhanced-vllm-efficiency-with-sparse-dynamically-selected-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 1024, \"height\": 768}]"
motivation: 现有视觉大模型效率方法依赖视觉token削减，造成信息瓶颈并损害细粒度理解。
method: 提出VISOR，不压缩图像，而是稀疏化图像与文本token间的动态选取交互。
result: 实验显示在显著降低推理成本的同时保持了高分辨率细粒度任务的性能。
conclusion: 稀疏交互比直接丢弃视觉token更能兼顾多模态效率与细节感知能力。
---

## Abstract
Existing approaches for improving the efficiency of Large Vision-Language Models (LVLMs) are largely based on the concept of visual token reduction. This approach, however, creates an information bottleneck that impairs performance, especially on challenging tasks that require fine-grained understanding and reasoning. In this work, we challenge this paradigm by introducing VISion On Request (VISOR), a method that reduces inference cost without discarding visual information. Instead of compressing the image, VISOR improves efficiency by sparsifying the interaction between image and text tokens. Specifically, the language model attends to the full set of high-resolution visual tokens through a small, strategically placed set of attention layers: general visual context is provided by efficient cross-attention between text-image, while a few well-placed and dynamically selected self-attention layers refine the visual representations themselves, enabling complex, high-resolution reasoning when needed. Based on this principle, we first train a single universal network on a range of computational budgets by varying the number of self-attention layers, and then introduce a lightweight policy mechanism that dynamically allocates visual computation based on per-sample complexity. Extensive experiments show that VISOR drastically reduces computational cost while matching or exceeding state-of-the-art results across a diverse suite of benchmarks, and excels in challenging tasks that require detailed visual understanding.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）的推理成本主要来自大量高分辨率视觉 token，且成本随图像分辨率急剧上升。
- **现有范式的问题**：主流效率方法（token 剪枝/合并、学习式压缩器）通过削减视觉 token 数量降本，但会形成**信息瓶颈**，在需要细粒度理解与推理的困难任务（如 DocVQA、ChartQA、InfoVQA）上性能明显下降。
- **本文立场**：提出正交思路——**不丢弃任何视觉信息**，而是稀疏化"图像 token 与文本 token 之间的交互"。核心观察是：查询/答案 token 仅在少数关键层稀疏地与视觉 token 交互，且这种交互模式高度依赖任务复杂度。
- **整体含义**：为 LVLM 效率—精度权衡提供新范式：保留完整高分辨率视觉上下文，通过"按需"执行少量视觉相关层来节省计算。

## 2. 方法论（VISOR）

- **核心思想**：把标准 Transformer 层拆解为 image-image 与 text-image 两类交互；大多数层只处理文本 token，仅在少量战略位置插入交叉注意力（CA）与自注意力（SA）层。
- **三类层的更新规则**（文字化公式）：
  - 若层 $l \in \mathcal{L}_{SA}$：执行完整 Transformer 层，同时更新视觉与文本 token；
  - 若层 $l \in \mathcal{L}_{CA}$：文本作为 query、视觉作为 key/value 做交叉注意力，输出残差加到文本流，**视觉 token 不更新**；
  - 其他层：仅对文本 token 做自注意力 + FFN，视觉 token 保持不变。
- **交叉注意力层**：均匀分布，成本仅 $O(N_t N_v d)$（远低于全自注意力的 $O((N_t+N_v)^2 d)$），提供通用视觉上下文；视觉 token 始终保留完整高分辨率集合。
- **选择性自注意力层**：少量 SA 层负责**精炼视觉表征**，使后续 CA 层能访问更高层视觉特征，从而支持细粒度推理。
- **位置编码**：借鉴条件位置编码，用 1D 深度可分离卷积（kernel=7, padding=3）为视觉 token 保留位置信息。
- **通用模型训练（三阶段）**：
  1. 确定最大配置 $|\mathcal{L}_{CA}|=|\mathcal{L}_{SA}|=L/3$，预训练参考网络；
  2. 系统评估不同 SA 子集，筛出"可行配置"（保持高性能的子网络）；
  3. 通用微调：每步随机采样一个可行配置训练，得到单模型多预算能力（类似 once-for-all 思想）。
- **自适应推理**：在问题后追加 routing token，在第一个可跳过 SA 层前放置 MLP 预测最优配置；采用**离线伪标签**训练策略网络（先跑通用模型记录各配置正确率与 token 级 loss，筛选达到全模型 99% 精度的最省配置作为标签，用交叉熵训练）。多问题时保守取最高成本配置。
- **与 token 削减结合**：提出 VISOR-TR（token packing），并可与 VisionZip、VisPruner 等叠加，进一步降本。

## 3. 实验设计

- **骨干模型**：LLaVA-OV（0.5B），SigLIP-400M 视觉编码器 + Qwen2 LLM + 2 层 MLP connector；384×384 patch，每图 729 视觉 token。
- **训练数据**：LLaVA-OV 的 4M 预训练知识数据 + Single-Image 3.2M 高质量数据（部分未公开，实际用 GitHub 定义的较小集合），两阶段训练。
- **评测基准（13 个）**：RealWorldQA、ScienceQA、GQA、MME、MMSTAR、MMBench、POPE、AI2D、ChartQA、TextVQA、InfoVQA、OCRBench、DocVQA；按论文动机划分为 **easy**（粗粒度视觉）与 **hard**（细粒度视觉）两类。
- **对比方法**：Downsample、VisionZip、VisionZip†、VisPruner、SparseVLM、PyramidDrop、M3、HiRED 等，均在统一 LLaVA-OV 架构下重实现/评测。
- **消融实验**：CA/SA 层数变化（Table 3）、与 token 削减结合（Table 2）、独立训练 vs 通用训练（Table 4）、FLOPs 与实机速度分析。
- **补充材料**：包含 LLaVA-OV 1.5B 骨干结果与更多可视化。

## 4. 资源与算力

- **硬件**：16 张 MI300X GPU。
- **软件**：PyTorch + DeepSpeed。
- **训练配置**：AdamW（无 weight decay），batch size 128，两阶段学习率 1e-4 / 1e-5，共 3 个 epoch。
- **训练时长**：论文**未明确给出**具体训练小时数/天数；仅报告了硬件与超参。
- **推理测量**：在 MI300X 上实测，LLaVA-OV 0.0738 s/sample，VISOR（8CA-7SA）0.0384 s/sample，（8CA-2SA）0.0261 s/sample。

## 5. 实验数量与充分性

- **规模**：13 个 benchmark、8+ 个基线、3 组主要消融表 + 效率/速度分析 + 补充材料（含 1.5B 骨干）。
- **充分性**：
  - 覆盖粗/细粒度两类任务，并给出任务敏感性的动机实验（注意力分布、CKA 表征演化、视觉 token dropout），动机—方法—验证链条完整。
  - 消融覆盖 CA/SA 层数、token 削减组合、通用 vs 独立训练，较全面。
- **公平性**：
  - 基线在统一架构与（尽可能）统一训练数据下重实现，横向可比性较好；
  - 但 VISOR 需要额外训练，部分基线为 training-free，训练成本不对等；
  - FLOPs 仅计 Transformer 层，不含视觉编码器（各方法共用，可接受）；
  - easy/hard 划分由论文自身 dropout 实验定义，存在一定自定义偏差。

## 6. 主要结论与发现

- **效率**：VISOR 最高约 **8.6× FLOP 节省**；与 token 削减结合（VISOR-TR）最高约 **18×**（Table 1），进一步叠加 VisionZip/VisPruner 可达 **35–39×**（Table 2），精度仅小幅下降。
- **精度**：easy 任务匹配或超越 SOTA；hard 任务全面超越基线（如 DocVQA 68.9 vs M3 65.4；ChartQA 65.2 vs M3 64.7）。
- **CA/SA 作用分化**：仅 CA 在 easy 任务上约 8 层即饱和，但在 hard 任务明显不足；加入 SA 后 hard 性能大幅提升，7 层 SA 已接近全模型。
- **通用模型**：单一通用模型在多预算下匹配甚至**超过**独立训练模型，具有正则化效应。
- **模型开销**：CA 层引入的参数量开销 <7.5%，集中在投影层。
- **实机速度**：与 FLOPs 节省趋势一致，VISOR 在 8CA-2SA 配置下快于 8× token 剪枝基线（0.0261 vs 0.0274 s/sample）。

## 7. 优点

- **范式创新**：从"减 token"转向"减交互层"，不丢弃视觉信息，天然规避信息瓶颈，与 token 压缩正交可叠加。
- **动机扎实**：用注意力分布、CKA 相似度、视觉 token dropout 三组分析支撑设计，并据此提出任务复杂度驱动的自适应思想。
- **单模型多预算**：通用训练 + 轻量路由策略，避免为不同预算存多套模型；离线伪标签训练路由，稳定性好。
- **工程友好**：兼容 FlashAttention 等高效实现；参数量开销小；实机速度验证与 FLOPs 趋势一致。
- **实验较全面**：多 benchmark、多基线、多消融，且区分 easy/hard 任务，直击现有方法短板。

## 8. 不足与局限

- **训练数据不完整**：LLaVA-OV 部分数据未公开，实际使用较小集合，可能影响与全量训练方法的可比性。
- **骨干覆盖有限**：主实验基于 0.5B 小模型，更大模型（1.5B）仅在补充材料，结论向大模型的可扩展性证据偏弱。
- **路由策略局限**：伪标签基于训练子集，存在过拟合/分布偏移风险；多问题场景保守取最高成本，可能牺牲效率。
- **配置空间受限**：CA/SA 最大层数固定为 L/3，未探索更细粒度的预算空间与层位置搜索。
- **位置编码简化**：1D 深度卷积替代 2D 位置编码，对精细空间/文档结构任务的影响未单独深入分析。
- **算力报告不全**：未给出训练时长与总能耗，复现成本评估不便。
- **训练成本未计入比较**：VISOR 需两阶段训练与通用微调，与 training-free 基线在"总成本"维度不完全对等。
- **任务分类主观性**：easy/hard 基于论文自定义 dropout 实验，跨模型/跨任务泛化性有待外部验证。

（完）

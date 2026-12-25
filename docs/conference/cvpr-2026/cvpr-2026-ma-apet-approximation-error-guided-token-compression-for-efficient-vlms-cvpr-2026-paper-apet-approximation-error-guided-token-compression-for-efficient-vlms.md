---
title: "ApET: Approximation-Error Guided Token Compression for Efficient VLMs"
title_zh: ApET：面向高效视觉语言模型的近似误差引导 token 压缩
authors: "Ma, Qiankun, Zhang, Ziyao, Wang, Haofei, Song, Zhen, Chen, Jie, Zheng, Hairong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ma_ApET_Approximation-Error_Guided_Token_Compression_for_Efficient_VLMs_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 基于近似误差引导、尽量保留视觉信息的 VLM 视觉 token 压缩
tldr: 视觉语言模型中冗余视觉 token 带来高昂计算开销，而依赖 CLS 或跨模态注意力的压缩方法容易引入位置偏置且与 FlashAttention 等高效算子不兼容。本文从信息论视角重新审视视觉 token 压缩，提出以近似误差为指导的 ApET 方法，在压缩时最大化保留视觉信息。实验表明该方法在实现推理加速的同时保持了模型理解性能。其贡献在于给出了兼顾信息保真与工程可用性的视觉 token 压缩方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 708, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 2267, \"height\": 2267}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 2187, \"height\": 2074}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 2187, \"height\": 2074}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 2040, \"height\": 2043}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 2147, \"height\": 2037}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 2170, \"height\": 2058}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 2133, \"height\": 2091}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 1455, \"height\": 970}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 1181, \"height\": 891}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 1181, \"height\": 882}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 1279, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 1275, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 1272, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 1181, \"height\": 887}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 1182, \"height\": 886}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 1180, \"height\": 884}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 1182, \"height\": 889}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 1181, \"height\": 890}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 1180, \"height\": 885}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-apet-approximation-error-guided-token-compression-for-efficient-vlms-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 1156, \"height\": 858}]"
motivation: 冗余视觉 token 造成 VLM 计算开销大，且现有基于注意力的压缩方法有位置偏置并与高效注意力内核不兼容。
method: 从信息论视角提出近似误差引导的视觉 token 压缩方法 ApET，最大限度保留视觉信息。
result: 实验表明该方法在加速 VLM 推理的同时保持了多模态理解性能，并兼容高效注意力实现。
conclusion: 为视觉 token 压缩提供了信息保真且易于部署的新路径。
---

## Abstract
Recent Vision-Language Models (VLMs) have demonstrated remarkable multimodal understanding capabilities, yet the redundant visual tokens incur prohibitive computational overhead and degrade inference efficiency. Prior studies typically relies on [CLS] attention or text-vision cross-attention to identify and discard redundant visual tokens. Despite promising results, such solutions are prone to introduce positional bias and, more critically, are incompatible with efficient attention kernels such as FlashAttention, limiting their practical deployment for VLM acceleration. In this paper, we step away from attention dependencies and revisit visual token compression from an information-theoretic perspective, aiming to maximally preserve visual information without any attention involvement. We present ApET, an Approximation-Error Token compression framework. ApET first reconstructs the original visual tokens with a small set of basis tokens via linear approximation, then leverages the approximation error to identify and drop the least informative tokens. Extensive experiments across multiple VLMs and benchmarks demonstrate that ApET retains 95.2% of the original performance on image-understanding tasks and even attains 100.4% on video-understanding tasks, while compressing the token budgets by 88.9% and 87.5%, respectively. Thanks to its attention-free design, ApET seamlessly integrates with FlashAttention, enabling further inference acceleration and making VLM deployment more practical.

---

## 论文详细总结（自动生成）

# ApET 论文结构化总结

## 1. 核心问题与整体含义

- **背景**：视觉语言模型（VLM）在处理高分辨率图像和长视频时需要大量视觉 token，而自注意力机制带来二次复杂度，使推理成本极高，限制了实际部署。
- **现有方法的困境**：主流免训练压缩方法（VisionZip、FastV、SparseVLM、PDrop 等）依赖 `[CLS]` 注意力或文本-视觉交叉注意力来评估 token 重要性，存在两大缺陷：
  1. **位置偏置**：靠近文本 token（序列中靠后）的视觉 token 会被不成比例地赋予高注意力，与其真实信息量无关，容易误删重要 token（论文图 2 可视化佐证）。
  2. **与高效算子不兼容**：这类方法需要读取注意力权重，而 FlashAttention（FA）等高效内核不返回注意力矩阵，导致“压缩”带来的收益甚至不如直接使用 FA（图 1 右侧实验证实）。
- **论文定位**：跳出注意力依赖，从**信息论视角**重新审视视觉 token 压缩，目标是在**完全不使用注意力信号**的前提下，最大程度保留视觉信息，同时保持与 FlashAttention 等高效算子的兼容性。

## 2. 方法论

### 2.1 信息论分析（理论基础）
- 目标形式化：给定视觉 token 集合 `V`，寻找子集 `S ⊆ V` 最大化互信息：
  - `S* = arg max_S I(V; S)`
  - `I(V; S) = H(V) − H(V|S)`，由于 `H(V)` 为常数，问题等价于**最小化条件熵 `H(V|S)`**。
- 该最小化在实际中不可解（联合分布未知），于是引入一个定理：最小重建 MSE `ξ` 与条件熵满足
  - `ξ ≥ 1/(2πe) · exp( 2H(x|z) / d )`
- 结论：**最小化重建误差（MSE）与最小化条件熵相关联**，因此可用“重建误差”作为 token 信息量的代理指标——误差越大 → 信息量越高 → 越应保留。

### 2.2 ApET 三步流程（免训练、可插入编码器或 LLM 任意层）
1. **Token Selection（基 token 选取）**：从 `V` 中采样 `M` 个基 token 构成 `B = {b₁,…,b_M}`（默认 `M=10`）。对比了三种采样策略：Farthest Point Sampling（FPS，默认）、Density Peak Clustering（DPC）、Random Sampling。
2. **Approximation-Error Computation（线性近似与误差计算）**：用基 token 线性重建每个 token，`v' ≈ Σᵢ αᵢbᵢ`，整体写作 `V ≈ BA`，通过求解线性系统得到系数矩阵 `A`；再计算逐 token 误差 `ξ = Δv = ||v − v'||₂`，并以此作为重要性排序依据。**该过程完全基于 token 表征本身，不读取任何注意力权重。**
3. **Token Merging（token 合并）**：显式保留所有基 token 以防遗漏重要信息；对每个被判定为冗余的 token，找到保留集中最相似的 token 与其配对，最后在组内做**平均合并**以缓解信息损失。

### 2.3 实现要点
- 集成位置：视觉编码器输出之后 + LLM 中间层（LLaVA 系列为第 16 层，Qwen2.5-VL 为第 14 层）。
- 全程 **training-free**，无需额外训练或额外重建模型。

## 3. 实验设计

| 维度 | 内容 |
|---|---|
| **图像模型** | LLaVA-1.5-7B（576 tokens → 192/128/64）、LLaVA-NeXT-7B（2880 tokens → 640/320/160）、Qwen2.5-VL-7B（动态分辨率 256~2048，保留 20% / 10%） |
| **图像基准** | GQA、MMB、MMB-CN、MME、POPE、SQA、VQA V2、VQA-Text、VizWiz（共 9 项，LLaVA-1.5） |
| **视频模型/基准** | Video-LLaVA-7B，8 帧 × 256 = 2048 tokens → 保留 256 tokens；TGIF、MSVD、MSRVTT |
| **对比方法** | ToMe、FastV、SparseVLM、PDrop、VisionZip（均为代表性 SOTA token 削减方法） |
| **消融实验** | 采样策略（Random / DPC / FPS）；基 token 数 `M ∈ {6, 8, 10, 12, 14}` |
| **效率评测** | 总推理时间、prefilling 时间、TFLOPs（单张 A100，POPE 基准） |
| **可视化** | GQA 上 4 个注意力选择失败的案例对照 |

## 4. 资源与算力

- 文中仅说明效率测量在**单张 A100 GPU** 上进行（表 7 表注）。
- **未明确报告**：评测所用 GPU 总数、各 benchmark 的评测耗时、训练时长（方法本身为免训练，无训练开销）。
- 论文也未给出 ApET 自身额外计算开销的定量测量（仅定性称 `M ≪ N` 时开销可忽略）。

## 5. 实验数量与充分性

- **实验规模**：共 7 张主要表格 + 1 组可视化，覆盖 4 个 VLM、9 个图像基准、3 个视频基准，包含不同压缩率（最高 94.4%）、采样策略与超参数消融、以及效率对比。数量上较为充分。
- **公平性措施**：
  - 与基线在**统一 token 预算**下比较（如全部保留 256 视频 token、160/320/640 图像 token）。
  - 沿用各基线官方实现与既有论文的实验协议。
  - Qwen2.5-VL 上的基线为作者**自行复现**（表中以 † 标注），并说明原因（部分方法依赖注意力权重，Qwen 不直接暴露）。
- **不够充分之处**：
  - 未报告多次运行的方差或置信区间，单点结果难以判断差异显著性。
  - 部分单元格数据缺失（VizWiz、MMB-CN 上的 “-”），削弱横向对比的完整性。
  - 消融集中在采样策略与 `M`，缺少对“是否必须做 token merging”“合并方式对比”“插入层位置”等关键设计的消融。
  - 未与其他信息论/重建类压缩方法或可学习压缩方法对比。

## 6. 主要结论与发现

- **图像理解**：LLaVA-1.5 在压缩 88.9%（保留 64 tokens）时仍保持 **95.2%** 相对性能，超越次优方法 VisionZip 约 2.5 个百分点；压缩率越高优势越明显。LLaVA-NeXT 保留 160 tokens 时达 90.1%（文中称 97.6% 于 640 token 设置下）；Qwen2.5-VL 保留 10% 时达 **92.1%**，为各方法最高。
- **视频理解**：仅保留 12.5% 的 token 时平均达 **100.7%**（摘要写 100.4%，与正文略有出入），不仅超越所有基线（超 VisionZip 约 6.3%），**甚至超过未压缩的原始 Video-LLaVA**，说明视频序列中存在大量冗余甚至误导性 token，压缩兼具“去噪”作用。
- **效率**：LLaVA-1.5 上总推理加速 **1.46×**、prefilling **1.38×**；Qwen2.5-VL 上 **1.30× / 1.51×**。关键发现是：注意力依赖型方法在 Qwen2.5-VL 上因需重算注意力反而**比原始模型更慢**，而 ApET 无需任何中间注意力结果，可实现模型无关的加速。
- **鲁棒性**：`M` 在 6~14 范围内性能稳定（`M=10` 最佳）；即使随机采样也能保持较强表现；FPS 在精度与开销间取得最优平衡。
- **机理发现**：基于注意力的剪枝存在位置偏置，且该偏置在长上下文视频场景下更严重，这解释了 ApET 在视频任务上增益更大的原因。

## 7. 优点

- **问题抓得准**：把“与 FlashAttention 不兼容”这一被忽视的工程障碍提升为核心动机，并用实测（压缩后不如直接用 FA）证明其重要性。
- **理论有支撑**：不是纯启发式，而是通过互信息 → 条件熵 → 重建 MSE 的推导链条给出信息论依据。
- **方法简洁且开销低**：仅需线性近似求解 + 相似度合并，`M=10` 远小于 `N`，无需训练、无需额外模型。
- **模型无关、可插拔**：在视觉编码器后与 LLM 中间层两处均可插入；在 LLaVA、LLaVA-NeXT、Qwen2.5-VL、Video-LLaVA 四类架构上均有效，尤其在动态分辨率模型上体现优势。
- **视频上“超原模型”的结果**提出了有价值的洞见：压缩不只是加速，还可能起到去除干扰 token 的作用。
- **实验对比规范**：统一 token 预算、注明自行复现项、给出 TFLOPs 与两级时间指标。

## 8. 不足与局限

- **理论严谨性有限**：所用定理只给出 MSE 与条件熵之间的**下界**关系，并不等价于“重建误差排序 = 互信息排序”；且线性近似只是重建方式的一个特例，从“线性近似误差”推断“信息量”存在松弛与假设缺口。
- **位置偏置的论断以定性为主**：主要依赖图 2 与图 4 的可视化佐证，缺少跨层、跨模型的定量统计验证。
- **超参数固定**：`M=10` 为全局固定值，未探讨随压缩率、token 数或层位置自适应调整的策略；也缺乏对 `M` 与最终保留 token 数关系的分析。
- **自身开销未量化**：FPS 采样（约 `O(MN)`）、线性系统求解与相似度匹配的显存/时间开销仅定性描述，未在效率表中与基线逐项拆分。
- **覆盖范围局限**：仅验证 7B 级模型，未覆盖更大规模或轻量端

- **覆盖范围局限**：仅验证 7B 级模型，未覆盖更大规模（如 13B/70B）或轻量端模型（如 2B/3B、边缘设备模型），也未涉及多图、多轮对话、长视频分段、音频-视觉等多模态扩展场景；因此“模型无关”的结论目前主要在同类 7B 架构内成立。
- **对注意力偏置的验证仍偏定性**：缺少跨层、跨模型、跨输入长度的统计性分析（如被误删 token 的分布、位置偏置随序列长度的变化曲线），也没有与“随机剪枝”之外的位置偏置基线做定量对照。
- **效率评估维度不完整**：仅报告总推理时间、prefilling 时间和 TFLOPs，未给出显存峰值、吞吐量、不同 batch size 下的延迟、端到端生成时间及不同硬件平台（如消费级 GPU）的表现；ApET 自身 FPS、线性求解和相似度匹配的额外开销也未在效率表中单独拆分，难以精确评估“压缩收益 − 压缩开销”的净收益。
- **与 FlashAttention 的集成仍停留在动机层面**：论文强调不依赖注意力权重，但未展示与 FA kernel 的实际联合部署细节，例如压缩后序列长度变化对 kernel 选择、内存布局和并行度的影响，也未给出在 FA 开启/关闭两种条件下的完整对比矩阵。
- **评测指标较单一**：主要使用基准准确率及相对保留率，缺少校准误差、幻觉率、长尾样本表现、不同任务类型（OCR、图表、细粒度定位）下的分层分析；视频任务中“超过原模型”的现象也缺少进一步机制验证，尚不能排除评测集偏差或随机波动的影响。
- **统计显著性不足**：未报告多次运行的标准差、置信区间或显著性检验，尤其在压缩率极高（如保留 64 tokens、保留 10%）时，小幅领先是否稳健仍存疑。
- **方法设计消融不完整**：缺少“是否必须进行 token merging”“不同合并方式（平均/加权/注意力引导）”“基 token 是否必须全部保留”“插入层位置与层数”等关键组件的消融；也未分析 `M` 与压缩率、序列长度、层深度的交互关系。
- **对比基线范围有限**：未与可学习 token 压缩方法、信息论/重建类压缩方法、量化或蒸馏类加速方法比较，也未讨论与这些方法的正交组合潜力；Qwen2.5-VL 上的部分基线为作者自行复现，虽然已标注，但复现实现与官方实现的差异可能影响结论强度。
- **理论假设到实践的跳跃**：从条件熵下界到“重建误差可作为信息量排序”的推导存在松弛，且线性近似误差受基 token 采样质量影响较大；论文未给出该代理指标与真实互信息/下游性能之间的相关性分析，理论解释更接近“合理动机”而非严格保证。

## 9. 总体评价与适用场景

- **总体评价**：ApET 是一篇问题意识强、方法简洁、工程兼容性突出的免训练视觉 token 压缩工作。其核心贡献不在于提出复杂的新模块，而在于指出“依赖注意力权重的压缩方法与 FlashAttention 等高效算子存在结构性冲突”，并给出一个不读取注意力、仅基于 token 表征重建误差的替代方案。实验覆盖 4 个 VLM、9 个图像基准和 3 个视频基准，在统一 token 预算下取得一致领先，尤其在视频场景和高压缩率下优势明显；效率实验也验证了其在动态分辨率模型上的模型无关加速潜力。但其理论严谨性、统计显著性和自身开销量化仍有提升空间，部分结论依赖可视化与单点结果，尚需更系统的机制验证。
- **适用场景**：适合需要在不重训模型、不修改注意力实现的前提下降低 VLM 推理成本的部署场景，尤其是使用 FlashAttention、动态分辨率编码器或长视频输入的在线服务；也适合作为现有 token 压缩流程的即插即用替代模块。
- **后续方向**：可进一步探索 `M` 的自适应选择、与可学习压缩/量化的组合、跨层联合压缩、对位置偏置的定量刻画，以及在更大模型、多图多轮和真实服务吞吐场景下的端到端验证。

（完）

---
title: "Focus, Don't Prune: Identifying Instruction-Relevant Regions for Information-Rich Image Understanding"
title_zh: 聚焦而非剪枝：为信息密集图像理解定位指令相关区域
authors: "Kwon, Mincheol, Lee, Minseung, Choi, Seonga, Choi, Miso, Oh, Kyeongjin, Lee, Hyunyoung, Park, Cheonyoung, Song, Yongho, Park, Seunghyun, Kim, Jinkyu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kwon_Focus_Dont_Prune_Identifying_Instruction-Relevant_Regions_for_Information-Rich_Image_Understanding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 定位指令相关区域并精炼特征，减少文档布局类图像的视觉token
tldr: 信息密集图像（如信息图与文档布局）会让视觉语言模型产生大量视觉token，带来显著计算开销。本文提出PinPoint两阶段框架：先通过指令-区域对齐同时利用视觉与文本线索定位与指令相关的图像区域，再对这些区域做特征精炼以提取细粒度视觉信息用于推理。实验表明该聚焦而非剪枝的策略在减少视觉token的同时提升了下游推理准确率，为高分辨率文档与布局理解提供了高效的区域选择范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2000, \"height\": 1200}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 4396, \"height\": 791}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 354, \"height\": 354}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 800, \"height\": 2453}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1685, \"height\": 1232}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 800, \"height\": 2453}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1754, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1241, \"height\": 1754}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 582, \"height\": 409}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 679, \"height\": 517}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 443, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 395, \"height\": 394}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 408, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 348, \"height\": 356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 688, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 596, \"height\": 868}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 415, \"height\": 628}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 902, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 854, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 822, \"height\": 637}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 439, \"height\": 620}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 6776, \"height\": 2350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 408, \"height\": 611}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 2328, \"height\": 819}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 1806, \"height\": 639}]"
motivation: 信息图与文档布局等复杂图像需要大量视觉token，推理开销过高，且简单剪枝会丢失关键细节。
method: 提出PinPoint两阶段框架，先做指令-区域对齐定位相关区域，再精炼提取细粒度视觉特征。
result: 在显著减少视觉token的同时提升复杂图像推理准确率，兼顾效率与细粒度理解。
conclusion: 表明聚焦指令相关区域比盲目剪枝更适合信息密集图像与文档布局理解。
---

## Abstract
Large Vision-Language Models (LVLMs) have shown strong performance across various multimodal tasks by leveraging the reasoning capabilities of Large Language Models (LLMs). However, processing visually complex and information-rich images, such as infographics or document layouts, requires these models to generate a large number of visual tokens, leading to significant computational overhead. To address this, we propose PinPoint, a novel two-stage framework that first identifies instruction-relevant image regions and then refines them to extract fine-grained visual features for improved reasoning and efficiency. Central to our approach is the Instruction-Region Alignment, which localizes relevant regions using both visual input and textual instructions. We further introduce new annotations that provide richer ground-truth supervision for instruction-relevant regions across challenging VQA benchmarks: InfographicVQA, MultiPageDocVQA, and SinglePageDocVQA. Experimental results show that PinPoint not only achieves superior accuracy compared to existing methods but also reduces computational overhead by minimizing irrelevant visual tokens.

---

## 论文详细总结（自动生成）

# 论文总结：Focus, Don't Prune — 为信息密集图像理解定位指令相关区域（PinPoint）

## 1. 核心问题与整体含义

- **背景**：大型视觉语言模型（LVLM）借助 LLM 的推理能力在各类多模态任务上表现出色，但处理信息密集图像（如信息图、单页/多页文档布局）时需高分辨率输入，从而产生大量视觉 token，带来显著计算开销。
- **现有方案的三大缺陷**：作者批评了主流“token 剪枝”（FastV、PyramidDrop、SparseVLM 等）路线：
  1. **注意力图不可靠**：基于 LLM 解码层注意力权重的剪枝容易导致幻觉；
  2. **语义碎片化**：视觉元素（如文本）常跨越多个 token，token 级裁剪会破坏其整体语义；
  3. **上下文纠缠**：自注意力的全局性使答案相关区域内的 token 被无关上下文污染，判别力下降。
- **核心洞察（动机实验）**：作者在 InfographicVQA 上用 LLaVA-NeXT 验证——模型准确率随“指令无关 token”占比升高而单调下降，仅保留真值相关区域 token 时准确率最高。
- **整体含义**：论文主张范式转向——与其在 token 层面“**剪枝**”（Prune），不如先定位指令相关区域再“**聚焦**”（Focus），以更少但更精细的 token 同时提升准确率与效率。作者将其类比为“寻找威利（Where's Wally?）”式先全局扫描再局部细看的策略。

## 2. 方法论

**总体架构**：两阶段框架 **PinPoint**（(1) 区域选择 Region Selection；(2) 区域精炼 Region Refinement），仅训练轻量对齐模块，LLM、ViT、投影层全部冻结。

- **阶段一：区域级特征提取**
  - 取进入 LLM 之前的视觉 token $V \in \mathbb{R}^{T \times d}$，重塑为二维空间网格，施加 $W \times H$ 大小、步长 $S$ 的滑动窗口，得到区域级 token 集合 $R_i \in \mathbb{R}^{W \times H \times d}$，共 $N_r$ 个区域（数量随输入变化）。
  - 文本经 BPE 分词与嵌入得到 $T \in \mathbb{R}^{M \times d}$。
  - 这样做的目的是在**区域粒度**而非 token 粒度做比较，以保留上下文关系。

- **阶段二：指令-区域对齐（Instruction-Region Alignment）**
  - 针对两个难题（decoder-only LLM 无 CLS token；BPE 子词与视觉特征空间不对齐），引入 $K$ 个可学习引导查询 $E \in \mathbb{R}^{K \times d}$ 作为跨模态公共特征空间。
  - 区域视觉特征 $R_i$ 与文本特征 $T$ 各经一个 MLP 得 $R'_i$、$T'$，再分别与 $E$ 做缩放点积注意力：$A_v^i = \text{softmax}(E R_i'^\top/\sqrt{d_k})$、$A_t = \text{softmax}(E T'^\top/\sqrt{d_k})$，得到视觉感知表示 $E_v^i$ 与文本感知表示 $E_t$。

- **阶段三：区域选择与精炼**
  - **选择**：按 $E_v^i$ 与 $E_t$ 的余弦相似度排序，自适应选取 top 区域，直至其包络区域面积超过图像总面积的比例 $r$（默认 0.6）。
  - **精炼**：仅对选中区域**重新编码**，使其脱离全局自注意力带来的无关上下文污染，产出更稠密、信息量更高且数量显著更少的 token 送入 LLM。

- **训练目标（仅对比学习，无 LLM 反传）**
  - **模态间对比损失 $\mathcal{L}_{inter}$**：对称（v→t 与 t→v）的 InfoNCE，正样本为与真值区域中心最近的滑动窗口区域 $E_{pos}^v$，批内非配对样本作为负样本。
  - **图像内对比损失 $\mathcal{L}_{intra}$**：同一图像内，拉近 $E_t$ 与正区域 $E_{pos}^v$，推远所有无关区域 $E_{neg}^v$。
  - 总损失 $\mathcal{L}_{total} = \mathcal{L}_{inter} + \lambda \mathcal{L}_{intra}$（$\lambda = 0.5$）。
  - 仅训练可学习查询与两个 MLP。

- **新数据集贡献**：在 InfoVQA、SPDocVQA、MPDocVQA 上构建带**答案框 + 支撑证据框 + 统一包络框**的标注（区别于此前只标单一答案框的数据集），并提供自动化标注流水线（按 OCR 文本存在性、单/多次出现等分支，结合人工自标注与高级 VLM 生成）。

## 3. 实验设计

- **数据集**：4 个 VQA 基准——InfoVQA（信息图）、SPDocVQA（单页文档）、MPDocVQA（多页文档，因 LLaVA-NeXT 不支持多页而将页面拼接为单张类方形图）、GQA（自然图像）。GQA 使用官方真值区域，其余使用作者自建标注。
- **被测基座模型**：LLaVA-NeXT-Vicuna-7B 与 Qwen2-VL-7B（均使用其默认视觉特征，LLaVA-NeXT 仅用高分辨率特征）。
- **指标**：ANLS（允许 OCR/拼写微小差异的归一化编辑相似度）、FLOPs（相对 vanilla 的百分比）、平均推理时延（ms）。
- **对比方法**：
  - token 缩减类：Random sampling、ToMe、FastV、PyramidDrop（PDrop）、SparseVLM；
  - 区域聚焦类：ViCrop（rel-attention 变体）；
  - 以及不裁剪的 Vanilla 基线。
- **消融与补充实验**：$\mathcal{L}_{intra}$ 的贡献（表 3）、Region Refinement 的贡献（表 4）、“Ours + Global”（额外保留首轮低分辨率全局 token）对比（表 2）、参数效率（表 5）、定性对比（图 6）、动机实验（图 2）。

## 4. 资源与算力

- 明确说明：全部实验在 **2 张 NVIDIA A100 GPU** 上完成。
- 训练配置：batch size 32、学习率 2e-5、5 个 epoch、$\lambda=0.5$；在 InfoVQA 上约 **3 个 epoch 收敛，整个训练仅需 1.33 GPU 小时**。
- 可训练参数：LLaVA-NeXT-7B 为 99.4M（占总量 1.40%），Qwen2-VL-7B 为 72.6M（0.86%）。
- 未明确说明的部分：推理阶段详细硬件环境、时延测定的重复次数与统计方差、以及 Qwen2-VL 的具体训练时长均未报告。

## 5. 实验数量与充分性

- **规模**：共约 6 张表 + 2 张定性/动机图，覆盖 4 个数据集 × 2 个基座模型，5 类对比方法；含 2 组主要消融（$\mathcal{L}_{intra}$、Region Refinement）、1 组区域聚焦方法对比、1 组参数效率分析、1 组定性可视化。整体数量**中等偏充分**。
- **客观/公平性方面的问题**：
  - 表 1 中 Qwen2-VL 部分对比方法（如 SparseVLM、ToMe、ViCrop）**缺失**，对比并不完整；且部分对比方法在该模型上出现大幅掉点（如 PDrop 在 GQA 掉至 0.5548），作者据此断言“基于中层注意力的保留是错误策略”，但未给出这些方法在该基座上是否经过适配或调参的证据。
  - PinPoint 需要**额外训练**（使用带区域标注的训练集），而多数对比方法为**免训练**方法，二者在标注与训练成本上并不同等，横向比较存在一定不对称。
  - 自建标注由作者生成，且用于训练与评测，存在**标注质量与自洽性风险**；文中未报告标注一致性（如人工核验比例、IoU 阈值等）。
  - 消融实验主要针对损失项与精炼模块，**缺少**对窗口尺寸 $W\times H$、步长 $S$、目标比例 $r$、查询数 $K$ 的敏感性分析。

## 6. 主要结论与发现

- **LLaVA-NeXT 上 PinPoint 全面领先**：在 InfoVQA 达 0.3024 ANLS，比 vanilla 高约 18.5%，FLOPs 仅为 65.3%；比最强此前方法 SparseVLM 高约 24.5% 且 FLOPs 再降 4.9%。在 InfoVQA、MPDocVQA、GQA 上**超越使用全部 token 的 vanilla**。
- **信息越密集、分辨率越高，增益越大**；但 SPDocVQA 上（0.6472）略低于 vanilla（0.6628）。
- **Qwen2-VL 上**：PinPoint（0.7140/0.8977/0.6723/0.7624）为所有对比方法中最佳，但整体仍**低于 vanilla**（0.7399/0.9359/0.7775/0.7687），说明该方法的收益具有模型依赖性。
- **区域聚焦方法对比**：ViCrop 因引入无关区域噪声且需多次 VLM 前向，准确率下降且 FLOPs 暴涨至 vanilla 的 1.7–4.5 倍；PinPoint 显著更优且高效。
- **“Ours + Global”最佳**：额外保留全局低分辨率 token 后，四数据集均取得最高分（如 InfoVQA 0.3075），代价是 FLOPs 升至 vanilla 的 72–88%，提示局部聚焦与全局上下文之间存在权衡。
- **消融结论**：$\mathcal{L}_{intra}$ 提升区域准确率（如 LLaVA-NeXT 在 GQA 由 93%→98%）；Region Refinement 贡献显著（InfoVQA 0.2603→0.3024）。
- **训练效率**：冻结主干、仅训 1.4% 参数即可获得超越基线的效果。

## 7. 优点

- **范式创新**：明确提出“聚焦而非剪枝”，将问题从 token 级重要性打分转移到**指令条件化的区域级定位**，从根源上规避注意力图不可靠、语义碎片化与上下文纠缠三个问题。
- **区域级对比学习的巧妙设计**：用可学习引导查询弥合 decoder-only LLM 无 CLS token 与 BPE 子词不对齐的问题；$\mathcal{L}_{inter}$ + $\mathcal{L}_{intra}$ 组合同时兼顾跨样本对齐与图内正负分离。
- **Region Refinement 的物理解释清晰**：通过“隔离重编码”剥离全局自注意力造成的上下文污染，既提精度又降 token 数，是方法与动机的紧密呼应。
- **训练极轻量**：1.4%/0.86% 可训练参数、1.33 GPU 小时即可收敛，工程落地友好。
- **数据集贡献扎实**：超越“单答案框”的标注范式，提供答案框 + 支撑证据框 + 包络框，对需要多元素推理的任务更有监督价值，并开源流水线。
- **实验较为立体**：跨信息图、单页、多页文档、自然图像四类场景，兼顾精度、FLOPs 与真实时延（latency），并给出定性对比说明失败模式。

## 8. 不足与局限

- **收益模型依赖性强**：在 Qwen2-VL 上所有配置均未超过 vanilla，在 SPDocVQA 上 LLaVA-NeXT 亦略低于 vanilla，说明该方法的有效性尚未在强基座模型上得到稳健验证。
- **对比不完全公平**：多数基线为免训练方法，而 PinPoint 需带区域标注的训练数据；Qwen2-VL 行的部分基线缺失；部分基线掉点严重但未说明是否经过调参。
- **依赖标注质量与获取成本**：区域真值框的构建依赖自动流水线 + 人工介入，新场景扩展成本未知；标注误差会直接传导至正/负样本定义（$\mathcal{L}_{intra}$ 的负样本划分尤其敏感）。
- **超参数敏感性未充分探究**：窗口尺寸 10×10、步长 7、比例 $r=0.6$、$K=100$ 均取固定值，缺少敏感性曲线；滑动窗口本身也会带来区域边界的离散化误差，可能割裂跨窗口的视觉元素。
- **全局信息可能丢失**：标准 PinPoint 丢弃了全局上下文（仅“+Global”变体可缓解），在需要整体布局推理的任务上存在结构性风险；作者也未给出自适应的全局/局部融合策略。
- **多页文档处理粗糙**：MPDocVQA 采用页面拼接为单张类方形图的方式，引入压缩与形变，非真正多页机制。
- **规模与泛化受限**：仅验证 7B 级模型、4 个数据集，未涉及更大模型、视频/多图输入或开放式生成任务；时延测量缺少统计方差报告。
- **绝对性能仍有空间**：在 LLaVA-NeXT 上 InfoVQA 仅 0.3024，说明信息密集图像理解本身仍是难题，方法只是相对改进而非解决。

（完）

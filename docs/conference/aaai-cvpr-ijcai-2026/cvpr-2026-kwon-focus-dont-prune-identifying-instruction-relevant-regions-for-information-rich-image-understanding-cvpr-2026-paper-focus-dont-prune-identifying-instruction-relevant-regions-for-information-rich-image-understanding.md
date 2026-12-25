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
evidence: 面向文档布局识别指令相关区域并提炼细粒度特征，而非剪枝视觉Token
tldr: 该文针对信息密集图像（如信息图与文档布局）在大型视觉-语言模型中产生大量视觉Token、计算开销高的问题，提出两阶段框架PinPoint。它先通过指令-区域对齐定位与指令相关的图像区域，再对选中区域进行精炼以提取细粒度视觉特征，从而替代直接剪枝Token的做法。实验表明该框架在文档与复杂布局理解任务上同时提升了推理精度与计算效率，为视觉Token压缩与局部细粒度感知提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2000, \"height\": 1200}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 4396, \"height\": 791}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 354, \"height\": 354}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 800, \"height\": 2453}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1685, \"height\": 1232}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 800, \"height\": 2453}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1754, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1241, \"height\": 1754}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 582, \"height\": 409}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 679, \"height\": 517}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 443, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 395, \"height\": 394}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 408, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 348, \"height\": 356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 688, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 596, \"height\": 868}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 415, \"height\": 628}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 902, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 854, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 822, \"height\": 637}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 439, \"height\": 620}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 6776, \"height\": 2350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 408, \"height\": 611}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 2328, \"height\": 819}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 1806, \"height\": 639}]"
motivation: 信息密集图像需生成大量视觉Token带来高开销，而简单剪枝会损失关键细节。
method: 提出PinPoint两阶段框架，先用指令-区域对齐定位相关区域，再精炼提取细粒度视觉特征。
result: 在信息图与文档布局理解任务上同时提升推理性能与计算效率。
conclusion: 表明聚焦指令相关区域比直接剪枝更能兼顾细粒度理解与效率。
---

## Abstract
Large Vision-Language Models (LVLMs) have shown strong performance across various multimodal tasks by leveraging the reasoning capabilities of Large Language Models (LLMs). However, processing visually complex and information-rich images, such as infographics or document layouts, requires these models to generate a large number of visual tokens, leading to significant computational overhead. To address this, we propose PinPoint, a novel two-stage framework that first identifies instruction-relevant image regions and then refines them to extract fine-grained visual features for improved reasoning and efficiency. Central to our approach is the Instruction-Region Alignment, which localizes relevant regions using both visual input and textual instructions. We further introduce new annotations that provide richer ground-truth supervision for instruction-relevant regions across challenging VQA benchmarks: InfographicVQA, MultiPageDocVQA, and SinglePageDocVQA. Experimental results show that PinPoint not only achieves superior accuracy compared to existing methods but also reduces computational overhead by minimizing irrelevant visual tokens.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉-语言模型（LVLM）在 VQA 等多模态任务上表现强劲，但处理信息密集图像（如信息图、单页/多页文档布局）时，高分辨率输入会产生大量视觉 token，带来显著计算开销。
- **现有方法的问题**：主流 token 剪枝方法依赖 LLM 解码层的注意力权重判断 token 重要性，但存在三类挑战：
  - 注意力图不可靠，可能引发幻觉；
  - 语义碎片化：文本等视觉元素跨多个 token，逐 token 剪枝会破坏上下文语义；
  - 上下文纠缠：自注意力全局性使相关区域 token 与无关上下文纠缠，降低判别力。
- **核心主张**：与其在 token 级别“剪枝”，不如先定位与指令相关的图像区域，再对这些区域进行细粒度精炼，即“Focus, Don’t Prune”。论文提出两阶段框架 **PinPoint**，目标是在减少无关视觉 token 的同时提升推理精度。
- **整体含义**：为信息密集图像理解提供一种“区域聚焦 + 特征精炼”的视觉 token 压缩新思路，强调指令-区域对齐而非依赖不稳定的注意力剪枝。

## 2. 方法论：核心思想与关键技术细节

- **总体流程**：PinPoint 包含两个阶段：
  1. **Region Selection（区域选择）**：从全图提取区域级视觉表示，并与文本指令对齐，选出指令相关区域；
  2. **Region Refinement（区域精炼）**：仅对选中区域重新编码，提取细粒度、去上下文污染的视觉 token，再送入 LLM 生成答案。
- **区域级特征提取**：
  - 使用冻结 ViT 和投影层后的视觉 token 表示 \(V \in \mathbb{R}^{T\times d}\)；
  - 将 token 重塑为二维空间网格，使用 \(W\times H\) 滑窗、步长 \(S\) 切分，得到区域级 token 集合 \(R_i\)；
  - 文本经 BPE 分词并嵌入为 \(T\in\mathbb{R}^{M\times d}\)。
- **指令-区域对齐**：
  - 引入 \(K\) 个可学习 guidance queries \(E\) 作为视觉与文本的共享特征空间；
  - 区域视觉特征和文本特征分别经两个 MLP 投影为 \(R'_i\)、\(T'\)；
  - 用缩放点积注意力让 queries 分别与区域视觉特征、文本特征交互，得到视觉感知表示 \(E^v_i\) 和文本感知表示 \(E^t\)；
  - 通过余弦相似度对候选区域排序，按相似度自适应选择 top-ranked 区域，直到其覆盖面积达到全图预设比例 \(r\)。
- **区域精炼**：
  - 初始 ViT token 受全局自注意力影响，可能混入无关区域信息；
  - 仅对选中区域重新编码，剥离无关全局上下文，得到更密集、更小且更具信息量的视觉 token 集合。
- **训练目标**：
  - **跨模态对比损失 \(L_{inter}\)**：对称对比损失，拉近文本表示 \(E^t\) 与正区域表示 \(E^v_{pos}\)，推远 batch 内未配对样本；
  - **图内对比损失 \(L_{intra}\)**：在同一图像内拉近指令表示与正区域、推远答案无关的负区域；
  - 总损失：\(L_{total}=L_{inter}+\lambda L_{intra}\)；
  - 正区域定义为滑窗中离 GT 区域中心最近的区域；负样本仅来自答案无关区域。
- **训练策略**：只训练可学习 queries 和两个 MLP，冻结 LLM、视觉编码器和 projector，训练成本低。
- **新数据标注**：在 InfoVQA、SPDocVQA、MPDocVQA 上构建指令相关区域标注，不仅标注答案框，还标注推理所需支持证据框及统一包围框；提供自动标注管线并辅以人工自标注。GQA 使用已有 GT 区域。

## 3. 实验设计

- **数据集/场景**：
  - **InfoVQA**：高信息密度信息图，文本与视觉元素密集；
  - **SPDocVQA**：单页文档 VQA；
  - **MPDocVQA**：多页文档，含表格、手写笔记、图表等，需跨页推理；因 LLaVA-NeXT 不支持多页输入，论文将页面拼接为近似方形单图；
  - **GQA**：自然图像 VQA，涉及空间关系、属性与逻辑推理。
- **评估模型**：LLaVA-NeXT-Vicuna-7B 和 Qwen2-VL-7B；LLaVA-NeXT 仅使用其高分辨率视觉特征。
- **评价指标**：ANLS（Average Normalized Levenshtein Similarity）、FLOPs、平均延迟 ms。
- **对比方法**：
  - token 缩减方法：Random sampling、ToMe、FastV、PyramidDrop（PDrop）、SparseVLM；
  - 区域聚焦方法：ViCrop（rel-attention 变体）；
  - Vanilla 全 token 基线。
- **主要实验组**：
  - 主表：两个模型、四个数据集上的精度/FLOPs/延迟对比；
  - 区域聚焦方法对比：Vanilla、ViCrop、Ours、Ours + Global；
  - 消融：图内对比损失 \(L_{intra}\)、Region Refinement 模块；
  - 参数效率表；
  - 定性对比图（FastV、PyramidDrop、PinPoint）；
  - 预备实验：相关 token 比例与准确率关系。
- **关键超参**：滑窗 \(10\times10\)，步长 7，目标面积比 \(r=0.6\)，\(K=100\)，训练 5 epochs，batch size 32，学习率 \(2e-5\)，\(\lambda=0.5\)。

## 4. 资源与算力

- 文中明确提到：所有实验在 **2 张 NVIDIA A100 GPU** 上完成。
- 以 LLaVA-NeXT 在 InfoVQA 上训练为例：3 epochs 收敛，batch size 32，总训练约 **1.33 GPU hours**。
- 可训练参数：LLaVA-NeXT-7B 上约 **99.4M（1.40%）**；Qwen2-VL-7B 上约 **72.6M（0.86%）**。
- 注意：论文未逐一报告每个数据集、每个基座模型的完整训练时长；1.33 GPU hours 是 InfoVQA 的示例性报告。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖 2 个基座模型 × 4 个数据集；
  - 与 Random、ToMe、FastV、PDrop、SparseVLM、ViCrop 等多类方法对比；
  - 包含区域聚焦对比、两项核心消融、参数效率、定性分析和预备实验，整体较完整。
- **充分性评价**：
  - 对核心模块（\(L_{intra}\)、Region Refinement）有直接消融，能支撑方法有效性；
  - 跨信息图、单页文档、多页文档和自然图像，覆盖较广；
  - 使用一致超参和默认视觉特征，主表对比相对公平。
- **公平性与覆盖上的保留**：
  - Qwen2-VL 上的对比方法较少，仅包含 Random、FastV、PDrop，未报告 ToMe、SparseVLM、ViCrop 等；
  - 未报告多次运行的方差或置信区间；
  - 多页文档被拼接为单图，可能改变原始多页布局特性；
  - 新标注数据由自动管线生成并辅以人工，但论文正文未充分量化标注噪声；
  - “Ours + Global”显示加入全局低分辨率 token 后性能更高，但主方法默认不包含全局 token，存在精度-效率权衡。

## 6. 主要结论与发现

- PinPoint 在 LLaVA-NeXT 上于 InfoVQA、SPDocVQA、MPDocVQA、GQA 均取得优于现有 token 缩减/区域聚焦方法的综合表现；在 InfoVQA、MPDocVQA、GQA 上甚至超过 vanilla 全 token 模型。
- 以 LLaVA-NeXT 为例，PinPoint 在 InfoVQA 上达到 **0.3024 ANLS**，仅使用约 **65.3% FLOPs**；相比 SparseVLM 精度更高且 FLOPs 更低。
- 在 Qwen2-VL 上，PinPoint 优于所对比的 Random、FastV、PDrop，但绝对 ANLS 仍低于 vanilla，说明强基座下区域压缩会带来一定精度损失。
- “Ours + Global”在四个数据集上均取得最高精度，说明全局低分辨率上下文与精炼区域 token 具有互补性，但计算量高于标准 PinPoint。
- 消融表明：\(L_{intra}\) 同时提升 ANLS 和区域准确率；Region Refinement 显著优于仅使用初始编码区域 token。
- 定性结果显示，FastV/PyramidDrop 常剪掉答案相关区域 token，导致幻觉或语义不一致；PinPoint 能保留关键区域并生成更准确答案。
- 训练高效：可训练参数占比低于 1.5%，无需微调 LLM。

## 7. 优点

- **问题切入新颖**：从“token 剪枝”转向“区域聚焦 + 精炼”，针对信息密集图像中语义碎片化和注意力不可靠问题。
- **区域级对齐更合理**：在区域而非单 token 层面比较视觉与文本，保留上下文语义，缓解 BPE 子词与视觉特征空间不对齐问题。
- **轻量可训练**：仅训练 queries 和 MLP，冻结主干，参数占比低、训练成本小。
- **数据贡献**：提供答案框、支持证据框和统一框的多层次区域标注及自动管线，比单一答案框更适合复杂推理监督。
- **实验较系统**：跨四类数据集、两个 LVLM，包含主对比、区域聚焦对比、消融、参数效率和定性分析。
- **效率-精度兼顾**：在多个设置下以较少 FLOPs 获得更高或可比精度，且定性上减少关键 token 被误剪。

## 8. 不足与局限

- **模型规模与覆盖有限**：仅验证 7B 级 LLaVA-NeXT 和 Qwen2-VL，未覆盖更大模型、其他架构或视频/多图场景。
- **Qwen2-VL 上未全面超越 vanilla**：PinPoint 虽优于部分压缩方法，但 ANLS 低于全 token 基线，说明区域压缩在强模型上仍有精度代价。
- **对比方法不完整**：Qwen2-VL 主表缺少 ToMe、SparseVLM、ViCrop 等对比；区域聚焦对比主要在 LLaVA-NeXT 上进行。
- **超参与结构依赖**：滑窗大小、步长、面积比 \(r\)、query 数量 \(K\) 等需预设；不同图像布局下的鲁棒性未充分展开。
- **全局上下文权衡**：标准 PinPoint 不含全局 token，而 “Ours + Global” 精度更高，说明完全丢弃全局信息可能损失上下文；论文未给出自适应融合策略。
- **效率并非绝对最优**：延迟低于 vanilla，但部分场景仍高于 ToMe、Random、FastV、PDrop 等更激进压缩方法，属于精度-效率折中。
- **标注管线风险**：新标注依赖自动 VLM/LLM 管线和人工自标注，可能存在噪声与偏差；正文对标注质量、一致性和失败案例报告有限。
- **多页文档处理近似**：MPDocVQA 将多页拼接为单图，可能引入布局失真，影响与原生多页方法的公平比较。
- **统计严谨性**：未报告多次运行方差、显著性检验或置信区间；实验结论的稳定性证据有限。

（完）

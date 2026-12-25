---
title: "Focus, Don't Prune: Identifying Instruction-Relevant Regions for Information-Rich Image Understanding"
title_zh: 聚焦而非剪枝：为信息丰富图像理解识别指令相关区域
authors: "Kwon, Mincheol, Lee, Minseung, Choi, Seonga, Choi, Miso, Oh, Kyeongjin, Lee, Hyunyoung, Park, Cheonyoung, Song, Yongho, Park, Seunghyun, Kim, Jinkyu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kwon_Focus_Dont_Prune_Identifying_Instruction-Relevant_Regions_for_Information-Rich_Image_Understanding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 在信息图与文档布局中定位指令相关区域以削减视觉token并提取细粒度特征
tldr: 信息图与文档布局等视觉复杂图像需要大量视觉token，给大视觉语言模型带来沉重计算开销。本文提出两阶段框架PinPoint，先通过指令-区域对齐定位与指令相关的图像区域，再对区域进行精细化以提取细粒度视觉特征。实验表明该方法在提升复杂图像推理准确性的同时显著降低视觉token开销，说明聚焦相关区域优于盲目剪枝，为文档与布局类理解提供了高效方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2000, \"height\": 1200}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 4396, \"height\": 791}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 354, \"height\": 354}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 800, \"height\": 2453}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1685, \"height\": 1232}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 800, \"height\": 2453}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1754, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1241, \"height\": 1754}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 582, \"height\": 409}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 679, \"height\": 517}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 443, \"height\": 349}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 395, \"height\": 394}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 408, \"height\": 419}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 348, \"height\": 356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 688, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 596, \"height\": 868}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 415, \"height\": 628}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 902, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 854, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 822, \"height\": 637}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 439, \"height\": 620}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 6776, \"height\": 2350}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 408, \"height\": 611}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 2328, \"height\": 819}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kwon-focus-dont-prune-identifying-instruction-relevant-regions-for-information-rich-image-understanding-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 1806, \"height\": 639}]"
motivation: 信息图与文档布局等复杂图像需要大量视觉token，导致显著计算开销。
method: 提出两阶段框架PinPoint，用指令-区域对齐定位相关区域，再精细化提取细粒度视觉特征。
result: 在信息丰富图像推理任务上提升准确率并显著降低视觉token数量与计算开销。
conclusion: 按指令聚焦相关区域比直接剪枝更有效，为高效细粒度图像理解提供新范式。
---

## Abstract
Large Vision-Language Models (LVLMs) have shown strong performance across various multimodal tasks by leveraging the reasoning capabilities of Large Language Models (LLMs). However, processing visually complex and information-rich images, such as infographics or document layouts, requires these models to generate a large number of visual tokens, leading to significant computational overhead. To address this, we propose PinPoint, a novel two-stage framework that first identifies instruction-relevant image regions and then refines them to extract fine-grained visual features for improved reasoning and efficiency. Central to our approach is the Instruction-Region Alignment, which localizes relevant regions using both visual input and textual instructions. We further introduce new annotations that provide richer ground-truth supervision for instruction-relevant regions across challenging VQA benchmarks: InfographicVQA, MultiPageDocVQA, and SinglePageDocVQA. Experimental results show that PinPoint not only achieves superior accuracy compared to existing methods but also reduces computational overhead by minimizing irrelevant visual tokens.

---

## 论文详细总结（自动生成）

# 论文结构化总结：Focus, Don't Prune（PinPoint）

## 1. 核心问题与研究动机

- **背景**：大视觉语言模型（LVLM）在推理能力上表现出色，但处理**信息密集型图像**（信息图、单页/多页文档布局）时，必须使用高分辨率输入，从而产生大量视觉 token，带来显著的计算开销（如 LLaVA-NeXT 在 InfoVQA 上需要约 39 TFLOPs）。
- **现有方案及其问题**：主流 token 剪枝方法（FastV、PyramidDrop、SparseVLM、ToMe 等）依赖 LLM 解码层的**注意力权重**来估计 token 重要性，但论文指出三个根本缺陷：
  1. **注意力图不可靠**：注意力权重本身不稳定，基于此剪枝容易导致幻觉；
  2. **语义碎片化**：文本等视觉元素跨越多个 token，逐 token 剪枝会破坏其整体语义；
  3. **上下文纠缠**：由于自注意力的全局性，答案相关区域的 token 会与无关上下文纠缠，削弱判别力。
- **核心洞察（论文的"整体含义"）**：作者通过初步实验（图 2）发现，指令相关 token 的占比越高，VQA 准确率越高——仅提供 GT 相关区域 token 时性能最佳，而混合无关 token 时性能下降。因此，论文主张把"**聚焦（Focus）**"放在"剪枝（Prune）"之前：先像"找威利（Where's Wally?）"一样全局扫描定位相关区域，再对区域做精细重编码，而不是在全体 token 中逐个丢弃。
- **贡献概括**：提出两阶段框架 PinPoint（区域选择 + 区域精化）、发布包含"答案框 + 证据框 + 统一框"的指令相关区域标注数据集及自动生成管线、在 4 个 benchmark 上以更少算力取得更优精度。

## 2. 方法论

### 2.1 核心思想
采用**两阶段**架构：(i) 在**区域级**（而非 token 级）建立视觉-指令对齐并选出 top-k 相关区域；(ii) 仅对选中区域**重新编码**，获得去污染、细粒度、数量更少的视觉 token 送入 LLM。整个框架只训练极轻量的对齐模块，主干（ViT、投影层、LLM）全部冻结。

### 2.2 关键流程与细节

- **区域级特征提取**：取 ViT + 投影层输出（进入 LLM 前）的视觉 token $V\in\mathbb{R}^{T\times d}$，reshape 为 2D 空间网格；以窗口 $W\times H$、步长 $S$ 滑动，收集窗口内 token 构成区域表示 $R_i\in\mathbb{R}^{W\times H\times d}$，共 $N_r$ 个区域（数量随输入变化）。文本经 BPE 分词并嵌入为 $T\in\mathbb{R}^{M\times d}$。

- **指令-区域对齐**：针对两个难点（decoder-only 模型无 CLS token；BPE 子词与视觉特征空间不对齐），引入 $K$ 个**可学习引导 query** $E=\{E_1,\dots,E_K\}\in\mathbb{R}^{K\times d}$ 作为共享特征空间桥梁。先用两个 MLP 将 $R_i$、$T$ 映射为 $R'_i$、$T'$；再用缩放点积注意力让 $E$ 分别与二者交互：
  - $A^v_i=\mathrm{softmax}(E R'^{\top}_i/\sqrt{d_k})$，$E^v_i=A^v_i R'_i$（视觉感知表示）
  - $A^t=\mathrm{softmax}(E T'^{\top}/\sqrt{d_k})$，$E^t=A^t T'$（文本感知表示）

- **区域选择**：按 $E^v_i$ 与 $E^t$ 的**余弦相似度**对所有候选区域排序，自适应选取 top-k，直到包围区域面积超过全图面积的比例 $r$（$r=0.6$）。

- **区域精化（Region Refinement）**：只对选中区域**在隔离状态下重新编码**，剥离全局自注意力带来的无关上下文污染，输出更密集、更具判别力、数量显著更少的 token。

- **对比学习目标**（仅训练引导 query 与两个 MLP）：
  - **跨模态对比损失** $L_{inter}=L_{v\to t}+L_{t\to v}$：对称 InfoNCE，将文本表示 $E^t$ 与正区域 $E^v_{pos}$ 拉近，与 batch 内其他未配对样本推远。
  - **图内对比损失** $L_{intra}$：利用"仅部分区域相关"的先验，将 $E^t$ 拉近 $E^v_{pos}$、推远同图内负区域 $E^v_{neg}$。
  - **总损失**：$L_{total}=L_{inter}+\lambda L_{intra}$（$\lambda=0.5$）。正样本定义为"中心距 GT 区域最近的滑动窗口"。

- **配套数据集**：基于 InfoVQA / SPDocVQA / MPDocVQA 构建，提供答案框、**支持性证据框**及统一框（相比仅标注单一答案框的 Visual CoT 更丰富）；通过按数据类型选择模型、结合 OCR 文本存在性判断与人工自标注的自动化管线生成。

## 3. 实验设计

- **数据集 / 场景（4 个）**：
  - **InfoVQA**：高密度信息图，细粒度多模态推理；
  - **SPDocVQA**：单页文档理解；
  - **MPDocVQA**：多页文档（含表格、手写、图表），因 LLaVA-NeXT 不支持多页输入，被拼接为单张近方形图像；
  - **GQA**：自然图像，空间关系与逻辑推理。
- **基座模型（2 个）**：LLaVA-NeXT-Vicuna-7B（仅用其高分辨率视觉特征）、Qwen2-VL-7B。
- **评价指标**：ANLS（Average Normalized Levenshtein Similarity，允许 OCR/拼写误差）、FLOPs、平均延迟（ms）。
- **对比方法**：
  - token 缩减类：Random sampling、ToMe、FastV、PyramidDrop、SparseVLM；
  - 区域聚焦类：ViCrop（rel-attention 变体）；
  - 参照组：Vanilla（不缩减任何 token）。
- **统一超参**：窗口 $10\times10$、步长 7、$r=0.6$、$K=100$、5 epochs、batch 32、学习率 2e-5、$\lambda=0.5$。
- **消融 / 分析组**：$L_{intra}$ 消融（表 3）、区域精化消融（表 4）、参数效率（表 5）、"Ours + Global"（表 2）、定性对比（图 6）。

## 4. 资源与算力

- **GPU**：2 × NVIDIA A100。
- **训练时长**：在 InfoVQA 上训练 **3 个 epoch 即收敛**（batch 32），**总计约 1.33 GPU 小时**。
- **参数效率**：可训练参数 99.4M（占 LLaVA-NeXT-7B 总量 1.40%）、72.6M（占 Qwen2-VL-7B 的 0.86%），即**不足 1.5%**；不涉及 LLM 微调或反向传播。
- **推理开销**：在 LLaVA-NeXT 上，InfoVQA/SPDocVQA/MPDocVQA/GQA 的 FLOPs 分别降至 vanilla 的 65.3% / 55.0% / 56.5% / 59.1%，延迟 381.6 ms（vanilla 569.5 ms）。
- 说明：文中未报告数据标注管线本身的人力/算力成本，也未给出多页拼接的图像预处理开销。

## 5. 实验数量与充分性评估

- **实验组数概览**：
  - 主表（表 1）：2 个模型 × 4 个数据集 × 6–7 个对比方法，规模较大；
  - 表 2：4 种配置（Vanilla / ViCrop / Ours / Ours+Global）× 4 数据集；
  - 表 3：$L_{intra}$ 有/无 × 2 模型 × 4 数据集（同时报告 ANLS 与 Region Acc.）；
  - 表 4：区域精化有/无 × 4 数据集；
  - 表 5：参数占比；图 2：初步验证；图 6：定性对比。
- **充分性**：整体覆盖较完整，关键组件（对齐损失、精化模块）均有消融，并同时给出精度与算力两类指标，较为客观；引入 "Ours + Global" 这一中间配置，有助于分析"纯聚焦"与"全局上下文"的取舍。
- **公平性上可质疑之处**：
  1. **ViCrop 的 FLOPs 异常高**（达 vanilla 的 378%–452%），因其需多轮 VLM 交互，效率对比的"对手"实力可能被放大；
  2. **Qwen2-VL 上相对 vanilla 明显下降**（SPDocVQA 0.9359→0.8977、MPDocVQA 0.7775→0.6723、GQA 0.7687→0.7624），摘要中"superior accuracy compared to existing methods"仅在与压缩方法比较时成立，论文未正面讨论这一落差；
  3. 窗口/步长/$r$/$K$ 全部沿用同一组超参，**缺少敏感性分析**，无法判断是否对不同分辨率或不同基座公平；
  4. MPDocVQA 由论文自行拼接为单图，而对比方法未必使用相同输入构造，存在比较偏差风险；
  5. 区域准确率（Region Acc.）由论文自建标注评估，标注本身由模型辅助管线生成，存在**自评估与标注偏差**的循环风险。

## 6. 主要结论与发现

- **精度提升显著**：在 LLaVA-NeXT 上，InfoVQA 达 0.302

，为所有对比方法中的最高值（且显著超过 Vanilla）；在 SPDocVQA、MPDocVQA 等文档类任务上同样取得一致领先。整体呈现"**信息密度越高、收益越大**"的规律，而在 GQA 这类自然图像任务上优势相对温和——这与"聚焦的价值随无关 token 比例上升而增大"的动机假设一致。

- **精度—算力权衡优于 token 剪枝**：在 FLOPs 降至 vanilla 约 55%–65% 的区间内，PinPoint 的精度不仅未下滑，反而普遍高于 FastV、PyramidDrop、SparseVLM、ToMe 等方法；这说明"先定位后重编码"相比"逐 token 丢弃"能在更少 token 下保留更完整的语义单元，验证了论文关于**语义碎片化**与**上下文纠缠**的诊断。

- **区域精化是必要组件**：消融（表 4）显示去掉隔离重编码、直接在原全局特征中挑出对应 token，精度出现明显回落，说明收益并非单纯来自"少看一些区域"，而来自**去污染后的高质量表示**。

- **图内对比损失有效**：表 3 表明加入 $L_{intra}$ 后 ANLS 与 Region Acc. 同步提升，说明利用"同图内部分区域相关、部分无关"的先验，能让可学习引导 query 学到更具判别力的指令—区域匹配能力，而不仅是跨样本的粗粒度对齐。

- **"全局 + 聚焦"并非简单叠加**：表 2 中 "Ours + Global"（在聚焦结果之外再保留一部分全局 token）相对纯 "Ours" 通常并未带来稳定增益，甚至在某些数据集上略微下降。这支持作者的强主张：**对信息密集图像而言，去掉无关上下文比保留全局上下文更重要**；也间接呼应图 2 的初步实验。

- **参数量极小即可完成对齐**：仅 0.86%–1.40% 的可训练参数、1.33 GPU 小时的训练成本，即可把区域定位能力注入冻结的 LVLM 主干，说明该问题主要瓶颈在"对齐机制"而非"模型容量"，具备较强的即插即用价值。

- **定性结果**：图 6 显示，在信息图与文档中，PinPoint 选中的区域能稳定覆盖图表标题、坐标轴、关键数值或表格单元等答案证据，而基线方法常出现遗漏证据块、仅命中答案文本片段或选中大块无关空白的情形。

## 7. 局限性与可改进方向

- **多页/超高分辨率输入的构造开销未被计入**：MPDocVQA 需将多页拼接为单张近方形图像，带来的分辨率膨胀与预处理成本未在 FLOPs/延迟中单独核算，实际部署时的收益可能小于报告值。

- **Qwen2-VL 上的精度落差缺乏解释**：在更强的原生高分辨率、动态分辨率模型上，PinPoint 相对 vanilla 出现可见下降，论文仅在与压缩方法比较的语境下宣称"更优精度"，未分析是窗口划分与 Qwen2-VL 的 patch 组织方式不兼容、还是其自身视觉 token 已足够紧凑导致"聚焦"引入了信息损失。这削弱了方法的**跨模型普适性**论证。

- **超参固定、缺少敏感性分析**：窗口 $10\times10$、步长 7、覆盖比例 $r=0.6$、引导 query 数 $K=100$ 在所有数据集与两个基座上完全共享，未给出 $r$ 与 $K$ 的扫描曲线。考虑到 $r$ 直接决定 token 预算与召回率之间的权衡，该分析的缺失使"通用性"结论不够稳固。

- **标注与评估的循环风险**：区域标注由自动化管线（模型筛选 + OCR 判据 + 人工自标注）生成，而 Region Acc. 又基于同一套标注评估，缺少独立第三方标注或人工复核的一致性指标（如标注者间一致性），可能存在对自身标注偏好的过拟合。

- **对比基线未充分对齐**：ViCrop 需多轮 VLM 交互导致 FLOPs 高达 vanilla 的 378%–452%，使效率对比显得不够对等；此外区域聚焦类基线仅有一个，缺少更近期的区域选择/视觉搜索方法作为参照。

- **两阶段串行结构带来的延迟下限**：虽然总延迟低于 vanilla，但"先扫描全图再重编码"意味着必须先完成一次全局视觉编码，因此在高分辨率场景下其计算量存在难以压缩的下界；论文未讨论"区域选择失败（如证据区域未被任何窗口覆盖）"时的兜底机制。

## 8. 可复现性与实践要点

- **流程清晰、依赖少**：仅需冻结的 LVLM 视觉前端 + 一个轻量对齐模块（$K$ 个引导 query + 两个 MLP），训练数据为"指令—正区域"配对，正样本定义为"中心距 GT 区域最近的滑动窗口"，实现门槛低。
- **可复现的关键超参已全部公开**：$W\times H=10\times10$、步长 7、$r=0.6$、$K=100$、$\lambda=0.5$、5 epochs、batch 32、lr 2e-5、2×A100。
- **主要复现风险点**：自建标注数据的生成管线细节（模型选择策略、OCR 判据阈值、统一框的合成规则）以及多页拼接方式，需以作者发布的数据集为准；同时需注意不同基座的视觉 token 网格组织方式差异（尤其 Qwen2-VL 的动态分辨率），窗口划分逻辑需相应适配。

## 9. 一句话总结

PinPoint 用一个"**先在区域级定位、再隔离重编码**"的两阶段轻量对齐框架，把信息密集图像上的 token 压缩问题从"逐 token 剪枝"重构为"先聚焦后精化"，在不足 1.5% 可训练参数和约 55%–65% FLOPs 的条件下于多个高密度 benchmark 上取得领先精度，其核心洞察（语义完整性优先于注意力权重、去污染优先于保留全局）比具体模块更具迁移价值，但跨基座普适性、超参敏感性与标注独立性仍是需要补强的环节。

（完）

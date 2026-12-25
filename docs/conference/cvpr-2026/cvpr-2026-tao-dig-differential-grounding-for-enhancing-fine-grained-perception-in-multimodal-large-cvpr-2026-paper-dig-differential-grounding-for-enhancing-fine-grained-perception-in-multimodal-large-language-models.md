---
title: "DiG: Differential Grounding for Enhancing Fine-Grained Perception in Multimodal Large Language Models"
title_zh: DiG：差分定位以增强多模态大语言模型的细粒度感知
authors: "Tao, Zhou, Wang, Shida, Hua, YongXiang, Cao, Haoyu, Xu, Linli"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_DiG_Differential_Grounding_for_Enhancing_Fine-Grained_Perception_in_Multimodal_Large_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 识别并定位相似图像对之间的全部细微差异
tldr: 针对多模态大模型细粒度视觉感知与精确空间推理能力不足的问题，本文提出 DiG 差分定位框架，将识别并定位相似图像对之间全部差异作为代理任务，且不预设差异数量，同时构建基于三维渲染的自动化数据生成管线以产生差异可控的配对图像，并采用渐进式课程学习缓解差异信号稀疏。实验表明该方法有效提升了模型的细微差异检测与空间定位能力，为多图对比式细粒度感知训练提供了新范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 536, \"height\": 356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 5268, \"height\": 1336}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 607, \"height\": 607}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1251, \"height\": 1250}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1224, \"height\": 1245}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 963, \"height\": 788}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 963, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 2788, \"height\": 2613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 2669, \"height\": 2000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 2663, \"height\": 2007}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 659, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 551, \"height\": 314}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 3862, \"height\": 1307}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 376, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 381, \"height\": 380}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 814, \"height\": 469}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 701, \"height\": 695}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 407, \"height\": 394}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 441, \"height\": 450}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 926, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 881, \"height\": 516}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 3, \"index\": 25, \"width\": 3094, \"height\": 3132}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 3, \"index\": 26, \"width\": 907, \"height\": 551}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 3, \"index\": 27, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 3, \"index\": 28, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 3, \"index\": 29, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 3, \"index\": 30, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 3, \"index\": 31, \"width\": 1203, \"height\": 1429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 3, \"index\": 32, \"width\": 1835, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 3, \"index\": 33, \"width\": 1616, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 3, \"index\": 34, \"width\": 644, \"height\": 1750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 3, \"index\": 35, \"width\": 751, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 3, \"index\": 36, \"width\": 644, \"height\": 1750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 3, \"index\": 37, \"width\": 1616, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 3, \"index\": 38, \"width\": 1835, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 3, \"index\": 39, \"width\": 1202, \"height\": 1429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 3, \"index\": 40, \"width\": 727, \"height\": 726}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 3, \"index\": 41, \"width\": 2165, \"height\": 2163}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 3, \"index\": 42, \"width\": 1802, \"height\": 1800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 3, \"index\": 43, \"width\": 920, \"height\": 539}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 3, \"index\": 44, \"width\": 671, \"height\": 670}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 3, \"index\": 45, \"width\": 526, \"height\": 522}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-046.webp\", \"caption\": \"\", \"page\": 3, \"index\": 46, \"width\": 401, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-047.webp\", \"caption\": \"\", \"page\": 3, \"index\": 47, \"width\": 682, \"height\": 676}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-048.webp\", \"caption\": \"\", \"page\": 8, \"index\": 48, \"width\": 436, \"height\": 327}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-049.webp\", \"caption\": \"\", \"page\": 8, \"index\": 49, \"width\": 304, \"height\": 454}]"
motivation: 多模态大语言模型在细粒度视觉感知和精确空间推理方面仍然存在明显局限。
method: 提出差分定位代理任务，让模型识别并定位相似图像对间全部差异，并配合 3D 渲染数据生成与课程学习。
result: 显著增强了 MLLM 对细微视觉差异的检测与精确空间定位能力。
conclusion: 证明差分定位这一可扩展代理任务能有效强化多模态模型的细粒度感知。
---

## Abstract
Multimodal Large Language Models have achieved impressive performance on a variety of vision-language tasks, yet their fine-grained visual perception and precise spatial reasoning remain limited. In this work, we introduce DiG (Differential Grounding), a novel proxy task framework where MLLMs learn fine-grained perception by identifying and localizing all differences between similar image pairs without prior knowledge of their number. To support scalable training, we develop an automated 3D rendering-based data generation pipeline that produces high-quality paired images with fully controllable discrepancies. To address the sparsity of difference signals, we further employ curriculum learning that progressively increases complexity from single to multiple differences, enabling stable optimization. Extensive experiments demonstrate that DiG significantly improves model performance across a variety of visual perception benchmarks and that the learned fine-grained perception skills transfer effectively to standard downstream tasks, including RefCOCO, RefCOCO+, RefCOCOg, and general multimodal perception benchmarks. Our results highlight differential grounding as a scalable and robust approach for advancing fine-grained visual reasoning in MLLMs.

---

## 论文详细总结（自动生成）

# 论文结构化总结：DiG（差分定位）增强多模态大语言模型的细粒度感知

---

## 1. 核心问题与整体含义（研究动机与背景）

- **核心痛点**：多模态大语言模型（MLLM）在整体场景理解、高层语义对齐上表现优异，但在**细粒度视觉感知**与**精确空间推理**上存在明显短板——容易忽略小物体变化、颜色差异、缺失元素等细微视觉线索（图 1 左侧示例）。
- **根源诊断**：作者认为当前预训练范式只提供了“高层语义对齐”的监督，缺少培养细粒度感知敏感度所需的监督信号。
- **现有方案的不足**：
  - 直接在传统感知任务（如视觉定位 RefCOCO）上微调 → 模型易“过特化”，向开放式多模态理解泛化差，且人工标注成本高、多样性受限。
  - 代理任务（视觉拼图、caption 幻觉检测）→ 多停留在**粗粒度或任务特定**层面，未显式针对细粒度感知设计。
  - 基于 RL 的视觉感知增强工作 → 常存在“任务专一性 vs. 泛化性”的权衡，或依赖昂贵人工标注数据。
- **整体含义**：论文提出一个**可扩展、自动可验证**的代理任务范式，试图用“图像对差异识别+定位”作为中间监督，桥接 MLLM 的高层推理与低层感知，并验证该能力可迁移到标准下游任务。

---

## 2. 方法论

### 2.1 核心思想：差分定位（DiG）任务
- 输入元组 \(X=(I_a, I_b, P)\)：\(I_a\) 为参考图，\(I_b\) 为含 \(M\) 处细微修改（增/删/属性变化）的相似图，\(P\) 为指令。
- 模型生成文本序列 \(O\)，可确定性解析为预测框集合 \(B_{pred}=\{b_i\}_{i=1}^N\)；真值为 \(B_{gt}=\{\tilde b_j\}_{j=1}^M\)。
- **关键设定**：不告知模型差异的确切数量，迫使模型自行推断，任务目标是在**完整性**与**空间精度**上同时逼近真值。

### 2.2 自动化数据生成管线（3D 渲染）
- 基于 **Blender** 引擎：JSON 配置文件程序化定义场景（物体数量及形状、材质、颜色、尺寸、空间位置）→ 渲染得 \(I_a\)。
- 对基础配置施加随机修改：从 \([1,N]\) 随机采样差异数 \(K\)，随机选 \(K\) 个不同物体，各随机采样一种修改类型（形状/颜色/尺寸/材质/物体增删）→ 渲染得 \(I_b\)。
- **自动标注**：因修改在 3D 空间程序化定义，其 2D 投影可直接从渲染器提取为边界框 \(B_{gt}\)，完全免除人工标注。
- 难度可控：增大上界 \(N\) 即可提升任务复杂度，无需改动流程。

### 2.3 奖励建模与策略优化（GRPO）
- 三个互补奖励项：
  - **格式奖励** \(r_{format}\)：输出可被解析器 \(\mathcal P(O)\) 解析为有效框列表则记 1，否则记 0（二值结构约束）。
  - **准确率奖励** \(r_{acc}\)：先用**匈牙利算法**求预测框与真值框的一对一二分图匹配，相似度 \(\Phi(b_i,\tilde b_j)\) 由 L1 距离与 GIoU 组合；再由匹配数 \(n_m\) 得精度 \(p=n_m/N\)、召回 \(r=n_m/M\)，计算 \(F1=2pr/(p+r)\)，并对匹配对求平均 IoU，最终 \(r_{acc}=\lambda_1 F1 + \lambda_2 IoU\)。
  - **总奖励**：\(r=(1-\alpha)r_{acc}+\alpha r_{format}\)，格式项权重较小，形成“先格式正确、再精细定位”的分层结构。
- **GRPO 优化**：对每个输入采样 \(G\) 个候选回答，用组内归一化优势 \(A_g=(r_g-\text{mean})/\text{std}\) 赋给每个 token；采用带裁剪的替代目标 + KL 正则项（含裁剪算子约束与对参考策略的偏离惩罚，早期可放松 KL 以鼓励探索）。

### 2.4 课程式难度调度
- 动机：初期模型几乎无法定位差异，奖励长期接近 0（奖励稀疏/坍缩），优化不稳定。
- 三阶段递增：**单差异 → 双差异 → 混合差异**（混合阶段最多 4 处差异），最后阶段**不提供差异数量**以进一步提升难度。
- 效果：把奖励景观从“稀疏”塑形为“稠密”，实现稳定收敛。

---

## 3. 实验设计

- **训练数据**：自建 DiG 数据集约 **4.8K 图像对**，均匀分为 3 个子集（单差异、双差异、混合差异，各约 1.6K），混合场景最多 4 处差异。
- **骨干模型**：Qwen3-VL-8B-Thinking、Qwen3-VL-4B-Thinking；训练框架为 **EasyR1**，目标为 GRPO + KL 正则。
- **评测基准（三大类）**：
  - **细粒度感知**：HalBench、HRBench-8K、POPE、V*、VSR、CV-Bench、MMVP。
  - **通用多模态**：MMBench、MM-Vet、MMStar、ScienceQA、TextVQA、MME、AI2D。
  - **视觉定位**：RefCOCO、RefCOCO+、RefCOCOg，并在 @50/@75/@95 多档 IoU 阈值下评测。
- **对比方法**：
  - 主对照为**同骨干的 Base 版本**（Qwen3-VL-4B/8B-Thinking 原模型）。
  - 横向参考了更大/其他模型：Qwen2.5-VL-7B/72B、InternVL2.5-78B、InternVL3.5-38B、LLaVA-NeXT。
- **消融实验**：
  - 课程调度消融（DiG-1 / DiG-2 / DiG-Mix，4 个基准）。
  - 奖励组件消融（仅 Format / Format+IoU / Format+F1 / 三者全开，4 个指标）。
- **其他分析**：训练过程中准确率奖励曲线可视化（三阶段各一图）、差异定位动态过程可视化（Step 0/5/10/40）、细粒度视觉推理定性案例（图 6）。

---

## 4. 资源与算力

- **论文正文未明确给出** GPU 型号、数量、训练时长、显存消耗等算力信息。
- 仅可推断的间接信息：使用 Qwen3-VL-4B/8B-Thinking 两个规模骨干，训练语料约 4.8K 图像对，框架为 EasyR1（GRPO）；文中称“实现与超参数细节见附录”，但附录内容未包含在给定文本中。
- **结论**：算力可复现性信息不足，需要查阅附录才能确认训练开销。

---

## 5. 实验数量与充分性

- **规模概览**：
  - 主实验 3 张表：感知 7 个基准 × 2 个模型规模；通用 7 个基准 × 2 规模；定位 3 个数据集 × 9 项指标 × 2 规模。
  - 消融 2 组：课程调度（4 种设置 × 4 基准）、奖励组件（4 种设置 × 4 指标）。
  - 另有 3 类定性/过程分析（训练曲线、定位动态、案例对比）。
- **充分性评价**：
  - **优点**：覆盖面广（感知/定位/通用三线并进），双模型规模验证了可扩展性，消融针对关键设计（课程、奖励）逐一拆解，逻辑闭环。
  - **待加强之处**：
    - 缺少与**同类 RL 代理任务方法**（如 Perception-R1、VICRIT、视觉拼图类方法）的**直接同设定对比**，主对照基本是“Base 模型 vs. DiG”，横向表格中的其他模型属背景参考，非严格对照。
    - 未见多次随机种子的重复实验与方差/置信区间报告，部分提升幅度很小（如 POPE +0.1/+0.2、HRB8K +0.5），难以排除随机波动。
    - 训练数据仅约 4.8K 对，未给出随数据规模增长的性能曲线，可扩展性主张主要由数据管线设计而非实验证据支撑。
    - 缺少“DiG 数据直接用于 SFT 而非 RL”的对照，难以分离代理任务本身与 RL 优化各自贡献。

---

## 6. 主要结论与发现

- **细粒度感知全面提升**：8B 模型在 HalBench +3.4、V* +2.1、CV-Bench +0.8、MMVP +1.4、VSR +0.4；4B 模型 HalBench +3.8、HRB8K +1.7、VSR +1.4。两规模平均分分别提升 +1.0（4B：78.9→79.9）与 +1.2（8B：79.3→80.5）。
- **向通用多模态能力迁移**：4B 在 MMStar +3.5、ScienceQA +2.3；8B 在 MMBench +2.2、MME +17.5、TextVQA +2.0，表明细粒度感知提升可反哺高层推理与图文对齐。
- **向标准定位任务迁移显著**：RefCOCO 平均提升约 2–3 分（8B 在 testB@50 上 +4.7：81.7→86.4），RefCOCO+ 与 RefCOCOg 同样一致提升，@75/@95 高阈值下亦有效。
- **课程调度有效**：DiG-1 → DiG-2 → DiG-Mix 在 HalBench、TextVQA、AI2D、MMBench 上呈单调递增，DiG-Mix 最优。
- **奖励设计需互补**：仅用 IoU 明显掉点（因可“高 IoU 但漏检”），仅用 F1 缺空间约束；IoU+F1 组合最佳（RefCOCO 88.6/91.5/83.5）。
- **训练动态可解释**：准确率奖励从近零逐步爬升，定位框从粗糙错误逐步收敛为精确一致，说明模型在 RL 反馈中逐步内化了“差分定位”概念。

---

## 7. 优点

- **任务设计新颖且优雅**：把“找差异”形式化为开放生成的定位问题，且**隐藏差异数量**，同时逼迫模型具备检测完整性与空间精度，是天然可自动验证的代理任务。
- **数据零人工标注**：3D 渲染管线保证真值框精确一致，且差异数量/类型/位置/细微程度完全可控，难度可平滑外推。
- **针对性解决优化难题**：显式识别出“差异信号稀疏导致奖励坍缩”这一关键工程障碍，并用课程学习给出有效解法，训练曲线与消融均可佐证。
- **奖励函数设计细致**：用匈牙利匹配解决多目标一对一对应，F1（检测完备）+ IoU（空间精度）双项互补，格式项作分层前置约束。
- **验证维度完整**：同时在细粒度感知、视觉定位、通用多模态三线评测，双模型规模验证，迁移性论证有力。
- **定性分析扎实**：定位动态可视化与细粒度推理案例（尺寸比较、深度顺序、颜色/类别属性）直观展示了能力增益来源。

---

## 8. 不足与局限

- **合成到真实的域差距**：训练数据全部来自 Blender 渲染的合成场景，物体类型与视觉统计分布与自然图像差异大；论文未分析模型在真实场景细微差异（如自然图像中的小文字、遮挡、光照变化）上的鲁棒性，存在过拟合渲染伪影的风险。
- **数据规模偏小、难度上限有限**：仅约 4.8K 图像对，混合集最多 4 处差异；论文宣称“可扩展”，但未提供更大规模（如 10 万级）或更多差异数下的实证。
- **缺少同类方法直接对比**：未在相同训练设置下与 Perception-R1、VICRIT、拼图类代理任务等方法对比，方法优越性论证不够充分。
- **部分收益微弱且无统计显著性**：POPE、HRB8K 等基准增益仅 0.1–0.5，且 4B 模型在 MMVP 上出现 −1.0 的退化，未报告多随机种子方差。
- **关键超参与算力信息缺失**：正文未给出 α、λ₁、λ₂、KL 系数 β、学习率、采样数 G、GPU 型号与数量、训练时长等，复现成本

较高；同时附录未包含在给定文本中，无法核验具体训练开销与超参数设置。

- **差异类型与真实感知仍有简化**：DiG 的差异主要是程序化、离散、边界清晰的物体级修改（增删/属性变化），而真实场景中的细粒度感知常涉及连续属性变化、模糊边界、遮挡、光照与上下文依赖；论文未系统分析这种任务分布差异对迁移效果的影响。
- **奖励权重与课程边界缺少敏感性分析**：格式奖励权重 \(\alpha\)、\(\lambda_1/\lambda_2\)、KL 系数以及三阶段课程的分界与差异数上限均依赖人工设定，正文未报告这些超参变化下的性能稳定性，也未尝试自适应难度调度。
- **失败案例与退化现象分析不足**：4B 模型在 MMVP 上出现 −1.0 的退化，部分基准增益仅 0.1–0.5，但论文未对退化样本、解析失败样本或“高 IoU 但漏检/误检”的典型失败模式做深入归因。
- **格式解析器的鲁棒性边界未充分讨论**：奖励依赖确定性解析器将开放生成文本转为框集合，若模型输出格式轻微偏离或出现冗余描述，可能被格式奖励惩罚；这种约束对模型自然语言表达自由度的潜在影响缺少分析。
- **评测饱和与数据污染风险未讨论**：部分通用基准（如 POPE、MMBench）已接近性能上限，增益的解释力有限；论文未说明训练数据与评测集之间是否存在潜在重叠或污染风险。

（完）

---
title: "OddGridBench: Exposing the Lack of Fine-Grained Visual Discrepancy Sensitivity in Multimodal Large Language Models"
title_zh: OddGridBench：揭示多模态大模型细粒度视觉差异敏感性的缺失
authors: "Weng, Tengjin, Jiang, Wenhao, Wang, Jingyi, Li, Ming, Ma, Lin, Ming, Zhong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Weng_OddGridBench_Exposing_the_Lack_of_Fine-Grained_Visual_Discrepancy_Sensitivity_in_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 基准揭示MLLM在细粒度视觉差异检测上的失败
tldr: 多模态大模型在多种视觉语言任务上表现优异，但其在低层视觉感知尤其是细粒度视觉差异检测上的能力仍缺乏系统分析。作者提出可控基准OddGridBench，包含1400余张网格图像，其中仅有一个元素在颜色、大小、旋转或位置等属性上与其他元素不同。评测显示包括Qwen3-VL、InternVL3.5在内的开源与闭源模型均存在明显的差异敏感度不足。该基准揭示了多模态大模型细粒度视觉感知的系统性短板，为后续感知增强研究提供了诊断工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1083, \"height\": 249}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1083, \"height\": 249}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1083, \"height\": 249}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 685, \"height\": 775}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 589, \"height\": 589}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 462, \"height\": 462}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 555, \"height\": 634}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 546, \"height\": 736}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 783, \"height\": 783}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 825, \"height\": 481}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 542, \"height\": 466}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-weng-oddgridbench-exposing-the-lack-of-fine-grained-visual-discrepancy-sensitivity-in-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 538, \"height\": 457}]"
motivation: 多模态大模型的细粒度视觉差异检测能力缺乏系统评估与诊断工具。
method: 构建含1400余张网格图像的可控基准，仅一个元素在一项或多项视觉属性上不同。
result: 包括Qwen3-VL与InternVL3.5在内的模型均表现出明显的差异敏感度不足。
conclusion: 细粒度视觉差异感知是当前多模态大模型的系统性短板，需专门基准加以诊断。
---

## Abstract
Multimodal large language models (MLLMs) have achieved remarkable performance across a wide range of vision-language tasks. However, their ability in low-level visual perception, particularly in detecting fine-grained visual discrepancies, remains underexplored and lacks systematic analysis.In this work, we introduce OddGridBench, a controllable benchmark for evaluating the visual discrepancy sensitivity of MLLMs. OddGridBench comprises over 1,400 grid-based images, where a single element differs from all others by one or multiple visual attributes such as color, size, rotation, or position.Experiments reveal that all evaluated MLLMs, including open-source families such as Qwen3-VL and InternVL3.5, and proprietary systems like Gemini-2.5-Pro and GPT-5, perform far below human levels in visual discrepancy detection. We further propose OddGrid-GRPO, a reinforcement learning framework that integrates curriculum learning and distance-aware reward. By progressively controlling the difficulty of training samples and incorporating spatial proximity constraints into the reward design, OddGrid-GRPO significantly enhances the model's fine-grained visual discrimination ability.We hope OddGridBench and OddGrid-GRPO will lay the groundwork for advancing perceptual grounding and visual discrepancy sensitivity in multimodal intelligence.All resources will be publicly released upon acceptance.

---

## 论文详细总结（自动生成）

# OddGridBench 论文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：多模态大语言模型（MLLM）在高层次视觉语言任务（图像描述、指代表达理解、视觉常识推理、数学/图表/符号推理等）上进展显著，但其**低层视觉感知能力**——特别是对细粒度视觉差异的敏感性——缺乏系统评估与分析。
- **认知科学背景**：人类视觉系统遵循“最小可觉差（JND）”与“pop-out 效应”，能在杂乱或高度同质的场景中迅速识别破坏均匀性的元素。作者以“找不同（Odd-One-Out）”范式模拟这一能力，将其作为模型感知敏感性的直接探针。
- **核心论断**：细粒度视觉差异敏感性是空间推理、物体理解、grounding 与 VQA 的**前置能力**；该底层能力的薄弱会削弱 MLLM 高层能力的可靠性。现有基准主要覆盖高层语义推理，恰恰遗漏了这一维度。
- **整体含义**：论文既提供“诊断工具”（OddGridBench），也提供“治疗方案”（OddGrid-GRPO），目标是推动感知 grounded 的多模态智能研究。

## 2. 方法论

### 2.1 OddGridBench：可控网格差异基准

- **范式**：每张图为一个网格（5–9 行 × 5–9 列），网格内图标高度相似，**仅一个元素**与其他元素在单一或多个低层视觉属性上存在差异，模型需输出该异常格的（行, 列）坐标。
- **四类单属性差异的参数化控制**：
  - **颜色（ΔE）**：在 CIE-Lab 空间采样，ΔE ∈ [5, 20]，覆盖从不可觉到明显可觉的过渡。
  - **大小（Δs）**：缩小至 85%–95% 或放大至 105%–115%。
  - **旋转（Δθ）**：±5°–25°（分正负方向区间）。
  - **位置（[Δx, Δy]）**：相对格心在水平/垂直方向偏移 block size 的 5%–12%。
- **多属性组合**：2-Type、3-Type、4-Type，引入属性间交互，提高难度。
- **基础布局参数**：Grid size（空间密度/感知复杂度）、Block size（随机 60–80 像素）。
- **图标来源**：IconFont 人工精选 300 个 SVG（Artificial / Natural / Symbolic 各 100）用于测试与验证；Material Design Icons 采集 10,000 个 SVG 用于训练集。
- **数据规模**：测试 1,400 张（7 类 × 200）、验证 400 张、训练 30,000 张；全部由参数化 Python 程序生成并记录元数据，保证可复现与定量分析。

### 2.2 OddGrid-GRPO：课程学习 + 距离感知奖励

- **动机**：现有 MLLM 不仅差异感知弱，还常在结构化网格中“数错行列”；标准 GRPO 的二值奖励无法表达“预测格与真值格相邻但非精确”的中间状态。
- **难度评分与数据划分**：由**网格大小、异常属性数量、扰动幅度**共同决定难度（网格越大、属性越少、扰动越小 → 越难）。按难度排序切分为 Easy 15K / Medium 10K / Hard 5K。
- **三阶段渐进训练**：
  - Step 1：15K easy，建立粗粒度空间对齐；
  - Step 2：5K easy + 10K medium，提升中等差异下泛化；
  - Step 3：引入 5K hard 并混入较易样本以稳定优化。
- **距离感知奖励**：
  - 计算预测格与真值格的欧氏距离 `d = sqrt((r_p − r_g)² + (c_p − c_g)²)`；
  - 精确匹配给 `r_d = 1`；否则 `r_d = max(exp(−d²/(2σ²)) − β, 0)`，其中 `σ = λ·sqrt(n_rows² + n_cols²)`（尺度自适应，λ=0.25，β=0.3 用于截断远距离预测的奖励）；
  - 总奖励 `r_overall = (1 − ω)·r_d + ω·r_f`，ω=0.2，`r_f` 为格式奖励以保证输出结构一致。
- **优化框架**：基于 EasyR1 的多模态 RL 框架，采用 GRPO 类策略优化。

## 3. 实验设计

- **评测基准**：OddGridBench 测试集（1,400 样本，7 类）。
- **对比模型（19 个，9 个家族）**：
  - 开源：Phi-3.5-Vision、SAIL-VL2 (2B/8B)、LLaVA-OneVision-1.5 (4B/8B)、LLaVA-v1.6-34B、InternVL3.5-38B、Molmo-72B、Qwen2.5-VL (7B/72B)、Qwen3-VL (2B/4B/8B/30B-MoE/32B)；
  - 闭源：Gemini-2.0-Flash、Gemini-2.5-Flash、Gemini-2.5-Pro、GPT-5；
  - 人类基线：随机抽取 350 个样本（每类 50），3 名受训标注者独立标注，取平均正确率。
- **分析维度**：
  1. 主评测（Table 1）：各模型在 7 类上的严格准确率；
  2. 差异幅度敏感性（Fig. 6）：将各属性差异范围等分为 5 个区间，观察准确率随差异增大的变化；
  3. 定位误差分析（Table 2）：引入 **Tolerance Accuracy（TolAcc，±1 行 ±1 列内算对）** 与 **Labeled Grid Accuracy（LabeledAcc，图中显式标注行列索引）**；
  4. RL 方法对比（Table 3）：Baseline、GRPO、GSPO、OddGrid-GRPO，以及两个消融变体（w/o 距离奖励、w/o 课程引导）；
  5. 训练动态（Fig. 7）：奖励曲线与收敛速度对比。

## 4. 资源与算力

- 文中明确给出 RL 训练配置：
  - 基座模型 **Qwen3-VL-2B**，框架 **EasyR1**；
  - 优化器 AdamW，学习率 1×10⁻⁶，weight decay 1×10⁻²，梯度裁剪 1.0，KL 惩罚系数 1×10⁻²；
  - 每次 rollout 生成 3 个样本，训练 **100 步**，global batch size 256；
  - 硬件：**4×A800 GPU**。
- **未明确说明**：训练总时长/墙钟时间、推理评测阶段所用 GPU 资源、人类标注的耗时与报酬等。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主基准评测：19 个模型 × 7 类指标（含人类基线）；
  - 差异幅度敏感性：4 个属性 × 5 个区间（Fig. 6）；
  - 定位精度分析：5 个代表模型 × 3 种指标（Table 2）；
  - RL 方法对比：6 种配置 × 7 类指标（Table 3）+ 训练曲线；
  - 消融实验：2 组（去除距离奖励、去除课程引导）。
- **充分性评价**：
  - **较充分**：模型覆盖面广（开源+闭源、2B–72B 跨尺度），同时具备人类对照、敏感性曲线、细粒度误差分解与训练动力学分析，形成“诊断—分析—改进—验证”的完整链条。
  - **客观性/公平性**：所有 RL 实验使用相同配置以保证公平；基准采用参数化生成与统一评测协议，可复现性较好；人类评测采用 3 人独立标注。
  - **仍显不足**：RL 仅在单一 2B 模型、100 步、单一超参组合上验证，缺乏跨尺度/跨家族的可迁移性验证；消融仅两个模块，未拆分课程调度各阶段贡献。

## 6. 主要结论与发现

- **整体差距显著**：人类总准确率 **87.47%**，最好的模型 Qwen3-VL-32B 仅 **68.07%**；GPT-5 仅 28.93%，Gemini-2.5-Pro 49.29%，大量模型（Phi-3.5-Vision 1.79%、LLaVA-v1.6-34B 2.71%、Qwen2.5-VL-7B 2.00%）接近随机水平（2.43%）。
- **维度不均衡**：颜色最容易（人类 91.33%，Qwen3-VL-32B 85%），**旋转（人类 82.67%）与位置（人类 78.00%）最难**，模型在这两项普遍低于 55%；多属性组合（3-Type、4-Type）对多数模型反而比单属性更易（因差异叠加更显著）。
- **规模非决定性因素**：Qwen3-VL-2B/4B 显著优于 InternVL3.5-38B、Molmo-72B 等更大模型，说明细粒度感知更依赖**数据对齐与感知耦合**而非参数量；30B-MoE 版本反低于 4B，暗示架构/路由差异的影响。
- **闭源无明显优势**：Gemini-2.5-Pro 是闭源最佳，但仍落后于 Qwen3-VL-4B。
- **差异幅度效应**：随 Δ 增大准确率上升，但颜色提升最快，旋转/位置提升最慢，说明模型依赖粗粒度视觉线索。
- **误差以“近邻偏差”为主**：TolAcc 大幅高于严格准确率（如 Qwen3-VL-4B 52.43→74.14，InternVL3.5-38B 27.07→53.29），表明模型常能大致定位但**空间校准精度不足**；显式标注行列索引后准确率亦上升（LabeledAcc），说明计数/索引推理是部分误差来源。
- **OddGrid-GRPO 有效**：Baseline 17.14% → GRPO 70.86% → GSPO 75.93% → **OddGrid-GRPO 82.64%**；相对 GRPO 增益 +11.78，其中旋转 +13.0、位置 +23.0 提升最明显；消融显示距离奖励（−10.14）与课程引导（−4.21）均贡献显著；训练曲线显示更快收敛与更高最终奖励。

## 7. 优点

- **可控、可复现的心理物理式基准**：全部图像由参数化程序生成，差异幅度可连续调节、元数据

- **可控、可复现的心理物理式基准**：全部图像由参数化程序生成，差异幅度可连续调节、元数据完整记录，支持“差异幅度—准确率”的定量曲线分析，而非仅给出单一总分；这一设计使基准兼具**诊断性**与**可解释性**。
- **诊断—分析—改进—验证的完整链条**：论文不只提出基准并报告模型“不行”，还进一步用 TolAcc、LabeledAcc 拆解误差来源，并据此设计针对性 RL 方案，最后用消融与训练曲线验证各组件贡献，逻辑链条完整。
- **奖励设计具有明确原理**：距离感知奖励用尺度自适应的 σ 与截断阈值 β，将“相邻但非精确”的中间状态纳入优化信号，缓解二值奖励在结构化网格任务中的稀疏性问题；这一设计可迁移到其他需要空间坐标输出的任务。
- **误差分析细致且具洞察**：TolAcc 与严格准确率的对比揭示了“近邻偏差”这一被总分掩盖的现象；LabeledAcc 进一步区分了“感知失败”与“计数/索引失败”，对后续改进方向有直接指导意义。
- **对比公平性较好**：RL 各方法使用相同基座、相同数据、相同超参与训练步数，消融变体仅改动单一模块，归因相对清晰；人类基线由 3 名受训标注者独立完成，提供了有意义的性能上限参照。
- **结论具有反直觉价值**：如“规模非决定性因素”“多属性组合反而更易”“闭源无明显优势”等发现，对当前“堆参数/堆数据”的主流叙事构成有益补充。

## 8. 局限与可质疑之处

- **合成域与真实场景的差距**：基准使用 SVG 图标在规则网格中渲染，与自然图像在纹理、光照、遮挡、噪声等方面差异较大，生态效度（ecological validity）有限；模型在该基准上的表现能否外推到真实细粒度感知任务（如工业质检、医学影像、遥感变化检测）尚待验证。
- **任务范式的人工性**：要求输出（行, 列）坐标是一种高度结构化的回答形式，可能同时考察了计数、索引与格式遵循能力，而非纯粹的“差异敏感性”；论文虽用 LabeledAcc 部分剥离该因素，但两种能力仍难以完全解耦。
- **训练数据污染的潜在风险**：图标来源（IconFont、Material Design Icons）为公开资源，相关 SVG 及渲染图可能已出现在 MLLM 预训练语料中，严格准确率的绝对数值可能受记忆效应影响；论文未讨论去污染或记忆性检验。
- **RL 验证范围有限**：仅在 Qwen3-VL-2B 单一基座、100 步训练、单一超参组合上验证；缺少跨规模（如 4B/8B/32B）、跨家族（InternVL、LLaVA 等）的可迁移性实验，也未与 LoRA/全参微调、SFT、其他 RL 变体做更广对比。
- **消融粒度较粗**：仅拆分“距离奖励”与“课程引导”两个模块，未拆分课程三阶段的各自贡献，也未考察 σ、β、λ、ω 等关键超参的敏感性；距离奖励与格式奖励的权重 ω 是否最优缺乏依据。
- **难度评分定义不够透明**：难度由网格大小、属性数量、扰动幅度共同决定，但三者的组合方式与权重未给出公式化说明，可能影响 Easy/Medium/Hard 划分的可复现性与公平性。
- **人类基线规模有限**：仅 350 样本、3 名标注者，未报告标注者间一致性（如 Fleiss' κ）与置信区间，87.47% 这一上限的稳健性有待加强。
- **缺少定性与失败案例分析**：论文以定量指标为主，缺少对典型失败样本的可视化与归因讨论（例如模型在旋转任务上究竟混淆了哪些角度区间），不利于后续研究者定位问题。
- **评测协议细节**：坐标索引基准（0 起或 1 起）、输出格式容错策略、随机种子与多次评测方差等信息在总结中未见充分说明，可能影响跨模型比较的严格性。

## 9. 启示与可扩展方向

- **将“感知 grounded”纳入 MLLM 评测体系**：OddGridBench 表明高层语义能力与低层感知敏感性并不同步，未来多模态评测应把细粒度感知作为独立维度，而非隐含在 VQA/描述任务中。
- **课程式 RL 与密集奖励的通用价值**：难度分级 + 距离感知奖励的组合可推广到 grounding、OCR 定位、图表数值读取、机器人空间指代等需要精确坐标输出的任务。
- **感知能力与架构/数据的耦合**：Qwen3-VL-2B 超越 38B/72B 模型的现象提示，细粒度感知更依赖视觉编码器分辨率、token 压缩策略与感知导向的数据配比，值得作为独立研究方向。
- **从合成到真实的迁移路径**：可构建“合成预训练—真实微调”的课程，或在真实图像上以参数化方式注入可控微扰（颜色偏移、几何变换），检验基准结论的跨域稳健性。
- **多属性差异的交互建模**：论文发现多属性组合反而更易，这一现象值得进一步用心理物理实验范式（如阈值测量、阶梯法）刻画，探索模型是否存在“属性通道”式的独立感知机制。
- **与工具/高分辨率策略结合**：可考察“先粗定位再局部放大”的迭代感知范式、视觉工具调用或显式行列标注提示，是否能以更低成本逼近人类水平。

## 10. 一句话总结

OddGridBench 以心理物理式的可控网格差异范式，系统揭示了当前 MLLM 在细粒度视觉差异敏感性上的显著短板（最佳模型 68.07% vs 人类 87.47%）与“近邻偏差”式误差结构，并通过课程学习与距离感知奖励的 OddGrid-GRPO 将 2B 模型从 17.14% 提升至 82.64%，为“感知 grounded 的多模态智能”提供了兼具诊断性与改进性的研究框架。

（完）

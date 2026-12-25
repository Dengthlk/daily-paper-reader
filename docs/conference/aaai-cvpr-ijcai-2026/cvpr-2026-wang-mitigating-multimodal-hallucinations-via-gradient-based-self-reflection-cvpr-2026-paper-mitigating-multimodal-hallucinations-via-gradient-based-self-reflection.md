---
title: Mitigating Multimodal Hallucinations via Gradient-based Self-Reflection
title_zh: 通过基于梯度的自我反思缓解多模态幻觉
authors: "Wang, Shan, Shen, Maying, Chang, Nadine, Nguyen, Chuong, Li, Hongdong, Alvarez, Jose M."
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Mitigating_Multimodal_Hallucinations_via_Gradient-based_Self-Reflection_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 将幻觉归因于文本-视觉偏置与共现偏置，并用梯度估计视觉与文本token的贡献
tldr: 多模态大模型常出现与视觉输入不符的幻觉，其根源在于过度依赖提示与既有输出的文本-视觉偏置，以及频繁共现造成的共现偏置。作者提出GACD，一种推理阶段的约束解码方法，利用一阶泰勒梯度估计视觉特征与文本token对输出的影响以完成偏置估计，从而同时抑制两类偏置。该方法无需辅助模型与微调，可直接应用于现有模型，实验显示其能有效降低幻觉并保持生成质量。该工作为免训练幻觉缓解提供了可迁移的token级影响力分析思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2666, \"height\": 1264}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1798, \"height\": 606}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 1200, \"height\": 714}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 640, \"height\": 443}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 1200, \"height\": 715}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 500, \"height\": 375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1538, \"height\": 934}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 978, \"height\": 796}]"
motivation: 多模态大模型易产生幻觉，源于过度依赖提示与历史输出的文本-视觉偏置，以及频繁共现导致的共现偏置。
method: 提出GACD推理时约束解码方法，用一阶泰勒梯度估计视觉与文本token对输出的贡献，同时抑制两类偏置且无需微调。
result: 实验表明该方法在不引入辅助模型的情况下有效降低多模态幻觉并保持生成质量。
conclusion: 说明基于梯度的影响力估计可作为免训练、易迁移的幻觉缓解与偏置诊断手段。
---

## Abstract
Multimodal large language models (MLLMs) achieve strong performance across diverse tasks but remain prone to hallucinations, where outputs are not grounded in visual inputs. This issue can be attributed to two main biases: text-visual bias, the overreliance on prompts and prior outputs, and co-occurrence bias, spurious correlations between frequently paired objects. We propose Gradient-based Influence-Aware Constrained Decoding (GACD), an inference-based method, that addresses both biases without auxiliary models, and is readily applicable to existing models without finetuning. The core of our approach is bias estimation, which uses first-order Taylor gradients to understand the contribution of individual tokens--visual features and text tokens--to the current output. Based on this analysis, GACD mitigates hallucinations through two components: (1) suppressing spurious visual features correlated with the output objects, and (2) rebalancing cross-modal contributions by strengthening visual features relative to text. Experiments across multiple benchmarks demonstrate that GACD effectively reduces hallucinations and improves the visual grounding of MLLMs outputs.

---

## 论文详细总结（自动生成）

# 论文总结：Mitigating Multimodal Hallucinations via Gradient-based Self-Reflection

## 1. 核心问题与研究动机

- **问题**：多模态大语言模型（MLLM）虽在多任务上表现强劲，但仍频繁产生"幻觉"——输出内容与视觉输入不一致，削弱了模型可信度。
- **两类根源性偏置**：
  - **文本-视觉偏置（text-visual bias）**：生成时过度依赖提示词与已生成的历史输出，忽视视觉证据；序列越长该偏置越严重（"视觉遗忘"）。
  - **共现偏置（co-occurrence bias）**：训练数据中的虚假统计相关（如"椅子"与"桌子"常共现）导致模型基于共现而非真实视觉证据预测不存在的物体。
- **现有方法不足**：
  - 训练类方法（RLHF、微调、偏好优化）成本高，需数据与统计先验。
  - 推理类方法虽轻量，但常依赖辅助模型（分割、检测、额外 MLLM）引入额外误差；多采用启发式、跨数据集难泛化的先验；且多对全部视觉特征均匀加权，缺乏 token 级粒度，难以处理共现偏置。
- **目标**：提出一种**无需辅助模型、无需微调、无外部监督**的推理阶段方法，同时缓解两类偏置，并提供样本级、token 级的偏置量化。

## 2. 方法论（GACD）

### 核心思想
通过**一阶泰勒展开的梯度**量化每个视觉 token 与文本 token 对当前输出 logit 的贡献（影响力），据此在解码时对 token 影响进行**重加权**，实现"自我反思"式的偏置修正。

### 关键技术细节

1. **Token 影响力估计**
   - 对 step-m 的 logits 做一阶泰勒展开，将输出 logit 分解为视觉 token、提示 token、历史输出 token 的雅可比梯度贡献之和。
   - 用梯度的 **L1（Manhattan）范数**近似每个 token 的重要性：`I = ||∂z/∂t||₁`。
   - 按组聚合得到视觉组影响 `Ivm`、提示组影响 `Ipm`、历史输出组影响 `Iym`，从而在**样本级**分解各模态的贡献，诊断偏置严重程度。

2. **组件一：对象感知的视觉 token 分组（Object-aware Visual Token Grouping）**
   - 用 spaCy 检测历史输出 `y<m` 中的名词作为"对象提及"。
   - 对每个名词 `yi`，取对其影响最大的视觉 token（`argmax`）构成掩码，累积得到 `Mm`。
   - 用 Hadamard 积将视觉 token 划分为**对象相关集 `to`** 与**对象无关集 `tu`**；仅名词预测时启用（共现偏置发生在对象对之间），非名词步骤 `to=∅`。

3. **组件二：锚定特定的影响力加权解码（Anchor-specific Influence-weighted Decoding）**
   - 以 `{to, tp, y<m}` 构造"负向引导 logits" `zom`，原始 logits 为 `z*m`。
   - 调整公式：`ẑm = (1 + αm) z*m − αm zom`，`αm ≥ 0`；该调整等价于增大 `KL(σ(z*m) || σ(zom))`，从而强调与已提及对象无关的视觉 token `tu` 的贡献。
   - `αm` 由影响力量级**解析求解**：使 `tu` 影响对齐主导文本影响 `Itm = max(Ipm, Iym)`（与提示对齐保证视觉落地，与历史输出对齐防止视觉遗忘），并施加非负性与上界约束（保证对象相关视觉与提示影响不被反向压制）。
   - 与依赖置信度阈值、需经验调参的 VCD/M3ID 等自适应合理性约束形成对比。

4. **样本依赖早停（Sample-dependent Early Stopping）**
   - 若 EOS 后 token 的**视觉影响比** `rvm = Ivm/(Ivm+Ipm+Iym)` 低于阈值 `ε`，则提前终止生成，防止长序列中的低视觉落地输出。

## 3. 实验设计

- **数据集 / 场景**：
  - 生成式图像描述：**AMBER**、**MSCOCO** 子集（CHAIR 指标）。
  - 生成式 VQA：**LLaVA-QA90**（GPT-4V 打分 Accuracy 与 Detailedness）。
  - 判别式任务：**AMBER**（判别式 VQA）、**POPE**（MSCOCO 对抗设置，存在性 VQA）。
- **评价指标**：CHAIR 的句子级/实例级幻觉率（CS/CI）、召回（R/cov）、长度（Len）、共现幻觉（cog）、AMBER 总体分、判别任务的 Acc 与 F1、GPT-4V 的 Acc/Det。
- **对比方法**：
  - 对齐类：**RLAIF-V**。
  - 对比解码类：**VCD**、**M3ID**、**AVISC**。
  - 检测/校正类：**Woodpecker**（POPE）。
- **测试模型**：LLaVA-v1.5、InstructBLIP、mPLUG-Owl2、LLaVA-v1.6、Qwen2-VL、InternVL2。
- **消融与额外分析**：
  - 组件消融（Visual Amplification / Co-occurrence Reduction / Early Stopping）。
  - 梯度计算方式对比（Integrated Gradients / SIG vs 直接梯度）。
  - 范数选择（L1 / L2 / L∞）。
  - 运行时与计算开销（TFLOPs、ms）。
  - 视觉影响比与 Text-Visual GAP 分析、共现偏置统计（100 张仅椅子 + 100 张仅桌子图像）、按问题类别与按模型的分项分析。

## 4. 资源与算力

- **GPU**：NVIDIA **A40**，**batch size = 1**。
- **训练**：方法为纯推理阶段后处理，**无需训练**，因此未报告训练时长或 GPU 数量。
- **推理开销**：视觉编码器仅运行一次，第二遍作用于少量 token；POPE 上 TFLOPs 与运行时间相对基线约 **+101.44%**（与 VCD 的 +100.10% 相当）。文中未明确报告 A40 的具体数量与总实验耗时。

## 5. 实验数量与充分性评估

- **规模**：覆盖 3 类任务、4 个主要 benchmark、6 个 MLLM 基线，对比 4–5 个 SOTA 方法；另有 3 组组件消融、2 组梯度方法对比、3 种范数对比、运行时分析、2 组统计性偏置分析、按类别与按模型的分项分析，整体约十余组实验。
- **充分性**：较为充分——横跨生成与判别任务、多个模型架构、多种对照方法，并补充了机制层面的可视化与统计分析，能支撑"两类偏置分别被缓解"的论点。
- **客观性与公平性**：
  - 与主流方法在统一基线和同一评测协议下比较，模型默认参数保持不变，仅设置最大输出长度 256，基本公平。
  - 存在需注意之处：早停阈值 `ε` 与 `αm` 上限是**按模型经验设定**的（如 LLaVA-v1.5 为 7%、InstructBLIP 为 25%、mPLUG-Owl2 为 2.5%、InternVL2 为 10%；α 上限判别任务 5、生成任务 3），其他方法是否享有同等的逐模型调参不完全对等。
  - 部分表格在提取文本中出现数值重复或错位（如 LLaVA-v1.6 基线行与某 Ours 行数值相同），可能影响逐项复核，但不改变整体趋势。

## 6. 主要结论与发现

- **幻觉显著下降**：AMBER 上句子级幻觉最高降 **33%**，实例级降 **32%**，共现幻觉 `cog` 最高降 **57%**；AMBER 总体分最高提升 **8%**。
- **判别任务提升**：POPE 上 F1 最高提升 **8%**；AMBER 判别准确率与 F1 同步改善，且在 InternVL2 上不出现其他方法导致的性能退化。
- **信息保留更好**：召回平均仅下降 **1.1%**（其他方法平均下降 3.2%），mPLUG-Owl2 在 AMBER 上甚至提升 **3.1%**；LLaVA-QA90 上细节度提升最高 **45%**、准确率提升最高 **92%**。
- **机制验证**：
  - 多数 MLLM（除 InternVL2 外）基线视觉影响比低于 50%，文本主导明显；GACD 能有效提升视觉影响比并缓解随序列增长的下降。
  - 共现幻觉中"共享同一最具影响力视觉 token"的现象普遍（仅含单一对象时，另一对象被幻觉比例 23.5%，其中 31.9% 共享同一最具影响力 token），支持对象感知分组的动机。
  - 性能提升幅度与基线视觉影响比相关：基线视觉贡献越低（如 LLaVA-v1.5、mPLUG-Owl2），改进越明显；InternVL2 原本视觉影响比 >50%，提升有限——反向验证方法动机。
- **效率**：直接梯度与 Integrated Gradients 精度相当，但速度显著更快（385 ms vs 20335 ms）；L1 范数表现最佳。

## 7. 优点

- **无需辅助资源**：不依赖分割/检测模型、额外 MLLM、训练数据统计或微调，可直接挂接现有 MLLM，工程可迁移性强。
- **原理清晰、可解释**：用一阶泰勒梯度给出样本级、token 级偏置的数学量化，而非启发式先验，并提供可视化证据（视觉影响比、Text-Visual GAP）。
- **双偏置统一框架**：对象感知分组处理共现偏置，跨模态重平衡处理文本-视觉偏置，且通过 `αm` 解析式与上界约束避免"过度校正"。
- **粒度与自适应性**：token 级、样本依赖、名词/非名词区别对待；`αm` 自动求解而非固定阈值调参。
- **信息-准确性平衡**：在降幻觉同时较好保持召回与细节度，缓解了对比解码常见的"以遗漏换准确"的权衡。
- **样本依赖早停**：以视觉影响比为准则，为长序列视觉遗忘提供轻量解决方案。

## 8. 不足与局限

- **白盒依赖**：需访问模型梯度，无法用于 API-only 闭源模型；对超大规模模型计算梯度仍有开销。
- **效果依赖基线**：改进幅度取决于基线视觉影响比与任务对视觉信息的依赖程度；对原本视觉落地良好的模型（如 InternVL2）增益有限；关系类问题提升相对较小。
- **超参经验性**：早停阈值 `ε` 与 `αm` 上限需按模型/任务手工设定，存在跨模型调参成本，一定程度上削弱了"完全免调参"的宣称。
- **推理开销翻倍**：需要额外前向/梯度计算，运行时间与计算量约增加 100%，接近 VCD，实际部署时延需权衡。
- **实验覆盖局限**：主要在图像级任务上验证，未涉及视频或多图等更复杂场景；对象分组仅覆盖名词预测，对非对象类幻觉（属性、关系、计数）的针对性有限；早停机制在缩短输出的同时存在轻微召回损失。
- **方法定位**：作为后处理技术不改变模型参数，无法从根本上消除训练数据带来的偏置，作者也指出未来需探索用 GACD 洞见指导训练策略。

（完）

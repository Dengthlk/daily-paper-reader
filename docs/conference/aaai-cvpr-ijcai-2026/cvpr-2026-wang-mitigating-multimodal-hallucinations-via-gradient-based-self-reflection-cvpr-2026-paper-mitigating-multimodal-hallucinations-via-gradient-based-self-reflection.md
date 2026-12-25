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
score: 7.0
evidence: 基于梯度的令牌贡献估计用于缓解幻觉
tldr: 该文针对多模态大模型因过度依赖文本先验和共现偏差而产生幻觉的问题，提出基于梯度的影响感知约束解码方法 GACD。方法利用一阶泰勒梯度估计视觉特征与文本令牌对生成内容的贡献，在推理阶段同时抑制文本视觉偏差和共现偏差，无需辅助模型或微调。实验表明该方法能有效减少多模态幻觉并提升输出对视觉输入的忠实度，为可解释归因驱动的解码约束提供思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2666, \"height\": 1264}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1798, \"height\": 606}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 1200, \"height\": 714}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 640, \"height\": 443}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 1200, \"height\": 715}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 500, \"height\": 375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1538, \"height\": 934}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-mitigating-multimodal-hallucinations-via-gradient-based-self-reflection-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 978, \"height\": 796}]"
motivation: 多模态大模型幻觉源于过度依赖提示与先验输出的文本视觉偏差，以及频繁共现导致的共现偏差。
method: 提出 GACD，用一阶泰勒梯度估计视觉与文本令牌贡献，并在解码中施加影响感知约束。
result: 无需微调或辅助模型即可同时抑制两类偏差，减少幻觉并增强视觉忠实度。
conclusion: 表明梯度归因可转化为推理期约束信号，为幻觉缓解提供轻量可解释方案。
---

## Abstract
Multimodal large language models (MLLMs) achieve strong performance across diverse tasks but remain prone to hallucinations, where outputs are not grounded in visual inputs. This issue can be attributed to two main biases: text-visual bias, the overreliance on prompts and prior outputs, and co-occurrence bias, spurious correlations between frequently paired objects. We propose Gradient-based Influence-Aware Constrained Decoding (GACD), an inference-based method, that addresses both biases without auxiliary models, and is readily applicable to existing models without finetuning. The core of our approach is bias estimation, which uses first-order Taylor gradients to understand the contribution of individual tokens--visual features and text tokens--to the current output. Based on this analysis, GACD mitigates hallucinations through two components: (1) suppressing spurious visual features correlated with the output objects, and (2) rebalancing cross-modal contributions by strengthening visual features relative to text. Experiments across multiple benchmarks demonstrate that GACD effectively reduces hallucinations and improves the visual grounding of MLLMs outputs.

---

## 论文详细总结（自动生成）

# 论文总结：Mitigating Multimodal Hallucinations via Gradient-based Self-Reflection

## 1. 核心问题与整体含义（研究动机与背景）

- **核心问题**：多模态大语言模型（MLLM）虽在多类任务上表现强劲，但存在“幻觉”——生成内容与视觉输入不 grounded（不忠实）。
- **问题归因**：作者将幻觉归结为两种偏差：
  - **文本-视觉偏差（text-visual bias）**：过度依赖输入提示和已生成的历史文本，忽视视觉模态；在长序列生成中尤为严重（视觉“遗忘”）。
  - **共现偏差（co-occurrence bias）**：训练数据中对象间的虚假统计关联导致模型基于常见共现对象“脑补”不存在的对象。
- **现有方法的不足**：
  - 训练类方法代价高，需数据、统计分析或额外反馈（人工/辅助模型）。
  - 推理期方法虽轻量，但常依赖辅助模型（分割、检测、额外 MLLM），引入额外误差源与任务相关监督。
  - 多数方法采用启发式静态先验，缺乏样本级、token 级的细粒度调整能力，难以应对共现偏差。
  - 常存在“准确性 vs 信息量”的隐性权衡（靠减少细节降低幻觉）。
- **整体含义**：提出一种推理期、无辅助模型、无需微调的通用方法，能同时定量估计并抑制两类偏差，且对现有 MLLM 即插即用。

## 2. 方法论：GACD（Gradient-based Influence-Aware Constrained Decoding）

### 核心思想
- 用**一阶泰勒展开的梯度**估计每个输入 token（视觉特征与文本 token）对当前输出 logits 的贡献，据此进行样本级、token 级的偏差量化与解码干预。
- 两个互补模块：**(i) 对象感知的视觉 token 分组**（应对共现偏差）；**(ii) 锚点特定的影响加权解码**（应对文本-视觉偏差）。

### 关键技术细节
- **Token 影响估计**：
  - 对 logits 做一阶泰勒展开：z*_m ≈ Σ_s g^v_ms·t^v_s + Σ_n g^p_mn·t^p_n + Σ_i g^y_mi·y_i + Const。
  - 用梯度的 **L1 范数**（Manhattan）度量各 token 重要性：I = ‖g‖₁；分别得到视觉 I^v、提示 I^p、历史输出 I^y 的 token 级与组级影响。
- **对象感知视觉 token 分组**：
  - 用 spaCy 检测 y_<m 中的名词（对象提及），对每个名词选**影响最大的单个视觉 token** 形成 mask M_i,s。
  - 累积对象 mask M_m，把视觉 token 划分为对象相关（t_o）与对象无关（t_u）：t_o = t_v ⊙ M_m，t_u = t_v ⊙ (1−M_m)。
  - 分组**仅在预测名词时启用**；非名词步骤令 M=0，t_o 为空，此时 t_u = t_v（强调全部视觉 token）。
- **锚点特定影响加权解码**：
  - 构造负引导 logits：z^o_m = π_θ(t_o, t_p, y_<m)。
  - 调整 logits：**ẑ_m = (1+α_m)·z*_m − α_m·z^o_m**，α_m ≥ 0。
  - 原理：沿 z*−z^o 方向增大 KL 散度，强调与已提及对象无关的视觉 token t_u 的贡献。
  - **α_m 由影响匹配决定**：使 t_u 的影响对齐主导文本影响 I^t_m := max(I^p_m, I^y_m)，即 α_m = (I^t_m − I^v_m)/(I^v_m − Ĩ^o_m + Ĩ^t_m − I^t_m)。
  - 施加**非负上界约束**：0 ≤ α_m ≤ min{ I^o_m/(Ĩ^o_m−I^o_m), I^p_m/(Ĩ^p_m−I^p_m) }，避免过度修正。
- **样本依赖的早停（ES）**：
  - 定义视觉影响比率 r^v_m = I^v_m/(I^v_m+I^p_m+I^y_m)；若 EOS 后下一个 token 的 r^v_m < ε 且 y_{m−1}=EOS，则触发早停，防止低视觉 grounded 的续写。

## 3. 实验设计

### 数据集与场景
- **生成任务**：AMBER、MSCOCO（captioning，CHAIR 指标）、LLaVA-QA90（开放式 VQA，GPT-4V 打分）。
- **判别任务**：AMBER（判别式 VQA）、POPE（MSCOCO adversarial 设定）。
- 覆盖 captioning 与 VQA 两类场景，兼具生成式与判别式评估。

### Benchmark 指标
- CHAIR：CS（句子级幻觉率↓）、CI（实例级幻觉率↓）、R（召回↑）、Len（长度↑）。
- AMBER：cha↓、cov↑、hal↓、cog↓（共现幻觉）、acc↑、PRF1↑、综合 score↑。
- LLaVA-QA90：GPT-4V 打分 Acc↑ 与 Det（细节度）↑。
- POPE：Accuracy 与 F1。

### 对比方法
- 对齐类：RLAIF-V。
- 对比解码类：VCD、M3ID、AVISC。
- 判别类：Woodpecker。
- **基线模型**：LLaVA-v1.5、InstructBLIP、mPLUG-Owl2、LLaVA-v1.6、Qwen2-VL、InternVL2。

### 消融与分析
- 组件消融（VA / CR / ES）。
- 梯度计算方法：Integrated Gradients（IG/SIG）vs 直接梯度。
- 范数选择：L1 / L2 / L∞。
- 问题类别分析（existence、attribute、state 等）。
- 模型间差异与视觉影响比率分析（图 3）。
- 运行时/计算开销对比（表 8）。
- 共现偏差的定量统计（100 张 chair-only 与 100 张 table-only 图像）。

## 4. 资源与算力

- **硬件**：NVIDIA A40 GPU，**batch size = 1**。
- **训练**：本文为纯推理期方法，**无模型训练/微调**，因此无训练时长与训练算力开销。
- **推理开销**：POPE 上平均运行时从 191 ms 增至 385 ms（约 **+101.44%**），TFLOPs 从 9.68 增至 19.49，与 VCD 等需额外引导计算的方法相当。
- **未明确说明**：GPU 数量未明确交代（从 batch size=1 与表述看应为单卡实验）；未提及具体推理总时长。
- **效率对比**：直接梯度法 385 ms，而 IG 方法 20335 ms，效率提升显著。

## 5. 实验数量与充分性

- **规模**：4 个数据集（AMBER、MSCOCO、LLaVA-QA90、POPE），6 个基线模型，5 类以上对比方法；主结果表 4 个（表 1–4）。
- **消融**：组件分析（表 5）、梯度计算方法（表 6）、范数选择（表 7）、问题类别分析、模型差异分析、运行时对比（表 8）、共现统计（图 5c）。
- **充分性评价**：
  - 覆盖生成与判别、多种模型架构与规模（从 LLaVA-v1.5 到 Qwen2-VL/InternVL2），较为全面。
  - 消融较系统，验证了每个组件的独立贡献，且说明 VA/CR 无信息量权衡。
  - 对偏差来源有定量分析（视觉影响比率、Text-Visual GAP、共现共享最高影响 token 现象）。
- **公平性**：
  - 对比方法在相同基线与设置下复现（如 VCD、M3ID、AVISC 使用相同默认参数）。
  - 但部分超参数（α 上限、ε 阈值）**按模型手动设定**，可能引入调参偏向；基线方法的超参来源未完全详述，存在一定公平性隐忧。

## 6. 主要结论与发现

- GACD 在多数基线与数据集上优于对比方法，**AMBER 综合分数最高提升约 8%**，**POPE F1 最高提升约 8%**，**LLaVA-QA90 细节度最高提升 45%、准确率提升 92%**。
- 幻觉显著降低：句子级最多降 **33%**，实例级最多降 **32%**，共现幻觉（cog）最多降 **57%**。
- **信息保留良好**：召回平均仅降 1.1%（其他方法平均降 3.2%），个别情况（mPLUG-Owl2 on AMBER）反而上升 3.1%。
- **偏差分析发现**：多数 MLLM（除 InternVL2 外）视觉影响比率低于 50%，文本占主导；GACD 能有效提升视觉影响比率并缓解长序列中的下降趋势。
- **共现偏差机制发现**：100 张单对象图像中，共现对象幻觉率 23.5%，其中 31.9% 共享同一最高影响视觉 token，说明“共享最高影响 token”是共现幻觉的常见特征。
- **模型差异规律**：基线视觉影响比率越低，GACD 提升越明显（LLaVA-v1.5、mPLUG-Owl2 提升大；InternVL2 原视觉比率已超 50%，提升小）。

## 7. 优点

- **方法亮点**：
  - 推理期、**无需辅助模型、无需微调、无需外部数据/统计**，即插即用，轻量通用。
  - 有理论基础：一阶泰勒展开 + 梯度 L1 范数，将偏差量化为**样本级、token 级**可解释指标。
  - **对象感知分组**可解耦共现对象，针对性缓解共现偏差；非名词步骤自动退化为全局视觉增强，统一处理两类偏差。
  - α_m 通过**影响匹配自动求解**并施加非负上界，减少人工阈值调参依赖（优于依赖置信度阈值的现有方法）。
  - 样本依赖早停机制，缓解长序列视觉遗忘。
- **实验亮点**：
  - 多模型、多数据集、生成+判别全覆盖。
  - 系统消融 + 梯度方法/范数/运行时多维度分析。
  - 对偏差机制有可视化与统计分析（影响 token 热图、共享最高影响 token 现象）。
  - 兼顾幻觉降低与信息量保持，缓解了传统方法的 trade-off。

## 8. 不足与局限

- **白盒依赖**：需访问梯度，无法用于黑盒 API 模型（作者明确承认）。
- **效果依赖基线**：提升幅度取决于基线视觉影响比率与视觉信息重要性；对原本视觉影响已高（如 InternVL2）或关系推理类问题提升有限。
- **超参数需手动设定**：早停阈值 ε（LLaVA 7%、InstructBLIP 25%、mPLUG-Owl2 2.5%、InternVL2 10%）与 α 上限（判别 5、生成 3）需按模型/任务经验设定，泛化到新模型需调参。
- **依赖外部 NLP 工具**：名词识别依赖 spaCy，可能影响对象分组的鲁棒性。
- **计算开销翻倍**：约 +100% 运行时/TFLOPs，对实时应用有压力。
- **机制近似**：一阶泰勒展开为局部线性近似，梯度范数作为影响度量是启发式的，理论最优性未严格证明。
- **实验覆盖局限**：主要评测对象存在性/属性类幻觉，对复杂推理、长视频、多轮对话等场景覆盖不足；GPT-4V 作为 VQA 评分器本身可能引入评估偏差；α 上限等超参数的选择依据未做充分敏感性分析（部分放在补充材料）。

（完）

---
title: "Deeper Thought, Weaker Aim: Understanding and Mitigating Perceptual Impairment during Reasoning in Multimodal Large Language Models"
title_zh: 思之愈深，视之愈浅：理解并缓解多模态大模型推理中的感知损伤
authors: "Peng, Ruiying, Wu, Xueyu, Lei, Jing, Hou, Lu, Ma, Yuanzheng, Li, Xiao-Hui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Peng_Deeper_Thought_Weaker_Aim_Understanding_and_Mitigating_Perceptual_Impairment_during_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 推理过程中注意力分散导致细粒度视觉感知失败
tldr: 多模态大模型在扩展推理模式下常出现视觉感知退化，回答视觉问题时看不清图像。作者通过分析注意力图发现，多步推理会使视觉注意力分散并偏离与问题相关的关键区域，且对图像token的整体注意力与空间分散度强相关。基于这一机制，论文提出了缓解推理期感知损伤的方法。该工作为理解MLLM的细粒度感知失败提供了可解释的视角与改进方向。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1012, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 2681, \"height\": 1843}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 3803, \"height\": 1297}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 3739, \"height\": 1656}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 5047, \"height\": 2623}]"
motivation: 多模态大模型在长链推理时视觉注意力分散，导致对回答关键区域的感知能力显著下降。
method: 通过分析注意力图定位注意力分散现象，并据此提出缓解推理阶段感知退化的干预方法。
result: 实验发现推理提示显著降低对答题关键区域的注意力，且图像token注意力总量与空间分散度强相关。
conclusion: 揭示了推理模式下的感知损伤机制，为提升MLLM细粒度视觉感知提供可解释的干预方向。
---

## Abstract
Multimodal large language models (MLLMs) often suffer from perceptual impairments under extended reasoning modes, particularly in visual question answering (VQA) tasks. We identify attention dispersion as the underlying cause: during multi-step reasoning, model's visual attention becomes scattered and drifts away from question-relevant regions, effectively "losing focus" on the visual input. To better understand this phenomenon, we analyze the attention maps of MLLMs and observe that reasoning prompts significantly reduce attention to regions critical for answering the question. We further find a strong correlation between model's overall attention on image tokens and the spatial dispersiveness of model's attention within the image. Leveraging this insight, we propose a training-free Visual Region-Guided Attention (VRGA) framework that selects visual heads based on an entropy-focus criterion and reweights their attention, effectively guiding the model to focus on question-relevant regions during reasoning. Extensive experiments on vision-language benchmarks demonstrate that our method effectively alleviates perceptual degradation, leading to improvements in visual grounding and reasoning accuracy, while offering interpretable insights into how MLLMs process visual information.

---

## 论文详细总结（自动生成）

# 论文总结：Deeper Thought, Weaker Aim — 多模态大模型推理中的感知损伤

## 1. 核心问题与研究动机

- **背景悖论**：在文本领域，长链思维（CoT）显著提升推理能力；但在多模态 VQA 任务中，扩展 CoT 推理反而常导致准确率下降，尤其在需要细粒度视觉定位的任务上（如 TextVQA）。
- **既有解释的不足**：以往工作把退化归因于"推理过程中感知能力衰减"，并试图通过工具式区域提取或逐步注入图像 token 来修复。但作者在 TextVQA 失败案例中发现，**多数错误回答的感知描述其实是正确的**，问题不在"看到了什么"，而在"注意力放在哪"。
- **本文核心诊断**：CoT 提示导致视觉注意力**空间分散**（attention dispersion），模型偏离"问题相关区域"（question-relevant regions），即"思之愈深，视之愈浅"。推理长度难以动态控制，因此作者转而从注意力分配机制入手，提出可解释的干预方案。

## 2. 方法论

### 2.1 分析性度量

- **RRAR（Relevant Region Attention Ratio）**：用 ground-truth 边界框定义相关视觉 token 集合 $B$，计算某头 (l,h) 在 $B$ 上的平均注意力与全图平均注意力之比。$\Gamma>1$ 表示聚焦相关区域，$\Gamma<1$ 表示分散。层级取所有头平均。
- **头级别双指标**（无需标注、可推理时计算）：
  - **图像注意力比 $R_{img}$**：该头分配给视觉 token 的注意力占比（衡量"看图像的量"）。
  - **图像注意力熵 $H_{img}$**：视觉 token 内归一化注意力的熵（衡量"看图像的空间集中度"，越低越集中）。
- **关键发现**：$R_{img}$ 与 $H_{img}$ 呈强线性相关 $R_{img}=k\cdot H_{img}+b$（跨 5 个模型 Pearson $r>0.9$、截距近零），而高 RRAR 的头稳定落在"高 $R_{img}$ + 低 $H_{img}$"区域。

### 2.2 VRGA（Visual Region-Guided Attention）框架

训练无关（training-free）、推理时动态执行，分两阶段：

**阶段一：定位问题相关视觉区域**
1. **自适应视觉头选择（EFC 准则）**：定义 Entropy–Focus Ratio $EFR=H_{img}/R_{img}$。先按 $R_{img}$ 筛前 50%，再取 EFR 最低的 k 个/层作为"视觉聚焦头" $H_v$；同时在早期层中挑选低 $R_{img}$、高分散的头作为"背景视觉头" $H_b$，用于捕获注意力 sink 噪声。
2. **精炼注意力图**：$A_{refined}=Norm(\frac{1}{|H_v|}\sum_{h\in H_v}A_h-\lambda\cdot\frac{1}{|H_b|}\sum_{h\in H_b}A_h)$，通过减除背景头平均注意力抑制 sink 偏差（$\lambda$ 控制强度）。
3. **区域选取**：$A_{refined}$ 超过阈值 $\tau$ 的视觉 token 构成问题相关区域 $T_q$。

**阶段二：注意力重加权**
- 对视觉聚焦头 $H_v$ 在 $T_q$ 内 token 的注意力乘以 $(1+\gamma)$，其余保持不变，随后重新归一化，仅在生成阶段施加。
- 通过头掩码实验（将选定头对视觉 token 的注意力置零）验证这些头确实承担视觉推理功能。

## 3. 实验设计

| 项目 | 内容 |
|---|---|
| 分析数据集 | TextVQA（1,450 样本用于提示策略对比；1,500 样本用于头级别分析，使用 GT 边界框） |
| 评估基准 | MMStar、HallusionBench、HaloQuest（强调真实视觉推理与幻觉） |
| 基座模型 | Qwen3-VL-30B、Qwen2.5-VL-3B、Qwen2.5-VL-7B、Qwen2-VL-7B |
| 对比方法 | CCoT、ICoT（结构化/交错式 CoT）；掩码对比 Random Masking、Low-Visual Masking |
| 评价指标 | 二元正确性 $A$、无关度 $I\in[0,1]$、综合分 $S=A\times(1-\alpha I)$ |
| 分析模型 | 7 个模型做提示策略对比；5 个模型（含 LLaVA-1.5-7B、Ovis2.5-2B、Gemma-3-4B）做回归统计 |

## 4. 资源与算力

- 论文**未明确说明** GPU 型号、数量、训练时长或推理硬件。
- 因方法为 training-free，理论上无需训练算力；但推理阶段需访问并操作注意力张量，其额外开销（显存、延迟）也未在文中报告。

## 5. 实验数量与充分性

**已做实验：**
- 提示策略分析：7 模型 × 3 种提示 × 1,450 样本（Fig.2/Fig.3）
- 头级别回归分析：5 模型 × 1,500 样本（Table 1）
- 头掩码必要性实验：3 模型 × 4 种掩码策略（Table 2）
- 头选择方法消融：仅 $R_{img}$ vs. $R_{img}$+EFR vs. 层级（Fig.4 右）
- 主实验：4 模型 × 3 基准，对比基线与 CCoT/ICoT（Table 3）

**充分性评价：**
- 覆盖"机制诊断—选择策略验证—下游效果"三层证据链，逻辑较完整，主结果跨模型规模一致。
- **不足**：缺少对 $\gamma$、$\lambda$、$\tau$ 等关键超参数的敏感性分析；未报告推理开销；基线模型集中在 Qwen 系列；Table 3 中部分单元格缺失（"/"）；$\alpha$ 取值未明确；未与 DeepEyes 等需训练的方法在同一设置下直接比较。

## 6. 主要结论与发现

1. **正确回答的 RRAR 显著高于错误回答**，跨模型、跨层一致，说明"聚焦相关区域"是准确推理的关键。
2. **CoT 提示系统性降低 RRAR**：$\Gamma_{reason}<\Gamma_{direct}<\Gamma_{region-guided}$，且准确率同向变化，验证注意力分散是退化机制。
3. **头级别发现**：有效处理视觉信息的头同时具备高 $R_{img}$ 与低 $H_{img}$，二者呈跨架构稳健线性关系；仅看整体图像注意力不足以判断视觉处理质量。
4. **VRGA 效果**：三个基准上综合分稳定提升（约 1–6 分），主要体现在**无关推理显著下降**（如 Qwen2.5-VL-3B 在 HaloQuest 上 $I: 0.601\to0.405$），绝对准确率增益相对温和。
5. **头选择有效性**：掩码 VRGA 选出的头导致准确率大幅崩塌（如 87.64→24.31），远高于随机或低视觉头掩码的影响。

## 7. 优点

- **机制性解释清晰**：将"推理导致感知退化"从笼统的"感知能力下降"细化为可量化的"空间注意力分散"，并提供跨模型一致性证据（$r>0.9$）。
- **从诊断走向干预**：分析不止于可视化，而是直接转化为训练无关的推理时修正，工程可落地。
- **头级别粒度**：超越以往层级分析，提出 $R_{img}$–$H_{img}$ 的无需标注、可推理时计算的头选择准则。
- **注意力 sink 处理**：引入背景头减除机制缓解噪声，设计上有针对性。
- **验证严谨性**：用掩码实验反证所选头的必要性，形成闭环证据。
- **可解释性与通用性**：方法不依赖特定架构，且能给出"模型在看哪里"的可解释洞察。

## 8. 不足与局限

- **实验覆盖有限**：仅 3 个评估基准，且基座模型集中于 Qwen 系列；Table 1 虽含 LLaVA/Gemma/Ovis 的分析，但未在其上验证 VRGA 效果。
- **超参数敏感性与调参成本**：$\gamma,\lambda,\tau$ 及 EFR 阈值均需人工设定，缺少消融与敏感性分析，实际部署需逐模型调参。
- **绝对准确率提升有限**：部分设置下准确率持平甚至略降（如 MMStar 上 Qwen2.5-VL-7B 的 $S$ 略降），收益主要来自降低无关内容，可能受评分公式 $\alpha$ 权重影响。
- **计算开销未评估**：推理时需提取并聚合注意力图、做头筛选与两次前向（定位+生成），延迟与显存代价未量化；与 FlashAttention 等不暴露注意力的加速方案可能不兼容。
- **依赖最后一个问题 token 的注意力**：对长问题、多轮对话或非标准输入格式的鲁棒性未验证。
- **对比基线不全**：未与 DeepEyes、ICoT 之外的需训练方法（如 RL 微调方案）在同等条件下比较；结论中提到的 RL 方向也表明当前方法只是后处理式干预。
- **潜在偏差**：TextVQA 分析依赖 GT 边界框定义"相关区域"，而推理时区域选择为无监督启发式，两者语义对齐程度可能因数据集而波动。

（完）

---
title: "VES-RFT: Rewarding Visual Evidence Sensitivity to Mitigate Hallucinations in Large Vision-Language Models"
title_zh: VES-RFT：奖励视觉证据敏感性以缓解大型视觉语言模型幻觉
authors: "Hou, Xuehe, Li, Wenshuo, Li, Yali, Shu, Han, Wang, Yuan, Chen, Xinghao, Wang, Shengjin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Hou_VES-RFT_Rewarding_Visual_Evidence_Sensitivity_to_Mitigate_Hallucinations_in_Large_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 以视觉证据敏感性奖励缓解语言先验幻觉
tldr: 视觉语言模型即使看到图像也常过度依赖语言先验，产生目标幻觉。本文从视觉证据如何影响模型不确定性出发，定义图像带来的熵变化为视觉证据敏感性信号，并提出VES-RFT强化微调方法，奖励模型依赖正确视觉证据。该方法无需额外标注，结合可验证奖励约束事实一致性，实验表明能有效降低幻觉并提升视觉证据利用。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 728, \"height\": 446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1083, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 500, \"height\": 309}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 475, \"height\": 272}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 960, \"height\": 274}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 700, \"height\": 400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 640, \"height\": 426}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 960, \"height\": 640}]"
motivation: 视觉语言模型常过度依赖语言先验，即使提供图像也会产生目标幻觉，现有方法对视觉证据利用不足。
method: 定义视觉证据敏感性为有无图像时的熵变化，并用其构造强化微调奖励，结合可验证事实奖励训练模型依赖正确视觉证据。
result: 实验表明该方法无需额外标注即可降低目标幻觉，并提升模型对视觉证据的敏感性。
conclusion: 表明以视觉证据敏感性作为奖励信号可有效缓解语言先验驱动的幻觉。
---

## Abstract
Vision-Language Models (VLMs) often over-rely on linguistic priors even when images are provided, leading to object hallucinations. We revisit object-wise hallucination from the perspective of how visual evidence shapes the model's uncertainty. For each input, we measure decision uncertainty with and without the image, and define a Visual Evidence Sensitivity (VES) signal as the image-attributable change in entropy. Building on this signal, we introduce Visual Evidence Sensitivity Reinforcement Fine-Tuning (VES-RFT), a training-time reinforcement fine-tuning method that explicitly rewards reliance on correct visual evidence. We pair this continuous, annotation-free signal with a verifiable reward that enforces factual object correctness by automatically checking generated object mentions against the image, yielding a computable objective without human annotations. We optimize the dual objective using critic-free GRPO with KL regularization, requiring only parallel image and no-image passes during training while preserving single-pass inference. Across multiple VLM families and benchmarks, VES-RFT consistently suppresses object hallucinations and improves robustness under ambiguity. Specifically, on LLaVA-7B, VES-RFT reduces 12.8 and 1.8 on CHAIR_S/CHAIR_I of MS-COCO, and increases POPE accuracy by 4.92%. Extensive experiments indicate that turning uncertainty into a learnable reward, paired with verifiable correctness signals, provides a scalable mechanism for training-time hallucination mitigation and stronger visual grounding.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **核心问题**：大型视觉语言模型（VLM）在提供图像时仍过度依赖语言先验，导致目标幻觉——模型会自信地提及图像中并不存在的物体、属性或交互。
- **背景观察**：
  - 视觉概念在语言语料中分布高度偏斜，形成强文本先验与共现偏好。
  - 提示词和对话上下文会进一步放大语言先验，使后续 token 越来越受文本统计支配。
  - 模型即使在没有图像时也可能高度自信；其不确定性并不总能反映决策是否真正由视觉证据支撑。
- **研究切入点**：从“视觉证据如何改变模型不确定性”重新审视目标级幻觉，提出反事实视角：给定同一查询，比较有图像与无图像条件下的决策熵。
- **整体含义**：论文希望把“视觉依赖”从诊断信号转化为可训练奖励，在训练阶段重塑模型的决策习惯，而不是仅在推理时做对比解码等后处理。

## 2. 方法论

### 2.1 核心思想

- 定义 **Visual Evidence Sensitivity, VES**：图像带来的任务相关决策熵下降量。
- 理想情况下，若图像提供有效证据，加入图像应降低模型对任务决策的不确定性；若图像与语言先验冲突或信息不足，则不确定性可能不变或上升。
- 将 VES 作为连续、无需人工标注的奖励，与可验证事实正确性奖励结合，使用无 critic 的 GRPO 进行强化微调。
- 训练时需要并行执行“有图像”和“无图像”前向；推理时仍保持单次、单图前向。

### 2.2 关键技术细节

- **反事实熵差定义**：
  - 设查询为 \(x\)，图像为 \(v\)，任务决策变量为 \(z\)。
  - 定义  
    \[
    \Delta H(x,v)=H\big(p_\theta(z\mid x,v=\varnothing)\big)-H\big(p_\theta(z\mid x,v)\big)
    \]
  - 其中 \(H(p)=-\sum_i p_i\log p_i\) 为香农熵。
  - \(\Delta H>0\) 表示图像使预测分布更尖锐，确定性增益可归因于视觉证据。
- **任务变量实例化**：
  - POPE：\(Z\in\{\text{yes},\text{no}\}\)，由首个答案 token 的概率聚合为二分类分布。
  - CHAIR / AMBER：固定物体词表 \(O\)，令 \(Z=(Z_o)_{o\in O}\)，用 token 概率得到物体出现概率 \(q_o(x,v)\)，熵近似为各 Bernoulli 熵之和。
- **信息论解释**：
  - \(\Delta H\) 被视为条件互信息 \(I(Z;V\mid X=x)\) 的计算廉价、对称代理。
  - 完整 KL 项计算成本高，因此用熵差作为替代。
- **VES 奖励**：
  - 使用单调整形函数 \(\phi\)，默认取整流形式：
    \[
    r_{\text{ves}}(v,x,y)=\max\{0,\Delta H(x,v)\}
    \]
  - 仅对图像诱导的熵下降给予正奖励，负值被截断。
- **可验证奖励**：
  - 定义任务相关验证器 \(V(x,v,y)\)，输出 \(r_{\text{verif}}\in[0,1]\)。
  - 对闭式 QA 可用精确/软匹配；对多选题可用正确选项指示；对开放描述可用物体级一致性、蕴含评分等。
  - 验证器冻结并跨训练/评估共享，以减少奖励黑客；可通过 margin 阈值丢弃低置信监督。
- **联合奖励**：
  \[
  r(v,x,y)=r_{\text{verif}}(v,x,y)+\lambda r_{\text{ves}}(v,x,y)
  \]
  - \(r_{\text{verif}}\) 防止模型“自信地答错”；\(r_{\text{ves}}\) 防止模型忽略图像、只拟合语言先验。
- **优化算法**：
  - 采用 critic-free GRPO，并加 KL 正则。
  - 训练中并行执行有图/无图分支，复用文本编码和 KV cache 以降低开销。
  - 推理阶段不使用 GRPO 机制，保持单次图像条件解码。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- **POPE**：评估 VQA 目标级幻觉，包含 Random、Popular、Adversarial 三个子集；报告 Accuracy、F1、Yes Ratio。
- **MS-COCO + CHAIR**：评估长图像描述中的目标幻觉；报告 CHAIR S（句子级）与 CHAIR I（实例级）。
- **AMBER 生成轨迹**：报告对象覆盖率 Cover、幻觉率 HalRate、认知对齐 Cog。
- **模型 backbone**：
  - LLaVA-1.5 / LLaVA-7B
  - Qwen2.5-VL-7B

### 3.2 对比方法

- **解码时方法**：VCD、ICD、M3ID、RAR、OPERA、MFCD 等。
- **混合方法**：HIO、Octopus。
- **训练方法**：SFT、LLaVA-RLHF、LURE。
- **DPO 类方法**：DPO、OPA-DPO、HA-DPO、V-DPO。
- **消融**：
  - 完整 VES-RFT
  - w/o VES
  - w/o verified reward
  - 原始 baseline

### 3.3 主要实验结果

- **POPE，LLaVA-1.5**：
  - baseline 平均 Acc 82.04、F1 80.43。
  - VES-RFT 平均 Acc 86.96、F1 85.61。
  - 训练数据仅 2.8k，少于 SFT 的 220k、LLaVA-RLHF 的 122k、LURE 的 5k。
- **POPE，Qwen2.5-VL**：
  - baseline 平均 Acc 84.84、F1 70.86。
  - VES-RFT 平均 Acc 88.93、F1 87.97。
- **CHAIR / AMBER**：
  - LLaVA-1.5：CHAIR S 从 55.6 降至 42.8，CHAIR I 从 15.8 降至 14.0；AMBER HalRate 从 34.7 降至 18.9。
  - Qwen2.5-VL：CHAIR S 从 37.0 降至 28.7，CHAIR I 从 9.4 降至 7.3。
- **DPO 对比**：
  - VES-RFT 在 2.8k 数据下取得 POPE Acc 86.96、CHAIR S 5.2，较 OPA-DPO 在 POPE 上更稳，表现为更好的 Pareto 平衡。
- **消融**：
  - 去掉 VES 或去掉可验证奖励均导致性能下降；二者组合最佳。
  - 例如 LLaVA-1.5 上完整模型 POPE Acc 86.96，w/o VES 为 86.03，w/o verified 为 84.86。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、GPU 数量、训练总时长或总 GPU 小时数。
- 仅给出训练开销的相对描述：
  - 计算 VES 奖励需要每个样本额外一次无图像前向。
  - 有图/无图分支并行执行，并复用文本编码与 KV cache。
  - 相比标准 SFT，VES-RFT 每迭代时间成本约 **1.72 倍**，示例为 **83.12 s vs. 48.34 s per step**。
  - 训练数据规模为 **2.8k** 对样本，数据效率较高。
- 推理阶段无需额外 forward pass、对比解码或拒绝规则，保持单次前向。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 2 个 VLM backbone：LLaVA-1.5、Qwen2.5-VL。
  - 3 类主要评测：POPE、CHAIR、AMBER。
  - POPE 含 3 个子集，报告 3 类指标。
  - 与解码、混合、训练、DPO 多类方法对比。
  - 2 个 backbone 上的消融实验。
  - 额外提供生成案例对比与机制性分析。
- **充分性评价**：
  - 覆盖了目标幻觉的 VQA 与长描述两类核心场景，且跨模型族验证，整体较充分。
  - 消融验证了 VES 奖励和可验证奖励各自的必要性。
  - 数据效率对比是亮点。
- **客观性与公平性注意点**：
  - 部分 baseline 结果直接引用原论文或重实现，训练数据量、解码协议、backbone 版本可能不完全一致。
  - VES-RFT 使用 2.8k 数据，而部分训练 baseline 使用数万至数十万数据，比较时应关注数据效率而非完全同预算。
  - MFCD 等结果来自不同采样解码设置，论文也将其作为参考点。
  - 实验主要集中在 7B 规模模型和幻觉/描述基准，跨任务、跨规模泛化仍需更多验证。

## 6. 主要结论与发现

- 将“有图/无图不确定性差”转化为可学习奖励，可有效抑制 VLM 的目标幻觉。
- VES-RFT 在 POPE 和 CHAIR/AMBER 上均优于原始 backbone 和多种对比方法，且不显著损害语言能力。
- 双奖励设计有效避免两种退化：
  - 只追求低熵可能导致“自信地答错”；
  - 只追求正确性可能仍依赖语言先验。
- 方法具有较高数据效率，2.8k 监督对即可取得有竞争力的结果。
- 训练时引入视觉证据敏感性奖励后，推理时无需额外组件，保持单次图像条件解码。
- 机制分析表明，样本级 VES 与幻觉率存在较强相关性，支持“不确定性感知、视觉 grounding 训练”的方向。

## 7. 优点

- **问题视角新颖**：用反事实熵差刻画“因为图像而更确定”，把视觉依赖变成可优化信号。
- **无需人工标注**：VES 奖励直接由模型 token 分布计算，可验证奖励也可自动构造。
- **训练时解决、推理时零额外开销**：不像对比解码需要额外前向或测试时干预。
- **双奖励互补**：VES 奖励视觉敏感性，可验证奖励约束事实正确性，降低奖励黑客风险。
- **数据效率高**：仅 2.8k 数据即取得较强结果。
- **跨模型验证**：在 LLaVA-1.5 与 Qwen2.5-VL 上均有效。
- **实验较系统**：涵盖 VQA、描述、AMBER、DPO 对比、消融和案例研究。
- **信息论解释清晰**：将熵差与条件互信息建立联系，增强方法可解释性。

## 8. 不足与局限

- **任务覆盖有限**：论文主要验证幻觉与描述基准，未充分展示在更多 VLM 任务上的泛化。
- **模型规模有限**：仅实验 7B 级模型，未验证更大或更小模型上的表现。
- **验证器依赖**：可验证奖励依赖对象标注、弱标签或冻结检测器/ judge；开放词汇验证器虽被讨论，但实验验证不足。
- **训练成本增加**：训练时需要无图分支和 GRPO 组采样，单步成本约增加 1.72 倍。
- **熵差只是代理**：\(\Delta H\) 是条件互信息的廉价替代，并非完整 KL/互信息目标。
- **对冲突或退化图像的处理**：VES 奖励对负熵差截断为 0，可能无法充分利用“图像与语言先验冲突”时的信息。
- **超参数敏感性未充分展示**：如 \(\lambda\) 固定为 1，缺少系统性敏感性分析。
- **公平比较风险**：部分 baseline 数字来自不同协议或原论文，训练数据规模与解码设置不完全一致。
- **资源信息不透明**：未报告 GPU 型号、数量、训练时长等关键算力信息，复现成本难以精确估计。
- **潜在奖励黑客风险**：虽然使用冻结验证器和阈值过滤，但验证器本身仍可能被策略利用，尤其在开放场景中需进一步检验。

（完）

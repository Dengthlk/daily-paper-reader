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
evidence: 奖励图像带来的不确定性变化，使VLM依赖视觉证据并减少幻觉
tldr: 视觉语言模型即使看到图像也常过度依赖语言先验，导致对象幻觉。论文从视觉证据如何影响模型不确定性的角度重新审视该问题，定义视觉证据敏感性VES为有无图像时决策熵的变化，并将其作为无需标注的连续信号。作者提出VES-RFT强化微调方法，显式奖励模型依赖正确视觉证据，并结合可验证奖励保证事实性。该工作为训练阶段缓解幻觉提供了可量化的视觉依据信号。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 728, \"height\": 446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1083, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 500, \"height\": 309}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 475, \"height\": 272}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 960, \"height\": 274}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 700, \"height\": 400}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 640, \"height\": 426}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hou-ves-rft-rewarding-visual-evidence-sensitivity-to-mitigate-hallucinations-in-large-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 960, \"height\": 640}]"
motivation: VLM常过度依赖语言先验而忽略图像，导致对象幻觉。
method: 定义视觉证据敏感性VES为有无图像时的熵变化，并用强化微调奖励正确视觉证据依赖。
result: 无需人工标注即可提供连续信号，结合可验证奖励提升事实性并减少幻觉。
conclusion: 从不确定性角度量化视觉证据贡献，为训练期幻觉缓解提供新信号。
---

## Abstract
Vision-Language Models (VLMs) often over-rely on linguistic priors even when images are provided, leading to object hallucinations. We revisit object-wise hallucination from the perspective of how visual evidence shapes the model's uncertainty. For each input, we measure decision uncertainty with and without the image, and define a Visual Evidence Sensitivity (VES) signal as the image-attributable change in entropy. Building on this signal, we introduce Visual Evidence Sensitivity Reinforcement Fine-Tuning (VES-RFT), a training-time reinforcement fine-tuning method that explicitly rewards reliance on correct visual evidence. We pair this continuous, annotation-free signal with a verifiable reward that enforces factual object correctness by automatically checking generated object mentions against the image, yielding a computable objective without human annotations. We optimize the dual objective using critic-free GRPO with KL regularization, requiring only parallel image and no-image passes during training while preserving single-pass inference. Across multiple VLM families and benchmarks, VES-RFT consistently suppresses object hallucinations and improves robustness under ambiguity. Specifically, on LLaVA-7B, VES-RFT reduces 12.8 and 1.8 on CHAIR_S/CHAIR_I of MS-COCO, and increases POPE accuracy by 4.92%. Extensive experiments indicate that turning uncertainty into a learnable reward, paired with verifiable correctness signals, provides a scalable mechanism for training-time hallucination mitigation and stronger visual grounding.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：大型视觉语言模型（VLM）在提供图像时仍常过度依赖语言先验和文本共现统计，导致“对象幻觉”——自信地生成图像中不存在的物体、属性或交互。
- **核心观察**：模型在“无图像”条件下也可能高度自信；加入图像后，决策熵通常应下降，但在图像与语言先验冲突或图像质量差时可能不降反升。这说明模型的置信度与视觉证据支持并不匹配。
- **整体含义**：论文从“视觉证据如何改变模型不确定性”的角度重新审视对象幻觉，提出把“有图/无图”的熵差作为可训练信号，在训练阶段重塑模型的视觉依赖习惯，而不是仅在推理阶段做对比解码等后处理。
- **目标**：在不增加推理开销、不依赖人工偏好标注的前提下，让模型的高置信度更多归因于正确视觉证据，从而减少幻觉并提升视觉 grounding。

## 2. 方法论：核心思想、关键技术与流程

- **核心思想**：构造反事实的“有图 vs. 无图”对照，测量图像带来的决策不确定性下降；将这种“视觉证据敏感性”转化为强化微调奖励，并与可验证正确性奖励联合优化。
- **VES 定义**：
  - 对查询 \(x\)、图像 \(v\) 和任务特定决策变量 \(z\)，定义熵差  
    \[
    \Delta H(x,v)=H(p_\theta(z\mid x,v=\varnothing))-H(p_\theta(z\mid x,v))
    \]
  - \(\Delta H>0\) 表示图像使预测分布更尖锐，即模型因视觉证据而更确定；称为 **Visual Evidence Sensitivity, VES**。
  - 信息论上，VES 被解释为条件互信息 \(I(Z;V\mid X=x)\) 的可计算、对称、低成本代理；完整 KL 项因标签空间大而计算昂贵。
- **任务变量实例化**：
  - POPE：\(Z\in\{\text{yes},\text{no}\}\)，用首答案 token 分布聚合为二元分布。
  - CHAIR/AMBER：对固定对象词表 \(O\)，将 \(Z_o\in\{0,1\}\) 近似为因子化伯努利模型，熵为各对象伯努利熵之和。
- **VES 奖励**：
  - 使用单调塑形函数 \(\phi\)，默认取整流形式：
    \[
    r_{\text{ves}}(v,x,y)=\max\{0,\Delta H(x,v)\}
    \]
  - 仅对图像引起的熵下降给予正奖励，负值截断为 0，避免尺度不稳定。
- **可验证奖励**：
  - 定义冻结的、任务特定 verifier \(V(x,v,y)\in[0,1]\)，自动检查生成对象提及与参考证据/标注的一致性。
  - 对闭式 QA、多选、开放描述分别采用精确/软匹配、选项指示、对象级一致性或 entailment 分数；并可用开放词汇检测器或冻结 VLM judge 扩展。
  - 对低置信监督信号设置 margin 阈值，以缓解 verifier 噪声。
- **联合目标**：
  \[
  r(v,x,y)=r_{\text{verif}}(v,x,y)+\lambda r_{\text{ves}}(v,x,y)
  \]
  - \(r_{\text{verif}}\) 防止“自信地答错”；\(r_{\text{ves}}\) 防止“答对但忽略图像、依赖语言先验”。
- **优化算法**：
  - 采用无 critic 的 **GRPO**（Group Relative Policy Optimization）并加 KL 正则。
  - 训练时对每个样本执行并行“有图”和“无图（mask 图像 token）”前向，计算熵差与奖励；推理时仍为单次、单图前向，不引入额外解码启发式。
- **流程概括**：给定图像-文本对 → 并行有图/无图前向 → 计算任务决策变量分布及熵差 → 得到 VES 奖励 → 结合 verifier 正确性奖励 → GRPO 组相对策略更新 → 训练后模型保持单 pass 推理。

## 3. 实验设计：数据集、Benchmark 与对比方法

- **评估任务与数据集**：
  - **POPE**：对象级 VQA 幻觉基准，含 Random、Popular、Adversarial 三个子集；报告 Accuracy、F1、Yes Ratio（越低表示越少“是”偏置/幻觉）。
  - **MS-COCO CHAIR**：长图像描述幻觉评估，报告句子级 CHAIR S 和实例级 CHAIR I，越低越好。
  - **AMBER 生成轨道**：报告对象覆盖率 Cover（越高越好）、幻觉率 HalRate（越低越好）、认知对齐 Cog（越低越好）。
- **骨干模型**：
  - LLaVA-1.5-7B 与 Qwen2.5-VL-7B 两个 VLM 家族。
- **对比方法**：
  - 解码类：VCD、ICD、M3ID、RAR；Qwen 上还有 MFCD（采样解码参考）。
  - 混合类：HIO、Octopus。
  - 训练类：SFT、LLaVA-RLHF、LURE。
  - DPO 类：DPO、OPA-DPO、HA-DPO、V-DPO。
  - 以及各骨干的原始 baseline。
- **训练数据规模**：VES-RFT 使用约 **2.8k** 偏好/监督对，显著少于 SFT 的 220k/90k、LLaVA-RLHF 的 122k、LURE 的 5k、V-DPO 的 5k 等。
- **消融设置**：
  - 完整 VES-RFT；
  - 去掉 VES 奖励（w/o VES）；
  - 去掉可验证奖励（w/o verified reward）；
  - 与原始 baseline 对比；在 LLaVA-1.5 和 Qwen2.5-VL 上均进行。
- **其他分析**：
  - 100 个样本的有图/无图熵值统计（Fig. 3）。
  - 生成描述案例对比（Fig. 4），展示长序列中其他方法出现幻觉而 VES-RFT 较少。
  - 训练/推理成本分析。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、数量、训练总时长或显存配置。
- 仅给出相对成本：相比标准 SFT，VES-RFT 因无图分支和 GRPO 组采样，**每迭代时间约增加 1.72 倍**（示例：83.12 s vs. 48.34 s per step）。
- 强调数据效率高（仅 2.8k 对），且推理阶段不需要 GRPO 机制、额外前向或拒绝规则。
- 因此，算力绝对规模无法从正文确认；若需复现，需参考补充材料（正文未给出具体硬件）。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 两个骨干模型 × POPE 三个子集；
  - 两个骨干模型 × CHAIR（MS-COCO）与 AMBER；
  - 与解码、混合、训练、DPO 多类基线对比；
  - 两组骨干上的奖励消融；
  - 熵分布统计、案例研究、效率分析。
  - 大致可视为 **10 余组核心实验/分析**，覆盖主要幻觉评测场景。
- **充分性**：
  - 对“对象幻觉”主题而言，POPE + CHAIR + AMBER 的组合较全面，既有判别式 VQA 也有生成式描述。
  - 消融能说明 VES 奖励与可验证奖励均贡献增益。
  - 数据效率对比和 DPO 类对比增强了实用性论证。
- **客观性与公平性**：
  - 使用官方评测脚本和标准指标；部分方法因无法重跑而引用原论文数字，并注明 backbone/protocol，整体较透明。
  - 但不同方法训练数据规模、解码设置、backbone 和实现细节不完全一致；部分基线为引用结果，存在跨设置比较风险。
  - 未报告多随机种子方差、置信区间或显著性检验，统计稳健性有限。
  - 消融仅覆盖两个 7B 模型和两个任务，外推性仍需更多验证。

## 6. 主要结论与发现

- **POPE 上显著减少幻觉并提升准确率**：
  - LLaVA-1.5：平均 Accuracy 从 82.04 提升到 86.96，F1 从 80.43 提升到 85.61；Adversarial 子集增益明显，说明对语言共现先验有一定抵消作用。
  - Qwen2.5-VL：平均 Accuracy 从 84.84 提升到 88.93，F1 从 70.86 提升到 87.97（按表中数值）。
- **CHAIR/AMBER 上降低对象幻觉**：
  - LLaVA-1.5：CHAIR S 从 55.6 降至 42.8，CHAIR I 从 15.8 降至 14.0；AMBER HalRate 从 34.7 降至 18.9。
  - Qwen2.5-VL：CHAIR S 从 37.0 降至 28.7，CHAIR I 从 9.4 降至 7.3；AMBER HalRate 从 26.4 降至 22.8。
  - 对象覆盖率略有下降（如 LLaVA 51.6→50.6，Qwen 52.3→50.3），但论文认为在忠实性与描述丰富度之间取得较好折中。
- **数据效率高**：2.8k 训练对即可取得与大规模 SFT/RLHF 或 DPO 方法可比或更好的幻觉指标。
- **双奖励互补**：去掉 VES 或去掉可验证奖励均导致性能下降，完整组合最佳。
- **推理无额外开销**：训练期利用并行有图/无图前向，测试期保持单次图像条件生成。
- **机制性发现**：样本级 VES 与幻觉率存在较强相关性，较高 VES 对应更少幻觉，支持“优化视觉依赖”可作为可扩展的幻觉缓解路径。

## 7. 优点与亮点

- **把诊断信号变为训练奖励**：将通常只用于分析的“有图/无图熵差”转化为可微调奖励，思路新颖且具有信息论解释。
- **双奖励设计合理**：VES 奖励鼓励“因图而确定”，可验证奖励保证事实正确，二者互补，避免“自信地错”或“正确但忽略图像”。
- **无需人工偏好标注**：VES 连续、无标注；verifier 可自动计算，降低 RLHF 式标注成本。
- **推理友好**：不改变推理架构，不增加测试时前向或解码启发式，兼容现有 VLM。
- **数据效率突出**：2.8k 对即取得有竞争力的结果，训练成本相对可控。
- **模型无关

**：方法以奖励形式嵌入通用 RL 微调流程，不依赖特定解码器或架构改动，在 LLaVA-1.5 与 Qwen2.5-VL 两个模型家族上均有效，具备较好的可移植性。
- **诊断与训练闭环**：论文不仅提出奖励，还用熵统计和样本级相关性分析解释“为什么有效”，使方法具有可检验的机制叙事，而非纯经验调参。
- **对语言先验的针对性**：VES 直接奖励“图像带来的不确定性下降”，与对象幻觉的根因——文本共现先验压过视觉证据——高度对齐；在 POPE Adversarial 子集上的增益尤其能体现这一点。
- **训练信号密度较高**：相比仅依赖最终答案正确性的稀疏奖励，VES 为每个样本提供连续的视觉敏感性信号，有助于缓解 RL 中的信用分配问题。

## 8. 局限、风险与可改进之处

- **算力与复现信息不足**：正文未报告 GPU 型号、数量、总训练时长、显存占用和超参数细节；仅给出相对 SFT 的每步耗时增加约 1.72 倍。绝对成本与复现门槛不透明。
- **训练成本并非零成本**：虽然推理无额外开销，但训练期需并行有图/无图前向及 GRPO 组采样，实际训练开销高于普通 SFT；对资源受限场景仍需权衡。
- **VES 是互信息的代理而非严格估计**：将熵差解释为条件互信息代理在概念上有吸引力，但因子化伯努利近似、首 token 聚合、对象词表截断等都会引入偏差；熵差也可能受输出格式、答案长度和语言先验影响，不一定完全等同于“视觉证据利用”。
- **奖励塑形可能带来副作用**：整流函数 \(\max(0,\Delta H)\) 只奖励熵下降，可能鼓励模型对图像过度自信，或在图像信息不足时仍压低熵；若与 verifier 的 margin 阈值配合不当，存在“自信但错误”或“保守漏报”的风险。
- **对 verifier 的依赖**：可验证奖励依赖任务特定规则、检测器或冻结 VLM judge。开放描述场景中的对象级一致性或 entailment 分数本身可能有噪声；论文虽设置 margin 阈值，但未系统量化 verifier 噪声对最终性能的影响。
- **任务与变量实例化仍较特定**：POPE 使用 yes/no 首 token 分布，CHAIR/AMBER 使用固定对象词表的因子化伯努利近似；这套实例化对属性、关系、计数、空间位置等更细粒度幻觉的适用性尚未验证。
- **评测范围有限**：主要在对象幻觉基准上评估，模型规模集中在 7B 级别；未覆盖多图、视频、长文档、交互式多轮、跨语言或安全敏感场景。对更大模型、不同架构和不同训练配方的外推性仍需检验。
- **统计稳健性不足**：未报告多随机种子方差、置信区间或显著性检验；部分基线引用原论文数字，训练数据规模、解码设置和实现细节不完全一致，跨设置比较存在一定风险。
- **描述覆盖率略有下降**：CHAIR/AMBER 上对象覆盖率小幅降低，说明减少幻觉可能以牺牲部分描述丰富度为代价；论文将其解释为忠实性与丰富度的折中，但缺少人类偏好或任务效用层面的进一步评估。
- **潜在 benchmark 过拟合与数据污染**：训练仅 2.8k 对，数据效率是优点，但训练样本与评测基准的分布关系、是否经过筛选以及跨数据集泛化能力未充分展开；需要更严格的域外评测。
- **伦理与安全影响**：更强视觉依赖通常有利于忠实性，但若模型在图像质量差或对抗扰动下被 VES 推向过度自信，可能影响高风险应用中的可靠性；论文未讨论对抗鲁棒性和校准性。

## 9. 启示与后续研究方向

- **将 VES 扩展到更细粒度决策变量**：除对象存在性外，可对属性、关系、计数、空间方位和动作等变量定义熵差，形成更全面的“视觉证据敏感性”奖励。
- **与校准和不确定性估计结合**：VES 本质上关注置信度与视觉证据的匹配，可进一步研究其对模型校准误差、选择性预测和拒答机制的影响。
- **改进互信息代理**：探索更严格的互信息估计、候选答案级 KL、对象级条件熵或层次化分布，减少首 token 聚合和因子化近似带来的偏差。
- **降低训练开销**：研究缓存无图分支、共享前向、少样本组采样或离线估计 VES 的方式，减少 GRPO 与双前向带来的训练成本。
- **增强 verifier 鲁棒性**：结合多 verifier 集成、检测器不确定性建模、human-in-the-loop 校验或课程式 margin 调度，降低噪声奖励导致的奖励黑客风险。
- **跨任务与跨模型验证**：在更多 VLM 家族、更大规模模型、多图/视频/文档理解任务上验证；同时报告方差、显著性检验和域外泛化结果。
- **理论分析**：进一步刻画 VES 与幻觉率、语言先验强度、图像信息量之间的关系，解释何时优化 VES 有益、何时可能过度自信。

## 10. 总体评价

- 论文提出了一种**简洁、可训练、推理无额外开销**的幻觉缓解思路：把“有图相对无图的熵下降”从诊断指标转化为强化微调奖励，并与可验证正确性奖励联合优化。其核心贡献不在于提出新的解码技巧，而在于改变训练阶段模型对视觉证据的依赖习惯。
- 实验上，VES-RFT 在 POPE、CHAIR 和 AMBER 上均取得一致的幻觉指标改善，且仅使用约 2.8k 训练对，数据效率突出；双奖励消融也支持 VES 与 verifier 的互补性。对于对象幻觉这一明确问题，证据链较完整。
- 主要不足在于：算力与复现细节不透明、统计稳健性有限、verifier 噪声与奖励塑形副作用未被充分量化、评测任务和模型规模仍较集中。因此，论文更宜被看作一个**有前景且实用的训练范式验证**，而非已经充分证明的通用幻觉解决方案。
- 综合而言，方法设计有新颖性和机制解释力，工程实用性较强，适合作为后续研究“视觉依赖训练”“不确定性感知 RL”和“可验证奖励微调”的参考基线；若能在更多任务、更多模型和更严格统计协议下验证，其影响力有望进一步提升。

（完）

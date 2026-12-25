---
title: "RIVS: Mitigating Hallucination in Large Vision-Language Models via Representation Intervention on Visual Grounding Shift"
title_zh: RIVS：基于视觉定位偏移表征干预的大型视觉语言模型幻觉缓解
authors: "Xuanyu Yin, Xiaoye Qu, Wei Wei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://www.ijcai.org/proceedings/2026/0094.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 通过视觉注意力衰减与内部表征干预解释并缓解幻觉
tldr: 大型视觉语言模型易产生物体幻觉，现有方法多从训练或解码策略入手，较少探究生成过程中内部表征如何动态演变导致幻觉。本文从视觉定位偏移的视角提出表征干预方法RIVS，设计基于自适应阈值的机制识别生成过程中的视觉注意力下降点，发现幻觉词元往往伴随视觉注意力衰减，并据此对内部表征进行定向干预。实验表明该方法能有效缓解物体幻觉，为从内部表征与注意力动态理解幻觉成因提供了可解释线索。
source: IJCAI-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 6069, \"height\": 2469}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 500, \"height\": 375}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 1256, \"height\": 389}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 500, \"height\": 333}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 1256, \"height\": 390}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1259, \"height\": 394}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 314, \"height\": 436}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 314, \"height\": 431}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 314, \"height\": 431}]"
motivation: 现有幻觉缓解方法多依赖训练或解码策略，缺少对生成过程中内部表征动态偏移的探索。
method: 提出RIVS，用自适应阈值识别生成中的视觉注意力下降点，并针对视觉定位偏移进行内部表征干预。
result: 发现幻觉词元常伴随视觉注意力衰减，施加表征干预后可有效降低物体幻觉发生率。
conclusion: 从内部表征与注意力动态揭示幻觉产生机制，为MLLM可解释性与因果干预提供支撑。
---

## Abstract
Large Vision-Language Models (LVLMs) demonstrate powerful generative capabilities yet remain prone to object hallucinations. Most existing methods mitigate this issue through training or decoding strategies, but provide limited exploration of how hallucinations arise from internal representations during generation. 
In this work, we study hallucination from the perspective of dynamic representation shift during generation and propose Representation Intervention based on Visual Grounding Shift (RIVS). Specifically, we first design an adaptive threshold-based method to identify visual attention drop points within the generation, finding that hallucinated tokens usually occur with decay of visual attention. Based on this observation, we construct a hallucination-related subspace from representation differences around these points on a small calibration set, without constructing contrast samples or extra supervision. 
During inference, we leverage the resulting hallucination-related subspace to perform an online projection-based intervention on intermediate hidden states to suppress the hallucination-related directions, mitigating hallucinations while preserving language quality.
Our RIVS is training-free and computationally efficient. Experiments on four hallucination and two reasoning datasets demonstrate that RIVS consistently reduces hallucinations in both long and short sequence generation tasks.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义
- **研究问题**：大型视觉语言模型（LVLM）在开放生成中易产生物体幻觉，即生成图像中不存在或与图像不符的对象、属性或关系。
- **现有方法局限**：训练式方法需数据增强/微调/对比学习，成本高；推理式方法（对比解码、注意力重加权、过度信任惩罚等）虽轻量，但对模型内部机制解释有限；后处理式方法依赖额外模型或纠正器，增加计算复杂度。
- **论文视角**：从自回归生成过程中的**动态表征偏移**研究幻觉，而非仅从训练数据或解码策略入手。
- **核心观察**：生成过程中模型对视觉 token 的注意力逐渐衰减；幻觉 token 往往出现在视觉注意力显著下降点之后，伴随表征从“视觉 grounded”向“语言主导”偏移。
- **整体含义**：RIVS 通过识别视觉注意力下降点、提取表征差分方向、构建低维“幻觉相关子空间”，并在推理时投影抑制该方向，实现**免训练、轻量、可解释**的幻觉缓解。

## 2. 方法论
- **核心思想**：两阶段框架——先在校准集上识别“视觉定位偏移”方向，再在推理时对中间隐藏状态做在线投影干预。
- **阶段一：视觉注意力下降点检测**
  - 对每层、每生成步计算生成 token 对视觉 token 的平均注意力权重，得到视觉注意力轨迹。
  - 对轨迹做标准化和高斯平滑，计算一阶离散差分。
  - 使用自适应阈值：取差分分布的 γ 分位数（通常 0.1），将最早低于阈值的步作为显著下降点；若无，则取差分最小步。
- **阶段二：差分向量提取**
  - 以下降点为中心，取前后各 w 步窗口，分别平均隐藏状态。
  - 计算“后窗口均值 − 前窗口均值”并归一化，作为视觉定位偏移方向向量。
- **线性可分性验证**
  - 在 MSCOCO 上用 LAT 式线性探针，以差分向量预测是否发生幻觉；第 25 层平均 AUC 81.67、准确率 73.79，5 折交叉验证。
  - 与标签打乱、特征打乱、随机噪声对比，差异显著（p<0.001）。
- **构建幻觉相关子空间**
  - 在校准集（N=100）上跨多个层收集差分向量，拼接为中心化矩阵。
  - 做 SVD/PCA，取 top-k 右奇异向量作为视觉幻觉子空间，k=3。
- **语言子空间正交约束**
  - 仅用文本输入收集隐藏状态并做 PCA，得到语言主导子空间。
  - 对视觉幻觉子空间做正交化：减去其在语言子空间上的投影（β 控制强度），再归一化，得到最终幻觉相关子空间。
- **推理时投影干预**
  - 对选定层的隐藏状态 H，计算其在幻觉子空间上的投影，并按强度 α 从原状态中减去该投影：
    - H′ = H − α · H U_hall U_hallᵀ。
  - 实验设置 α=0.1、k=3；β 和窗口 w 因模型而异（如 LLaVA-1.5 β=0.5、w=100；InstructBLIP β=0.8、w=6；Qwen-VL β=0.2、w=100；Qwen2.5-VL β=1.0、w=100）。
- **方法特点**：不修改模型权重、不需对比样本构造；依赖小校准集和少量幻觉标注进行分析/验证；推理干预为线性投影，计算开销低。

## 3. 实验设计
- **模型**：LLaVA-1.5、InstructBLIP、Qwen-VL、Qwen2.5-VL，均为 7B 参数。
- **数据集/基准**：
  - **CHAIR**：MSCOCO val2014 随机 500 图，图像详细描述，max new tokens=512；指标 CS↓、CI↓、Recall↑、Length。
  - **POPE**：MSCOCO 的 random/popular/adversarial 三设置，报告平均 Acc↑、F1↑。
  - **AMBER**：生成任务与判别任务，报告 CHAIR、Cover、Hallu、Cog、Acc、P、R、F1 及 AMBER Score↑。
  - **MME**：10 个感知相关任务，报告 Hallu. 与 Total 分数。
  - **ScienceQA**：准确率，评估复杂推理。
  - **MM-Vet**：GPT-4 评分，评估综合视觉语言能力。
- **对比方法**：Greedy、VCD、OPERA、HALC、SID、VTI、VAF、VASparse；Qwen 系列因其他基线未公开实现，仅与 Greedy 对比。
- **消融实验**：随机差分向量、随机子空间、随机位置、直接使用视觉子空间（不做语言正交化）、投影放大，与完整 RIVS 对比。
- **效率实验**：在 LLaVA-1.5、max new tokens=512 下比较推理延迟与 GPU 显存，气泡面积表示 POPE F1。
- **主要结果**：
  - CHAIR：LLaVA-1.5 CS 39.2/CI 10.3/Recall 76.8；InstructBLIP CS 34.0/CI 11.1/Recall 70.5，优于多数基线；VTI 幻觉分数更低但输出显著变短、Recall 大幅下降。
  - POPE：LLaVA-1.5 Acc 86.8/F1 86.5；InstructBLIP 85.4/85.3，平均表现最佳。
  - MME：LLaVA-1.5 Hallu. 631.6/Total 1500.9；InstructBLIP 423.3/1177.1，感知总体最佳。
  - AMBER：LLaVA-1.5 AMBER Score 89.2；InstructBLIP 88.4，综合最佳；VTI Hallu 极低但 Cover 明显下降。
  - Qwen-VL/Qwen2.5-VL：POPE、CHAIR、AMBER 均有提升。
  - ScienceQA：64.9 略高于 Greedy 64.3；MM-Vet：32.8 高于 Greedy 31.5。
  - 效率：RIVS 在推理速度和显存占用上具有优势，综合性能/成本平衡较好。

## 4. 资源与算力
- 论文**未明确说明**使用的 GPU 型号、数量、训练时长或总计算预算。
- 方法为**免训练**框架，仅需小规模校准集（N=100）和推理阶段在线干预。
- 文中仅报告推理延迟与 GPU 显存对比（图 4），但未给出具体硬件配置和测量环境细节，因此无法据此精确估算总计算成本。

## 5. 实验数量与充分性
- **实验规模**：覆盖 4 个 LVLM、6 个 benchmark；包括 4 个幻觉基准和 2 个推理基准；另含

消融实验、效率实验、线性可分性验证与统计显著性检验等。
- **消融覆盖较完整**：对比了随机差分向量、随机子空间、随机干预位置、直接使用视觉子空间而不做语言正交化、投影放大等变体，能够分别检验“下降点定位—差分方向—子空间构建—语言正交约束—投影抑制”各环节的必要性。
- **统计与稳健性验证**：线性探针采用 5 折交叉验证，并与标签打乱、特征打乱、随机噪声对照，报告 p<0.001，说明差分向量与幻觉状态之间存在可重复的线性可分信号；但该验证主要在 MSCOCO/LLaVA 类设置上完成，跨模型、跨数据集的探针泛化性展示相对有限。
- **跨模型与跨基准验证**：在 4 个 7B LVLM 和 6 个 benchmark 上验证，涵盖生成式幻觉（CHAIR、AMBER）、判别式幻觉（POPE、MME）以及综合推理能力（ScienceQA、MM-Vet），整体实验矩阵较广。
- **公平性方面的注意点**：Qwen-VL/Qwen2.5-VL 因部分基线未公开实现，仅与 Greedy 对比，跨方法比较的完整性弱于 LLaVA-1.5/InstructBLIP；此外，不同模型使用不同 β、w 等超参数，虽体现方法可适配性，但也提示超参数选择对结果存在影响，论文对参数敏感性的系统报告相对有限。
- **总体判断**：实验数量与覆盖面对一篇方法型论文而言较为充分，尤其消融和效率实验支撑了“轻量、可解释、免训练”的主张；但校准集规模较小（N=100）、部分模型基线不完整、超参数依赖和跨域泛化验证不足，仍是影响结论外推性的主要因素。

## 6. 主要结论与贡献
- **机制发现**：LVLM 幻觉与生成过程中的视觉注意力衰减及隐藏表征偏移密切相关；幻觉 token 往往出现在视觉注意力显著下降之后，模型表征由视觉 grounded 状态向语言主导状态偏移。
- **方法贡献**：提出 RIVS，通过检测视觉注意力下降点、提取前后窗口隐藏状态差分方向、构建低维幻觉相关子空间，并在推理时对中间隐藏状态做线性投影抑制，实现免训练、低开销的幻觉缓解。
- **可解释性**：差分方向具有线性可分性，可作为幻觉发生的表征探针；语言子空间正交化进一步将“视觉幻觉方向”与一般语言先验方向分离，增强了干预的针对性。
- **实证效果**：在 LLaVA-1.5、InstructBLIP、Qwen-VL、Qwen2.5-VL 上，RIVS 在 CHAIR、POPE、AMBER、MME 等基准上总体优于或接近现有推理式基线，同时较好保持 Recall、Cover 和综合能力；效率实验显示其推理延迟和显存开销具有竞争力。
- **边界**：方法主要针对物体幻觉及视觉 grounding 偏移，对属性、关系、计数等更细粒度幻觉的专门验证有限；其效果依赖校准集与超参数设置，跨领域、多语言和更大规模模型的泛化仍需进一步检验。

## 7. 局限与可复现性
- **校准数据与标注依赖**：虽为免训练方法，但仍需小规模校准集和幻觉相关分析；若目标域与校准域差异较大，子空间方向可能偏移。
- **超参数敏感性**：α、k、β、窗口 w 及干预层选择会影响效果，论文给出各模型配置，但缺少统一的自动选择策略和充分的敏感性曲线。
- **基线完整性**：Qwen 系列仅与 Greedy 对比，限制了跨方法结论的强度；部分对比方法在输出长度、Recall 上存在权衡，需结合多指标综合判断。
- **算力与实现细节**：论文未报告 GPU 型号、数量及测量环境，推理效率结果的可复现性受限；代码/校准集是否公开未在给定内容中明确说明。
- **适用范围**：当前证据主要支持物体幻觉缓解，对复杂推理中的事实性错误、属性/关系幻觉以及长文本生成中的累积偏移，仍需扩展验证。

（完）

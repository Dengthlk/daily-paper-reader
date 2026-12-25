---
title: "Breaking the Illusion: When Positive Meets Negative in Multimodal Decoding"
title_zh: 打破幻觉：多模态解码中正负路径相遇
authors: "Jiang, Yubo, An, Yitong, Yang, Xin, Wuerkaixi, Abudukelimu, Cheng, Xuxin, Xie, Fengying, Jiang, Zhiguo, Liu, Cao, Zeng, Ke, Zhang, Haopeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_Breaking_the_Illusion_When_Positive_Meets_Negative_in_Multimodal_Decoding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 语言先验与视觉注意力不足导致物体幻觉，通过解码干预缓解
tldr: 该文针对视觉语言模型因过度依赖语言先验而产生物体幻觉的问题，发现模型存在视觉特征被低估的注意力缺陷，并提出免训练的正负解码框架PND。其正路径利用多层注意力放大显著视觉证据，负路径识别并抑制由语言先验主导的Token，从而在解码阶段强化视觉忠实性。实验表明该方法能有效减少与视觉现实矛盾的生成内容，为幻觉缓解提供了直接的推理时干预手段。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 2891, \"height\": 2299}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 3458, \"height\": 1377}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 5943, \"height\": 3543}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 6299, \"height\": 2696}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 8192, \"height\": 2537}]"
motivation: VLM常因过度依赖语言先验而生成与视觉现实矛盾的物体幻觉。
method: 提出免训练的正负解码PND，以多层注意力放大视觉证据并抑制语言先验Token。
result: 实验显示PND能减少物体幻觉，提升生成内容对视觉输入的忠实度。
conclusion: 表明解码阶段的双路径对比干预可缓解视觉注意力不足导致的幻觉。
---

## Abstract
Vision-Language Models (VLMs) are frequently undermined by object hallucination--generating content that contradicts visual reality--due to an over-reliance on linguistic priors. We introduce Positive-and-Negative Decoding (PND), a training-free inference framework that intervenes directly in the decoding process to enforce visual fidelity. PND is motivated by our key finding of a critical attention deficit in VLMs, where visual features are empirically under-weighted. Our framework corrects this via a dual-path contrast: The positive path amplifies salient visual evidence using multi-layer attention to encourage faithful descriptions, directly counteracting the attention deficit. Simultaneously, the negative path identifies and degrades the core object's features to create a strong counterfactual, which penalizes ungrounded, prior-dominant generation. By contrasting the model's outputs from these two perspectives at each step, PND steers generation towards text that is not just linguistically probable, but visually factual. Extensive experiments on benchmarks like POPE, MME, and CHAIR show that PND achieves state-of-the-art performance with up to 6.5% accuracy improvement, substantially reducing object hallucination while also enhancing descriptive detail--all without requiring any model retraining. The method generalizes effectively across diverse VLM architectures including LLaVA, InstructBLIP, InternVL, and Qwen-VL.

---

## 论文详细总结（自动生成）

# 论文总结：《Breaking the Illusion: When Positive Meets Negative in Multimodal Decoding》

## 1. 核心问题与整体含义

- **研究背景**：大规模视觉语言模型（VLMs，如 LLaVA、InstructBLIP、Qwen-VL、InternVL 等）在多模态任务上取得显著进展，但普遍存在**物体幻觉**问题——生成与视觉现实相矛盾的内容（虚构不存在的物体，或遗漏真实存在的物体）。
- **核心问题诊断**：作者将幻觉归因于**贝叶斯推理失衡**——模型过度依赖预训练习得的**语言先验** $p(y|x_t)$，而低估了图像提供的**视觉似然** $p(x_v|y)$。具体表现为：
  - **正幻觉（Object Confabulation）**：语言先验压过视觉证据，凭空编造物体；
  - **负幻觉（Object Omission）**：真实物体（如图中的飞盘）因视觉证据权重不足而被模型否认存在。
- **关键实证发现（Attention Deficit）**：通过对跨模态注意力的逐层分析，作者发现现代 VLM 存在系统性注意力缺陷——早期层将 13.7% 的注意力预算分给视觉 patch，但中后期层骤降至 6.2% 与 4.9%，绝大部分注意力转向文本指令与系统提示，视觉似然随层深衰减、语言先验不断累积。这一发现直接构成方法设计动机。
- **现有方法局限**：以 VCD 为代表的单路径扰动对比方法只能“削弱”视觉证据，既可能过度破坏语义，也无法恢复已被削弱的视觉信息，因而对负幻觉无能为力。
- **整体含义**：论文提出一种**免训练、即插即用的推理时干预框架**，在解码阶段动态重平衡语言先验与视觉似然，以缓解幻觉，同时尝试兼容多种 VLM 架构。

## 2. 方法论（PND: Positive-and-Negative Decoding）

### 2.1 核心思想
- 用两条互补的视觉路径构造“对比性贝叶斯信念调整”：
  - **正路径（Positive）**：放大显著视觉证据，增强视觉似然；
  - **负路径（Negative）**：定向削弱/抹除核心证据区域，隔离语言先验，构造反事实视图；
  - **解码阶段**：将原始、正、负三路 logits 进行对比组合，使生成既“语言上合理”又“视觉上忠实”。

### 2.2 关键技术细节与公式（文字说明）

**（1）跨模态注意力提取（证据定位代理）**
- 借助外部视觉-语言模型 **BLIP-ITM** 提取文本查询 $Q_{text}$ 与视觉 patch $K_{vis}$ 在每层的注意力图：
  $$A_i = \mathrm{softmax}\left(Q_{text} K_{vis}^{(i)\top} / \sqrt{d_k}\right)$$
- 依据“浅层关注细粒度物体、深层偏向全局语义”的层间差异，将多层归一化注意力图融合为显著性图：
  $$M_{fused} = \frac{1}{L}\sum_{i=1}^{L}\hat{A}_i$$

**（2）正路径：放大视觉似然**
- 以乘性调制增强证据区域，不改变图像语义、只提升相对显著性：
  $$V_{pos} = V_{orig} \odot (1 + \lambda \cdot M_{fused})$$
- 其中 $\lambda$ 控制增强强度。

**（3）负路径：隔离语言先验（反事实构造）**
- 用逐像素最小化取多层注意力“共识”，保守地定位核心证据区域：
  $$M_{consensus} = \min(\hat{A}_1, \dots, \hat{A}_L), \quad M_{mask} = \mathbb{I}[M_{consensus} \ge \tau]$$
- 采用 **DDPM 前向加噪过程**生成结构连贯、分布合理的语义损坏特征，避免高斯噪声带来的分布外伪影：
  $$V_{noise} = \sqrt{\bar{\alpha}_T} V_{orig} + \sqrt{1-\bar{\alpha}_T}\,\epsilon,\quad \epsilon\sim\mathcal{N}(0,I)$$
- 仅替换被掩码标记的核心证据区域，保留其余图像统计信息：
  $$V_{neg} = V_{orig}\odot(1-M_{mask}) + V_{noise}\odot M_{mask}$$

**（4）贝叶斯信念调整解码**
- 并行执行三次前向推理，得到 $l_{orig}$、$l_{pos}$、$l_{neg}$；
- 对比性更新（正项奖励视觉支撑候选，负项惩罚无视觉支撑的先验主导 token）：
  $$l_{PND} = l_{orig} + \alpha\, l_{pos} - \gamma\, l_{neg}$$
- 置信度过滤，只保留原始分布下可信的候选，防止引入不合理 token：
  $$l_{final} = l_{PND} \odot \mathbb{I}\!\left[l_{orig} \ge \log(\beta) + \max(l_{orig})\right]$$
- 最终对 $l_{final}$ 做 softmax 得到下一 token 分布。
- 超参数：$\alpha,\gamma,\beta,\lambda,\tau$；主实验使用固定超参数，消融显示对 $\alpha$–$\gamma$ 权衡最敏感、$\beta$ 影响较小。

## 3. 实验设计

- **评测基准（四类互补协议）**：
  - **POPE**：物体级 Yes/No 幻觉探测，覆盖 MSCOCO、A-OKVQA、GQA 三个数据源，含 **random / popular / adversarial** 三种采样策略；
  - **MME**：感知与属性级能力评测（Existence、Count、Position、Color 等十余维度），用于检验缓解幻觉是否损害通用多模态能力；
  - **CHAIR**：开放式图像描述中的幻觉评测，报告 CHAIR$_s$、CHAIR$_i$ 与 Recall；
  - **GCCCE（作者自建）**：以 GPT-4.1 为评判，从 Relevancy、Accuracy、Common Sense、Fine-grained Precision 四个维度评估高层语义与常识一致性。
- **评测骨干模型**：LLaVA-1.5-7B、InstructBLIP-7B 为主，并扩展至 LLaVA-1.5-13B、InstructBLIP-13B、Qwen-VL-7B、Qwen3-VL-2B、InternVL2-2B，覆盖投影式对齐与查询式 Transformer 等异构融合架构。
- **对比方法**：常规贪心解码（regular）、**VCD**、**VAF**、**AGLA**。
- **消融与参数分析**：对比 Original / +Positive / +Negative / Full 四种配置；补充材料中还包含解码策略（temperature、top-p、top-k）与 $\alpha,\gamma,\beta$ 的超参数研究。

## 4. 资源与算力

- **论文正文未明确给出** GPU 型号、数量或训练时长等算力信息；由于方法**完全免训练**，不存在训练算力开销。
- 文中仅定性说明推理开销：PND 需并行执行三次前向推理，且额外开销主要来自 **BLIP 跨模态注意力提取**；作者称其为“modest inference overhead”，远轻于基于训练的方法，详细效率分析放在**补充材料 VI**（正文未提供具体数值）。
- 因此，从正文可读内容看，**无法核实具体 GPU 配置与推理时延/显存开销的量化数据**，这是信息缺口。

## 5. 实验数量与充分性

- **实验组数概览**：
  - POPE：3 个数据源 × 3 种采样 × 多骨干模型（含 7B/13B、Qwen、InternVL 等），主表 1 中约 20 余组对比；
  - MME：多骨干 × 4 个感知子维度（Existence、Count、Position、Color）及总分；
  - CHAIR：2 个骨干 × 3 个指标；
  - GCCCE：3 个骨干 × 4 个维度；
  - 消融实验：5 种配置对比（表 4）；
  - 补充材料：鲁棒性/可扩展性分析、完整 MME、完整 GCCCE、逐层注意力贡献、超参数研究、效率分析等。
- **充分性评价**：
  - **较充分**：跨 4 类基准、多模型家族、多采样难度、含单路径消融，覆盖了物体幻觉、属性幻觉、开放生成与高层语义一致性，实验维度设计较为全面。
  - **客观性/公平性**：与 VCD、VAF、AGLA 在相同设置下对比，消融验证了两路径的协同增益；主实验使用固定超参数，减少调参带来的不公平优势。
  - **潜在存疑点**：
    - 消融表（表 4）的基线与 POPE 主表中 LLaVA-1.5-7B 的 regular 数值（78.53）一致，推测消融仅在 adversarial 子集上做，文中未明示；
    - 表 4 中有一行仅标注 “Original + Positive”，数值为 83.60/82.35，与 “Original + Positive” 的 83.14/82.21 并存，疑似排版/标注问题；
    - GCCCE 使用 GPT-4.1 作为评判模型，存在 LLM-as-a-judge 的偏差风险，且未报告人工一致性验证；
    - 补充材料中的完整结果与效率数据正文不可见，无法独立核验。

## 6. 主要结论与发现

- **POPE**：在 LLaVA-1.5、InstructBLIP、Qwen-VL 等上平均提升约 **6.4% Accuracy、5.5% F1**，最高单项提升达 6.5%；增益在 **popular 与 adversarial** 子集最显著，直接支持“语言先验过度加权”的贝叶斯假设。
- **MME**：在 Existence、Count、Position、Color 等维度全面刷新 SOTA（如 LLaVA-1.5-7B 总分由 531.67 提升至 621.67；InternVL2-2B 由 450.00 提升至 530.00），表明缓解幻觉并非以牺牲通用感知能力为代价，反而带来整体视觉保真度提升。
- **CHAIR**：显著降低 CHAIR$_s$ 与 CHAIR$_i$（如 InstructBLIP-7B 的 CHAIR$_s$ 由 58.0 降至 42.0、CHAIR$_i$ 由 16.3 降至 11.2），验证负路径对缺乏视觉支撑的物体 token 的惩罚有效。
- **GCCCE**：四维度（相关性、准确性、常识、细粒度精确性）一致提升，说明更强的视觉 grounding 也带来更连贯、切题的响应。
- **消融**：Positive-only（83.14/82

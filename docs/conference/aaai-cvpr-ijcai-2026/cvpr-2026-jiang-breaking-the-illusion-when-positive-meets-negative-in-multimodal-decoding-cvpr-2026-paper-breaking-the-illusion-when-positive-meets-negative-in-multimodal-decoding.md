---
title: "Breaking the Illusion: When Positive Meets Negative in Multimodal Decoding"
title_zh: 打破幻觉：多模态解码中正负路径的相遇
authors: "Jiang, Yubo, An, Yitong, Yang, Xin, Wuerkaixi, Abudukelimu, Cheng, Xuxin, Xie, Fengying, Jiang, Zhiguo, Liu, Cao, Zeng, Ke, Zhang, Haopeng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_Breaking_the_Illusion_When_Positive_Meets_Negative_in_Multimodal_Decoding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 分析视觉特征注意力缺陷并干预解码以抑制幻觉
tldr: 视觉语言模型常因过度依赖语言先验而产生物体幻觉，作者发现其根源之一是视觉特征在注意力中被系统性低估的注意力缺陷。为此提出免训练的正负解码框架：正路径利用多层注意力放大显著视觉证据，负路径识别并削弱语言先验主导的幻觉来源。实验显示该推理期干预可显著提升视觉忠实度并减少物体幻觉，说明解码阶段的注意力重分配是缓解幻觉的有效手段。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 2891, \"height\": 2299}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 3458, \"height\": 1377}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 5943, \"height\": 3543}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 6299, \"height\": 2696}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-jiang-breaking-the-illusion-when-positive-meets-negative-in-multimodal-decoding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 8192, \"height\": 2537}]"
motivation: 视觉语言模型过度依赖语言先验导致物体幻觉，视觉特征在注意力机制中被系统性低估。
method: 提出免训练的正负解码框架，正路径放大显著视觉证据，负路径抑制语言先验主导的幻觉内容。
result: 实验表明该解码干预显著提升视觉忠实度并降低物体幻觉发生率。
conclusion: 揭示注意力缺陷是幻觉重要根源，提供推理期无需训练的缓解方案。
---

## Abstract
Vision-Language Models (VLMs) are frequently undermined by object hallucination--generating content that contradicts visual reality--due to an over-reliance on linguistic priors. We introduce Positive-and-Negative Decoding (PND), a training-free inference framework that intervenes directly in the decoding process to enforce visual fidelity. PND is motivated by our key finding of a critical attention deficit in VLMs, where visual features are empirically under-weighted. Our framework corrects this via a dual-path contrast: The positive path amplifies salient visual evidence using multi-layer attention to encourage faithful descriptions, directly counteracting the attention deficit. Simultaneously, the negative path identifies and degrades the core object's features to create a strong counterfactual, which penalizes ungrounded, prior-dominant generation. By contrasting the model's outputs from these two perspectives at each step, PND steers generation towards text that is not just linguistically probable, but visually factual. Extensive experiments on benchmarks like POPE, MME, and CHAIR show that PND achieves state-of-the-art performance with up to 6.5% accuracy improvement, substantially reducing object hallucination while also enhancing descriptive detail--all without requiring any model retraining. The method generalizes effectively across diverse VLM architectures including LLaVA, InstructBLIP, InternVL, and Qwen-VL.

---

## 论文详细总结（自动生成）

# 论文总结：Breaking the Illusion: When Positive Meets Negative in Multimodal Decoding

## 1. 核心问题与整体含义

- **研究背景**：视觉语言模型（VLMs）在 multimodal 任务上表现突出，但常出现**物体幻觉**——生成与视觉事实不符的内容，包括：
  - **正幻觉/物体臆造**：模型生成图中不存在的物体；
  - **负幻觉/物体遗漏**：图中存在的物体被模型否认或忽略。
- **核心诊断**：作者将幻觉归因于一种**贝叶斯推理失衡**：
  - 语言先验 \(p(y|x_t)\) 过强，模型依赖预训练中的共现统计；
  - 视觉似然 \(p(x_v|y)\) 被系统性低估，视觉证据在深层解码中注意力不足。
- **关键实证发现**：跨模态注意力在浅层尚能关注视觉 patch，但在中深层迅速衰减（论文报告视觉注意力占比约从 13.7% 降至 6.2%、4.9%），说明视觉特征被“注意力赤字”削弱。
- **整体含义**：论文提出一种**免训练、即插即用的推理期解码框架 PND（Positive-and-Negative Decoding）**，通过正负双路径对比，在解码阶段动态重新平衡语言先验与视觉似然，从而抑制幻觉并提升视觉忠实度。

## 2. 方法论

### 2.1 核心思想

- 以贝叶斯视角刻画生成：
  \[
  p(y|x_v,x_t)\propto \underbrace{p(y|x_t)}_{\text{语言先验}}\cdot \underbrace{p(x_v|y)}_{\text{视觉似然}}
  \]
- 不直接参数化分解 VLM 内部特征，而是用**跨模态注意力图**作为“视觉证据 vs. 语言上下文”的经验代理。
- 构造两个互补视觉表示：
  - **正路径 \(V_{pos}\)**：放大显著视觉证据，增强视觉似然；
  - **负路径 \(V_{neg}\)**：选择性削弱核心证据，构造“证据盲”反事实，以暴露语言先验主导的幻觉倾向。
- 解码时对比原始、正路径、负路径三组 logits，实现逐 token 的“信念调整”。

### 2.2 关键技术细节

- **跨模态注意力提取**：使用外部 BLIP-ITM 提取文本查询与视觉 patch 的跨模态注意力：
  \[
  A_i=\mathrm{softmax}\left(Q_{text}K_{vis}^{(i)\top}/\sqrt{d_k}\right)
  \]
- **多层注意力融合**：对归一化注意力图求平均，得到显著性图：
  \[
  M_{fused}=\frac{1}{L}\sum_{i=1}^{L}\hat{A}_i
  \]
- **正路径增强**：
  \[
  V_{pos}=V_{orig}\odot(1+\lambda M_{fused})
  \]
  其中 \(\lambda\) 控制增强强度；该操作不改变图像语义，只提升证据区域相对显著性。
- **负路径构造**：
  - 用多层注意力的逐像素最小值形成一致性证据图：
    \[
    M_{consensus}=\min(\hat{A}_1,\ldots,\hat{A}_L)
    \]
  - 阈值化得到二值掩码：
    \[
    M_{mask}=\mathbb{I}[M_{consensus}\ge\tau]
    \]
  - 使用 DDPM 前向加噪生成语义连贯的损坏特征：
    \[
    V_{noise}=\sqrt{\bar{\alpha}_T}V_{orig}+\sqrt{1-\bar{\alpha}_T}\epsilon
    \]
  - 仅替换掩码区域：
    \[
    V_{neg}=V_{orig}\odot(1-M_{mask})+V_{noise}\odot M_{mask}
    \]
- **PND 解码目标**：三路前向得到 \(l_{orig},l_{pos},l_{neg}\)，组合为：
  \[
  l_{PND}=l_{orig}+\alpha l_{pos}-\gamma l_{neg}
  \]
  再以原始分布置信阈值过滤：
  \[
  l_{final}=l_{PND}\odot\mathbb{I}[l_{orig}\ge\log(\beta)+\max(l_{orig})]
  \]
  最后 softmax 得到下一 token 分布。
- **整体流程**：输入图像与文本 → 提取多层跨模态注意力 → 生成 \(V_{pos}\) 与 \(V_{neg}\) → 三路 VLM 前向 → logits 对比与过滤 → 解码输出。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- **POPE**：对象级 Yes/No 幻觉评测，覆盖 MSCOCO、A-OKVQA、GQA，包含 **random / popular / adversarial** 三种采样策略。
- **MME**：多维度感知与属性能力评测，论文使用 existence、count、position、color 等子任务及总分。
- **CHAIR**：开放式图像描述中的物体幻觉评测，报告 \(CHAIR_s\)、\(CHAIR_i\) 和 Recall。
- **GCCCE（作者自建/使用）**：用 GPT-4.1 作为 judge，从 Relevancy、Accuracy、Common Sense、Fine-grained Precision 四个维度评估高层语义与常识一致性。

### 3.2 对比方法与模型

- 对比方法：**regular/greedy decoding**、**VCD**、**VAF**、**AGLA** 等推理期幻觉缓解方法。
- 评估 backbone：**LLaVA-1.5-7B/13B、InstructBLIP-7B/13B、Qwen-VL-7B、Qwen3-VL-2B、InternVL2-2B**。
- 论文强调 PND 为 training-free、plug-and-play，可跨多种 VLM 架构泛化。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长或具体推理硬件配置。
- 由于方法为**免训练推理框架**，不涉及模型训练算力；但推理阶段需要：
  - 三路前向计算；
  - 外部 BLIP-ITM 注意力提取；
  - DDPM 前向加噪与掩码操作。
- 论文仅称推理开销“较小”，并指出效率分析在补充材料 VI，但正文未给出可核验的硬件与耗时数据。因此无法从正文评估其实际算力成本。

## 5. 实验数量与充分性

- **实验规模**：
  - POPE 上覆盖 3 类采样策略、多个 backbone，并对比 regular、VCD、VAF、AGLA；
  - MME 上报告 object-level 与 attribute-level 多个子任务；
  - CHAIR 上报告开放式 caption 幻觉指标；
  - GCCCE 上以雷达图展示多维度结果；
  - 消融实验比较 baseline、P-only、N-only、P+N；
  - 补充材料声称包含超参数分析、效率分析、更多 MME/POPE 结果和定性对比。
- **充分性评价**：
  - **较充分**：多 benchmark、多 backbone、多对比方法，且消融验证正负路径的协同作用；同时覆盖判别式问答、开放式描述和语义一致性。
  - **客观性较好但有限**：
    - 主要对比推理期方法，未与训练型方法系统比较；
    - GCCCE 使用 GPT-4.1 评判，存在主观性和 judge 偏差；
    - 部分其他模型在 POPE 表中仅报告 adversarial 子集，覆盖不完全；
    - 正文未报告多次运行的方差、显著性检验或置信区间；
    - 超参数在主实验中固定，未说明是否对每个 backbone 单独调优，可能影响公平性。
  - **公平性风险**：PND 使用额外外部 BLIP-ITM 注意力和三路前向，而部分对比方法计算预算不同；论文虽称开销较小，但正文缺乏统一效率对照。

## 6. 主要结论与发现

- PND 在 POPE 上取得 SOTA 表现，论文称最高提升约 **6.5% Accuracy**，相对 greedy 平均提升约 **6.4% Accuracy、5.5% F1**。
- 在 **popular/adversarial** 子集上提升更明显，支持“抑制过强语言先验”的假设。
- MME 上不仅 object-level（Existence、Count）提升，Position、Color 等属性级指标也提升，说明 PND 不只是窄范围修复。
- CHAIR 上 \(CHAIR_s\) 和 \(CHAIR_i\) 明显下降，同时 Recall 略有提升或保持，说明开放描述中的物体幻觉减少。
- GCCCE 上多维度均有改善，表明视觉 grounding 增强可能同时提升事实准确性与常识合理性。
- 消融显示：
  - P-only 与 N-only 均优于 baseline；
  - 完整 PND 显著优于任一单路径，说明正负路径**互补协同**：正路径增强证据细节，负路径抑制无依据先验内容。
- 总体结论：**双路径贝叶斯式信念调整是一种有效、免训练、可跨架构的幻觉缓解策略**。

## 7. 优点

- **问题诊断清晰**：用贝叶斯先验/似然失衡解释幻觉，并用注意力层间衰减提供实证支持。
- **方法设计对称且新颖**：正路径“增强证据”、负路径“隔离先验”，不同于仅做视觉扰动的 VCD 类单路径方法。
- **免训练、即插即用**：无需重训练或微调，适合作为推理期增强模块。
- **跨架构泛化**：在 LLaVA、InstructBLIP、InternVL、Qwen-VL 等异构模型上均报告增益。
- **实验维度较全面**：覆盖判别式、开放式、属性级和语义级评测，并有消融验证双路径协同。
- **兼顾幻觉抑制与描述细节**：不仅降低幻觉，还报告 Recall 和细粒度属性提升，避免单纯“保守回答”的退化。

## 8. 不足与局限

- **算力与效率信息不足**：正文未给出 GPU 配置、推理延迟、显存开销和具体加速比；三路前向加外部 BLIP-ITM 注意力提取可能带来显著实际成本。
- **外部模型依赖**：注意力图来自 BLIP-ITM，可能引入与目标 VLM 的跨模型对齐偏差；对黑盒 API 模型难以直接应用。
- **超参数敏感性**：\(\alpha,\gamma,\beta,\lambda,\tau,T\) 等参数较多，正文称 \(\alpha\)-\(\gamma\) 权衡最敏感，但主实验固定超参，跨模型鲁棒性仍需更系统验证。
- **评测覆盖有限**：
  - 主要聚焦物体幻觉，对关系幻觉、属性幻觉、计数幻觉和长文本幻觉覆盖有限；
  - POPE 部分模型仅报告 adversarial 子集；
  - MME 正文只展示部分子任务；
  - GCCCE 依赖 GPT-4.1 judge，存在评价偏差风险。
- **统计严谨性不足**：未报告多次运行方差、显著性检验或误差条。
- **潜在副作用**：负路径通过削弱核心证据构造反事实，若掩码或阈值不当，可能误删真实物体证据，理论上仍存在诱发遗漏或过度保守回答的风险。
- **应用限制**：需要访问视觉特征/注意力并支持多路前向，实时性要求高的场景可能不适用；安全关键场景需额外校准与人工验证。

（完）

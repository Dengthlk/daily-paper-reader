---
title: "PAS: Prelim Attention Score for Detecting Object Hallucinations in Large Vision-Language Models"
title_zh: PAS：用于检测大型视觉语言模型物体幻觉的预备注意力分数
authors: "Hoang, Nhat, Vu, Minh, Thai, My T., Bhattarai, Manish"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Hoang_PAS_Prelim_Attention_Score_for_Detecting_Object_Hallucinations_in_Large_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 基于对已生成前置 token 的注意力权重揭示图像依赖不足并与幻觉强相关
tldr: 大型视觉语言模型常出现物体幻觉，本文发现模型在幻觉预测时实际上忽略了图像，而依赖此前生成的文本 token 推断新物体。作者用条件互信息量化这种弱图像依赖，并提出无需额外前向计算的预备注意力分数（PAS），直接由注意力权重在线计算。实验表明 PAS 与幻觉高度相关，可作为轻量级检测信号，为实时幻觉检测与可靠性评估提供新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hoang-pas-prelim-attention-score-for-detecting-object-hallucinations-in-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 640, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hoang-pas-prelim-attention-score-for-detecting-object-hallucinations-in-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 640, \"height\": 439}]"
motivation: 大型视觉语言模型存在物体幻觉，且模型在幻觉预测时忽视图像、过度依赖已生成文本。
method: 用条件互信息分析图像依赖，并提出由注意力权重在线计算、无需额外前向的预备注意力分数。
result: 实验显示预备注意力分数与幻觉强相关，可高效检测物体幻觉且几乎不增加开销。
conclusion: 该工作揭示了幻觉的文本先验依赖机制，并提供可实时部署的轻量检测工具。
---

## Abstract
Large vision-language models (LVLMs) are powerful, yet they remain unreliable due to object hallucinations. In this work, we show that in many hallucinatory predictions the LVLM effectively ignores the image and instead relies on previously generated output ("prelim") tokens to infer new objects. We quantify this behavior via the mutual information between the image and the predicted object conditioned on the prelim, demonstrating that weak image dependence strongly correlates with hallucination. Building on this finding, we introduce the Prelim Attention Score (PAS), a lightweight, training-free signal computed from attention weights over prelim tokens. PAS requires no additional forward passes and can be computed on the fly during inference. Exploiting this previously overlooked signal, PAS achieves state-of-the-art object-hallucination detection across multiple models and datasets, enabling real-time filtering and intervention.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）在图像描述、视觉问答等任务上表现强大，但存在“物体幻觉”——模型会提到图像中不存在的物体。现有检测方法多依赖人工标注/参考文本或外部裁判模型，成本高且在真实场景中不可靠；训练-free、reference-free 方法则主要利用输出 logits、图像 token 注意力或隐藏状态，却普遍忽略此前生成的“预备输出 token”（prelim tokens）。
- **核心问题**：论文追问：LVLM 在生成幻觉物体时，是否实际上忽略了图像，而过度依赖此前生成的文本 token 来推断新物体？能否利用这一被忽视的信号构建轻量、实时的幻觉检测器？
- **整体含义**：作者提出，幻觉预测往往对应模型进入一种“替代运行模式”：对图像依赖弱、对 prelim 依赖强。该行为可通过条件互信息形式化，并可由注意力权重直接近似。由此提出的 PAS 是一种无需训练、无需额外前向传播、可在推理中在线计算的物体幻觉检测分数。

## 2. 方法论

- **核心思想**：将对象 token 的生成视为依赖图像 token \(v\)、指令 token \(t\) 和 prelim token \(y_{<k}\)。假设 H1：若对象 token 的生成高度依赖 prelim 且不依赖图像，则更可能是幻觉。
- **信息论形式化**：
  - 用条件互信息 \(I(v;Y_k\mid y_{<k},t)\) 衡量在给定 prelim 和指令后，图像对下一对象 token 的信息贡献；该值小则更可能幻觉。
  - 检测分数定义为 \(D_{MI}=-\!I(v;Y_k\mid y_{<k},t)\)，即负条件互信息。
  - 计算需边缘化图像：\(\Pr(y\mid y_{<k},t)=\mathbb{E}_{I}[\Pr(y\mid y_{<k},(I,t))]\)，需对参考图像集合额外前向传播，代价高。
  - 进一步泛化为 \(D_\Delta=\Delta(Y_k\mid y_{<k},t;\,Y_k\mid y_{<k},x)\)，其中 \(\Delta\) 可为熵差、KL 散度或 logit 差。估计时按数据集每类随机取一张参考图构成集合 \(I\)。
- **PAS 关键技术细节**：
  - 令第 \(l\) 层第 \(h\) 个头的注意力矩阵为 \(A^{(l,h)}\)，对象 token 为 \(y_k\)，输入 token 数 \(m\)。PAS 定义为：
    \[
    s_{\text{prel}}(y_k,y,x)=\frac{1}{H}\sum_{h=1}^{H}\sum_{j=m+1}^{k-1}A^{(l,h)}(k,j)
    \]
    即所有注意力头对 prelim token 的注意力之和的平均。
  - 默认使用**第 0 层**，并对所有头平均；通过阈值 \(\tau\) 判定：\(D_{PAS}\ge\tau\) 视为幻觉。
  - 利用 self-attention softmax 归一化性质，PAS 可解释为模型对 prelim 的信息依赖比例；无需额外前向传播，仅复用推理时注意力权重。
  - 同时定义 BOS、图像、指令 token 的同类注意力分数用于对比。

## 3. 实验设计

- **模型**：LLaVA-1.5-7B、MiniGPT-4、Shikra，均为 7B 规模；greedy decoding，最大新 token 数 512。
- **数据集/场景**：
  - MSCOCO：从 val2014 随机采样 5,000 张图，80 个物体类别。
  - Pascal VOC：完整 val2012，5,823 张图，20 个类别。
  - 输入提示统一为 “Please help me describe the image in detail.”；通过字符串匹配与图像物体列表比对来识别对象 token，沿用 CHAIR 式幻觉评估。
- **评价指标**：AUROC（越高越好）；另绘 ROC、PRC 曲线。
- **对比方法**：
  - Logits-based：NLL、Entropy。
  - Attention-based：SVAR（关注图像 token 注意力）。
  - Representation-based：IC、GLSim。
  - 以及信息论检测器的不同 \(\Delta\) 变体：熵差、KL 散度、logit 差。
- **消融/分析**：
  - 不同注意力层（0–30 层）对 PAS 的影响。
  - 不同 token 类型注意力（prelim、instruction、image、BOS）的检测性能。
  - 不同解码策略：greedy、beam search、top-k、nucleus。
  - 显存开销对比；注意力分数间相关性可视化；真实/幻觉 token 分数分布。

## 4. 资源与算力

- 论文明确说明方法是**训练-free**，不涉及模型训练，因此未报告训练 GPU 型号、数量或训练时长。
- 推理实验使用 7B 模型；显存表在 LLaVA-1.5-7B、float16、batch size 1 下给出：Entropy 16 GB、IC 30 GB、GLSim 19 GB、SVAR 18 GB、PAS 18 GB。
- 除上述推理显存设置外，论文正文未明确给出 GPU 型号、数量、总推理时长或能耗信息。若需复现实验成本，应视为信息不足。

## 5. 实验数量与充分性

- **实验规模**：
  - 主检测实验覆盖 3 个模型 × 2 个数据集 × 5 个基线 + 本文方法，约 36 组模型-数据集-方法结果。
  - 信息论变体比较：3 个模型 × 2 个数据集 × 4 种分数（熵差、KL、logit 差、PAS）。
  - 消融包括：层选择、4 类 token 注意力、4 种解码策略、显存对比、ROC/PRC、分布可视化、注意力相关性分析。
- **充分性评价**：
  - 对“物体存在幻觉检测”这一设定，实验覆盖较充分：跨模型、跨数据集、跨解码策略，并同时给出主结果、消融和效率分析。
  - 对比基线较全面，涵盖 logits、注意力、表示三类训练-free 方法；所有基线在同一批样本上评估，参数化基线尽量采用原论文参数，公平性较好。
  - 但实验仍限于 7B 模型和开放-ended 图像描述任务；正文未给出更大模型结果（仅称附录有额外结果，但提供文本未含附录），也未报告多次运行的方差或显著性检验。
  - MI 变体估计需按类别采样参考图像，存在估计噪声和采样偏差；PAS 的阈值选择虽通过 ROC 显示较鲁棒，但未系统讨论跨数据集阈值校准。
  - 个别结果并非全面最优：例如 MiniGPT-4 的 MSCOCO 上 SVAR 为 88.0%，高于 PAS 的 85.6%；Pascal VOC 上 SVAR 84.5% 略低于 PAS 85.4%。论文总体平均最优，但应客观看待模型/数据集差异。

## 6. 主要结论与发现

- 幻觉对象 token 的生成显著更依赖 prelim token，而真实对象 token 更依赖图像 token；PAS 分数分布能较好区分真实与幻觉对象。
- 信息论检测器（熵差、KL、logit 差）均有效，支持 H1；但 PAS 更高效且总体检测性能更好，说明直接注意力流是更干净、鲁棒的信号。
- 主实验平均 AUROC：PAS 85.0%，SVAR 80.3%，IC 71.9%，Entropy 67.4%，GLSim 65.6%，NLL 62.2%。PAS 在多数模型/数据集上领先。
- 第 0 层注意力通常效果最好，与“浅层负责信息收集”的既有观察一致。
- prelim 注意力比图像注意力是更直接、更强的幻觉信号；指令注意力也有较高检测力，但可能受 softmax 下 token 类型间相关性影响。
- 不同解码策略下 PAS 均保持稳定优势；显存开销与 SVAR 相当，低于隐藏状态方法。
- 结论：PAS 提供了轻量、无需训练、可在线部署的物体幻觉检测工具，并揭示了 LVLM 的“过度依赖文本先验/忽略图像”的不可靠运行模式。

## 7. 优点

- **新视角**：首次系统强调 prelim 输出 token 在物体幻觉检测中的作用，弥补现有方法只关注图像 token、logits 或隐藏状态的不足。
- **理论支撑**：用条件互信息形式化“弱图像依赖→幻觉”，并提出可操作的注意力近似，解释性与方法设计结合较好。
- **高效实用**：PAS 无需额外前向传播、无需训练、无需外部模型，仅复用推理时注意力权重，适合实时过滤与干预。
- **实验较全面**：跨 3 个 LVLM、2 个数据集、多类基线、多种解码策略和层/token 类型消融；同时报告 AUROC、ROC/PRC、显存和分布可视化。
- **鲁棒性展示**：ROC/PRC 表明阈值选择对性能影响较平滑；不同解码策略下仍保持优势。
- **效率对比清晰**：显存表直观显示 PAS 与 SVAR 同级，并比 GLSim 节省额外内存。

## 8. 不足与局限

- **任务覆盖有限**：仅研究“物体存在幻觉”和开放-ended 图像描述；关系幻觉、属性幻觉、VQA 等任务未验证，论文也明确将其列为未来工作。
- **模型规模有限**：正文仅评估 7B 模型；更大规模 LVLM 的表现未知，附录结果未在提供文本中呈现。
- **注意力机制假设**：PAS 依赖标准 self-attention；对稀疏/线性注意力等变体，输出 token 可能不再关注所有 token 类型，假设可能失效。
- **头选择简化**：对所有注意力头简单平均，未探索头级筛选；论文承认特定头子集可能更优但增加复杂度。
- **阈值与校准**：检测依赖阈值 \(\tau\)，虽 ROC 显示较鲁棒，但跨模型/数据集的实际部署阈值需校准；未给出自动化阈值选择方案。
- **MI 估计偏差**：信息论变体需按类别采样参考图像，估计噪声和采样策略可能影响结果；PAS 虽规避该问题，但其解释仍部分依赖注意力与信息流的对应关系。
- **因果解释有限**：论文揭示 prelim 过度依赖与幻觉强相关，但未完全证明因果机制；“替代运行模式”仍是假设性解释。
- **算力信息不完整**：未报告 GPU 型号、数量、推理总时长等，复现成本评估受限。
- **结果并非处处最优**：个别模型/数据集上 SVAR 等基线优于 PAS，说明方法优势具有条件性；实际应用需结合模型与任务验证。

（完）

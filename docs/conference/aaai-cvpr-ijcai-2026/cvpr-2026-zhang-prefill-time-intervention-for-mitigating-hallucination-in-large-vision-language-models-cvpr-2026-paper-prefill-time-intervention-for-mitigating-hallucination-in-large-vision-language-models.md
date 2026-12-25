---
title: Prefill-Time Intervention for Mitigating Hallucination in Large Vision-Language Models
title_zh: 预填充阶段干预：缓解大型视觉语言模型的幻觉
authors: "Zhang, Chengsheng, Sun, Chenghao, Jiang, Xinyan, Li, Wei, Tian, Xinmei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Prefill-Time_Intervention_for_Mitigating_Hallucination_in_Large_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 在预填充阶段施加一次性因果式引导干预以抑制 LVLM 幻觉
tldr: 现有基于引导向量的幻觉缓解方法多在解码阶段干预，自回归误差累积反而放大了残余幻觉。本文提出预填充阶段干预 PTI，仅在 prefill 阶段施加一次引导干预以修正多模态表征，从源头抑制错误累积。实验表明该方法在多个幻觉基准上显著降低幻觉率，同时避免了解码阶段干预的副作用，为视觉语言模型幻觉的因果式干预提供了新范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 8619, \"height\": 5662}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 640, \"height\": 427}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 640, \"height\": 417}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 1200, \"height\": 1200}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 640, \"height\": 414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 3920, \"height\": 3835}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 3920, \"height\": 3835}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 2352, \"height\": 2302}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 3944, \"height\": 3955}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 5558, \"height\": 2558}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 3941, \"height\": 2447}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhang-prefill-time-intervention-for-mitigating-hallucination-in-large-vision-language-models-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 3932, \"height\": 2437}]"
motivation: 现有基于引导向量的幻觉缓解方法只在解码阶段干预，自回归误差累积反而放大残余幻觉。
method: 提出预填充阶段干预 PTI，仅在 prefill 阶段施加一次引导干预以修正多模态表征。
result: 实验表明 PTI 在多个幻觉基准上有效降低幻觉率，并避免解码阶段干预的副作用。
conclusion: 为 LVLM 幻觉缓解提供了源头式的因果干预新范式。
---

## Abstract
Large Vision-Language Models (LVLMs) have achieved remarkable progress in visual-textual understanding, yet their reliability is critically undermined by hallucinations, i.e., the generation of factually incorrect or inconsistent responses.While recent studies using steering vectors demonstrated promise in reducing hallucinations, a notable challenge remains: they inadvertently amplify the severity of residual hallucinations. We attribute this to their exclusive focus on the decoding stage, where errors accumulate autoregressively and progressively worsen subsequent hallucinatory outputs.To address this, we propose Prefill-Time Intervention (PTI), a novel steering paradigm that intervenes only once during the prefill stage, enhancing the initial Key-Value (KV) cache before error accumulation occurs.Specifically, PTI is modality-aware, deriving distinct directions for visual and textual representations. This intervention is decoupled to steer keys toward visually-grounded objects and values to filter background noise, correcting hallucination-prone representations at their source.Extensive experiments demonstrate PTI's significant performance in mitigating hallucinations and its generalizability across diverse decoding strategies, LVLMs, and benchmarks. Moreover, PTI is orthogonal to existing decoding-stage methods, enabling plug-and-play integration and further boosting performance.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）在视觉-文本理解上进展显著，但幻觉问题严重，表现为生成与图像不一致的实体、属性或关系，影响可靠性与实际部署。
- **核心问题**：现有基于引导向量（steering vectors）的幻觉缓解方法多属于**解码阶段干预（Decoding-Time Intervention, DTI）**，在解码过程中持续对隐藏状态施加统一方向干预。这类方法虽能降低幻觉频率，却可能**放大残余幻觉的严重性**，形成“滚雪球幻觉”（snowball hallucinations）：初始错误一旦产生，会在自回归生成中累积传播。
- **作者归因**：DTI 的局限在于“何时、如何、干预什么”：
  - **何时**：在解码阶段被动、持续干预，错误已开始累积；
  - **如何**：多使用模态无关的统一文本方向，忽视视觉与文本表征差异；
  - **干预什么**：多作用于粗粒度隐藏状态，难以纠正细粒度视觉感知错误。
- **整体含义**：论文主张将干预前移到**预填充（prefill）阶段**，在初始 KV cache 形成时一次性修正多模态表征，从源头抑制错误累积。作者提出 **Prefill-Time Intervention（PTI）**，一种模态感知、键值解耦、即插即用的预填充阶段引导范式。

## 2. 方法论

### 2.1 核心思想

- PTI 仅在预填充阶段对初始 **Key-Value（KV）cache** 进行一次干预，之后正常自回归解码，不再持续干预。
- 干预是**模态感知**的：分别从视觉和文本对比样本中提取方向。
- 干预是**解耦**的：
  - 对 **Key** 的方向引导模型关注视觉上 grounded 的对象；
  - 对 **Value** 的方向过滤背景噪声。
- 通过增强初始多模态 KV cache，使后续解码以更可靠的上下文状态开始。

### 2.2 关键技术细节

- **预填充与 KV cache**：输入多模态序列经各解码层投影得到初始 Key/Value cache；后续解码每步将新 token 的 K/V 追加到 cache，并通过注意力读取。
- **视觉方向提取**：
  - 使用 MSCOCO 图像及对象分割掩码。
  - 正样本为“仅对象区域”图像，负样本为“仅背景区域”图像，使用固定文本 prompt 分别做两次预填充前向。
  - 在视觉 token 索引上计算正负 KV cache 差值，经平均池化得到视觉 K/V 引导向量；跨 N 个样本平均，并用 PCA/SVD 去噪。
- **文本方向提取**：
  - 使用 MSCOCO caption，通过 NLP 工具提取目标对象 anchor words 作为正样本，剩余非 anchor 词作为负样本。
  - 保持图像不变，分别做两次预填充前向。
  - 取输入序列最后一个文本 token 位置的 K/V 差值作为文本 K/V 引导向量；跨样本平均并 PCA 去噪。
- **下游干预**：
  - 对下游输入的初始 KV cache，在视觉 token 位置分别加上视觉 K/V 方向，强度由 \(\lambda_{k,img}\)、\(\lambda_{v,img}\) 控制；
  - 在文本 token 位置（通常为最后一个文本 token）加上文本 K/V 方向，强度由 \(\lambda_{k,txt}\)、\(\lambda_{v,txt}\) 控制；
  - 干预后进行归一化以保持稳定；
  - 视觉与文本干预顺序无关、相互独立；
  - 修改后的 cache 作为解码初始状态，后续不再干预。
- **超参数**：实验中令 \(\lambda_{k,img}=\lambda_{k,txt}\)、\(\lambda_{v,img}=\lambda_{v,txt}\)，通过网格搜索确定最优值。

## 3. 实验设计

### 3.1 模型与解码策略

- **评估模型**：LLaVA-1.5、Qwen-VL-Chat、DeepSeek-VL-Chat，覆盖不同架构。
- **解码策略**：
  - Greedy；
  - Beam Search（beam size=5）；
  - Nucleus Sampling（top-p=1.0，temperature=1.0）。
- **方向提取数据**：从 MSCOCO 随机选取 100 个 VQA pair 作为 holdout 训练集。

### 3.2 基准与数据集

- **CHAIR**：MSCOCO 验证集随机 500 张图像，prompt 为“Please help me describe this image in detail.”，报告 CHAIR S / CHAIR I，衡量句子级与实例级对象幻觉。
- **POPE**：3 个 split（Random、Popular、Adversarial），每个 3000 个二分类 VQA，报告 Accuracy 与 F1；正文主要报告平均及最难的 Adversarial。
- **AMBER**：生成任务 1004 题，判别任务 14216 题，评估存在性、属性、关系幻觉，指标为 CHAIR I 与 Accuracy。
- **MMHal-Bench**：96 个图像-问题对，8 类问题，使用 GPT-5 辅助评分，比较平均分与幻觉率。
- **MME**：重点关注认知相关子集，涉及对象级（存在、计数）与属性级（位置、颜色）幻觉，报告准确率。

### 3.3 对比方法

- Vanilla 原始模型；
- PAI；
- VTI；
- VISTA；
- VCD；
- OPERA；
- 以及 PTI 与 PAI/VISTA 的集成实验。

## 4. 资源与算力

- 论文正文**未明确报告**使用的 GPU 型号、数量、训练时长或总计算量。
- 方法本身是**免训练**的，只需离线提取引导方向并在推理时修改 KV cache；但提取方向、网格搜索和全部评测所需算力未在正文中量化。
- 文中提到附录包含延迟比较和超参数配置，但所给文本未提供具体算力信息。

## 5. 实验数量与充分性

- **实验规模较大**：
  - 3 个架构不同的 LVLM；
  - 3 种解码策略；
  - CHAIR、POPE、AMBER、MMHal-Bench、MME 等多个基准；
  - 模态/位置消融；
  - Key/Value 解耦的内部可解释性分析；
  - 跨模型泛化与与其他方法集成的泛化实验。
- **消融较充分**：验证了文本/视觉干预、最后 token/全部 token 位置等组合，说明视觉全 token 干预与文本最后 token 干预的互补性。
- **公平性**：作者称使用相同评估数据与设置复现所有 baseline，并统一 prompt、temperature 等；但未报告多次运行的方差、显著性检验或置信区间。
- **客观性注意点**：
  - MMHal-Bench 使用 GPT-5 评分，存在评委模型偏差风险；
  - 部分基准只报告平均或子集结果，完整表在附录；
  - 超参数通过网格搜索确定，需关注不同数据集上的调参公平性；
  - 跨模型泛化仅限 KV 维度相同的 LLaVA-1.5 与 Qwen-VL-Chat。

## 6. 主要结论与发现

- PTI 在多个对象幻觉与综合基准上显著降低幻觉，整体优于 VTI、VISTA、PAI、VCD、OPERA 等训练-free 方法。
- 在 CHAIR 上，PTI 在多数模型与解码策略下取得最佳或接近最佳结果；例如 LLaVA-1.5 Greedy 下 CHAIR S 从 47.4 降至 15.4，CHAIR I 从 13.7 降至 5.4。
- PTI 对解码策略具有泛化性，在 Greedy、Beam Search、Nucleus Sampling 下均有效。
- PTI 与解码阶段方法正交，可与 PAI、VISTA 即插即用集成并带来额外提升。
- 消融表明：
  - **视觉干预是降低幻觉的关键**；
  - 文本最后 token 的精确干预可补充视觉概念并恢复 F1；
  - 视觉全 token 干预效果优于仅局部位置。
- 可解释性分析表明：
  - Value 干预中，“对象 vs 背景”的最大对比优于随机掩码对比；
  - Key 干预可缓解生成过程中对视觉 token 注意力的衰减，并增强对象级局部注意力。
- 跨模型方向迁移有一定正收益，说明对象相关表征具有一定通用性，但提升幅度有限。

## 7. 优点

- **干预时机创新**：从解码阶段前移到预填充阶段，针对错误累积源头，思路清晰。
- **模态与键值解耦**：分别提取视觉/文本方向，并分别干预 Key 与 Value，细粒度更强。
- **对比样本设计合理**：视觉采用对象/背景分割对比，文本采用 anchor/non-anchor 对比，信号针对性较强。
- **即插即用、免训练**：不修改模型参数，仅在 prefill 时修改一次 KV cache，推理开销较小。
- **实验覆盖较广**：多模型、多解码策略、多基准，并包含消融、可解释性和集成实验。
- **正交性强**：与现有解码阶段方法互补，可叠加使用。

## 8. 不足与局限

- **依赖 MSCOCO 分割与 caption**：方向提取依赖对象掩码和 anchor 词抽取，迁移到其他领域或缺乏精细标注的数据时可能受限。
- **跨模型泛化有限**：仅验证了 KV 维度相同的两个模型之间的迁移，未覆盖更多架构或不同维度模型。
- **超参数敏感性**：\(\lambda\) 需网格搜索，不同数据集/模型的最优强度可能不同，实际部署需调参。
- **算力与延迟报告不足**：正文未给出 GPU 型号、数量、训练/提取时长；虽称开销小，但缺少完整效率量化。
- **评估偏差风险**：MMHal-Bench 依赖 GPT-5 评分；部分基准子集结果不完整；未报告方差与显著性检验。
- **部分结果并非全面领先**：在个别模型/子集上提升有限，甚至某些子项不如 VISTA；跨模型迁移增益较小。
- **应用范围限制**：主要针对图像-文本对象幻觉，未充分覆盖视频、多图、长上下文、开放域推理等场景；安全性与伦理影响讨论较少。

（完）

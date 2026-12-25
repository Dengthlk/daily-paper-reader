---
title: Cross-Modal Attention Calibration for LVLM Hallucination Mitigation
title_zh: 面向LVLM幻觉缓解的跨模态注意力校准
authors: "Li, Jiaming, Zhang, Jiacheng, Jie, Zequn, Ma, Lin, Li, Ming, Luo, Xiaonan, Li, Guanbin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Cross-Modal_Attention_Calibration_for_LVLM_Hallucination_Mitigation_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 校准LVLM内部跨模态注意力路由以缓解幻觉
tldr: 大型视觉语言模型在复杂生成任务中仍会产生与图像不一致的幻觉，现有对比解码等推理时干预主要针对语言先验过度依赖，却忽略了位置偏置与虚假跨模态关联造成的幻觉。本文提出免训练的跨模态注意力校准方法CMAC，并设计模态间解码模块校准注意力分配，以抑制不合理的跨模态信息流动。实验表明该方法在不额外训练的情况下有效缓解幻觉、增强视觉与语言的一致性，为跨模态路由分析提供实用工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-cross-modal-attention-calibration-for-lvlm-hallucination-mitigation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 785, \"height\": 548}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-cross-modal-attention-calibration-for-lvlm-hallucination-mitigation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 765, \"height\": 610}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-cross-modal-attention-calibration-for-lvlm-hallucination-mitigation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 742, \"height\": 609}]"
motivation: 现有推理时干预方法主要缓解语言先验依赖，却忽略了位置偏置与虚假跨模态关联导致的幻觉。
method: 提出免训练的跨模态注意力校准CMAC，设计模态间解码模块校准注意力分布并抑制虚假跨模态关联。
result: 在不额外训练的情况下有效缓解LVLM幻觉，减少语言先验过度依赖并提升视觉-语言一致性。
conclusion: 从跨模态注意力路由与融合的角度提升LVLM视觉忠实度，为模态间信息流分析提供工具。
---

## Abstract
Large vision-language models (LVLMs) have shown remarkable capabilities in visual-language understanding. Despite their success, LVLMs still suffer from generating hallucinations in complex generation tasks, leading to inconsistencies between visual inputs and generated content. To address this issue, some approaches have introduced inference-time interventions, such as contrastive decoding, to reduce overreliance on language priors. However, these approaches overlook hallucinations stemming from position bias and spurious inter-modality correlations. In this paper, we propose a Cross-Modal Attention Calibration (CMAC) method to mitigate hallucinations in LVLMs in a training-free manner. In this method, we design an Inter-Modality Decoding (IMD) module to alleviate hallucination by a novel contrastive decoding mechanism. IMD masks the value vectors associated with significant cross-modal attention weights as distortion, which addresses both uni-modality overreliance and misleading inter-modality correlations. Additionally, a Cross-Modal Position Calibration (CMPC) module shrinks the position gap of image tokens, alleviating the position bias in cross-modal attention. Experimental results on diverse hallucination benchmarks validate the superiority of our method over existing state-of-the-art techniques in reducing hallucinations for LVLM. Our code will be available.

---

## 论文详细总结（自动生成）

# 论文总结：Cross-Modal Attention Calibration for LVLM Hallucination Mitigation（CMAC）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）在图像描述、视觉问答等任务上表现突出，但在复杂生成任务中仍会产生“幻觉”，即生成文本语义连贯却与图像内容不一致。
- **现有方法局限**：以对比解码（Contrastive Decoding, CD）为代表的推理时干预方法，主要通过扰动视觉或文本输入来抑制模型对语言先验的过度依赖；但论文指出其忽略了两类重要幻觉来源：
  1. **虚假跨模态关联**：模型从大规模数据中学习到表面共现关系（如“食物—餐桌”），即使图像中不存在某对象，也会因相关对象出现而触发幻觉。
  2. **位置偏置**：由于 RoPE 等位置编码机制，语言解码器在自回归生成时更容易关注图像 token 序列的后部，忽略前部视觉内容，导致幻觉在图像 token 前部更频繁。
- **整体含义**：论文提出一种**免训练**的跨模态注意力校准框架 CMAC，通过在推理阶段对跨模态注意力进行细粒度干预，同时缓解单模态过度依赖、虚假跨模态关联和位置偏置，从而提升 LVLM 的视觉忠实度。

## 2. 方法论

### 核心思想
- 不采用全局扰动图像或文本的方式，而是在**注意力层面**选择性地扭曲跨模态注意力，构造更精细的“幻觉倾向分布”，再通过对比解码抑制幻觉。
- 框架包含两个模块：
  - **Inter-Modality Decoding（IMD）**：处理虚假跨模态关联与单模态过度依赖。
  - **Cross-Modal Position Calibration（CMPC）**：缓解跨模态注意力中的位置偏置。

### 关键技术细节
- **IMD：模态间对比解码**
  - 从注意力 logits 中提取跨模态段，即后续文本 token 对图像 token 的注意力权重。
  - 以该跨模态注意力段的均值为阈值，生成二值掩码：高于均值的“显著跨模态注意力”被标记。
  - 将掩码扩展为全局注意力掩码，仅作用于跨模态段。
  - 对显著跨模态注意力对应的 value 向量进行扭曲：用 value 向量在维度上的均值替换原 value；其余注意力位置保持不变。
  - 注意力输出变为“被掩码的高注意力位置使用均值 value，其余位置使用原 value”的加权组合。
  - 分别计算原始输入和扭曲输入的 logits，最终使用对比解码公式：  
    `softmax((1+α)·原始logits − α·扭曲logits)`。
  - 其直觉是：高注意力跨模态关联被削弱后，扭曲分布会放大由虚假关联和语言先验导致的幻觉，从而在对比中被惩罚。

- **CMPC：跨模态位置校准**
  - 对输入 token 的位置索引进行重标定：保持系统提示和文本 token 的全局位置关系，但**压缩图像 token 的位置索引间隔**（用缩放因子 γ 缩小图像 token 之间的位置差）。
  - 用校准后的位置索引重新计算 RoPE 和注意力 logits，并用其替换原注意力 logits 中的跨模态段，再用于后续掩码和对比解码。
  - 目的是减少图像 token 因位置索引差距过大而产生的“后部偏好”，让模型更依据图像内容而非 token 位置进行跨模态注意。

- **推理流程**：原始前向得到原始分布；通过 IMD 构造扭曲分布；CMPC 同时作用于原始和扭曲估计中的跨模态注意力；最后进行对比解码生成 token。论文强调该方法无需额外训练。

## 3. 实验设计

- **数据集 / Benchmark**
  - **POPE**：评估对象存在性幻觉的二分类 VQA 基准，覆盖 MS-COCO、AOKVQA、GQA，以及 Random、Popular、Adversarial 三种负采样策略；每子集 500 张图像、每图 6 个问题；指标为 Accuracy 和 F1。
  - **CHAIR**：评估图像描述中的幻觉，使用 MS-COCO 验证集随机 500 张图像；指标包括 CHAIR_i、CHAIR_s、Recall、F1。
  - **MME**：综合 LVLM 评测基准，报告 MME 幻觉子集（object existence、count、position、color 四个子任务）及 MME 全集 14 个子任务结果。

- **模型**
  - LLaVA-1.5、InstructBLIP、Qwen-VL；三者均使用 Vicuna 7B 作为语言模型。

- **对比方法**
  - 标准解码 Baseline；
  - VCD；
  - ICD；
  - OPERA；
  - PAI。

- **实现设置**
  - 超参数：γ=2，α=3，top-p=1；其他超参数与 VCD 保持一致。
  - 在 POPE 和 CHAIR 上同时报告 greedy 与 nucleus sampling 设置；MME 主要报告 nucleus sampling 结果（4 次运行平均）。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、数量、训练时长或推理耗时。
- 方法本身是**免训练**的推理时干预，因此不涉及额外训练算力；但论文未报告推理阶段的显存、延迟或计算开销。
- 论文声称由于视觉部分的注意力过程基本保持不变，K/V 和注意力权重可直接复用，因此推理速度可能快于部分对比解码方法，但未给出具体效率数据。

## 5. 实验数量与充分性

- **实验规模**：
  - POPE：3 个模型 × 2 种采样设置 × 3 种负采样策略 × Acc/F1，另在补充材料中报告 POPE 子集结果。
  - CHAIR：3 个模型 × 2 种采样设置，报告 CHAIR_i、CHAIR_s、Recall、F1。
  - MME：3 个模型在幻觉子集上的结果，以及 LLaVA-1.5 在 MME 全集 14 个子任务上的结果。
  - 消融实验：IMD/CMPC 模块消融（表4）、不同扭曲方式消融（表5）。
  - 分析实验：虚假跨模态共现分析（图5）、位置偏置分析（表6）。
- **充分性评价**：
  - 覆盖多个主流幻觉 benchmark、三种 LVLM、多种采样策略和多种幻觉类型，整体较充分。
  - 消融实验能够支撑两个模块各自的有效性，并比较了注意力掩码、value 加噪、value 均值掩码等不同扭曲策略。
  - 但实验主要集中在 7B 级模型和对象/属性幻觉，未覆盖更大规模模型、更多架构、视频/多图/多轮对话等场景。
- **公平性评价**：
  - 与 VCD、ICD、PAI 等在同一模型和评测设置下比较，部分结果来自官方代码或复现，整体较公平。
  - 但 OPERA 在 greedy 设置下缺少结果；部分方法结果来自论文或复现，可能存在实现差异。
  - 超参数固定为 γ=2、α=3，未报告逐模型调参或敏感性分析，可能影响公平性判断。

## 6. 主要结论与发现

- CMAC

在多个幻觉评测基准上总体优于标准解码及 VCD、ICD、OPERA、PAI 等对比方法，表明细粒度跨模态注意力校准对缓解 LVLM 幻觉具有稳定效果。
- 消融实验显示，IMD 与 CMPC 两个模块均有独立贡献，二者结合效果最佳；其中 IMD 主要针对虚假跨模态关联与单模态语言先验，CMPC 主要缓解图像 token 位置偏置。
- 不同扭曲策略的比较表明，基于跨模态注意力均值生成掩码并对高注意力位置的 value 做均值替换，优于简单的注意力掩码、value 加噪等策略，说明“选择性削弱显著跨模态关联”是关键。
- 分析实验支持论文的核心动机：虚假跨模态共现和图像 token 位置偏置确实与幻觉相关；CMAC 能够降低模型对图像 token 后部的过度偏好，使跨模态注意力更均衡。
- 方法具有免训练、即插即用的特点，可应用于不同 LVLM 架构和采样策略，具有一定通用性。

## 7. 局限性与潜在问题

- **超参数敏感性不足**：论文将 γ=2、α=3 作为固定设置，未系统报告不同模型、数据集上的参数敏感性；对比解码类方法对 α 通常较敏感，固定参数可能影响结论的稳健性与公平性。
- **模型与场景覆盖有限**：实验主要集中于 7B 级、以 Vicuna 为语言解码器的 LVLM，未覆盖更大规模模型、不同语言模型架构、视频/多图输入、多轮对话等更复杂场景。
- **幻觉类型覆盖有限**：评测以对象存在性、图像描述和 MME 幻觉子集为主，对关系幻觉、属性幻觉、计数幻觉、因果/逻辑幻觉等复杂类型的覆盖仍有限；MME 全集结果主要报告 LLaVA-1.5，其他模型覆盖不足。
- **效率与开销报告缺失**：论文未报告 GPU 型号、推理延迟、显存占用和额外前向开销；虽然方法声称可复用部分视觉 K/V 与注意力权重，但实际效率优势缺少量化证据。
- **公平性细节不充分**：部分对比方法结果来自原论文或复现，OPERA 在 greedy 设置下缺少结果，不同方法的实现细节和超参数调优程度可能不完全一致。
- **方法假设的稳健性**：IMD 依赖“跨模态注意力均值掩码”识别显著关联，CMPC 依赖位置索引重标定；不同层、不同注意力头、不同输入长度下的稳健性，以及是否可能误伤真实视觉证据，论文讨论仍不充分。
- **伦理与安全讨论不足**：方法旨在缓解幻觉但并不能消除幻觉，也可能引入新的偏差或改变模型输出分布；论文未讨论部署风险、偏见传播和人工评估等问题。

## 8. 总体评价与启示

- **贡献定位**：论文将 LVLM 幻觉来源进一步细化为“虚假跨模态关联”和“跨模态位置偏置”，并据此提出注意力级、免训练的 CMAC 框架，问题动机清晰，方法设计与动机对应较强。
- **方法价值**：CMAC 不依赖全局扰动图像或文本，而是在跨模态注意力层面进行选择性干预，为推理时幻觉缓解提供了更细粒度的技术路线；IMD 与 CMPC 的组合具有较好的可解释性和可移植性。
- **实验评价**：实验覆盖 POPE、CHAIR、MME 三个主流基准和三种 LVLM，包含模块消融、扭曲策略消融及动机分析，整体较系统；但模型规模、幻觉类型、效率报告和超参数敏感性仍有补强空间。
- **研究启示**：后续工作可进一步探索跨模态注意力结构先验、位置编码对视觉 token 注意分布的影响，以及更标准化的效率评测和更广泛的多模态任务验证；同时应加强人工评估、偏差与安全分析，以推动方法走向实际部署。

（完）

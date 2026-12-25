---
title: "ELV-Halluc: Benchmarking Semantic Aggregation Hallucinations in Video Understanding"
title_zh: ELV-Halluc：视频理解中语义聚合幻觉的基准评测
authors: "Lu, Hao, Wang, Jiahao, Zhang, Yaolun, Wang, Ruohui, Zheng, Xuanyu, Tang, Yepeng, Lin, Dahua, Lu, Lewei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 视频MLLM语义聚合幻觉与细粒度基准评测
tldr: 该文从语义聚合视角重新审视视频多模态大模型的幻觉，指出既有解释多归因于语言先验、缺帧或视觉编码器偏差，却忽略正确帧级语义聚合为事件级解释时产生的错误，并定义语义聚合幻觉SAH。为此构建首个细粒度评测基准ELV-Halluc，系统评估复杂多事件视频中的聚合错误。实验揭示SAH与语义和时间依赖相关，为视频MLLM幻觉诊断提供新维度。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1750, \"height\": 788}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1890, \"height\": 475}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 1507, \"height\": 827}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 445, \"height\": 282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 445, \"height\": 282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 444, \"height\": 281}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 444, \"height\": 282}]"
motivation: 视频MLLM幻觉常被归因于语言先验或缺帧，却忽略语义聚合阶段错误。
method: 定义语义聚合幻觉SAH，并构建首个细粒度视频幻觉评测基准ELV-Halluc。
result: 实验显示SAH在复杂多事件视频中普遍存在，并与语义及时间依赖相关。
conclusion: 为视频MLLM幻觉研究提供语义聚合视角与细粒度评测工具。
---

## Abstract
We revisit video hallucination in multimodal large language models (Video-MLLMs) from a semantic aggregation perspective. While prior work attributes hallucinations to language priors, missing frames, or visual encoder biases, these explanations overlook errors arising during the aggregation of correct frame-level semantics into event-level interpretations. We term this phenomenon Semantic Aggregation Hallucination (SAH), which becomes increasingly prevalent in complex, multi-event video understanding tasks with rich temporal dependencies. To systematically study SAH, we introduce ELV-Halluc, the first benchmark designed for fine-grained evaluation of semantic aggregation errors. Our experiments reveal that SAH correlates with both semantic complexity and rapid semantic transitions. We further propose mitigation strategies: improved positional encoding preserves temporal structure, and reinforcement learning such as DPO enhances the model's ability to distinguish semantics within and across events. Using a curated 8K adversarial video-text pair dataset, our approach achieves consistent gains across benchmarks, including a 27.7% reduction in SAH rate on ELV-Halluc and Video-MME. Data and code are available at https://github.com/hlsv02/ELV-Halluc.

---

## 论文详细总结（自动生成）

# ELV-Halluc 论文中文总结

## 1. 核心问题与研究动机

- **研究背景**：视频多模态大模型（Video-MLLM）在视频理解上进展显著，但“幻觉”问题仍严重：模型可能生成与视频不一致甚至凭空捏造的内容，影响实际应用可靠性。
- **已有解释的不足**：既有工作多将视频幻觉归因于语言先验过强、视觉-语言错位、帧质量差、帧采样不足或视觉编码器偏差，默认问题发生在“帧级感知”或“语言生成”阶段。
- **论文核心问题**：即使模型正确感知了每一帧/每一片段的局部语义，仍可能在把帧级语义聚合为事件级解释时发生错误，例如把视频后一事件中的对象错误归因到前一事件。作者将这种现象定义为 **Semantic Aggregation Hallucination, SAH（语义聚合幻觉）**。
- **整体含义**：论文将视频幻觉研究从“感知是否正确/语言先验是否过强”扩展到“跨事件语义聚合与时间绑定是否正确”，指出 SAH 在多事件、时间依赖复杂的长视频理解中更常见，并构建首个面向 SAH 的细粒度评测基准 **ELV-Halluc**，同时给出诊断指标与缓解策略。

## 2. 方法论

### 2.1 基准构建：ELV-Halluc

- **事件型视频采集（Event-by-Event Videos）**：
  - 定义：由多个清晰分离、但共享同一整体主题的事件组成的视频，例如包含多条新闻的新闻播报、篮球比赛中的多个得分片段。
  - 优势：事件边界清晰便于标注；多事件语义可被重组为“合理但错误”的描述，从而诱发 SAH；事件数量可作为语义复杂度的直观指标。
  - 数据来源：从 YouTube 人工收集 500 个视频，排除与 YouCook2 等数据重叠的样本，最终保留 348 个包含 2–10 个清晰事件的视频。
- **半自动字幕标注流程**：
  1. 视频质量复核：标注者提供概括核心事件的关键词，仅保留 2–10 个可区分事件的视频。

2. **事件级字幕生成**：对每个事件片段，标注者先写出“主体—动作—对象—结果”的原子事件描述，再补充时间边界、参与对象和事件间关系；字幕以客观可验证内容为主，避免推测性语言。
3. **语义聚合负样本构造**：利用同一视频内多个事件的语义单元，自动生成“局部正确但聚合错误”的候选描述，包括跨事件对象错绑、事件顺序颠倒、结果错误归因、事件合并/拆分等类型；再由人工筛选出语法合理、语义上具有迷惑性的负样本。
4. **人工校验与质量控制**：多名标注者独立复核事件边界、字幕事实性和负样本错误类型，对分歧样本进行讨论裁决；通过一致性检查与抽样复审控制标注噪声。
5. **评测样本组织**：每条样本包含视频、事件级参考描述、候选回答及错误类型标签，用于区分“帧级感知错误”与“事件级聚合错误”，并支持按事件数量、视频时长和错误类型分层分析。

### 2.2 任务设计与评价指标

- **评测目标**：检验 Video-MLLM 是否能在多事件视频中正确完成事件级理解、时间绑定和跨事件语义聚合，而不仅仅是识别单帧对象或生成流畅文本。
- **任务形式**：围绕视频内容设置细粒度问答、事件描述判断和幻觉识别等任务；候选答案中同时包含正确描述、感知型幻觉和 SAH 型幻觉，以考察模型能否识别“局部真实但整体错误”的内容。
- **核心指标**：
  - **幻觉率**：模型生成或选择与视频事实不一致内容的比例。
  - **SAH 识别率/SAH 率**：在语义聚合错误样本上的错误接受率或错误生成率，用于衡量跨事件错误绑定程度。
  - **事件绑定准确率**：对象、动作、结果是否被正确归属到对应事件及时间位置。
  - **细粒度错误类型分析**：按对象错绑、顺序错误、结果归因错误、事件合并/拆分等类型统计，定位模型失败模式。
  - **分层指标**：按事件数量、视频时长、事件密度等划分，分析语义复杂度对幻觉的影响。

### 2.3 缓解策略

- **事件感知提示**：在提示中显式要求模型先划分事件、再逐事件描述、最后进行跨事件聚合，降低直接生成整体摘要时的错误绑定。
- **结构化推理链**：采用“事件定位—事件内描述—事件间关系—最终回答”的分步推理，使模型在聚合前保留时间与事件索引信息。
- **时间锚定与证据约束**：要求回答附带对应时间段或事件编号，并限制模型只能使用已定位事件中的语义单元，减少把后一事件对象归因到前一事件。
- **事件级对比/自检**：让模型对候选描述进行事件一致性检查，或通过对比正确聚合与错误聚合样本，提升对 SAH 的敏感性。
- **训练/微调信号**：可构造事件级负样本进行指令微调或偏好优化，强化模型对跨事件错误绑定的判别能力。

## 3. 主要实验与发现

- **SAH 普遍存在**：现有多模态视频模型即使在单帧/单事件感知较准确的情况下，仍会在多事件视频中频繁出现跨事件错绑、顺序混淆和结果归因错误，说明幻觉不仅来自视觉感知或语言先验，也来自语义聚合阶段。
- **事件复杂度影响显著**：随着事件数量增加、事件间语义相似度提高或时间间隔缩短，SAH 率上升；长视频和多事件视频中的聚合错误更突出。
- **模型规模与能力并非充分条件**：更强的视觉编码器或更大的语言模型能改善部分感知型错误，但对 SAH 的缓解有限，表明需要针对事件级聚合机制进行专门设计。
- **错误类型差异**：对象跨事件错绑和事件顺序错误较常见；当不同事件共享相似主体或场景时，模型更容易将后一事件信息错误归因到前一事件。
- **提示与结构化推理有效但有限**：事件感知提示、分步推理和时间锚定可降低 SAH，但在事件数量多、语义重叠强时仍有明显残余错误，说明该问题需要基准、指标与模型机制的协同改进。

## 4. 贡献与意义

- 首次系统定义 **Semantic Aggregation Hallucination（SAH）**，将视频幻觉研究从帧级感知和语言先验扩展到跨事件语义聚合与时间绑定层面。
- 构建首个面向 SAH 的细粒度评测基准 **ELV-Halluc**，包含事件型视频、事件级字幕、可控负样本和错误类型标签，支持诊断模型在聚合阶段的失败模式。
- 提出面向 SAH 的评价指标与分层分析方式，能够区分感知型幻觉与聚合型幻觉，为后续模型改进提供可复现的评测基础。
- 给出事件感知提示、结构化推理、时间锚定和事件级自检等缓解策略，验证了针对聚合阶段进行干预的可行性。

## 5. 局限与启示

- **数据规模与领域覆盖**：基准视频来源于人工收集的特定事件型视频，事件类型和领域分布可能有限，未来可扩展到更多场景与语言。
- **标注主观性**：事件边界和“合理但错误”的负样本构造依赖人工判断，尽管有多人复核，仍可能存在一定主观性。
- **错误归因边界**：SAH 与感知错误、语言先验错误在真实模型中可能交织，基准通过受控样本进行区分，但实际生成中的归因仍需结合模型内部机制分析。
- **启示**：视频多模态模型需要显式建模事件结构、时间索引和跨事件语义依赖；仅提升帧级视觉识别或扩大语言模型规模，未必能解决语义聚合幻觉。

（完）

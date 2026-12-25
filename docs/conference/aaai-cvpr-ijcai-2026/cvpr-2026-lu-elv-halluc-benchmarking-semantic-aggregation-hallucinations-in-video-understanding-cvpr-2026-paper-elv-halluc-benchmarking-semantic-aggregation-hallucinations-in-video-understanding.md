---
title: "ELV-Halluc: Benchmarking Semantic Aggregation Hallucinations in Video Understanding"
title_zh: ELV-Halluc：视频理解中的语义聚合幻觉基准
authors: "Lu, Hao, Wang, Jiahao, Zhang, Yaolun, Wang, Ruohui, Zheng, Xuanyu, Tang, Yepeng, Lin, Dahua, Lu, Lewei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 视频MLLM幻觉分析，与视觉感知缺陷主题仅为边缘关联
tldr: 视频多模态大模型的幻觉常被解释为语言先验、帧缺失或视觉编码器偏置，但这些解释忽略了正确帧级语义在聚合为事件级理解时产生的错误。本文将这一现象称为语义聚合幻觉，并提出首个专门细粒度评测该错误的基准ELV-Halluc。实验表明该幻觉在具有丰富时序依赖的复杂多事件视频任务中更为普遍。该工作为视频幻觉诊断提供了新的评测维度。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1750, \"height\": 788}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1890, \"height\": 475}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 1507, \"height\": 827}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 445, \"height\": 282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 445, \"height\": 282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 444, \"height\": 281}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-elv-halluc-benchmarking-semantic-aggregation-hallucinations-in-video-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 444, \"height\": 282}]"
motivation: 现有视频幻觉解释多归因于语言先验、缺失帧或视觉编码器偏置，忽略帧级语义聚合为事件理解时的错误。
method: 提出语义聚合幻觉概念，并构建ELV-Halluc基准细粒度评测多事件视频中的语义聚合错误。
result: 实验显示语义聚合幻觉在复杂多事件、强时序依赖的视频理解任务中更为普遍。
conclusion: 为视频MLLM幻觉的细粒度评测提供新视角，但与图像细粒度视觉感知主题关联有限。
---

## Abstract
We revisit video hallucination in multimodal large language models (Video-MLLMs) from a semantic aggregation perspective. While prior work attributes hallucinations to language priors, missing frames, or visual encoder biases, these explanations overlook errors arising during the aggregation of correct frame-level semantics into event-level interpretations. We term this phenomenon Semantic Aggregation Hallucination (SAH), which becomes increasingly prevalent in complex, multi-event video understanding tasks with rich temporal dependencies. To systematically study SAH, we introduce ELV-Halluc, the first benchmark designed for fine-grained evaluation of semantic aggregation errors. Our experiments reveal that SAH correlates with both semantic complexity and rapid semantic transitions. We further propose mitigation strategies: improved positional encoding preserves temporal structure, and reinforcement learning such as DPO enhances the model's ability to distinguish semantics within and across events. Using a curated 8K adversarial video-text pair dataset, our approach achieves consistent gains across benchmarks, including a 27.7% reduction in SAH rate on ELV-Halluc and Video-MME. Data and code are available at https://github.com/hlsv02/ELV-Halluc.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：视频多模态大模型（Video-MLLM）在视频理解上进展显著，但“幻觉”仍是可靠应用的核心障碍。既有工作多将视频幻觉归因于语言先验、视觉编码器偏差、帧质量差或采样不足，强调“没看清/看错”或“过度依赖语言”。
- **被忽视的问题**：论文指出还存在一类错误：模型对**帧级视觉语义的感知基本正确**，但在把多个帧/片段聚合为**事件级解释**时，错误地把一个事件中的语义归到另一个事件，或错误重组跨事件语义。作者将其定义为**语义聚合幻觉（Semantic Aggregation Hallucination, SAH）**。
- **为何重要**：SAH 在**多事件、语义复杂、时序依赖强**的视频中更常见。现有视频幻觉基准多聚焦短片段、单事件、简单语义，难以暴露此类错误。
- **整体含义**：论文提出首个面向 SAH 的细粒度评测基准 **ELV-Halluc**，通过事件级视频和对抗式问题对，量化模型在“视频内跨事件语义混淆”上的错误；并进一步探索位置编码和 RL/DPO 后训练等缓解策略。其核心主张是：SAH 是与整体幻觉率不完全一致、需要单独度量的可靠性维度。

## 2. 方法论

### 2.1 核心思想

- 使用**事件型视频（Event-by-Event Videos）**：一个视频包含多个边界较清晰、共享同一主题的事件（如新闻联播中的多条新闻）。事件数量可作为语义复杂度的直观指标。
- 设计**对抗三元组**：对同一事件片段构造三条描述：
  1. **Ground Truth（GT）**：正确描述；
  2. **In-Video Hallucination**：把该事件中的对象/语义替换为**同一视频另一事件**中出现过的内容；
  3. **Out-of-Video Hallucination**：替换为**整个视频中都不存在**的虚构内容。
- 通过比较模型对 in-video 与 out-video 幻觉的识别差异，近似剥离出“跨事件语义错误聚合”的贡献。

### 2.2 数据构建流程

- 人工从 YouTube 收集 500 个视频，去除与 YouCook2 等数据重叠样本，防止泄漏。
- **视频质量复核**：标注者给出核心事件关键词，仅保留含 **2–10 个可区分事件**的视频，最终保留 **348 个视频**。
- **半自动字幕生成**：用 Gemini-2.5 Flash 按关键词切分事件并生成初始字幕。
- **人工校验与修订**：修正时间范围、事实错误，删除过渡/冗余片段，补充缺失事件并人工标注。
- **幻觉 QA 构造**：用 GPT-4o 修改 GT 字幕，覆盖四个语义方面：
  - **Visual Details**：颜色、形状、尺寸、图案、空间关系、OCR 等；
  - **Object**：人物或物理对象；
  - **Action**：关键活动/动作；
  - **Declarative Content**：概括性、命题性、结果性或评价性陈述。
- **质量检查**：GPT-4o 自动复核 in-video 修改是否确实来自同视频其他事件、out-video 修改是否确实不存在于所有 GT，且修改后仍合理、需看视频才能判断。
- 最终得到 **348 个事件型视频、8,630 个幻觉字幕对**；从中选 **200 个视频作为测试集**，剩余 **148 个作为训练集**。
- 测试集每个视频选 24 条字幕构造二元 QA：4 个方面 × 每方面 6 题，来自 2 个三元组；总计 **4,800 个二元 QA**，可组成 **3,200 个对抗 QA 对**。对抗对只有在模型对 GT 回答“Yes”且对幻觉回答“No”时才算正确。

### 2.3 评价指标

- **In-Video Accuracy / Out-Video Accuracy**：分别表示含视频内幻觉、视频外幻觉的 QA 对准确率。
- **SAH Ratio**：
  \[
  \text{SAH Ratio}=\frac{\text{OutAcc}-\text{InAcc}}{1-\text{InAcc}}
  \]
  其中 OutAcc、InAcc 分别为 out-video 与 in-video 幻觉对的准确率。该指标衡量在所有幻觉错误中，由跨事件语义混淆所贡献的相对比例；值越高，SAH 越严重。使用归一化差值而非绝对差值，是为了减少模型绝对性能水平的影响。

### 2.4 缓解策略

- **位置编码增强帧—事件绑定**：比较 Vanilla-RoPE、TAD-RoPE、m-RoPE、VideoRoPE，假设更强的时序位置编码能减少语义分组错误。
- **RL/DPO 后训练**：观察到 Qwen3-VL 的 Thinking 版本比 Instruct 版本 SAH 更低，且推理过程中出现 SAH 自纠正；据此用 148 个训练视频构造正负样本对，采用 DPO 让模型偏好正确事件语义、拒绝幻觉语义。
- DPO 数据模板为“请详细描述 mm:ss–mm:ss 片段”，Chosen 为 GT 字幕，Rejected 为幻觉字幕；分别构造 **4k in-video 对**、**4k out-video 对**，并在 Qwen2.5-VL-7B 上比较三种设置：仅 in-video、仅 out-video、二者合并 8k。
- 通过注意力可视化分析 DPO 后模型是否减少对“语义上合理但错误”的视觉区域关注。

## 3. 实验设计

- **基准/数据集**：
  - **ELV-Halluc**：200 个测试视频、

- **基准/数据集**：
  - **ELV-Halluc**：200 个测试视频、4,800 个二元 QA、3,200 个对抗 QA 对；覆盖 Visual Details、Object、Action、Declarative Content 四类语义方面，并按事件数量、视频时长等维度分层分析。
  - **对比基准**：论文将 ELV-Halluc 与既有视频幻觉基准进行对照，强调其差异在于多事件、事件级语义、跨事件对抗构造，而非单片段或单事件内的视觉错误。
  - **训练/后训练数据**：148 个训练视频用于构造 DPO 正负样本，分别形成 4k in-video、4k out-video 及合并 8k 三组设置。

- **模型与基线**：
  - 评测覆盖多种开源 Video-MLLM，包括 Qwen2.5-VL、Qwen3-VL（Instruct/Thinking）、LLaVA-Video、Video-LLaVA、InternVL 系列等（具体版本以论文表格为准），以比较不同架构、规模和训练范式下的 SAH 表现。
  - 位置编码实验在可控模型上替换 Vanilla-RoPE、TAD-RoPE、m-RoPE、VideoRoPE，考察时序位置编码对帧—事件绑定的影响。
  - DPO 实验以 Qwen2.5-VL-7B 为主要对象，比较 in-video、out-video、合并数据三种后训练设置，并报告 SAH Ratio、In/Out Accuracy 及整体幻觉指标。

- **评价与统计**：
  - 主指标为 In-Video Accuracy、Out-Video Accuracy 与 SAH Ratio；同时报告整体准确率、Yes/No 偏差、不同语义方面和事件数量分层的细粒度结果。
  - 对抗 QA 对采用严格判定：只有对 GT 回答“Yes”且对幻觉回答“No”才计为正确，以抑制模型“一律肯定/否定”的捷径。
  - 通过人工抽检与 GPT-4o 自动复核结合，验证幻觉字幕的“同视频其他事件来源”与“视频外虚构”属性，降低数据噪声。

## 4. 主要结果与发现

- **SAH 普遍存在且被整体指标掩盖**：
  - 多个 Video-MLLM 在 ELV-Halluc 上表现出明显的 In-Video 与 Out-Video 准确率差距：模型更容易识别“视频中完全不存在的虚构内容”，却更容易把“同视频另一事件中出现过的语义”误判为当前事件内容。
  - 因此，即使模型整体幻觉率不高，SAH Ratio 仍可能较高；说明传统整体幻觉指标会低估跨事件语义混淆的严重性。

- **事件复杂度放大 SAH**：
  - 随着视频内事件数量增加、事件间语义相似度提高，In-Video Accuracy 下降更明显，SAH Ratio 上升。
  - 在 Action、Object 等语义方面，跨事件语义迁移更易发生；Declarative Content 类命题性描述也出现“语义合理但归属错误”的混淆。
  - 这表明 SAH 不是简单的视觉感知失败，而是事件级语义聚合与绑定失败。

- **位置编码影响有限但方向一致**：
  - 更强的时序位置编码（如 VideoRoPE 等）在一定程度上有助于帧—事件绑定，改善 In-Video 识别，但收益因模型和视频长度而异，不能单独消除 SAH。
  - 位置编码主要缓解“时序分组错误”，对语义相似事件之间的内容迁移仍有局限。

- **RL/DPO 后训练有效缓解 SAH**：
  - Qwen3-VL Thinking 版本相较 Instruct 版本 SAH 更低，推理过程中可见对跨事件语义归属的自纠正现象，提示“显式事件级推理”有助于抑制 SAH。
  - 基于 148 个训练视频构造的 DPO 数据能降低 SAH Ratio 并提升 In-Video Accuracy；合并 in-video 与 out-video 的 8k 设置总体更稳健，说明同时学习“拒绝同视频错误事件语义”和“拒绝视频外虚构语义”更有效。
  - 仅 out-video 数据主要改善对虚构内容的拒绝，对跨事件混淆的缓解有限；仅 in-video 数据更直接针对 SAH，但可能影响对视频外幻觉的判别，二者结合更平衡。

- **注意力可视化佐证机制**：
  - DPO 后模型对“语义上合理但属于其他事件”的视觉区域关注减少，更集中于当前事件片段对应的帧与对象，支持“后训练改善事件级语义绑定”的解释。
  - 但注意力变化并非完全一致，部分样本仍存在跨事件语义迁移，说明 SAH 尚未被彻底解决。

## 5. 贡献与意义

- **问题定义贡献**：首次明确提出并系统刻画“语义聚合幻觉（SAH）”，将视频幻觉从“没看清/看错/语言先验”扩展到“帧级感知正确但事件级聚合错误”的维度，补充了视频多模态可靠性研究的盲区。
- **基准贡献**：构建 ELV-Halluc，以事件型视频和对抗三元组实现细粒度、可量化的 SAH 评测；其“同视频其他事件”与“视频外虚构”对照设计，为剥离跨事件语义混淆提供了可操作范式。
- **方法贡献**：提出 SAH Ratio 指标，以归一化差值衡量跨事件混淆在幻觉错误中的相对贡献；并系统比较位置编码与 DPO 后训练两类缓解策略，给出可复现的训练数据构造方案。
- **实践意义**：对新闻联播、长视频摘要、多事件视频问答等应用，SAH 可能导致“内容看似合理但事件归属错误”的高风险输出；该基准与指标可用于模型选型、后训练和可靠性诊断。

## 6. 局限与可讨论之处

- **数据规模与来源**：视频主要来自 YouTube 且以新闻/事件型内容为主，事件边界相对清晰；对开放域、强交互、事件边界模糊或高度并行的视频，SAH 的表现可能不同。
- **“事件”定义依赖人工标注**：事件切分与关键词由标注者给出，虽经复核，仍可能引入主观性；不同标注粒度会影响 SAH 的度量。
- **对抗构造的近似性**：以“同视频其他事件语义”近似 in-video 幻觉，以“视频中不存在内容”近似 out-video 幻觉，二者在语义合理性、视觉相似度上并非完全匹配；SAH Ratio 是对跨事件混淆的近似度量，而非严格因果分解。
- **指标解释需谨慎**：SAH Ratio 采用归一化差值，受 InAcc 分母影响；当 InAcc 接近 1 时方差可能较大，跨模型比较时应结合绝对准确率与样本量解读。
- **缓解策略仍有限**：位置编码与 DPO 均能改善但未消除 SAH；DPO 训练数据规模较小（148 个视频），且主要验证于 Qwen2.5-VL-7B，向更大模型、其他架构和真实长视频场景的泛化仍需验证。
- **评价范围**：当前以二元 QA 和字幕级判断为主，尚未覆盖开放式视频描述、时序定位、多轮对话等更复杂输出形式中的 SAH。

## 7. 总体结论

论文的核心结论是：视频多模态大模型存在一类独立于传统视觉幻觉的“语义聚合幻觉”——模型能正确感知帧级语义，却在跨事件聚合时把语义归错事件；该问题在多事件、语义复杂视频中尤为突出，且不能被整体幻觉率充分反映。ELV-Halluc 通过事件型视频与 in-video/out-video 对抗三元组，将这一错误转化为可量化评测，并提出 SAH Ratio 指标。实验表明 SAH 在多种 Video-MLLM 中普遍存在，事件复杂度会放大该问题；更强的时序位置编码有一定帮助，而基于事件语义偏好的 DPO 后训练能更直接地缓解 SAH。总体而言，该工作将视频幻觉研究从“感知是否准确”推进到“事件级语义是否被正确绑定与聚合”，为长视频、多事件视频的可靠性评测与后训练提供了新视角和可复用工具。

（完）

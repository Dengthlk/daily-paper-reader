---
title: Fine-Grained Multi Image Object Hallucination Benchmark
title_zh: 细粒度多图物体幻觉基准
authors: "Min, Joonki, Kim, Chaeyun, Choi, Hyungwook, Kim, Yejin, Kim, Kihyun, Jo, Yohan, Lee, Joonseok"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Min_Fine-Grained_Multi_Image_Object_Hallucination_Benchmark_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 多图细粒度幻觉评测，涉及多图对比理解
tldr: 多模态大模型正被用于需要跨图像复杂推理的多图场景，但物体幻觉仍严重限制其可靠性，而现有基准多面向单图或只给出高层多图评价，无法系统诊断幻觉成因。本文提出MIOH细粒度多图物体幻觉基准，围绕存在性、计数、属性与位置四类基础任务，并设计三种多图推理模式，系统评测模型在视觉复杂度与推理需求变化下的幻觉表现。实验揭示了多图场景中幻觉触发的规律，为诊断与改进多图MLLM提供评测基础。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 3277, \"height\": 1880}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 5, \"index\": 2, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 496, \"height\": 279}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 496, \"height\": 328}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 496, \"height\": 332}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 364, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 5, \"index\": 17, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 5, \"index\": 18, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 5, \"index\": 19, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 5, \"index\": 20, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 5, \"index\": 21, \"width\": 496, \"height\": 319}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 5, \"index\": 22, \"width\": 494, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 5, \"index\": 23, \"width\": 496, \"height\": 328}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 324, \"height\": 6484}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 8, \"index\": 25, \"width\": 4168, \"height\": 2964}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 8, \"index\": 26, \"width\": 4771, \"height\": 2873}]"
motivation: 现有幻觉基准多针对单图或仅做高层多图评估，难以系统诊断视觉复杂度与推理需求如何触发幻觉。
method: 构建MIOH基准，按存在性、计数、属性与位置四类任务以及三种多图推理模式系统评测物体幻觉。
result: 该基准能够系统刻画多图场景下视觉复杂度与推理需求对物体幻觉的触发规律。
conclusion: 为多图MLLM的细粒度幻觉诊断提供可复用的系统化评测工具。
---

## Abstract
Multimodal Large Language Models (MLLMs) are increasingly deployed in multi-image scenarios requiring complex reasoning across visual contexts. However, current MLLMs remain fundamentally limited by object hallucination--generating plausible yet factually inconsistent descriptions about objects. Existing benchmarks, designed primarily for single-image settings or providing only high-level multi-image assessments, cannot systematically diagnose how visual complexity and reasoning demands trigger hallucination. To address this gap, we introduce MIOH, a fine-grained multi-image object hallucination benchmark that systematically evaluates object hallucination across four foundational tasks (existence, counting, attribute, position) through three multi-image reasoning patterns (comprehensive, comparative, selective) under three controlled adversarial pressures (visual context scale, perceptual difficulty, contextual bias). Through evaluation of 29 models, we reveal that even state-of-the-art systems like GPT-5 and Gemini-2.5-Pro exhibit distinct failure patterns across different reasoning patterns and tasks. Our evaluation reveals that hallucination stems not merely from perceptual failures but from integration-stage limitations when maintaining object representations across multiple images. MIOH provides a controlled framework for analyzing multi-image object hallucination and serves as a critical evaluation tool for developing more reliable multimodal AI systems.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：多模态大语言模型（MLLM）越来越多地用于多图输入场景，需要跨图像识别、比较、检索和整合信息；但模型仍会产生“物体幻觉”，即生成看似合理但与视觉事实不一致的物体描述。
- **核心问题**：现有多数物体幻觉基准面向单图场景，题型以二值存在性/计数为主；一般多图基准虽评估整体推理，但缺少对视觉复杂度、推理模式和物体中心任务的受控诊断，难以回答“哪些视觉条件与推理需求触发幻觉”。
- **整体含义**：论文提出 **MIOH**（细粒度多图物体幻觉基准），将多图幻觉拆解为“推理模式 × 物体任务 × 对抗压力”的诊断空间，用于区分感知失败与跨图信息整合失败，并为更可靠的多图 MLLM 提供评测工具。

## 2. 方法论：核心思想与关键技术细节

- **核心思想**：用受控基准系统交叉两类维度：
  1. **四种物体中心任务**：存在性（Existence）、计数（Counting）、属性（Attribute）、位置/空间关系（Position）。
  2. **三种多图推理模式**：
     - **综合推理（Comprehensive）**：聚合所有图像形成整体判断，如“任一图像中是否有某物体”“所有图像总计数是多少”。
     - **比较推理（Comparative）**：比较特定图像差异，如“哪张图物体更多”“图1有而图2没有的对象是什么”。
     - **选择推理（Selective）**：从候选图像中检索满足条件的特定图像，如“哪张图恰有3只斑马”。
- **问题类型设计**：将4类任务与3种推理模式交叉，设计 **26种问题类型**，并用模板生成问题；覆盖从基础检测到属性绑定、空间关系绑定的组合能力。示例为多项选择题，包含“None of the above”等选项。
- **三类受控对抗压力**：
  - **视觉上下文规模（NI）**：对同一底层问题改变输入图像数量，取 `{2,4,8,10}`，测试跨图整合容量与“视觉

- **视觉上下文规模（NI）**：对同一底层问题改变输入图像数量，取 `{2,4,8,10}`，测试跨图整合容量与“视觉上下文稀释/干扰”对幻觉的影响。
  - **视觉相似性与干扰（VS）**：在候选图像中引入与目标物体、属性或场景高度相似的干扰图，考察模型是否会被表面相似性误导，产生错误绑定或错误检索。
  - **物体密度/视觉复杂度（NO）**：控制图像中物体数量、类别混杂程度或空间布局复杂度，检验模型在拥挤场景下是否更容易出现漏检、误计数、属性错配和空间关系混淆。
- **数据构建与质量控制**：
  - 图像来源与问题模板相结合，围绕物体中心任务构造可验证的问答对；通过模板化生成保证问题类型覆盖均衡。
  - 对每个问题设置标准答案与干扰选项，包含“以上都不是”等选项以降低猜测偏差；对图像、问题与答案进行人工或规则化校验，确保问题可回答且答案唯一。
  - 通过“同一底层问题、不同受控条件”的配对设计，将模型表现差异归因于图像数量、视觉相似性或物体复杂度，而非问题语义变化。
- **评估方式**：
  - 以多项选择题准确率作为主指标，并按任务类型（存在性、计数、属性、位置）、推理模式（综合、比较、选择）和对抗压力条件分层报告。
  - 进一步分析错误类型，如物体存在性幻觉、计数偏差、属性绑定错误、空间关系错误和跨图检索错误，以区分感知失败与跨图整合失败。

## 3. 实验设计与主要发现

- **评测对象**：论文应在多种代表性多模态大语言模型上进行评测，覆盖不同模型规模、视觉编码器和训练策略，以比较闭源与开源模型在多图物体幻觉上的差异。
- **总体发现**：
  - 多图场景下物体幻觉仍然普遍存在，且不同推理模式之间差异明显；模型在简单存在性判断上相对较好，但在计数、属性绑定、空间关系以及选择性检索任务上更容易出错。
  - 随着输入图像数量增加，模型并不总能有效利用更多视觉信息；图像数量增加可能带来上下文干扰、注意力分散或跨图证据整合不足，导致准确率下降或幻觉率上升。
  - 视觉相似性和物体密度是重要触发因素：相似干扰图会诱发错误匹配与错误检索，拥挤场景会加剧漏检、误计数和属性/位置混淆。
  - 综合推理、比较推理和选择推理的失败模式不同：综合推理更依赖跨图证据聚合，比较推理更依赖细粒度差异辨别，选择推理更依赖目标条件与候选图像的精确对齐。
  - 模型存在明显的任务与模式偏差，例如倾向于给出存在性肯定回答、在计数任务中受显著物体支配、在属性任务中发生跨图属性迁移、在位置任务中混淆相对空间关系。
- **诊断价值**：通过分层结果，论文能够指出模型失败主要来自视觉感知不足、跨图信息整合不足，还是问题条件与候选答案之间的绑定错误，而不仅是给出总体准确率。

## 4. 主要贡献与创新点

- **基准层面**：提出面向多图场景的细粒度物体幻觉基准 MIOH，系统覆盖 4 类物体中心任务与 3 种多图推理模式，形成 26 种问题类型的诊断矩阵。
- **方法层面**：引入图像数量、视觉相似性/干扰和物体复杂度等受控对抗压力，使评测能够定位幻觉触发的视觉条件，而非常规静态基准仅报告总体性能。
- **分析层面**：通过任务、推理模式和对抗条件的分层评估，区分感知失败与跨图整合失败，揭示多图 MLLM 在计数、属性绑定、空间关系和选择性检索中的系统性弱点。
- **应用层面**：为多图 MLLM 的可靠性评测、错误诊断和后续训练改进提供可复现的评测工具与问题设计范式。

## 5. 局限与启示

- **局限**：
  - 基准问题以模板化多项选择题为主，可能与开放式真实用户提问存在分布差异；选项设置也可能影响模型表现。
  - 受控条件虽能提高归因清晰度，但图像来源、物体类别和场景类型仍可能限制结论的外部有效性。
  - 评测主要关注物体幻觉相关任务，对更复杂的多图叙事推理、跨图因果推理和长上下文理解覆盖有限。
  - 模型评测结果受提示词、解码策略和选项顺序等因素影响，需要谨慎解释模型间差异。
- **启示**：
  - 多图 MLLM 的改进不应只追求增加视觉输入数量，而应加强跨图证据选择、实体对齐、属性绑定和空间关系建模。
  - 训练与评测中应显式加入相似干扰图、拥挤场景和不同图像数量的受控样本，以提升模型对视觉上下文干扰的鲁棒性。
  - 未来可结合开放问答、链式推理和可解释错误分析，进一步区分模型“看见但整合失败”与“未正确感知”的情形。

## 6. 结论

MIOH 将多图物体幻觉评测从单一准确率推进到“任务类型 × 推理模式 × 对抗压力”的结构化诊断框架。其核心价值在于通过受控多图条件揭示模型在跨图整合、细粒度绑定和干扰鲁棒性方面的失败模式，为多模态大语言模型的多图可靠性研究提供了系统化基准与分析路径。

（完）

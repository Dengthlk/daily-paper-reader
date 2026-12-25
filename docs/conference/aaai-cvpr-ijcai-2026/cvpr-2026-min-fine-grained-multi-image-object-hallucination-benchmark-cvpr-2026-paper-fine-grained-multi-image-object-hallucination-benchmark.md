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
score: 7.0
evidence: 细粒度多图物体幻觉基准
tldr: 多模态大模型在多图场景下仍存在物体幻觉，而现有基准多针对单图或只提供粗粒度多图评估，难以诊断视觉复杂度与推理需求如何触发幻觉。论文提出细粒度多图物体幻觉基准MIOH，围绕存在性、计数、属性、位置四类基础任务与三种多图推理模式系统评测。实验揭示了当前模型在多图对比中的系统性缺陷，为多图细微差异理解与幻觉诊断提供了标准化评测工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 3277, \"height\": 1880}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 5, \"index\": 2, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 496, \"height\": 279}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 496, \"height\": 328}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 496, \"height\": 332}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 364, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 5, \"index\": 17, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 5, \"index\": 18, \"width\": 496, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 5, \"index\": 19, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 5, \"index\": 20, \"width\": 492, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 5, \"index\": 21, \"width\": 496, \"height\": 319}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 5, \"index\": 22, \"width\": 494, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 5, \"index\": 23, \"width\": 496, \"height\": 328}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 324, \"height\": 6484}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 8, \"index\": 25, \"width\": 4168, \"height\": 2964}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-min-fine-grained-multi-image-object-hallucination-benchmark-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 8, \"index\": 26, \"width\": 4771, \"height\": 2873}]"
motivation: 现有基准多为单图或粗粒度多图评估，无法诊断多图复杂度如何触发幻觉。
method: 构建MIOH基准，涵盖存在性、计数、属性、位置四类任务与三种多图推理模式。
result: 系统评测揭示了当前模型在多图对比理解上的系统性幻觉缺陷。
conclusion: 为多图细粒度差异理解与幻觉诊断提供标准化评测工具。
---

## Abstract
Multimodal Large Language Models (MLLMs) are increasingly deployed in multi-image scenarios requiring complex reasoning across visual contexts. However, current MLLMs remain fundamentally limited by object hallucination--generating plausible yet factually inconsistent descriptions about objects. Existing benchmarks, designed primarily for single-image settings or providing only high-level multi-image assessments, cannot systematically diagnose how visual complexity and reasoning demands trigger hallucination. To address this gap, we introduce MIOH, a fine-grained multi-image object hallucination benchmark that systematically evaluates object hallucination across four foundational tasks (existence, counting, attribute, position) through three multi-image reasoning patterns (comprehensive, comparative, selective) under three controlled adversarial pressures (visual context scale, perceptual difficulty, contextual bias). Through evaluation of 29 models, we reveal that even state-of-the-art systems like GPT-5 and Gemini-2.5-Pro exhibit distinct failure patterns across different reasoning patterns and tasks. Our evaluation reveals that hallucination stems not merely from perceptual failures but from integration-stage limitations when maintaining object representations across multiple images. MIOH provides a controlled framework for analyzing multi-image object hallucination and serves as a critical evaluation tool for developing more reliable multimodal AI systems.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：多模态大语言模型（MLLM）正从单图理解走向多图推理，需要在多个视觉上下文之间进行聚合、比较和检索。但 MLLM 仍普遍存在**物体幻觉**：生成看似合理、但与图像事实不一致的物体描述。
- **现有不足**：
  - 多数物体幻觉基准面向**单图场景**，题型以二分类为主，主要覆盖存在性和计数，难以评估属性绑定、空间关系等细粒度能力。
  - 现有多图基准多评估**整体推理性能**，缺少对视觉复杂度、感知难度、上下文偏差等变量的受控操纵。
  - 已有 MIHBench 等虽涉及多图幻觉，但主要变化图像数量，未系统区分推理模式和多种视觉难度因素。
- **论文核心问题**：在多图场景下，究竟是哪些视觉条件、哪些推理需求、哪些信息整合环节触发了物体幻觉？现有基准无法系统诊断。
- **整体含义**：论文提出 **MIOH（Fine-Grained Multi-Image Object Hallucination Benchmark）**，将多图物体幻觉评估拆解为“任务类型 × 推理模式 × 对抗压力”的细粒度诊断空间，旨在定位 MLLM 在多图理解中的具体失败模式，而不仅是给出总体分数。

## 2. 方法论：核心思想与关键技术细节

### 2.1 总体设计

MIOH 围绕两个互补维度构建：

1. **多图推理模式**：刻画模型需要何种跨图信息整合能力。
2. **对抗压力**：系统改变视觉复杂度和上下文条件，以探测幻觉触发机制。

再将这两者与四类基础物体中心任务交叉，形成细粒度评测矩阵。

### 2.2 三种多图推理模式

- **Comprehensive Reasoning（综合推理）**：聚合所有图像信息形成整体判断，例如“所有图像中是否出现某物体”“所有图像中某物体总数是多少”。考察跨图信息汇总与统一表征能力。
- **Comparative Reasoning（比较推理）**：识别特定图像之间的差异，例如“哪张图包含更多某物体”“某物体在 Image 1 有而 Image 2 没有吗”。考察跨图注意力和独立场景表征保持能力。
- **Selective Reasoning（选择/检索推理）**：从候选图像中检索满足条件的特定图像，例如“哪张图恰好有 3 只斑马”。考察图像级索引、定位和干扰过滤能力。

论文强调，这三种模式并非简单题型差异，而是对应不同失败模式：若所有模式都差，可能是基础感知瓶颈；若综合推理尚可但选择推理失败，则更可能是检索与定位层面的整合失败。

### 2.3 四类物体中心任务

- **Existence（存在性）**：验证物体是否存在。
- **Counting（计数）**：枚举或比较物体数量。
- **Attribute（属性）**：将颜色等视觉属性绑定到物体，如“红色汽车”。
- **Position（位置/空间关系）**：将空间关系绑定到物体，如“狗在猫旁边”。

四类任务与三种推理模式交叉后，论文设计了 **26 种问题类型**，覆盖从基础检测到细粒度属性/关系绑定的组合能力。示例显示题目以多项选择形式呈现，包含 A–E 等选项。

### 2.4 三种受控对抗压力

- **Visual Context Scale（视觉上下文规模）**：
  - 系统改变输入图像数量 \(NI \in \{2,4,8,10\}\)。
  - 考察随着图像数量增加，模型是否仍能维持准确的物体表征与跨图整合。
  - 受“Visual Haystack”问题启发，测试多图上下文扩展带来的认知负载。
- **Perceptual Difficulty（感知难度，Hard Positive）**：
  - 构造小目标或被遮挡目标的困难正例。
  - 方法包括：基于规则筛选小边界框或高遮挡比例的目标；使用 CLIP 语义过滤，找出图像与文本提示“A photo of [object]”相似度异常低的样本，表示感知歧义较强。
- **Contextual Bias（上下文偏差，Hard Negative）**：
  - 构造上下文上“很可能出现但实际不存在”的困难负例。
  - 方法包括：从 COCO 训练数据估计共现概率 \(P(\text{object A} \mid \text{object B})\)，选择包含高概率共现物体但缺失目标物体的图像；以及利用 CLIP 语义混淆，寻找视觉-文本相似度高但目标实际不存在的样本。
  - 用于测试模型是否依赖上下文捷径而非真实视觉证据。

### 2.5 数据构建与评测流程

- **数据来源**：
  - COCO-ReM：用于存在性、计数，缓解 COCO 标注不完整问题。
  - PACO：用于属性任务，提供标准化属性标签。
  - SVG：用于空间关系任务，提供较完整的场景级关系标注。
- **质量控制**：由三名独立标注者验证所有问题。
- **基准规模**：最终包含 **3,484 个问题、11,732 张图像**，在任务、推理模式和难度层面尽量平衡。
- **评测方式**：在统一问题模板和多项选择形式下计算准确率；解码温度设为 0 以保证可复现性。论文未提出复杂训练算法，核心贡献是基准构建、受控变量设计和诊断性评测协议。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- 使用论文自建的 **MIOH** 基准，包含：
  - 4 类任务：Existence、Counting、Attribute、Position。
  - 3 种推理模式：Comprehensive、Comparative、Selective。
  - 3 种对抗压力：图像数量规模、Hard Positive 感知难度、Hard Negative 上下文偏差。
  - 26 种问题类型，3,484 个问题，11,732 张图像。
- 数据来自 COCO-ReM、PACO、SVG，并经过规则过滤、CLIP 过滤、共现概率筛选和人工验证。

### 3.2 对比模型

论文评测了 **29 个模型**，包括：

- **闭源前沿模型**：GPT-5、Gemini-2.5-Pro。
- **开源/开放模型系列**：
  - LLaVA 系列：LLaVA-v1.6、LLaVA-Interleave、LLaVA-OneVision 等。
  - Qwen 系列：Qwen2-VL、Qwen2.5-VL 等。
  - InternVL3.5 系列。
  - Phi-4-multimodal。
  - MiniCPM-V 系列。
  - Ovis2.5 系列。
  - Mantis-8B 系列。

### 3.3 主要实验分析

- **总体性能对比**：报告 29 个模型在四类任务及 Easy、HN、HP、NI 等条件下的准确率。
- **推理模式分析**：用热力图比较 Comprehensive、Comparison、Selection 与四类任务交叉表现。
- **任务脆弱性分析**：分别分析 Existence、Counting、Attribute、Position 的失败模式。
- **对抗压力分析**：比较 Easy 基线、Hard Negative、Hard Positive、图像数量增加条件下的性能变化。
- **准确率-鲁棒性权衡分析**：分析模型规模、Easy 准确率与对抗条件下鲁棒性的关系。
- **消融实验**：在 Existence 任务上比较“多图综合提问”与“逐图分解提问后合并答案”，以隔离多图整合本身的额外幻觉影响。

## 4. 资源与算力

- 论文明确说明所有实验在 **4 张 NVIDIA A6000 GPU** 上进行。
- 解码温度设为 0，以提升可复现性。
- 论文**未明确说明训练时长、训练算力消耗或各模型推理总时长**。考虑到该工作主要是基准构建与评测，而非训练新模型，文中也没有给出训练阶段算力细节。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖 **29 个模型**。
  - 评测空间覆盖 **4 类任务 × 3 种推理模式 × 多种对抗条件**。
  - 包含 Easy、Hard Negative、Hard Positive、Number of Images 等条件。
  - 额外进行了 Existence 任务上的单图分解 vs. 多图综合消融实验。
  - 还进行了推理模式热力图分析、任务脆弱性分析、准确率-鲁棒性权衡分析。
- **充分性**：
  - 模型覆盖较广，包含闭源前沿模型和多种开源模型，具有较强的横向比较价值。
  - 受控变量设计较系统，能区分任务、推理模式和对抗压力，而不仅是报告总体分数。
  - 使用三个人工标注者验证问题，具备一定质量控制。
  - 消融实验直接验证了“多图整合本身会放大幻觉”，设计具有针对性。
- **客观性与公平性**：
  - 统一温度 0、统一问题模板和多项选择形式，有利于可复现比较。
  - 但论文未报告多次运行方差、置信区间或统计显著性检验；由于温度设为 0，重复性较好，但缺少不确定性分析。
  - 闭源模型与开源模型在规模、训练数据和推理预算上差异较大，横向比较需谨慎解读。
  - Hard Positive/Hard Negative 通过规则和 CLIP 筛选构建，可能引入筛选偏差或标注噪声，论文未充分量化其影响。

## 6. 主要结论与发现

- **总体幻觉问题仍严重**：29 个模型总体平均准确率仅 **36.1%**，说明多图物体幻觉仍是显著挑战。
- **闭源模型领先但远未解决**：
  - Gemini-2.5-Pro 总体 **64.4%**。
  - GPT-5 总体 **63.1%**。
  - 开源模型中 Qwen2-VL-7B 约 **49.1%**，MiniCPM-V-2.6 约 **48.5%**，仍有明显差距。
- **推理模式影响显著**：
  - Comprehensive 相对最容易，尤其是基础 Existence 问题。
  - **Selection 平均最难，约 34.2%**。
  - Selection 与 Attribute 组合尤其困难，约 **26.7%**，说明模型可能知道“图像集中存在某属性-物体对”，但无法定位到具体图像，体现多图 grounding 失败。
- **任务难度层级明显**：
  - Existence 最高，约 **49.4%**。
  - Position 约 **37.3%**。
  - Attribute 约 **32.4%**。
  - **Counting 最差，约 25.4%**，是核心缺陷。
- **对抗压力普遍导致性能下降**：
  - Hard Positive 和 Hard Negative 均使 Existence、Attribute、Position 等任务下降。
  - Counting 下降幅度较小，但作者指出这是“地板效应”，因为基线已接近随机水平，并非真正鲁棒。
  - 图像数量增加带来更严重崩溃：Existence 在 NI 条件下降至约 **30.0%**，相对 Easy 基线下降超过 50%。
- **准确率与鲁棒性存在权衡**：
  - 开源模型中 Easy 准确率较高的模型，在对抗条件下可能出现更大降幅，例如 Qwen2-VL-7B 和 Qwen2.5-VL-7B 分别出现约 -27.2% 和 -21.8% 的鲁棒性下降。
  - 模型规模与 Easy 准确率有中等正相关，但与鲁棒性几乎无相关，说明简单扩大参数不必然提升抗幻觉能力。
- **多图上下文本身会放大幻觉**：
  - 消融实验显示，对相同视觉内容，逐图分解提问并合并答案的准确率一致高于同时多图综合提问。
  - 这说明多图场景的幻觉不只是单图错误累积，而是来自跨图整合阶段的额外失败。
- **核心诊断结论**：多图物体幻觉不仅源于感知失败，更源于模型在多个图像之间维持物体表征、进行检索和整合时的系统性局限。

## 7. 优点与亮点

- **细粒度诊断空间设计**：将四类物体中心任务、三种多图推理模式和三种对抗压力交叉，能定位“在哪类任务、哪种推理模式、哪种压力下失败”，而非只给总体分数。
- **对抗压力受控且可解释**：图像数量、感知

难度与上下文偏差分别对应不同认知瓶颈：图像数量增加考察跨图信息负载与表征保持，Hard Positive 考察低质量视觉证据下的感知鲁棒性，Hard Negative 考察模型是否被共现先验和语言先验牵引。这种分解使评测结果更具机制解释力。
- **任务—推理模式交叉矩阵具有诊断价值**：不仅能报告“某模型总体较弱”，还能区分“感知不到”“能感知但无法跨图整合”“能整合但无法定位到具体图像”等不同失败层级。例如 Selection × Attribute 的低分直接指向图像级 grounding 与属性绑定问题。
- **数据来源与质控相对扎实**：分别选用 COCO-ReM、PACO、SVG 以匹配存在性/计数、属性、空间关系任务，减少单一数据源标注偏差；三名独立标注者验证问题，提升了基准可信度。
- **模型覆盖面广**：评测 29 个模型，涵盖闭源前沿模型、主流开源多模态模型及不同规模系列，能够较好呈现当前 MLLM 在多图物体幻觉上的整体水平与代际差异。
- **消融实验针对性强**：通过“逐图分解提问后合并”与“多图综合提问”的对比，直接隔离多图整合带来的额外幻觉，而不是仅比较总体准确率，增强了因果解释力。
- **可复现性设计较好**：统一问题模板、多项选择形式、温度设为 0，并公开基准构建流程，有利于后续复现和横向比较。

## 8. 局限与可改进方向

- **基准以多项选择为主，生态效度有限**：多项选择便于自动评测，但可能高估或低估模型在开放生成场景中的幻觉表现；模型也可能利用选项排除策略而非真实视觉证据作答。未来可补充开放式问答、生成式描述和自由定位任务。
- **Hard Positive/Hard Negative 的构建依赖规则与 CLIP 过滤**：小目标、遮挡比例、共现概率和 CLIP 相似度阈值都可能引入筛选偏差；CLIP 本身的语义偏差可能使“困难样本”并非纯粹感知困难或上下文偏差。论文对这些筛选器的敏感性分析不足。
- **统计不确定性报告不足**：温度设为 0 提高了可复现性，但论文未报告置信区间、多次采样方差或显著性检验；模型间小幅差异的稳健性仍需谨慎解读。
- **闭源与开源模型比较的公平性有限**：不同模型在参数规模、训练数据、视觉编码器、推理预算和系统提示上差异较大，总体排名只能作为参考，不能直接归因于架构或训练策略。
- **任务与关系覆盖仍可扩展**：当前聚焦存在性、计数、属性、位置四类物体中心任务，尚未充分覆盖动作、交互、复杂事件、跨图时序变化、细粒度材质和更复杂空间关系。多图推理模式也主要围绕聚合、比较和选择，可进一步加入因果推断、指代消解和跨图叙事一致性。
- **未深入干预训练或提示策略**：论文主要是诊断性基准，未系统评估缓解方法，如检索增强、逐图分解提示、跨图注意力约束、幻觉抑制解码或针对性微调。未来可将 MIOH 作为训练/评测闭环，验证诊断结果能否转化为改进方案。
- **图像数量扩展压力可能受上下文窗口和输入预算影响**：NI 增大时性能下降可能混合了视觉信息负载、上下文长度、位置编码和模型输入截断等因素，需进一步控制 token 预算与图像分辨率。
- **人工质控规模有限**：三名标注者验证所有问题值得肯定，但未报告标注一致性指标、争议样本处理流程和错误率估计；可补充更详细的标注协议与一致性统计。

## 9. 总体评价与启示

MIOH 的核心贡献不在于提出新的模型或训练算法，而在于将“多图物体幻觉”从笼统的总体准确率问题，转化为一个可分解、可控制的诊断空间：以四类物体中心任务刻画“ hallucination 发生在哪种能力上”，以三种多图推理模式刻画“失败发生在哪种跨图整合环节”，再以图像数量、Hard Positive 和 Hard Negative 刻画“在何种视觉与上下文压力下失败”。实验结果表明，当前最强模型也远未解决多图物体幻觉，且模型规模与 Easy 准确率并不能保证对抗鲁棒性；多图整合本身会引入额外幻觉，Selection 和 Counting 是尤其薄弱的环节。

对后续研究的启示是：提升多图 MLLM 的可靠性，不能只依赖扩大模型或增加单图感知数据，而需要针对跨图表征保持、图像级 grounding、计数与属性绑定、上下文先验抑制等环节设计专门机制；同时，评测应从单一总体分数转向任务—推理模式—压力条件交叉的细粒度诊断，以避免掩盖具体失败模式。

（完）

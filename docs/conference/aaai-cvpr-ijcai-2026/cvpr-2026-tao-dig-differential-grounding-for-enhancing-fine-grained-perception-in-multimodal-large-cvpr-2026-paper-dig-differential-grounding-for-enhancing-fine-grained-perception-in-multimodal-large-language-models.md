---
title: "DiG: Differential Grounding for Enhancing Fine-Grained Perception in Multimodal Large Language Models"
title_zh: DiG：用于增强多模态大语言模型细粒度感知的差异定位
authors: "Tao, Zhou, Wang, Shida, Hua, YongXiang, Cao, Haoyu, Xu, Linli"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_DiG_Differential_Grounding_for_Enhancing_Fine-Grained_Perception_in_Multimodal_Large_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 通过识别并定位相似图像对之间的全部差异提升多模态大模型细粒度感知
tldr: 多模态大语言模型在细粒度视觉感知与精确空间推理上仍显不足。本文提出差异定位代理任务 DiG，让模型在不知道差异数量的情况下找出并定位相似图像对之间的所有差异，并用自动化三维渲染管线生成可控差异数据，辅以课程学习缓解差异信号稀疏。实验表明该方法显著提升细粒度感知与空间定位能力，为多图细微差异检测提供了可扩展方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 536, \"height\": 356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 5268, \"height\": 1336}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 607, \"height\": 607}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1251, \"height\": 1250}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1224, \"height\": 1245}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 963, \"height\": 788}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 963, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 2788, \"height\": 2613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 2669, \"height\": 2000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 2663, \"height\": 2007}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 659, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 551, \"height\": 314}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 3862, \"height\": 1307}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 376, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 381, \"height\": 380}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 814, \"height\": 469}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 701, \"height\": 695}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 407, \"height\": 394}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 441, \"height\": 450}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 926, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 881, \"height\": 516}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 3, \"index\": 25, \"width\": 3094, \"height\": 3132}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 3, \"index\": 26, \"width\": 907, \"height\": 551}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 3, \"index\": 27, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 3, \"index\": 28, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 3, \"index\": 29, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 3, \"index\": 30, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 3, \"index\": 31, \"width\": 1203, \"height\": 1429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 3, \"index\": 32, \"width\": 1835, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 3, \"index\": 33, \"width\": 1616, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 3, \"index\": 34, \"width\": 644, \"height\": 1750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 3, \"index\": 35, \"width\": 751, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 3, \"index\": 36, \"width\": 644, \"height\": 1750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 3, \"index\": 37, \"width\": 1616, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 3, \"index\": 38, \"width\": 1835, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 3, \"index\": 39, \"width\": 1202, \"height\": 1429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 3, \"index\": 40, \"width\": 727, \"height\": 726}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 3, \"index\": 41, \"width\": 2165, \"height\": 2163}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 3, \"index\": 42, \"width\": 1802, \"height\": 1800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 3, \"index\": 43, \"width\": 920, \"height\": 539}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 3, \"index\": 44, \"width\": 671, \"height\": 670}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 3, \"index\": 45, \"width\": 526, \"height\": 522}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-046.webp\", \"caption\": \"\", \"page\": 3, \"index\": 46, \"width\": 401, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-047.webp\", \"caption\": \"\", \"page\": 3, \"index\": 47, \"width\": 682, \"height\": 676}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-048.webp\", \"caption\": \"\", \"page\": 8, \"index\": 48, \"width\": 436, \"height\": 327}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-049.webp\", \"caption\": \"\", \"page\": 8, \"index\": 49, \"width\": 304, \"height\": 454}]"
motivation: 多模态大语言模型在细粒度视觉感知与精确空间推理方面仍存在明显局限。
method: 提出差异定位代理任务，构建自动化三维渲染数据管线并采用课程学习逐步增加难度。
result: 模型在相似图像对的差异识别与定位上取得提升，细粒度感知能力显著增强。
conclusion: 该框架为多图细微视觉差异检测提供了可扩展的训练范式与数据方案。
---

## Abstract
Multimodal Large Language Models have achieved impressive performance on a variety of vision-language tasks, yet their fine-grained visual perception and precise spatial reasoning remain limited. In this work, we introduce DiG (Differential Grounding), a novel proxy task framework where MLLMs learn fine-grained perception by identifying and localizing all differences between similar image pairs without prior knowledge of their number. To support scalable training, we develop an automated 3D rendering-based data generation pipeline that produces high-quality paired images with fully controllable discrepancies. To address the sparsity of difference signals, we further employ curriculum learning that progressively increases complexity from single to multiple differences, enabling stable optimization. Extensive experiments demonstrate that DiG significantly improves model performance across a variety of visual perception benchmarks and that the learned fine-grained perception skills transfer effectively to standard downstream tasks, including RefCOCO, RefCOCO+, RefCOCOg, and general multimodal perception benchmarks. Our results highlight differential grounding as a scalable and robust approach for advancing fine-grained visual reasoning in MLLMs.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：多模态大语言模型（MLLM）在图像描述、视觉问答等整体场景理解任务上表现突出，但在**细粒度视觉感知**与**精确空间推理**上仍明显不足，容易忽略小物体变化、颜色差异、缺失元素等细微视觉线索。
- **现有方法局限**：
  - 直接微调视觉定位任务（如 RefCOCO）容易导致任务过特化，泛化到开放式多模态理解的能力不足，且人工标注成本高、多样性有限。
  - 拼图、幻觉检测等代理任务虽提供辅助监督，但并非显式针对细粒度视觉感知设计，模型对细微视觉细节仍不敏感。
  - 基于强化学习（RL）的后训练虽能提升多模态能力，但现有方法常面临任务特异性和泛化性之间的权衡，或依赖昂贵的人工标注数据。
- **整体含义**：论文提出 **DiG（Differential Grounding，差异定位）**，将“找出并定位相似图像对之间的所有视觉差异”作为可自动验证的代理任务，试图以可扩展、低成本、可控制难度的方式增强 MLLM 的细粒度感知，并验证这种能力可迁移到标准下游任务。

## 2. 方法论

### 核心思想
- 给定一对视觉上相似但存在若干细微修改的图像 \((I_a, I_b)\) 和文本指令 \(P\)，要求模型**在不被告知差异数量的情况下**识别并输出所有差异区域的边界框。
- 模型输出文本序列，可被确定性解析为预测框集合 \(B_{\text{pred}}\)；真实标注 \(B_{\text{gt}}\) 由数据生成管线自动给出。
- 目标是在开放生成框架下，同时优化差异识别的**完整性**与空间定位的**精确性**。

### 数据构建：自动化 3D 渲染管线
- 使用 **Blender** 进行程序化 3D 场景生成。
- 通过 JSON 配置文件指定物体数量及形状、材质、颜色、大小、空间位置等属性，渲染得到参考图像 \(I_a\)。
- 对基础配置进行随机修改生成 \(I_b\)：
  - 从 \([1,N]\) 中随机采样差异数量 \(K\)；
  - 选择 \(K\) 个不同物体，对每个物体随机采样一种修改类型；
  - 修改类型包括形状、颜色、大小、材质变化，以及物体添加或移除。
- 由于修改在三维空间中程序化定义，可直接从渲染器提取二维投影边界框作为 \(B_{\text{gt}}\)，**无需人工标注**。
- 可通过增大 \(N\) 灵活扩展任务难度。

### 强化学习与奖励建模
- 采用 **GRPO（Group Relative Policy Optimization）** 优化策略模型。
- 奖励由三部分组成：
  - **格式奖励 \(r_{\text{format}}\)**：输出能被解析为有效边界框列表时给 1，否则给 0，约束输出结构。
  - **准确率奖励 \(r_{\text{acc}}\)**：先用匈牙利算法在预测框与真实框之间建立一对一匹配，相似度结合 L1 距离与 GIoU；再计算检测级 F1（由匹配数、预测数、真实数得到精度和召回）与匹配框平均 IoU，最终 \(r_{\text{acc}}=\lambda_1 F1+\lambda_2 IoU\)。
  - **总奖励**：\(r=(1-\alpha)r_{\text{acc}}+\alpha r_{\text{format}}\)，格式项权重较小，主要奖励视觉检测与定位。
- GRPO 对每个输入采样 \(G\) 个候选回答，按组内奖励归一化得到优势，使用 token 级裁剪代理目标，并加入 KL 正则约束相对参考策略的偏离。

### 课程学习
- 针对差异信号稀疏、初期奖励接近零导致优化不稳定的问题，采用**由易到难的课程调度**：
  - 第一阶段：单差异样本，提供密集、易解释反馈；
  - 第二阶段：双差异样本，促进多物体组合感知；
  - 第三阶段：混合差异样本，最多包含 4 个差异，且**不提供差异数量**，要求模型自行推断。
- 通过逐步从稀疏到相对密集的奖励地形，稳定 RL 训练并逐步建立细粒度比较能力。

## 3. 实验设计

### 训练数据与模型
- 使用 DiG 自动生成数据，约 **4.8K 图像对**，分为三个子集：
  - 单差异约 1.6K；
  - 双差异约 1.6K；
  - 混合差异约 1.6K，混合场景最多 4 个差异。
- 骨干模型：**Qwen3-VL-8B-Thinking** 与 **Qwen3-VL-4B-Thinking**。
- 训练框架：EasyR1，采用 GRPO 与 KL 正则策略优化。

### 评估基准
- **视觉感知类**：HalBench、HRBench-8K、POPE、V*、VSR、CV-Bench、MMVP。
- **视觉定位类**：RefCOCO、RefCOCO+、RefCOCOg，报告 @50、@75、@95 及平均指标。
- **通用多模态类**：MMBench、MM-Vet、MMStar、ScienceQA、TextVQA、MME、AI2D。

### 对比方法
- 主要对比为同一骨干模型的 **base 版本 vs. +DiG**。
- 表中还列出 Qwen2.5-VL-7B/72B、InternVL2.5-78B、LLaVA-NeXT、InternVL3.5-38B 等模型作为参考，但并非全部为严格同设置对比。

### 消融与定性分析
- 课程调度消融：Base → DiG-1 → DiG-2 → DiG-Mix，在 HalBench、TextVQA、AI2D、MMBench 上比较。
- 奖励组件消融：格式、IoU、F1 的不同组合，在 RefCOCO、HalBench、MMBench、AI2D 上比较。
- 训练动态分析：可视化不同训练步的差异定位预测演化，以及三个课程阶段的准确率奖励曲线。
- 定性案例：展示模型在相对大小、深度顺序、物体属性等细粒度问题上的改进。

## 4. 资源与算力

- 论文正文**未明确说明**使用的 GPU 型号、GPU 数量、总训练时长或总计算量。
- 可确认的信息：
  - 使用 Qwen3-VL-4B-Thinking 与 Qwen3-VL-8B-Thinking；
  - 使用 EasyR1 框架进行 GRPO 训练；
  - 训练数据约 4.8K 图像对；
  - 图 5 显示各课程阶段的训练步数约为几十步（DiG-1 约 56 步、DiG-2 约 18 步、DiG-Mix 约 28 步），但具体硬件配置未在给定文本中披露。
- 因此，算力规模与训练成本无法从论文内容中精确复现或比较。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主实验覆盖 3 大类、共约 17 个基准/数据集：7 个感知基准、3 个定位数据集（多 split 与多 IoU 阈值）、7 个通用多模态基准。
  - 两个模型规模：4B 与 8B。
  - 课程消融 1 组，含 4 个训练阶段在 4 个基准上的比较。
  - 奖励消融 1 组，含 4 种奖励组合在 4 个基准上的比较。
  - 训练动态曲线 1 组，定性案例 1 组。
- **充分性**：
  - 覆盖感知、定位、通用理解三类任务，且同时验证 4B 和 8B，实验面较广。
  - 消融实验直接对应课程学习和奖励设计两个核心贡献，能支撑主要论点。
  - 定性案例与训练曲线增强了机制解释。
- **客观性与公平性**：
  - 主对比以同骨干 base 模型为对照，评估遵循各基准标准协议，基本公平。
  - 但与同类代理任务或 RL 后训练方法的**同设置系统对比不足**；部分大模型结果仅作参考，训练数据、模型规模和评测设置未必一致。
  - 未报告多次随机种子、方差或显著性检验；消融实验规模较小，结论稳健性仍需更多重复验证。
  - 训练数据为合成 3D 渲染场景，下游评测为真实图像基准，存在域迁移因素，需注意解释提升来源。

## 6. 主要结论与发现

- DiG 在多个视觉感知基准上稳定提升 4B 与 8B 模型：
  - 8B 模型在 HalBench 提升约 +3.4，V* 提升 +2.1，CV-Bench +0.8，MMVP +1.4；
  - 4B 模型在 HalBench 提升约 +3.8，HRBench-8K +1.7，VSR +1.4。
- 在视觉定位任务上迁移效果明显：
  - RefCOCO、RefCOCO+、RefCOCOg 平均提升约 2–3 个点；
  - 8B 模型在 RefCOCO 上部分 split 提升 +2.0 至 +3.4。
- 通用多模态基准也有增益：
  - 4B 模型 MMStar +3.5、ScienceQA +2.3；
  - 8B 模型 MMBench +2.2、MME +17.5。
- 课程学习有效：从单差异到双差异再到混合差异，性能总体逐步提升，DiG-Mix 最佳。
- 奖励设计有效：仅 IoU 或仅 F1 均不如二者结合；格式奖励是必要结构约束，IoU 与 F1 联合提供最佳整体表现。
- 训练动态显示模型从粗糙、部分错误的框逐步收敛到精确一致的差异定位。
- 定性案例表明模型在细微空间关系和物体属性识别上优于基线。

## 7. 优点

- **任务设计新颖且可验证**：将图像对差异定位作为代理任务，要求模型自行推断差异数量，避免依赖差异数量提示，更接近真实细粒度比较。
- **数据生成可扩展、低成本**：基于 Blender 的 3D 渲染管线可程序化控制差异数量、类型、位置和难度，并自动生成精确边界框标注，避免人工标注。
- **课程学习针对性强**：直面 RL 中差异信号稀疏、奖励易崩溃的问题，以单差异→多差异→混合差异的渐进调度稳定优化。
- **奖励设计较完整**：格式、检测 F1、空间 IoU 三者结合，并用匈牙利匹配处理多目标对应关系，兼顾结构合法性、检测完整性和定位精度。
- **迁移验证广泛**：不仅在感知基准上评估，还验证了 RefCOCO 系列定位任务和通用多模态基准，支持“细粒度感知能力可迁移”的主张。
- **多模型规模验证**：同时在 4B 与 8B 模型上取得提升，显示方法具有一定尺度通用性。
- **分析与可视化较充分**：包含课程消融、奖励消融、训练奖励曲线、定位演化可视化和定性案例，有助于理解方法作用机制。

## 8. 不足与局限

- **合成数据域限制**：训练数据来自 3D 渲染场景，物体类型、材质、光照和场景布局与真实开放世界存在差距；对真实复杂场景中细微差异的覆盖仍有限。
- **数据规模与差异复杂度有限**：训练集约 4.8K 图像对，混合场景最多 4 个差异；差异类型主要限定为形状、颜色、大小、材质和增删，未覆盖真实场景中更复杂的语义、遮挡、文本、纹理等变化。
- **算力信息缺失**：未报告 GPU 型号、数量、训练时长和总计算成本，影响可复现性与成本评估。
- **实验稳健性证据不足**：未报告多随机种子结果、方差或显著性检验；消融实验规模较小，部分提升幅度较小，需谨慎解读。
- **同类方法对比不够系统**：虽然列出若干大模型结果，但缺少与拼图、幻觉检测、Perception-R1 等同类代理/RL 方法在统一设置下的直接对比。
- **存在性能权衡**：个别指标出现下降，例如 4B 模型在 MMVP 上下降约 1.0 点；通用基准上部分提升幅度较小。
- **奖励与解析依赖**：奖励依赖输出可解析为边界框列表以及匈牙利匹配质量，可能引入格式敏感性和匹配偏差；开放生成场景下的解析鲁棒性仍需进一步验证。
- **课程调度固定**：课程阶段和难度推进方式较为手工化，未系统分析不同调度策略、阶段长度或自适应课程的影响。
- **应用限制**：方法主要面向“相似图像对差异定位”这一代理任务，是否适用于视频、多图序列、真实工业质检或医学影像等高风险场景，尚需额外验证。

（完）

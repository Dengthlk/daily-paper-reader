---
title: "DiG: Differential Grounding for Enhancing Fine-Grained Perception in Multimodal Large Language Models"
title_zh: DiG：面向多模态大模型细粒度感知增强的差异定位
authors: "Tao, Zhou, Wang, Shida, Hua, YongXiang, Cao, Haoyu, Xu, Linli"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_DiG_Differential_Grounding_for_Enhancing_Fine-Grained_Perception_in_Multimodal_Large_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 通过识别并定位相似图像对之间的全部差异提升细粒度感知
tldr: 多模态大模型在细粒度视觉感知与精确空间推理上仍存在明显短板。论文提出DiG（差异定位）代理任务框架，要求模型在不知道差异数量的前提下识别并定位相似图像对之间的所有差异。为支撑可扩展训练，作者构建基于三维渲染的自动数据生成流程，产出差异完全可控的高质量图像对，并采用课程学习缓解差异信号的稀疏性。实验表明该框架显著提升了MLLM的细粒度感知与空间定位能力。该工作为多图细微差异检测提供了可复用的任务与数据方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 536, \"height\": 356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 5268, \"height\": 1336}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 607, \"height\": 607}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1251, \"height\": 1250}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1224, \"height\": 1245}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 963, \"height\": 788}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 963, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 2788, \"height\": 2613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 2669, \"height\": 2000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 2663, \"height\": 2007}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 659, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 551, \"height\": 314}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 3, \"index\": 16, \"width\": 3862, \"height\": 1307}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 3, \"index\": 17, \"width\": 376, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 381, \"height\": 380}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 814, \"height\": 469}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 701, \"height\": 695}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 407, \"height\": 394}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 441, \"height\": 450}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 926, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 881, \"height\": 516}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 3, \"index\": 25, \"width\": 3094, \"height\": 3132}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 3, \"index\": 26, \"width\": 907, \"height\": 551}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 3, \"index\": 27, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 3, \"index\": 28, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 3, \"index\": 29, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 3, \"index\": 30, \"width\": 1870, \"height\": 1866}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 3, \"index\": 31, \"width\": 1203, \"height\": 1429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 3, \"index\": 32, \"width\": 1835, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 3, \"index\": 33, \"width\": 1616, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 3, \"index\": 34, \"width\": 644, \"height\": 1750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 3, \"index\": 35, \"width\": 751, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 3, \"index\": 36, \"width\": 644, \"height\": 1750}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 3, \"index\": 37, \"width\": 1616, \"height\": 936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 3, \"index\": 38, \"width\": 1835, \"height\": 330}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 3, \"index\": 39, \"width\": 1202, \"height\": 1429}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 3, \"index\": 40, \"width\": 727, \"height\": 726}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 3, \"index\": 41, \"width\": 2165, \"height\": 2163}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 3, \"index\": 42, \"width\": 1802, \"height\": 1800}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 3, \"index\": 43, \"width\": 920, \"height\": 539}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 3, \"index\": 44, \"width\": 671, \"height\": 670}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 3, \"index\": 45, \"width\": 526, \"height\": 522}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-046.webp\", \"caption\": \"\", \"page\": 3, \"index\": 46, \"width\": 401, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-047.webp\", \"caption\": \"\", \"page\": 3, \"index\": 47, \"width\": 682, \"height\": 676}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-048.webp\", \"caption\": \"\", \"page\": 8, \"index\": 48, \"width\": 436, \"height\": 327}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-tao-dig-differential-grounding-for-enhancing-fine-grained-perception-in-multimodal-large-cvpr-2026-paper/fig-049.webp\", \"caption\": \"\", \"page\": 8, \"index\": 49, \"width\": 304, \"height\": 454}]"
motivation: 多模态大模型在细粒度视觉感知和精确空间推理方面仍显不足，缺乏针对细微差异识别的有效训练任务。
method: 论文提出差异定位代理任务DiG，要求模型定位相似图像对间的全部差异，并用三维渲染自动生成可控差异数据配合课程学习。
result: 实验表明DiG有效提升了MLLM的细粒度视觉感知与空间定位能力，且数据生成流程可扩展。
conclusion: 该工作为多图细微差异检测提供了任务形式、数据管线与训练策略的完整方案。
---

## Abstract
Multimodal Large Language Models have achieved impressive performance on a variety of vision-language tasks, yet their fine-grained visual perception and precise spatial reasoning remain limited. In this work, we introduce DiG (Differential Grounding), a novel proxy task framework where MLLMs learn fine-grained perception by identifying and localizing all differences between similar image pairs without prior knowledge of their number. To support scalable training, we develop an automated 3D rendering-based data generation pipeline that produces high-quality paired images with fully controllable discrepancies. To address the sparsity of difference signals, we further employ curriculum learning that progressively increases complexity from single to multiple differences, enabling stable optimization. Extensive experiments demonstrate that DiG significantly improves model performance across a variety of visual perception benchmarks and that the learned fine-grained perception skills transfer effectively to standard downstream tasks, including RefCOCO, RefCOCO+, RefCOCOg, and general multimodal perception benchmarks. Our results highlight differential grounding as a scalable and robust approach for advancing fine-grained visual reasoning in MLLMs.

---

## 论文详细总结（自动生成）

# DiG 论文中文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：多模态大模型（MLLM）在整体场景理解、图像描述和视觉问答上表现较强，但在**细粒度视觉感知**与**精确空间推理**上仍明显不足，容易忽略小物体变化、颜色差异、缺失元素等细微视觉线索。
- **现有方法局限**：
  - 直接微调视觉定位任务（如 RefCOCO）容易导致任务过专、泛化到开放多模态理解的能力不足，且人工标注成本高。
  - 视觉拼图、描述幻觉检测等代理任务虽提供辅助监督，但并非专门针对细粒度差异感知设计。
  - 强化学习后训练虽能提升多模态能力，但现有方法常面临任务特异性和泛化性之间的权衡。
- **论文整体含义**：提出 **DiG（Differential Grounding，差异定位）** 代理任务框架，让 MLLM 在**不知道差异数量**的前提下，识别并定位相似图像对之间的所有视觉差异。通过自动 3D 渲染数据生成和课程学习强化训练，提升模型细粒度感知，并验证其可迁移到标准下游任务。

## 2. 方法论

### 2.1 核心思想：差异定位代理任务

- 输入为三元组 \(X=(I_a,I_b,P)\)：
  - \(I_a\)：参考图像；
  - \(I_b\)：与 \(I_a\) 视觉相似但包含若干细微修改的图像；
  - \(P\)：要求模型识别并定位所有差异的文本指令。
- 模型生成文本输出 \(O\)，可被确定性解析为预测边界框集合 \(B_{\text{pred}}=\{b_i\}_{i=1}^N\)。
- 真值边界框集合为 \(B_{\text{gt}}=\{b_j^{\text{gt}}\}_{j=1}^M\)。
- 关键设定：模型**不被告知差异数量 \(M\)**，必须自行判断差异数量并定位所有差异。这迫使模型进行细粒度视觉比较和空间定位，而非粗粒度语义对齐。

### 2.2 自动 3D 渲染数据生成管线

- 使用 **Blender 3D 渲染引擎**构建全自动、可扩展的数据生成流程。
- 流程：
  1. 用 JSON 配置文件程序化生成基础 3D 场景，指定物体数量及形状、材质、颜色、大小、空间位置等属性；
  2. 渲染得到参考图像 \(I_a\)；
  3. 随机采样差异数量 \(K\in[1,N]\)，选择 \(K\) 个不同物体；
  4. 对每个物体随机施加一种修改：形状、颜色、大小、材质变化，或物体增加/删除；
  5. 修改配置后渲染得到 \(I_b\)，形成恰好包含 \(K\) 个局部差异的图像对；
  6. 由于修改在 3D 空间中程序化定义，可直接从渲染器提取 2D 投影边界框作为 \(B_{\text{gt}}\)，无需人工标注。
- 优点：差异数量、类型、位置、显著程度可控；真值自动且精确；可通过增大 \(N\) 扩展任务难度。

### 2.3 奖励建模与策略优化

- 使用 **GRPO（Group Relative Policy Optimization）** 进行强化学习优化。
- 奖励由三部分组成：
  1. **格式奖励 \(r_{\text{format}}\)**：输出能否被解析为有效边界框列表，二值奖励；
  2. **准确率奖励 \(r_{\text{acc}}\)**：
     - 用匈牙利算法在预测框与真值框之间建立一对一匹配；
     - 匹配相似度结合 L1 距离与 GIoU；
     - 计算检测级 F1（精确率 \(p=n_m/N\)、召回率 \(r=n_m/M\)）与匹配框平均 IoU；
     - 公式：\(r_{\text{acc}}=\lambda_1 F1+\lambda_2 IoU\)；
  3. **总奖励**：\(r=(1-\alpha)r_{\text{acc}}+\alpha r_{\text{format}}\)，格式项权重较小，主要奖励视觉定位质量。
- GRPO 细节：
  - 对每个输入采样 \(G\) 个候选回答；
  - 组内归一化优势 \(A_g=(r_g-\text{mean})/\text{std}\)；
  - 使用 token 级裁剪代理目标，并加入 KL 正则约束相对参考策略的偏离；
  - 训练早期可放宽 KL 以鼓励探索。

### 2.4 课程学习难度调度

- 直接训练 DiG 时，差异信号稀疏，初始阶段奖励常接近零，优化不稳定。
- 课程分为多个阶段：
  1. **单差异阶段**：每个图像对仅 1 个差异，提供密集、易解释反馈；
  2. **双差异阶段**：增加至 2 个差异，提升多物体感知与组合推理；
  3. **混合差异阶段**：包含最多 4 个差异，且**不提供差异数量**，要求模型自行推断。
- 目的：将奖励景观从稀疏逐步塑造成较密集监督，稳定强化学习收敛。

## 3. 实验设计

### 3.1 训练数据与模型

- 训练数据为自建 **DiG 数据集**，约 **4.8K 图像对**：
  - 单差异子集约 1.6K；
  - 双差异子集约 1.6K；
  - 混合差异子集约 1.6K，最多 4 个差异。
-  backbone：**Qwen3-VL-8B-Thinking** 与 **Qwen3-VL-4B-Thinking**。
- 训练框架：**EasyR1**，使用 GRPO 与 KL 正则策略优化。

### 3.2 评测 benchmark

- **视觉感知类**：HalBench、HRBench-8K、POPE、V*、VSR、CV-Bench、MMVP。
- **视觉定位类**：RefCOCO、RefCOCO+、RefCOCOg，报告 @50、@75、@95 及平均指标。
- **通用多模态类**：MMBench、MM-Vet、MMStar、ScienceQA、TextVQA、MME、AI2D。

### 3.3 对比方法

- 基线与参考模型包括：
  - Qwen3-VL-4B/8B-Thinking 原始版本；
  - Qwen2.5-VL-7B、Qwen2.5-VL-72B；
  - InternVL2.5-78B；
  - LLaVA-NeXT；
  - InternVL3.5-38B。
- 主要对比是同一 backbone 加 DiG 前后的性能变化，同时列出部分更大模型作为参考。

### 3.4 消融与定性分析

- 课程调度消融：DiG-1、DiG-2、DiG-Mix 阶段比较。
- 奖励组件消融：格式奖励、IoU、F1 的不同组合。
- 训练动态可视化：准确率奖励曲线、差异定位预测随训练步数演化。
- 定性案例：细粒度空间关系、颜色、物体类别等视觉问答对比。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、数量、训练时长、显存规模或总计算量。
- 仅提到：
  - 使用 Qwen3-VL-4B/8B-Thinking；
  - 使用 EasyR1 框架和 GRPO 训练；
  - 训练语料约 4.8K 图像对；
  - 具体实现和超参数在附录中，但给定正文未给出算力细节。
- 因此无法从论文文本判断其实际训练成本或可复现算力门槛。

## 5. 实验数量与充分性

- 实验大致包括：
  - **3 组主实验表**：感知 benchmark、通用多模态 benchmark、视觉定位 benchmark；
  - **2 组主要消融**：课程调度、奖励组件；
  - **训练曲线分析**：3 个课程阶段的准确率奖励变化；
  - **定性分析**：差异定位动态案例和细粒度视觉推理案例。
- 覆盖范围较广：同时评估细粒度感知、定位和通用多模态能力，且覆盖 4B 与 8B 两个模型规模。
- 充分性与公平性：
  - **优点**：与同 backbone 原始模型直接对照，评测 benchmark 多样，使用标准评测协议；消融覆盖课程和奖励设计的关键组件。
  - **不足**：
    - 训练数据规模仅约 4.8K 图像对，相对大规模 RL 训练偏小；
    - 仅验证 Qwen3-VL 系列两个规模，跨模型家族泛化证据有限；
    - 未报告多随机种子、方差或显著性检验；
    - 未与同类代理任务或视觉感知 RL 方法进行同条件直接对比；
    - 部分通用 benchmark 增益较小，个别指标存在下降或异常大幅提升，需要更细致分析；
    - 奖励消融中格式奖励始终启用，未充分分析格式奖励权重 \(\alpha\) 的敏感性。

## 6. 主要结论与发现

- DiG 在多个视觉感知 benchmark 上稳定提升 Qwen3-VL-4B/8B 的细粒度感知能力：
  - 8B 模型在 HalBench 提升 +3.4，V* 提升 +2.1；
  - 4B 模型在 HalBench 提升 +3.8，HRB8K 提升 +1.7，VSR 提升 +1.4。
- 在通用多模态 benchmark 上也有普遍提升：
  - 4B 模型 MMStar +3.5、ScienceQA +2.3；
  - 8B 模型 MMBench +2.2、MME +17.5。
- 在 RefCOCO、RefCOCO+、RefCOCOg 上，DiG 模型在多个 IoU 阈值下均优于基座模型，平均提升约 2–3 个点，说明细粒度定位能力可迁移到标准指代表达理解任务。
- 课程学习有效：
  - 单差异阶段已带来明显增益；
  - 双差异和混合差异阶段进一步提升，DiG-Mix 整体最佳。
- 奖励设计有效：
  - 仅 IoU 奖励不足；
  - 仅 F1 奖励提升检测完整性但空间定位不足；
  - IoU + F1 组合效果最佳。
- 定性结果显示，DiG 模型在细微空间关系、颜色属性和物体类别判断上优于原始 Qwen3-VL。

## 7. 优点

- **任务设计新颖且可验证**：将“找不同”形式化为差异定位任务，要求模型同时完成差异检测、数量推断和空间定位，监督信号自动可验证。
- **数据生成可扩展**：基于 3D 渲染的自动化管线可精确控制差异数量、类型和位置，自动生成高质量边界框真值，避免人工标注。
- **课程学习针对性强**：针对差异信号稀疏导致 RL 奖励崩溃的问题，从单差异到多差异逐步训练，提升优化稳定性。
- **奖励函数设计较完整**：结合格式、检测 F1 和空间 IoU，并使用匈牙利匹配处理多目标对应关系，奖励信号较平滑且可解释。
- **实验覆盖较广**：同时评估感知、定位和通用多模态能力，且验证了 4B 与 8B 两个规模。
- **迁移性验证较好**：不仅提升代理任务，还在 RefCOCO 系列和通用多模态 benchmark 上显示增益。

## 8. 不足与局限

- **合成数据域差距**：训练数据来自 Blender 3D 渲染场景，物体和场景相对简化，与真实自然图像在纹理、光照、遮挡和语义复杂性上可能存在域偏移。
- **数据规模有限**：约 4.8K 图像对，相比大规模预训练或 RL 数据仍较小，长期扩展性和规模定律未充分验证。
- **模型覆盖有限**：仅在 Qwen3-VL-4B/8B-Thinking 上验证，未测试其他 MLLM 家族或更大规模模型。
- **算力信息缺失**：未报告 GPU 型号、数量、训练时长和计算成本，影响复现与效率评估。
- **实验统计性不足**：缺少多随机种子、方差、置信区间和显著性检验。
- **对比基线不够直接**：虽列出多个大模型，但未与同类细粒度感知 RL 方法或代理任务方法在相同训练条件下系统比较。
- **奖励与课程消融不够全面**：未充分分析格式奖励权重、IoU/F1 权重、差异数量上限、差异类型分布等超参数影响。
- **个别指标存在隐忧**：表 1 中 4B 模型 V* 无提升、MMVP 下降；通用 benchmark 中部分提升较小，ME 提升幅度较大但缺少解释，需谨慎解读。
- **应用限制**：当前任务主要针对成对图像差异定位，差异数量最多为 4，且训练场景由程序生成；对开放真实场景、多图比较、视频时序差异和复杂语义差异的适用性仍待验证。

（完）

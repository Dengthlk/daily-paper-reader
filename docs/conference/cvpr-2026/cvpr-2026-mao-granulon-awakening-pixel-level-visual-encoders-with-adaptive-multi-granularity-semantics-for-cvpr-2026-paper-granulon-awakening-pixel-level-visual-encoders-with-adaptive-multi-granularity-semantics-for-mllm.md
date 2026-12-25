---
title: "Granulon: Awakening Pixel-Level Visual Encoders with Adaptive Multi-Granularity Semantics for MLLM"
title_zh: Granulon：以自适应多粒度语义唤醒像素级视觉编码器用于多模态大模型
authors: "Mao, Junyuan, Li, Qiankun, Meng, Linghao, He, Zhicheng, Zhou, Xinliang, Wang, Kun, Liu, Yang, Jin, Yueming"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Mao_Granulon_Awakening_Pixel-Level_Visual_Encoders_with_Adaptive_Multi-Granularity_Semantics_for_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 基于DINOv3像素级感知与自适应粒度控制、token聚合提升细粒度理解
tldr: 现有MLLM多依赖CLIP视觉编码器，擅长全局语义对齐却在细粒度视觉理解上薄弱；DINOv3虽具像素级感知但缺乏粗粒度语义抽象，导致多粒度推理受限。本文提出Granulon，以文本条件粒度控制器按语义范围动态调整视觉抽象层级，并用自适应token聚合实现粒度引导池化与关系感知聚类。实验显示其在细粒度视觉任务上取得提升，为MLLM多粒度感知提供了新编码方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 3396, \"height\": 1292}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 3324, \"height\": 1616}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 1136, \"height\": 397}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 2934, \"height\": 1736}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 1083, \"height\": 550}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 2804, \"height\": 1790}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 2001, \"height\": 1070}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 6266, \"height\": 2476}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-mao-granulon-awakening-pixel-level-visual-encoders-with-adaptive-multi-granularity-semantics-for-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 1024, \"height\": 1024}]"
motivation: CLIP类编码器偏向全局语义而弱于细粒度理解，DINOv3像素级感知强却缺乏粗粒度语义抽象。
method: 提出Granulon，引入文本条件粒度控制器动态调节视觉抽象层级，并设计自适应token聚合模块做粒度引导池化与关系聚类。
result: 实验表明该编码器在细粒度视觉理解与多粒度推理任务上优于依赖CLIP的MLLM基线。
conclusion: 通过融合像素级感知与自适应语义抽象，为MLLM细粒度视觉感知提供可复用的编码器设计。
---

## Abstract
Recent advances in multimodal large language models largely rely on CLIP-based visual encoders, which emphasize global semantic alignment but struggle with fine-grained visual understanding. In contrast, DINOv3 provides strong pixel-level perception yet lacks coarse-grained semantic abstraction, leading to limited multi-granularity reasoning. To address this gap, we propose Granulon, a novel DINOv3-based MLLM with adaptive granularity augmentation. Granulon introduces a text-conditioned granularity Controller that dynamically adjusts the visual abstraction level according to the semantic scope of the textual input, and an Adaptive Token Aggregation module that performs granularity-guided pooling and relation-aware clustering to produce compact, semantically rich visual tokens. This design enables unified "pixel-to-fine-to-coarse" reasoning within a single forward pass. Extensive and interpretable experiments demonstrate that Granulon improves accuracy by 30% and reduces hallucination by 20%, outperforming all visual encoders under identical settings. Code is available at the Supplementary.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：当前多模态大模型（MLLM）主要依赖 CLIP 类视觉编码器，其优势在于大规模图文对比学习带来的全局语义对齐，但在细粒度视觉理解、局部纹理和几何细节建模上存在不足。
- **另一类编码器的局限**：DINOv3 等像素级自监督编码器具有强像素级感知和关系结构建模能力，但缺乏粗粒度语义抽象，导致多粒度推理能力有限。
- **现有折中方案的不足**：CLIP+DINO 多编码器融合虽可兼顾全局与细节，但计算成本高，且未解决单一编码器内部“粗到细”粒度统一的问题。
- **论文核心主张**：不应继续沿用固定粗语义的 CLIP 范式，而应“唤醒”DINOv3 这类像素级编码器的语义抽象能力，通过文本条件自适应粒度控制，使单一编码器在单次前向中实现“像素—细粒度—粗粒度”的统一推理。
- **整体含义**：Granulon 将“视觉粒度”提升为可由文本问题动态控制的结构化维度，为 MLLM 提供一种新的视觉编码器增强路径：不是替换像素级编码器，而是为其注入任务自适应的语义层次。

## 2. 方法论

### 2.1 核心思想

- 以冻结的 DINOv3 作为像素级视觉编码器，保留其细节感知能力。
- 引入**文本条件粒度控制器（Granularity Controller）**：根据输入问题的语言复杂度和指代范围，预测最合适的视觉抽象层级。
- 引入**自适应 token 聚合模块（AdaTA）**：在预测粒度指导下进行池化、关系感知聚类和质量筛选，生成紧凑且语义丰富的多粒度视觉 token。
- 最终将像素级 token 与语义 token 拼接，经多模态投影后与文本嵌入一起送入 LLM，实现统一前向推理。

### 2.2 关键公式与流程

- 粒度假设空间定义为  
  \[
  \pi_\Theta=\{g_k\}_{k=1}^n,\quad g_k=(\alpha_k,\beta_k,\gamma_k)
  \]
  其中 \(\alpha_k\) 控制空间下采样强度，\(\beta_k\) 控制聚类基数，\(\gamma_k\) 控制多模态投影权重。
- 训练目标同时最大化两类 token 的贡献：
  - 像素级 token 的局部细节贡献；
  - AdaTA 生成的语义 token 的全局语义贡献。
- 最终损失为任务损失加两项正则：
  \[
  L=L_{\text{task}}+\lambda_d L_{\text{pixel}}+\lambda_t L_{\text{sema}}
  \]
- 整体融合形式可概括为：
  \[
  F_{\text{mix}}(I,T)=\Phi_{\gamma^*}[\;F\oplus A_{\pi_\theta}(F;T_e)\;]\oplus T_e
  \]
  即像素特征 \(F\) 与 AdaTA 语义 token \(A_{\pi_\theta}(F;T_e)\) 拼接后投影，再与文本嵌入融合。

### 2.3 文本条件粒度控制器

- 输入文本嵌入 \(T_e\)，经 LLM 第一层 \(L^{(1)}\) 提取语言上下文，再经池化—投影 \(\Psi_{\text{agg}}\) 和 MLP \(\Phi_{\text{MLP}}\) 输出粒度分布。
- 通过 softmax 得到各粒度候选概率，推理时取 argmax 得到 \(\alpha^*,\beta^*\)。
- 控制器使用 GPT-4o 标注的“文本—粒度”语料监督，学习问题语义范围与视觉抽象层级之间的映射。例如：
  - “图中有哪些动物？”偏向粗粒度全局配置；
  - “狗耳朵是什么颜色？”偏向细粒度局部配置。

### 2.4 AdaTA 三阶段

- **粒度引导池化**：根据 \(\alpha^*\) 选择池化核，对视觉特征和注意力场同步下采样；粗粒度时强下采样（如 \(4\times4\)），细粒度时接近恒等映射。
- **关系感知特征聚类**：在池化特征和注意力场上执行 mini-k-means，聚类数由 \(\beta^*\) 控制，距离同时考虑特征与注意力关系，使聚类中心兼具视觉与关系一致性。
- **特征细化与选择**：为每个簇计算质量分数，综合空间支持度、语义同质性和分散度惩罚，保留 Top-K 簇作为语义 token。
- 语义 token 与原始像素 token 拼接后经多模态适配器送入 LLM。

### 2.5 算法流程

- 对每个图像—文本样本：
  1.

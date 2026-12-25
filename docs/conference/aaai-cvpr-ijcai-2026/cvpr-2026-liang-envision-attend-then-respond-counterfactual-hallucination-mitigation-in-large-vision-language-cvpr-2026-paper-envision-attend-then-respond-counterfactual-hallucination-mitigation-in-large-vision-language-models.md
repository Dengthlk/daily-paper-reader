---
title: "Envision, Attend, Then Respond: Counterfactual Hallucination Mitigation in Large Vision-Language Models"
title_zh: 先构想、再关注、后回答：大视觉语言模型中的反事实幻觉缓解
authors: "Liang, Yuxuan, Shi, Fan, Zhu, Rui, Li, Xu, Chen, Xiaolei, Liu, Zhe, Li, Bin, Xue, Xiangyang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_Envision_Attend_Then_Respond_Counterfactual_Hallucination_Mitigation_in_Large_Vision-Language_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 借助视觉先验引导注意力指向反事实元素并用对比解码抑制幻觉
tldr: 当图像中的视觉证据与世界知识相冲突时，大视觉语言模型往往忽略图像而产生反事实幻觉。作者提出免训练框架EnAR，先用扩散先验对输入图像做潜在扰动生成视觉印象，再经模型视觉编码器比较原图与印象以定位反事实元素并构造填充输入，最后在回答阶段进行对比解码。实验表明该流程能有效引导注意力回到反事实视觉证据，降低幻觉并提升描述的视觉忠实度。该工作说明视觉先验可作为一种无需训练的注意力干预信号。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3013, \"height\": 1736}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 633, \"height\": 636}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 768, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 436, \"height\": 301}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1032, \"height\": 578}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 867, \"height\": 289}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 427, \"height\": 425}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 688, \"height\": 695}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 684, \"height\": 683}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 272, \"height\": 2148}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 1536, \"height\": 1236}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 528, \"height\": 526}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 657, \"height\": 401}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 768, \"height\": 766}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 768, \"height\": 766}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 8, \"index\": 23, \"width\": 792, \"height\": 790}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 8, \"index\": 24, \"width\": 1152, \"height\": 794}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 8, \"index\": 25, \"width\": 1152, \"height\": 794}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 8, \"index\": 26, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 8, \"index\": 27, \"width\": 989, \"height\": 688}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 512, \"height\": 512}]"
motivation: 当视觉证据与世界知识冲突时，大视觉语言模型常忽略图像证据而产生反事实幻觉。
method: 提出免训练EnAR框架，用扩散先验构造视觉印象以定位反事实元素并构造填充输入，再进行对比解码。
result: 实验显示该方法能有效引导注意力回到反事实视觉元素，降低幻觉并提升视觉忠实度。
conclusion: 表明借助视觉先验引导注意力是对抗反事实幻觉的可行免训练方案。
---

## Abstract
Large Vision-Language Models (LVLMs) often hallucinate when visual evidence conflicts with world knowledge, i.e., in counterfactual scenarios. We propose Envision-Attend-Respond (EnAR), a training-free framework that leverages visual priors to steer the model's attention toward counterfactual elements in the image. The Envision stage constructs a visual impression by invoking a diffusion prior to perform latent perturbations, yielding a prior-consistent counterpart of the input image. The Attend stage processes the original image and its visual impression through the LVLM's vision encoder to localize counterfactual elements, forming a corresponding padded input. The Respond stage performs contrastive decoding between the original and padded inputs to suppress bias and enhance visual understanding. Empirically, EnAR consistently mitigates hallucinations and improves response fidelity, achieving a 10.82% gain on VLMBias and an average 6.9% improvement on POPE, demonstrating robustness across both counterfactual and general hallucination settings. Moreover, the framework remains effective across heterogeneous LVLM architectures, offering a new perspective for hallucination governance in multimodal reasoning.

---

## 论文详细总结（自动生成）

# 论文总结：Envision, Attend, Then Respond: Counterfactual Hallucination Mitigation in Large Vision-Language Models

## 1. 核心问题与整体含义

- **研究问题**：大视觉语言模型（LVLMs）在**反事实场景**中容易产生幻觉，即当图像中的视觉证据与模型内部的世界知识/常识先验相冲突时，模型倾向于依赖语言先验而忽略真实视觉内容。
- **典型例子**：图像中是一只五条腿的羊驼，但模型回答“羊驼有四条腿”，因为语言先验压倒了视觉证据。
- **背景与动机**：
  - LVLMs 通过视觉编码器与 LLM 对齐，在图像描述、VQA、多模态对话等任务上表现突出，但仍频繁出现与视觉内容不一致的幻觉。
  - 反事实幻觉尤其危险：在自动驾驶、医学图像分析等安全关键场景中会严重损害可靠性。
  - 现有幻觉缓解方法多针对一般幻觉，如数据增强、多视觉编码器、强化学习、对比解码等，但**很少专门定位并处理反事实元素**。
  - 作者受人类认知启发：人类会基于长期视觉经验形成“视觉印象”，当实际场景与印象冲突时，会将注意力转向异常/反事实区域，并进行对比性推理。
- **整体含义**：论文提出一种**免训练**框架 EnAR，利用扩散模型内化的视觉先验构造“视觉印象”，再通过注意力差异和不确定性定位反事实元素，最后用对比解码抑制幻觉。其意义在于提供了一种不额外训练 LVLM、可跨模型架构使用的反事实幻觉治理思路。

## 2. 方法论：核心思想、关键技术细节与流程

### 2.1 核心思想

EnAR（Envision-Attend-Respond）包含三个阶段：

1. **Envision（构想）**：利用扩散模型的视觉先验，对输入图像进行潜在空间扰动，生成一个“更符合常识先验”的视觉印象，同时估计像素级不确定性图。
2. **Attend（关注）**：将原图与视觉印象分别送入 LVLM 的视觉编码器，比较注意力分布差异，并结合不确定性图定位反事实 token。
3. **Respond（回答）**：用 `<pad>` 替换反事实 token 构造“填充输入”，再对原始输入与填充输入进行对比解码，抑制先验偏差、增强视觉证据。

### 2.2 Envision：视觉印象生成

- 使用预训练扩散模型（实验中为 **Stable Diffusion v1.5**）作为视觉先验来源。
- 通过 VAE 将输入图像 \(V\) 编码为潜在表示 \(z_0\)，再用 **DDIM 前向过程**反演到扩散步 \(T\)。
- 在潜在空间进行**退火 Langevin 动力学扰动**：
  - 使用 Tweedie 估计器近似梯度场 \(\nabla_{z_T}\log p(z_T)\)；
  - 迭代更新潜在变量，使其向更高视觉先验概率区域移动；
  - 实验设置：总步数 \(T_{\max}=50\)，在 \(T=30\) 处扰动，Langevin 迭代 \(M=10\)，步长退火，温度 \(\rho=0.1\)。
- 扰动后通过 DDIM 反向过程解码，得到视觉印象 \(\hat V\)。
- **不确定性估计**：
  - 对同一潜在表示进行 \(K\) 次扰动，生成 \(K\) 个视觉印象；
  - 计算每个像素位置跨样本的方差，形成不确定性图 \(U\)；
  - 选择与输入图像偏差最大的印象作为最终视觉印象。
- 目的：保留正常区域结构，同时将不合常理区域推向更符合视觉先验的形态。

### 2.3 Attend：反事实元素定位

- 从 LVLM 视觉编码器的第 \(L\) 层提取注意力：
  - 对含 `cls` token 的模型，提取 `cls` 对 patch token 的注意力；
  - 对 Qwen-VL 等无 `cls` token 的模型，对各 token 的 incoming attention 求和并按头平均。
- 计算原图与视觉印象的注意力绝对差：
  \[
  \Delta A = |\text{Attn}^{(L)}(V) - \text{Attn}^{(L)}(\hat V)|
  \]
  差异大的 token 被视为可能对应反事实元素。
- 选择注意力差异 top-\(K\%\) token 构成集合 \(H_{\text{attn}}\)；同时将不确定性图 top 5% 位置映射到 token 构成 \(H_{\text{unc}}\)。
- 最终反事实 token 集合为二者并集：
  \[
  H = H_{\text{attn}} \cup H_{\text{unc}}
  \]
- 将原始视觉 embedding 中索引属于 \(H\) 的 token 替换为模型内置 `<pad>` token，得到填充输入 \(v'\)。
- 实验固定：使用视觉编码器第 6 层，padding token 比例为 10%。

### 2.4 Respond：对比解码

- 对原始视觉输入 \(v\) 和填充输入 \(v'\)，分别计算下一 token 的 logits。
- 采用与 VCD 类似的对比解码：
  \[
  p(y|x,v,v') = (1+\alpha)p(y|x,v) - \alpha p(y|x,v')
  \]
  其中 \(\alpha\) 控制对比抑制强度。
- 直观理解：填充输入中反事实区域被遮蔽，模型对其预测更依赖先验；通过对比可削弱先验驱动的 token，突出原始视觉证据支持的 token。

## 3. 实验设计

### 3.1 基线模型

在三个异构 LVLM 上验证：

- **InternVL3.5-8B**
- **Qwen2.5VL-7B**
- **LLaVA-v1.5-7B**

### 3.2 数据集 / Benchmark

共使用五个基准：

1. **VLMBias**：专门测试反事实视觉幻觉，包含动物、棋子、旗帜、游戏棋盘、Logo、视错觉、图案网格等类别。
2. **PhD**：使用其中的 Counting 子集，适合反事实计数场景。
3. **WHOOPS**：反常识/组合图像基准，论文将 26 类归为 Social、Natural、Symbolic 三类。
4. **HallusionBench**：评估语言幻觉与视觉错觉，报告 aAcc、fAcc、qAcc。
5. **POPE**：基于 MSCOCO 的通用对象幻觉基准，包含 Random、Popular、Adversarial 三种设置。

### 3.3 对比方法

与以下解码级幻觉缓解方法比较：

- Regular（原始解码）
- VCD
- M3ID
- RITUAL
- DeGF
- AGLA
- EnAR（本文方法）

作者称按各方法论文中的最佳配置复现，并基于公开代码和文档实现，以保证公平比较。

### 3.4 主要实验类型

- 主实验：3 个模型 × 5 个基准 × 多种对比方法。
- 消融实验：
  - 去掉不确定性图；
  - 去掉视觉印象；
  - 完整 EnAR。
- 超参数/机制分析：
  - 视觉编码器层选择；
  - padding token 比例；
  - 使用 HKU-IS 显著目标检测数据集分析不同层注意力与显著区域的 IoU。
- 定性案例研究：展示五腿羊驼、Logo 点数等反事实案例。

## 4. 资源与算力

- 论文正文**未明确说明**使用的 GPU 型号、数量、训练时长或总计算量。
- 方法本身是**免训练**的，不需要对 LVLM 进行额外训练；但推理阶段需要：
  - 运行 Stable Diffusion v1.5 进行 DDIM 反演、多次潜在扰动和反向解码；
  - 对原图和视觉印象分别提取视觉编码器注意力；
  - 进行两次前向/对比解码。
- 因此其额外推理成本主要来自扩散模型和多次扰动采样。正文提到附录 E 有效率分析及降低推理成本的潜在方案，但提供的文本中未给出具体算力数据。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖 3 个模型、5 个基准、6 个对比方法 + 本文方法，规模较充分。
  - 消融实验在 3 个模型上分别考察不确定性图和视觉印象的贡献，并同时报告 VLMBias 与 POPE 指标。
  - 额外分析了编码器层、padding 比例，并在 4,447 个 HKU-IS 样本上计算注意力与显著区域的 IoU。
  - 提供定性案例可视化。
- **充分性评价**：
  - 多模型、多基准、多对比方法，且包含反事实与通用幻觉场景，整体较充分。
  - 消融实验能够支持“视觉印象”和“不确定性图”均有贡献的结论。
  - 对比方法覆盖主流免训练解码方法，复现方式说明较清楚。
- **客观性与公平性注意点**：
  - 作者声称按原论文最佳配置复现，但不同方法的超参数、扩散模型开销和实现细节可能仍存在差异。
  - 部分结果提升幅度较小，且未报告统计显著性检验或多次运行方差。
  - VLMBias 中 Chess Pieces 类别所有方法均为 0，说明该类别对当前模型几乎不可解，可能影响总体结论的细分解释。
  - 缺少与闭源大模型或更大规模 LVLM 的对比。

## 6. 主要结论与发现

- EnAR 在三个异构 LVLM 上均能稳定缓解反事实幻觉和通用幻觉。
- 在 **VLMBias** 上：
  - InternVL3.5-8B：19.83% → 31.36%，提升约 11.53 个百分点；
  - Qwen2.5VL-7B：22.63% → 28.02%；
  - LLaVA-v1.5-7B：16.92% → 22.20%。
  - 摘要报告总体约 **10.82%** 的增益。
- 在 **POPE** 上平均提升约 **6.9%**，在 Random/Popular/Adversarial 三种设置下均优于对比方法，尤其在 LLaVA 上 F1 提升明显。
- 在 **WHOOPS** 上提升显著，例如 InternVL3.5-8B 从 62.45% 提升到 74.15%，Qwen2.5VL-7B 从 49.34% 提升到 61.32%。
- 在 **HallusionBench** 上也有稳定提升，说明方法对语言幻觉和视觉错觉均有一定帮助。
- 在 **PhD Counting** 上提升相对有限，但总体仍保持正向。
- 消融表明：
  - 视觉印象是定位反事实元素的关键；
  - 不确定性图提供补充定位信号；
  - 两者结合效果最佳。
- 层选择分析表明：较浅层（约第 6 层）注意力更集中于具体物体特征，更适合定位反事实元素；中深层注意力容易漂移。
- Padding 比例分析表明 10% 左右效果最佳：过少无法覆盖反事实区域，过多会造成信息分散。
- 案例显示 EnAR 能识别额外腿、Logo 点数等异常，并将回答纠正为符合图像证据的内容。

## 7. 优点

- **免训练、模型无关**：不需要修改或微调 LVLM，可直接用于不同架构的模型。
- **仿人认知的三阶段设计**：Envision–Attend–Respond 逻辑清晰，将“先验印象—注意力冲突—对比回答”串联起来。
- **视觉先验利用方式新颖**：不是简单加噪或裁剪图像，而是通过扩散模型潜在扰动生成“先验一致的视觉印象”，并利用多次扰动估计不确定性。
- **定位机制较精细**：结合视觉编码器注意力差异和像素级不确定性，形成 token 级反事实定位，并用 `<pad>` 构造精确对比输入。
- **实验覆盖较广**：同时评估反事实幻觉（VLMBias、PhD、WHOOPS）、视觉错觉/语言幻觉（HallusionBench）和通用对象幻觉（POPE），并在三个模型族上验证。
- **消融与机制分析较完整**：对视觉印象、不确定性图、编码器层和 padding 比例均做了分析。
- **定性可视化直观**：能够展示反事实区域定位和回答纠正过程。

## 8. 不足与局限

- **推理开销较高**：虽然免训练，但需要额外运行扩散模型、多次潜在扰动和多次视觉编码，实际部署成本可能显著高于普通解码；正文未给出具体 GPU 资源和延迟数据。
- **依赖扩散先验的质量**：视觉印象由 Stable Diffusion v1.5 生成，若扩散模型先验本身有偏差、生成质量不足或对某些领域不适用，可能影响反事实定位。
- **超参数固定**：第 6 层和 10% padding 比例在所有模型上固定，虽做了分析，但不同架构、分辨率或任务下可能需要重新调整。
- **实验模型规模有限**：仅评估 7B–8B 开源模型，未覆盖更大规模模型或闭源模型，结论的外推性有限。
- **部分基准提升有限**：PhD Counting 提升较小，Chess Pieces 类别所有方法均为 0；在强基线 Qwen/InternVL 的 POPE 上提升幅度也较温和。
- **缺少统计显著性与多次运行报告**：未说明随机种子、方差或置信区间，部分小幅度提升的稳健性仍需验证。
- **对比公平性仍有潜在差异**：不同对比解码方法的最佳超参数和实现细节不同，复现结果可能受实现影响。
- **反事实定义与覆盖范围有限**：基准主要覆盖特定类型反事实（计数、Logo、常识异常等），对真实开放场景中的复杂反事实推理覆盖仍有限。
- **可能引入副作用**：用 `<pad>` 遮蔽 token 和对比解码可能在某些正常场景中过度抑制先验，导致回答不自然或信息丢失；论文缺少失败案例和人工评估。

（完）

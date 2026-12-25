---
title: "Beyond the Global Scores: Fine-Grained Token Grounding as a Robust Detector of LVLM Hallucinations"
title_zh: 超越全局打分：以细粒度token grounding 作为LVLM幻觉的鲁棒检测器
authors: "Nguyen, Tuan Dung, Ho, Minh Khoi, Chen, Qi, Xie, Yutong, Nguyen, Cam-Tu, Nguyen, Minh Khoi, Nguyen, Dang Huy Pham, van den Hengel, Anton, Verjans, Johan, Le Nguyen, Phi, Phan, Vu Minh Hieu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Nguyen_Beyond_the_Global_Scores_Fine-Grained_Token_Grounding_as_a_Robust_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 基于图像块的细粒度token grounding揭示会绕过全局幻觉检测器的分散弱相关
tldr: 现有LVLM幻觉检测方法多依赖整图层面的粗粒度相关性度量，但幻觉token可能在多个局部区域呈现微弱而分散的相关性，聚合后得到虚高的整体相关度从而逃过检测。作者提出一个关键观察：忠实的物体token必须在某一具体图像区域中被强 grounding，并据此设计了patch级细粒度token grounding幻觉检测框架。实验表明该框架比全局打分方法更稳健地识别幻觉token。该工作为细粒度视觉 grounding 与幻觉检测的关联提供了新证据。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 706, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 710, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 640, \"height\": 479}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 707, \"height\": 533}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 670, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 660, \"height\": 530}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 527, \"height\": 457}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 712, \"height\": 531}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 711, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 639, \"height\": 479}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 512, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 512, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 512, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 643, \"height\": 636}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 623, \"height\": 613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 656, \"height\": 642}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 4, \"index\": 20, \"width\": 656, \"height\": 650}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 677, \"height\": 650}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 677, \"height\": 673}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 677, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 4, \"index\": 24, \"width\": 683, \"height\": 666}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 422, \"height\": 328}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 438, \"height\": 351}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 4, \"index\": 27, \"width\": 439, \"height\": 336}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 4, \"index\": 28, \"width\": 441, \"height\": 329}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 4, \"index\": 29, \"width\": 509, \"height\": 548}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 4, \"index\": 30, \"width\": 538, \"height\": 456}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 4, \"index\": 31, \"width\": 551, \"height\": 222}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 4, \"index\": 32, \"width\": 608, \"height\": 604}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 4, \"index\": 33, \"width\": 608, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 4, \"index\": 34, \"width\": 614, \"height\": 610}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 4, \"index\": 35, \"width\": 608, \"height\": 616}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 4, \"index\": 36, \"width\": 612, \"height\": 610}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 4, \"index\": 37, \"width\": 608, \"height\": 606}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 4, \"index\": 38, \"width\": 516, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 7, \"index\": 39, \"width\": 618, \"height\": 620}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 7, \"index\": 40, \"width\": 614, \"height\": 614}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 7, \"index\": 41, \"width\": 612, \"height\": 616}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 7, \"index\": 42, \"width\": 616, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 7, \"index\": 43, \"width\": 614, \"height\": 614}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 7, \"index\": 44, \"width\": 602, \"height\": 612}]"
motivation: 现有幻觉检测依赖整图级粗粒度相关性度量，幻觉token在多个局部区域呈分散弱相关从而逃过检测。
method: 基于忠实物体token必须强 grounding 于具体图像区域的观察，提出patch级细粒度token grounding幻觉检测框架。
result: 实验显示该框架相比全局相关性打分方法能更稳健地识别LVLM的幻觉token。
conclusion: 表明细粒度局部grounding是提升多模态幻觉检测可靠性的关键信号。
---

## Abstract
Large vision-language models (LVLMs) achieve strong performance on visual reasoning tasks but remain highly susceptible to hallucination. Existing detection methods predominantly rely on coarse, whole-image measures of how an object token relates to the input image. This global strategy is limited: hallucinated tokens may exhibit weak but widely scattered correlations across many local regions, which aggregate into deceptively high overall relevance, thus evading the current global hallucination detectors. We begin with a simple yet critical observation: a faithful object token must be strongly grounded in a specific image region. Building on this insight, we introduce a patch-level hallucination detection framework that examines fine-grained token-level interactions across model layers. Our analysis uncovers two characteristic signatures of hallucinated tokens: (i) they yield diffuse, non-localized attention patterns, in contrast to the compact, well-focused attention and (ii) they fail to exhibit meaningful semantic alignment with any visual region. Guided by these findings, we develop a lightweight and interpretable detection method that leverages patch-level statistical features, combined with hidden-layer representations. Our approach achieves up to 90% accuracy in token-level hallucination detection, demonstrating the superiority of fine-grained structural analysis for detecting hallucinations.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：LVLM（如 LLaVA、Qwen-VL、InternVL 等）在视觉问答、图像描述等任务上表现强，但仍易产生**对象幻觉**，即描述图像中不存在的对象或属性，影响机器人与医疗等高风险场景的可信度。
- **核心问题**：现有 token 级幻觉检测多采用**整图级/全局统计**，例如汇总所有图像 patch 的注意力、使用输出概率或外部嵌入相似度。作者指出，这种粗粒度方法存在根本缺陷：幻觉 token 可能在许多局部区域呈现**微弱但分散的相关性**，全局聚合后形成“虚高”的整体相关性，从而逃过检测；注意力 sink 等噪声也会干扰全局打分。
- **核心观察**：一个忠实的对象 token 必须**强 grounding 于某个具体图像区域**；因此检测应超越整图统计，考察 token 与单个 patch 的细粒度对齐。
- **整体含义**：论文将幻觉检测从“全局相关性打分”推进到“patch 级结构分析”，通过注意力空间分布与跨模态语义对齐两类内部信号，构建轻量、可解释的 token 级检测器。

## 2. 方法论

### 2.1 核心思想
- 对每个生成的对象 token，跨 Transformer 层提取两类 patch 级特征：
  1. **注意力是否聚焦于局部区域**；
  2. **token 隐藏表示是否与某些视觉 patch 语义对齐**。
- 真实 token 应表现为“紧凑、局部化注意力 + 高局部语义相似度”；幻觉 token 则表现为“分散注意力 + 弱/无局部语义对齐”。

### 2.2 关键技术一：Attention Dispersion Score（ADS）
- 对 token \(t\) 在层 \(n\)，先对多头注意力取平均，得到 patch 级注意力图 \(\bar A_t^{(n)}\)。
- 保留注意力最高的 top-\(x\%\) patch（经验值 \(x=10\)）作为前景候选。
- 对保留 patch 做 **8-连通分量**分组，并抑制面积小于阈值 \(\tau_{\text{ADS}}\) 的孤立小 blob，以过滤注意力 sink 等噪声。
- 计算两个信号：
  - **前景质量** \(m_t^{(n)}\)：有效连通分量捕获的注意力总量；
  - **背景熵** \(\hat H_t^{(n)}\)：对前景之外的残差注意力重新归一化后计算归一化 Shannon 熵。
- 最终：
  \[
  \text{ADS}_t^{(n)}=(1-m_t^{(n)})\cdot \hat H_t^{(n)}
  \]
- 低 ADS 表示注意力集中在连贯前景且背景安静；高 ADS 表示注意力分散、残余噪声大，更可能是幻觉。

### 2.3 关键技术二：Cross-modal Grounding Consistency（CGC）
- 在层 \(n\)，计算 token 隐藏向量 \(h_t^{(n)}\) 与每个视觉 patch 向量 \(v_p^{(n)}\) 的余弦相似度。
- 取相似度最高的 top-\(k\) patch，平均得到 token 的局部 grounding 分数：
  \[
  C_t^{(n)}=\frac{1}{k}\sum_{p\in T_t^{(n)}} S_{t,p}^{(n)}
  \]
- 真实 token 通常在相关区域出现尖锐相似度峰值；幻觉 token 对所有 patch 的相似度都弱或分散。

### 2.4 检测器
- 对每个 token，拼接所有层的 ADS 与 CGC：
  \[
  f_t=[\text{ADS}_t \,\|\, C_t]\in \mathbb{R}^{2L}
  \]
- 使用轻量监督分类器（XGBoost、Random Forest、MLP）判断 token 是 grounded 还是 hallucinated。
- 方法不依赖外部视觉模型，直接利用 LVLM 内部注意力和隐藏表示，具有可解释性。

## 3. 实验设计

- **数据集/场景**：
  - **MS COCO 2014 验证集子集**：随机选取 4000 张图像，90/10 训练/测试划分；prompt 为 “Describe this image”，贪婪解码；使用 GPT-4o 结合图像、COCO 人工描述和真值对象列表进行 token 级真/幻觉标注，排除非视觉功能词。
  - **POPE**：Yes/No 问答格式；正确回答视为真实样本，错误回答视为幻觉；用 “Yes” token 计算 ADS，用问题中提及的对象 token 计算 CGC；类别高度不平衡（3339 真 vs. 217 幻觉，约 6.1%），报告 5 折验证后的幻觉类 F1 和 AUC。
- **模型**：LLaVA-1.5-7B、Qwen2.5-VL-7B、InternVL-2.5-8B。
- **对比基线**：HalLoc、MetaToken（LR/GB）、SVAR、DHCP、ProjectAway。
- **评价指标**：Precision、Recall、F1、AUC；POPE 因类别不平衡主要报告 F1 和 AUC。
- **消融**：分别使用 ADS、CGC 及二者组合，在三个 LVLM 上比较 AUC/F1；另用 ADS、CGC 单独训练线性分类器验证各自判别力。
- **分析性实验**：跨层注意力熵和 patch 相似度的真/幻觉分布，附 p 值；可视化真实与幻觉 token 的注意力图和相似度热图。

## 4. 资源与算力

- 论文正文**未明确说明**使用的 GPU 型号、数量、训练时长或总计算开销；只提到对机器学习和骨干 LVLM 做了超参数调优，并声明代码可用。
- 因此无法从给定文本判断其实际算力消耗与训练成本；这属于报告不充分之处。

## 5. 实验数量与充分性

- **实验组数**：
  - 主实验表 2：3 个 LVLM × 6 类方法（含本文 3 种分类器）的 token 级检测对比；
  - POPE 表 3：LLaVA-1.5-7B 上与 5 个基线对比；
  - 消融表 4：3 个模型 × ADS/CGC/组合；
  - 表 1 和图 7：ADS、CGC 单独线性分类器在 3 个模型上的验证；
  - 图 5、图 8：跨层真/幻觉特征分布与显著性分析；
  - 图 4、图 9：注意力与相似度可视化案例。
- **充分性判断**：
  - **较充分之处**：覆盖 3 个代表性 LVLM、2 类任务（开放描述与 Yes/No）、多种基线和互补性消融，且报告了 AUC/F1/PR/RC，整体实验链条较完整。
  - **仍需谨慎之处**：数据集主要限于 MS COCO 子集与 POPE；模型规模集中在 7B–8B；POPE 幻觉类样本极少，F1 绝对值仅 0.41，说明极不平衡场景下仍具挑战；未系统报告跨域、长文本、属性/关系幻觉、黑盒模型、计算延迟和超参数敏感性。基线调参公平性细节主要在补充材料，正文难以完全核验。

## 6. 主要结论与发现

- 幻觉 token 具有两个稳定特征：
  1. **注意力分散**：在多个不相关 patch 上弥散分布，ADS 高；真实 token 注意力紧凑、局部化，ADS 低。
  2. **跨模态 grounding 弱**：与任何视觉区域都缺乏强语义对齐，CGC 低；真实 token 在对应区域出现高相似度峰值。
- 这些差异在**早层和中层**最明显，深层因语言先验增强而减弱；中层平均有助于跨模型稳定分离。
- ADS 与 CGC **互补**：单独使用已有较好效果，组合后带来约 3–6% 的提升；可覆盖“注意力集中但语义不对齐”或“注意力分散但偶然匹配”的不同失败模式。
- 检测器在 MS COCO 图像描述任务上达到约 0.8–0.9 的 F1，最高约 0.90 F1、0.94 AUC，优于 HalLoc、MetaToken、SVAR、DHCP、ProjectAway 等基线；在 POPE 上 F1=0.41、AUC=0.75，优于第二名基线。
- 作者据此认为，许多幻觉主要源于**对语言先验的过度依赖**，而非视觉编码器完全失效；细粒度局部 grounding 是更稳健的检测信号。

## 7. 优点

- **视角新颖**：明确指出全局统计会被“分散弱相关”欺骗，将幻觉检测转化为 patch 级结构分析。
- **指标可解释**：ADS 直接刻画注意力空间紧凑性，CGC 直接刻画 token-patch 语义对齐，均具有明确物理含义。
- **抗注意力 sink 设计**：通过 top-\(x\)% 保留、连通分量分组和小 blob 抑制，降低噪声区域对检测的干扰。
- **轻量且通用**：仅需 LVLM 内部注意力和隐藏层特征，分类器为 XGB/RF/MLP，不依赖大型外部模型。
- **实验较扎实**：跨三个 LVLM、两个任务、多个基线和消融，验证了指标互补性与跨模型一致性。
- **可视化与统计并重**：既有跨层定量分布和 p 值，也有真实/幻觉 token 的注意力与相似度热图，解释性较强。

## 8. 不足与局限

- **监督标签依赖**：MS COCO 的 token 级标签由 GPT-4o 辅助生成，可能引入标注噪声或偏差；POPE 的幻觉标签由模型回答对错构造，未必等同于严格语义幻觉。
- **需要模型内部访问**：方法依赖注意力权重和隐藏层表示，难以直接用于仅提供 API 的黑盒 LVLM。
- **超参数与计算成本未充分分析**：top-\(x\)%、连通分量面积阈值、top-\(k\)、层选择等超参数的影响未系统报告；检测器训练和推理开销、延迟未量化。
- **数据集与任务覆盖有限**：主要验证 MS COCO 图像描述和 POPE Yes/No；对长描述、多对象复杂场景、属性/关系幻觉、跨域图像、多语言及不同分辨率 patch 网格的鲁棒性仍待验证。
- **模型规模有限**：仅覆盖 7B–8B 级开源 LVLM，未验证更大模型或不同架构的泛化性。
- **POPE 结果绝对值偏低**：类别极度不平衡下 F1 仅 0.41，说明实际部署仍需改进；AUC 0.75 也表明区分能力有限。
- **深层信号减弱**：CGC/ADS 在深层因语言先验主导而分离度下降，方法主要依赖早中层特征，对层选择可能敏感。
- **因果解释需谨慎**：作者将幻觉归因于语言先验过依赖，但实验主要是相关性分析，未完全排除视觉编码器、训练数据或解码策略等因素。

（完）

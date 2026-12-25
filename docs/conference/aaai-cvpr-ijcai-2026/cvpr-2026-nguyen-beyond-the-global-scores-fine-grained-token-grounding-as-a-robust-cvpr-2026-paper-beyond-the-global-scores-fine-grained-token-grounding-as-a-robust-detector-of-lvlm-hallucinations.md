---
title: "Beyond the Global Scores: Fine-Grained Token Grounding as a Robust Detector of LVLM Hallucinations"
title_zh: 超越全局分数：细粒度Token定位作为LVLM幻觉的稳健检测器
authors: "Nguyen, Tuan Dung, Ho, Minh Khoi, Chen, Qi, Xie, Yutong, Nguyen, Cam-Tu, Nguyen, Minh Khoi, Nguyen, Dang Huy Pham, van den Hengel, Anton, Verjans, Johan, Le Nguyen, Phi, Phan, Vu Minh Hieu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Nguyen_Beyond_the_Global_Scores_Fine-Grained_Token_Grounding_as_a_Robust_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 基于图像块级定位的细粒度Token grounding检测幻觉
tldr: 现有LVLM幻觉检测依赖整图级别的全局相关性分数，而幻觉Token可能在多个局部区域呈弱相关并被聚合为虚高分数。本文指出忠实物体Token应强定位于特定图像区域，据此提出图像块级的细粒度Token定位检测框架。实验表明该方法比全局指标更稳健地识别幻觉，为细粒度视觉感知缺陷诊断提供了新工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 706, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 710, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 640, \"height\": 479}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 707, \"height\": 533}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 670, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 660, \"height\": 530}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 527, \"height\": 457}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 712, \"height\": 531}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 711, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 639, \"height\": 479}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 512, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 512, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 512, \"height\": 389}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 643, \"height\": 636}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 623, \"height\": 613}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 656, \"height\": 642}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 4, \"index\": 20, \"width\": 656, \"height\": 650}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 677, \"height\": 650}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 677, \"height\": 673}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 677, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 4, \"index\": 24, \"width\": 683, \"height\": 666}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 422, \"height\": 328}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 438, \"height\": 351}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 4, \"index\": 27, \"width\": 439, \"height\": 336}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 4, \"index\": 28, \"width\": 441, \"height\": 329}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 4, \"index\": 29, \"width\": 509, \"height\": 548}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 4, \"index\": 30, \"width\": 538, \"height\": 456}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 4, \"index\": 31, \"width\": 551, \"height\": 222}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 4, \"index\": 32, \"width\": 608, \"height\": 604}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 4, \"index\": 33, \"width\": 608, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 4, \"index\": 34, \"width\": 614, \"height\": 610}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 4, \"index\": 35, \"width\": 608, \"height\": 616}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 4, \"index\": 36, \"width\": 612, \"height\": 610}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 4, \"index\": 37, \"width\": 608, \"height\": 606}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 4, \"index\": 38, \"width\": 516, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 7, \"index\": 39, \"width\": 618, \"height\": 620}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 7, \"index\": 40, \"width\": 614, \"height\": 614}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 7, \"index\": 41, \"width\": 612, \"height\": 616}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 7, \"index\": 42, \"width\": 616, \"height\": 612}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 7, \"index\": 43, \"width\": 614, \"height\": 614}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-nguyen-beyond-the-global-scores-fine-grained-token-grounding-as-a-robust-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 7, \"index\": 44, \"width\": 602, \"height\": 612}]"
motivation: 全局相关性分数会掩盖分散的弱相关幻觉Token，导致现有检测方法失效。
method: 提出图像块级细粒度Token定位框架，检验物体Token是否强定位于特定区域。
result: 在幻觉检测任务上，块级定位方法显著优于依赖全局分数的检测基线。
conclusion: 揭示细粒度区域定位是诊断LVLM幻觉的关键信号。
---

## Abstract
Large vision-language models (LVLMs) achieve strong performance on visual reasoning tasks but remain highly susceptible to hallucination. Existing detection methods predominantly rely on coarse, whole-image measures of how an object token relates to the input image. This global strategy is limited: hallucinated tokens may exhibit weak but widely scattered correlations across many local regions, which aggregate into deceptively high overall relevance, thus evading the current global hallucination detectors. We begin with a simple yet critical observation: a faithful object token must be strongly grounded in a specific image region. Building on this insight, we introduce a patch-level hallucination detection framework that examines fine-grained token-level interactions across model layers. Our analysis uncovers two characteristic signatures of hallucinated tokens: (i) they yield diffuse, non-localized attention patterns, in contrast to the compact, well-focused attention and (ii) they fail to exhibit meaningful semantic alignment with any visual region. Guided by these findings, we develop a lightweight and interpretable detection method that leverages patch-level statistical features, combined with hidden-layer representations. Our approach achieves up to 90% accuracy in token-level hallucination detection, demonstrating the superiority of fine-grained structural analysis for detecting hallucinations.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）在图像描述、视觉问答等任务上表现强，但仍容易产生**物体幻觉**，即描述图像中不存在的物体或属性。此类错误在机器人、医疗等高风险场景中危害较大。
- **现有方法的核心局限**：主流幻觉检测方法采用**整图级/全局统计**，例如汇总所有图像块注意力、分析前序 token 注意力、输出概率或使用外部模型计算嵌入相似度。它们衡量的是“文本 token 与整张图的相关性”，而非“是否定位于某个具体图像区域”。
- **论文的关键观察**：幻觉 token 可能在许多局部区域呈现**弱但分散**的相关性；这些信号被全局聚合后可能形成虚高的整体相关性，从而绕过现有检测器。相反，一个真实存在的物体 token 应当与图像中某个**具体区域**强对齐。
- **整体含义**：论文主张将幻觉检测从“全局相关性分数”推进到**图像块级、token 级的细粒度视觉定位分析**，并据此构建轻量、可解释的检测器。

## 2. 方法论：核心思想与关键技术

- **核心思想**：通过分析 LVLM 内部各层中文本 token 对图像 patch 的注意力空间结构，以及文本隐藏表示与 patch 表示的语义对齐程度，判断该 token 是否被视觉证据充分 grounding。
- **两个核心指标**：
  - **Attention Dispersion Score, ADS（注意力分散分数）**：
    - 对每个生成 token、每一层，先将各注意力头在图像 patch 上的注意力图取平均。
    - 保留 top-x% 的高响应 patch（论文经验设置 \(x=10\)）。
    - 对保留 patch 做 **8-连通域分组**，并抑制面积小于阈值 \(\tau_{\text{ADS}}\) 的孤立小块，以过滤 attention sink/噪声。
    - 计算有效前景连通域所捕获的注意力质量 \(m_t^{(n)}\)，并对背景 patch 的残余注意力重归一化后计算归一化 Shannon 熵 \(\hat H_t^{(n)}\)。
    - 最终：
      \[
      ADS_t^{(n)}=(1-m_t^{(n)})\cdot \hat H_t^{(n)}
      \]
    - 直观含义：**低 ADS** 表示注意力集中在紧凑、连贯的前景区域，更像真实物体；**高 ADS** 表示注意力分散、背景噪声大，更像幻觉。
  - **Cross-modal Grounding Consistency, CGC（跨模态定位一致性）**：
    - 在每一层计算文本 token 隐藏表示与各图像 patch 表示的余弦相似度。
    - 对每个 token 的 patch 相似度图取 top-k patch 的平均相似度，作为该层的 grounding 分数 \(C_t^{(n)}\)。
    - 直观含义：真实 token 应在对应物体区域出现**局部相似度峰值**；幻觉 token 则与所有区域都缺乏强语义对齐。
- **检测器构建**：
  - 对每个 token，将各层的 ADS 与 CGC 分别组成向量，并拼接为 \(2L\) 维特征：
    \[
    f_t=[ADS_t \| C_t]
    \]
  - 使用轻量监督分类器判断 token 为“真实物体”或“幻觉物体”。
  - 论文评估了 **XGBoost、Random Forest、MLP** 三类分类器，并进行超参数调优。
- **方法特点**：不依赖外部视觉定位模型，主要利用 LVLM 内部注意力和隐藏表示；特征具有可解释性；通过连通域和 attention sink 抑制增强对全局聚合误判的鲁棒性。

## 3. 实验设计

- **数据集与场景**：
  - **MS COCO 2014 图像描述**：从验证集随机选取 4000 张图像，按 90/10 划分训练/测试；LVLM 使用固定提示 “Describe this image.”，默认贪心解码。
  - **POPE 基准**：采用 Yes/No 问答格式；将 LVLM 正确回答视为真实样本，错误回答视为幻觉样本。ADS 使用 “Yes” token，CGC 使用问题中提到的物体 token。
- **标签构造**：
  - COCO 上使用 CHAIR 并结合 **GPT-4o** 进行 token/物体短语级标注；提供图像、COCO 人工描述和真实物体列表以辅助事实 grounding。
  - 非视觉 token（如功能词）不参与训练和推理。
  - POPE 中类别极不平衡：约 3339 个真实样本、217 个幻觉样本，幻觉类约 6.1%。
- **评估模型**：LLaVA-1.5-7B、Qwen2.5-VL-7B、InternVL-2.5-8B；POPE 实验主要在 LLaVA-1.5-7B 上进行。
- **对比基线**：HalLoc、MetaToken（LR/GB）、SVAR、DHCP、ProjectAway。
- **评价指标**：COCO 上报告 Precision、Recall、F1、AUC；POPE 因类别不平衡主要报告幻觉类 F1 和 AUC，并进行 5 折验证。
- **消融与机制分析**：
  - 分别评估 ADS、CGC 及二者组合的检测效果。
  - 分析不同层上真实 token 与幻觉 token 的注意力熵和 patch 相似度差异。
  - 提供注意力图/相似度图定性可视化，以及单指标线性分类器结果。

## 4. 资源与算力

- 论文正文与所给文本中**未明确报告 GPU 型号、数量、训练时长、显存占用或能耗**。
- 仅提到研究受 Hanoi University of Science and Technology 基金资助；实现细节称在补充材料中，但所给文本未包含具体算力信息。
- 因此无法从本文判断其实际计算成本，只能推断分类器本身较轻盈，但特征提取需要对多个 LVLM 层进行注意力与隐藏表示分析。

## 5. 实验数量与充分性

- **实验规模概览**：
  - 主实验覆盖 **2 个任务/数据集**：MS COCO 图像描述和 POPE。
  - COCO 上覆盖 **3 个 LVLM 骨干**，对比 HalLoc、MetaToken、SVAR、DHCP、ProjectAway 等基线，并测试 XGB、MLP、RF 三种检测器。
  - POPE 上对 LLaVA-1.5-7B 与多个基线比较。
  - 消融实验覆盖 **3 个模型 × ADS/CGC/组合** 三类特征设置。
  - 另有 ADS 单指标线性分类器、CGC 单指标线性分类器、逐层统计分析和定性可视化。
  - 总体可视为十余组核心实验与分析。
- **充分性评价**：
  - **较充分之处**：跨多个主流 LVLM、跨两个任务格式、包含强基线、消融验证两个指标的互补性、提供层级机制分析，整体实验链条较完整。
  - **仍需加强之处**：
    - POPE 仅在一个模型上验证，跨模型鲁棒性证据不足。
    - COCO 仅使用 4000 张图像和固定提示，未报告多随机种子方差或多次划分稳定性。
    - 标签依赖 CHAIR + GPT-4o，缺少人工标注一致性或噪声分析。
    - 未系统分析 top-x%、连通域阈值、top-k 等超参数敏感性。
    - 基线复现与调参细节在正文中不充分，公平性只能部分确认。
- **公平性**：实验在同一数据划分、同一骨干模型和同一标签体系下比较，且作者称对 ML 模型和 LVLM 进行超参数调优；但基线实现细节、计算预算是否对齐、不同方法 token 对齐方式是否完全一致，文中信息不足以完全判断。

## 6. 主要结论与发现

- **幻觉 token 的两个特征签名**：
  - 注意力呈**扩散、非局部化**模式，跨多个无关区域分散；真实 token 则表现为紧凑、聚焦的注意力。
  - 与任何图像区域的语义对齐都较弱；真实 token 在对应区域具有更明显的局部相似度峰值。
- **层级规律**：早期和中间层对真实/幻觉 token 的区分最明显；更深层由于语言先验增强，差异缩小。
- **检测性能**：组合 ADS 与 CGC 的检测器在多个 LVLM 上达到约 0.8–0.9 的 F1/AUC，最高约 90% token 级检测准确率；在 COCO 上持续优于所列基线，在 POPE 上也优于基线。
- **指标互补性**：ADS 捕捉注意力空间结构，CGC 捕捉语义对齐；二者结合比单指标提升约 3–6%，说明单独一个信号无法覆盖所有失败模式。
- **机制解释**：作者认为幻觉主要源于模型对**语言先验的过度依赖**，而非视觉编码器完全缺失视觉信息；这一解释与深层语言先验主导、幻觉 token 低局部对齐的现象一致，但仍属于基于观测的推断。

## 7. 优点

- **问题洞察清晰**：明确指出全局聚合会掩盖分散的弱相关信号，抓住“真实物体应定位于具体区域”这一关键判据。
- **方法可解释且轻量**：ADS 和 CGC 均有直观物理含义；检测器为传统轻量分类器，不需要训练大型检测网络。
- **针对 attention sink 设计**：通过 top-x% 保留、8-连通域分组和小块抑制，降低噪声区域对全局统计的干扰。
- **跨模型与跨任务验证**：在 LLaVA、Qwen、InternVL 三类 LVLM 上验证，并覆盖图像描述与 POPE Yes/No 两种输出形式。
- **消融较有说服力**：ADS、CGC 单独与组合结果清楚展示互补性。
- **机制分析较丰富**：逐层注意力熵、逐层相似度、定性地展示真实与幻觉 token 的空间模式差异。

## 8. 不足与局限

- **数据与标签局限**：COCO 实验规模为 4000 张图像，标签依赖 CHAIR 与 GPT-4o，可能存在标注噪声或模型偏差；未报告人工一致性。
- **任务覆盖有限**：主要针对物体 token 和图像描述/POPE Yes-No；对属性幻觉、关系幻觉、多物体复杂场景、长文本生成、多语言场景的覆盖不足。
- **模型覆盖仍有限**：虽有三类 LVLM，但 POPE 仅验证 LLaVA-1.5-7B；未覆盖闭源模型或更大规模模型。
- **超参数与敏感性分析不足**：top-x%、连通域面积阈值、top-k、层选择等关键参数的影响未充分展开。
- **应用限制**：方法需要访问 LVLM 内部注意力与隐藏表示，适用于白盒模型；对仅提供 API 的黑盒模型不直接适用。逐层提取注意力/表示也可能带来额外推理与存储开销，论文未量化。
- **POPE 性能绝对值仍较低**：在极端类别不平衡下，最佳 F1 仅约 0.41，说明在真实高不平衡场景中仍有明显提升空间。
- **因果解释需谨慎**：将幻觉主要归因于语言先验而非视觉编码器缺陷，是合理但尚未被严格因果实验完全证明的结论。
- **算力与复现信息不足**：未报告 GPU 资源、训练时长和完整实现细节，影响复现成本评估。

（完）

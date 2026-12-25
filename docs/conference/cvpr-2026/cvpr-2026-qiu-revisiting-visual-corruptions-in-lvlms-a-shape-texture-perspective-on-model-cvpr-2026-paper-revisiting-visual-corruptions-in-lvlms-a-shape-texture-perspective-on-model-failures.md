---
title: "Revisiting Visual Corruptions in LVLMs: A Shape-Texture Perspective on Model Failures"
title_zh: 重访视觉语言模型中的视觉扰动：从形状-纹理视角看模型失效
authors: "Qiu, Xinkuan, Kan, Meina, He, Zhenliang, Zhou, Yongbin, Shan, Shiguang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Revisiting_Visual_Corruptions_in_LVLMs_A_Shape-Texture_Perspective_on_Model_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 形状-纹理感知偏差解释了视觉语言模型在扰动下的不同失效模式
tldr: 大型视觉语言模型对视觉扰动高度脆弱，以往多归因于视觉定位不足与语言先验过强，却忽视了不同扰动以异质方式影响感知。本文从扰动本身出发，指出多种视觉扰动可沿形状与纹理两个互补感知维度组织，并诱发截然不同的失效模式，进而提出形状-纹理双路对比解码ST-CD。实验表明该方法在多种扰动下显著提升模型鲁棒性，说明视觉编码器的形状/纹理归纳偏置是理解感知失败的关键线索。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-qiu-revisiting-visual-corruptions-in-lvlms-a-shape-texture-perspective-on-model-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 10953, \"height\": 4926}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-qiu-revisiting-visual-corruptions-in-lvlms-a-shape-texture-perspective-on-model-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1770, \"height\": 1301}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-qiu-revisiting-visual-corruptions-in-lvlms-a-shape-texture-perspective-on-model-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 2263, \"height\": 934}]"
motivation: 视觉语言模型在视觉扰动下性能下降，已有解释仅归因于视觉定位不足和语言先验，忽视扰动的异质性。
method: 从形状与纹理两个感知维度刻画扰动引发的不同失效模式，并提出免训练的双路对比解码ST-CD。
result: ST-CD在多种视觉扰动下明显提升模型鲁棒性与可靠性。
conclusion: 视觉编码器的形状-纹理归纳偏置是解释与缓解感知失败的重要视角。
---

## Abstract
Large vision-language models (LVLMs) are highly vulnerable to visual corruptions, substantially compromising their reliability and limiting real-world deployment. Prior work has attributed this degradation primarily to insufficient visual grounding and overreliance on language priors. However, these explanations often overlook the heterogeneous nature of corruptions, which perturb model perception in fundamentally different ways. We revisit this problem from a corruption-centric perspective and show that diverse corruptions can be organized along two complementary perceptual dimensions--shape and texture--which induce distinct failure modes. To address them, we propose Shape-Texture Dual-Path Contrastive Decoding (ST-CD), a training-free inference framework that constructs complementary contrastive views to diagnose and correct shape- and texture-induced biases through adaptive fusion. Experiments across multiple LVLMs and robustness benchmarks demonstrate that ST-CD consistently improves robustness under heterogeneous corruptions, suggesting that leveraging the complementarity between shape and texture provides a general and effective principle for building robust multimodal models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
形状-纹理感知偏差解释了视觉语言模型在扰动下的不同失效模式。

### 2. 核心内容
大型视觉语言模型对视觉扰动高度脆弱，以往多归因于视觉定位不足与语言先验过强，却忽视了不同扰动以异质方式影响感知。本文从扰动本身出发，指出多种视觉扰动可沿形状与纹理两个互补感知维度组织，并诱发截然不同的失效模式，进而提出形状-纹理双路对比解码ST-CD。实验表明该方法在多种扰动下显著提升模型鲁棒性，说明视觉编码器的形状/纹理归纳偏置是理解感知失败的关键线索。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Revisiting_Visual_Corruptions_in_LVLMs_A_Shape-Texture_Perspective_on_Model_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Revisiting_Visual_Corruptions_in_LVLMs_A_Shape-Texture_Perspective_on_Model_CVPR_2026_paper.html)

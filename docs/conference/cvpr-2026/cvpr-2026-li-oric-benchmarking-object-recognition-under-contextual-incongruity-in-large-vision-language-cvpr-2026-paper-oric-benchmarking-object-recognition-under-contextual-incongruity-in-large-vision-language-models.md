---
title: "ORIC: Benchmarking Object Recognition under Contextual Incongruity in Large Vision-Language Models"
title_zh: ORIC：评测大视觉语言模型在上下文不协调下的物体识别
authors: "Li, Zhaoyang, Ling, Zhan, Zhou, Yuchen, Gong, Litian, Biyik, Erdem, Su, Hao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_ORIC_Benchmarking_Object_Recognition_under_Contextual_Incongruity_in_Large_Vision-Language_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 大视觉语言模型在非常规场景中漏检物体或产生幻觉，源于上下文导致的识别失效
tldr: 该文针对大视觉语言模型在非常规场景中经常漏掉明显物体或幻觉出不存在的物体这一感知缺陷展开研究。作者以不确定性为视角提出上下文不协调概念，即物体意外出现或未在预期上下文出现，并构建ORIC框架，通过大模型引导采样与互补策略生成不协调的物体-上下文配对数据。实验表明此类样本显著提高了当前先进模型的识别难度，并揭示了失败与不确定性表现之间的关联，为诊断视觉感知失败与幻觉提供了可复用的评测基准。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-oric-benchmarking-object-recognition-under-contextual-incongruity-in-large-vision-language-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-oric-benchmarking-object-recognition-under-contextual-incongruity-in-large-vision-language-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 640, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-oric-benchmarking-object-recognition-under-contextual-incongruity-in-large-vision-language-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-oric-benchmarking-object-recognition-under-contextual-incongruity-in-large-vision-language-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 427, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-oric-benchmarking-object-recognition-under-contextual-incongruity-in-large-vision-language-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 425, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-oric-benchmarking-object-recognition-under-contextual-incongruity-in-large-vision-language-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 361, \"height\": 640}]"
motivation: 大视觉语言模型在非典型场景中常漏检明显物体或幻觉出不存在的物体，其识别失败机制尚未被系统刻画。
method: 提出ORIC框架，以不确定性为视角构造上下文不协调的物体-上下文配对数据，用大模型引导采样构建评测集。
result: 实验显示上下文不协调样本显著提高先进模型的识别难度，并暴露其置信度与幻觉行为的规律。
conclusion: 上下文不协调是诊断视觉语言模型感知失败的重要维度，ORIC为相关评测与改进提供了基准。
---

## Abstract
Large Vision-Language Models (LVLMs) excel at captioning, visual question answering, and robotics by combining vision and language, yet they often miss obvious objects or hallucinate nonexistent ones in atypical scenes. We examine these failures through the lens of uncertainty, focusing on contextual incongruity, where objects appear unexpectedly or fail to appear in expected contexts, and show that such cases increase recognition difficulty for state-of-the- art LVLMs. To study this regime, we introduce the Object Recognition in Incongruous Context (ORIC) framework, which constructs incongruous object-context pairs through two complementary strategies: (1) LLM-guided sampling to identify hard-to-recognize objects present in the image and (2) CLIP-guided sampling to mine plausible but absent ones. Applied to MSCOCO, ORIC creates ORIC-Bench and ORIC-style training data. Evaluating 18 LVLMs and 2 open-vocabulary detectors reveals significant degradation and bias under incongruous contexts. Visual Reinforcement Fine-Tuning of Qwen3-VL-8B-Instruct on 600 ORIC sam- ples improves performance on ORIC-Bench, AMBER, and HallusionBench. Overall, we show that contextual incongruity is a key source of uncertainty and provide tools for more reliable LVLMs. The dataset and code are publicly available at https://github.com/ZhaoyangLi-1/ORIC.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
大视觉语言模型在非常规场景中漏检物体或产生幻觉，源于上下文导致的识别失效。

### 2. 核心内容
该文针对大视觉语言模型在非常规场景中经常漏掉明显物体或幻觉出不存在的物体这一感知缺陷展开研究。作者以不确定性为视角提出上下文不协调概念，即物体意外出现或未在预期上下文出现，并构建ORIC框架，通过大模型引导采样与互补策略生成不协调的物体-上下文配对数据。实验表明此类样本显著提高了当前先进模型的识别难度，并揭示了失败与不确定性表现之间的关联，为诊断视觉感知失败与幻觉提供了可复用的评测基准。

### 3. 对应检索需求
inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination。

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_ORIC_Benchmarking_Object_Recognition_under_Contextual_Incongruity_in_Large_Vision-Language_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_ORIC_Benchmarking_Object_Recognition_under_Contextual_Incongruity_in_Large_Vision-Language_CVPR_2026_paper.html)

---
title: Causally-Grounded Dual-Path Attention Intervention for Object Hallucination Mitigation in LVLMs
title_zh: 面向LVLM物体幻觉的因果双路注意力干预
authors: "Liu Yu, Zhonghao Chen, Ping Kuang, Zhikun Feng, Fan Zhou, Lan Wang, Gillian Dobbie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40918/44879"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 基于视觉与文本注意力的因果图干预幻觉
tldr: 大型视觉语言模型的物体幻觉仍然严重，而现有基于语言解码器的缓解方法往往分别调控视觉或文本注意力，忽略二者交互这一关键因果因素。本文提出Owl框架，用结构因果图建模幻觉生成过程，将分解的视觉与文本注意力视为中介变量，并引入视觉到文本注意力贡献比VTACR量化模态贡献失衡。据此进行逐层双路注意力重加权。实验表明该方法能有效抑制物体幻觉，并从因果角度给出可解释的干预机制。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有缓解物体幻觉的方法往往分别调控视觉或文本注意力，忽视二者交互这一关键因果因素。
method: 用结构因果图刻画幻觉过程，将分解的视觉与文本注意力视为中介，并提出量化模态贡献失衡的VTACR指标。
result: 基于因果框架的双路注意力重加权在多个幻觉评测上有效抑制物体幻觉，同时保持生成质量。
conclusion: 从因果视角统一了视觉与文本注意力的交互调控，为幻觉缓解提供可解释的干预方案。
---

## Abstract
Object hallucination remains a critical challenge in Large Vision-Language Models (LVLMs), where models generate content inconsistent with visual inputs. Existing language-decoder based mitigation approaches often regulate visual or textual attention independently, overlooking their interaction as two key causal factors. To address this, we propose Owl (Bi-mOdal attention reWeighting for Layer-wise hallucination mitigation), a causally-grounded framework that models hallucination process via a structural causal graph, treating decomposed visual and textual attentions as mediators. We introduce VTACR (Visual-to-Textual Attention Contribution Ratio), a novel metric that quantifies the modality contribution imbalance during decoding. Our analysis reveals that hallucinations frequently occur in low-VTACR scenarios, where textual priors dominate and visual grounding is weakened. To mitigate this, we design a fine-grained attention intervention mechanism that dynamically adjusts token- and layer-wise attention guided by VTACR signals.
Finally, we propose a dual-path contrastive decoding strategy: one path emphasizes visually grounded predictions, while the other amplifies hallucinated ones -- letting visual truth shine and hallucination collapse. Experimental results on the POPE and CHAIR benchmarks show that Owl achieves significant hallucination reduction, setting a new SOTA in faithfulness while preserving vision-language understanding capability. Our code is available at https://github.com/CikZ2023/OWL

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于视觉与文本注意力的因果图干预幻觉。

### 2. 核心内容
大型视觉语言模型的物体幻觉仍然严重，而现有基于语言解码器的缓解方法往往分别调控视觉或文本注意力，忽略二者交互这一关键因果因素。本文提出Owl框架，用结构因果图建模幻觉生成过程，将分解的视觉与文本注意力视为中介变量，并引入视觉到文本注意力贡献比VTACR量化模态贡献失衡。据此进行逐层双路注意力重加权。实验表明该方法能有效抑制物体幻觉，并从因果角度给出可解释的干预机制。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40918](https://ojs.aaai.org/index.php/AAAI/article/view/40918)

---
title: Causally-Grounded Dual-Path Attention Intervention for Object Hallucination Mitigation in LVLMs
title_zh: 因果驱动的双路径注意力干预：缓解LVLM中的物体幻觉
authors: "Liu Yu, Zhonghao Chen, Ping Kuang, Zhikun Feng, Fan Zhou, Lan Wang, Gillian Dobbie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40918/44879"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 以视觉与文本注意力为中介的因果图用于幻觉缓解
tldr: 该文针对大视觉语言模型中的物体幻觉，指出现有方法分别调节视觉或文本注意力、忽视二者的交互作用。作者提出Owl框架，用结构因果图刻画幻觉过程，将分解后的视觉与文本注意力视为中介变量，并提出视觉到文本注意力贡献比指标以量化模态失衡。方法在解码阶段进行分层双模态注意力重加权，实验显示幻觉显著减少，为因果干预式幻觉分析提供可复用路径。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有幻觉缓解方法孤立调节视觉或文本注意力，忽视二者交互这一关键因果因素。
method: 用结构因果图建模幻觉过程，以视觉与文本注意力为中介，提出双模态注意力重加权框架与贡献比指标。
result: 在解码阶段分层干预双模态注意力，量化模态失衡并有效降低物体幻觉。
conclusion: 该工作提供了因果干预视角的注意力级幻觉分析与缓解方案。
---

## Abstract
Object hallucination remains a critical challenge in Large Vision-Language Models (LVLMs), where models generate content inconsistent with visual inputs. Existing language-decoder based mitigation approaches often regulate visual or textual attention independently, overlooking their interaction as two key causal factors. To address this, we propose Owl (Bi-mOdal attention reWeighting for Layer-wise hallucination mitigation), a causally-grounded framework that models hallucination process via a structural causal graph, treating decomposed visual and textual attentions as mediators. We introduce VTACR (Visual-to-Textual Attention Contribution Ratio), a novel metric that quantifies the modality contribution imbalance during decoding. Our analysis reveals that hallucinations frequently occur in low-VTACR scenarios, where textual priors dominate and visual grounding is weakened. To mitigate this, we design a fine-grained attention intervention mechanism that dynamically adjusts token- and layer-wise attention guided by VTACR signals.
Finally, we propose a dual-path contrastive decoding strategy: one path emphasizes visually grounded predictions, while the other amplifies hallucinated ones -- letting visual truth shine and hallucination collapse. Experimental results on the POPE and CHAIR benchmarks show that Owl achieves significant hallucination reduction, setting a new SOTA in faithfulness while preserving vision-language understanding capability. Our code is available at https://github.com/CikZ2023/OWL

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以视觉与文本注意力为中介的因果图用于幻觉缓解。

### 2. 核心内容
该文针对大视觉语言模型中的物体幻觉，指出现有方法分别调节视觉或文本注意力、忽视二者的交互作用。作者提出Owl框架，用结构因果图刻画幻觉过程，将分解后的视觉与文本注意力视为中介变量，并提出视觉到文本注意力贡献比指标以量化模态失衡。方法在解码阶段进行分层双模态注意力重加权，实验显示幻觉显著减少，为因果干预式幻觉分析提供可复用路径。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40918](https://ojs.aaai.org/index.php/AAAI/article/view/40918)

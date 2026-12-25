---
title: Towards Real-World Document Parsing via Realistic Scene Synthesis and Document-Aware Training
title_zh: 面向真实场景文档解析：逼真场景合成与文档感知训练
authors: "Li, Gengluo, Lyu, Pengyuan, Zhang, Chengquan, Shen, Huawen, Wu, Liang, Wan, Xingyu, Zeng, Gangyan, Hu, Han, Ma, Can, Zhou, Yu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Towards_Real-World_Document_Parsing_via_Realistic_Scene_Synthesis_and_Document-Aware_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 端到端MLLM文档解析、布局依赖与结构化输出幻觉
tldr: 多模态大模型端到端文档解析虽避免了级联流程对精确版面分析的依赖，却仍出现重复、幻觉与结构不一致的预测，根源在于缺乏大规模高质量整页解析数据与结构感知训练策略。本文提出数据与训练协同设计框架，用真实场景合成策略生成逼真文档图像，并引入文档感知的训练目标。结果在真实拍摄与非标准条件下显著提升解析鲁棒性与结构一致性，为文档与版面理解提供新方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-towards-real-world-document-parsing-via-realistic-scene-synthesis-and-document-aware-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 387, \"height\": 579}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-towards-real-world-document-parsing-via-realistic-scene-synthesis-and-document-aware-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 381, \"height\": 577}]"
motivation: 端到端MLLM文档解析在随意拍摄与非标准条件下易产生重复、幻觉与结构不一致输出。
method: 提出数据与训练协同设计框架，包含真实场景合成策略与文档结构感知训练方法。
result: 在真实场景与非标准文档上提升解析鲁棒性，减少重复与幻觉，改善结构一致性。
conclusion: 表明高质量全页数据与结构感知训练是提升文档版面理解可靠性的关键。
---

## Abstract
Document parsing has recently advanced with multimodal large language models (MLLMs) that directly map document images to structured outputs. Traditional cascaded pipelines depend on precise layout analysis and often fail under casually captured or non-standard conditions. Although end-to-end approaches mitigate this dependency, they still exhibit repetitive, hallucinated, and structurally inconsistent predictions--primarily due to the scarcity of large-scale, high-quality full-page (document-level) end-to-end parsing data and the lack of structure-aware training strategies. To address these challenges, we propose a data-training co-design framework for robust end-to-end document parsing. A Realistic Scene Synthesis strategy constructs large-scale, structurally diverse full-page end-to-end supervision by composing layout templates with rich document elements, while a Document-Aware Training Recipe introduces progressive learning and structure-token optimization to enhance structural fidelity and decoding stability. We further build Wild-OmniDocBench, a benchmark derived from real-world captured documents for robustness evaluation. Integrated into a 1B-parameter MLLM, our method achieves superior accuracy and robustness across both scanned/digital and real-world captured scenarios. All models, data synthesis pipelines, and benchmarks will be publicly released to advance future research in document understanding.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
端到端MLLM文档解析、布局依赖与结构化输出幻觉。

### 2. 核心内容
多模态大模型端到端文档解析虽避免了级联流程对精确版面分析的依赖，却仍出现重复、幻觉与结构不一致的预测，根源在于缺乏大规模高质量整页解析数据与结构感知训练策略。本文提出数据与训练协同设计框架，用真实场景合成策略生成逼真文档图像，并引入文档感知的训练目标。结果在真实拍摄与非标准条件下显著提升解析鲁棒性与结构一致性，为文档与版面理解提供新方案。

### 3. 对应检索需求
How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Li_Towards_Real-World_Document_Parsing_via_Realistic_Scene_Synthesis_and_Document-Aware_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Towards_Real-World_Document_Parsing_via_Realistic_Scene_Synthesis_and_Document-Aware_CVPR_2026_paper.html)

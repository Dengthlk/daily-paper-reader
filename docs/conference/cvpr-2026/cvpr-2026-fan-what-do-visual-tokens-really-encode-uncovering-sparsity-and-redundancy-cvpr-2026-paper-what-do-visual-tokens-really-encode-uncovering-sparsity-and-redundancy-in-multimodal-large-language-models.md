---
title: What Do Visual Tokens Really Encode? Uncovering Sparsity and Redundancy in Multimodal Large Language Models
title_zh: 视觉Token究竟编码了什么？揭示多模态大模型中的稀疏性与冗余性
authors: "Fan, Yingqi, Tong, Junlong, Zhao, Anhao, Shen, Xiaoyu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Fan_What_Do_Visual_Tokens_Really_Encode_Uncovering_Sparsity_and_Redundancy_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 视觉token分为汇点、死token与活token，并做压缩分析
tldr: "多模态大模型将视觉token投影到语言模型嵌入空间，但其内部语义结构仍不清楚。作者提出EmbedLens探针工具与两阶段分析框架，对视觉token进行细粒度剖析，发现输入层存在明显语义稀疏性：token稳定分为汇点、死token与活token三类，仅约60%的活token携带图像特有信息。进一步用补丁压缩基准测试表明这些活token已编码丰富细粒度线索。该工作揭示了视觉token冗余与汇点现象，为视觉token剪枝与压缩提供了依据。"
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型中视觉token的内部语义组织与处理机制仍缺乏系统理解。
method: 提出EmbedLens探针与两阶段分析框架，对视觉token分类并设计补丁压缩基准。
result: 视觉token分为汇点、死与活三类，仅约六成活token携带图像特有信息且含细粒度线索。
conclusion: 输入层视觉token高度稀疏冗余，为剪枝与压缩提供了可解释依据。
---

## Abstract
Multimodal large language models (MLLMs) project visual tokens into the embedding space of language models, yet the internal structuring and processing of visual semantics remain poorly understood. In this work, we introduce a two-fold analytical framework featuring a novel probing tool, EmbedLens, to conduct a fine-grained analysis. We uncover a pronounced semantic sparsity at the input level: visual tokens consistently partition into sink, dead, and alive categories. Remarkably, only the alive tokens, comprising ~60% of the total input, carry image-specific meaning. Furthermore, using a targeted patch-compression benchmark, we demonstrate that these alive tokens already encode rich, fine-grained cues (e.g., objects, colors, and OCR) prior to entering the LLM. Internal visual computations (such as visual attention and feed-forward networks) are redundant for most standard tasks. For the small subset of highly vision-centric tasks that actually benefit from internal processing, we reveal that alive tokens naturally align with intermediate LLM layers rather than the initial embedding space, indicating that shallow-layer processing is unnecessary and that direct mid-layer injection is both sufficient. Ultimately, our findings provide a unified mechanistic view of visual token processing, paving the way for more efficient and interpretable MLLM architectures through selective token pruning, minimized visual computation, and mid-layer injection.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
视觉token分为汇点、死token与活token，并做压缩分析。

### 2. 核心内容
多模态大模型将视觉token投影到语言模型嵌入空间，但其内部语义结构仍不清楚。作者提出EmbedLens探针工具与两阶段分析框架，对视觉token进行细粒度剖析，发现输入层存在明显语义稀疏性：token稳定分为汇点、死token与活token三类，仅约60%的活token携带图像特有信息。进一步用补丁压缩基准测试表明这些活token已编码丰富细粒度线索。该工作揭示了视觉token冗余与汇点现象，为视觉token剪枝与压缩提供了依据。

### 3. 对应检索需求
What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Fan_What_Do_Visual_Tokens_Really_Encode_Uncovering_Sparsity_and_Redundancy_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Fan_What_Do_Visual_Tokens_Really_Encode_Uncovering_Sparsity_and_Redundancy_CVPR_2026_paper.html)

---
title: "Beyond Global Similarity: Multi-Conditional Retrieval for Fine-Grained Cross-Modal Understanding"
title_zh: 超越全局相似度：面向细粒度跨模态理解的多条件检索
authors: "Lu, Xuan, Li, Kangle, Huang, Haohang, Meng, Rui, Zeng, Wenjun, Shen, Xiaoyu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Beyond_Global_Similarity_Multi-Conditional_Retrieval_for_Fine-Grained_Cross-Modal_Understanding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 超越粗粒度全局相似度的细粒度多条件跨模态检索基准
tldr: 现有多模态检索基准多聚焦粗粒度或单条件对齐，忽视了用户查询同时包含多个相互依赖约束的真实场景。本文提出MCMR基准，面向自然语言查询下的细粒度多条件跨模态检索，覆盖服装、珠宝、鞋履与家具等五个商品领域，并保留细粒度属性与条件组合信息。该基准为评估MLLM细粒度跨模态理解提供了新测试平台，但侧重检索而非视觉感知缺陷或分辨率影响。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1646, \"height\": 1536}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 469, \"height\": 495}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 2400, \"height\": 720}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lu-beyond-global-similarity-multi-conditional-retrieval-for-fine-grained-cross-modal-understanding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 1200, \"height\": 840}]"
motivation: 现有跨模态检索基准偏重粗粒度或单条件对齐，无法评测真实场景中多约束查询的细粒度理解能力。
method: 构建MCMR大规模基准，覆盖五个商品领域，评测自然语言多条件约束下的细粒度跨模态检索。
result: 基准保留细粒度属性与多条件组合，为MLLM细粒度跨模态理解提供系统性评测。
conclusion: 推动跨模态检索从全局相似度走向细粒度多条件理解，但与视觉感知失败及分辨率议题关联有限。
---

## Abstract
Recent advances in multimodal large language models (MLLMs) have substantially expanded the capabilities of multimodal retrieval, enabling systems to align and retrieve information across visual and textual modalities. Yet, existing benchmarks largely focus on coarse-grained or single-condition alignment, overlooking real-world scenarios where user queries specify multiple interdependent constraints across modalities. To bridge this gap, we introduce MCMR (Multi-Conditional Multimodal Retrieval): a large-scale benchmark designed to evaluate fine-grained, multi-condition cross-modal retrieval under natural-language queries. MCMR spans five product domains: upper and bottom clothing, jewelry, shoes, and furniture. It also preserves rich long-form metadata essential for compositional matching. Each query integrates complementary visual and textual attributes, requiring models to jointly satisfy all specified conditions for relevance. We benchmark a diverse suite of MLLM-based multimodal retrievers and vision-language rerankers to assess their condition-aware reasoning abilities. Experimental results reveal: (i) distinct modality asymmetries across models; (ii) visual cues dominate early-rank precision, while textual metadata stabilizes long-tail ordering; and (iii) MLLM-based pointwise rerankers markedly improve fine-grained matching by explicitly verifying query-candidate consistency. Overall, MCMR establishes a challenging and diagnostic benchmark for advancing multimodal retrieval toward compositional, constraint-aware, and interpretable understanding. Our code and dataset is available at https://github.com/EIT-NLP/MCMR

---

## 论文详细总结（自动生成）

### 1. 检索相关性
超越粗粒度全局相似度的细粒度多条件跨模态检索基准。

### 2. 核心内容
现有多模态检索基准多聚焦粗粒度或单条件对齐，忽视了用户查询同时包含多个相互依赖约束的真实场景。本文提出MCMR基准，面向自然语言查询下的细粒度多条件跨模态检索，覆盖服装、珠宝、鞋履与家具等五个商品领域，并保留细粒度属性与条件组合信息。该基准为评估MLLM细粒度跨模态理解提供了新测试平台，但侧重检索而非视觉感知缺陷或分辨率影响。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Beyond_Global_Similarity_Multi-Conditional_Retrieval_for_Fine-Grained_Cross-Modal_Understanding_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Beyond_Global_Similarity_Multi-Conditional_Retrieval_for_Fine-Grained_Cross-Modal_Understanding_CVPR_2026_paper.html)

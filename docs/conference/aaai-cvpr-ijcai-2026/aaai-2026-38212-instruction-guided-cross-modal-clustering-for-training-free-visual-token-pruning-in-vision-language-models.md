---
title: Instruction-Guided Cross-Modal Clustering for Training-Free Visual Token Pruning in Vision-Language Models
title_zh: 指令引导的跨模态聚类：面向视觉语言模型的免训练视觉Token剪枝
authors: "Yunqian Yu, Biao Chen, Yunya Zhang, Tonglan Xie, Mengmeng Jing, Lin Zuo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38212/42174"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 指令引导的跨模态聚类实现免训练视觉Token剪枝
tldr: 大视觉语言模型中视觉Token数量远超文本Token，带来显著冗余与推理开销，而现有剪枝方法或忽略指令与视觉表示的语义对齐，或受跨模态注意力漂移与分散影响，在高剪枝率下性能明显下降。本文提出一种免训练的指令引导跨模态聚类剪枝方法，将视觉Token按与指令语义的对齐关系进行聚类并保留代表性Token。实验表明该方法在高剪枝比例下仍能维持较强的多模态理解性能并降低推理成本，为视觉Token压缩提供了一种无需额外训练的新思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉语言模型中视觉Token数量庞大导致冗余与高推理成本，现有剪枝方法缺乏有效的指令文本引导。
method: 提出免训练的指令引导跨模态聚类方法，在跨模态语义空间中聚类并筛选代表性视觉Token。
result: 实验表明该方法在高剪枝率下仍保持较好的多模态理解性能，并显著降低推理开销。
conclusion: 通过指令引导的跨模态聚类可缓解注意力漂移问题，实现高效且有效的视觉Token压缩。
---

## Abstract
Large vision-language models (LVLMs) have demonstrated remarkable capabilities in understanding multimodal data such as images and text. However, the number of visual tokens in these models often far exceeds that of textual tokens, resulting in substantial redundancy and high inference costs. Existing pruning methods primarily rely on either unimodal information or cross-modal attention mechanisms. The former often overlooks the semantic alignment between instructions and visual representations in the multimodal space, while the latter is prone to attention drift and dispersion, leading to significant performance degradation under high pruning ratios. All the above issues stem from the lack of effective textual guidance during the pruning process. To identify effective informational cues for guiding pruning, we conduct an in-depth analysis of the interaction between language instructions and visual features based on the cross-modal information bottleneck attribution (CIBA) method, revealing the presence of noun anchors. Based on this analysis, we propose the Instruction-Guided Cross-Modal Clustering Token Pruning (ICCTP) method, a plug-and-play, training-free pruning paradigm. Specifically, ICCTP first leverages global attention to retain a small set of visual tokens that preserve global context. It then extracts nouns from the instruction as clustering centers to perform cross-modal clustering over the remaining visual tokens. To balance semantic diversity and global relevance while reducing intra-cluster redundancy, we design an importance scoring mechanism. Finally, visual tokens within each cluster are pruned according to a specified pruning ratio. We evaluate ICCTP on multiple VLM architectures, including LLaVA-1.5-7B, LLaVA-1.5-13B, and LLaVA-NeXT-7B. Experimental results show that ICCTP maintains strong performance across various pruning rates without requiring retraining. Notably, even under an extreme setting where 94.4% of visual tokens are removed, ICCTP retains 90.02% of the original accuracy while reducing TFLOPs by 82.36%.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
指令引导的跨模态聚类实现免训练视觉Token剪枝。

### 2. 核心内容
大视觉语言模型中视觉Token数量远超文本Token，带来显著冗余与推理开销，而现有剪枝方法或忽略指令与视觉表示的语义对齐，或受跨模态注意力漂移与分散影响，在高剪枝率下性能明显下降。本文提出一种免训练的指令引导跨模态聚类剪枝方法，将视觉Token按与指令语义的对齐关系进行聚类并保留代表性Token。实验表明该方法在高剪枝比例下仍能维持较强的多模态理解性能并降低推理成本，为视觉Token压缩提供了一种无需额外训练的新思路。

### 3. 对应检索需求
Papers central to 关注多模态大模型（MLLM/VLM）的细粒度视觉感知、多图对比与细微视觉差异检测、主动视觉搜索与局部裁剪放大，以及截图与文档布局理解；同时覆盖图像分辨率缩放、动态切块、原生分辨率视觉编码、多尺度融合、视觉 Token 压缩与剪枝对 OCR 与文档理解的影响，并关注机制可解释性、因果干预、注意力汇聚、跨模态信息路由及视觉编码器归纳偏置导致的感知缺陷与幻觉。, especially work that connects or combines: native-resolution visual encoding with 2D rotary position embeddings and window attention; fine-grained layout and element understanding of GUI and webpage screenshots; impact of image resolution and visual tokenization on scene text recognition; activation patching and causal tracing for interpreting multimodal model behavior; cross-modal information routing and fusion inside vision-language models; inductive bias of vision encoders and train-test distribution mismatch causing visual perception failures and hallucination; How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?; How do image resolution, dynamic tiling, and visual token pruning affect OCR, scene text recognition, and document understanding in multimodal large language models?; What do causal interpretability methods such as activation patching and attention sink analysis reveal about cross modal routing and hallucination in vision language models?; Detecting subtle differences between multiple images and understanding GUI or webpage screenshot layouts with multimodal models..

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/38212](https://ojs.aaai.org/index.php/AAAI/article/view/38212)

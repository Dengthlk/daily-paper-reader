---
title: Language-guided Frequency Modulation for Large Vision-Language Models
title_zh: 面向大型视觉语言模型的语言引导频率调制
authors: "Ouyang, Shuyi, Fang, Gongfan, Ma, Xinyin, Chen, Yen-Wei, Lin, Lanfen, Wang, Xinchao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ouyang_Language-guided_Frequency_Modulation_for_Large_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 显式区分高频局部细节与低频全局上下文以支持细粒度视觉控制
tldr: 该文指出大视觉语言模型现有的视觉表示处理多停留在空间域，缺乏区分高频局部细节与低频全局上下文的能力，难以实现细粒度视觉控制与语言对齐。作者提出语言引导频率调制LFM，作为即插即用模块在频域自适应地细化视觉特征，按任务需求增强局部细节或保留全局语义。实验表明该方法在多种视觉推理任务上带来一致提升，且能灵活调节细节与上下文的权重，为细粒度视觉感知提供了可迁移的表示级手段。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1000, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 800, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 860, \"height\": 439}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 1382, \"height\": 842}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 753, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 500, \"height\": 375}]"
motivation: 现有大视觉语言模型只在空间域处理视觉表示，缺少区分高频局部细节与低频全局上下文的显式机制。
method: 提出语言引导频率调制LFM，即插即用地在频域自适应细化视觉特征，按任务需求调节局部细节与全局语义。
result: 实验表明LFM在多种视觉推理任务上提升性能，并实现细节与全局上下文的细粒度可控对齐。
conclusion: 频域视角的语言引导调制为提升大视觉语言模型的细粒度视觉感知提供了通用且可插拔的方案。
---

## Abstract
Large Vision-Language Models (LVLMs) have demonstrated remarkable capabilities in visual reasoning across diverse tasks. These tasks place different demands on visual representations: some prioritize high-level global context, while others emphasize fine-grained local details. However, most existing methods operate on visual representations primarily in the spatial domain, lacking an explicit mechanism for distinguishing between high-frequency local details and low-frequency global context. This limitation hinders fine-grained control of visual representations and complicates their hierarchical alignment with language. To address this issue, we introduce Language-guided Frequency Modulation (LFM), a plug-and-play approach that adaptively refines visual signals in the frequency domain under linguistic guidance. By selectively enhancing critical regions and details, LFM enables more structured and precise visual processing. Crucially, it adds no extra training parameters, relying solely on a lightweight learnable projector to refine visual tokens before integration into the LLM, thereby ensuring minimal computational overhead. Extensive experiments across diverse vision-language benchmarks highlight LFM's scalability, effectiveness, and broad applicability to LVLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
显式区分高频局部细节与低频全局上下文以支持细粒度视觉控制。

### 2. 核心内容
该文指出大视觉语言模型现有的视觉表示处理多停留在空间域，缺乏区分高频局部细节与低频全局上下文的能力，难以实现细粒度视觉控制与语言对齐。作者提出语言引导频率调制LFM，作为即插即用模块在频域自适应地细化视觉特征，按任务需求增强局部细节或保留全局语义。实验表明该方法在多种视觉推理任务上带来一致提升，且能灵活调节细节与上下文的权重，为细粒度视觉感知提供了可迁移的表示级手段。

### 3. 对应检索需求
How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Ouyang_Language-guided_Frequency_Modulation_for_Large_Vision-Language_Models_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Ouyang_Language-guided_Frequency_Modulation_for_Large_Vision-Language_Models_CVPR_2026_paper.html)

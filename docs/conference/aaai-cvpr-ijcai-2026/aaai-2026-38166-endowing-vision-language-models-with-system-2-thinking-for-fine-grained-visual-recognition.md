---
title: Endowing Vision-Language Models with System 2 Thinking for Fine-grained Visual Recognition
title_zh: 赋予视觉语言模型System 2思维以进行细粒度视觉识别
authors: "Yutong Yang, Lifu Huang, Yijie Lin, Xi Peng, Mouxing Yang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38166/42128"
tags: ["query:mllm-percept"]
score: 8.0
evidence: VLM在细粒度场景因难以区分细微类别差异而性能下降，提出System-2式精细识别
tldr: 视觉语言模型虽能快速提取显著视觉特征，但在细粒度场景中因难以区分候选类别间的细微差异而性能明显下降。作者受人类System 1与System 2认知理论启发，观察到VLM天然偏向System 1，能迅速锁定候选类别却难以解决易混淆类别，据此提出即插即用的System-2增强识别方法SCAN，对易混淆候选进行进一步的精细判别。实验显示该方法在多个细粒度识别基准上带来稳定提升。该工作为理解并缓解VLM细粒度感知缺陷提供了新视角。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉语言模型在细粒度场景中因难以区分候选类别间的细微差异而出现明显性能退化。
method: 受System 1与System 2认知理论启发，提出即插即用的SCAN方法，对易混淆候选类别进行进一步的精细判别。
result: 实验显示SCAN在细粒度视觉识别基准上能稳定提升模型对细微类别差异的辨别能力。
conclusion: 表明引入慢思考式二次判别可有效缓解VLM细粒度感知不足。
---

## Abstract
Vision-Language Models (VLMs) excel at extracting salient visual features from query images, thus exhibiting promising visual recognition performance. However, VLMs would encounter significant degradation in fine-grained scenarios due to their deficiency in distinguishing nuanced differences among candidate categories. As a remedy, we draw inspiration from the ``System 1 & System 2" cognitive theory of humans, paving the way to achieve fine-grained recognition for VLMs. To be specific, we observe that VLMs naturally align with System 1, quickly identifying candidate categories but leaving easily-confused ones unresolved. Based on the observation, we propose System-2 enhanCed visuAl recogNition (SCAN), a novel plug-and-play approach that makes VLMs aware of nuanced differences. In brief, SCAN first specifies and abstracts the discriminative attributes for the confused candidate categories and query images by resorting to off-the-shelf large foundation models, respectively. After that, SCAN adaptively integrates the salient visual features from System 1 with the nuanced differences derived from System 2, resolving confusion in candidates with estimated uncertainty. Extensive experiments on eight widely used fine-grained recognition benchmarks against 10 state-of-the-art baselines verify the effectiveness and superiority of SCAN.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
VLM在细粒度场景因难以区分细微类别差异而性能下降，提出System-2式精细识别。

### 2. 核心内容
视觉语言模型虽能快速提取显著视觉特征，但在细粒度场景中因难以区分候选类别间的细微差异而性能明显下降。作者受人类System 1与System 2认知理论启发，观察到VLM天然偏向System 1，能迅速锁定候选类别却难以解决易混淆类别，据此提出即插即用的System-2增强识别方法SCAN，对易混淆候选进行进一步的精细判别。实验显示该方法在多个细粒度识别基准上带来稳定提升。该工作为理解并缓解VLM细粒度感知缺陷提供了新视角。

### 3. 对应检索需求
How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/38166](https://ojs.aaai.org/index.php/AAAI/article/view/38166)

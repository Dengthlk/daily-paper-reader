---
title: Endowing Vision-Language Models with System 2 Thinking for Fine-grained Visual Recognition
title_zh: 赋予视觉-语言模型系统2思维以进行细粒度视觉识别
authors: "Yutong Yang, Lifu Huang, Yijie Lin, Xi Peng, Mouxing Yang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38166/42128"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 针对VLM在细粒度识别中难以区分细微类别差异的问题
tldr: 该文针对视觉-语言模型在细粒度识别中难以区分候选类别间细微差异、性能显著下降的问题，借鉴人类双系统认知理论进行分析。作者观察到模型天然类似系统1，能快速给出候选类别却难以解决易混淆项，据此提出即插即用的系统2增强识别方法SCAN，对候选类别进行深度辨别。实验表明SCAN在多个细粒度识别基准上有效提升了判别准确率，为多模态模型的细粒度视觉感知缺陷提供了可迁移的补救思路。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉-语言模型在细粒度场景下难以区分候选类别间的细微差异，识别性能明显退化。
method: 提出即插即用的SCAN方法，引入类似系统2的深度辨别阶段以消解易混淆候选类别。
result: 在多个细粒度视觉识别基准上验证了SCAN能有效提升判别准确性。
conclusion: 为弥补多模态模型细粒度视觉感知短板提供了可插拔的认知启发式方案。
---

## Abstract
Vision-Language Models (VLMs) excel at extracting salient visual features from query images, thus exhibiting promising visual recognition performance. However, VLMs would encounter significant degradation in fine-grained scenarios due to their deficiency in distinguishing nuanced differences among candidate categories. As a remedy, we draw inspiration from the ``System 1 & System 2" cognitive theory of humans, paving the way to achieve fine-grained recognition for VLMs. To be specific, we observe that VLMs naturally align with System 1, quickly identifying candidate categories but leaving easily-confused ones unresolved. Based on the observation, we propose System-2 enhanCed visuAl recogNition (SCAN), a novel plug-and-play approach that makes VLMs aware of nuanced differences. In brief, SCAN first specifies and abstracts the discriminative attributes for the confused candidate categories and query images by resorting to off-the-shelf large foundation models, respectively. After that, SCAN adaptively integrates the salient visual features from System 1 with the nuanced differences derived from System 2, resolving confusion in candidates with estimated uncertainty. Extensive experiments on eight widely used fine-grained recognition benchmarks against 10 state-of-the-art baselines verify the effectiveness and superiority of SCAN.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
针对VLM在细粒度识别中难以区分细微类别差异的问题。

### 2. 核心内容
该文针对视觉-语言模型在细粒度识别中难以区分候选类别间细微差异、性能显著下降的问题，借鉴人类双系统认知理论进行分析。作者观察到模型天然类似系统1，能快速给出候选类别却难以解决易混淆项，据此提出即插即用的系统2增强识别方法SCAN，对候选类别进行深度辨别。实验表明SCAN在多个细粒度识别基准上有效提升了判别准确率，为多模态模型的细粒度视觉感知缺陷提供了可迁移的补救思路。

### 3. 对应检索需求
How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/38166](https://ojs.aaai.org/index.php/AAAI/article/view/38166)

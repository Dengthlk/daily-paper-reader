---
title: Aligning What Vision-Language Models See and Perceive with Adaptive Information Flow
title_zh: 以自适应信息流对齐视觉语言模型所见与所感
authors: "Liu, Chengxin, Choi, Wonseok, Zhang, Chenshuang, Oh, Tae-Hyun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Aligning_What_Vision-Language_Models_See_and_Perceive_with_Adaptive_Information_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: VLM内部跨模态信息流次优，文本token过度关注无关视觉token
tldr: 视觉语言模型常能定位到与问题对应的正确图像区域，却仍给出错误答案，存在看到与感知之间的错位。本文指出该现象可归因于模型内部信息流次优，即文本token把过多注意力分配给无关视觉token。作者据此提出在推理阶段调节跨模态信息流，约束文本token只与相关视觉内容交互。实验显示该调节无需重训练即可提升VLM在识别、文档解析与定位等任务上的感知表现，揭示了内部路由对感知能力的关键作用。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 756, \"height\": 1134}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 756, \"height\": 1134}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 1512, \"height\": 2268}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 374, \"height\": 354}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 3513, \"height\": 1249}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1036, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 1036, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 1036, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 644, \"height\": 476}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 644, \"height\": 476}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 1036, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 1036, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 5, \"index\": 17, \"width\": 1036, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 5, \"index\": 18, \"width\": 1036, \"height\": 756}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 368, \"height\": 344}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 331, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 512, \"height\": 391}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 1456, \"height\": 952}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 8, \"index\": 23, \"width\": 1036, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 8, \"index\": 24, \"width\": 1456, \"height\": 952}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 8, \"index\": 25, \"width\": 1456, \"height\": 952}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 8, \"index\": 26, \"width\": 1456, \"height\": 952}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 8, \"index\": 27, \"width\": 1456, \"height\": 952}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 1036, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 8, \"index\": 29, \"width\": 1036, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 1036, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-aligning-what-vision-language-models-see-and-perceive-with-adaptive-information-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 1036, \"height\": 672}]"
motivation: VLM虽能定位到正确图像区域却常给出错误答案，源于文本token过度关注无关视觉token导致的信息流次优。
method: 在推理阶段调制VLM内部的跨模态信息流，引导文本token仅关联相关视觉token。
result: 无需重新训练即可在识别、文档解析与视觉定位等任务上提升VLM的感知与回答准确率。
conclusion: 证明内部跨模态信息路由是VLM感知失败的重要机制，并给出可干预的推理时修正手段。
---

## Abstract
Vision-Language Models (VLMs) have demonstrated strong capability in a wide range of tasks such as visual recognition, document parsing, and visual grounding. Nevertheless, recent work shows that while VLMs often manage to capture the correct image region corresponding to the question, they do not necessarily produce the correct answers. In this work, we demonstrate that this misalignment could be attributed to suboptimal information flow within VLMs, where text tokens distribute too much attention to irrelevant visual tokens, leading to incorrect answers. Based on the observation, we show that modulating the information flow during inference can improve the perception capability of VLMs. The idea is that text tokens should only be associated with important visual tokens during decoding, eliminating the interference of irrelevant regions. To achieve this, we propose a token dynamics-based method to determine the importance of visual tokens, where visual tokens that exhibit distinct activation patterns during different decoding stages are viewed as important. We apply our approach to representative open-source VLMs and evaluate on various datasets, including visual question answering, visual grounding and counting, optical character recognition, and object hallucination. The results show that our approach significantly improves the performance of baselines. Project page: https://cxliu0.github.io/AIF/.

---

## 论文详细总结（自动生成）

## 论文信息

- **标题**：Aligning What Vision-Language Models See and Perceive with Adaptive Information Flow（以自适应信息流对齐视觉语言模型所见与所感）
- **发表**：CVPR 2026
- **作者**：Chengxin Liu, Wonseok Choi, Chenshuang Zhang, Tae-Hyun Oh（KAIST、POSTECH）
- **核心方法**：AIF（Adaptive Information Flow），一种**无需训练、推理时调制跨模态信息流**的方法。

## 1. 核心问题与整体含义

- **研究背景**：视觉语言模型（VLM）在视觉识别、文档解析、视觉定位等任务上表现强，但存在“**看到但未感知**”的错位：模型常能通过文本到图像注意力定位到与问题相关的图像区域，却仍输出错误答案。
- **核心问题**：论文将这种错位归因于 VLM 内部的**信息流次优**。在解码过程中，文本 token 的跨模态注意力过度分散到背景或无关视觉 token 上，把噪声引入文本解码路径，干扰正确答案生成。
- **整体含义**：提升 VLM 感知能力不一定依赖重训练、视觉裁剪或额外检测器；通过**推理时直接调节文本 token 与视觉 token 之间的注意力连接**，即可让模型聚焦重要视觉证据。论文希望把“信息流”从诊断/解释工具转变为一种可控制的推理机制。

## 2. 方法论

### 2.1 核心思想

- 文本 token 在解码时只应与**重要视觉 token**交互，屏蔽无关视觉 token 的干扰。
- 重要视觉 token 的判定依据是“**token dynamics**”：重要对象区域在某些 LLM 层表现出显著、集中的激活；无关区域则跨层激活不规则、随机性高。
- 通过**熵**量化这种随机性：高熵视觉 token 被视为不重要，优先遮蔽；低熵 token 被视为重要，保留。
- 信息流调制通过修改**因果掩码（causal mask）**实现：只阻断“文本 token ↔ 被遮蔽视觉 token”的注意力，**视觉 token 之间的信息流保持不变**，因此不丢失图像内容。这一点区别于视觉 token 剪枝。

### 2.2 关键技术细节与公式

- 标准因果掩码下，第 \(i\) 行满足 \(C_{i,j}=0\) 当 \(j\le i\)，否则为 \(-\infty\)，严格限制跨模态信息流。
- 对第 \(i\) 个视觉 token，定义其 token dynamics 为跨层图像到文本注意力统计：
  - \(d^l_{v_i}=\max_j a^l_{i,j}\)，其中 \(a^l_{i,j}\) 是第 \(l\) 层第 \(i\) 个视觉 token 与第 \(j\) 个文本 token 的注意力；
  - \(D_{v_i}=\{d^l_{v_i}\}_{l=1}^L\)；
  - 平均值 \(\mu_{v_i}=\frac{1}{L}\sum_l d^l_{v_i}\)。
- 视觉 token 的 token dynamics 熵：
  - \(\mathrm{Ent}_{v_i}=\sum_{l=1}^L -\frac{d^l_{v_i}}{L\mu_{v_i}}\log\left(\frac{d^l_{v_i}}{L\mu_{v_i}}\right)\)。
  - 熵高表示跨层激活随机、不重要，优先遮蔽。
- 初始视觉注意力分布熵：
  - \(S_0=\sum_{i=1}^M -\frac{\mu_{v_i}}{\sum_i\mu_{v_i}}\log\left(\frac{\mu_{v_i}}{\sum_i\mu_{v_i}}\right)\)。
- 自适应遮蔽流程：
  1. 输入图像与文本 prompt，先做**一步 LLM 解码**收集跨层注意力

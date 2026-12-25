---
title: "Don't Show Pixels, Show Cues: Unlocking Visual Tool Reasoning in Language Models via Perception Programs"
title_zh: 不要展示像素，展示线索：用感知程序释放语言模型中的视觉工具推理
authors: "Janjua, Muhammad Kamran, Silva, Hugo, Niu, Di, Rashidi, Bahador"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Janjua_Dont_Show_Pixels_Show_Cues_Unlocking_Visual_Tool_Reasoning_in_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 多模态模型因语言先验难以利用视觉线索，导致细粒度感知不足
tldr: 该文指出多模态语言模型虽已接入深度、光流等视觉工具，却难以真正利用其输出，原因是稠密像素级表示与语言原生推理能力不匹配，导致依赖语言先验而感知薄弱。作者提出免训练的感知程序P^2，将工具输出转写为语言友好的结构化视觉线索再供模型推理。实验表明该表示方式能显著释放视觉工具带来的感知增益，而瓶颈在于输出表示而非工具调用次数或模型规模。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 543, \"height\": 847}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 480, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 480, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 480, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 522, \"height\": 527}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 389, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 433, \"height\": 393}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 487, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 434, \"height\": 393}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 390, \"height\": 393}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 367, \"height\": 393}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-janjua-dont-show-pixels-show-cues-unlocking-visual-tool-reasoning-in-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 512, \"height\": 512}]"
motivation: 多模态模型虽接入视觉工具，但稠密像素级输出与语言推理不匹配导致感知薄弱。
method: 提出免训练的感知程序，将视觉工具输出转写为语言原生的结构化视觉线索。
result: 实验显示该表示方式能有效释放视觉工具带来的细粒度推理增益。
conclusion: 瓶颈在于工具输出的表示形式，而非工具调用次数或模型规模。
---

## Abstract
Multimodal language models (MLLMs) are increasingly paired with vision tools (e.g., depth, flow, correspondence) to enhance visual reasoning. However, despite access to these tool-generated visual cues, MLLMs often fail to benefit fully from them. Existing approaches typically feed raw tool outputs into the model, but these dense, pixel-level representations are misaligned with the language-native reasoning strengths of LLMs, leading to weak perception due to reliance on language priors. We argue that, in problems where vision tools can provide the necessary visual cues, the bottleneck is not more tool calls or larger MLLMs, it is how tool outputs are represented. We introduce Perception Programs (P^2), a training-free, model-agnostic method that rewrites tool outputs into compact, structured, language-native summaries that MLLMs can directly parse and reason over. Across six perception-centric tasks in BLINK, P^2 consistently yields large improvements over base models and raw tool-augmented baselines. With GPT-5 Mini as the base model, P^2 raises its accuracy from 41.35% to 86.47% on multi-view reasoning, from 52.42 to 81.45 on relative depth, and achieves a 19.66 overall average gain across tasks, setting new state-of-the-art results. Even on smaller MLLMs, e.g., InternVL3.5-4B and Qwen3VL-4B, we observe 21-25 absolute gains from P^2 across tasks when comparing to image-based tool variants, surpassing prior agentic, supervised, and RL-based tool-use methods, without any training or model modifications.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多模态模型因语言先验难以利用视觉线索，导致细粒度感知不足。

### 2. 核心内容
该文指出多模态语言模型虽已接入深度、光流等视觉工具，却难以真正利用其输出，原因是稠密像素级表示与语言原生推理能力不匹配，导致依赖语言先验而感知薄弱。作者提出免训练的感知程序P^2，将工具输出转写为语言友好的结构化视觉线索再供模型推理。实验表明该表示方式能显著释放视觉工具带来的感知增益，而瓶颈在于输出表示而非工具调用次数或模型规模。

### 3. 对应检索需求
How do vision language models fail at fine grained visual perception and how can crop and zoom visual prompting improve detail recognition?

### 4. 来源与原文
- Source：CVPR-2026-Accepted
- OpenReview：[https://openaccess.thecvf.com/content/CVPR2026/html/Janjua_Dont_Show_Pixels_Show_Cues_Unlocking_Visual_Tool_Reasoning_in_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Janjua_Dont_Show_Pixels_Show_Cues_Unlocking_Visual_Tool_Reasoning_in_CVPR_2026_paper.html)

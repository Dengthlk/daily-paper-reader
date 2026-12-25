---
title: Token Warping Helps MLLMs Look from Nearby Viewpoints
title_zh: Token扭曲帮助多模态大模型从邻近视点观察
authors: "Lee, Phillip Y., Park, Chanho, Park, Mingue, Yoo, Seungwoo, Koo, Juil, Sung, Minhyuk"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lee_Token_Warping_Helps_MLLMs_Look_from_Nearby_Viewpoints_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 面向MLLM视点变化的Token级扭曲
tldr: 多模态大语言模型在视点变化下表现脆弱，而像素级扭曲对深度误差敏感并易产生几何畸变。本文研究ViT式MLLM中的图像Token能否作为视点变换的有效载体，比较前向与后向Token扭曲，发现后向Token扭曲通过在目标视图定义稠密网格并检索源视图Token，能更好保持结构。实验表明Token级扭曲有助于MLLM理解邻近视点场景，为视觉Token空间操作提供了新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 962, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 936, \"height\": 791}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 769, \"height\": 649}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 500, \"height\": 540}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 452, \"height\": 453}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 798, \"height\": 598}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 744, \"height\": 556}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 744, \"height\": 556}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1042, \"height\": 1042}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 1150, \"height\": 1150}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 1042, \"height\": 1041}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 1041, \"height\": 1041}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 1042, \"height\": 1042}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 430, \"height\": 424}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 1786, \"height\": 1335}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 1982, \"height\": 436}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 5, \"index\": 18, \"width\": 769, \"height\": 574}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 5, \"index\": 19, \"width\": 770, \"height\": 575}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 5, \"index\": 20, \"width\": 770, \"height\": 575}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 5, \"index\": 21, \"width\": 697, \"height\": 521}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 5, \"index\": 22, \"width\": 769, \"height\": 574}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 5, \"index\": 23, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 7, \"index\": 31, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 7, \"index\": 32, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-033.webp\", \"caption\": \"\", \"page\": 7, \"index\": 33, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-034.webp\", \"caption\": \"\", \"page\": 7, \"index\": 34, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-035.webp\", \"caption\": \"\", \"page\": 7, \"index\": 35, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-036.webp\", \"caption\": \"\", \"page\": 7, \"index\": 36, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-037.webp\", \"caption\": \"\", \"page\": 7, \"index\": 37, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-038.webp\", \"caption\": \"\", \"page\": 7, \"index\": 38, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-039.webp\", \"caption\": \"\", \"page\": 7, \"index\": 39, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-040.webp\", \"caption\": \"\", \"page\": 7, \"index\": 40, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-041.webp\", \"caption\": \"\", \"page\": 7, \"index\": 41, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-042.webp\", \"caption\": \"\", \"page\": 7, \"index\": 42, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-043.webp\", \"caption\": \"\", \"page\": 7, \"index\": 43, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-044.webp\", \"caption\": \"\", \"page\": 7, \"index\": 44, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-045.webp\", \"caption\": \"\", \"page\": 7, \"index\": 45, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-046.webp\", \"caption\": \"\", \"page\": 7, \"index\": 46, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-047.webp\", \"caption\": \"\", \"page\": 7, \"index\": 47, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-048.webp\", \"caption\": \"\", \"page\": 7, \"index\": 48, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-049.webp\", \"caption\": \"\", \"page\": 7, \"index\": 49, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-050.webp\", \"caption\": \"\", \"page\": 7, \"index\": 50, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-051.webp\", \"caption\": \"\", \"page\": 7, \"index\": 51, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-052.webp\", \"caption\": \"\", \"page\": 7, \"index\": 52, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-053.webp\", \"caption\": \"\", \"page\": 7, \"index\": 53, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-054.webp\", \"caption\": \"\", \"page\": 7, \"index\": 54, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-055.webp\", \"caption\": \"\", \"page\": 7, \"index\": 55, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-056.webp\", \"caption\": \"\", \"page\": 7, \"index\": 56, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-057.webp\", \"caption\": \"\", \"page\": 7, \"index\": 57, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-058.webp\", \"caption\": \"\", \"page\": 7, \"index\": 58, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-059.webp\", \"caption\": \"\", \"page\": 7, \"index\": 59, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-060.webp\", \"caption\": \"\", \"page\": 7, \"index\": 60, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-061.webp\", \"caption\": \"\", \"page\": 7, \"index\": 61, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-062.webp\", \"caption\": \"\", \"page\": 7, \"index\": 62, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-063.webp\", \"caption\": \"\", \"page\": 7, \"index\": 63, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-064.webp\", \"caption\": \"\", \"page\": 7, \"index\": 64, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-065.webp\", \"caption\": \"\", \"page\": 7, \"index\": 65, \"width\": 532, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-066.webp\", \"caption\": \"\", \"page\": 7, \"index\": 66, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-067.webp\", \"caption\": \"\", \"page\": 7, \"index\": 67, \"width\": 770, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-068.webp\", \"caption\": \"\", \"page\": 7, \"index\": 68, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-069.webp\", \"caption\": \"\", \"page\": 7, \"index\": 69, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-070.webp\", \"caption\": \"\", \"page\": 7, \"index\": 70, \"width\": 1296, \"height\": 968}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lee-token-warping-helps-mllms-look-from-nearby-viewpoints-cvpr-2026-paper/fig-071.webp\", \"caption\": \"\", \"page\": 7, \"index\": 71, \"width\": 532, \"height\": 392}]"
motivation: MLLM在视点变化下表现脆弱，像素级扭曲又对深度误差敏感并易引入几何畸变，需要更稳健的视觉表示操作。
method: 比较前向与后向Token扭曲，提出在目标视图网格上检索源视图Token的后向扭曲方式以支持视点变换。
result: 实验发现后向Token扭曲比像素级扭曲更能帮助MLLM理解邻近视点场景并保持结构。
conclusion: 表明图像Token可作为视点变换的有效载体，为MLLM视觉Token空间操作提供新思路。
---

## Abstract
Can warping tokens, rather than pixels, help multimodal large language models (MLLMs) understand how a scene appears from a nearby viewpoint? While MLLMs perform well on visual reasoning, they remain fragile to viewpoint changes, as pixel-wise warping is highly sensitive to small depth errors and often introduces geometric distortions. Drawing on theories of mental imagery that posit part-level structural representations as the basis for human perspective transformation, we examine whether image tokens in ViT-based MLLMs serve as an effective substrate for viewpoint changes. We compare forward and backward warping, finding that backward token warping, which defines a dense grid on the target view and retrieves a corresponding source-view token for each grid point, achieves greater stability and better preserves semantic coherence under viewpoint shifts. Experiments on our proposed ViewBench benchmark demonstrate that token-level warping enables MLLMs to reason reliably from nearby viewpoints, consistently outperforming all baselines including pixel-wise warping approaches, spatially fine-tuned MLLMs, and a generative warping method.

---

## 论文详细总结（自动生成）

# 论文总结：Token Warping Helps MLLMs Look from Nearby Viewpoints

## 1. 核心问题与研究动机

- **核心问题**：能否通过“扭曲 token 而非像素”的方式，帮助多模态大语言模型（MLLM）理解场景从邻近视点看是什么样子？
- **背景与痛点**：
  - MLLM 在视觉推理上表现良好，但对视点变化高度脆弱。即使引入显式 3D 监督（如 SpatialReasoner）或 3D 感知特征（如 VLM-3R），模型仍难以进行视角转换推理。
  - 像素级扭曲（pixel-wise warping）对深度估计误差极为敏感，容易造成局部畸变与语义退化（论文 Fig. 3 显示书本在扭曲后严重变形）。
- **理论出发点**：借鉴心理意象（mental imagery）经典理论（Shepard、Minsky、Pylyshyn、Hinton），认为人类视角变换依赖“部分级（part-level）结构描述”，而非整体对象级抽象，也非像素级表示。
- **核心假设**：ViT 式 MLLM 中的图像 token 恰好位于“对象级—像素级”之间的中间粒度，既保留丰富视觉细节，又对局部几何噪声鲁棒，因此是视角变换的合适感知基底。

## 2. 方法论

### 2.1 整体思路
- 输入：源视图图像 $I$、源位姿 $\Pi_S$、目标位姿 $\Pi_T$、内参 $K$、深度图 $D$（真值或单目估计），以及目标视角下的问题 $Q$。
- 关键做法：不合成新像素，也不生成新图像，而是在 **token 层级** 直接执行几何变换，把源视图 token 搬运到目标视角后送入 MLLM。

### 2.2 前置验证：token 对位置噪声的敏感性测试
- 对每个 token，从略微偏移的网格中心处抓取 patch，引入受控位移：对高斯随机位移做 9 邻域均值滤波平滑，按全局最大幅值归一化，再用“最大位移”超参缩放（0.0–20.0 像素）。
- 像素级对照：同时施加相同抖动并叠加 10% 位移量的像素扰动。
- 结果（Qwen2.5-VL 在 CV-Bench-2D 上）：token 位置扰动在 0–20.0 区间内准确率基本稳定，仅在 19–20 的大扰动区间出现轻微下降；像素基线明显更脆弱。这证明 token 适合作为扭曲单元。

### 2.3 扭曲函数设计

**（A）前向 vs. 后向扭曲**
- 前向扭曲：通过 $f_{S\to T}$ 把源视图 token 投影到目标视角并重新计算位置编码。问题是会产生不规则、稀疏、带大量空洞的 token 分布，对训练于密集规则网格的 MLLM 而言属于分布外输入，性能显著下降。
- 后向扭曲（主推）：先在目标视图定义**稠密规则网格**，再通过 $f_{T\to S}$ 为每个网格点回溯检索源视图对应 token。实现上基于源深度图构建轻量 3D 代理网格（proxy mesh），用光线投射（ray casting）求映射。这从构造上保证了目标视图 token 的规则性与密集性。
- 公式：$\mathbf{c}^* = f_{S\to T}(\mathbf{c}, \Pi_{S\to T}, K, D)$，其中 $\Pi_{S\to T} = \Pi_T \Pi_S^{-1}$；后向版本使用 $f_{T\to S}$。

**（B）最近邻 vs. 自适应抓取**
- 最近邻抓取（Nearest Fetching）：对映射坐标，取欧氏距离最近的已有源网格 token。
- 自适应抓取（Adaptive Fetching）：以映射坐标为 patch 中心，对源图像重新 patchify 并编码，使 token 精确居中于任意位置（突破固定网格约束）。
- 实验发现二者性能相当，但自适应抓取需要额外的重新 patchify 计算，因此**最近邻抓取是更实用的高效方案**。

### 2.4 关键超参数/实现细节
- 平滑邻域固定为 9 个网格单元。
- 所有方法在推理时仅增加极小的扭曲计算开销，**无需额外微调**。
- 基础 MLLM 为 Qwen2.5-VL-7B；目标视图物体描述的评估器为 Qwen2.5-VL-14B。

## 3. 实验设计

### 3.1 新基准：ViewBench
- **数据来源**：ScanNet 真实室内扫描中的相邻视角图像对（重叠视场），按重叠比例分难度：5–15%、15–25%、25–35%（重叠越少越难）。
- **两类任务**：
  1. **视角条件空间推理**：选取在两个视图中均可见、且左右关系在视点变化后**发生反转**的两点，标注为文本标签（ViewBench-Text）或简单几何形状（ViewBench-Shape），询问目标视角下谁在左/右。
  2. **目标视角物体描述**：在对应位置描述物体或特定视觉属性（ViewBench-Object），考察语义保真与细粒度细节保留。
- **指标**：Text/Shape 用准确率（%）；Object 用 Qwen2.5-14B 评估器按 1–10 打分。
- **数据规模**（经 oracle 过滤后）：Text 571 对、Shape 744 对、Object 300 对。

### 3.2 对比方法
- **本文方法族**（基于 Qwen2.5-VL-7B）：Token 前向、Token 后向-最近邻、Token 后向-自适应。
- **像素级扭曲**：前向、后向像素扭曲（作为红色对照行）。
- **专用空间 MLLM**：SpatialReasoner、VLM-3R、ViLaSR，以及原版 Qwen2.5-VL（均额外提供相对相机运动文本提示）。
- **生成式新视角合成**：GenWarp（相机条件扩散模型），先生成目标视角 RGB 再送 MLLM 查询。
- **Oracle**：直接使用真值目标视图图像。

### 3.3 条件设置
- 深度来源分 **GT（真值）** 与 **Pred.（单目估计）** 两种。
- 三个重叠难度等级 × 三个任务 × 两种深度 × 多种方法，构成完整对比矩阵（Tab. 1）。

## 4. 资源与算力

- 论文正文与致谢**未明确说明**所用 GPU 型号、数量、训练时长或总计算量。
- 从方法性质看，本文核心是**免训练（training-free）** 的推理时扭曲操作，不涉及大规模训练；实验主要依赖 Qwen2.5-VL-7B/14B 的推理，以及 GenWarp 等基线的运行。
- 致谢提到使用了韩国国家超级计算中心（KSC-2025-CRE-0475）等资助，但未给出具体算力配置。
- 因此，可复现性在算力层面信息不足，读者难以精确估计资源开销。

## 5. 实验数量与充分性

- **规模**：主表（Tab. 1）覆盖 3 个任务 × 3 个难度等级 × 2 种深度来源 × 约 11 种方法/变体，共数百个数值单元；另有噪声敏感性测试（Fig. 5）、定性可视化对比（Fig. 8，6 组样例）、ViewBench 构建说明与补充材料中的额外基线和定性结果。
- **充分性评估**：
  - ✅ 消融维度完整：前向/后向、最近邻/自适应、token/像素、GT/预测深度均有系统对照。
  - ✅ 基线覆盖强：包含 SOTA 专用空间 MLLM 与生成式 NVS，而非仅与简单方法对比。
  - ✅ 设置 oracle 上限作为标尺，且用 oracle 过滤筛选样本，避免不可解题。
  - ✅ 同时报告重叠难度分层，暴露方法在极端低重叠下的表现。
  - ⚠️ **公平性可议之处**：专用 MLLM 基线是在其自身训练数据上微调，本文方法零微调即胜出，虽突出方法优势，但两者并非严格同条件；作者通过额外提供相机运动文本提示部分缓解了这一差距。
  - ⚠️ 仅使用单一基础模型（Qwen2.5-VL-7B）作为本文方法的载体，跨 MLLM 架构的泛化性验证不足。

## 6. 主要结论与发现

1. **后向 token 扭曲显著优于前向 token 扭曲**：在最难设置（重叠 5–15%，GT 深度）下，ViewBench-Text 上 Backward-Nearest 比 Forward 提升 **14.57 个百分点**，ViewBench-Shape 上提升 **12.4 个百分点**。原因是前向扭曲破坏 token 网格的规则性与密集性，属于分布外输入。
2. **最近邻抓取与自适应抓取性能相当**，前者更省算力，是更实用的选择——印证了 token 级表示对局部位置误差的鲁棒性。
3. **后向 token 扭曲全面超越所有基线**：优于像素级扭曲（前向与后向）、专用空间 MLLM（SpatialReasoner、VLM-3R、ViLaSR）、生成式 NVS（GenWarp）以及原版 Qwen2.5-VL。
4. **预测深度与 GT 深度差距不大**，说明方法对深度估计噪声具有实际鲁棒性。
5. **定性观察**：像素扭曲造成严重伪影导致错误预测；GenWarp 可能幻觉或丢失物体（如 Fig. 8 第 5 行丢失简单形状，回答“none”）；token 扭曲持续给出正确答案。
6. **核心洞见**：图像 token 可作为“神经心理意象”的有效感知基底，是介于对象级抽象与像素级表示之间的合适粒度。

## 7. 优点与亮点

- **思路新颖且简洁**：把“扭曲”从像素域迁移到 token 域，免训练、推理时开销极小，工程落地门槛低。
- **认知科学理论支撑**：从心理意象的“部分级结构描述”理论出发设计方法，动机链条清晰，而非纯经验试错。
- **设计空间探索系统**：明确区分“扭曲方向（前/后向）”与“抓取策略（最近邻/自适应）”两个正交轴，并给出机制性解释（规则密集网格对 MLLM 至关重要）。
- **先验证假设再建方法**：通过受控的抓取位置噪声敏感性实验，为“token 适合扭曲”提供独立证据，逻辑严谨。
- **新基准 ViewBench 有针对性**：专门设计“左右关系反转”的题目构造法，确保题目必须真正完成视角转换才能答对；并按重叠率分难度，量化方法在极端条件下的表现。
- **对照全面且具说服力**：同时对比像素扭曲、专用空间 MLLM 与生成式 NVS，还给出 oracle 上限与 GT/预测深度双条件。

## 8. 不足与局限

- **算力信息缺失**：未报告 GPU 型号、数量、训练/推理时长，可复现性与成本评估受限。
- **基础模型单一**：

- **基础模型单一**：全部实验仅基于 Qwen2.5-VL-7B 一个载体，未验证 LLaVA、InternVL、Gemini 或其他 tokenizer/patch 网格策略不同的 MLLM；不同架构的 token 分辨率、位置编码方式（如 RoPE 2D、绝对位置嵌入）差异可能显著影响 token 扭曲的收益，跨架构泛化性仍是开放问题。
- **仍依赖深度输入**：方法虽对预测深度鲁棒，但本质上需要深度图（真值或单目估计）；在无深度传感器、单目深度严重失效的场景（透明/反光材质、低纹理墙面、细长结构）下，代理网格与光线投射映射会退化。
- **遮挡与新显露区域（disocclusion）处理有限**：后向扭曲只能从源视图“取回”已有 token，目标视角中新出现、在源视图中被遮挡或位于视场外的区域缺乏有效来源，只能依赖最近邻外推或重复 token，语义上可能不完整；论文对此类区域的失效模式缺少定量分析。
- **最近邻量化带来的表示退化**：最近邻抓取会在目标网格上产生重复 token，破坏 token 的多样性与连续性；对需要细粒度纹理或小目标（文字、细部属性）的任务可能不利，自适应抓取虽可缓解但被算力考量排除，二者权衡未在细粒度任务上单独评估。
- **基准覆盖面有限**：ViewBench 仅来自 ScanNet 室内静态场景、相邻视角、小基线运动；未涵盖大视角变化、室外/开放场景、动态物体、非刚性形变，任务也以二元左右关系反转为主，未系统考察前后关系、距离估计、遮挡推理等更丰富的空间谓词。
- **评估方法本身的偏差**：Object 任务采用 Qwen2.5-14B 作为 LLM-as-judge 打 1–10 分，裁判模型与被测模型同源（同家族），可能存在自我偏好偏差；未报告与人类评分的相关性校验，也未给出评分细则的鲁棒性检验。
- **统计严谨性不足**：样本量偏小（Text 571、Shape 744、Object 300），未报告置信区间、显著性检验、多次运行的方差，难以判断 1–2 个百分点级差异是否稳定。
- **基线的“最强形态”存疑**：GenWarp 与像素扭曲基线的实现细节（是否调参、是否给足相机条件、是否使用相同深度）交代不够充分，存在基线偏弱的可能；专用空间 MLLM 虽被额外提供相机运动文本提示，但仍非严格同条件比较。
- **理论论证偏定性**：以心理意象“部分级结构描述”为动机颇具启发性，但缺少对“token 表示确实对应 part-level 结构”的实证支撑（如表示探针、注意力分析、token 与物体部件的对应性可视化），认知科学类比更多停留在概念层面。
- **代理网格的几何简化**：基于单层深度构建的轻量 proxy mesh 对薄结构、遮挡边界会产生拉伸/穿透伪影，映射精度在几何复杂区域可能下降，论文未定量刻画映射误差与最终性能的关系。

## 9. 可借鉴的研究范式与启示

- **“在表示层而非像素层做几何操作”** 是一条通用的低成本思路，可迁移到视频（token 级时间插值/视角变换）、多视角融合、机器人第一人称视角迁移等场景。
- **先做敏感性实验再设计方法** 的论证结构值得学习：用受控噪声实验确立“token 是合适扭曲单元”的前提，再展开方法设计，使方法选择具有可检验的动机。
- **“保持输入分布内”这一设计原则** 具有普适价值：后向扭曲之所以胜出，本质是维持了 MLLM 预训练时的稠密规则网格分布，这提示任何对 MLLM 输入做几何/结构改造的工作都应优先考虑分布一致性。
- **难度分层的基准构造法**（按视场重叠率划分 5–15%/15–25%/25–35%）为视角相关任务提供了可复用的评测设计模板；“关系反转”题型构造法可有效排除“靠单视图先验蒙对”的捷径。
- **免训练、推理时即插即用** 的定位使该方法易于与现有 MLLM 管线组合，也便于作为其他空间推理方法的增强模块。

## 10. 总体评价

本文提出了一种概念清晰、实现简洁、理论上有所依托的视角变换方案：将几何扭曲从像素域上移到 token 域，并以“后向扭曲 + 最近邻抓取”的组合在保持输入分布规则性的同时实现极低开销的视角迁移。方法在自建 ViewBench 上系统性优于像素扭曲、专用空间 MLLM 与生成式新视角合成基线，且对预测深度噪声表现出实际鲁棒性；其核心洞见——图像 token 是介于对象级抽象与像素级表示之间、适合承载“神经心理意象”的中间粒度——具有独立的方法论价值。

主要短板在于：载体模型单一、基准场景与任务类型偏窄、评估依赖同源 LLM 裁判、统计检验与算力信息缺失，以及对遮挡/新显露区域和几何复杂结构的处理缺乏深入分析。总体而言，这是一篇**动机扎实、设计精巧、实验对照较为全面但覆盖面与外推性仍待扩展**的工作，适合作为“表示层几何操作”方向的基础性参考，并留出了跨架构泛化、遮挡补全、细粒度保真与更严格评测等多条后续研究路径。

（完）

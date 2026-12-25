---
title: "Seeing What Matters: A Training-Free Self-Guided Framework for Multimodal Detail Perception and Reasoning"
title_zh: 看见关键：面向多模态细节感知与推理的免训练自引导框架
authors: "Ma, Mingjie, ma, yichao, Yang, Zhong, Li, Guohui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ma_Seeing_What_Matters_A_Training-Free_Self-Guided_Framework_for_Multimodal_Detail_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 免训练的扫描-定位-聚焦框架，缓解细粒度细节上的模糊视觉
tldr: 固定分辨率的多模态大模型在细粒度视觉细节上常因注意力分散与视觉模糊而失效。本文提出免训练、自引导的推理框架SLoFo，模拟人类扫描-定位-聚焦过程：语义分支构建基于梯度的语义相关图，结构分支估计视觉token独特性，二者融合定位关键区域后再聚焦放大以获取细节证据。实验表明该框架在多个细粒度基准上提升了细节感知与推理准确率，且无需额外训练即可即插即用，为局部裁剪放大型视觉提示提供了通用范式。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 2250, \"height\": 1500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1019, \"height\": 686}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 406, \"height\": 319}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1024, \"height\": 683}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 1024, \"height\": 683}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 1024, \"height\": 683}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 1024, \"height\": 683}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 1024, \"height\": 683}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 1389, \"height\": 788}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 858, \"height\": 696}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 619, \"height\": 619}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 2250, \"height\": 1500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ma-seeing-what-matters-a-training-free-self-guided-framework-for-multimodal-detail-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 619, \"height\": 619}]"
motivation: 固定分辨率多模态模型因注意力分散与视觉模糊，难以感知细粒度视觉细节。
method: 提出免训练框架SLoFo，用语义相关图与token独特性双分支定位关键区域并聚焦放大。
result: 在多个细粒度任务上提升细节感知与推理准确率，无需额外训练即可即插即用。
conclusion: 模拟扫描-定位-聚焦的主动视觉搜索可有效弥补固定分辨率模型的细节感知缺陷。
---

## Abstract
Multimodal large language models (MLLMs) have achieved remarkable success on diverse visual-language tasks. However, fixed-resolution models face challenges in perceiving fine-grained visual details, particularly due to *distracted attention* and *blurry vision*. To address these issues, we propose **SLoFo**, a training-free and self-guided inference framework that mimics the human "**S**can-**Lo**cate-**Fo**cus" process. SLoFo first adopts a dual-branch mechanism to identify critical image regions: the Semantic branch constructs a gradient-based semantic relevance map, and the Structure branch estimates visual token uniqueness offering complementary and robust evidence. By combining both branches, SLoFo perceives and explicitly crop critical regions. During inference, with additional cropped sub-image, SLoFo applies a progressive visual token pruning strategy to improve attention focus on key areas while reducing computational overhead. Experiments on detail-sensitive and general-purpose benchmarks show that SLoFo consistently improves accuracy (+4.79% on TextVQA, +2.58% on GQA) and robustness (+4.60% on POPE-MSCOCO adversarial) without training or external modules.

---

## 论文详细总结（自动生成）

# 论文结构化总结：《Seeing What Matters: A Training-Free Self-Guided Framework for Multimodal Detail Perception and Reasoning》（SLoFo, CVPR 2026）

## 1. 核心问题与整体含义（研究动机与背景）

- **问题定位**：固定分辨率的 MLLMs（如 LLaVA-v1.5 将图像统一处理为 336×336）在细粒度视觉细节感知上系统性失效，论文归纳为两类根因：
  - **注意力分散（Distracted Attention）**：语义无关的背景区域仍获得显著注意力（如图 1 中 V* 示例，无关区域红框吸引注意）。
  - **视觉模糊（Blurry Vision）**：固定输入分辨率使模型无法"放大"检视局部细节。
- **典型失败案例**：V* 基准上询问"黄色背包女子的姿态"，LLaVA-v1.5 误选 A（walking），正确答案为 C（squatting）。
- **研究背景**：训练高分辨率 MLLM 代价高昂；但预训练 MLLM 已具备"涌现"的注意力规划能力（参考 LLM 的 response planning 现象），因此可以**不训练、不加外部模块**，仅靠模型自身完成区域发现。
- **整体含义**：提出 **SLoFo**（**S**can-**Lo**cate-**Fo**cus），模仿人类"先扫描建上下文 → 依问题定位关键区 → 放大聚焦"的主动视觉搜索过程，作为可即插即用的推理期框架，同时提升精度、鲁棒性与推理效率。

## 2. 方法论

### 2.1 总体流程（两阶段）

- **Scan-Locate 阶段**：融合语义与结构双分支生成"语义-结构重要性图（SSIM）"，滑动窗口裁剪出关键子图 `I_sub`，推理输入变为 `(I, I_sub, X)`。
- **Focus 阶段**：在 LLM 层间分阶段剪除原始图像的低相关 token，提升信噪比并抵消子图带来的额外 token 开销。

### 2.2 语义分支（Semantic Branch）

- 将**第一个待生成 token（即最后一个输入 token）作为"规划锚点"（planning anchor）**，其注意力编码了完整预期回答的全局属性。
- 在第 `l` 层提取锚点到视觉 token 的注意力图 `A_la2v ∈ R^{Nv}`。
- 将锚点经 LM head 前向采样一个**伪 token `ŷ0`**（不进入最终答案，仅作语义监督）。
- 对 `A_la2v` 求 `ŷ0` 的梯度并截断负值：`G_v = σ(∇_{A_la2v} ŷ0)`，表示各视觉 token 注意力对决策的因果敏感性。
- 语义影响图：**`A_v = A_la2v ⊙ G_v`**（逐元素乘积），即"真实语义影响力"。

### 2.3 结构分支（Structure Branch）

- **动机**：应对 attention sink 与高频噪声边界——无信息区域也可能获得高 `A_v`。
- 取**浅层 `l'`** 的视觉隐藏状态 `H_v ∈ R^{Nv×Dt}`，用 **PCA** 投影至低维子空间 `D_PCA ≪ Dt` 再重建得 `Ĥ_v`。
- 计算逐 token 重建误差：`E_rec = (1/√Dt) · Σ_d (H_v − Ĥ_v)² ∈ R^{Nv}`。
- **直观**：重建误差小 → 特征可由少数主成分表达 → 冗余/背景（主色调、平坦区域）；误差大 → 结构独特、信息量大。
- 优点：轻量、模型无关、**无需训练或额外监督**。

### 2.4 子图裁剪

- 融合图：**`A_SSIM = β_s · A_v + (1 − β_s) · E_rec`**。
- 在多种窗口尺寸上做**滑动窗口搜索**，选取**内部与邻域对比度最大**的窗口（避免窗口过大或贴图像边缘）。
- 裁剪得 `I_sub`，与新输入 `(I, I_sub, X)` 一起送入 MLLM 推理。

### 2.5 Focus 阶段：逐阶段 token 剪枝

- 依据两条经验观察：① 视觉信息主要在 LLM **早期层**被利用；② MLLM 能基于语义+结构信号区分信息性 token。
- 将 LLM 层等分为 **K 个阶段**；在每个阶段末层 `l_j` 提取规划锚点到**原始图像所有剩余 token** 的注意力，剪除排名末位百分位的 token。
- 效果：逐步提高前景/背景注意力对比（论文图 2 中聚焦 token 比例由 52.69% → 84.31% → 93.67%），并降低推理负担；**子图 token 始终保留**以强化聚焦。

### 2.6 高分辨率扩展（SLoFo high-res）

- Scan-Locate：将高分辨率图切成近正方形小块，逐块跑 SLoFo 流程并汇总 SSIM 得全局 SSIM，再裁剪子图。
- Focus：两张图仍按默认分辨率（336²）处理。

### 2.7 关键超参数

`l = 14`（语义分支）、`l' = 7`（结构分支）、`D_PCA = 20`、`β_s = 0.7`、`K = 4` 阶段、每阶段剪除剩余原始图像 token 的 50%。

## 3. 实验设计

- **主模型**：LLaVA-v1.5-7B（CLIP 视觉编码器 + Vicuna 语言模型）。
- **数据集（12 个 benchmark，分三大类）**：
  - *小细节感知*：TextVQA、POPE、DocVQA、V*（分辨率约 ≤2K）。
  - *微小细节感知*：HR-Bench-4K、HR-Bench-8K（超高分辨率）。
  - *通用视觉推理*：GQA、SEED-Bench(Image)、VQAv2、ScienceQA(Image)、VizWiz、MME。
- **对比方法**：
  - 同量级 MLLM：InstructBLIP-Vicuna-7B、MiniGPT4-Vicuna-7B、DeepSeek-VL-7B、LLaVA-v1.5-7B，另含 QwenVL-chat。
  - 视觉定位/搜索类：ViCrop-LLaVA、DyFo-LLaVA、SEAL。
  - 分辨率说明：InstructBLIP 与 SEAL 用 224²，QwenVL-chat 用 448²，其余 336²。
- **额外评测**：POPE 在 MSCOCO / A-OKVQA / GQA 三个数据源 × random / popular / adversarial 三设置下，报告 Acc、P、R、F1。
- **消融与敏感性**：
  - 三组件（S1 语义分支 / S2 结构分支 / TP token 剪枝）组合消融，加"纯注意力（S1 pure att）"变体。
  - 注意力层 `l`（3–16）扫描；`l'`（2–10）与 `β_s`（0.99–0.60）二维网格搜索。
  - 推理开销对比（GPU/CPU）、案例分析（TextVQA、V*）。

## 4. 资源与算力

- 论文**未报告训练算力**（本方法为免训练框架，无训练阶段）。
- 仅给出**推理开销**：单张 **RTX 4090 24GB** 上 TextVQA 每样本 Scan

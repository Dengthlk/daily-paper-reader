---
title: "UVU: Improving Multimodal Understanding via Vision-Language Unified Autoregressive Paradigm"
title_zh: UVU：通过视觉语言统一自回归范式改进多模态理解
authors: "Kan, Zhehan, Jiang, Xinghua, Liu, Yanlin, Yang, Xiaochen, Wei, Zhixiang, Liu, Shifeng, Zhu, Yubo, Liao, Qingmin, Yang, Wenming, Li, Xin, Liu, Yinsong, Jiang, Deqiang, Sun, Xing"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kan_UVU_Improving_Multimodal_Understanding_via_Vision-Language_Unified_Autoregressive_Paradigm_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 预训练视觉监督提升细粒度多模态理解
tldr: 该文针对多模态大模型细粒度视觉理解受限于稀疏文本监督、视觉监督多在表示固定后才介入的问题，提出视觉语言统一自回归范式 UVU。方法在预训练阶段直接引入像素级图像块监督，使视觉表示与文本令牌在统一自回归框架中共同塑造感知骨干。实验表明该范式能增强细粒度多模态理解，说明早期视觉监督对构建感知能力具有关键作用。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 754, \"height\": 403}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 4167, \"height\": 2365}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 2419, \"height\": 1282}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 2952, \"height\": 528}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 2241, \"height\": 1316}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 3284, \"height\": 814}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kan-uvu-improving-multimodal-understanding-via-vision-language-unified-autoregressive-paradigm-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1408, \"height\": 610}]"
motivation: 多模态大模型细粒度视觉理解受稀疏文本监督限制，后训练视觉监督难以重塑感知骨干。
method: 提出 UVU，在预训练阶段将像素级图像块监督与文本令牌纳入统一视觉语言自回归框架。
result: 实验显示早期视觉监督可增强细粒度视觉表征和多模态理解表现。
conclusion: 表明把视觉监督前置到预训练是改进多模态感知骨干的有效路径。
---

## Abstract
Despite remarkable advancements in multimodal large language models (MLLMs), their fine-grained visual understanding is constrained by a primary reliance on sparse textual supervision. Existing efforts to introduce visual supervision typically do so during post-training, when visual representations have already been largely fixed, causing such signals to act mainly as auxiliary constraints rather than as a primary force for shaping perceptual features. In this paper, we aim to fundamentally reshape the model's perceptual backbone by incorporating vision supervision directly into the pre-training stage. We observe that pixel-level image patches and textual tokens naturally coexist in a shared, raw high-dimensional space characterized by an inherent input symmetry. Leveraging this insight, we propose UVU, a novel vision-language unified autoregressive framework that eschews vector quantization. It uniquely employs continuous visual encoding for lossless representation of visual inputs and proposes a large-scale iterative hierarchical clustering algorithm to construct a pixel-level visual codebook, thereby extending the vocabulary for unified supervision and enabling autoregressive generation of pixel-level image tokens alongside textual tokens. UVU effectively synergizes pixel-level visual perception with semantic-level visual understanding, internalizing visual reconstruction capabilities and unlocking the facilitative role of visual supervision in enhancing understanding in the pre-training stage. Extensive experiments across multiple tasks demonstrate that MLLMs are capable of achieving superior multimodal understanding performance under the supervised learning paradigm of UVU.

---

## 论文详细总结（自动生成）

# UVU 论文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：多模态大语言模型（MLLM）的细粒度视觉理解能力受限于稀疏的文本监督，视觉表征主要依赖对比学习编码器 + 文本中心监督来学习，难以获得直接、细粒度的感知信号。
- **关键缺口**：现有引入视觉监督的工作（如视觉-文本对齐、预测/重建视觉 tokenizer 特征、MIM、DiT 预测特征等）大多在**后训练阶段**施加视觉监督。此时视觉表征已被大规模预训练基本定型，视觉信号只能作为辅助约束或微调目标，难以从根本上重塑感知骨干。
- **核心问题**：能否把显式视觉监督**前置到预训练阶段**，使其成为塑造视觉表征的主要力量，从而真正提升 MLLM 的感知与理解能力？
- **整体含义**：论文认为，在统一的视觉-语言自回归框架中，像素级图像块与文本 token 天然共存于共享的原始高维空间，具有“输入对称性”，因此可以绕过 VQ，直接在像素级构建视觉码本，实现“视觉生成监督 → 增强多模态理解”的范式转换。

## 2. 方法论

### 2.1 核心思想
- 摒弃传统 AR+VQ 范式，提出 **UVU（Vision-Language Unified Autoregressive）**：输入端采用**连续视觉编码**（无损表示），输出端通过**像素级视觉码本**扩展词表，使图像 token 与文本 token 在统一自回归框架中联合生成与监督。
- 目标：缓解图文损失梯度正交问题，内部化视觉重建能力（不依赖外部视觉解码器），在预训练阶段协同像素级感知与语义级理解。

### 2.2 对 AR+VQ 范式的三点诊断
1. **输入离散化信息损失**：VQ 将连续视觉特征离散化，损失高层语义细节。
2. **梯度正交冲突**：图像 token 位于 VQ 后低维空间，文本 token 位于高维语义空间，导致图像损失梯度（偏重低维重建）与文本损失梯度（偏重高维语义一致）方向正交甚至相反。论文用梯度夹角 $\cos\theta = \frac{\nabla_i \cdot \nabla_t}{\|\nabla_i\|\|\nabla_t\|}$ 量化，发现 AR+VQ 基线夹角持续 ≥90°。
3. **重建能力外化**：依赖外部视觉解码器，割裂模型内部视觉理解，无法端到端学习。

### 2.3 像素级视觉码本构建（大规模迭代层次聚类）
- **码字维度**：将 $32\times32\times3$ 图像块展平为 3072 维向量；基于自然图像流形理论，聚焦 512×512 及以上分辨率图像，最终码本规模 **200K**。
- **质量指标**：
  - 像素空间覆盖率 PSC：$PSC = \frac{\min_k \max_{p_i \in S_k}\|p_i - c_k\|_2}{K_{active}}$
  - 像素表示精度 PRP：$PRP = 1 - \frac{1}{M}\sum_{m=1}^{M}\frac{\|\hat{p}_m - p_m\|_2^2}{\sigma^2_{max}}$
  - 联合优化目标：$\max_C (PSC + PRP)$
- **算法流程**（基于 Faiss 分布式流式计算）：
  1. 从 100 万张图像裁剪 **20 亿**个 32×32×3 patch；
  2. 对 3072 维特征施加**正弦位置编码**，引入空间归纳偏置；
  3. 随机初始化 200K 聚类中心，分配最近中心，按距离去重后执行初始 K-means；
  4. 迭代阶段：每轮采样 **2000 万** patch，过滤样本数 $|S_k|<\delta$ 的长尾簇并缓存；对有效距离分布做层次采样，维护全局距离字典；缓存累积至阈值 $\alpha$ 后重新聚类更新中心：
     $c_k^{(t+1)} = \frac{1}{|S_k^{(t)}|}\sum_{p_i \in S_k^{(t)}} p_i$
  5. 迭代至收敛，支持增量优化与领域特化扩展。

### 2.4 统一自回归训练
- 文本 token 经 embedding 层转为文本嵌入；视觉连续特征经 SigLIP-2 提取并投影后与文本嵌入拼接，送入 LLM 解码器做 next-token 预测。
- 联合损失：$\mathcal{L} = 0.5 \cdot \mathcal{L}_{image} + \mathcal{L}_{text}$
- **长尾分布处理**：统计 50 亿图像 token ID 样本，按逆频率采样 $p_k = \frac{1/f_k}{\sum_j 1/f_j}$ 均衡学习概率；batch 内二次随机动态采样 $Image\ token\ ID_b \sim Uniform(\{k \mid p_k > \tau_b\})$ 平衡图文 token 数量。
- **SFT 阶段**：停止图像 token 的损失监督，聚焦指令理解。

## 3. 实验设计

- **训练数据**：共 **1.04 万亿 tokens**，来自 LLaVA-OneVision、FineVision、Cauldron、Cambrian-7M 及自有数据；涵盖纯文本、图文、图文交错三种模态。
- **模型组件**：LLM 骨干为 **Qwen2.5-3B-Instruct**，视觉编码器为 **SigLIP2-so400m-patch16-naflex**。
- **训练配置**：per-GPU batch size = 1，序列长度 32K，AdamW 优化器，学习率 2e-5，warmup 比例 0.01。
- **评测 Benchmark（12 个）**：SEED-Bench、VisuLogic、MMStar、MME、CVBench-2D、CVBench-3D、VLMBlind、RefCOCO、LISA-Grounding、ScienceQA、BLINK、HallusionBench。
- **对比方法（7 个外部模型 + 自身消融版本）**：Qwen2.5-VL 3B、GLM-4v 9B、InternVL2 2B、LLaVA-OV 7B、DeepSeek-VL 7B、ShareGPT4V 13B、LLaVA-v1.5 13B，以及 UVU*（无视觉监督版本）。
- **消融实验**：
  - 表 1：视觉监督方式（无监督 / AR+VQ / UVU），指标 MMStar、RefCOCO、MMB；
  - 表 2：码本大小（50k / 100k / 200k / 500k），报告 PSC、PRP 与下游指标；
  - 表 3：码本构建方法（K-means → +位置编码 → +迭代层次聚类）。
- **定性分析**：图像重建结果对比（图 6）、视觉注意力热图对比（图 7，三种范式）。

## 4. 资源与算力

- **未明确说明**：论文**没有报告** GPU 型号、GPU 数量、总训练时长或总 GPU 小时数。
- 仅提供部分训练线索：per-GPU batch size 为 1、序列长度 32K、总训练 token 数 1.04 万亿、优化器与学习率设置；码本聚类基于 Faiss 分布式流式计算，但未给出具体硬件规模。因此算力开销与可复现成本无法从文中直接评估。

## 5. 实验数量与充分性

- **实验规模**：主结果表 4 覆盖 12 个 benchmark × 8 个模型（含 UVU 与 UVU*）；另含 3 组消融表（视觉监督 3 组、码本大小 4 组、码本构建 3 组），加梯度正交性分析、重建可视化、注意力热图，共约 20+ 组实验配置。
- **充分性**：
  - 优点：主评测维度多样（感知、推理、定位、幻觉、科学 QA），消融覆盖了监督方式、码本规模与构建算法等关键设计点，并有梯度角度等机制性分析。
  - 不足：未与其他视觉监督方法（如 DiT 预测特征、MIM、VFM 对齐等）做直接横向对比；仅在 3B 单一规模上验证，缺少规模化（7B/更大）结论；训练数据含自有数据，外部复现与公平性存在一定不确定；SFT 停止图像监督的设定未做消融。

## 6. 主要结论与发现

- **预训练阶段视觉监督有效**：UVU 在 12 个 benchmark 上整体优于同规模及更大规模的主流 MLLM（如 Qwen2.5-VL 3B、LLaVA-OV 7B、InternVL2 2B 等）。
- **AR+VQ 损害理解**：AR+VQ 视觉监督显著降低性能（MMStar 52.9→46.5，RefCOCO 85.6→79.6，MMB 74.3→68.2），而 UVU 反而提升（MMStar 55.0，RefCOCO 91.8，MMB 76.1），验证了 VQ 范式的问题诊断。
- **梯度正交性缓解**：UVU 的图文损失梯度夹角保持在 90° 以下，实现协同优化；AR+VQ 持续 ≥90°，优化路径冲突。
- **码本规模效应**：PRP 随码本增大持续提升（86.42%→96.04%），理解性能同步提升；PSC 稳定，体现聚类算法鲁棒性；200K 在重建质量与推理效率间取得平衡（500K 收益有限）。
- **构建组件均有效**：位置编码与迭代层次聚类分别带来 PSC/PRP 与下游性能的显著提升（K-means 70.14% PRP → 完整方法 95.63%）。
- **能力内部化**：UVU 无需外部视觉解码器即可完成细节级图像重建，注意力更集中于语义相关区域，细粒度感知能力更强。
- **感知任务收益最大**：在 RefCOCO、LISA、CVBench、BLINK 等强视觉感知任务上提升尤为突出。

## 7. 优点

- **视角新颖**：明确提出“把视觉监督前置到预训练”的问题设定，并论证后训练监督的局限性，具有范式层面意义。
- **方法论有针对性**：基于“输入对称性”洞察，绕过 VQ 与外部解码器，实现连续输入 + 像素级码本输出的统一自回归设计，逻辑自洽。
- **码本构建工程性强**：提出 PSC/PRP 两个可量化指标，迭代层次聚类算法支持去重、长尾过滤、层次采样、缓存与增量优化，并具备领域特化扩展接口。
- **机制性分析扎实**：通过图像/文本损失梯度夹角定量揭示 VQ 范式的正交冲突，为方法设计提供理论依据，而非纯经验堆叠。
- **训练策略细致**：逆频率采样 + batch 内动态阈值采样缓解图像 token 长尾与图文 token 失衡问题。
- **实验覆盖广**：12 个 benchmark 覆盖感知、推理、定位、幻觉等多种能力，消融维度清晰。

## 8. 不足与局限

- **算力信息缺失**：未报告 GPU 型号、数量、训练时长，工程复现与成本评估困难。
- **模型规模单一**：仅在 3B 骨干上验证，未验证向 7B/更大模型的可扩展性，结论泛化性存疑。
- **码本构建成本高**：依赖 100 万张图像、20 亿 patch、200K 码字的聚类，数据与计算开销大；32×32 patch 粒度对极细粒度细节仍有限。
- **对比不够完整**：缺少与 DiT 预测、MIM、VFM 对齐等主流视觉监督方法的直接对比；训练含自有数据，可复现性与公平性受限。
- **SFT 阶段设定未验证**：停止图像 token 监督的决策缺乏消融支撑。
- **评测偏差风险**：部分对比模型规模/训练数据/训练阶段不同（如 13B 模型、专有数据），横向对比的严格公平性有限。
- **应用限制**：论文提到因具备图像生成能力，未来可引入生成数据进一步增强，说明当前版本尚未充分利用生成能力；重建可视化显示细节仍有限（图 6）。

（完）

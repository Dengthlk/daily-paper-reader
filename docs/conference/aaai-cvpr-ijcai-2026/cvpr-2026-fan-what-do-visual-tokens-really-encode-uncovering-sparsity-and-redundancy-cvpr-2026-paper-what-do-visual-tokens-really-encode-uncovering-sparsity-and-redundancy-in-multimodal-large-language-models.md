---
title: What Do Visual Tokens Really Encode? Uncovering Sparsity and Redundancy in Multimodal Large Language Models
title_zh: 视觉 Token 究竟编码了什么？揭示多模态大语言模型中的稀疏性与冗余性
authors: "Fan, Yingqi, Tong, Junlong, Zhao, Anhao, Shen, Xiaoyu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Fan_What_Do_Visual_Tokens_Really_Encode_Uncovering_Sparsity_and_Redundancy_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 视觉 token 分为 sink、dead、alive 三类，alive token 在 patch 压缩下已编码细粒度线索
tldr: 多模态大语言模型将视觉 token 投影到语言模型嵌入空间，但其内部语义组织仍不清楚。本文提出 EmbedLens 探针与双重分析框架，发现输入层视觉 token 明显分为 sink、dead 与 alive 三类，仅约六成 alive token 携带图像特有信息。借助 patch 压缩基准，作者进一步证明这些 token 已编码丰富的细粒度线索，为视觉 token 剪枝与压缩提供了机制依据。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型中视觉 token 的内部语义结构与处理方式仍缺乏清晰认识。
method: 提出 EmbedLens 探针工具与双重分析框架，并结合 patch 压缩基准做细粒度分析。
result: 视觉 token 分为 sink、dead 和 alive 三类，仅约六成 alive token 携带图像特有信息。
conclusion: 揭示了视觉 token 的语义稀疏与冗余，为视觉 token 压缩与剪枝提供依据。
---

## Abstract
Multimodal large language models (MLLMs) project visual tokens into the embedding space of language models, yet the internal structuring and processing of visual semantics remain poorly understood. In this work, we introduce a two-fold analytical framework featuring a novel probing tool, EmbedLens, to conduct a fine-grained analysis. We uncover a pronounced semantic sparsity at the input level: visual tokens consistently partition into sink, dead, and alive categories. Remarkably, only the alive tokens, comprising ~60% of the total input, carry image-specific meaning. Furthermore, using a targeted patch-compression benchmark, we demonstrate that these alive tokens already encode rich, fine-grained cues (e.g., objects, colors, and OCR) prior to entering the LLM. Internal visual computations (such as visual attention and feed-forward networks) are redundant for most standard tasks. For the small subset of highly vision-centric tasks that actually benefit from internal processing, we reveal that alive tokens naturally align with intermediate LLM layers rather than the initial embedding space, indicating that shallow-layer processing is unnecessary and that direct mid-layer injection is both sufficient. Ultimately, our findings provide a unified mechanistic view of visual token processing, paving the way for more efficient and interpretable MLLM architectures through selective token pruning, minimized visual computation, and mid-layer injection.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：多模态大语言模型（MLLM）通常由视觉编码器（如 CLIP）产生 patch 级视觉 token，再经投影器映射到 LLM 的词嵌入空间。由此形成结构性张力：对比预训练强调**全局图像-文本对齐**，而 LLM 以**局部 patch token 序列**接收信息。
- **核心问题**：视觉 token 进入 LLM 后究竟编码了什么？它们是否都携带图像语义？语义在 token 间如何分布？LLM 内部的视觉自注意力/FFN 是否必要？若必要，发生在网络什么深度？
- **整体含义**：论文试图给出视觉 token 在 MLLM 中“组织—解码—处理”的统一机制视图，为视觉 token 剪枝、压缩、减少视觉计算和中层注入等高效、可解释架构提供依据。

## 2. 方法论

- **核心思想**：提出“双重分析框架”：
  1. 用相似度聚类刻画输入层视觉 token 的宏观结构；
  2. 提出 **EmbedLens** 探针，在 LLM 输入嵌入空间中细粒度探测每个 token/簇的语义。
- **EmbedLens 关键细节**：
  - 给定投影后的视觉表示 \(h\)，在模型输入词嵌入矩阵 \(W_E\) 的所有 token 嵌入中计算余弦相似度，并取 top-\(k\) 最近 token 作为语义解释。
  - 与 LogitLens 不同，EmbedLens 直接探测**输入嵌入空间**，避免混淆语义来自视觉编码器/投影器还是语言骨干。
  - 用簇质心的 EmbedLens 检索结果作为文本锚点，实现跨图像、跨层的簇跟踪。
- **语义识别验证**：在 MS COCO 2017 上做标签-token 匹配：若标注物体标签出现在某视觉 token 的 top-5 检索结果中则计为命中，并统计不同层准确率。
- **三类 token 划分**：
  - **Sink tokens**：跨图像高度同质、图像无关，起结构/注意力稳定作用；
  - **Dead tokens**：同样图像无关，但注意力低、语义空洞；
  - **Alive tokens**：靠近文本语义中心，携带图像特有语义，是主要语义载体。
- **干预与机制分析**：
  - 对 sink/dead/alive 簇做输入层剪枝；
  - 做子层跳过、视觉-only MHA/FFN 置零（layer decoupling）、浅层跳过；
  - 缩放视觉 token 范数，检验浅层处理是否被高范数抑制；
  - 构造 patch 压缩诊断基准，测试单 patch 内多语义属性解码。

## 3. 实验设计

- **数据集/场景**：
  - MS COCO：用于聚类统计（约 10K 样本）、跨图像 sink 分析（1,000 图像）、物体标签匹配与语义稀疏统计；
  - 下游评测基准：
    - General VQA：GQA、MME、MMBench en dev、MMStar；
    - OCR：TextVQA val、OCRBench、DocVQA；
    - CV-centric：RefCOCO+ REC val、RefCOCO REC testA/B；
    - Hallucination：POPE、HallusionBench。
  - 自建 **patch-compression benchmark**：70 张图像，含 object、OCR、OCR+不同背景色三组，问物体识别、颜色、计数三类问题。
- **模型**：LLaVA-1.5-7B/13B、Qwen2.5-VL-8B、InternVL3-8B；主要剪枝/干预实验以 LLaVA-1.5 7B 为主。
- **对比/基线**：
  - EmbedLens 与 LogitLens 的标签-token 匹配准确率对比；
  - 原始模型 vs sink 剪枝、dead 剪枝、随机剪枝同数量 alive token；
  - 原始模型 vs 子层跳过、视觉 MHA/FFN 解耦、浅层跳过；
  - 原始范数 vs 视觉嵌入缩放 0.01。
- **主要表格**：Tab.1 sink 剪枝/子层跳过；Tab.2 dead 剪枝与随机剪枝；Tab.3 layer decoupling 与浅层跳过。†标注部分为 training-based 方法。

## 4. 资源与算力

- 论文正文与给定提取文本中**未明确说明** GPU 型号、数量、训练时长、总计算量等算力信息。
- 文中部分干预被标注为 training-based（†），但未给出训练配置、训练步数或硬件细节。因此无法据此总结具体算力消耗；这也影响复现与成本评估。

## 5. 实验数量与充分性

- **实验数量**：粗略统计包含十余组至二十余项分析/消融：
  - 多模型 EmbedLens 标签匹配；
  - COCO 聚类与跨图像稳定性统计；
  - sink、dead、alive 剪枝；
  - 4 组 sink 子层跳过；
  - 语义稀疏逐层统计；
  - 范数缩放；
  - patch 压缩基准三类问题；
  - 2 组视觉子层解耦；
  - 5 组浅层跳过（\(L_{in}=4,5,6,8,10\)）等。
- **充分性**：
  - 优点：有跨模型探针验证、多任务基准、随机剪枝对照、逐层机制分析，整体较系统。
  - 局限：核心剪枝/解耦/浅层跳过干预主要在 LLaVA-1.5 7B 上报告，跨架构干预验证不足；patch 基准仅 70 图，统计效力有限；部分 training-based 干预缺少训练细节；聚类阈值、sink 判定阈值等超参敏感性分析较少。
- **客观与公平性**：随机剪枝同数量 token 的对照设计较公平；多基准平均降低单任务偏差。但 training-based 方法若训练预算不一致，可能影响公平比较；论文未充分披露相关训练成本。

## 6. 主要结论与发现

- 输入层视觉 token 明显分为 **sink、dead、alive** 三类；约 **40%** 为 sink/dead，仅约 **60% alive** 携带图像特有语义。
- Sink tokens 可安全剪除；LLM 视觉 sink 在 MLP-2 后与 BOS 表示高度对齐，MLP-2 可视为“sink aligner”。
- Dead tokens 约 30%，语义空洞、跨层表示几乎不变、跨模态注意力低，剪除后性能不降甚至提升；它们在 CLIP 后段（约第 21 层）形成。
- Alive tokens 已具“预语言”语义，单 patch 可捆绑物体、颜色、OCR 等多属性；但语义 grounding 高度稀疏：输入时约 2% 物体 token 可检索到标注标签，第 7 层后约 10%，全体视觉 token 峰值低于 7%。
- LLM 内部视觉计算对多数标准任务冗余：禁用视觉 FFN/自注意力对通用 VQA 影响小，幻觉任务甚至可能改善；CV-centric 任务更依赖 vMHA，OCR 依赖 vMHA 与 vFFN。
- 视觉 token 范数天然对齐 LLM 中层表示，浅层处理不必要甚至有害；跳过前 5–7 层可保持或提升部分任务，尤其 CV-centric。
- Patch 诊断显示：MLLM 可解码单 patch 多语义轨迹；细粒度 OCR 受子词 tokenization 限制；颜色判断存在背景主导偏差。

## 7. 优点

- **机制导向**：从输入层语义结构、内部计算必要性到网络深度对齐，形成统一分析链条。
- **探针设计实用**：EmbedLens 模型无关、直接作用于输入嵌入空间，可跨 LLaVA、Qwen-VL、InternVL 等家族使用。
- **发现具有实践价值**：sink/dead 剪枝、减少视觉子层计算、中层注入等可直接指导高效 MLLM 设计。
- **实验对照较清晰**：随机剪枝对照、多基准平均、逐层/逐子层干预，增强因果解释力。
- **多语义与 tokenization 分析**：patch 压缩基准揭示单 patch 多属性编码及 OCR/颜色偏差，补充机制细节。

## 8. 不足与局限

- **算力与训练细节缺失**：未报告 GPU、训练时长、训练型干预成本，复现和效率评估受限。
- **干预实验覆盖有限**：主要剪枝/解耦/浅层跳过在 LLaVA-1.5 7B 上验证，跨模型干预结论仍需扩展。
- **诊断基准规模小**：patch-compression benchmark 仅 70 图，结论偏定性，统计稳健性有限。
- **阈值与聚类敏感性**：sink 判定、dead 簇识别、聚类超参依赖经验阈值，缺少充分敏感性分析。
- **因果与相关性边界**：部分机制结论基于表示相似度、范数和注意力统计，虽辅以干预，但深层因果链仍需更多验证。
- **架构落地未完整展示**：论文建议中层注入和最小化视觉计算，但未展示完整端到端训练的新架构及其大规模性能。
- **任务覆盖偏差**：评测以现有 VQA/OCR/幻觉/CV-centric 为主，对视频、多图、细粒度定位、复杂推理等场景覆盖不足。

（完）

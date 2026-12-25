---
title: What Do Visual Tokens Really Encode? Uncovering Sparsity and Redundancy in Multimodal Large Language Models
title_zh: 视觉 token 究竟编码了什么？揭示多模态大语言模型中的稀疏性与冗余性
authors: "Fan, Yingqi, Tong, Junlong, Zhao, Anhao, Shen, Xiaoyu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Fan_What_Do_Visual_Tokens_Really_Encode_Uncovering_Sparsity_and_Redundancy_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 细粒度探查多模态大模型视觉 token 的 sink/dead/alive 稀疏与冗余结构，为视觉 token 压缩提供依据
tldr: "现有多模态大模型将视觉 token 投影到语言模型嵌入空间，但其内部语义组织仍不清晰。本文提出 EmbedLens 探针工具与两阶段分析框架，对视觉 token 进行细粒度探查，发现输入层存在显著语义稀疏性：token 稳定划分为 sink、dead 与 alive 三类，仅约 60% 的 alive token 携带图像特有语义。进一步的 patch 压缩实验表明这些 alive token 已编码丰富细粒度线索，为视觉 token 压缩与剪枝提供了机制性依据。"
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型将视觉 token 投影进语言模型嵌入空间，但其内部语义结构与处理方式仍缺乏细粒度理解。
method: 提出 EmbedLens 探针工具与两阶段分析框架，对视觉 token 进行细粒度探查并结合 patch 压缩基准测试。
result: 发现视觉 token 稳定分为 sink、dead、alive 三类，仅约六成 alive token 携带图像特有语义与细粒度线索。
conclusion: 揭示了视觉 token 的语义稀疏与冗余特性，为视觉 token 压缩与剪枝提供机制性依据。
---

## Abstract
Multimodal large language models (MLLMs) project visual tokens into the embedding space of language models, yet the internal structuring and processing of visual semantics remain poorly understood. In this work, we introduce a two-fold analytical framework featuring a novel probing tool, EmbedLens, to conduct a fine-grained analysis. We uncover a pronounced semantic sparsity at the input level: visual tokens consistently partition into sink, dead, and alive categories. Remarkably, only the alive tokens, comprising ~60% of the total input, carry image-specific meaning. Furthermore, using a targeted patch-compression benchmark, we demonstrate that these alive tokens already encode rich, fine-grained cues (e.g., objects, colors, and OCR) prior to entering the LLM. Internal visual computations (such as visual attention and feed-forward networks) are redundant for most standard tasks. For the small subset of highly vision-centric tasks that actually benefit from internal processing, we reveal that alive tokens naturally align with intermediate LLM layers rather than the initial embedding space, indicating that shallow-layer processing is unnecessary and that direct mid-layer injection is both sufficient. Ultimately, our findings provide a unified mechanistic view of visual token processing, paving the way for more efficient and interpretable MLLM architectures through selective token pruning, minimized visual computation, and mid-layer injection.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：多模态大语言模型（MLLM）通常由视觉编码器（如 CLIP ViT）提取 patch 级视觉 token，再经投影器映射到 LLM 的词嵌入空间。但视觉编码器的对比学习偏向**全局图像—文本对齐**，而 LLM 以**局部 token 序列**方式接收信息，二者存在结构性张力。
- **核心问题**：进入 LLM 的视觉 token 到底编码了什么？它们是否都携带语义？语义在 token 间如何分布？LLM 内部的视觉自注意力/FFN 是否必要？浅层处理是否必要？
- **整体含义**：论文提出一个以语义为中心的分析框架，揭示输入层视觉 token 存在显著**语义稀疏性与冗余性**，并据此给出面向高效、可解释 MLLM 的架构启示：选择性 token 剪枝、最小化视觉内部计算、中层注入。

## 2. 方法论

- **总体思路**：两阶段分析框架：
  1. 用相似性聚类/t-SNE 分析投影后视觉 token 的宏观结构；
  2. 提出 **EmbedLens** 探针，对单个 token 和聚类进行细粒度语义探查。
- **EmbedLens 核心思想**：直接在 LLM 的**输入嵌入空间**中探测视觉 token 的语义，而不是依赖输出层 unembedding/logit lens。给定目标表示 \(h\)，计算其与词表所有输入 token 嵌入 \(e_i\) 的余弦相似度，取 top-k：
  - 文字说明：`EmbedLens(h) = TopK_i cos(h, e_i)`。
  - 作用：判断投影后视觉 token 在进入 LLM 前是否已与某些文本概念对齐。
- **语义识别评估**：在 MS COCO 2017 上，对标注物体标签 \(t^*\)，检查其是否出现在某个视觉 token 的 top-5 检索结果中，并按层计算匹配准确率；与 LogitLens 对比。
- **聚类跟踪**：对每个视觉聚类的质心应用 EmbedLens，赋予可解释文本锚点，从而跨图像、跨层追踪 sink/dead/alive 簇。
- **三类 token 的划分**：
  - **Sink tokens**：跨图像高度同质、输入无关；包括 ViT sink（CLIP 最后一层 L2 范数超过阈值 75）和 LLM sink（用 sink-channel 比值阈值 20 识别）。
  - **Dead tokens**：跨图像重复、语义空洞、注意力低，主要对应无语义子词或标点片段。
  - **Alive tokens**：靠近文本语义中心、参与多模态推理的剩余 token，约占输入 60%。
- **干预实验**：对 sink/dead 簇进行输入层剪枝；对 LLM 子层进行跳过；对视觉-only 子层（vMHA/vFFN）做层解耦，将其视觉输出置零；进行浅层跳过（仅从第 \(L_{in}\) 层输入视觉 token）。
- **多语义 patch 压缩诊断基准**：构造单物体/单字符恰好落入一个 patch 的图像，询问物体识别、颜色、计数等不同语义轴，测试单个 alive token 是否已捆绑多语义属性。

## 3. 实验设计

- **数据集/场景**：
  - 统计与结构分析：COCO 数据集 10K 样本；1,000 张图像用于 ViT sink 跨图像相似度分析。
  - 语义识别：MS COCO 2017 标注物体标签—token 匹配。
  - 下游评测：
    - General VQA：GQA、MME、MMBench en dev、MMStar；
    - OCR：TextVQA val、OCRBench、DocVQA；
    - CV-centric：RefCOCO+ REC val、RefCOCO REC testA/B；
    - Hallucination：POPE、HallusionBench。
  - 自建多轨迹诊断基准：70 张图像，分 object（30）、OCR（20）、OCR 且背景色与 padding 色不同三组。
- **模型**：LLaVA-1.5-7B/13B、InternVL-3-8B、Qwen2.5-VL-8B；主下游表主要使用 LLaVA-v1.5 7B。
- **对比方法/基线**：
  - EmbedLens vs LogitLens；
  - sink 剪枝（\(-I_S^{LLM}\)、\(-I_S^{ViT}\)、\(-I_S\)）与子层跳过；
  - dead 簇剪枝 vs 随机剪除等量剩余 token；
  - 层解耦：\(-vMHA\)、\(-vFFN\)；
  - 浅层跳过：\(L_{in}=4,5,6,8,10\)；
  - 视觉嵌入范数缩放（0.01 倍）对照。
- **评价指标**：各任务原始指标的平均分；语义匹配准确率；跨图像余弦相似度、注意力占比、层间余弦相似度、聚类熵等分析指标。

## 4. 资源与算力

- 论文正文**未明确说明**使用的 GPU 型号、数量、训练时长或总计算量。
- 文中部分实验标注为“†训练-based 方法”，但未给出训练细节与算力预算。
- 因此无法从论文文本评估其训练/推理成本与可复现算力需求；这是信息上的不足。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 跨 4 个 MLLM 家族的 EmbedLens 语义识别对比；
  - COCO 10K 样本聚类统计与 1K 图像 sink 稳定性分析；
  - sink 剪枝与子层跳过约 8 组设置；
  - dead 剪枝及随机对照 3 组；
  - 层解耦 2 组、浅层跳过 5 组；
  - 70 图多轨迹诊断基准；
  - 多层级的注意力、熵、范数、层间相似度等机制分析。
- **充分性评价**：
  - **较充分之处**：覆盖多模型探针验证、多任务下游评测、多种干预（剪枝/跳过/解耦/范数缩放）和随机剪枝对照，机制分析较系统。
  - **局限**：主要下游消融集中在 LLaVA-v1.5 7B，其他模型主要用于语义识别验证；自建诊断基准仅 70 图；部分训练-based 方法细节未在正文展开；未与主流 token 压缩/剪枝 SOTA 做系统横向比较。
- **公平性**：随机剪除等量 token 的对照设计较好，能区分“数量减少”与“特定冗余簇移除”；但阈值选择、簇识别和部分训练式干预可能引入实现差异，跨模型公平性仍需更多验证。

## 6. 主要结论与发现

- 输入层视觉 token 稳定分为 **sink、dead、alive** 三类；约 40% 为 sink/dead，可安全移除甚至有时提升性能。
- 仅约 60% 的 alive token 携带图像特有语义；但这些 token 已编码丰富、细粒度、偏“前语言”的多语义线索（物体、颜色、OCR 等）。
- 语义 grounding 高度稀疏：所有视觉 token 中携带可 grounding 语义的比例峰值低于约 7%；物体 token 中正确检索标注标签的比例从输入约 2% 升至第 7 层后约 10%。
- LLM 内部视觉计算对多数标准任务冗余：绕过视觉-only FFN/自注意力影响很小，某些幻觉任务甚至改善；视觉中心任务更依赖 vMHA，OCR 同时依赖 vMHA 与 vFFN。
- 浅层视觉处理不必要甚至有害：跳过前 5–7 层可保持或提升 CV-centric 性能；投影器通过放大视觉 token 范数使其对齐 LLM 中层表示，直接中层注入在机制上足够。
- LLM sink 在 MLP-2 后与 BOS 表示高度对齐，MLP-2 可视为 sink aligner；dead token 在 CLIP 后段形成，跨层表示稳定、注意力低于 8%、熵高，属于惰性残留。
- 多语义诊断显示模型可从单 patch 解码多个语义轨迹，但 OCR 受子词切分限制，颜色预测存在背景上下文偏差。

## 7. 优点

- **探针设计简洁且模型无关**：EmbedLens 直接作用于输入嵌入空间，避免 LogitLens 难以区分“视觉编码/投影贡献”与“语言主干注入”的问题。
- **结构发现清晰**：sink/dead/alive 三分法具有跨图像稳定性，并给出可操作的剪枝与追踪方式。
- **机制与架构启示结合**：不仅描述现象，还通过剪枝、子层跳过、浅层跳过和范数缩放给出因果性干预证据。
- **多模型验证**：在 LLaVA、Qwen-VL、InternVL 等家族上验证语义识别，增强泛化说服力。
- **对照较严谨**：随机剪枝等量 token、范数缩放、子层解耦等控制实验有助于排除简单解释。

## 8. 不足与局限

- **算力信息缺失**：未报告 GPU 型号、数量、训练时长，影响复现与成本评估。
- **主下游实验模型覆盖有限**：主要消融基于 LLaVA-v1.5 7B，跨模型下游验证不足；不同架构/规模下三类 token 比例与冗余程度可能变化。
- **诊断基准规模较小**：70 图多轨迹基准适合机制说明，但统计效力和任务多样性有限。
- **阈值与聚类依赖**：ViT sink 的范数阈值、LLM sink 的通道比值阈值、簇划分方式可能影响结论；跨模型需重新校准。
- **未系统对比 SOTA 压缩方法**：论文提出剪枝/跳过启示，但未与主流视觉 token 压缩方法做全面端到端比较。
- **应用限制**：视觉中心任务和 OCR 对内部视觉计算仍敏感，不能简单全局剪枝或跳过；中层注入若需训练，其工程成本与通用性需进一步验证。
- **因果解释边界**：干预实验支持冗余性判断，但“直接中层注入足够”更多是机制性结论，仍需在更多模型和任务上验证。

（

## 9. 论文定位与证据链评价

- **论文类型**：这是一篇以**机制诊断与表征分析**为主的论文，而非提出新模型或刷新 SOTA 的方法型论文；其贡献重心在于提出 EmbedLens 探针、sink/dead/alive 三分框架，以及由此导出的架构级启示。
- **证据链结构**：整体呈现“现象观察（聚类与跨图像稳定性）→ 探针验证（EmbedLens 语义检索）→ 因果干预（剪枝/跳过/解耦/范数缩放）→ 架构启示（选择性剪枝、最小化视觉内部计算、中层注入）”的闭环，逻辑链条较为完整。
- **与既有分析工具的关系**：LogitLens 作用于输出侧 unembedding，容易把“视觉编码器贡献”与“语言主干后处理”混在一起；EmbedLens 把探测点前移到输入嵌入空间，因而更适合回答“进入 LLM 之前视觉 token 已携带什么”这一问题，这是本文方法上的关键区分点。
- **结论强度**：描述性结论（三类 token 的存在与比例、语义稀疏性）证据较扎实；规范性结论（如“中层注入足够”“浅层可跳过”）主要基于 LLaVA-v1.5 7B 的干预实验，属于**有条件的机制性主张**，外推时需谨慎。

## 10. 面向后续研究与工程实践的可操作建议

- **部署侧（token 压缩）**：可优先识别并移除 sink/dead 类 token，理论上可削减约 40% 的视觉 token 输入；但 ViT sink 范数阈值与 LLM sink 通道比值阈值需按具体模型重新校准，不能直接照搬。
- **架构侧（计算裁剪）**：在通用 VQA/幻觉类任务上，可尝试跳过部分视觉-only 子层（vMHA/vFFN）或前若干浅层视觉注入；但 **OCR 与视觉中心（CV-centric）任务对 vMHA/vFFN 仍敏感**，不宜做全局统一裁剪。
- **注入层选择**：投影器放大视觉 token 范数以对齐 LLM 中层表示的发现，提示“视觉信息在语义上更适合注入中层”；若采用中层注入，需评估是否引入额外训练成本及其跨任务通用性。
- **研究侧（补足空白）**：建议在更多模型家族与规模上复现三类 token 比例与冗余程度；扩展多轨迹诊断基准的规模与任务多样性；与主流视觉 token 压缩/剪枝方法做端到端横向对比，以明确本文启示相对现有方法的增益边界。

## 11. 一句话总结

论文通过输入嵌入空间的 EmbedLens 探针与系统的因果干预，揭示 MLLM 输入层视觉 token 存在稳定的 **sink/dead/alive 三分结构与显著语义稀疏性**，并据此论证了选择性 token 剪枝、最小化视觉内部计算与中层注入的可行性，为高效、可解释的多模态大模型设计提供了实证依据，但其规范性结论目前仍主要建立在 LLaVA-v1.5 7B 这一单一主实验模型之上。

（完）

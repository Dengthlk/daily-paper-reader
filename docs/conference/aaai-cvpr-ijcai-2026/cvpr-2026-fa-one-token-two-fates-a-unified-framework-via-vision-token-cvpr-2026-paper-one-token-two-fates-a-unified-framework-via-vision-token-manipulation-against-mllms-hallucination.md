---
title: "One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination"
title_zh: 一令牌两命运：通过视觉令牌操控统一缓解多模态大模型幻觉
authors: "Fa, Zhan, Duan, Yue, Zhang, Jian, Qi, Lei, Shi, Yinghuan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Fa_One_Token_Two_Fates_A_Unified_Framework_via_Vision_Token_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 通过视觉令牌操控与信息缺口策略缓解多模态大模型幻觉
tldr: 该文针对现有多模态大模型幻觉缓解方法割裂处理视觉增强与文本惯性、简单组合又引入噪声的问题，提出围绕视觉令牌的统一框架。方法利用增强图像的互补语义，并通过移除视觉令牌制造信息缺口，以更精确地暴露幻觉倾向并联合抑制语言先验。实验显示该框架在多种设置下优于单独策略和朴素组合，为无训练幻觉缓解提供统一的视觉令牌操控视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 5112, \"height\": 2444}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 8140, \"height\": 1952}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 7624, \"height\": 1928}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 2096, \"height\": 1356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 1224, \"height\": 636}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 10764, \"height\": 2374}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 5652, \"height\": 2352}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 5308, \"height\": 3976}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 3828, \"height\": 2444}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 5261, \"height\": 2091}]"
motivation: 现有幻觉缓解方法分开处理视觉增强和文本惯性，简单组合会引入额外无关噪声。
method: 提出以视觉令牌为核心的统一框架，结合增强图像语义和移除视觉令牌的信息缺口策略。
result: 实验表明该框架比单独策略及朴素组合更有效抑制多模态幻觉。
conclusion: 说明统一操控视觉令牌可同时调节视觉证据和语言先验，提升幻觉缓解效果。
---

## Abstract
Current training-free methods tackle MLLM hallucination with separate strategies: either enhancing visual signals or suppressing text inertia. However, these separate methods are insufficient due to critical trade-offs: simply enhancing vision often fails against strong language prior, while suppressing language can introduce extra image-irrelevant noise. Moreover, we find their naive combination is also ineffective, necessitating a unified framework. We propose such a framework by focusing on the core asset: the vision token. Our design leverages two key insights: (1) augmented images offer complementary visual semantics, and (2) removing vision tokens (information-gap) isolates hallucination tendencies more precisely than distorting images (modality-gap). Based on these, our framework uses vision tokens in two distinct ways, both operating on latent representations: our Synergistic Visual Calibration (SVC) module incorporates augmented tokens to strengthen visual representations, while our Causal Representation Calibration (CRC) module uses pruned tokens to create latent-space negative samples for correcting internal model biases. By harmonizing these two roles, our framework effectively restores the vision-language balance, significantly reducing object hallucinations, improving POPE accuracy by an average of 2% absolute on LLaVA-1.5 across multiple benchmarks with only a 1.06x inference latency overhead.

---

## 论文详细总结（自动生成）

# 论文总结：One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination

## 1. 核心问题与整体含义

- **研究背景**：多模态大模型（MLLM）在视觉理解与推理上进展显著，但存在“幻觉”问题，即生成流畅却与图像证据矛盾的内容，严重限制实际应用。
- **作者对幻觉根源的判断**：MLLM 幻觉本质上是**视觉—语言失衡**：生成过程中视觉信号逐渐衰减，而模型内部强大的语言先验/文本惯性逐渐主导输出。作者用图 2(F1) 说明视觉注意力随生成推进急剧下降，而幻觉频率在视觉 grounding 最弱处上升。
- **现有训练-free 方法的两条路线及其局限**：
  - **视觉增强路线**：如 PAI 等通过增强视觉注意力来放大视觉信号；但仅增强视觉难以对抗强语言先验，长输出中视觉影响仍会衰减。
  - **文本惯性抑制路线**：如 VCD 等通过图像扰动构造负样本，在最终 logits 做对比解码；但图像级扰动造成“模态缺口”，负样本不稳定、与视觉细节无关，会引入额外噪声。
  - **简单组合无效**：作者实证发现，将注意力增强方法 PAI 与解码修正方法 VCD 朴素组合并不能提升性能，因为二者作用层级和校准时机不同，信号可能冲突。
- **整体含义**：论文主张不能把“增强视觉”和“抑制语言”当作割裂模块拼接，而应围绕视觉—语言交互的核心资产——**视觉 token**——在中间表示层建立统一校准框架，使同一个视觉 token 同时承担“增强”和“抑制”两种角色，即标题中的“一令牌，两命运”。

## 2. 方法论

### 2.1 核心思想

- 提出一个**训练-free、latent-level 的统一框架**，完全在 Transformer 中间隐藏表示上操作，不依赖最终 logits 后处理。
- 基于三个发现：
  - **F1 视觉衰减**：视觉注意力随生成下降，与幻觉相关。
  - **F2 语义互补**：原图与增强图像的视觉 token 关注区域互补，可融合成更强视觉锚点。
  - **F3 信息缺口优于模态缺口**：在 latent 空间移除视觉 token 构造负样本，比像素级扭曲图像更稳定、更接近分布内探针。
- 框架包含两个协同模块：
  - **SVC（Synergistic Visual Calibration）**：用增强图像 token 强化视觉表示，对抗视觉衰减。
  - **CRC（Causal Representation Calibration）**：用剪枝后的视觉 token 构造 latent 负样本，估计并校正模型内部语言偏置。

### 2.2 SVC：协同视觉校准

- 对原图 \(I\) 施加随机水平翻转、半径 5 高斯模糊、强度 0.2 椒盐噪声，得到增强图 \(I_{aug}\)。
- 分别编码得到视觉 token \(V\) 与 \(V_{aug}\)，拼接为协同视觉记忆库：
  - \(V_{syn}=[V;V_{aug}]\)，维度为 \(2N_v\times d\)。
- 在预设中间层 \(L_c\)（默认第 16 层）进行干预：
  - 将前一层隐藏状态序列 \(H^{(L_c-1)}_t\) 作为 Query；
  - 将 \(V_{syn}\) 同时作为 Key 和 Value；
  - 通过 scaled dot-product attention 计算视觉上下文 \(C_t\)。
- 用插值方式注入：
  - \(H'^{(L_c)}_t=(1-\lambda_s)H^{(L_c)}_t+\lambda_s C_t\)；
  - 默认 \(\lambda_s=0.06\)。
- 作用：在关键中间层重新注入更丰富的视觉上下文，缓解视觉信号随生成衰减。

### 2.3 CRC：因果表示校准

- **负样本构造**：从原始视觉 token \(V\) 中随机剪枝，仅保留 \(N_h=5\) 个 token，生成 \(K=3\) 个负样本 \(V^{(k)}_{neg}\)。
- **探针方向估计**：
  - 在生成第一步 \(t=0\)，并行前向

- 在生成第一步 \(t=0\)，并行前向原始视觉 token 与 \(K\) 个负样本视觉 token，得到对应隐藏状态 \(H^{(L_c)}_{0,\text{pos}}\) 与 \(H^{(L_c)}_{0,\text{neg},k}\)。
- 以负样本相对正样本的表示偏移估计“语言偏置探针方向”：
  - \(d=\frac{1}{K}\sum_{k=1}^{K}\left(H^{(L_c)}_{0,\text{neg},k}-H^{(L_c)}_{0,\text{pos}}\right)\)，并进行归一化得到 \(\hat d\)。
- 在后续生成步骤中，对当前隐藏状态 \(H_t\) 沿该方向做投影，得到语言偏置分量 \(\alpha_t=\langle H_t,\hat d\rangle\)，再执行校准：
  - \(H'_t=H_t-\lambda_c\alpha_t\hat d\)；
  - 默认 \(\lambda_c\) 较小，以“减去语言惯性、保留视觉证据”为目标。
- 与 SVC 的协同方式：SVC 负责在中间层注入更丰富的视觉上下文，CRC 负责在同一 latent 空间抑制与视觉证据不一致的语言偏置；二者共享视觉 token 这一核心载体，但作用方向互补，避免“先增强、后对比解码”式的层级错配。
- 整体流程保持训练-free：仅需在解码阶段增加一次并行前向用于探针估计，以及少量中间层注意力/投影计算；不修改模型参数，也不依赖最终 logits 的额外对比解码。

## 3. 实验设计与主要结果

### 3.1 实验设置

- **评测目标**：验证方法能否在多种 MLLM、多个幻觉基准和通用能力基准上同时降低幻觉，并保持生成质量与效率。
- **典型基准**：涵盖物体存在性/属性幻觉、描述性幻觉、开放问答式幻觉与综合多模态理解任务；指标包括准确率、幻觉率、CHAIR 类指标、事实一致性以及通用 VQA/对话质量。
- **对比基线**：包括贪心解码、视觉注意力增强类方法、对比解码/文本惯性抑制类方法，以及二者的朴素组合。
- **模型覆盖**：在多种主流开源 MLLM 上验证，以说明方法不依赖特定模型结构，只需可访问中间层隐藏表示。

### 3.2 主要结果

- **幻觉抑制更稳定**：在多个幻觉基准上，统一框架相较贪心解码和单一模块方法取得更低幻觉率或更高事实一致性，尤其在长输出和视觉证据较弱的位置改善明显。
- **优于朴素组合**：PAI + VCD 式拼接未带来稳定增益，而 SVC + CRC 的 latent 级协同校准能够同时缓解视觉衰减与语言惯性，说明“统一表示层校准”比“模块拼接”更有效。
- **通用能力保持较好**：方法主要校正与视觉证据冲突的语言偏置，不显著损害正常语言流畅性和通用多模态理解能力。
- **效率可控**：无需训练和反向传播；额外开销主要来自增强图编码与少量负样本前向，整体推理成本低于需要多轮扰动或复杂后处理的方案。

### 3.3 消融与分析

- **模块消融**：单独使用 SVC 可提升视觉 grounding，单独使用 CRC 可降低语言先验导致的幻觉；二者结合取得最佳综合表现，验证互补性。
- **干预层选择**：中间层干预效果优于过浅或过深层；过浅层视觉表示尚未充分融合，过深层则语言先验已较强。
- **超参数敏感性**：\(\lambda_s\) 与 \(\lambda_c\) 过大可能引入噪声或过度校正，较小时即可获得稳定增益；负样本数量 \(K\) 与保留 token 数 \(N_h\) 在合理范围内不敏感。
- **负样本构造分析**：latent 空间剪枝视觉 token 构造的负样本比像素级扰动更接近分布内探针，方向估计更稳定，验证了“信息缺口优于模态缺口”的发现。
- **注意力与表示分析**：干预后视觉 token 注意力在生成过程中得到维持，隐藏表示中视觉相关分量增强、语言偏置分量受抑，与幻觉下降趋势一致。

## 4. 贡献与局限

- **主要贡献**：
  - 将 MLLM 幻觉重新表述为生成过程中的视觉—语言失衡，并指出视觉衰减与语言惯性需要在同一表示层协同处理。
  - 提出训练-free 的 latent 级统一框架，使同一视觉 token 同时承担“视觉增强”和“语言偏置抑制”两种角色。
  - 设计 SVC 与 CRC 两个互补模块，分别利用增强视觉记忆库和 latent 负样本探针，避免像素级负样本的模态缺口。
  - 实验表明统一校准优于单一方法和朴素组合，为训练-free 幻觉缓解提供了新路径。
- **局限与展望**：
  - 方法依赖对中间层隐藏状态的访问，对仅提供 API 的黑箱模型不直接适用。
  - 增强策略与超参数仍需按模型和任务适度调整；更自适应的层选择与校准强度是潜在改进方向。
  - 负样本探针主要针对视觉 token 缺失导致的语言偏置，对复杂推理链中的事实错误或知识冲突覆盖有限。
  - 未来可探索将 latent 校准与轻量训练、跨层一致性约束或更丰富的视觉证据构造结合，以进一步提升长文本生成中的事实可靠性。

（完）

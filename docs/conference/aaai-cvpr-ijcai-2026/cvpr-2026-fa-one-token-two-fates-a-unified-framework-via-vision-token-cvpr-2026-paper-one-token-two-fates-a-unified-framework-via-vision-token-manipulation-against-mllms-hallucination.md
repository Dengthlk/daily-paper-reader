---
title: "One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination"
title_zh: 一个Token，两种命运：通过视觉Token操纵统一应对MLLM幻觉的框架
authors: "Fa, Zhan, Duan, Yue, Zhang, Jian, Qi, Lei, Shi, Yinghuan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Fa_One_Token_Two_Fates_A_Unified_Framework_via_Vision_Token_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 通过视觉词元增强与移除的统一操纵来探测并抑制MLLM幻觉
tldr: 现有免训练幻觉缓解方法分为增强视觉信号与抑制文本惯性两类，但二者各自存在权衡，简单组合也无效。论文聚焦视觉词元这一核心载体提出统一框架：利用增强图像提供互补视觉语义，并通过移除视觉词元制造信息缺口以更精确地暴露幻觉倾向。基于这两点洞见，方法在多个幻觉基准上同时抑制了语言先验与视觉无关噪声。该工作为视觉词元层面的跨模态信息路由与幻觉机制分析提供了统一视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 5112, \"height\": 2444}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 8140, \"height\": 1952}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 7624, \"height\": 1928}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 2096, \"height\": 1356}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 1224, \"height\": 636}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 10764, \"height\": 2374}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 5652, \"height\": 2352}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 5308, \"height\": 3976}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 3828, \"height\": 2444}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-fa-one-token-two-fates-a-unified-framework-via-vision-token-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 5261, \"height\": 2091}]"
motivation: 增强视觉与抑制文本惯性的两类免训练幻觉缓解方法各有取舍，简单叠加仍无效，需要统一的处理框架。
method: 论文以视觉词元为核心，结合增强图像提供互补语义与移除视觉词元制造信息缺口，统一操纵视觉词元以定位并抑制幻觉。
result: 实验表明该统一框架在多个幻觉评测中优于单一策略，能同时对抗强语言先验与图像无关噪声。
conclusion: 工作说明视觉词元的增删双向操纵是理解并缓解MLLM幻觉的有效统一途径。
---

## Abstract
Current training-free methods tackle MLLM hallucination with separate strategies: either enhancing visual signals or suppressing text inertia. However, these separate methods are insufficient due to critical trade-offs: simply enhancing vision often fails against strong language prior, while suppressing language can introduce extra image-irrelevant noise. Moreover, we find their naive combination is also ineffective, necessitating a unified framework. We propose such a framework by focusing on the core asset: the vision token. Our design leverages two key insights: (1) augmented images offer complementary visual semantics, and (2) removing vision tokens (information-gap) isolates hallucination tendencies more precisely than distorting images (modality-gap). Based on these, our framework uses vision tokens in two distinct ways, both operating on latent representations: our Synergistic Visual Calibration (SVC) module incorporates augmented tokens to strengthen visual representations, while our Causal Representation Calibration (CRC) module uses pruned tokens to create latent-space negative samples for correcting internal model biases. By harmonizing these two roles, our framework effectively restores the vision-language balance, significantly reducing object hallucinations, improving POPE accuracy by an average of 2% absolute on LLaVA-1.5 across multiple benchmarks with only a 1.06x inference latency overhead.

---

## 论文详细总结（自动生成）

## 论文总结：One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination

### 1. 核心问题与整体含义
- **研究动机**：MLLM 幻觉指模型生成流畅但与视觉证据矛盾的文本。作者认为其根源是**视觉-语言失衡**：生成过程中视觉信号逐渐衰减，而强语言先验/文本惯性逐渐主导输出；论文用视觉注意力随生成下降、幻觉频率上升的相关性分析支持这一点（F1）。
- **现有方法不足**：免训练方法主要分两类：
  - **视觉增强**：提升视觉注意力或视觉信号，但难以对抗强语言先验；
  - **文本惯性抑制**：用负样本对比解码，但常通过扭曲图像制造“模态缺口”，引入图像无关噪声。
- **关键观察**：简单组合两类方法也无效，例如 PAI + VCD 未带来提升；二者干预层级和时机不同，缺乏协同。因此需要**在统一表示层上、以视觉 token 为核心**的统一框架。
- **整体含义**：论文将幻觉缓解重构为“恢复视觉-语言平衡”问题，并利用视觉 token 的“双命运”——增强视觉语义与移除 token 以探测幻觉倾向——实现统一潜空间校准。

### 2. 方法论
- **核心思想**：所有校准信号都来自视觉 token，并在 Transformer 中间隐表示层操作，而非最终 logits。框架包含两个模块：
  - **SVC（Synergistic Visual Calibration，协同视觉校准）**：利用增强图像提供互补视觉语义，强化视觉表征，对抗视觉衰减。
  - **CRC（Causal Representation Calibration，因果表示校准）**：通过移除视觉 token 构造潜空间负样本，估计“幻觉方向/视觉差分向量”，校准内部偏差。
- **SVC 技术细节**：
  - 对原图施加随机水平翻转、半径 5 高斯模糊、强度 0.2 椒盐噪声，得到增强图；编码为视觉 token \(V\) 与 \(V_{aug}\)，拼接为 \(V_{syn}=[V;V_{aug}]\)。
  - 在预设中间层 \(L_c=16\)，以当前隐藏状态 \(H^{(L_c-1)}_t\) 为 Query，以 \(V_{syn}\) 为 Key/Value 做缩放点积注意力，得到视觉上下文 \(C_t\)。
  - 通过插值融合：\(H'^{(L_c)}_t=(1-\lambda_s)H^{(L_c)}_t+\lambda_s C_t\)，默认 \(\lambda_s=0.06\)。
- **CRC 技术细节**：
  - 对原始视觉 token 随机剪枝，仅保留 \(N_h=5\) 个 token，生成 \(K=3\) 个负样本。
  - 在生成首步 \(t=0\)，并行前向原始流与负样本流，计算差分 \(\Delta H^{(l,k)}=H^{(l)}_{0,org}-H^{(l,k)}_{0,neg}\)，平均得到校准向量 \(v^{(l)}_{crc}\)，并缓存复用。
  - 对后续生成步及层 \(l=1,\dots,L_c\)，将当前隐藏状态与校准向量归一化，按 \(h_{crc}=h_{norm}+\lambda_c v_{norm}\) 线性组合，再归一化并缩放回原幅值；默认 \(\lambda_c=0.1\)。论文将其解释为反事实调整，使表示朝向视觉真值、远离幻觉方向。
- **理论解释**：用结构因果模型（SCM）将幻觉建模为内在偏差 \(B\) 对视觉路径 \(V\to H^{(l)}_t\) 的混杂。差分向量可抵消共享的查询与偏差效应，近似捕获纯视觉差异 \(E(V-V_{neg})\)，因此适合作为分布内因果探针。
- **默认超参**：所有模型 \(L_c=16\)、\(\lambda_s=0.06\)、\(N_h=5\)、\(K=3\)、\(\lambda_c=0.1\)。

### 3. 实验设计
- **模型架构**：LLaVA-1.5、Shikra（线性投影对齐）；MiniGPT-4、InstructBLIP（Q-Former 跨模态交互）。
- **数据集/基准**：
  - **POPE**：对象幻觉 yes/no 评测，含 COCO、AOKVQA、GQA 三个数据分割及 random/popular/adversarial 设置，报告 Accuracy/F1。
  - **CHAIR**：开放 caption 对象幻觉，报告 CHAIR_S/CHAIR_I，最大新 token 数 64 与 128。
  - **MMHal-Bench**：96 个图像-问题对、8 类复杂视觉推理，GPT-4 评分。
  - **MME**：14 项感知与认知能力，报告 Perception/Cognition 分数。
- **对比方法**：Vanilla、VCD、PAI、VISTA、ONLY 等免训练强基线。
- **消融与可视化**：SVC 变体（仅原图 token vs. 增强拼接 token）、CRC 变体（掩码图像负样本 vs. 剪枝 token 负样本）、K/λ/Nh 超参分析、TAM 注意力可视化、t-SNE 隐状态分布。

### 4. 资源与算力
- 论文为**免训练**方法，未报告训练阶段 GPU 型号、数量或训练时长。
- 仅报告推理开销：在约 14.9GB 峰值显存下，延迟约 32.1 ms/token，为 Greedy 的 1.06×；吞吐 0.031 token/ms（Greedy 的 0.94×）；峰值显存 14,924 MB，略高于 Greedy 的 14,257 MB，低于 VCD 与 VISTA。
- 未明确说明超参网格搜索或可视化实验的算力消耗。

### 5. 实验数量与充分性
- 实验规模较大：POPE 覆盖 4 个模型 × 3 个数据集 × 6 种方法；CHAIR 覆盖

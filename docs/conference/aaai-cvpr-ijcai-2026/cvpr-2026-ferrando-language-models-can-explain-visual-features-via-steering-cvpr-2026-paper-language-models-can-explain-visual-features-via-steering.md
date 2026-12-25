---
title: Language Models Can Explain Visual Features via Steering
title_zh: 语言模型可通过定向干预解释视觉特征
authors: "Ferrando, Javier, Lopez-Cuena, Enrique, Martin-Torres, Pablo Agustin, Hinjos, Daniel, Arias-Duart, Anna, Garcia-Gasulla, Dario"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ferrando_Language_Models_Can_Explain_Visual_Features_via_Steering_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 通过视觉编码器特征定向干预的因果方法解释多模态模型内部特征
tldr: 稀疏自编码器能从视觉模型中挖掘成千上万个特征，但如何无需人工介入地解释这些特征仍是难题，现有方法多依赖最高激活样本的相关性说明。本文转向因果干预：利用视觉-语言模型的结构，在输入空图像后定向操纵视觉编码器中的单个SAE特征，再让语言模型描述它看到了什么。结果显示该方式可扩展地引出每个特征对应的视觉概念，为视觉特征解释开辟了与样本相关性互补的新维度。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 4500, \"height\": 4500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 834, \"height\": 468}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 2548, \"height\": 1404}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 1120, \"height\": 516}]"
motivation: 视觉模型中大量SAE特征缺乏自动化解释手段，现有方法仅基于相关性的激活样本。
method: 在VLM视觉编码器中对单个SAE特征施加定向干预，再提示语言模型描述其看到的视觉概念。
result: 能够规模化地引出各特征对应的视觉概念，与基于输入样本的解释方法形成互补。
conclusion: 基于因果干预的特征定向解释为可解释视觉表征研究提供了新轴线。
---

## Abstract
Sparse Autoencoders uncover thousands of features in vision models, yet explaining these features without requiring human intervention remains an open challenge. While previous work has proposed generating correlation-based explanations based on top activating input examples, we present a fundamentally different alternative based on causal interventions. We leverage the structure of Vision-Language Models and steer individual SAE features in the vision encoder after providing an empty image. Then, we prompt the language model to explain what it "sees", effectively eliciting the visual concept represented by each feature. Results show that Steering offers an scalable alternative that complements traditional approaches based on input examples, serving as a new axis for automated interpretability in vision models. Moreover, the quality of explanations improves consistently with the scale of the language model, highlighting our method as a promising direction for future research. Finally, we propose Steering-informed Top-k, a hybrid approach that combines the strengths of causal interventions and input-based approaches to achieve state-of-the-art explanation quality without additional computational cost.

---

## 论文详细总结（自动生成）

# 论文总结：Language Models Can Explain Visual Features via Steering

## 1. 核心问题与整体含义

- **研究动机**：稀疏自编码器（SAE）能够从视觉模型中挖掘成千上万个潜在特征，但这些特征仍需要自动化解释。现有主流方法属于“输入中心/相关性”范式：先找对某特征激活最强的 top-k 图像，再让多模态大模型总结这些图像中的共同模式。
- **现有方法的问题**：依赖预定义评测图像集；本质上是相关性解释而非因果解释；计算成本较高；容易产生**上下文偏差**——例如将背景特征误归因于图像中反复出现的前景动物。
- **论文主张**：利用视觉-语言模型（VLM）的结构，对视觉编码器中的单个 SAE 特征进行**因果干预/定向操纵（Steering）**，再让语言模型描述它“看到”的视觉概念，从而提供一种可扩展、输出中心、与输入样本方法互补的自动可解释性新范式。
- **整体含义**：论文不是要完全取代 Top-k 解释，而是提出一条新的因果解释轴，并进一步提出混合方法 **Steering-informed Top-k**，结合因果干预与输入样本证据，提升解释质量。

## 2. 方法论

### 2.1 SAE 特征提取

- 使用 **TopK SAE** 对视觉编码器残差流表示进行稀疏分解。
- 编码器计算稀疏码：  
  \(f(z)=\mathrm{TopK}(zW_{\text{enc}}+b_{\text{enc}})\)
- 解码器重构：  
  \(\mathrm{SAE}(z)=f(z)W_{\text{dec}}+b_{\text{dec}}\)
- 每个 SAE 特征对应解码字典 \(W_{\text{dec}}\) 的一行向量；论文在 ImageNet 上训练 \(d_{\text{SAE}}=8192\) 的 TopK SAE。

### 2.2 基线：Top-k 解释

- 将评测图像输入 subject 视觉模型，提取某层残差流激活，并计算每个 SAE 特征在图像上的激活分数。
- 对每个特征选取激活最高的 top-k 图像，条件于提示词和这些图像，让解释器模型生成自然语言解释。
- 变体包括：
  - **Masks**：遮挡非激活 patch；
  - **Heatmaps**：叠加激活热力图。

### 2.3 核心方法：Steering 解释

- 核心思想：不给模型真实图像，而是输入一张**空白/白色图像**，使视觉编码器没有有意义的视觉信号；随后在指定层、所有位置注入某个 SAE 特征的解码方向。
- 形式化地，对第 \(i\) 个特征施加干预：  
  \(m_{\text{sub}}(\tilde I)\leftarrow m_{\text{sub}}(\tilde I)+\alpha W_{\text{dec}}[i,:]\)
- 然后提示语言模型解释它“看到”的概念，生成该特征的解释 \(e_i\)。
- 特点：无需评测图像集；单次前向即可生成解释；\(\alpha\) 在 500 个特征的验证集上选择。

### 2.4 混合方法：Steering-informed Top-k

- 不只用空白图像，而是在 top-k 激活图像条件下，同时施加相同的 SAE 特征因果干预。
- 直观上：top-k 图像提供相关视觉证据，因果干预把解释器聚焦到目标特征所代表的概念。
- 流程：选 top-k 图像 → 输入 VLM → 在视觉编码器层注入 \( \alpha W_{\text{dec}}[i,:] \) → 提示语言模型生成解释。
- 作者称其结合了因果干预与输入样本方法的优势，且不增加额外训练成本。

### 2.5 解释质量评估

- **Simulation-based / IoU**：用 SAM 2 根据解释生成分割 mask，与真实特征激活 mask 比较 IoU。
- **CLIP-based**：计算解释文本与 top-k 激活图像 masked 区域的 CLIP 余弦相似度。
- **Synthetic-image-based**：用 Stable Diffusion 3.5 Medium 根据解释生成正样本图像，随机采样负样本图像，比较特征激活分数并计算 AUROC 和平均合成激活分数。
- 评估使用 ImageNet 50k 测试集，避免与解释提取图像重合；top-k 中 \(k=5\)。

## 3. 实验设计

- **模型与 SAE**：
  - Gemma 3 的 SigLIP 视觉编码器（约 400M 参数，896×896，4096 tokens），训练中层 SAE，并额外训练 3/4 深度层 SAE。
  - InternVL3-14B 的 InternViT-300M-448px-V2 编码器（448×448，256 tokens），训练中层 SAE。
- **解释器模型**：默认使用与 subject 对应的 VLM，即 Gemma 3 27B 和 InternVL3-14B。
- **数据集**：ImageNet 用于训练 SAE；ImageNet 50k 测试集用于评估。合成评估使用 Stable Diffusion 3.5 Medium。
- **对比方法**：
  - Top-k；
  - Steering；
  - Steering-informed Top-k；
  - Top-k 的 Masks / Heatmaps 变体；
  - 随机 norm-matched 向量与置换方向控制；
  - 不同语言模型规模：4B、12B、27B；
  - 不同评测集规模：1k、5k、15k、35k、50k。
- **额外分析**：
  - 计算 Top-k 与 Steering 解释的语义相似度，并按相似度阈值筛选 Top-k 解释；
  - 分析 300 个 IoU 差异最大的特征，统计“背景→动物”误归因比例；
  - 对约 5,000 个过滤后的特征解释做 UMAP/k-means 语义空间可视化；
  - 通过语义检索寻找类似 DinoV2 的 depth、perspective 特征案例。

## 4. 资源与算力

- 给定论文正文与提取文本**未明确报告 GPU 型号、数量、训练时长或能耗**。
- 文中仅说明：在 ImageNet 上训练 \(d_{\text{SAE}}=8192\) 的 TopK SAE；附录 A 有训练细节，但所给提取文本未包含，因此无法量化算力。
- 推理侧使用 Gemma 3 27B、InternVL3-14B 等较大模型；不过作者强调 Steering 只需单次前向且无需评测图像集，具有较低的数据依赖和可扩展性。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 3 个 SAE 设置：Gemma 3 中层、Gemma 3 后层、InternVL3 中层；
  - 3 种主要解释方法 × Masks/Heatmaps × 4 类指标；
  - 语言模型规模 3 档；
  - 评测集规模 5 档；
  - 随机/置换方向控制；
  - 语义相似度过滤分析、300 特征偏差分析、约 5,000 特征空间分析、DinoV2 特征检索案例。
- **充分性评价**：整体较充分，覆盖多模型、多层、多指标、规模趋势和消融/控制实验，且使用独立测试集与合成图像评估，结论有多角度支撑。
- **公平性**：方法间使用相同提示词、相同 \(k=5\) 和相同评估流程；表 1 报告了 pairwise 显著性检验。但仍有局限：主要基于 ImageNet 和两个 VLM 族，层覆盖有限；合成指标依赖扩散模型质量；人工检查规模有限；未报告多次运行方差与详细置信区间；算力成本未量化。

## 6. 主要结论与发现

- **Steering 单独使用有竞争力但不全面**：在 IoU 上表现较好，尤其后层 SAE；但在 AUROC、合成激活分数和 CL

IP-based 相似度等指标上整体不及 Top-k，说明仅依赖“空白图像 + 方向注入”的单次因果解释虽能捕捉特征的核心语义，但在缺少真实图像证据时，解释可能偏泛化或不够精确；Top-k 则在输入相关性证据充分时更稳健。  
- **混合方法整体最优**：Steering-informed Top-k 在多数指标上优于或匹配单独使用 Top-k 与 Steering，尤其在同时考察解释与真实激活区域一致性、以及解释生成图像的合成激活判别力时表现更好。这表明“因果干预 + 输入样本证据”具有互补性：Top-k 提供具体视觉语境，Steering 将解释器聚焦到目标特征对应的概念，从而缓解纯相关性解释的偏差。  
- **上下文偏差得到缓解**：对 IoU 差异最大的约 300 个特征分析显示，Top-k 更容易把反复出现的背景元素误归因于前景主体（如“背景→动物”），而 Steering 及混合方法在该类误归因上更少；这说明因果干预有助于区分“共现相关”与“特征真正编码的概念”。  
- **方向特异性得到控制实验支持**：随机 norm-matched 向量与置换方向注入均导致解释质量下降，说明性能提升并非来自任意扰动或提示词效应，而是来自特定 SAE 解码方向所携带的语义信息。  
- **模型规模与评测集规模趋势**：解释质量随解释器语言模型规模增大而提升；Top-k 的解释可能随评测图像集规模扩大而受益，但计算与数据依赖也增加；Steering 不依赖评测图像集，单次前向即可生成解释，扩展性更好。  
- **语义空间与案例发现**：对约 5,000 个过滤后解释的 UMAP/k-means 分析显示，解释在语义空间中形成可辨识簇；语义检索还能找到类似 DinoV2 的 depth、perspective 等几何/空间特征案例，表明该方法不仅能解释物体类别特征，也能发现较抽象视觉概念。  
- **总体结论**：论文提出的 Steering 不是对 Top-k 的简单替代，而是提供了一条输出中心、因果干预式的自动可解释性新轴；单独使用时具有竞争力且在部分区域一致性指标上较强，但综合表现不如混合方法。最稳妥的实践是采用 Steering-informed Top-k，在需要低成本、无评测集场景时则可使用纯 Steering。

## 7. 局限与启示

- **模型与数据覆盖有限**：主要基于 ImageNet 和 Gemma 3 / InternVL3 两个 VLM 族，SAE 层覆盖仍有限，结论向其他视觉编码器、其他数据集和其他模态的泛化仍需验证。  
- **评估依赖代理指标**：IoU 依赖 SAM 2 分割质量，CLIP 指标受文本-图像对齐偏差影响，合成图像指标受 Stable Diffusion 生成质量影响；这些指标与“人类可理解性”之间并非完全等价。  
- **人工评估规模有限**：论文包含案例与语义空间分析，但缺少大规模人类评分或专家标注，解释的忠实性、可读性和实际可用性仍需更系统的人工评估。  
- **统计与算力报告不足**：表 1 提供 pairwise 显著性检验，但未充分报告多次运行方差、详细置信区间和完整算力成本；SAE 训练与大规模 VLM 推理的资源开销难以量化复现。  
- **方法启示**：自动可解释性不应只停留在“找激活图像并总结”的相关性范式，因果干预可作为补充证据；未来可将 Steering 与多模态检索、分层 SAE、更多干预位置和更强的人工评估结合，以提升解释的因果忠实性与可扩展性。

（完）

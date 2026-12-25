---
title: Language Models Can Explain Visual Features via Steering
title_zh: 语言模型可通过引导解释视觉特征
authors: "Ferrando, Javier, Lopez-Cuena, Enrique, Martin-Torres, Pablo Agustin, Hinjos, Daniel, Arias-Duart, Anna, Garcia-Gasulla, Dario"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ferrando_Language_Models_Can_Explain_Visual_Features_via_Steering_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 在视觉语言模型中对视觉编码器 SAE 特征做因果干预以解释模型行为
tldr: 针对稀疏自编码器在视觉模型中发现的数千个特征难以在无人干预下解释的问题，本文提出与基于激活样本的相关性解释截然不同的思路，利用视觉语言模型结构，在输入空图像后对视觉编码器中的单个 SAE 特征进行因果引导，再让语言模型描述其看到的视觉概念。结果显示该引导方法可扩展且能给出忠实的特征解释，为多模态模型的机制可解释性提供了新的因果干预工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 4500, \"height\": 4500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 834, \"height\": 468}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 2548, \"height\": 1404}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ferrando-language-models-can-explain-visual-features-via-steering-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 1120, \"height\": 516}]"
motivation: 视觉模型中由稀疏自编码器发现的大量特征缺乏无需人工干预的可扩展解释方法。
method: 在视觉语言模型中先输入空图像，再对视觉编码器的 SAE 特征进行因果引导，让语言模型描述所感知的视觉概念。
result: 引导式解释具有良好的可扩展性，并与基于激活样本的相关性解释形成互补。
conclusion: 表明因果干预式特征引导为视觉特征解释开辟了新的可扩展方向。
---

## Abstract
Sparse Autoencoders uncover thousands of features in vision models, yet explaining these features without requiring human intervention remains an open challenge. While previous work has proposed generating correlation-based explanations based on top activating input examples, we present a fundamentally different alternative based on causal interventions. We leverage the structure of Vision-Language Models and steer individual SAE features in the vision encoder after providing an empty image. Then, we prompt the language model to explain what it "sees", effectively eliciting the visual concept represented by each feature. Results show that Steering offers an scalable alternative that complements traditional approaches based on input examples, serving as a new axis for automated interpretability in vision models. Moreover, the quality of explanations improves consistently with the scale of the language model, highlighting our method as a promising direction for future research. Finally, we propose Steering-informed Top-k, a hybrid approach that combines the strengths of causal interventions and input-based approaches to achieve state-of-the-art explanation quality without additional computational cost.

---

## 论文详细总结（自动生成）

# 论文总结：Language Models Can Explain Visual Features via Steering

## 1. 核心问题与整体含义（研究动机与背景）

- **背景**：稀疏自编码器（SAE）已被成功用于从语言模型以及视觉模型中拆解出可解释的稀疏特征；在视觉侧，这些特征涵盖物体类别、纹理、图案等概念。然而当 SAE 扩展到成千上万个特征时，**如何在不依赖人工干预的情况下自动解释这些特征**仍是瓶颈。
- **现有做法的局限**：主流"自动化可解释性"路线是**输入中心（input-centric）/相关性**的——先在评估图像集中找出最能激活某特征 top-k 图像（可加掩码或热力图），再让解释器模型寻找图像间的共同模式生成描述。其问题在于：
  - 强依赖预定义评估图像集，难以扩展到新数据域；
  - 本质上是**相关性**而非因果性；
  - 计算成本高（需大规模图像检索与多次前向）；
  - 易引入**上下文偏差（contextual bias）**：当某特征实际对应背景时，Top-k 图像中反复出现的动物等前景元素会误导解释器，产生错误归因。
- **论文的整体含义**：作者提出一条**因果干预（causal intervention）**的新轴线——利用视觉-语言模型（VLM）的结构，在给入一张空图像后，直接对视觉编码器残差流中的单个 SAE 特征方向进行"引导（Steering）"，再让语言模型描述它"看到"的视觉概念。这一范式被视为与 Top-k 方法互补的新可解释性维度，并进一步催生了混合方法。

## 2. 方法论

### 2.1 特征提取（TopK SAE）
- 采用 **TopK SAE**，在视觉编码器残差流（中层；Gemma 3 另加一个 3/4 深度层）上训练，潜空间维度 $d_{SAE}=8192$，在 ImageNet 上训练。
- 编码器：$f(z)=\mathrm{TopK}(zW_{enc}+b_{enc})$；解码器：$\mathrm{SAE}(z)=f(z)W_{dec}+b_{dec}$。SAE 的一个"特征"即解码器字典 $W_{dec}$ 的一行（表示空间中的一个方向）。
- 图像级激活分数：$S_{i,I}=g(f_i(m_{sub}(I)))$，$g(\cdot)$ 通常取跨位置均值。

### 2.2 三种解释方法
1. **Top-k（基线，输入中心）**：按激活分数选出 top-k 图像（实验中 $k=5$），条件于提示 $P$ 与这些图像生成解释 $e_i \sim m_{exp}(e\mid P, T_i^k)$；变体包括 **Masks**（遮挡非激活 patch）与 **Heatmaps**（叠加激活强度）。
2. **Steering（本文主方法，因果/输出中心）**：
   - 输入一张**空白图像** $\tilde I$（全白图，不携带视觉信息；也测试过黑图与随机噪声，结果相近）。
   - 在视觉编码器的第 $l$ 层、**所有位置**上以 do-算子形式注入该 SAE 特征方向：$m_{sub}(\tilde I)\leftarrow m_{sub}(\tilde I)+\alpha W_{dec}[i,:]$。
   - 然后让语言模型基于提示解释它"看到"的概念：$e_i\sim m_{exp}\big(e\mid P,\tilde I,\mathrm{do}(\cdot)\big)$。
   - **优势**：仅需**单次前向**，不需要任何评估图像集，因而可扩展；$\alpha$ 系数在一个 500 特征的验证集上选定。
3. **Steering-informed Top-k（混合方法）**：在条件于 top-k 图像 $T_i^k$ 的同时施加同样的因果干预，即 $e_i \sim m_{exp}\big(e\mid P, T_i^k, \mathrm{do}(m_{sub}(T_i^k)+\alpha W_{dec}[i,:])\big)$。用提示词保持与 Steering 一致，**不增加额外计算成本**。

## 3. 实验设计

### 3.1 数据与模型
- **数据集**：SAE 在 **ImageNet** 上训练；评估使用 **ImageNet 50k 测试集**（与提取 top-k 用的图像分离，避免"用同一批图评估"的泄漏）。
- **被测编码器**：
  - **Gemma 3** 的 SigLIP 编码器（400M 参数，896×896，每图 4096 tokens；编码器在 LM 训练中冻结，属"纯"编码器）；中层与 3/4 深度层各训一个 SAE。
  - **InternVL3-14B** 的 InternViT-300M-448px-V2.5（300M，448×448，256 tokens；经联合训练适配）。
- **解释器模型**：默认用同一 VLM（Gemma 3 27B / InternVL3-14B）；并额外扫描 4B / 12B / 27B 三个规模。

### 3.2 评估指标（Benchmark）
- **Simulation-based（IoU）**：用 SAM 2 依据解释生成分割掩码，与特征真实激活掩码 $1[f_i(m_{sub}(I))>0]$ 计算 IoU，在 top-k 图像上平均。
- **CLIP-based**：解释文本嵌入与按激活掩码裁剪后的图像 CLIP 嵌入的余弦相似度。
- **Synthetic-image-based（本文补充）**：用 **Stable Diffusion 3.5 Medium** 依解释生成 N 张"正"图，与测试集随机"负"图比较，计算 **Mean Synthetic Activation Score** 与 **AUROC**。

### 3.3 对比方法与控制实验
- 对比：**Steering** vs **Top-k** vs **Steering-informed Top-k**，各含 Masks / Heatmaps 两种输入形式，共 4 个指标 × 2 个（或 3 个）SAE 层 × 2 个模型。
- **控制实验**（附录 J）：随机 norm-matched 向量、方向置换（permuted-direction）作为伪干预基线。
- **上下文偏差量化**（表 2）：取 Steering 与 Top-k 的 IoU 差值最大的 300 个特征，用 Gemma 3 27B 将解释自动分为 background / animal / other。
- **可扩展性分析**：LM 规模 4B→12B→27B；评估集规模 1k→5k→15k→35k→50k。
- **特征空间分析**：rank-based voting 择优、UMAP + k-means（k=30）聚类、语义检索寻找 DinoV2 的 depth / perspective 特征。

## 4. 资源与算力

- 正文**未明确报告** GPU 型号、数量或训练时长；仅说明 SAE 在 ImageNet 上训练、$d_{SAE}=8192$，训练细节指向附录 A（摘要文本中未提供）。
- 评估侧依赖若干额外模型：SAM 2（分割）、CLIP（相似度）、Stable Diffusion 3.5 Medium（合成图像）、all-mpnet-base-v2（句嵌入），但同样未报告其推理开销。
- 论文声称 Steering 只需单次前向、无需评估图像集，因此**相对 Top-k 更省算力**，但未给出量化的 GPU 小时数。

## 5. 实验数量与充分性

- **规模概览**：
  - 3 个 SAE（Gemma 3 中层、Gemma 3 后层、InternVL3 中层）× 3 种解释方法 × 2 种掩码形式 × 4 个指标，并有显著性检验（$p<0.05$，成对比较）。
  - LM 规模扫描 3 个点（4B/12B/27B）；评估集规模扫描 5 个点（1k–50k）。
  - 另有控制实验（随机向量/置换方向）、上下文偏差统计（300 特征，表 2）、Top-k 与 Steering 相似度–质量关系分析（图 2）、特征空间 UMAP 可视化与聚类、跨模型概念检索案例。
- **充分性评价**：整体实验设计较系统，覆盖多模型、多层、多指标、多规模，且做了**负对照**和显著性检验，评估客观性较好（评估集与解释提取集分离）。
- **仍可改进之处**：自动指标本身（SAM 2 / CLIP / SD）自带偏差，缺乏**人工评估**；仅 2 个 VLM 家族、单一 ImageNet 域；"background/animal/other"分类由单个模型自动完成，存在循环论证风险；$\alpha$ 在验证集上调参但未做敏感性曲线。

## 6. 主要结论与发现

- **Steering 单独使用**：在 **IoU** 上表现有竞争力（尤其在较深层 SAE），但在 AUROC、Mean Synthetic Activation、CLIP 上明显落后于 Top-k 与混合方法——即能对齐分割掩码，但难以诱发强激活或高语义对齐。控制实验显示其效果源自特征方向本身，而非提示或随机性。
- **Steering 可作为 Top-k 的质量过滤器**：Top-k 与 Steering 解释的语义相似度越高，Top-k 解释在合成激活与 AUROC 上的质量越好（Gemma 3 与 InternVL3 一致，仅 Gemma 的 CLIP 例外）。
- **质量随 LM 规模单调提升**：4B→12B→27B，Steering 的合成激活与 AUROC 持续上升，指向"模型越大、因果解释越好"的乐观趋势。
- **Steering 抑制上下文偏差**：在 IoU 差异最大的 300 个特征中，Top-k 有 **47.7%（热力图）** 被误判为"动物"，而 Steering 给出背景解释；混合方法将该比例降至 **38.6%**，说明其继承了 Steering 的稳健性。
- **Steering-informed Top-k 全面最佳**：在所有模型、层、掩码形式与 4 个指标上均取得最好成绩（如 Gemma 3 中层 AUROC 0.838 vs Top-k 0.791、Steering 0.675；Synth Act 0.505 vs 0.364）。
- **克服边际递减**：Top-k 随评估集从 1k 增至 50k 提升但收益递减（15k 之后趋缓）；混合方法**一次前向即达到相当或更优水平**，无需大规模数据。
- **特征空间结构**：过滤（IoU<0.2 或合成激活<0.3）后约 5,000/7,690 特征保留；聚类显示人类姿态、动物、树木植被、车辆、衣物等高层概念，也包含重复图案、表面纹理等**低层特征**；混合方法在 rank-voting 中被选中频率最高，Steering 与 Top-k 选择率相近，但 **Steering 更擅长呈现低层特征**。
- **跨模型概念对齐的案例证据**：在 SigLIP SAE 中检索到此前被认为 DinoV2 独有的**深度（depth）**与**透视（perspective）**特征，表明结合引导解释与语义检索可发现跨模型概念重叠。

## 7. 优点

- **范式创新**：把视觉特征解释从"相关性/输入中心"推进到"因果干预/输出中心"，且**无需评估图像集、单次前向**即可完成，天然可扩展到海量特征。
- **混合设计实用**：Steering-informed Top-k 以**零额外计算成本**取得 SOTA，具备直接可用的工程价值。
- **评估体系较完整**：在既有 IoU、CLIP 指标之外，引入基于扩散模型合成图像的**激活分数与 AUROC**，从"解释是否能因果性地诱发特征激活"角度补足评估。
- **有对照与显著性**：随机 norm-matched 向量与方向置换控制实验排除了"随机性解释"的可能；指标比较做了成对显著性检验。
- **揭示并量化了一个具体偏差现象**（contextual bias），并给出缓解手段。
- **可扩展性论证有力**：LM 规模与数据规模的扫描提供了清晰的趋势证据，指出随 LM 能力增长该方向会持续受益。
- **附带的分析价值**：UMAP 聚类 + 语义检索可做定向概念查找，并给出 DinoV2 独有特征的跨模型对齐案例。
- 代码开源。

## 8. 不足与

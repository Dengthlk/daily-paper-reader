---
title: "Tell Model Where to Look: Mitigating Hallucinations in MLLMs by Vision-Guided Attention"
title_zh: 告诉模型看哪里：以视觉引导注意力缓解多模态大模型幻觉
authors: "Zhao, Jianfei, Zhang, Feng, Sun, Xin, Feng, Chong, Tan, Zhixing"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Zhao_Tell_Model_Where_to_Look_Mitigating_Hallucinations_in_MLLMs_by_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 从视觉注意力定位缺陷解释并缓解MLLM幻觉
tldr: 多模态大模型的视觉注意力定位能力有限，导致生成内容与图像不符的幻觉。本文提出免训练的视觉引导注意力方法VGA，先利用视觉token的语义构建精确的视觉定位，再以此引导模型聚焦相关图像区域，并在图像描述生成中动态抑制已描述区域。实验表明该方法能显著减少幻觉、提升描述与视觉证据的一致性，为无需微调的注意力层面幻觉治理提供了通用方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-tell-model-where-to-look-mitigating-hallucinations-in-mllms-by-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-tell-model-where-to-look-mitigating-hallucinations-in-mllms-by-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 2176, \"height\": 1620}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-tell-model-where-to-look-mitigating-hallucinations-in-mllms-by-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1496, \"height\": 1299}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-tell-model-where-to-look-mitigating-hallucinations-in-mllms-by-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 406, \"height\": 406}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-tell-model-where-to-look-mitigating-hallucinations-in-mllms-by-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 347, \"height\": 682}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-tell-model-where-to-look-mitigating-hallucinations-in-mllms-by-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 965, \"height\": 763}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-zhao-tell-model-where-to-look-mitigating-hallucinations-in-mllms-by-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 1509, \"height\": 1056}]"
motivation: MLLM的视觉注意力定位能力不足，虽能提取视觉语义却未在推理中充分利用，从而产生幻觉。
method: 提出免训练的视觉引导注意力VGA，利用视觉token语义构建视觉定位并引导模型关注相关区域，生成时动态抑制已描述区域。
result: 在图像描述等任务中显著降低幻觉，使模型注意力更集中于与文本相关的视觉区域。
conclusion: 无需训练即可通过注意力引导改善视觉定位，为幻觉缓解提供轻量且可推广的方案。
---

## Abstract
Visual attention serves as the primary mechanism through which MLLMs interpret visual information; however, its limited localization capability often leads to hallucinations. We observe that although MLLMs can accurately extract visual semantics from visual tokens, they fail to fully leverage this advantage during subsequent inference. To address this limitation, we propose Vision-Guided Attention (VGA), a training-free method that first constructs precise visual grounding by exploiting the semantic content of visual tokens, and then uses this grounding to guide the model's focus toward relevant visual regions. In image captioning, VGA further refines this guidance dynamically during generation by suppressing regions that have already been described. In VGA, each token undergoes only a single forward pass, introducing a negligible latency overhead. In addition, VGA is fully compatible with efficient attention implementations such as FlashAttention. Extensive experiments across diverse MLLMs and multiple hallucination benchmarks demonstrate that VGA achieves state-of-the-art dehallucination performance. Further analysis confirms that explicit visual guidance plays a crucial role in enhancing the visual understanding capabilities of MLLMs.

---

## 论文详细总结（自动生成）

# 论文总结：Tell Model Where to Look: Mitigating Hallucinations in MLLMs by Vision-Guided Attention

## 1. 核心问题与研究背景

- **核心问题**：多模态大模型（MLLM）的视觉注意力是其理解视觉信息的主要通道，但视觉注意力的**定位能力有限**，常导致模型生成与图像内容不符的幻觉（hallucination），严重影响 MLLM 的可用性与可靠性。
- **关键观察**：作者发现 MLLM 能够从视觉 token 中**准确提取视觉语义**（表现为视觉 logits 中的条件概率分布），但在后续推理过程中**未能充分利用**这一优势。
- **现有方法的不足**：
  - 基于训练的方法（构建数据集、设计专用损失）因模型架构快速迭代而收益递减；
  - 基于视觉注意力优化的免训练方法依赖注意力本身的固有质量，而视觉注意力定位能力有限（存在“sink”现象，尤其在大对象上只能聚焦局部区域）；
  - 使用外部工具或额外前向传播会增加计算开销、降低实用性；
  - 依赖注意力分布优化的方法与 **FlashAttention 不兼容**（后者不暴露显式注意力权重）。
- **研究意义**：提出一种免训练、即插即用、兼容 FlashAttention 的视觉注意力引导方案，为幻觉治理提供轻量且通用的路径。

## 2. 方法论

### 2.1 核心思想

- 利用视觉 token 内嵌的语义特征（视觉 logits）构建**精确的视觉定位（visual grounding）**，再以此定位引导模型的视觉注意力聚焦于最相关的视觉 token。
- 关键概念 **Visual Semantic Confidence (VSC)**：视觉 logits 中某个词对视觉 token 的分数，量化该词与对应视觉上下文的语义相关性；对所有视觉 token 聚合后可得到词/对象相对于整张图像的语义置信度，实现 **token 级视觉定位**。

### 2.2 视觉定位构建

- **对象导向定位（Object-Directed Grounding，用于 VQA）**：
  - 视觉 token $v_i$ 对对象 $O$ 的置信度 $c_{v_i}(O) = \text{softmax}[\text{logit}_{v_i}(O)]$，因自回归特性用对象 tokenization 的首个 token $o_0$ 近似；
  - 整图置信度：$c(O) = \max_i c_{v_i}(o_0)$；
  - 对象接地：$G_O = \text{Norm}[\{c_{v_i}(o_0)\}_{i=1}^{m}] \in \mathbb{R}^m$（和归一化）；
  - 用 **Dice 系数**量化定位性能。
- **对象无关定位（Object-Agnostic Grounding，用于图像描述）**：
  - 引入 **Visual Semantic Salience (VSS)**，用输出不确定性衡量视觉 token 的语义显著性：$c_{v_i} = -\sum_k \log c_{v_i}(w_k)/\log K$（$w_k$ 为 logit 中的 Top-K token）；
  - 语义明确的对象区域 VSS 高，背景区域 VSS 低，据此构建整图所有对象的视觉接地。

### 2.3 Vision-Guided Attention (VGA)

- **预处理 + 缓存**：利用自回归特性先对视觉 token 预处理计算 VSC，再通过 KV 缓存继续生成，保证每个 token **仅需一次前向传播**。
- **对象提取与接地融合**：用 NLP 工具（Stanza）抽取问题中提及的对象；多对象时对各自接地做 max pooling：$G = \max_j G_{O_j} \in \mathbb{R}^m$。
- **注意力引导**：$\hat{\alpha}_{h,-1,s:e} = \alpha_{h,-1,s:e} + \beta \cdot G$，其中 $\beta$ 为超参数。
- **兼容 FlashAttention**：利用加法结合律，$\hat{z} = (\alpha + \beta \cdot G)V = z + \beta \cdot \Delta z$，无需显式计算注意力权重 $\alpha$。

### 2.4 注意力头平衡（Attention Heads Balancing）

- 目的：防止破坏模型固有的视觉功能——视觉专门化头给予较弱引导，非视觉头给予较强引导。
- 用 $z$ 与 $\Delta z$ 的余弦相似度近似各头视觉功能差异：$\gamma' = \text{Norm}(\text{sim}(z, \Delta z)) \in \mathbb{R}^H$；
- 最终平衡系数：$\gamma = \text{ReLU}(2 - H \cdot \gamma')$；
- 更新：$\hat{z} = z + \beta \cdot \gamma \cdot \Delta z$。

### 2.5 Programmed Vision-Guidance (PVG，用于图像描述)

- 图像描述中视觉需求随生成动态变化，静态接地不足，故引入动态调整：
  - 抑制已描述区域：$G_{t+1} = (1+\lambda)G_t - \lambda G_w$（$w$ 为当前步生成 token）；
  - 归一化：$G'_{t+1} = \text{Norm}(\text{ReLU}(G_{t+1}))$；
  - 随生成推进逐渐减弱引导强度：$\hat{z} = z + \|G\|_0 \cdot \gamma \cdot \beta \cdot \Delta z$。

### 2.6 实现细节

- 起始层由 BOS 注意力确定：LLaVA-1.5 为 layer 2，LLaVA-Next 为 layer 0，Qwen2.5-VL 为 layer 4；VGA 应用至中间层（LLaVA-1.5-13B 到 layer 24，其余到 layer 16）。
- 默认 $\beta=0.2$，$\lambda=0.02$；大模型（LLaVA-1.5-13B）和简单任务（POPE）将 $\gamma$ 增至 0.25。
- 贪心解码，最大生成长度 512；代码开源。

## 3. 实验设计

- **Benchmark**：
  - **POPE**（VQA 对象幻觉，含 Random / Popular / Adversarial 三个子集）；
  - **CHAIR**（图像描述幻觉，指标 $C_s$、$C_i$、F1）；
  - **AMBER**（混合型基准，含 CHAIR、Cover、Hal、Cog、Acc、Prec、Rec、F1、AMBER 指标）。
- **模型**：LLaVA-1.5-7B、LLaVA-1.5-13B、LLaVA-Next、Qwen2.5-VL，共 4 个 MLLM。
- **对比方法**：PAI、PAI CD（带对比解码的 PAI）、VAF、TARAC 等视觉注意力去幻觉方法。
- **分析性实验**：
  - VSC 与对象存在性的相关性（Figure 3）；
  - VSC 与模型回答的一致性对比（Figure 4）；
  - VSC vs 视觉注意力的定位性能（MSCOCO 随机 500 张图，Dice 系数，按对象大小分三档，Figure 5）；
  - VSS 与对象掩码的 point-biserial 相关性（Figure 6）；
  - PVG 消融（VGA / Reversed VSS / w/o PVG，Table 4）；
  - 正/负样本分析（均匀注意力 vs GT 接地 vs VSC，Figure 8）；
  - 负样本接地可视化与 Informative Coefficient (IC) 分析；
  - 虚假 VSC 接地（Dice < 0.01）与失败案例分析；
  - 延迟评估（TTFT / TPOT）。

## 4. 资源与算力

- **论文未明确说明**所使用的 GPU 型号、数量、训练时长等算力资源。
- 需要指出的是：本方法为**免训练（training-free）**方法，无需模型训练，因此算力需求主要来自推理与评测。
- 文中仅给出**推理开销**：在 LLaVA-1.5-7B 上，AMBER 的 TTFT 增加 **4.36%**，CHAIR 的 TPOT 增加 **6.01%**。

## 5. 实验数量与充分性

- **主要实验**：3 个 benchmark × 4 个模型，覆盖 VQA、图像描述、混合任务三类场景（Table 1–3）。
- **消融实验**：PVG vs Reversed VSS vs w/o PVG（Table 4），验证动态引导的必要性。
- **分析实验**：约 8 组分析（VSC 相关性、定位对比、正负样本、IC 分析、虚假接地、失败案例、延迟评估等）。
- **充分性评价**：整体较充分——多模型、多基准、多类型消融与分析相互印证；对“负样本为何受益”“虚假接地为何仍有效”“失败案例”等问题做了针对性讨论，论证链条较完整。
- **公平性**：使用公开标准 benchmark 与公开对比方法，遵循已有工作（PAI）的超参设定惯例（起始层由 BOS 注意力确定），未发现明显偏倚；但部分对比方法（如 PAI CD）在 LLaVA-Next / Qwen2.5-VL 上缺失结果（表中为“-”），对比不完全对称。

## 6. 主要结论与发现

- **VSC 定位精度优于视觉注意力**：VSC 在各类对象尺度上定位表现一致更强，而视觉注意力受“sink”现象影响，对大对象仅聚焦局部。
- **VGA 显著缓解幻觉**：在 POPE 上取得最高 Acc/F1（如 LLaVA-7B Random 89.28/89.41，较 Vanilla 87.12/87.94 提升明显）；在 CHAIR 上取得最低幻觉率；在 AMBER 上整体表现最优（LLaVA-7B 达 38.00）。
- **显式视觉引导对增强 MLLM 视觉理解至关重要**：正样本中接地越精确、感知越强；负样本中 VSC 将注意力导向低语义区域（平均 IC：正样本 0.64 vs 负样本 0.42），帮助模型正确拒绝不存在对象（FP 的 IC 均值 0.57 vs TN 0.41，Pearson $r=0.414$）。
- **虚假 VSC 接地仍有效**：低 Dice（<0.01）接地达 88.5% 准确率，优于均匀引导的 87.1%，作者归因于信息流导致定位与特征接地存在偏移，但位置偏好仍正确。
- **PVG 有效**：动态引导在抑制幻觉的同时保留细节，缓解了静态接地在“降低幻觉”与“遗漏细节”之间的权衡（w/o PVG 时 $C_s$ 更低但 Recall 明显下降）。
- **低延迟**：单次前向传播，TTFT/TPOT 开销极小。

## 7. 优点

- **免训练、即插即用**：无需数据构建或微调，泛化性强。
- **完全兼容 FlashAttention**：通过 $\hat{z} = z + \beta \cdot \Delta z$ 的加法结合律实现，不依赖显式注意力权重，突破以往注意力优化方法的兼容性限制。
- **单次前向传播**：利用缓存机制与预计算视觉 logits，延迟开销仅约 4–6%。
- **内部信号自给**：VSC 完全来自模型内部视觉 logits，无需外部工具，避免额外系统成本。
- **设计精巧的辅助机制**：注意力头平衡（$\gamma$）保护固有视觉能力；PVG 动态抑制已描述区域，适配图像描述的动态视觉需求。
- **分析深入**：对负样本机制、虚假接地、失败案例、IC 相关性等做了细致剖析，增强了方法可信度。

## 8. 不足与局限

- **依赖 NLP 工具**：需用 Stanza 抽取问题中的对象，抽取误差可能影响接地质量（尤其在复杂或隐含表述的问题上）。
- **超参依赖模型/任务**

- **超参依赖模型/任务**：起始层、引导层范围、$\beta$、$\lambda$ 及 $\gamma$ 均需按模型与任务调整（如 LLaVA-1.5-13B 与 POPE 需增大 $\gamma$），缺乏自适应设定，跨模型迁移时需额外调参。
- **对对象抽取的鲁棒性有限**：VQA 场景依赖 Stanza 识别问题中的对象；当问题涉及隐含指代、复杂关系、否定表述或多对象歧义时，接地可能偏离真实目标。
- **VSS 的适用边界**：对象无关定位依赖输出不确定性刻画显著性，在背景复杂、语义模糊或图像中对象密集的场景下，显著性分布可能不够稳定；PVG 的逐步抑制也可能在长描述中过早削弱对重复或相关区域的关注。
- **机制解释偏经验性**：对“虚假 VSC 接地仍有效”“负样本受益”等现象，作者主要给出信息流偏移与位置偏好等经验性解释，尚缺少更严格的理论刻画或因果验证。
- **评测覆盖有限**：实验集中于 POPE、CHAIR、AMBER 三类幻觉基准，主要评估对象存在性与描述幻觉；对更广泛的通用多模态能力（如推理、计数、OCR、细粒度属性识别）以及多图、视频等场景的影响尚未充分验证，存在“抑制幻觉但损伤其他能力”的潜在风险。
- **对比不完全对称**：部分基线（如 PAI CD）在 LLaVA-Next、Qwen2.5-VL 上缺少结果，削弱了跨模型比较的完整性。
- **算力与复现细节**：论文未报告 GPU 型号、数量等资源信息；虽为免训练方法，但完整复现仍需明确硬件环境与评测配置。
- **潜在安全与偏差问题**：视觉引导聚焦于模型自身语义置信度，若模型内部存在偏差或错误先验，引导可能放大特定区域的注意而忽略反例信息；论文未讨论该风险。

## 9. 总体评价与启示

- **总体评价**：本文针对 MLLM 视觉注意力定位不足这一幻觉根因，提出了一种轻量、免训练、兼容 FlashAttention 的视觉引导注意力方案。方法从模型内部视觉 logits 中提取语义置信度作为“定位信号”，并通过注意力头平衡与程序化视觉引导分别适配 VQA 与图像描述任务。实验覆盖 4 个主流 MLLM 与 3 个幻觉基准，辅以较丰富的机制分析，整体论证较完整，工程实用性强。
- **核心贡献**：一是揭示“模型能提取视觉语义但未充分利用”的关键现象；二是提出 VSC/VSS 两种内部定位信号；三是给出兼容 FlashAttention 的加法式注意力引导实现；四是设计头平衡与动态引导机制以保护固有视觉能力并适配生成过程。
- **启示**：幻觉治理不一定依赖外部工具或额外训练，模型内部表征本身即可作为定位监督信号；注意力优化方法的关键工程约束（如 FlashAttention 兼容性、单次前向传播）应被纳入方法设计；对负样本与失败案例的细致分析有助于理解“引导为何有效”及方法边界。
- **后续方向**：可探索对象抽取与接地的端到端联合优化、自适应超参策略、VSS 在复杂场景下的稳健性改进，以及将该思路扩展到视频、多图、细粒度感知与推理任务，并系统评估对通用能力的影响。

（完）

---
title: "Mostly Text, Smart Visuals: Asymmetric Text-Visual Pruning for Large Vision-Language Models"
title_zh: 以文本为主、智能处理视觉：面向大视觉语言模型的非对称文本-视觉剪枝
authors: "Li, Sijie, Qian, Biao, Han, Jungong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Mostly_Text_Smart_Visuals_Asymmetric_Text-Visual_Pruning_for_Large_Vision-Language_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 5.0
evidence: LVLM中模态特定的视觉token剪枝
tldr: 现有大视觉语言模型剪枝方法将不同模态的校准数据统一处理，忽视了文本与视觉token在剪枝敏感性上的差异。论文通过解耦两类通路的权重，系统分析了视觉与文本token对剪枝的不同敏感度，并据此提出非对称文本-视觉剪枝策略，分别用对应模态的token校准各自通路。实验显示该策略在压缩模型的同时更好保留了视觉与语言能力，说明模态感知的重要性度量对轻量化LVLM设计至关重要。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有LVLM剪枝统一处理多模态校准数据，忽视文本与视觉token的敏感性差异。
method: 解耦文本与视觉通路权重并分析其剪枝敏感性，提出非对称文本-视觉剪枝校准策略。
result: 分别用对应模态token校准后，模型在压缩条件下更好保持视觉与语言性能。
conclusion: 模态特定校准能提升LVLM剪枝的准确性与压缩效率。
---

## Abstract
Network pruning is an effective technique for enabling lightweight Large Vision-Language Models (LVLMs), which primarily incorporates both weights and activations into the importance metric. However, existing efforts typically process calibration data from different modalities in a unified manner, overlooking modality-specific behaviors. This raises a critical challenge: how to address the divergent behaviors of textual and visual tokens for accurate pruning of LVLMs. To this end, we systematically investigate the sensitivity of visual and textual tokens to the pruning operation by decoupling their corresponding weights, revealing that: (i) the textual pathway should be calibrated via text tokens, since it exhibits higher sensitivity than the visual pathway; (ii) the visual pathway exhibits high redundancy, permitting even 50% sparsity. Motivated by these insights, we propose a simple yet effective Asymmetric Text-Visual Weight Pruning method for LVLMs, dubbed ATV-Pruning, which establishes the importance metric for accurate weight pruning by selecting the informative tokens from both textual and visual pathways. Specifically, ATV-Pruning integrates two primary innovations: first, a calibration pool is adaptively constructed by drawing on all textual tokens and a subset of visual tokens; second, we devise a layer-adaptive selection strategy to yield important visual tokens. Finally, extensive experiments across standard multimodal benchmarks verify the superiority of our ATV-Pruning over state-of-the-art methods.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大视觉语言模型（LVLM）参数规模大、推理成本高，难以部署在资源受限设备上；权重剪枝是实现轻量化的有效手段。
- **核心问题**：现有 LVLM 剪枝方法通常将文本与视觉模态的校准数据**统一处理**，忽略了两种模态在激活分布、剪枝敏感性和参数冗余度上的差异。论文要回答：在激活感知剪枝中，应如何为文本与视觉通路选择校准 token，才能准确评估权重重要性并保持多模态能力？
- **整体含义**：论文通过解耦文本与视觉通路，发现文本通路对校准来源高度敏感、必须由文本 token 校准；视觉通路冗余度高、对校准池不敏感，可用少量显著视觉 token 补充。基于此提出**非对称文本-视觉剪枝方法 ATV-Pruning**，强调“以文本为主、智能选择视觉”的模态感知剪枝范式。

## 2. 方法论

### 2.1 核心思想

- 基于 Wanda 式激活感知剪枝：权重重要性由权重幅值与输入激活范数共同决定。
- 对每个线性层权重 \(W_{ij}\)，重要性分数为  
  \[
  I_{ij}=|W_{ij}|\cdot \|X_j\|_2
  \]
  其中 \(\|X_j\|_2\) 由校准池中 token 的输入激活估计；剪除最低分的 \(\rho\%\) 权重。
- 关键创新不是改变重要性公式本身，而是**非对称地构造校准池**：保留全部文本 token，仅加入少量、按 Transformer block 自适应选择的显著视觉 token。

### 2.2 动机实验：模态解耦分析

- 设计 **MoT 分析探针**：将每个 Transformer block 的 QKV 与 FFN 权重复制为文本通路和视觉通路，分别处理对应 token，并独立剪枝。
- 分别使用三种校准池：
  - **Text-only**：仅文本 token；
  - **Image-only**：仅视觉 token；
  - **Mixed**：全部多模态 token。
- 主要发现：
  - 文本通路剪枝对校准池高度敏感，文本校准最佳；视觉校准或混合校准会显著损害语言/推理能力。
  - 视觉通路对校准池不敏感，即使 50%–60% 稀疏也几乎不退化，说明视觉处理参数存在显著冗余。
  - 因此校准应“文本锚定”，视觉 token 只需少量显著样本补充。

### 2.3 ATV-Pruning 流程

1. **计算视觉 token 显著性**：对 block \(b\) 中视觉 token \(v\)，用其输入/输出表示的余弦距离衡量“视觉漂移”：
   \[
   s_v=1-\cos(X_{\text{in},v},X_{\text{out},v})
   \]
   漂移越大，表示该 token 在该 block 中参与计算越活跃、越重要。
2. **估计 block 平均视觉显著性**：
   \[
   \bar{s}=\frac{1}{|V_{\text{all}}|}\sum_{v\in V_{\text{all}}}s_v
   \]
3. **分配视觉 token 预算**：对当前校准样本，设文本 token 数为 \(n_{\text{text}}\)，则
   \[
   K=\lfloor \alpha\cdot \bar{s}\cdot n_{\text{text}}\rfloor
   \]
   其中 \(\alpha>0\) 为全局缩放因子。视觉显著性越高的 block 保留越多视觉 token。
4. **选择视觉子集**：在每个样本内按 \(s_v\) 取 top-\(K\) 视觉 token，得到 \(V_{\text{sub}}\)。
5. **构造模态感知校准池**：
   \[
   S_{\text{cal}}=T\cup V_{\text{sub}}
   \]
   其中 \(T\) 为该样本全部文本 token 位置。
6. **剪枝**：仅用 \(S_{\text{cal}}\) 中的 token 估计 \(\|X_j\|_2\)，计算重要性分数并剪除最低 \(\rho\%\) 权重；逐 block 执行。
7. **实现细节**：LLaVA-NeXT 默认 \(\alpha=1.0\)，平均每样本每 block 约选 15 个视觉 token；Qwen2-VL 使用 \(\alpha=1.5\)。

## 3. 实验设计

- **模型**：
  - 主实验：LLaVA-NeXT 8B，50% 与 60% 非结构化均匀稀疏；
  - 泛化实验：Qwen2-VL 7B，60% 稀疏。
- **基准数据集**：共 9 个多模态基准：
  - GQA、MMBench-EN（MMB）、MME、MMMU、OK-VQA、POPE、ScienceQA-IMG（SQA\(_{\text{img}}\)）、TextVQA、VizWiz-VQA。
- **评价指标**：各 benchmark 官方指标，以及相对稠密模型的平均性能保留率。
- **校准数据**：128 个从 ShareGPT4V 随机采样的高质量图文对；所有方法使用相同校准样本。
- **对比方法**：
  - SparseGPT：基于局部 Hessian 的权重更新剪枝；
  - Wanda：权重幅值 + 激活范数的激活感知剪枝；
  - TAMP：面向 LVLM 的模态感知 token 选择剪枝；
  - 以及稠密模型基线。
- **剪枝范围**：对 LLM backbone 中 Attention 与 MLP 的所有线性层施加均匀非结构化稀疏。
- **消融实验**：
  - 缩放因子 \(\alpha\in\{0,0.5,1,2,4,8\}\)；
  - 视觉 token 选择策略：随机、固定预算 drift、自适应 drift、注意力信号 ABS、多样性策略 DBS；
  - 文本 token 保留比例从 1.0 逐步降至 0；
  - 剪枝效率对比。

## 4. 资源与算力

- 文中明确说明：所有实验运行在**单张 NVIDIA A100 GPU** 上，并使用 `lmms-eval` 统一评测协议。
- **未明确说明**模型训练时长、总 GPU 小时数或多次运行成本；论文主要是 post-training 剪枝，不涉及大规模训练。
- 文中报告了剪枝阶段墙钟时间（LLaVA-NeXT 8B，50% 稀疏）：
  - Wanda：73.7 秒；
  - SparseGPT：666.0 秒；
  - TAMP：1418.4 秒；
  - ATV-Pruning：99.6 秒，约为 Wanda 的 1.35 倍。

## 5. 实验数量与充分性

- **实验规模**：
  - 主对比：LLaVA-NeXT 在 50%/60% 稀疏下各 9 个 benchmark，Qwen2-VL 在 60% 稀疏下 9 个 benchmark，共约 27 组主结果；
  - 动机实验：文本/视觉两条通路 × 三种校准池 × 两个稀疏度 × 三个 benchmark；
  - 消融实验：\(\alpha\) 的 6 个取值、5 种视觉选择策略、7 种文本保留比例，以及 4 种方法的剪枝效率对比；
  - 补充材料还声称包含其他模型与 N:M 半结构化稀疏结果。
- **充分性评价**：整体较充分，覆盖多模型、多稀疏度、多任务和关键组件消融；动机实验与最终方法之间有较清晰的因果链条。
- **客观与公平性**：
  - 所有方法使用相同校准样本、统一评测工具和官方配置，主表比较较公平；
  - 但部分设置（如 Qwen2-VL 的 \(\alpha=1.5\)）需要额外调参，不同模型超参不完全一致；
  - 未报告多次随机种子运行的方差或显著性检验，随机校准采样可能带来波动；
  - 主实验集中于均匀非结构化稀疏，N:M 等结构化稀疏仅在补充材料中，主文覆盖有限。

## 6. 主要结论与发现

- **文本通路更敏感**：文本通路剪枝必须主要由文本 token 校准；使用视觉或混合校准会显著降低语言与推理性能。
- **视觉通路高度冗余**：视觉通路在 50%–60% 稀疏下仍能保持接近稠密模型的性能，说明视觉处理参数存在大量冗余。
- **ATV-Pruning 效果领先**：
  - LLaVA-NeXT 50% 稀疏：平均保留率 **94.00%**，优于 SparseGPT 91.74%、Wanda 88.36%、TAMP 92.67%；
  - LLaVA-NeXT 60% 稀疏：平均保留率 **77.01%**，优于 SparseGPT 76.24%、Wanda 64.45%、TAMP 73.75%；
  - Qwen2-VL 60% 稀疏：平均保留率 **85.65%**，优于 SparseGPT 85.30%、TAMP 83.79%、Wanda 77.78%。
- **视觉 token 选择有效**：自适应视觉漂移策略平均保留率 98.56%，优于随机选择 97.50% 和固定预算 drift 98.24%；ABS、DBS 也可行但综合略低。
- **文本 token 不应筛选**：降低文本 token 保留比例会持续损害性能，尤其在 MMB、SQA\(_{\text{img}}\) 等推理型任务上，即使从 1.0 降到 0.9 也有明显下降。
- **效率优势**：ATV-Pruning 剪枝时间远低于 SparseGPT 和 TAMP，仅比 Wanda 多约 35% 时间，却带来明显性能提升。

## 7. 优点

- **动机清晰且可验证**：通过 MoT 探针显式解耦文本/视觉通路，直接观察不同校准池下的剪枝敏感性，结论有实验支撑。
- **方法简单、可插拔**：不改变 Wanda 式重要性评分框架，仅改进校准 token 选择，易于集成到现有 LVLM 剪枝流程。
- **非对称设计合理**：抓住文本与视觉通路的不对称性，避免“统一处理多模态 token”导致的语言信号稀释。
- **视觉 token 选择轻量**：使用 block 内表示漂移作为显著性信号，计算开销小，优于注意力或多样性策略的综合表现。
- **实验覆盖较广**：9 个多模态 benchmark、两个代表性 LVLM、两个稀疏度，并包含效率分析和多组消融。
- **效率与性能兼顾**：相比 SparseGPT/TAMP 显著降低剪枝时间，同时保持较高平均保留率。

## 8. 不足与局限

- **剪枝对象有限**：主要针对 LLM backbone 线性层的权重剪枝，未与视觉 token 剪枝、量化、低秩分解等方法联合评估。
- **稀疏模式有限**：主实验以均匀非结构化稀疏为主，实际硬件加速收益有限；N:M 半结构化稀疏仅在补充材料中出现。
- **模型与模态覆盖有限**：主要验证 LLaVA-NeXT 与 Qwen2-VL，尚未覆盖更多 LVLM 架构、视频/音频/深度等多模态场景。
- **校准集规模较小**：仅使用 128 个 ShareGPT4V 样本，虽然公平且高效，但可能影响统计稳定性和跨域泛化。
- **超参数敏感性**：\(\alpha\) 控制视觉 token 预算，不同模型需设置不同值；论文显示 \(\alpha\in[0.5,2]\) 较稳定，但过大时会退化。
- **视觉显著性假设**：以 block 内表示漂移衡量视觉 token 重要性是启发式的，未必适用于所有层或所有任务；论文也承认注意力、多样性等替代信号各有优劣。
- **文本全保留的成本**：保留全部文本 token 有利于性能，但在长文本/长上下文校准场景下会增加校准计算与显存开销。
- **统计严谨性**：未报告多次随机采样或多种子方差，部分 benchmark 上提升幅度较小，需谨慎解读显著性。
- **评测偏差风险**：多模态 benchmark 可能存在数据污染或评测协议差异；论文使用统一 `lmms-eval` 缓解，但仍未讨论任务分布偏移。

（完）

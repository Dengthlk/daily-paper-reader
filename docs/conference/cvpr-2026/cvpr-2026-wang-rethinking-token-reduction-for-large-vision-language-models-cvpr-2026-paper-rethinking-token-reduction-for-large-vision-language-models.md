---
title: Rethinking Token Reduction for Large Vision-Language Models
title_zh: 重新思考大型视觉语言模型的token缩减
authors: "Wang, Yi, Zhang, Haofei, Huang, Qihan, Cao, Anda, Fang, Gongfan, Wang, Wei, Jin, Xuan, Song, Jie, Song, Mingli, Wang, Xinchao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Rethinking_Token_Reduction_for_Large_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 在多轮VQA中研究视觉token缩减，后续问题可指向任意区域
tldr: 视觉语言模型的视觉token数量过多导致推理成本高昂，而现有token缩减方法主要面向单轮视觉问答，在多轮问答中因后续问题未知且可能指向任意图像区域而失效。本文系统分析提示相关与提示无关两类缩减策略在多轮场景下的局限，指出前者偏向首轮文本而丢失后续所需信息，并在此基础上提出更适配多轮问答的缩减方案。实验表明新方法在多轮设定下更好地保持了准确率，为实际部署中的视觉token压缩提供了重要参考。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-rethinking-token-reduction-for-large-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 5, \"index\": 1, \"width\": 661, \"height\": 740}]"
motivation: 现有视觉token缩减方法只针对单轮VQA，在多轮问答中因后续问题未知而丢弃关键区域信息。
method: 系统分析提示相关与提示无关的缩减策略局限，并提出适配多轮视觉问答的token缩减方案。
result: 新方案在多轮问答场景下更好保持准确率，同时显著降低视觉token开销。
conclusion: 视觉token压缩需考虑多轮交互的信息保留，为效率与准确率的权衡提供新视角。
---

## Abstract
Large Vision-Language Models (LVLMs) excel in visual understanding and reasoning, but the excessive visual tokens lead to high inference costs. Although recent token reduction methods mitigate this issue, they mainly target single-turn Visual Question Answering (VQA), leaving the more practical multi-turn VQA (MT-VQA) scenario largely unexplored. MT-VQA introduces additional challenges, as subsequent questions are unknown beforehand and may refer to arbitrary image regions, making existing reduction strategies ineffective. Specifically, current approaches fall into two categories: prompt-dependent methods, which bias toward the initial text prompt and discard information useful for subsequent turns; prompt-agnostic ones, which, though technically applicable to multi-turn settings, rely on heuristic reduction metrics such as attention scores, leading to suboptimal performance. In this paper, we propose a learning-based prompt-agnostic method, termed MetaCompress, overcoming the limitations of heuristic designs. We begin by formulating token reduction as a learnable compression mapping, unifying existing formats such as pruning and merging into a single learning objective. Upon this formulation, we introduce a data-efficient training paradigm capable of learning optimal compression mappings with limited computational costs. Extensive experiments on MT-VQA benchmarks and across multiple LVLM architectures demonstrate that MetaCompress achieves superior efficiency-accuracy trade-offs while maintaining strong generalization across dialogue turns. Our code is available at https://github.com/MArSha1147/MetaCompress.

---

## 论文详细总结（自动生成）

### 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）在多模态理解与推理上表现突出，但视觉 token 数量庞大，导致注意力计算与显存开销随序列长度快速增长，推理成本高。
- **核心问题**：现有视觉 token 缩减方法主要面向**单轮 VQA**，而更贴近实际应用的**多轮 VQA（MT-VQA）** 场景尚未被充分研究。
- **MT-VQA 的特殊挑战**：
  - 后续问题事先未知，且可能指向图像中的任意区域；
  - 若按首轮问题压缩 token，容易丢弃后续轮次所需信息；
  - 提示无关方法虽可用于多轮，但多依赖注意力分数等**启发式指标**，缺乏理论指导，性能次优。
- **整体含义**：论文主张将 token 缩减从“基于人工先验的启发式选择”转向“数据驱动的可学习压缩映射”，并提出面向 MT-VQA 的提示无关方法 **MetaCompress**，以在效率与多轮准确率之间取得更好平衡。

### 2. 方法论

- **核心思想**：
  - 将 token 剪枝（pruning）与合并（merging）统一为对视觉序列的**线性压缩映射**：
    \[
    \tilde{X}_{IMG}=P X_{IMG}
    \]
    其中 \(P\in\mathbb{R}^{m\times n}_{+}\) 为稀疏压缩矩阵，\(m<n\)。
  - 先以“每张图学习一个最优压缩矩阵”的方式做初步分析，发现学习得到的保留 token 与常见的 \([CLS]\) 注意力、prompt token 注意力并无明显对应关系，说明基于注意力的启发式缩减在 MT-VQA 中次优。
  - 进一步提出轻量级**压缩矩阵生成器** \(P_{meta}\)，仅以图像序列为条件生成压缩矩阵，不依赖文本 prompt，因此适用于后续问题未知的多轮对话。
- **MetaCompress 结构**：
  - 输入视觉序列加位置嵌入 \(E_{pos}\)；
  - Query 分支：对 \(X_{IMG}+E_{pos}\) 做平均池化下采样，再线性投影得到 \(\tilde{X}_q\)；
  - Key 分支：线性投影得到 \(X_k\)；
  - 通过加权内积生成压缩矩阵：
    \[
    P=\omega\left(\frac{\tilde{X}_q \operatorname{diag}(\vartheta) X_k^\top}{\sqrt{d_c}}\right)
    \]
    其中 \(\omega\) 为行级 Softmax，\(\vartheta\) 为可学习对角参数。
  - 该设计可适配不同分辨率/不同视觉序列长度，兼容 LLaVA-NeXT、InternLM-XComposer-2.5 等多尺度视觉塔。
- **训练目标**：
  - 预测一致性损失：最小化压缩前后 LLM 输出分布的 KL 散度 \(L_{pred}\)；
  - 稀疏/熵正则：\(L_{entropy}\)，鼓励压缩矩阵行分布集中；
  - 防坍缩正则：
    \[
    L_{collapse}=\max_j \sum_i P_{i,j}
    \]
    避免压缩后 token 全部来自同一输入位置；
  - 最终损失：
    \[
    L=L_{pred}+\varepsilon_{entropy}L_{entropy}+\varepsilon_{collapse}L_{collapse}
    \]
- **训练流程**：
  - 对每个训练样本，分别用原始视觉序列和压缩后视觉序列送入 LLM；
  - 计算预测分布差异及正则项；
  - 通过 SGD 更新 \(P_{meta}\) 参数；
  - 文中给出算法伪代码，并采用梯度裁剪稳定训练。
- **模块放置**：
  - 压缩模块置于 **LLM decoder 之前**，避免在 LLM 中间层插入压缩带来的额外 MHA 计算；
  - 不依赖中间层注意力矩阵，因此可兼容 FlashAttention 等不返回注意力权重的实现。
- **理论分析**：
  - 展开压缩矩阵可视为池化、投影与加权内积的组合；
  - 在特定高斯初始化且 \(W_q=W_k\) 时，模块初始行为近似于对输入视觉序列的加权池化；
  - 低秩、半正定形式为梯度优化提供较好起点。

### 3. 实验设计

- **数据集 / Benchmark**：
  - **MT-VQA-v2**：基于 VQA-v2 验证集构造，约 25k 个三轮图像对话；
  - **MT-GQA**：基于 GQA testdev-balanced 构造，4061 个三轮对话；
  - **ConvBench**：原生多轮对话评测基准，577 个对话，采用三级多模态能力层次；原文使用 Llama-3.1-8B-Instruct 替代 GPT-3.5-turbo 进行评估。
- **模型架构**：
  - LLaVA-1.5-7b / 13b；
  - LLaVA-NeXT-7b / 13b；
  - InternLM-XComposer-2.5-7b。
- **对比方法**：
  - Base：不压缩；
  - Random：随机剪枝，3 个随机种子平均；
  - Sample：等距下采样；
  - FastV：提示相关、基于注意力剪枝；
  - PruMerge：提示无关方法，但仅适用于 LLaVA-1.5；
  - Ours：MetaCompress。
- **主要实验设置**：
  - 主实验为 **90% token 缩减率**，报告各轮准确率与平均准确率；
  - 文中提及还进行了 70% 缩减率实验（Table 4）；
  - 缩减率从 50% 到 95% 的性能曲线；
  - 效率对比：TTFT、端到端生成时间、GPU 显存、TFLOPs；
  - 跨数据集迁移：MT-GQA 与 MT-VQA-v2 双向迁移；
  - ConvBench 迁移评估；
  - 消融实验：分别移除 \(L_{pred}\)、\(L_{entropy}\)、\(L_{collapse}\)，以及加入梯度裁剪；
  - 超参数敏感性分析：\(\varepsilon_{entropy}\)、\(\varepsilon_{collapse}\)；
  - 可视化：保留 token 与注意力分布关系；
  - 附录中还报告视频问答迁移实验。

### 4. 资源与算力

- 文中明确说明：
  - 使用 **4 张 NVIDIA RTX A6000 GPU**；
  - PyTorch 实现，SGD 优化器，学习率约 \(10^{-3}\)，梯度裁剪阈值约 \(10^{-2}\)；
  - 训练 2 个 epoch，batch size 为 36；
  - 以 LLaVA-NeXT-7B、90% 缩减率为例，训练约需 **30 GPU 小时**，在 4 卡机器上约 **9 小时**；
  - 训练数据并非全量，而是从 MT-GQA 和 MT-VQA-v2 训练集中抽取约 **20k 条**样本。
- 总体看，算力开销相对轻量，符合论文强调的“data-efficient training paradigm”。

### 5. 实验数量与充分性

- **实验规模**：
  - 主表覆盖 **5 个 LVLM、3 个 MT-VQA 数据集、多种缩减方法**；
  - 包含 90% 与 70% 缩减率设置；
  - 包含 50%–95% 缩减率曲线；
  - 包含效率测试、跨数据集迁移、ConvBench 迁移、消融实验、超参数敏感性、注意力可视化及视频任务迁移。
- **充分性评价**：
  - 整体实验较充分：多模型、多数据集、多轮逐轮准确率、效率与迁移均有覆盖；
  - 对核心论点“注意力启发式次优”提供了可视化与 FastV 性能下降的相互印证；
  - 消融实验验证了各损失项作用。
- **公平性 / 客观性注意点**：
  - PruMerge 仅适用于 LLaVA-1.5，未能在多尺度模型上全面比较；
  - FastV 为作者适配多尺度视觉塔的实现，具体实现差异可能影响对比；
  - ConvBench 使用 Llama-3.1-8B-Instruct 替代 GPT-3.5-turbo 评测，可能影响与原始榜单的可比性；
  - 主要对比方法数量有限，缺少与更多近期学习型 token 压缩方法的系统比较；
  - 训练子集仅约 20k，虽体现数据高效，但也意味着未验证全量训练是否进一步提升。

### 6. 主要结论与发现

- MetaCompress 在 90% 视觉 token 缩减下，在三个 MT-VQA 基准和五个 LVLM 上均优于 Random、Sample、FastV、PruMerge 等基线，保持更好的逐轮与平均准确率。
- 效率方面，MetaCompress 与最有效的 Sample 基线基本相当，显著降低 TTFT、端到端时延和 TFLOPs，显存占用也略有下降。
- FastV 等多依赖注意力引导的方法在多轮场景中表现较差，甚至在部分设置下低于 Random / Sample，支持“注意力启发式缩减在 MT-VQA 中次优”的结论。
- 学习得到的压缩矩阵所保留 token 与 \([CLS]\) 注意力、prompt 注意力无显著对应关系，进一步说明人工先验并非最优。
- MetaCompress 具有较强迁移性：未在 ConvBench 上训练仍大幅优于基线；MT-GQA 与 MT-VQA-v2 双向迁移表现稳健。
- 消融表明 \(L_{pred}\)、\(L_{entropy}\)、\(L_{collapse}\) 均有正向贡献；单独使用 \(L_{collapse}\) 可能导致训练不稳定，需要梯度裁剪。
- 超参数 \(\varepsilon_{entropy}\)、\(\varepsilon_{collapse}\) 在测试范围内性能波动较小，约在 0.5 个百分点内。

### 7. 优点

- **问题切入新颖**：系统研究 MT-VQA 场景下的视觉 token 缩减，指出单轮 VQA 方法在多轮开放问题下的根本局限。
- **统一视角**：将 pruning 与 merging 统一为可学习的线性压缩映射，为 token 缩减提供清晰优化框架。
- **提示无关设计**：仅依赖图像生成压缩矩阵，适合后续问题未知的多轮交互，避免首轮 prompt 偏置。
- **兼容现代 LVLM**：支持多尺度、动态分辨率视觉序列；不依赖中间注意力矩阵，可兼容 FlashAttention。
- **轻量高效**：压缩矩阵生成器结构简单，训练数据量小、GPU 时长可控，推理效率接近最轻量下采样基线。
- **实验较全面**：覆盖多模型、多数据集、多缩减率、效率、迁移、消融与可视化，结论相互支撑。
- **理论分析**：对模块初始化行为和低秩压缩形式给出解释，增强设计合理性。

### 8. 不足与局限

- **压缩范围有限**：仅在 LLM decoder 前压缩视觉 token，未探索跨所有 LLM 层的压缩策略，也未联合优化视觉塔与 LLM。
- **训练仍需数据与算力**：虽为数据高效，但仍需约 20k 训练样本和数十 GPU 小时，并非完全免训练。
- **对比方法覆盖有限**：PruMerge 不兼容多尺度模型；FastV 为适配实现；缺少与更多最新学习型压缩方法的直接比较。
- **评估替代风险**：ConvBench 使用开源 LVLM 替代 GPT-3.5-turbo 评测，可能引入评估偏差。
- **多轮场景仍有限**：MT-VQA-v2 与 MT-GQA 多为构造的三轮对话，未必完全代表真实开放多轮交互；视频任务主要在附录。
- **高压缩率下仍有精度损失**：90% 缩减下虽优于基线，但与 Base 仍有明显差距，说明极端压缩仍存在信息损失。
- **未处理文本上下文增长**：方法主要减少视觉 token，对多轮对话中文本历史与 KV cache 增长的开销未系统处理。
- **理论保证有限**：理论分析主要解释初始化和低秩形式，未给出压缩误差的严格上界或最优性保证。

（完）

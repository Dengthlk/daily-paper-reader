---
title: "When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs"
title_zh: 当Token剪枝比随机更差：理解VLLM中的视觉Token信息
authors: "Wang, Yahong, Wu, Juncheng, Ni, Zhangkai, Yang, Longzhen, Liu, Yihang, Yang, Chengmei, Wen, Ying, He, Lianghua, Tang, Xianfeng, Liu, Hui, Zhou, Yuyin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 量化视觉Token信息并揭示深层VLLM中剪枝不如随机
tldr: 视觉大语言模型依赖大量视觉Token导致高计算成本，但现有免训练剪枝在深层网络中可能失效。本文发现超过第20层后，现有剪枝方法表现不优于随机剪枝，并提出Token信息消失假设。作者通过移除Token后输出概率变化来量化信息量，分析视觉Token随网络深度逐渐失去显著性的现象。该研究深化了对视觉Token信息动态的理解，为设计更合理的剪枝策略提供依据。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-when-token-pruning-is-worse-than-random-understanding-visual-token-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 800, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-when-token-pruning-is-worse-than-random-understanding-visual-token-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-when-token-pruning-is-worse-than-random-understanding-visual-token-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1024, \"height\": 664}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-when-token-pruning-is-worse-than-random-understanding-visual-token-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 768, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-when-token-pruning-is-worse-than-random-understanding-visual-token-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 1200, \"height\": 408}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-when-token-pruning-is-worse-than-random-understanding-visual-token-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 6, \"index\": 6, \"width\": 1200, \"height\": 740}]"
motivation: VLLM因数百个视觉Token产生高计算成本，但深层网络中免训练剪枝可能失效。
method: 提出移除Token后输出概率变化的度量，量化视觉Token信息并分析其随网络深度的变化。
result: 发现深层（如第20层后）现有剪枝方法不优于随机剪枝，支持Token信息消失假设。
conclusion: 揭示视觉Token信息随深度衰减，为改进VLLM剪枝策略提供分析基础。
---

## Abstract
Vision Large Language Models (VLLMs) incur high computational costs due to their reliance on hundreds of visual tokens to represent images. While token pruning offers a promising solution for accelerating inference, this paper, however, identifies a key observation: in deeper layers (e.g., beyond the 20th), existing training-free pruning methods perform no better than random pruning. We hypothesize that this degradation is caused by "vanishing token information", where visual tokens progressively lose their salience with increasing network depth. To validate this hypothesis, we quantify a token's information content by measuring the change in the model output probabilities upon its removal. Using this proposed metric, our analysis of the information of visual tokens across layers reveals three key findings: (1) As layers deepen, the information of visual tokens gradually becomes uniform and eventually vanishes at an intermediate layer, which we term as "information horizon", beyond which the visual tokens become redundant;(2) The position of this horizon is not static; it extends deeper for visually intensive tasks, such as Optical Character Recognition (OCR), compared to more general tasks like Visual Question Answering (VQA);(3) This horizon is also strongly correlated with model capacity, as stronger VLLMs (e.g., Qwen2.5-VL) employ deeper visual tokens than weaker models (e.g., LLaVA-1.5).Based on our findings, we show that simple random pruning in deep layers efficiently balances performance and efficiency. Moreover, integrating random pruning consistently enhances existing methods. Using DivPrune with random pruning achieves state-of-the-art results, maintaining 96.9% of Qwen-2.5-VL-7B performance while pruning 50% of visual tokens. The code is available at https://github.com/YahongWang1/Information-Horizon.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **背景**：视觉大语言模型（VLLM）通常将图像编码为数百甚至上千个视觉 token，显著拉长输入序列并拖慢推理。免训练视觉 token 剪枝是加速 VLLM 的重要方向，现有方法主要分为：
  - **重要性剪枝**：依据注意力权重等信号删除低重要性 token，如 FastV、SparseVLM、SGL、PDrop；
  - **多样性剪枝**：依据 token 间相似性/冗余度删除 token，如 DART、DivPrune。
- **核心问题**：论文观察到，在语言解码器较深层（如 LLaVA-1.5-7B 第 16–20 层、Qwen2.5-VL-7B 第 21/24 层之后），现有免训练剪枝方法的表现**不优于甚至差于随机剪枝**。
- **整体含义**：作者提出“视觉 token 信息消失”假设，认为随着网络加深，视觉 token 携带的、对答案有贡献的信息逐渐趋于均匀并最终消失。因此，深层剪枝方法无法再有效区分高/低信息 token，随机剪枝反而成为合理选择。论文进一步提出“信息地平线”（information horizon）概念，并据此设计“浅层用现有方法、深层用随机剪枝”的混合策略。

## 2. 方法论

- **核心思想**：用一个视觉 token 被移除后模型输出概率的变化，量化该 token 在某一解码器层的信息贡献；若移除后对正确答案概率影响很小，则该 token 信息量低。
- **视觉 token 信息定义**：
  - 对第 \(i\) 层、第 \(k\) 个视觉 token \(V_k\)，先保留该 token、mask 掉其他所有视觉 token，经后续解码层得到模型对真实答案首个生成 token 的概率 \(p_k\)；
  - 再将所有视觉 token 置零，仅依赖文本 hidden states，得到概率 \(p_{\text{text}}\)；
  - 定义信息量：
    \[
    I^i(V_k)=p_k-p_{\text{text}}
    \]
  - 该差值反映目标视觉 token 在指定层对正确答案预测的增量贡献。
- **分析流程**：
  - 在不同层计算所有视觉 token 的信息分数，观察其均值、方差与空间分布；
  - 当某层所有视觉 token 的平均信息接近零时，称该层为“信息地平线”，超过该层后视觉 token 基本冗余；
  - 比较不同任务、不同模型的信息地平线位置。
- **剪枝策略**：
  - 浅层：沿用现有重要性或多样性剪枝方法保留高信息 token；
  - 深层：采用随机剪枝删除剩余 token 的一部分，避免在信息均匀消失区域进行无效的重要性计算；
  - 与 VTW 类“固定层后删除全部视觉 token”策略不同，本文主张深层仍保留少量随机 token，以兼顾视觉复杂任务和强模型。
- **技术细节**：信息度量针对 prefill 阶段首个生成 token 的概率，通过单 token 保留/全移除两次前向传播的差值估计信息；随机剪枝无需注意力图，因而兼容 FlashAttention，并可降低计算与显存开销。

## 3. 实验设计

- **模型**：
  - LLaVA-1.5-7B：固定 576 个视觉 token；
  - Qwen2.5-VL-7B：视觉 token 数随分辨率变化，视觉能力更强。
- **数据集/ benchmark**：
  - 主要涉及 MME、ScienceQA、POPE、TextVQA、OCRBench、OCRVQA；
  - 扩展实验涉及 VQA、MMBench、MMBench-CN、GQA、InfoVQA、DocVQA 等；
  - 任务覆盖通用 VQA、知识问答、幻觉检测、OCR/文档理解等不同视觉复杂度场景。
- **对比方法**：
  - 重要性/注意力类：FastV、SparseVLM、SGL、PDrop；
  - 多样性类：DART、DivPrune；
  - 全撤类：VTW；
  - 基线：随机剪枝、原始未剪枝模型。
- **实验类型**：
  - 不同解码层应用剪枝，比较准确率随层数变化；
  - 测量剪枝后保留 token 的总信息量；
  - 按信息分数删除低信息 token，验证信息度量有效性；
  - 测量信息均值/方差及信息图，定位信息地平线；
  - 在不同层删除全部视觉 token，比较任务与模型差异；
  - 将现有剪枝方法与随机剪枝/VTW 组合，比较准确率与效率；
  - 效率分析：FLOPs、缓存存储、CUDA 时间、推理延迟。

## 4. 资源与算力

- 论文方法是**免训练**的，不涉及模型训练，因此没有报告训练 GPU 数量与训练时长。
- 效率分析中明确提到：实验在**单张 NVIDIA A6000-40GB GPU** 上进行，使用 TextVQA 评估。
- 其他分析实验的 GPU 型号、数量、总运行时长未在正文中明确说明；信息度量需要逐 token 多次前向传播，实际分析开销可能较高，但论文未给出完整算力统计。

## 5. 实验数量与充分性

- **实验规模**：
  - 覆盖 2 个代表性 VLLM 架构；
  - 覆盖 6 个以上主要 benchmark，扩展表涉及 7–8 个数据集；
  - 包含多组剪枝率（如 50%、66.7%、75%、88%、88.9%、90%）；
  - 包含多方法组合、不同层位、不同任务复杂度、效率指标等多类实验。
- **充分性**：
  - 对“深层剪枝不如随机”的现象，在 LLaVA-1.5-7B 与 Qwen2.5-VL-7B 上均进行了验证，并覆盖多个任务，结论具有一定跨模型、跨数据集稳健性；
  - 信息度量通过“删除低信息 token 是否提升性能”进行了间接验证，并进一步用信息方差/均值解释信息地平线；
  - 组合实验同时与 VTW、PDrop、SparseVLM 等对比，较全面地展示了随机剪枝的增益。
- **公平性/客观性注意点**：
  - 随机剪枝本身具有随机性，但正文未明确报告随机种子、重复次数或误差棒；
  - 部分信息分析基于 MME 中 200 个随机样本，样本规模有限；
  - 信息度量使用首个生成 token 的 ground-truth 概率作为代理，可能与长答案、多步推理任务的信息需求不完全一致；
  - 不同方法的剪枝率、层位和 token 保留数设置较多，但部分表格中方法间并非完全同层位对比，需结合具体设置解读。

## 6. 主要结论与发现

- **深层剪枝失效现象**：在较深层，FastV、SparseVLM、DART、DivPrune 等方法与随机剪枝表现接近，甚至更差；浅层（如 1–7 层）现有方法仍能优于随机剪枝。
- **信息消失与信息地平线**：
  - 随着层数加深，视觉 token 信息逐渐均匀化，最终在某一中间层接近零；
  - 超过信息地平线后，视觉 token 基本冗余，删除全部视觉 token 对性能影响很小；
  - 信息地平线不是固定层，而是动态的。
- **任务视觉复杂度影响地平线**：
  - OCR、TextVQA、DocVQA 等依赖精细视觉细节的任务，信息地平线更深；
  - ScienceQA、POPE、MME 等较通用任务，信息地平线较浅。
- **模型能力影响地平线**：
  - 视觉能力更强的 Qwen2.5-VL-7B 比 LLaVA-1.5-7B 能利用更深层的视觉 token，信息地平线更深。
- **随机剪枝的有效性**：
  - 在深层使用随机剪枝可平衡性能与效率；
  - 与现有方法结合后普遍提升：如 Qwen2.5-VL-7B 上 DivPrune+Random 剪掉 50% token 仍保持 96.9% 性能；DART+Random 将 OCRBench 从 75.5% 提升至 77.9%；
  - LLaVA-1.5-7B 上 DivPrune+Random 在 88.9% 剪枝率下 MMBench 达 61.3%，比仅 DivPrune 提升 6.7%；
  - 相比 VTW 全撤策略，深层保留少量随机 token 在 OCR/文档等视觉复杂任务上更优。
- **效率结论**：DART+Random 在 LLaVA-1.5-7B 上保留 64 token 时，延迟约为原始的 0.6×，仍保持 91.6% 性能，并比 FastV 更省显存、更快。

## 7. 优点

- **问题观察新颖且反直觉**：指出“深层 token 剪枝不如随机剪枝”，并给出可量化的信息解释，而非仅报告经验现象。
- **信息度量直观**：通过移除 token 后正确答案概率变化定义信息量，概念清晰，且实验证明删除低信息 token 可提升性能。
- **提出“信息地平线”概念**：将视觉 token 信息随层深衰减的现象形式化，并揭示其受任务复杂度和模型能力影响，具有分析价值。
- **方法简单实用**：深层随机剪枝几乎零计算成本，兼容 FlashAttention，易于嵌入现有剪枝框架。
- **实验覆盖较广**：跨两个模型、多个 VQA/OCR/文档 benchmark，并同时报告准确率与 FLOPs、显存、延迟等效率指标。
- **与既有工作形成对话**：明确区分 VTW、PDrop 等“深层冗余”观察，指出信息地平线动态性，并说明为何深层保留少量 token 更合理。

## 8. 不足与局限

- **信息度量计算成本高**：需要对每个视觉 token 做保留/移除的前向传播，难以直接用于在线剪枝；论文主要将其作为分析工具。
- **代理指标有限**：仅用首个生成 token 的 ground-truth 概率变化衡量信息，可能低估对后续生成、长答案、多步推理有贡献的视觉 token。
- **随机性报告不足**：随机剪枝未明确说明随机种子、重复实验次数和方差，结论的统计稳健性有待进一步确认。
- **模型与任务覆盖仍有限**：主要验证 LLaVA-1.5-7B 与 Qwen2.5-VL-7B，未覆盖更多架构、更大/更小模型及视频、多图等场景；数据集以英文 VQA/OCR 为主。
- **信息地平线阈值定义较经验化**：以平均信息接近零判断地平线，缺少统一、严格的判定标准，可能受样本和任务影响。
- **组合策略仍较启发式**：浅层用现有方法、深层随机剪枝的分界与比例未形成理论最优准则，更多是经验性融合。
- **应用限制**：对于视觉细节密集或强模型场景，过早随机剪枝仍可能损失关键信息；实际部署需根据任务复杂度和模型能力调整剪枝层位与比例。

（完）

---
title: "AdaptVision: Efficient Vision-Language Models via Adaptive Visual Acquisition"
title_zh: AdaptVision：通过自适应视觉获取构建高效视觉语言模型
authors: "Lin, Zichuan, Liu, Yicheng, Yang, Yang, Tao, Lvfang, Ye, Deheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Lin_AdaptVision_Efficient_Vision-Language_Models_via_Adaptive_Visual_Acquisition_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 从粗到细的自适应视觉令牌获取与分辨率缩放
tldr: 现有高效视觉语言模型多采用固定比例压缩视觉令牌，缺乏根据任务难度自适应调整的能力，导致计算开销与信息需求不匹配。本文受人类主动视觉启发，提出AdaptVision范式，先处理低分辨率压缩令牌，再按需由粗到细地主动获取更高分辨率的视觉信息。实验表明该策略能在保持问答精度的同时显著减少视觉令牌数量。该工作为视觉输入缩放与效率-精度权衡提供了自适应解决思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3570, \"height\": 1770}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 448, \"height\": 352}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 808, \"height\": 624}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 2521, \"height\": 2058}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 3308, \"height\": 1388}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 2430, \"height\": 1362}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 7, \"index\": 7, \"width\": 2366, \"height\": 2375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 7, \"index\": 8, \"width\": 3385, \"height\": 2033}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 2366, \"height\": 2375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 2366, \"height\": 2375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 2366, \"height\": 2375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 7, \"index\": 12, \"width\": 2366, \"height\": 2375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 2367, \"height\": 2375}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 1815, \"height\": 1487}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-lin-adaptvision-efficient-vision-language-models-via-adaptive-visual-acquisition-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 1922, \"height\": 1256}]"
motivation: 现有视觉令牌压缩方法采用固定比例且被动，无法按样本需求自适应调节令牌数量。
method: 提出由粗到细的主动视觉获取范式，先处理压缩低分辨率令牌再按需精细获取。
result: 该方法在保持视觉问答精度的同时显著降低了视觉令牌与计算开销。
conclusion: 工作证明视觉令牌数量可自适应决定，为高效视觉语言模型提供新范式。
---

## Abstract
Vision-Language Models (VLMs) have achieved remarkable success in visual question answering tasks, but their reliance on large numbers of visual tokens introduces significant computational overhead. While existing efficient VLM approaches reduce visual tokens through fixed-ratio compression, they operate passively and lack the ability to adapt to varying task requirements. This motivates a fundamental question: Can VLMs autonomously determine the minimum number of visual tokens required for each sample? Inspired by human active vision mechanisms, we introduce AdaptVision, an efficient VLM paradigm that enables adaptive visual token acquisition through a coarse-to-fine approach. Our model initially processes compressed visual tokens from low-resolution images and selectively acquires additional visual information by invoking a bounding box tool to crop key regions when necessary. We train AdaptVision using a reinforcement learning framework that carefully balances accuracy and efficiency. Central to our approach is Decoupled Turn Policy Optimization (DTPO), which decouples the learning objective into two components: (1) tool learning, which optimizes correct tool utilization, and (2) accuracy improvement, which refines the generated responses to improve answer correctness. Based on this formulation, we further decouple advantage estimation by computing separate advantages for tokens associated with each objective. This formulation enables more effective optimization for AdaptVision compared to vanilla GRPO. Comprehensive experiments across multiple VQA benchmarks demonstrate that AdaptVision achieves superior performance while consuming substantially fewer visual tokens than state-of-the-art efficient VLM methods.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：视觉语言模型（VLM）在视觉问答等任务上表现突出，但高分辨率图像会产生大量视觉 token，带来显著内存与计算开销。例如论文提到，Qwen2.5-VL 处理 2048×1024 图像可产生 2678 个视觉 token。
- **核心问题**：现有高效 VLM 方法多采用固定比例剪枝、合并或动态切换分辨率，本质上是**被动压缩**，缺乏根据样本难度自适应决定“最少需要多少视觉 token”的能力。
- **整体含义**：论文受人类主动视觉“由粗到细”机制启发，提出 **AdaptVision**，让 VLM 先处理低分辨率压缩视觉 token，再按需调用边界框工具裁剪高分辨率关键区域，从而在准确率与视觉 token 消耗之间实现样本级自适应平衡。
- **核心贡献**：提出自适应视觉获取框架 AdaptVision；提出面向双目标训练的 **Decoupled Turn Policy Optimization（DTPO）** 算法与配套奖励函数；在多个 VQA 基准上验证其以更少视觉 token 取得更优平均性能。

## 2. 方法论

### 2.1 自适应视觉获取框架

- **初始输入**：模型先处理 1/4 分辨率图像 \(I_{low}\)，视觉 token 数约为原始高分辨率图像的 25%。
- **决策流程**：给定低分辨率图像和问题，模型可直接回答，也可调用工具：
  - 输出 `<tool call>[x1, y1, x2, y2]</tool call>`；
  - 从原始高分辨率图像裁剪区域 \(I_{crop}\)；
  - 基于裁剪区域继续推理并生成最终答案。
- **视觉 token 总量**：\(n_{img}=n_{low}+\mathbb{1}_{tool}n_{crop}\)。目标是仅在必要时调用工具，并裁剪尽可能小但足以回答问题的区域。
- **策略形式**：将“直接回答”和“工具调用后回答”建模为两轮序列策略；工具调用序列包含第一轮工具 token 和第二轮答案 token。
- **约束**：当前框架最多两轮交互，且仅使用单一裁剪工具和固定 1/4 初始分辨率。

### 2.2 奖励设计

总奖励为：

\[
R = R_{oc} + R_{tool}
\]

- **结果奖励 \(R_{oc}\)**：
  - **准确率奖励**：使用 LLM-as-judge 对开放式 VQA 答案给出 0/1 二值奖励。
  - **格式奖励**：要求 `<think>` 中推理、`<answer>` 中答案、`<tool call>` 中合法 JSON；完全符合得 0.5，否则为 0。
  - **平衡奖励**：防止过度调用工具或“幸运猜测”。对正确但调用工具的答案施加 0.1 惩罚；当低分辨率直接回答的正确概率过低时，对直接正确回答也施加 0.1 惩罚。文中设阈值 \(\theta=0.2\)。
- **工具奖励 \(R_{tool}\)**：
  \[
  R_{tool}=R_{crop}-\alpha R_{area}
  \]
  - \(R_{crop}\)：由 GPT-4o 判断裁剪区域是否包含回答问题所需信息，正确为 1，否则为 0。
  - \(R_{area}\)：对过大的边界框进行惩罚，基于裁剪区域相对面积与组内平均面积的比值计算，鼓励最小充分区域。
  - 文中设 \(\alpha=2\)。

### 2.3 Decoupled Turn Policy Optimization（DTPO）

- **GRPO 的两个问题**：
  1. **信用分配模糊**：序列级单一奖励无法区分“是否调用工具”与“最终答案是否正确”的贡献。
  2. **优化不平衡**：两轮工具调用序列中，工具 token 被序列长度归一化因子压制，相比答案 token 欠优化。
- **DTPO 的两个关键设计**：
  1. **按轮次解耦策略损失**：将工具 token 与答案 token 分开归一化，分别按组内工具 token 总数和答案 token 总数归一化，缓解工具 token 欠优化。
  2. **解耦优势估计**：分别计算结果优势 \(A_{oc}\) 和工具优势 \(A_{tool}\)，并在工具 token 上组合工具优势；直接回答序列使用组合优势。文中设 \(\lambda=0.3\) 平衡两项优势。
- **训练配置**：基于 Qwen2.5-VL-7B-Instruct；使用 veRL 框架；batch size 512，mini-batch 32；学习率 \(1e-6\)；每个 prompt 采样 16 个候选回答，温度 1.0；策略优化中丢弃 KL 项；推理使用 vLLM，温度设为 0。
- **训练数据**：使用 Yang 等人发布的 VisionThink-Smart-Train 数据，包含可直接低分辨率回答的样本和需要高分辨率信息的样本。

## 3. 实验设计

- **评估数据集**：共 9 个 VQA 基准：
  - ChartQA、OCRBench、DocVQA、MME、MMVet、RealWorldQA、POPE、MathVista、MathVerse。
- **对比方法**：
  - **Vanilla**：Qwen2.5-VL-7B-Instruct，100% 视觉 token、高分辨率输入。
  - **Down-Sample**：1/4 分辨率输入，约 25% 视觉 token。
  - **静态压缩方法**：FastV、SparseVLM、VisionZip，均设为 50% token 保留率。
  - **动态方法**：VisionThink 的官方发布模型（VisionThink†）与作者复现版本（VisionThink）。
  - **AdaptVision**：完整模型及去掉 DTPO 的版本。
- **评价指标**：
  - 各基准任务准确率/分数；
  - 相对 Vanilla 的视觉 token 消耗比例；
  - 相对 Vanilla 的平均性能百分比；
  - 推理时延；
  - 工具调用比例；
  - 训练曲线与奖励消融。
- **实验类型**：
  - 主性能与 token 效率对比；
  - 推理时间对比；
  - 奖励设计消融（平衡奖励、工具奖励）；
  - GRPO 与 DTPO 训练动态对比；
  - 不同数据类型的工具调用比例分析；
  - 定性案例研究。

## 4. 资源与算力

- 论文**未明确报告**训练所用 GPU 型号、数量、训练时长或总 GPU 小时数。
- 文中仅给出训练超参数与框架：Qwen2.5-VL-7B-Instruct、veRL、batch size 512、mini-batch 32、学习率 \(1e-6\)、每 prompt 采样 16 个回答、推理使用 vLLM。
- 因此无法从论文中评估其完整训练算力成本与可复现的计算预算。

## 5. 实验数量与充分性

- **实验数量**：主实验覆盖 9 个 VQA 基准并对比约 8 类方法/配置；另有推理时延、奖励消融、GRPO/DTPO 对比、工具调用比例分析和案例研究，整体实验组数较多。
- **充分性**：
  - 覆盖图表、OCR、文档、通用理解、幻觉、数学推理等多种任务，任务类型较广。
  - 同时比较静态压缩、动态方法和不同 token 保留率，并报告 token 比例与平均相对性能。
  - 消融实验验证了平衡奖励和工具奖励的必要性，也展示了 DTPO 相对 GRPO 的训练稳定性。
- **客观性与公平性**：
  - 静态方法统一设为 50% token 保留，VisionThink 同时报告官方模型和复现版本，比较相对透明。
  - 但仍存在限制：仅基于单一 7B 基座模型；未报告多次运行的方差或统计显著性；不同方法的训练数据、训练预算和实现细节未完全统一；LLM-as-judge 与 GPT-4o 裁剪奖励可能引入评价偏差。
  - 总体而言实验较充分，但对结论稳健性和跨模型泛化性的验证仍有限。

## 6. 主要结论与发现

- **效率与性能兼顾**：AdaptVision 平均仅使用约 **33%** 的视觉 token，平均相对性能达到 Vanilla 的 **97.9%**；相比 25% token 的 Down-Sample 模型，平均相对性能从 92.1% 提升至 97.9%，仅增加约 7% 的视觉 token。
- **优于现有高效方法**：在多个基准上，AdaptVision 以更少视觉 token 取得优于 FastV、SparseVLM、VisionZip 和 VisionThink 的平均表现。
- **推理加速**：相比 Vanilla 和 VisionThink†，AdaptVision 端到端推理总体约实现 **1.67× 加速**；但相比纯 Down-Sample，因增加推理与工具调用 token，时延有所增加。
- **DTPO 关键作用**：GRPO 训练不稳定，易先倾向直接回答、后塌缩为过度工具调用；DTPO 训练更稳定，能学习合理的工具调用比例。去掉 DTPO 的版本性能更低且消耗更多视觉 token。
- **自适应工具使用**：模型在 MathVerse、ChartQA 等需要细粒度信息的任务上更频繁调用工具，在 POPE 等通用理解任务上较少调用。
-

- 定性案例表明，工具调用通常聚焦于图表坐标轴、文档局部文字或小目标区域，裁剪后的高分辨率信息能够纠正低分辨率下的误读；但这类案例多为作者挑选，尚不能替代系统性的错误类型分析。

## 7. 局限与潜在风险

- **框架能力边界**：当前方法最多进行两轮交互，仅支持单一裁剪工具，且初始分辨率固定为 1/4。对于需要多区域、多尺度或迭代式细粒度观察的任务，框架可能不足。
- **基座与泛化性限制**：实验主要基于 Qwen2.5-VL-7B-Instruct，未验证更大或不同架构 VLM 上的效果；因此结论的跨模型泛化性仍不明确。
- **奖励依赖外部模型**：答案正确性依赖 LLM-as-judge，裁剪区域充分性依赖 GPT-4o 判断，二者可能引入评价偏差、成本与可复现性问题；奖励设计中的阈值 \(\theta=0.2\)、\(\alpha=2\)、\(\lambda=0.3\) 也缺乏敏感性分析。
- **训练与推理成本未完全披露**：论文未报告 GPU 型号、数量、训练时长或总 GPU 小时数，难以评估完整训练成本；同时工具调用会引入额外推理时延，相比纯 Down-Sample 并不总是更快。
- **统计稳健性不足**：未报告多次运行的方差、置信区间或显著性检验；不同对比方法的训练数据、训练预算和实现细节未完全统一，可能影响公平性判断。
- **部署风险**：边界框生成可能失败或越界，工具调用比例若控制不当会造成额外 token 与时延开销；固定低分辨率初始输入在极小文字或密集图表场景下可能丢失不可恢复的信息。

## 8. 可复现性与实践启示

- **可复现性**：论文给出了基座模型、训练框架、batch size、学习率、采样数、温度及推理设置，方法描述较清晰；但缺少算力资源、完整训练数据配比、奖励模型版本与代码/模型开源信息，完整复现仍有门槛。
- **实践启示**：AdaptVision 的核心价值在于将“视觉 token 预算”从固定压缩率转为样本级决策，即先低成本观察，再按需获取高分辨率信息；DTPO 的按轮次解耦归一化与优势估计，为多轮工具调用 RL 训练中的信用分配和优化不平衡提供了可借鉴思路。
- **研究方向**：可进一步扩展到多工具、多轮裁剪、可变初始分辨率、跨模型验证，以及更轻量可靠的裁剪奖励；同时需要更系统的错误分析、奖励敏感性实验和统计显著性报告。

## 9. 总体评价

该论文问题定义清晰，动机合理，方法上将主动视觉思想与 VLM 工具调用、强化学习训练结合起来，具有一定创新性；实验覆盖多种 VQA 任务，并同时报告准确率、视觉 token 比例、时延和消融结果，整体证据链较完整。其主要不足在于基座模型单一、算力与统计信息不足、奖励依赖外部大模型且超参数敏感性未充分验证。总体而言，AdaptVision 展示了样本级自适应视觉获取在效率—性能平衡上的潜力，但结论的稳健性和广泛适用性仍需更多独立验证。

（完）

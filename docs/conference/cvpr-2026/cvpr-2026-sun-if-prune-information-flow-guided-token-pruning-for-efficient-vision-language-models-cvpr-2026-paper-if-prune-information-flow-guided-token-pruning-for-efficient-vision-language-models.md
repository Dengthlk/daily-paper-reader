---
title: "IF-Prune: Information-Flow Guided Token Pruning for Efficient Vision-Language Models"
title_zh: IF-Prune：面向高效视觉语言模型的信息流引导Token剪枝
authors: "Sun, Guohao, Wang, Yufei, Ma, Sizhuo, Xie, Yuege, Cheng, Yuting, Tao, Zhiqiang, Wang, Jian"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:qwen-input"]
score: 8.0
evidence: 面向动态分辨率VLM的信息流引导视觉Token剪枝
tldr: 动态分辨率视觉编码器提升VLM性能，但产生过长输入序列，现有Token剪枝依赖小VLM的聚合注意力，容易受错误生成影响。本文提出IF-Prune，反向利用小VLM检测非信息Token，以信息流引导剪枝决策。方法旨在高剪枝率下保持准确性并降低视觉Token开销。实验表明该策略优于规则、相似度和直接小模型引导的剪枝方法，为高效VLM提供更可靠的Token压缩途径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 883, \"height\": 884}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 883, \"height\": 884}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 883, \"height\": 884}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 883, \"height\": 884}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 371, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 371, \"height\": 370}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 370, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 370, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 631, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 630, \"height\": 631}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 631, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 630, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 631, \"height\": 631}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 631, \"height\": 631}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 630, \"height\": 631}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 630, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 5, \"index\": 17, \"width\": 630, \"height\": 630}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 5, \"index\": 18, \"width\": 630, \"height\": 631}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 983, \"height\": 983}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 983, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 984, \"height\": 984}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-sun-if-prune-information-flow-guided-token-pruning-for-efficient-vision-language-models-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 984, \"height\": 984}]"
motivation: 动态分辨率VLM因视觉Token序列长而效率低，现有小模型引导剪枝的注意力重要性图易受错误生成干扰。
method: 提出IF-Prune，反向让小VLM检测非信息Token，并结合信息流引导进行视觉Token剪枝。
result: 在高剪枝率下优于规则、相似度及直接小模型引导方法，兼顾效率与准确性。
conclusion: 为动态分辨率VLM提供更可靠的视觉Token压缩与加速方案。
---

## Abstract
Vision-language models (VLMs) with dynamic resolution vision encoders achieve strong performance, but face significant efficiency challenges due to long input sequences. A common approach is to assess the importance of tokens and prune those that are less informative. Recent methods utilizing a small VLM to provide the importance map of visual tokens have outperformed existing rule-based and similarity-driven pruning approaches, particularly under high pruning ratios. However, directly using the small VLM remains unreliable, as it utilizes the aggregated visual attention weights as importance score, which can lead to noisy guidance if the generated tokens are incorrect.To address this, we invert the approach by having it detect non-informative visual tokens according to the user's input query. By adding a variational information bottleneck in the small VLM, we can approximate the entropy of each visual token as pruning guidance. Such a posteriori-guided pruning method allows the large VLM to retain its reasoning capacity with improved efficiency. Extensive experiments on eight benchmarks demonstrate the effectiveness of our approach. With only 5% of visual tokens retained, the large VLM preserves 95% of its original performance, outperforming the state of the art by 8%.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：动态分辨率视觉编码器显著提升 VLM 的细粒度感知能力，但会产生很长的视觉 token 序列，成为推理效率瓶颈。视觉输入在生成条件下具有高度冗余和稀疏性，因此 token 剪枝是重要的加速方向。
- **现有问题**：
  - FastV 等方法依赖首生成 token 的跨注意力判断重要性，假设不稳定。
  - SGP 用小 VLM 聚合所有生成 token 的注意力构造重要性图，但在小模型缺乏先验知识或生成错误时，重要性图会噪声化；其剪枝偏向“答案驱动”，对复杂、视觉依赖强的查询泛化不足。
- **论文整体含义**：IF-Prune 将视觉 token 重要性估计重新表述为**摊销变分推断问题**，不再让小 VLM 直接预测“哪些 token 最重要”，而是通过变分信息瓶颈检测“哪些 token 信息量低/非信息性”，以 query 和 answer 感知的后验 KL 作为剪枝信号，从而在高剪枝率下保留大 VLM 的推理能力。

## 2. 方法论

- **核心思想**：在小 VLM 上引入 token 级变分信息瓶颈。每个视觉 token 被建模为高斯潜变量；其后验分布与可学习先验之间的 KL 散度越大，表示该 token 携带的任务相关信息越多；接近先验的 token 被视为冗余并可硬剪枝。
- **关键技术细节**：
  - 小 VLM 先对文本 query 与视觉 token 拼接序列做一次前向，得到融合 query 信息的视觉隐藏表示 \(V'\)。
  - 通过轻量投影层为每个视觉 token 预测高斯后验 \(Q_\theta(Z_i|V'_i)=\mathcal{N}(\mu_\theta(V'_i),\sigma_\theta^2(V'_i))\)。
  - 使用可学习的逐通道先验 \(P(z)=\mathcal{N}(\mu_p,\sigma_p^2)\)，KL 散度按通道平均，作为 token 重要性分数。
  - 后验均值采用通道门控：\(\mu_\theta(V'_i)=\sigma(I_\theta(V'_i))\odot(V'_i-\mu_p)+\mu_p\)。sigmoid 门控将后验均值偏离先验的幅度限制在 (0,1) 范围，抑制 KL 爆炸并稳定训练。
  - 训练时使用重参数化采样 \(Z_i=\mu_\theta+\sigma_\theta\cdot\epsilon\)，损失为“答案重构交叉熵 − \(\beta/m\sum_i D_{KL}\)”的 token 级 VIB 目标。
  - 采用自适应 KL 权重调度：早期惩罚较弱、后期增强，以平衡重构保真与冗余压缩。
  - 推理时仅需小 VLM 单次前向，计算每个视觉 token 的 KL 分数，保留 top-K% token，并在大 VLM 的第 L 层解码器处对视觉 token 及位置嵌入进行硬剪枝。
- **流程概括**：训练小 VLM + 轻量 IB 模块 → 推理时小 VLM 单次前向生成 token 级重要性图 → 按 KL 排序保留 top-K% → 大 VLM 在指定层剪枝后继续推理。方法不修改大 VLM 架构，且不显式输出注意力权重，兼容 FlashAttention。

## 3. 实验设计

- **数据集/场景**：8 个单图像基准，覆盖 OCR/图表、通用视觉理解与推理：
  - TextVQA、ChartQA、GQA、MMStar、MMBench、MM-Vet、MME、RealWorldQA。
- **模型与 benchmark**：
  - 主实验：InternVL2-26B；迁移实验：InternVL2-8B。
  - 指标包括各数据集原始分数及相对完整模型的 Score ratio；另有 FLOPs、prefill/decode 延迟与吞吐。
- **对比方法**：
  - 完整模型 baseline；
  - ToMe：视觉编码器侧 token 合并；
  - FastV：基于注意力的解码器侧渐进剪枝；
  - SGP：小 VLM 注意力聚合引导剪枝；
  - 部分 baseline 为作者复现结果。
- **设置**：主要考察 K=20% 与 K=5% 保留率，以及不同剪枝层 L=0、2、9；使用 lmms-eval、greedy sampling、zero-shot 评估。

## 4. 资源与算力

- 文中**未明确说明** GPU 型号、GPU 数量、训练总时长或能耗。
- 可确认的训练信息：小 VLM 初始化为 InternVL2.5-1B，参数固定并用 LoRA 微调 1 个 epoch；附加两个 MLP 投影层和可学习先验均值/方差；训练数据为 InternVL 所用混合单图像指令数据，包括 ShareGPT-4V、LLaVA、DVQA 等。
- 效率分析中，FLOPs 在 100 个样本上平均，延迟分析在 5k 样本上进行，但未给出具体硬件平台。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主表：InternVL2-26B 上多方法、多 K/L 设置，覆盖 8 个 benchmark；
  - 迁移表：InternVL2-8B 上 SGP 与 IF-Prune 在 K=20%/5% 的对比；
  - FLOPs 对比表：多种 K/L 配置下小模型+大模型总 FLOPs；
  - 延迟/吞吐表：SGP 与 IF-Prune 的 prefill、decode、吞吐对比；
  - 消融表：门控激活（exp vs sigmoid）、固定/自适应 KL 权重等 5 组配置；
  - 定性可视化：SGP 与 IF-Prune 的重要性图及复杂/简单问题案例。
- **充分性判断**：整体较充分，覆盖多任务、两个模型规模、效率指标和关键消融；但仍有改进空间：
  - 缺少多次运行方差/置信区间；
  - 主要限于 InternVL 家族和单图像任务；
  - 部分 baseline 在 ToMe 等设置下有缺失项；
  - 训练成本、显存开销和跨架构迁移未充分报告。
- **公平性**：作者使用统一评估框架、greedy/zero-shot，并复现主要 baseline，剪枝预算和层设置基本对齐，公平性较好；但 Score ratio 为聚合指标，且部分结果来自复现，仍需谨慎解读。

## 6. 主要结论与发现

- IF-Prune 在高剪枝率下显著优于 FastV、SGP 和 ToMe。InternVL2-26B 仅保留 5% 视觉 token 时，仍保持约 **95.4%** 原始性能；SGP 约 88.5%–89.25%，FastV 更低。
- 在 20% 保留率下，IF-Prune 与 SGP 均接近完整模型，但 IF-Prune 在更激进剪枝下优势扩大。
- 单个微调的小 VLM 可迁移到同架构更大模型：InternVL2-8B 在 5% 保留率下，IF-Prune 保持 94.03%，SGP 为 90.34%。
- 效率方面，IF-Prune 只需小 VLM 单次前向，总 FLOPs 可降至 baseline 约 62.9%，同时保持约 95.4% 性能；prefill 延迟显著低于 SGP，吞吐更高。
- 定性结果显示 IF-Prune 保留的 token 更偏向 query 相关、上下文有用的区域，而 SGP 更偏向答案驱动 token，复杂问题上易失效。
- 消融表明 sigmoid 门控优于 exp，自适应 KL 权重优于固定权重。

## 7. 优点

- **方法原理清晰**：将 token 剪枝转化为 token 级变分信息瓶颈，以 KL-to-prior 作为重要性分数，具有概率框架和可解释性。
- **反向建模有针对性**：不依赖小 VLM 直接预测答案相关 token，而是检测非信息 token，缓解小模型先验不足和生成错误导致的噪声。
- **推理高效**：小 VLM 单次前向即可生成剪枝信号，无需完整解码，也不显式输出注意力，兼容 FlashAttention。
- **可复用性强**：一个微调的小 VLM 可服务多个同架构大模型，减少重复训练。
- **实验较全面**：覆盖 8 个 benchmark、两个模型规模、FLOPs/延迟/吞吐及关键消融，高剪枝率结果有说服力。
- **工程友好**：不修改大 VLM 架构，硬剪枝保留原位置嵌入，易于部署。

## 8. 不足与局限

- **架构限制**：小 VLM 需与大 VLM 共享相同架构以保证视觉编码一致，跨模型家族迁移能力未验证。
- **任务覆盖有限**：仅聚焦单图像任务，未覆盖视频、多图像、长文档等更复杂多模态场景。
- **训练与部署成本未充分披露**：缺少 GPU 型号/数量、训练时长、显存占用等；部署仍需额外小 VLM 和 LoRA 模块。
- **实验稳健性**：缺少多次重复实验、方差或显著性检验；部分 baseline 结果缺失或为复现结果。
- **超参数与先验敏感性**：KL 权重、先验学习、门控设计等对训练和剪枝效果有影响，但敏感性分析有限。
- **理论保证有限**：KL 重要性分数是经验性后验偏离度量，未给出剪枝误差界或最优性保证。
- **应用风险**：硬剪枝不可恢复，若小 VLM 对某些查询估计偏差，可能丢失关键视觉线索；高剪枝率下的鲁棒性和安全性仍需更多验证。

（完）

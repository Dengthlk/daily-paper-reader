---
title: "CIGMA: Causal Information-Gain Mechanistic Attribution of Attention Heads in Vision Transformers"
title_zh: CIGMA：视觉Transformer注意力头的因果信息增益机理归因
authors: "Maliha, Maisha, Hougen, Dean F."
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Maliha_CIGMA_Causal_Information-Gain_Mechanistic_Attribution_of_Attention_Heads_in_Vision_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 对注意力头进行因果归因，区分前景与虚假背景路由
tldr: 视觉Transformer常依赖虚假背景相关而非前景物体特征，但现有剪枝方法缺乏可解释性与因果验证。本文提出CIGMA框架，以信息论方式量化每个注意力头的因果信息增益，并判断其支持主物体还是路由虚假背景。实验实现了对内部计算机制的机理解释与可解释剪枝，为视觉编码器的因果可解释性提供了通用工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 560, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 558, \"height\": 370}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 560, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1428, \"height\": 846}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 556, \"height\": 365}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 548, \"height\": 363}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 558, \"height\": 372}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 560, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 374, \"height\": 329}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 2, \"index\": 10, \"width\": 432, \"height\": 324}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 469, \"height\": 573}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 500, \"height\": 572}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 501, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 503, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 511, \"height\": 567}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 512, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 512, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 514, \"height\": 567}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 511, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 514, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 469, \"height\": 573}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 468, \"height\": 575}]"
motivation: 视觉Transformer依赖虚假背景相关，而现有剪枝缺乏对组件因果作用的可解释验证。
method: 提出CIGMA，用信息论因果信息增益量化各注意力头的重要性与前景/背景路由倾向。
result: 实验能够识别驱动虚假背景行为的注意力头，并支持可解释的模型剪枝。
conclusion: 为视觉编码器内部计算提供机制化、因果化的解释框架。
---

## Abstract
Vision Transformers often rely on spurious background correlations rather than foreground object features. While prior model pruning approaches focus solely on improving accuracy, they lack interpretability and fail to verify whether predictions are actually made by focusing on the main foreground object, providing no causal validation of which components drive spurious behavior. We introduce Causal Information Gain Mechanistic Attribution (CIGMA), a general framework for explaining the internal computation of Vision Transformers. CIGMA provides a mechanistic, information theoretic explanation by quantifying the importance of each attention head and determining whether it supports the main object or routes spurious background cues. It ranks attention heads by measuring object versus context reliance with Jensen Shannon based information gain computed from the model's full predictive distributions after two complementary edits, removing the object region and removing the surrounding context, which reveals a spurious subnet that carries background signals and a complementary set of evidence aligned heads. Evaluated on CIFAR-10, CIFAR-100, and Tiny-ImageNet across three VLM architectures (InternVL2-26B, LLaVA-1.6, LLaVA-1.5-13B), CIGMA improves accuracy by 7.6 to 24.8 percentage points over unmodified models while reducing background reliance by 79.5% to 88.1%, substantially outperforming all baselines, demonstrating that causal head-level interventions enable more effective spurious correlation mitigation than token pruning or retraining approaches.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：Vision Transformer（ViT）和大型视觉-语言模型（LVLM）在视觉分类/推理中性能强，但常依赖**虚假背景相关性**（spurious background correlations）而非前景物体特征，导致鲁棒性、校准性和可解释性下降。
- **现有方法缺口**：已有 token pruning、结构剪枝和重训练去偏方法主要追求效率或准确率，**缺乏对“哪些注意力头在路由背景信号”的因果定位**，也无法验证预测是否真正基于前景物体。
- **整体含义**：论文提出 **CIGMA**（Causal Information-Gain Mechanistic Attribution），一种**训练无关、注意力头级别**的因果归因与剪枝框架。它通过信息论指标量化每个注意力头对背景信息的贡献，识别并移除“虚假背景子网”，使模型更小、更快、更关注前景，同时提升准确率与校准性。

## 2. 方法论：核心思想、关键技术细节与流程

- **核心思想**：先自动发现模型决策所依赖的“最小前景区域”，再通过移除前景/背景两类反事实编辑，计算模型预测分布的信息增益；随后对每个注意力头做因果消融，测量其移除后背景信息增益下降多少，从而排序并剪除 top-K 背景路由头。
- **问题设定**：冻结预训练模型权重，不做微调；在正确分类的 true positive 图像集合 \(D\) 上分析。预测分布为温度缩放 softmax \(q_i=p_\tau(y|I_i)\)。
- **步骤 1：自优化前景 mask**
  - 对每张图学习低分辨率连续 mask \(M_i\in[0,1]^{h\times w}\)，双线性上采样为 \(U(M_i)\)。
  - 构造保留前景的反事实图像：\(I_{i,keep}=U(M_i)\odot I_i+(1-U(M_i))\odot B_i\)，其中 \(B_i\) 为每图平均颜色基线。
  - 目标函数：\(\lambda_{JS}\cdot JS(q_i,p_\tau(y|I_{i,keep}))+\lambda_1\|M_i\|_1+\lambda_{TV}TV(M_i)\)，分别约束预测保持、mask 最小性和空间平滑。
  - 用 Adam 优化 200–300 次；论文设置 \(h=w=32\)、学习率 0.05、250 次迭代、\(\lambda_{JS}=1.0,\lambda_1=0.01,\lambda_{TV}=0.1\)；按 65 百分位二值化，保留约 35% 像素（\(\rho=0.35\)）。
- **步骤 2：前景/背景信息增益**
  - 构造两个互补反事实：移除前景 \(I_{i,-fg}=(1-S_i)\odot I_i+S_i\odot B_i\)；移除背景 \(I_{i,-bg}=S_i\odot I_i+(1-S_i)\odot B_i\)。
  - 用 Jensen–Shannon 散度衡量原分布与反事实分布差异：
    - \(FIG_i=JS(q_i,q_{i,-fg})\)：前景信息增益；
    - \(BIG_i=JS(q_i,q_{i,-bg})\)：背景信息增益。
  - 论文另提出 **BIR（Background Influence Ratio）**，范围 \([0,1]\)，越低表示越少依赖背景；正文称其由隐藏前景/背景后的预测变化计算，详细定义在附录 B。
- **步骤 3：注意力头因果扫描与剪枝**
  - 对每个注意力头 \(h\)，将其 Q/K/V/O 投影中对应维度权重置零，完全禁用该头而保留其他头。
  - 在消融模型上重算每张图的 \(BIG_i^{(-h)}\)，定义：
    \[
    CIGMA(h)=\frac{1}{N}\sum_{i=1}^N\left(BIG_i-BIG_i^{(-h)}\right)
    \]
  - 正分表示该头贡献背景信息，移除后可降低背景依赖；按 CIGMA 降序取 top-\(K\) 头作为虚假子网并剪除。论文默认 \(K=16\)。
- **方法性质**：无需重训练；基于完整预测分布而非仅 top-1；通过实际权重消融获得因果效应而非注意力可视化相关性。

## 3. 实验设计：数据集、场景、benchmark 与对比方法

- **数据集**：CIFAR-10、CIFAR-100、Tiny-ImageNet；另在 Brain MRI 肿瘤检测数据上做案例研究；附录提及 Waterbirds 和 CelebA 的最差组准确率验证（正文未展开）。
- **模型 backbone**：InternVL2-26B、LLaVA-1.6、LLaVA-1.5-13B；案例研究使用 ViT-B/16。
- **两种评估 regime**：
  - **Zero-shot / training-free**：冻结 backbone，对比 TopV、ATP-LLaVA、DivPrune、EfficientLLaVA、MDP。
  - **Fine-tuned**：对比 CoBalT、RAVL、CHG，以及 fine-tuned Original 和 CIGMA（ft）。
- **评价指标**：Accuracy ↑、NLL ↓、ECE ↓（15 bins）、BIR ↓；均报告 3 次独立运行均值，标准差约 <±0.5/±0.4。
- **实验设置**：从每个数据集中选 40% 正确分类图像作为 true positive 集 \(D\)；计算所有头 CIGMA 分数，剪除 top-\(K=16\) 头。
- **消融与案例**：
  - Tiny-ImageNet + InternVL2-26B 上消融剪枝头数 \(K\in\{0,4,8,16,24,32\}\)；
  - 消融 true positive 比例 10%–100%；
  - Brain MRI 上用 Grad-CAM 对比剪枝前后关注区域与预测。

## 4. 资源与算力

- **论文未明确报告**使用的 GPU 型号、数量、训练时长、总计算量、显存或推理延迟。
- 仅能推断：mask 优化对每张图做约 250 次 Adam 迭代；主实验对 3 个模型 × 3 个数据集 × 2 个 regime × 多种基线做 3 次重复；还需对每个注意力头做逐头消融，计算开销可能较大。
- 论文声称模型“更小、更快”，但**未给出 FLOPs、参数量、延迟、内存等定量效率结果**，因此效率优势缺乏直接证据。

## 5. 实验数量与充分性

- **实验数量**：
  - 主表覆盖 3 个数据集 × 3 个 VLM backbone × 2 个 regime，共 18 个“模型–数据集”主设置，每个设置包含 Original、多个基线和 CIGMA。
  - 另有 Brain MRI 案例、\(K\) 与 true positive 比例两组消融；附录声称还有 Waterbirds/CelebA 验证。
- **充分性**：
  - 覆盖多数据集、多模型规模、zero-shot 与 fine-tuned 两种场景，并报告准确率、NLL、ECE、BIR 四类指标，整体实验矩阵较广。
  - 包含与 token pruning、结构剪枝、去偏重训练方法的对比，并做了关键超参消融。
- **客观性与公平性需谨慎看待**：
  - CIGMA 的 BIR 是作者自提指标，且依赖自优化 mask；缺少与其他因果归因/头重要性方法的直接对比（如随机剪头、幅度剪头、梯度归因、attention rollout 等）。
  - 只选取 40% 正确分类样本作为分析集，可能引入选择偏差；不同方法是否使用同一 \(D\)、是否在测试集上选头需进一步说明。
  - fine-tuned regime 中 CIGMA（ft）的具体训练/后处理流程描述不够清晰，与 Original（ft）的计算预算是否严格一致不明确。
  - 结果数值异常突出（如 CIFAR-10 上 99%+ 准确率、BIR 降至约 0.05–0.08），但正文缺少 VLM 分类 logits 提取方式、提示模板、分类头设置等关键实现细节，独立复现性存疑。
  - 未报告统计显著性检验或置信区间；超参消融仅在单一模型–数据集设置上完成。

## 6. 主要结论与发现

- CIGMA 能识别出一组“虚假背景子网”注意力头；剪除 top-K 头后，Grad-CAM 关注区域从背景转向前景物体。
- Zero-shot 设置下，论文报告准确率相对 Original 提升 **7.6–24.8 个百分点**，BIR 降低 **79.5%–88.1%**，并优于所有零样本剪枝基线。
- Fine-tuned 设置下，CIGMA（ft）相对 Original（ft）报告准确率提升 **4.7–22.9 个百分点**，BIR 降低 **41.7%–86.0%**；相对 CHG 等重训练去偏方法也有明显提升。
- NLL 和 ECE 大幅下降，说明校准性改善；Brain MRI 案例中，剪枝后部分原本漏诊的肿瘤样本被正确预测，Grad-CAM 更集中于病灶。
- 消融显示 \(K=16\)、true positive 比例 40% 在该设置下较优；剪头过多会移除有效特征，过少则背景抑制不足。

## 7. 优点与亮点

- **因果性而非相关性**：通过实际零化注意力头权重并测量 BIG 变化，提供比注意力热图或梯度归因更直接的因果证据。
- **信息论视角**：使用完整预测分布的 JS 散度衡量前景/背景信息贡献，不局限于 top-1 预测变化。
- **无需外部标注**：前景 mask 通过自监督优化获得，不依赖分割标注。
- **训练无关且可组合**：可直接用于冻结模型，也可与

微调或重训练去偏流程组合使用，具备较强的模块化与可移植性。
- **可解释性与干预闭环**：不仅能给出“哪些头重要”的排序，还能通过实际剪枝产生可观察的行为变化（Grad-CAM 区域转移、误诊样本纠正），形成“定位—干预—验证”的闭环。
- **跨模型与跨任务适配**：在多个 VLM backbone 和图像分类/医学影像案例上验证，说明该头级因果扫描思路不局限于单一架构或单一数据域。

## 8. 局限、风险与开放问题

- **计算开销与效率证据不足**：逐头消融需要对每个注意力头构造消融模型并重算背景信息增益，头数多、数据集大时成本可能很高；论文虽声称“更小、更快”，但缺少 FLOPs、延迟、显存和参数量等定量效率对比，效率优势尚不能独立确认。
- **前景 mask 的自优化稳定性**：mask 通过无监督目标优化得到，依赖 \(\lambda_{JS},\lambda_1,\lambda_{TV}\)、迭代次数、二值化百分位和平均颜色基线等超参；不同图像、不同模型下 mask 是否稳定、是否真正对应语义前景，缺少系统性敏感性分析。
- **BIR 与 BIG 的度量依赖**：BIR 为作者自提指标，正文称详细定义在附录 B；其与 JS 散度、温度缩放、预测分布平滑程度之间的关系需要更透明说明。若模型输出分布本身高度集中或校准较差，信息增益指标可能受温度与 logits 尺度影响。
- **样本选择偏差**：分析集只取正确分类的 true positive 图像，可能排除模型已经受背景误导的失败样本；这会使“背景依赖”估计偏向模型已掌握的子集，也可能影响剪枝头排序的泛化性。
- **基线对比仍不完整**：缺少与随机剪头、幅度剪头、梯度/注意力归因、attention rollout、因果追踪等头重要性方法的直接对照；因此难以判断 CIGMA 的增益究竟来自因果消融、信息论指标，还是来自剪枝本身。
- **统计显著性与稳健性**：报告了 3 次运行均值与较小标准差，但未见置信区间或显著性检验；超参消融集中在单一模型–数据集设置，跨模型、跨数据集的超参敏感性仍不清楚。
- **实现细节与复现风险**：VLM 分类 logits 的提取方式、提示模板、分类头设置、mask 二值化阈值、剪枝后是否重新校准、fine-tuned regime 中 CIGMA（ft）与 Original（ft）的训练预算是否严格一致等关键细节描述不足，独立复现存在障碍。
- **医学案例的外部效度**：Brain MRI 案例具有启发性，但样本规模、数据来源、病灶类型和临床评估有限，不能据此推断方法在真实临床场景中的安全性与泛化性。
- **潜在过剪枝与副作用**：固定 \(K=16\) 可能不适用于所有模型和数据集；剪除“背景路由头”也可能同时移除部分有用上下文或语义特征，导致某些类别或少数群体性能下降。附录中的 Waterbirds/CelebA 最差组结果若成立，仍需更完整的组间公平性分析。

## 9. 可复现性与领域启示

- **可复现性建议**：若作者公开代码与配置，应至少补充：各数据集的提示模板与类别映射、VLM 分类 logits 提取流程、mask 优化超参与二值化规则、BIR 的完整公式、剪枝头索引、随机种子、硬件与运行时间，以及 fine-tuned regime 的训练预算和校准流程。
- **对领域的启示**：CIGMA 把“注意力头重要性”从相关性可视化推进到**因果消融 + 信息论度量**，为机制可解释性与模型压缩之间搭建了桥梁；其“先定位背景依赖、再剪除虚假子网”的范式可扩展到多模态对齐、视觉问答、医学影像和公平性去偏等场景。
- **后续研究方向**：可将头级因果扫描与更高效的近似归因结合以降低计算成本；引入分组稀疏或动态 \(K\) 选择替代固定剪枝数；在更多失败样本和少数群体上评估；并与因果追踪、激活修补、电路分析等方法做系统对照。

## 10. 总体评价

论文提出了一种有吸引力的训练无关、注意力头级因果归因与剪枝框架，核心创新在于用前景/背景反事实编辑和 JS 信息增益量化背景依赖，再通过实际头消融识别“虚假背景子网”。实验覆盖多个数据集、模型和评估 regime，报告了准确率、校准性和背景影响比等多维指标，并给出 Grad-CAM 与医学案例作为行为证据。总体而言，方法思路清晰、干预性强，对可解释剪枝和去偏研究具有启发意义；但效率收益缺少定量证据，基线对照、统计检验、样本选择偏差和实现细节透明度仍需加强。更稳妥的定位是：CIGMA 提供了一套有前景的因果头定位工具，其报告的大幅性能提升需要在更严格、可复现的实验条件下进一步确认。

（完）

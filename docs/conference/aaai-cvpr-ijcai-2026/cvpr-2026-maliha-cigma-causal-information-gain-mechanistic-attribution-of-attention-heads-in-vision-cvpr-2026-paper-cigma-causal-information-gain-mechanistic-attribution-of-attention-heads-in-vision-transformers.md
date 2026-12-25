---
title: "CIGMA: Causal Information-Gain Mechanistic Attribution of Attention Heads in Vision Transformers"
title_zh: CIGMA：视觉 Transformer 注意力头的因果信息增益机制归因
authors: "Maliha, Maisha, Hougen, Dean F."
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Maliha_CIGMA_Causal_Information-Gain_Mechanistic_Attribution_of_Attention_Heads_in_Vision_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 对注意力头做因果机制归因，量化哪些组件路由虚假背景而非前景特征
tldr: 视觉 Transformer 常依赖虚假的背景相关而非前景物体特征，现有剪枝方法只关注精度而缺乏可解释性与因果验证。本文提出因果信息增益机制归因框架 CIGMA，以信息论方式量化每个注意力头的重要性，并判断其支持主物体还是路由虚假背景。实验在多种视觉模型上验证了该方法可定位驱动虚假行为的组件，为模型内部计算提供机制性解释。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 560, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 558, \"height\": 370}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 560, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1428, \"height\": 846}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 556, \"height\": 365}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 548, \"height\": 363}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 558, \"height\": 372}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 560, \"height\": 371}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 374, \"height\": 329}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 2, \"index\": 10, \"width\": 432, \"height\": 324}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 469, \"height\": 573}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 500, \"height\": 572}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 501, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 503, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 8, \"index\": 15, \"width\": 511, \"height\": 567}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 8, \"index\": 16, \"width\": 512, \"height\": 570}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 8, \"index\": 17, \"width\": 512, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 8, \"index\": 18, \"width\": 514, \"height\": 567}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 511, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 514, \"height\": 568}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 469, \"height\": 573}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-maliha-cigma-causal-information-gain-mechanistic-attribution-of-attention-heads-in-vision-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 468, \"height\": 575}]"
motivation: 视觉 Transformer 常依赖虚假背景相关，现有剪枝方法只追求精度而缺乏可解释性与因果验证。
method: 提出因果信息增益机制归因框架 CIGMA，以信息论方式量化各注意力头重要性并判断其路由对象。
result: 实验验证 CIGMA 能区分支持主物体与路由虚假背景的注意力头，定位驱动虚假行为的组件。
conclusion: 为视觉模型内部计算提供了一种可解释、可因果验证的机制分析工具。
---

## Abstract
Vision Transformers often rely on spurious background correlations rather than foreground object features. While prior model pruning approaches focus solely on improving accuracy, they lack interpretability and fail to verify whether predictions are actually made by focusing on the main foreground object, providing no causal validation of which components drive spurious behavior. We introduce Causal Information Gain Mechanistic Attribution (CIGMA), a general framework for explaining the internal computation of Vision Transformers. CIGMA provides a mechanistic, information theoretic explanation by quantifying the importance of each attention head and determining whether it supports the main object or routes spurious background cues. It ranks attention heads by measuring object versus context reliance with Jensen Shannon based information gain computed from the model's full predictive distributions after two complementary edits, removing the object region and removing the surrounding context, which reveals a spurious subnet that carries background signals and a complementary set of evidence aligned heads. Evaluated on CIFAR-10, CIFAR-100, and Tiny-ImageNet across three VLM architectures (InternVL2-26B, LLaVA-1.6, LLaVA-1.5-13B), CIGMA improves accuracy by 7.6 to 24.8 percentage points over unmodified models while reducing background reliance by 79.5% to 88.1%, substantially outperforming all baselines, demonstrating that causal head-level interventions enable more effective spurious correlation mitigation than token pruning or retraining approaches.

---

## 论文详细总结（自动生成）

# CIGMA 论文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：Vision Transformers（ViTs）与大型视觉-语言模型（LVLMs）在多种视觉推理任务上表现强劲，但常依赖**虚假背景相关性（spurious background correlations）**而非前景物体特征进行预测。这种“背景捷径”会损害模型的鲁棒性、校准性与可解释性，尤其在分布偏移下。
- **现有方法的不足**：已有 token/结构剪枝方法（如 DivPrune、EfficientLLaVA、MDP、TopV、ATP-LLaVA）主要关注效率与精度，但**缺乏可解释性**，也**无法因果验证**预测是否真正聚焦于前景物体；同时它们没有定位“哪些注意力头在传播背景信号”。
- **整体含义**：论文提出 **CIGMA（Causal Information Gain Mechanistic Attribution）**，一个**训练无关（training-free）、头级别（head-level）**的因果归因与剪枝框架。其核心目标是：以信息论方式量化每个注意力头对前景 vs. 背景的贡献，识别并移除路由虚假背景信号的“虚假子网”，从而得到更小、更快、更可靠、更聚焦前景的模型。

## 2. 方法论

### 2.1 核心思想
- 在冻结模型权重的前提下，对每个真阳性图像学习一个**最小前景掩码**，构造“移除前景”和“移除背景”两种互补反事实编辑。
- 用 **Jensen-Shannon（JS）散度**衡量原始预测分布与编辑后预测分布之间的信息增益，得到 **FIG（前景信息增益）** 与 **BIG（背景信息增益）**。
- 对每个注意力头执行**外科手术式消融**，测量 BIG 的下降量，聚合得到 **CIGMA 分数**，排序并剪除 top-K 虚假头。

### 2.2 关键技术细节与流程

1. **问题设定**
   - 预训练分类器 $f_\theta: \mathcal{I} \to \mathbb{R}^C$，权重冻结。
   - 仅使用**真阳性图像集** $\mathcal{D}=\{I_1,\dots,I_N\}$（模型预测正确且与标签一致），以确保分析聚焦于“正确预测可能被虚假路径利用”的情形。
   - 温度缩放 softmax 得到预测分布 $q_i = p_\tau(y|I_i)$。

2. **自优化前景掩码（无需外部标注）**
   - 在低分辨率空间 $M_i \in [0,1]^{h\times w}$ 参数化掩码，经双线性插值 $U$ 上采样至原图分辨率。
   - 构造保留前景的反事实图像：
     $$I_{i,\text{keep}}(M_i)=U(M_i)\odot I_i + (1-U(M_i))\odot B_i$$
     其中 $B_i$ 为每图均值颜色基线（保留全局颜色统计、去除空间结构与纹理）。
   - 优化目标：
     $$\min_{M_i}\ \lambda_{JS}\cdot JS\big(q_i,\,p_\tau(y|I_{i,\text{keep}}(M_i))\big)+\lambda_1\|M_i\|_1+\lambda_{TV}\,TV(M_i)$$
     分别约束预测分布保持、掩码最小性与空间平滑性。
   - 用 Adam 优化 200–300 次迭代；超参 $\lambda_{JS}=1.0,\ \lambda_1=0.01,\ \lambda_{TV}=0.1$。
   - 二值化：按 $\rho=0.35$ 的百分位阈值得到二值前景掩码 $S_i$。

3. **信息论依赖度量（FIG / BIG）**
   - 两种互补反事实编辑：
     $$I_{i,-\text{fg}}=(1-S_i)\odot I_i+S_i\odot B_i \quad(\text{移除前景})$$
     $$I_{i,-\text{bg}}=S_i\odot I_i+(1-S_i)\odot B_i \quad(\text{移除背景})$$
   - JS 散度定义：
     $$JS(p,q)=\tfrac12 KL(p\|m)+\tfrac12 KL(q\|m),\quad m=\tfrac12(p+q)$$
   - 定义：
     $$FIG_i=JS(q_i,q_{i,-\text{fg}}),\qquad BIG_i=JS(q_i,q_{i,-\text{bg}})$$
   - BIG 越大，说明模型从背景区域提取的信息越多，可能指示虚假相关。

4. **头级因果扫描与剪枝**
   - 对每个注意力头 $h$，将其 Query/Key/Value/Output 投影中对应维度置零：
     $$(W_Q)_{S_h,:}=0,\ (W_K)_{S_h,:}=0,\ (W_V)_{S_h,:}=0,\ (W_O)_{:,S_h}=0$$
     从而在不改变架构的前提下使该头对残差流贡献为零。
   - 重新计算消融后的 $BIG_i^{(-h)}$，定义 CIGMA 分数：
     $$CIGMA(h)=\frac{1}{N}\sum_{i=1}^{N}\big(BIG_i-BIG_i^{(-h)}\big)$$
   - 正分表示该头贡献于背景处理；排序取 top-$K$（默认 $K=16$）构成虚假子网 $\mathcal{H}_{\text{spur}}$ 并剪除。
   - 强调该度量是**因果性**的（基于干预后的行为变化），而非仅相关性（如注意力可视化或梯度归因）。

5. **新指标 BIR**
   - 提出 **Background Influence Ratio（背景影响比率，取值 [0,1]，越低越好）**，由隐藏前景/背景后预测变化计算，直观衡量模型对背景 vs. 前景的依赖程度。

## 3. 实验设计

### 3.1 数据集与场景
- **主实验**：CIFAR-10、CIFAR-100、Tiny-ImageNet（标准 train/val/test 划分）。
- **额外验证（附录 G）**：Waterbirds、CelebA（报告最差组准确率提升）。
- **案例研究**：Brain MRI 脑肿瘤检测数据集（T1 加权轴位 MRI，二分类 tumor / no tumor），使用 ViT-B/16 分类器。
- **两种评测 regime**：
  - **Zero-shot（训练无关）**：所有 backbone 权重冻结。
  - **Fine-tuned（允许任务训练）**：与学习型去偏方法对比。

### 3.2 模型（Backbone）
- InternVL2-26B、LLaVA-1.6、LLaVA-1.5-13B（覆盖不同规模与训练配方）。

### 3.3 对比基线
- **Zero-shot 基线**：TopV、ATP-LLaVA、DivPrune、EfficientLLaVA、MDP。
- **Fine-tuned 基线**：CoBalT（概念平衡）、RAVL（区域感知虚假相关缓解）、CHG（因果头门控），以及 Original（fine-tuned backbone，无去偏）。
- 所有方法在相同验证集上选择各自推荐超参/剪枝率/延迟目标。

### 3.4 评估指标
- Acc ↑（top-1 准确率）、NLL ↓（负对数似然）、ECE ↓（15 bins 期望校准误差）、BIR ↓（背景影响比率）。
- 所有指标为 **3 次独立随机种子运行的平均值**，标准差 $<\pm 0.5$（表1）或 $<\pm 0.4$（表2）。

### 3.5 关键超参
- 掩码分辨率 $h=w=32$；Adam 学习率 $\eta=0.05$，250 次迭代；$\lambda_{JS}=1.0,\lambda_1=0.01,\lambda_{TV}=0.1$；二值化百分位 $\rho=0.35$；温度 $\tau=1.0$；真阳性集取每数据集 40% 正确分类图像；剪除 top-$K=16$ 头。

## 4. 资源与算力

- **论文正文与可见附录内容中未明确报告** GPU 型号、数量、训练时长或总算力消耗。
- 仅能推断：由于方法为**训练无关**（zero-shot 下权重冻结），主要开销来自掩码优化（每图 200–300 次 Adam 迭代）与对 $L\times H$ 个注意力头逐一消融重算 BIG 的扫描过程；fine-tuned 实验涉及对 backbone 的任务微调，但具体算力配置未说明。
- **结论**：算力与资源细节缺失，无法评估其计算成本与可复现性中的硬件依赖。

## 5. 实验数量与充分性

### 5.1 实验规模概览
- **主表 2 个**（zero-shot 与 fine-tuned），各覆盖 3 个模型 × 3 个数据集 × 4 个指标，共 9 个架构-数据集组合 × 4 指标 × 2 regime。
- **消融实验 2 组**（Tiny-ImageNet + InternVL2-26B）：
  - 剪枝头数 $K\in\{0,4,8,16,24,32\}$（TP 比例固定 40%）；
  - 真阳性比例 10%–100%（$K=16$ 固定）。
- **案例研究 1 组**：Brain MRI 上 4 个代表性切片的 Grad-CAM 对比。
- **附录扩展**：Waterbirds、CelebA 最差组准确率；附录 F 额外敏感性分析；附录 A/B/E 提供算法与形式化定义。
- 每组主结果均有 3 次独立运行。

### 5.2 充分性与公平性评估
- **充分性**：
  - 跨 3 个数据集、3 个不同规模 VLM backbone、2 种训练 regime，覆盖面较好；
  - 消融验证了 $K$ 与真阳性比例两个关键超参；
  - 案例研究提供了定性可解释性证据（Grad-CAM 从背景转向病灶）。
- **公平性**：
  - 基线在相同验证集上选择超参，指标口径一致，报告 3 次均值与标准差，整体协议较规范。
  - 但存在若干需注意之处：CIGMA 的 fine-tuned 结果是在 Original(ft) 基础上**后处理应用**，与端到端训练的基线（CoBalT/RAVL/CHG）比较时，训练预算与流程不完全对等；真阳性集 $D$ 的选择依赖模型自身预测，可能引入选择偏差；正文未给出推理延迟/内存节省的实测数字，效率主张缺少直接量化。
- **客观性存疑点**：CIFAR-10 上 99.6% 的准确率对 VLM backbone 而言异常高，BIR 降低 79.5–88.1% 幅度极大，这些数字的合理性需结合附录与代码进一步核验；正文未充分解释为何剪除 16 个头能带来如此大幅提升。

## 6. 主要结论与发现

- **Zero-shot 下**：CIGMA 相对 Original 提升准确率 **7.6–24.8 个百分点**（平均 +18.6），BIR 降低 **79.5–88.1%**（平均 83.4%）；相对最强基线 MDP 提升 7.3–22.1 点，BIR 降低 80.0–87.9%。
- **Fine-tuned 下**：CIGMA(ft) 相对 Original(ft) 再提升 **4.7–22.9 点**，BIR 降低 41.7–86.0%；相对最强学习型基线 CHG 提升 5.4–20.0 点，BIR 降低 33.3–86.2%。
- **校准**：CIGMA 的 NLL/ECE 比所有基线好 **5–20 倍**。
- **基线表现**：TopV、ATP-LLaVA、DivPrune、EfficientLLaVA 常使 BIR 上升或精度下降；CoBalT、RAVL 在 fine-tuned regime 下甚至低于 Original(ft)，说明这些方法可能无意中放大虚假相关。
- **可解释性**：Grad-CAM 显示剪除虚假头后模型注意力从背景转向主物体；Brain MRI 案例中 CIGMA 纠正了基线假阴性并提高肿瘤类置信度、锐化病灶聚焦。
- **超参发现**：$K

$K$ 在 16 附近达到精度与 BIR 的最佳权衡：$K<16$ 时剪枝不足、虚假路径残留；$K=24\text{–}32$ 时精度开始回退，提示过度剪枝会移除承载任务语义的正常头。真阳性比例方面，10% 已能捕获大部分收益，40% 为稳健默认值，继续提高至 100% 时边际收益递减而掩码优化开销线性增长。

## 7. 局限与潜在问题

- **方法学局限**
  - **真阳性集的选择偏差**：分析仅基于模型自身判对的样本，剪枝后的行为在原始误判样本上未经验证；同时“真阳性”标签依赖数据集标注质量，若标注本身含背景偏差，CIGMA 可能把与标注共变的背景信号误判为“真实前景信号”。
  - **掩码质量的敏感性**：整个信息增益链条依赖自优化掩码的准确性；掩码分辨率为 32×32、二值化阈值 $\rho=0.35$ 均为人工设定，若前景物体较小或与背景颜色接近（如伪装场景），掩码可能失效，进而使 FIG/BIG 估计失真。
  - **JS 散度的对称性假设**：FIG 与 BIG 用同一 JS 度量，但“移除前景”和“移除背景”对预测分布的扰动机制不同，BIG 大并不必然等价于“虚假依赖”，也可能反映模型确实需要上下文（如场景分类、医学影像中的周边组织信息）。
  - **逐头消融的可扩展性**：对每个头逐一重算 BIG 需 $O(L\times H)$ 次前向传播，在 26B 规模模型上成本不可忽视；论文虽称“training-free”，但未量化该扫描开销，也未说明是否采用近似或批处理加速。
  - **剪枝的架构通用性**：方法在 ViT/LLaVA/InternVL 类架构上验证，对卷积网络、混合架构或 MoE 结构的适用性未讨论；跨层、跨模态（视觉 token 与文本 token）的注意力头交互也未建模，头级独立消融忽略了头间冗余与协同（多义性/multiplicity）。
  - **缺少效率实测**：论文主张“更小、更快”，但未报告剪枝前后的延迟、吞吐、显存占用等实测数字，效率收益只能间接推断。

- **实验层面的可质疑点**
  - CIFAR-10 上 99.6% 的准确率与 BIR 降低 80% 以上的幅度异常显著，需结合掩码可视化、失败案例与代码复现加以核验。
  - fine-tuned 设置下 CIGMA 以“后处理”方式施加于已微调 backbone，与端到端训练的 CoBalT/RAVL/CHG 在训练预算上不对等，比较的公平性有限。
  - 缺少与“随机剪除同数量头”“剪除 BIG 最低的头（反向选择）”的对照消融，因而难以排除“任意剪枝 16 个头即带来正则化收益”的替代解释。
  - Waterbirds、CelebA 的最差组结果置于附录，正文主结论主要基于标准数据集，而标准数据集的背景-标签相关性弱于专门的去偏基准，可能高估方法在真实分布偏移下的效果。

## 8. 主要贡献与创新点

1. **首次将因果干预与信息论度量结合到注意力头级别**：提出 FIG/BIG 两个互补反事实信息增益指标，把“模型是否依赖背景”这一定性判断转化为可计算、可排序的定量分数。
2. **训练无关的虚假子网定位与剪枝流程**：无需外部前景标注、无需重训练，仅通过掩码自优化 + 头级外科手术式消融即可定位并移除路由背景信号的注意力头，具备即插即用的工程价值。
3. **提出 BIR 指标**：为“背景影响比率”提供了 [0,1] 区间的直观度量，弥补了现有去偏文献缺乏统一、可比的背景依赖量化标准的空白。
4. **因果性优于相关性**：明确区分了“注意力可视化/梯度归因”等相关性证据与“干预后行为变化”的因果证据，方法学立场清晰。
5. **跨模型、跨任务、跨模态的验证**：覆盖 3 个不同规模 VLM、3 个自然图像数据集、2 个分布偏移基准与 1 个医学影像案例，并同时给出准确率、校准性与可解释性三类证据。

## 9. 对后续研究的启示

- **可扩展方向**：将头级因果扫描扩展到**层级别、神经元/MLP 级别、跨模态注意力（视觉-文本）级别**，构建更细粒度的“虚假电路（spurious circuit）”图谱。
- **效率优化**：用梯度近似、低秩探测或分组消融替代逐头全量重算，把 $O(L\times H)$ 的扫描成本降至可实用水平，并补充延迟/显存实测。
- **掩码学习的鲁棒化**：引入多掩码采样、不确定性估计或扩散先验，降低对单一掩码质量的依赖，尤其针对小目标与低对比度场景。
- **与端到端去偏方法结合**：把 CIGMA 分数作为正则项或课程信号嵌入微调过程，形成“先因果定位、再定向训练”的两阶段范式，可能比纯后处理剪枝更稳定。
- **理论深化**：为 BIG 与“虚假相关强度”建立形式化联系（例如在因果图框架下定义背景-标签的混杂路径），并分析头间冗余对因果归因的干扰（multiplicity 问题）。
- **评测规范**：建议社区在去偏研究中同时报告准确率、校准（ECE/NLL）与背景依赖（BIR 类指标），并强制提供随机剪枝对照与推理成本数字。

## 10. 总体评价

CIGMA 是一篇**方法学立意清晰、实验覆盖面较广**的工作：它抓住了 VLM 可靠性研究中的关键痛点——虚假背景依赖，并用“反事实编辑 + 信息论度量 + 因果消融”这一自洽链条给出了可操作的解决方案，BIR 指标的提出也具有独立的工具价值。其主要不足在于：算力与效率数据缺失、部分关键超参与掩码质量依赖人工设定、缺少随机剪枝等必要对照、以及 fine-tuned 比较的训练预算不对等。整体而言，论文的**因果归因视角与训练无关剪枝流程具有较高的参考价值**，但其中若干异常优异的数值（如 CIFAR-10 的 99.6% 与 BIR 降低逾 80%）与效率主张，仍需通过公开代码与独立复现加以确认后，才能作为稳健结论被广泛采纳。

（完）

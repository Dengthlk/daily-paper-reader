---
title: "Machine Mental Imagery: Empower Multimodal Reasoning with Latent Visual Tokens"
title_zh: 机器心理意象：用潜在视觉Token增强多模态推理
authors: "Yang, Zeyuan, Yu, Xueyang, Chen, Delin, Shen, Maohao, Gan, Chuang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Machine_Mental_Imagery_Empower_Multimodal_Reasoning_with_Latent_Visual_Tokens_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 潜在视觉Token增强VLM解码，实现交错跨模态推理
tldr: 该文针对视觉语言模型只能以文本解码、难以进行视觉想象式推理的问题，提出机器心理意象框架Mirage，在解码过程中引入潜在视觉Token与文本交错形成多模态轨迹，而无需生成显式图像，从而避免重图像生成预训练对推理能力的损害。实验表明该框架能提升需要视觉想象的多模态推理任务表现，为VLM内部跨模态信息融合与推理提供新路径。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 391, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 686, \"height\": 339}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 643, \"height\": 348}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 384, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 428, \"height\": 281}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 428, \"height\": 281}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 428, \"height\": 281}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 8, \"index\": 10, \"width\": 428, \"height\": 281}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 448, \"height\": 446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 448, \"height\": 446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 8, \"index\": 13, \"width\": 448, \"height\": 446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-yang-machine-mental-imagery-empower-multimodal-reasoning-with-latent-visual-tokens-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 8, \"index\": 14, \"width\": 448, \"height\": 446}]"
motivation: VLM文本解码迫使视觉推理被语言化，难以处理需要视觉想象的任务。
method: 提出Mirage，在解码中交错生成潜在视觉Token与文本，形成多模态推理轨迹。
result: 实验显示该方法在视觉想象类推理任务上优于纯文本解码，且无需显式图像生成。
conclusion: 表明潜在视觉Token可作为VLM内部跨模态信息载体，增强多模态推理。
---

## Abstract
Vision-language models (VLMs) excel at multimodal understanding, yet their text-only decoding forces them to verbalize visual reasoning, limiting performance on tasks that demand visual imagination. Recent attempts train VLMs to render explicit images, but the heavy image-generation pre-training often hinders the reasoning ability. Inspired by the way humans reason with mental imagery--the internal construction and manipulation of visual cues--we investigate whether VLMs can reason through interleaved multimodal trajectories without producing explicit images. To this end, we present a Machine Mental Imagery framework, dubbed as "Mirage", which augments VLM decoding with latent visual tokens alongside ordinary text. Concretely, whenever the model chooses to "think visually", it recasts its hidden states as next tokens, thereby continuing a multimodal trajectory without generating pixel-level images. Begin by supervising the latent tokens through distillation from ground-truth image embeddings, we then switch to text-only supervision to make the latent trajectory align tightly with the task objective. A subsequent reinforcement learning stage further enhances the multimodal reasoning capability. Experiments on diverse benchmarks demonstrate that \Model unlocks stronger multimodal reasoning without explicit image generation.

---

## 论文详细总结（自动生成）

# 论文中文结构化总结

## 1. 核心问题与整体含义（研究动机与背景）

- **核心问题**：视觉语言模型（VLM）擅长多模态理解，但其**纯文本解码**迫使模型把视觉推理“语言化”，因此在需要**视觉想象**的任务（空间推理、拼图、导航规划）上表现受限。
- **现有路线的矛盾**：近期工作试图训练 VLM 生成**显式像素级图像**（如 Chameleon、Anole、Aurora、MVoT），但大规模图像生成预训练会**损害推理能力**，且图像解码器难以生成与输入图像紧密相关的**交错轨迹**。
- **认知启发**：借鉴人类“心理意象”（mental imagery）理论：人类推理时并不调用照片级清晰图像，而是构建并操作**仅含任务关键信息的简化视觉线索**（如拼图轮廓、货架边缘）。
- **整体含义**：论文提出 **Mirage** 框架，让 VLM 直接在**潜在视觉嵌入空间**中推理，把紧凑的潜在视觉 token 与文本 token 交错，**无需任何外部图像解码器**即可形成多模态思维链，从而释放 VLM 被“语言化推理”所压抑的多模态推理潜能。

---

## 2. 论文提出的方法论

### 2.1 核心思想
- 在 VLM 解码过程中，当模型选择“视觉思考”（生成一个特殊 token）时，**把当前隐藏状态重新作为紧凑视觉嵌入**追加到上下文，跳过语言投影，继续自回归生成；从而形成“文本—潜在视觉—文本”交错的多模态推理轨迹。

### 2.2 数据合成（Sec. 3.1）
- 对每个输入 $x$（图像+文本）与标注答案 $y$，用**任务特定工具**生成一张“辅助图像” $I$：
  - VSP：在起始地图上用红色箭头画出正确路径，或生成智能体当前状态快照；
  - Jigsaw：将候选碎片与参考图拼接；
  - SAT：用微调后的 CogVideoX-5B 渲染与文本描述匹配的场景；
  - COMT：直接复用其已有的交错多模态推理轨迹。
- 再用大型推理 VLM $M$ 生成包含辅助图的推理链：$o = M(x, y, I) = o_{pre} \oplus I \oplus o_{post}$，构成训练数据 $\mathcal{D}=\{x^{(i)}, I^{(i)}, o^{(i)}, y^{(i)}\}$。

### 2.3 第一阶段：联合监督以锚定潜在 token（Sec. 3.2）
- 将辅助图像 $I$ 经 VLM 编码为 patch 级特征 $\{e_1,\dots,e_n\}$，再用**平均池化压缩**为 $k$ 个显著向量 $\{\hat e_1,\dots,\hat e_k\}$（即“心理意象”式摘要，仅保留任务关键视觉线索）。
- 训练目标同时包含：
  - **视觉对齐损失**：模型末层隐藏状态与目标潜在向量的余弦相似度
    $\mathcal{L}_{visual} = \ell_{cos}\big(\hat e_j,\; g_\theta(o_{pre}, \hat e_{1:j-1})\big)$
  - **文本交叉熵损失**：分别对 $o_{pre}$ 与（以 $\{\hat e_j\}$ 为条件的）$o_{post}$ 计算标准下一词预测损失
  - 总损失：$\mathcal{L}_1 = \mathcal{L}_{visual} + \gamma \mathcal{L}_{text}$（$\gamma=0.1$）
- 目的：让潜在 token 落在**视觉表征子空间**内，同时学会把它们自然地编织进文本推理。

### 2.4 第二阶段：仅文本监督 + 潜在松弛（Sec. 3.3）
- **移除余弦损失**，只保留文本交叉熵。
- 模型自回归地生成自己的潜在 token：$e_j = f_\theta(x, o_{pre}, e_{<j})$，这些自生成嵌入替代第一阶段的压缩图像向量，作为后续文本生成的先验。
- 因 $\{e_i\}$ 为连续向量且完全可微，文本损失梯度可**反向传播到潜在 token**，使其在已锚定的视觉子空间内自由调整以更好服务答案生成。
- 两阶段分工：第一阶段负责视觉锚定，第二阶段负责任务适配，二者缺一不可（消融实验验证）。

### 2.5 第三阶段：强化学习（Sec. 3.4）
- 采用 **GRPO**（组相对策略优化）：对每个查询采样多条响应，优化文本 token 概率并允许梯度流经潜在 token。
- 奖励设计（参考 LMM-R1）：
  - 准确率奖励 $r_{acc}$：最终答案正确为 1，否则为 0；
  - 格式奖励：思维过程位于 `<think>...</think>` 且答案为 `\boxed{}` 格式时给 0.1，否则 0。

### 2.6 实现配置
- 基座模型：Qwen2.5-VL 7B（默认）与 Qwen2.5-VL 3B；潜在 token 数 $k=4$；$\gamma=0.1$；随机种子 42。

---

## 3. 实验设计

### 3.1 数据集与 Benchmark
| 基准 | 测量能力 | 子任务 |
|---|---|---|
| **VSP** | 模拟迷宫导航中的空间规划 | Spatial Planning、Spatial Reasoning（Level 3–6） |
| **BLINK-Jigsaw** | 从不完整视觉输入推断全局结构与语义 | Jigsaw |
| **SAT** | 静态与动态空间关系 | Synthetic SAT、Real SAT、GoalAim、ObjM |
| **COMT-Geometry** | 数学几何中的形式化空间推理 | Geometry |

### 3.2 训练数据规模
- 每个任务采样 **1k 训练实例用于微调**、**1k 实例用于强化学习**。

### 3.3 对比方法
- **纯文本基线**：Zero-Shot、Direct SFT、CoT SFT、GRPO、CoT SFT + GRPO；
- **交错视觉推理模型**：Anole（统一生成模型）、MVoT（多模态可视化思维）、Aurora（隐式视觉输出）；
- **空间/数学专用模型**：ViGoRL、MindJourney、MINT-CoT、R1-VL；
- 为公平对比，MVoT 在**相同训练数据**上复现；基线报告 zero-shot 与微调设置中的**最佳结果**。

### 3.4 主要结果概览
- **VSP（7B）**：Ours(CoT) 在空间推理/规划上达 **0.87 / 0.58**，加 GRPO 后 **0.89 / 0.60**；对比 Anole 0.52/0.01、MVoT 0.61/0.11、Aurora 0.71/0.13。
- **Jigsaw & SAT（3B）**：Jigsaw 0.85、Synthetic SAT 0.85、Real SAT 0.93、GoalAim 0.89、ObjM 0.64，均优于 ViGoRL、MindJourney 等。
- **COMT**：Ours 达 **0.77**，高于 MINT-CoT 0.72 及各类 SFT/GRPO 基线。

---

## 4. 资源与算力

- **论文正文未明确报告** GPU 型号、数量、训练时长或总计算预算。
- 仅能从文中推断使用的模型组件：
  - 基座 VLM：Qwen2.5-VL **7B**（主实验）与 **3B**（迁移实验）；
  - 数据合成使用 **Qwen2.5-VL-32B** 生成推理链；
  - SAT 辅助图像由微调后的 **CogVideoX-5B** 生成；
  - RL 阶段使用 GRPO。
- **结论**：算力开销与训练成本无法从给定文本中量化评估，作者在附录 C.1 中的实现细节也未被本摘录包含。

---

## 5. 实验数量与充分性

- **实验组数（约）**：
  - 主实验：4 个基准（VSP 含 2 子任务，SAT 含 4 子任务，共约 9 个指标组）；
  - 模型规模迁移：3B 模型在 Jigsaw/SAT 上的验证；
  - 消融实验：① 两阶段设计的有效性（表 4）；② 潜在 token 数 $k \in \{2,4,6,8\}$ 与 $\gamma \in \{0.1,0.5,1.0\}$（表 5）；③ 辅助图像质量分析（图 4）；④ 潜在嵌入 t-SNE 可视化（图 5）；⑤ 多步潜在推理（两个辅助图像，附录 D.2）。
- **充分性评价**：
  - ✅ 覆盖空间推理、拼图、几何等多个任务类型；消融维度（阶段、超参、数据质量、表征行为）较全面。
  - ✅ 为公平对比，在相同数据

集上复现了 MVoT，并对基线报告 zero-shot 与微调设置中的最佳结果，从而在一定程度上降低了比较偏差。
  - ⚠️ 但实验仍存在若干可加强之处：
    - **训练规模有限**：每个任务仅使用 1k 微调样本与 1k RL 样本，虽符合“小数据适配”设定，但未展示数据规模扩展曲线，难以判断方法在更大数据下的上限。
    - **基准覆盖偏窄**：主要集中在空间推理、拼图、几何与合成空间关系任务，尚未覆盖真实世界机器人导航、视频时序规划、图表推理等更开放的多模态推理场景。
    - **统计稳健性不足**：正文未报告多次随机种子运行的均值/方差、置信区间或显著性检验；考虑到 RL 与数据合成均含随机性，单次结果可能高估稳定性。
    - **对比公平性仍有细节缺口**：虽然复现了 MVoT，但不同基线（Anole、Aurora、ViGoRL 等）的预训练数据、模型规模与推理预算并不完全一致；缺少在**相同算力/相同 token 预算**下的严格对照。
    - **可解释性与失败分析有限**：潜在 token 的 t-SNE 可视化只能说明表征聚类，不能直接解释每个潜在 token 对应何种视觉线索；缺少典型失败案例、潜在 token 坍缩或漂移的分析。
    - **消融维度可再扩展**：已有阶段、$k$、$\gamma$、辅助图像质量与多步潜在推理消融，但未系统分析潜在 token 插入位置、RL 奖励权重、不同基座模型家族、不同压缩池化策略等的影响。

- **总体判断**：实验设计在“多任务验证 + 关键消融 + 公平复现”方面较为扎实，足以支撑核心主张；但若以顶会强证据标准衡量，仍需补充统计显著性、算力对齐比较、失败案例与更大规模/更真实场景的验证。

---

## 6. 论文贡献、意义与局限

### 6.1 主要贡献
- **概念贡献**：将认知科学中的“心理意象”操作化为 VLM 解码过程中的**紧凑潜在视觉 token**，把多模态思维链从“像素级图像生成”推进到“潜在空间视觉思考”。
- **方法贡献**：提出三阶段训练范式——① 联合监督锚定潜在 token 到视觉表征子空间；② 仅文本监督下的潜在松弛与任务适配；③ GRPO 强化学习优化最终答案；全程**无需外部图像解码器**。
- **数据贡献**：为 VSP、Jigsaw、SAT、COMT 等任务构造了带辅助图像的交错多模态推理链，并给出可复用的合成流程。
- **实证贡献**：在多个空间推理与几何基准上显著优于纯文本 CoT、显式图像生成式交错推理模型及专用空间推理模型，且验证了 3B 规模模型上的可迁移性。

### 6.2 意义
- 为“VLM 是否必须生成像素才能进行视觉推理”提供了否定性证据：**任务关键视觉信息可以以低维潜在嵌入形式参与自回归推理**。
- 为多模态推理模型提供了一条更轻量的交错推理路线：避免图像解码器带来的高延迟与生成误差，同时保留“视觉思考”的收益。
- 两阶段“先锚定、后松弛”的设计对其他连续潜在模态（如音频、动作、3D 特征）接入自回归模型具有方法论借鉴意义。

### 6.3 局限
- **潜在 token 的语义可解释性弱**：模型学到的潜在嵌入未必对应人类可理解的“简化视觉线索”，其“心理意象”类比更多是功能层面的。
- **依赖任务特定辅助图像合成**：第一阶段需要为每个任务设计工具生成辅助图像，限制了方法对全新任务的零样本迁移。
- **潜在 token 数量与压缩策略固定**：默认 $k=4$ 的平均池化压缩可能丢失细粒度空间信息，对高分辨率或密集空间任务未必足够。
- **RL 奖励较简单**：仅使用答案正确性与格式奖励，未直接约束潜在推理过程的质量，可能诱发“答案导向但推理不可靠”的行为。
- **算力与训练成本未量化**：缺少 GPU 型号、训练时长与能耗报告，影响可复现性与成本评估。

---

## 7. 可复现性与开放问题

- **可复现性**：论文给出了基座模型（Qwen2.5-VL 7B/3B）、$k=4$、$\gamma=0.1$、随机种子 42 等关键配置，并描述了数据合成与三阶段流程；但辅助图像生成工具、RL 超参、训练轮数、硬件环境等细节需依赖附录或代码发布才能完全复现。
- **开放问题**：
  1. 潜在视觉 token 是否能与文本 token 共享统一词表式离散化，从而兼顾可解释性与生成效率？
  2. 如何自动生成高质量辅助图像，减少对任务特定工具的依赖？
  3. 潜在推理步数能否自适应增加，并在多步视觉规划中保持稳定？
  4. 如何设计过程级奖励，使 RL 不仅优化最终答案，也优化潜在视觉推理轨迹？
  5. 该方法能否扩展到视频、3D 场景与具身智能中的长时序视觉规划？

---

## 8. 一句话结论

Mirage 通过“潜在视觉 token + 三阶段训练”让 VLM 在无需图像解码器的情况下进行紧凑的视觉化推理，在多个空间与几何任务上取得显著提升，证明了**潜在空间心理意象式推理**是多模态思维链的一条有效且轻量的替代路线；但其任务特定数据合成依赖、可解释性与算力报告不足，仍是后续工作需要补强的方向。

（完）

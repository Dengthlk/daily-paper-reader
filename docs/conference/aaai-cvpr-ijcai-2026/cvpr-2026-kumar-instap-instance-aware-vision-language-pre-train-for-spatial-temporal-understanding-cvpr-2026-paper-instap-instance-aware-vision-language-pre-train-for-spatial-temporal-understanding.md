---
title: "InstAP: Instance-Aware Vision-Language Pre-Train for Spatial-Temporal Understanding"
title_zh: InstAP：面向时空理解的实例感知视觉-语言预训练
authors: "Kumar, Ashutosh, Saini, Rajat, Pan, Jingjing, Erdogan, Mustafa, Zhang, Mingfang, Le Dem, Betty, Kobori, Norimasa, Kong, Quan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Kumar_InstAP_Instance-Aware_Vision-Language_Pre-Train_for_Spatial-Temporal_Understanding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 4.0
evidence: 实例级对比对齐将文本指称落到区域，提升细粒度视觉理解
tldr: 该文针对现有视觉-语言预训练仅依赖全局监督、难以支撑实例级细粒度推理的问题，提出实例感知预训练框架InstAP。该框架在全局图文对齐之外，将文本指称与具体时空区域绑定，联合优化实例级对比对齐，并配套构建含200万图像与5万视频的InstVL双粒度标注数据集。实验显示其在实例级检索与细粒度定位任务上显著优于现有预训练模型，为细粒度视觉感知提供了数据与方法基础。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 5333, \"height\": 2338}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 5003, \"height\": 2910}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 3723, \"height\": 1446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 4327, \"height\": 2648}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 1581, \"height\": 1719}]"
motivation: 现有视觉-语言预训练仅有全局监督，难以进行实例级细粒度推理。
method: 提出InstAP，联合全局图文对齐与区域接地实例级对比对齐，并构建InstVL双粒度标注数据集。
result: 在实例级检索与定位基准上显著超越现有视觉-语言预训练模型。
conclusion: 证明实例级接地监督是提升细粒度视觉理解的有效预训练范式。
---

## Abstract
Current vision-language pre-training (VLP) paradigms excel at global scene understanding but struggle with instance-level reasoning due to global-only supervision. We introduce InstAP, an Instance-Aware Pre-training framework that jointly optimizes global vision-text alignment and fine-grained, instance-level contrastive alignment by grounding textual mentions to specific spatial-temporal regions. To support this, we present InstVL, a large-scale dataset (2 million images, 50,000 videos) with dual-granularity annotations: holistic scene captions and dense, grounded instance descriptions. On the InstVL benchmark, InstAP substantially outperforms existing VLP models on instance-level retrieval, and also surpasses a strong VLP baseline trained on the exact same data corpus, isolating the benefit of our instance-aware objective. Moreover, instance-centric pre-training improves global understanding: InstAP achieves competitive zero-shot performance on multiple video benchmarks, including MSR-VTT and DiDeMo. Qualitative visualizations further show that InstAP localizes textual mentions to the correct instances, while global-only models exhibit more diffuse, scene-level attention.

---

## 论文详细总结（自动生成）

# InstAP: Instance-Aware Vision-Language Pre-Train for Spatial-Temporal Understanding

## 1. 核心问题与研究动机

- **背景**：当前视觉-语言预训练（VLP）范式（如 CLIP、VideoCLIP、UMT、VideoPrism 等）以**整段视频/整幅图像与整句文本的全局对齐**为主，擅长全局场景理解，但对**实例级语义**（哪个文本短语对应哪个物体/轨迹）缺乏辨别能力。
- **问题**：给定“一个孩子扔红球，狗跳起来”这样的 caption，全局训练模型只能把握整体事件，却无法定位“球”或“狗”对应的视觉区域。这限制了下游的细粒度检索、时空 grounding、对象中心问答等任务。
- **成因**：
  - 数据层面：大规模视频-文本数据集多为高层描述，缺少 grounded 实例标注；现有带轨迹的数据集（如 VidOR、ActivityNet-Entities、自动驾驶数据集）或为闭词表结构谓词、或仅单帧 grounding、或领域受限、或语言模板化。
  - 目标函数层面：主流预训练目标只奖励整体对齐，对实例细节无激励。
  - 现有补救方案（后接检测器、附加实例分割头）把实例信号当作**辅助特征**而非核心表征学习的一部分，会继承检测器误差。
- **整体含义**：本文主张**实例级理解应成为预训练表征的核心属性**，而不是事后附加的辅助任务，并同时提供数据集与训练范式两方面支撑。

## 2. 方法论

### 2.1 InstVL 数据集（双粒度标注）

- 规模：**200 万图像 + 5 万视频片段**。
- 每个样本含：(1) 一句 holistic 场景 caption；(2) 若干实例级标注，每个实例配一段自由形式句子描述其外观、属性或动作。
- 实例定义：图像为 **2D 边界框**；视频为**时序边界框轨迹**（temporally-consistent instance ID）。
- **数据构建流水线**：
  - 图像来自 LAION-400M；视频来自 HDVILA 处理后的片段；零样本测试集专用 **COYO** 图像（与训练源无重叠）。
  - 视频先经 **AutoShot** 做镜头切分。
  - 用 **GroundingDINO**（开放词表检测）+ **SAM2**（实例跟踪）生成时空 grounding。
  - 将区域/轨迹加框提示送入大型视觉-语言模型（GPT-4o），同时生成全局 caption 与细粒度实例描述。
  - 流水线经过**多轮人工检查**以精炼提示词、保证标注质量。
- **InstVL 测试套件**（5 个互斥子集）：InstVL-1K(img)、InstVL-10K(img)、InstVL-1K(img-zero)、InstVL-10K(img-zero)、InstVL-1K(video)。其中 zero-shot 子集来自 COYO，制造分布偏移以验证泛化。

### 2.2 阶段一：自监督掩码视频建模（教师-学生框架）

- 采用**高层特征回归**而非像素重建，避免低层目标与语言对齐目标冲突，且无需重型解码器、省显存。
- 流程：
  - 视频切成 T 帧，每帧 N 个 patch，token 序列长度 L = TN。
  - 冻结 ViT 教师 g 处理全部 token，取自注意力图，按 token 平均注意力得分排序。
  - 以掩码率 ω 遮蔽得分最低的 ωL 个 token（注意力引导掩码）。
  - 学生视频 Transformer f_ω 仅接收**可见 token**，对可见位置回归教师在全上下文下的特征（带 LayerNorm 归一化的 L2 损失，式 1）。
- 学生移除 class token，所有 patch token 在**空间与时间上联合注意力**，保留教师空间语义的同时获得显式时空推理能力。
- 视觉编码器用 ViT-L，**从零训练但由冻结的原始 CLIP-ViT-L 教师引导**；作者发现原始 CLIP 教师优于 OpenCLIP 变体（即使后者分辨率更高，如 378×378）。

### 2.3 阶段二：实例感知的全局-局部时空对齐

- 视觉编码器输出 token 序列并池化为视频向量；文本编码器（BERT）输出 token 与 [CLS] 向量；线性投影到共享空间。
- **全局对齐损失**（式 2–4）：
  - `L_VTC`：双向视频-文本对比损失（可学习温度 ε）。
  - `L_VTM`：融合 Transformer（BERT encoder）+ 匹配头，对融合 [CLS] 做二分类 BCE，含难负样本。
  - `L_MLM`：在融合 Transformer 上做掩码语言建模。
- **实例感知对齐损失**（式 5–10）：
  - 对每个实例框取 crop C_{i,k}，经视频编码器得到 patch token 与池化 crop 向量。
  - **交叉注意力** `Z_{i,k} = XAttn(C_{i,k}, V_i)`：把 crop token 与全场景特征对齐，注入全局上下文；池化并投影得到实例视觉嵌入 z̃。
  - 实例文本经文本编码器得句子嵌入 s̃。
  - `L^inst_VTC`：实例级对比损失，**使用独立可学习温度**，并**屏蔽同一视频/图像内来自其它实例的负样本**（权重 ϑ=0），以缓解同源 caption 语义重叠导致的假负例；跨样本仍作为负例。
  - `L^inst_VTM`：共享融合 Transformer 与匹配头，编码原始池化 crop 嵌入与实例 caption，训练接受正对、拒绝难负。
  - `L^inst_MLM`：给定交叉注意力视觉上下文 Z_{i,k} 恢复被遮蔽的实例描述词。
- **总损失**：`L = L_rec + L_global + L_inst`，各分量有独立权重（实例损失权重 ϖ_inst = 0.1）。
- **工程细节**：InstVL caption 常超 tokenizer 长度，每 epoch 随机采样一句，跨 epoch 轮换，保证最终覆盖全部描述。

## 3. 实验设计

- **训练语料**：阶段一为 K710（0.6M，Kinetics-400/600/700 合并，约 15% 视频因下架缺失）+ 分段 HDVILA（0.45M）+ WebVid（0.45M）；阶段二为 CC3M、CC12M、SBU、Visual Genome、COCO、ShareGPT4V + 5M WebVid + InstVL（2M 图像 / 50K 视频），共 15 epochs。采样 16 帧、224×224，静图视作单帧视频。
- **Benchmark**：
  - InstVL 测试套件（实例级与全局级检索，T2V/V2T R@1）；
  - 零样本文本-视频检索：MSR-VTT、DiDeMo、MSVD、LSMDC、ActivityNet；
  - 视觉 grounding：在 InstVL-1K 上加 3 层 MLP 框回归头，用 L1 + GIoU 微调，报告 IoU@{50,70,90}。
- **对比方法**：VideoPrism、CLIP4Clip、CoCa、ViCLIP、OpenCLIP、CLIP-ViP、MCQ、SigLIP、UMT-L；并额外设置 **UMT-L(InstVL; g)** 与 **UMT-L(InstVL; g+i)** 两个基线——使用与 InstAP **完全相同的训练语料**，分别只用全局 caption 或把全部 caption 当全局描述，用于隔离“数据红利”与“目标函数红利”。实例任务对比时，基线均输入裁剪区域/轨迹（作者称其效果优于全帧输入）。

## 4. 资源与算力

- **阶段一（掩码视频建模）**：320 块 NVIDIA **H100**，800 epochs，8 帧 224×224，batch size 64，AdamW，lr 1.5e-4，80% 掩码率。
- **阶段二（实例感知对齐）**：200 块 NVIDIA **B200**（每卡 180 GB 显存），15 epochs，AdamW + cosine 调度。
- 论文未给出具体训练时长（小时/天），只给出 GPU 数量与 epoch 数；整体算力门槛极高（合计数百块高端 GPU）。

## 5. 实验数量与充分性

- **主要实验组数**：
  - Table 1：InstVL 五个子集 × 实例/全局 × T2V/V2T，13 个方法横向对比（含 2 个同数据基线）。
  - Table 2：5 个零样本检索 benchmark × 18 个方法。
  - Table 3：3 个子集 × 3 个 IoU 阈值，对比 UMT-L。
  - Table 4：是否加入 `L_inst` 的对照，覆盖 5 个指标族。
  - Table 5：5 行累积消融（基线 → 实例温度 → 实例损失加权 → caption 子采样 → 实例轨迹数据）。
  - 定性可视化 2 组（梯度加权激活图、检索样例）；1,500 例实例检索错误的人工归类分析。
  - 帧数采样 4/8/16/24/32 的探索性实验（仅文字陈述，未列表）。
- **充分性评价**：
  - **优点**：同语料对照实验（g / g+i）设计严谨，能有效排除“只是数据变多”的解释；zero-shot 子集刻意用不同源（COYO vs LAION）制造分布偏移，考察泛化而非记忆；同时评估实例级与全局级指标，避免“细粒度提升以全局退化为代价”的质疑。
  - **不足**：消融粒度偏粗——每个组件只做一次累加式增量，缺少温度、权重 ϖ_inst、掩码率、帧数、模型规模、数据规模的系统性扫描（帧数扫描只给结论不给数值）；缺少与“后接检测器”类方法的直接对比；表 1 中不同方法所用预训练数据规模差异巨大（如 VideoPrism、OpenCLIP 与 InstAP 语料不可比），公平性主要依赖 UMT-L 同语料基线来保证，其余横向比较的“SOTA”宣称需谨慎解读；grounding 评估需微调回归头，属弱监督迁移评估。

## 6. 主要结论与发现

- **实例级能力大幅提升**：InstVL-1K(video) 实例检索 T2V R@1 达 **60.63**，显著超越所有对比模型；InstVL-10K(img) 实例检索 44.05 vs 同数据 UMT-L(g+i) 34.83。
- **增益来自范式而非数据**：在完全相同的训练语料下，InstAP 显著优于 UMT-L(g) 与 UMT-L(g+i)，证明实例感知对齐目标本身是收益来源。
- **实例级预训练反而强化全局理解**：InstAP 在全局指标上同样最优（InstVL-1K(video) global 94.50/95.50；InstVL-1K(img) global 99.20/99.10）。
- **零样本泛化强**：MSR-VTT **41.1** R@1、DiDeMo **54.0** R@1 达新 SOTA；而 UMT-L 在 InstVL 上朴素微调反而相对原始 UMT-L **退化**（任务干扰/域偏移），InstAP 不仅避免退化还实现超越。
- **定位精度显著提升**：视频 split 的 IoU@90 从 14.44 → **25.13**，说明预训练目标确实把精确时空坐标编码进视觉特征。
- **消融结论**：
  - 加入 `L_inst` 使 InstVL-1K(video) 实例平均召回 57.71 → 75.32（+17.61），img-zero 49.98 → 63.94（+13.96），且全局指标同步提升（91.55 → 97.03）。
  - 可学习实例温度贡献 +8.09（InstVL-1K(img)）；实例损失加权（ϖ_inst=0.1）带来一致增益（平衡稀疏实例数据与大规模混合训练）；caption 子采样作为长描述正则化有效；**50K 视频轨迹数据是最大单项增益（+16.35）**，说明显式时序轨迹预训练对时空理解至关重要。
- **定性结论**：梯度激活图显示 InstAP

更能聚焦于与实例描述语义匹配的区域，而非整帧平均激活；检索样例显示 InstAP 能在细粒度描述（如“穿蓝外套的人”“金属质感的杯子”）与对应区域之间建立正确对应，且同源干扰实例的误检明显减少。

- **错误分析（1,500 例人工归类）**：实例检索失败主要集中在三类情形——(1) 语义高度相似的同类实例混淆（同一视频内多个外观近似对象）；(2) 小尺度/遮挡目标，检测与跟踪阶段即已丢失实例；(3) 描述本身偏动作或关系性（如“正在被追赶的人”），单帧区域外观信息不足以支撑判别。第一类说明屏蔽同源负例虽有效但仍未根治，第二类把部分上限归因于上游 grounding 流水线质量，第三类则指向“实例-关系”联合建模的空白。
- **帧数采样**：作者称 16 帧在精度与算力之间取得较好折中，更多帧（24/32）带来边际收益递减，但未给出具体数值表格，结论的证据强度有限。

## 7. 局限性与批判性评价

- **数据构建的循环依赖**：InstVL 的实例框/轨迹由 GroundingDINO + SAM2 生成，描述由 GPT-4o 生成，模型在“检测器—跟踪器—LLM”的合成标注上做预训练。这意味着 InstAP 的能力上限部分被上游模型的知识边界锁定，且评测集与训练集共享同一标注流水线（zero-shot 子集只换了图像来源 COYO，**未换标注生成器**），因此“零样本”更接近“跨数据分布”而非“跨标注范式”的泛化。测试集上的高绝对值（如 99.20 的全局 R@1）存在与合成标注风格高度一致所致的乐观偏差风险。
- **评测协议的可比性问题**：Table 1 中多数对比方法（VideoPrism、OpenCLIP、SigLIP 等）并未在实例级任务上训练过，把它们直接用于实例检索的公平性存疑；作者以“输入裁剪区域/轨迹”作为补救，但这实质上改变了输入分布，与 InstAP 的全场景 + 交叉注意力机制并非等价比较。真正有说服力的对照只有 UMT-L(g) / UMT-L(g+i) 两个同语料基线。
- **算力不可复现性**：320×H100 + 200×B200 的训练规模远超一般学术机构可承受范围，论文未报告训练时长、也未给出小模型（如 ViT-B/Base）上的可迁移性验证，因此“实例感知目标在中等算力下是否依然有效”这一问题未被回答，方法的实际采纳门槛很高。
- **消融的非正交性**：Table 5 采用累加式增量，各组件之间存在耦合（例如实例温度与屏蔽同源负例都作用于对比损失的梯度分布），无法严格区分各自贡献；关键超参（ϖ_inst、掩码率 ω、温度初值）缺少敏感性分析。
- **掩码策略的潜在偏差**：注意力引导掩码选择“教师注意力得分最低”的 token 遮蔽，等价于假设低注意力区域信息冗余。但在实例级任务中，小目标恰恰可能获得低注意力分数而被系统性遮蔽，与实例感知目标存在潜在冲突；论文未分析这一交互。
- **阶段一的教师选择结论泛化性弱**：仅报告“原始 CLIP-ViT-L 优于 OpenCLIP 变体”，未给出定量证据与可能解释（分辨率、训练数据、注意力图质量差异），更像经验性选择。
- **视频与图像的不对称**：视频轨迹数据仅 50K，远小于 2M 图像实例，视频侧结论（如 IoU@90 提升）建立在小规模、单一领域片段（HDVILA）之上，跨域视频泛化证据不足。

## 8. 学术贡献与启示

- **概念层面**：明确把“实例级语义”从**下游辅助任务**提升为**预训练表征的核心属性**，并论证了实例级对齐与全局对齐并非零和关系（实例损失同时抬升全局指标），这对“细粒度会损害全局语义”的常见担忧给出了反例。
- **数据层面**：InstVL 提供了首个同时具备（图像 2D 框 + 视频时空轨迹）× 自由形式自然语言描述的百万级双粒度数据集，且公开了可复现的“开放词表检测 + 跟踪 + 多模态 LLM 描述”合成流水线，对后续数据构建有直接借鉴价值。
- **方法层面**：实例 crop 与全场景特征之间的**交叉注意力注入全局上下文**是关键设计——它使局部实例表征不再是孤立裁剪的“无上下文补丁”，从而解释了为何实例级监督能反向增强全局理解；同源负例屏蔽与独立温度是针对“一图多句”数据特性的实用技巧。
- **训练范式层面**：阶段一自监督掩码建模与阶段二语言对齐的解耦（且用特征回归而非像素重建）避免了重建目标与语义目标的梯度冲突，是一条值得复用的两阶段配方。
- **评测层面**：InstVL 测试套件把实例级与全局级、T2V 与 V2T、域内与跨源四象限同时纳入，为后续工作提供了比单一检索指标更完整的评估框架。

## 9. 总体判断

InstAP 在问题提出、数据构建、训练目标与实验对照四个环节均具备较高完整度，其中“同语料基线 + 双粒度指标 + 跨源 zero-shot”的实验设计尤其严谨，是本文最扎实的部分。核心结论——实例感知对齐目标本身（而非数据增量）带来实例级与全局级的双重收益，以及显式时空轨迹数据对时空理解的关键作用——具有较强说服力。主要保留意见在于合成标注带来的评测乐观偏差、缺乏中等算力/小模型验证、以及超参消融偏粗；因此其“SOTA”定位应理解为**在自身定义的数据与协议下的领先**，跨范式的普适优势仍需独立复现与更严格的外部评测来确认。

（完）

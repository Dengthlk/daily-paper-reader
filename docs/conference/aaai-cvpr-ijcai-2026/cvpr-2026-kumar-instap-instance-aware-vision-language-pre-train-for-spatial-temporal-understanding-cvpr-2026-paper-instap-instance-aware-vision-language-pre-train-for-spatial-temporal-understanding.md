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
score: 6.0
evidence: 基于区域 grounding 的实例级对比对齐，提升细粒度局部视觉感知而非仅全局场景理解
tldr: 现有视觉语言预训练范式擅长全局场景理解，但受限于全局监督，在实例级推理上表现不佳。本文提出实例感知预训练框架 InstAP，在全局图文对齐之外联合优化细粒度实例级对比对齐，将文本提及 grounding 到具体时空区域，并构建含 200 万图像与 5 万视频的双粒度数据集 InstVL。实验表明 InstAP 在实例级检索上显著优于现有模型，提升了细粒度视觉理解能力。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 5333, \"height\": 2338}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 5003, \"height\": 2910}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 3723, \"height\": 1446}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 8, \"index\": 4, \"width\": 4327, \"height\": 2648}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-kumar-instap-instance-aware-vision-language-pre-train-for-spatial-temporal-understanding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 1581, \"height\": 1719}]"
motivation: 现有视觉语言预训练依赖全局监督，擅长场景级理解但在实例级推理上表现不足。
method: 提出实例感知预训练框架 InstAP，联合全局图文对齐与基于时空区域 grounding 的实例级对比对齐，并构建 InstVL 数据集。
result: 在 InstVL 基准上，InstAP 在实例级检索上大幅优于现有 VLP 模型。
conclusion: 为细粒度实例级视觉语言理解提供了新的预训练范式与数据基础。
---

## Abstract
Current vision-language pre-training (VLP) paradigms excel at global scene understanding but struggle with instance-level reasoning due to global-only supervision. We introduce InstAP, an Instance-Aware Pre-training framework that jointly optimizes global vision-text alignment and fine-grained, instance-level contrastive alignment by grounding textual mentions to specific spatial-temporal regions. To support this, we present InstVL, a large-scale dataset (2 million images, 50,000 videos) with dual-granularity annotations: holistic scene captions and dense, grounded instance descriptions. On the InstVL benchmark, InstAP substantially outperforms existing VLP models on instance-level retrieval, and also surpasses a strong VLP baseline trained on the exact same data corpus, isolating the benefit of our instance-aware objective. Moreover, instance-centric pre-training improves global understanding: InstAP achieves competitive zero-shot performance on multiple video benchmarks, including MSR-VTT and DiDeMo. Qualitative visualizations further show that InstAP localizes textual mentions to the correct instances, while global-only models exhibit more diffuse, scene-level attention.

---

## 论文详细总结（自动生成）

# InstAP 论文详细中文总结

## 1. 核心问题与研究动机

- **背景**：当前视觉-语言预训练（VLP）范式（如 CLIP 及其视频扩展）依赖“整段视频—整句描述”的全局对比学习，擅长场景级理解，但对**实例级推理**能力不足。
- **核心问题**：仅靠全局监督时，模型难以将文本中提及的具体实体（如“红色球”“狗”）定位到对应视觉区域或时空轨迹；现有补救方案（后接目标检测器、附加实例分割头、区域-短语挖掘）多为“外挂式”辅助信号，未将实例感知嵌入核心表示学习，且会继承检测器误差。
- **数据瓶颈**：大规模视频-文本数据普遍只提供高层描述，缺少带空间/时空 grounding 的实例级标注；现有带轨迹的数据集（如自动驾驶、VidOR）或领域受限、或仅用模板化/封闭词汇语言，缺乏自由形式句子。
- **整体含义**：作者主张实例级理解应是编码器的**核心属性**而非辅助任务，并提出 InstAP 框架与 InstVL 数据集，将实例感知直接融入大规模预训练。

## 2. 方法论

### 2.1 InstVL 数据集构建

- **规模**：200 万图像 + 5 万视频片段；图像训练集取自 LAION-400M，视频取自 HDVILA 处理片段；零样本测试图像取自 COYO，以保证与训练无重叠。
- **双粒度标注**：
  - **全局场景描述**：整段场景/视频的高层 caption；
  - **实例级描述**：图像为 2D 边界框，视频为逐帧边界框构成的时空轨迹，每条实例配有自由形式句子描述其外观/属性/动作。
- **流水线**：AutoShot 做场景分割 → GroundingDINO 开放词汇检测 + SAM2 实例跟踪 → 将区域/轨迹与边界框提示送入大型视觉语言模型（GPT-4o 类）生成双粒度文本 → 多轮人工检查优化提示与质量。
- **测试套件**：InstVL-1K(img)、InstVL-10K(img)、InstVL-1K(img-zero)、InstVL-10K(img-zero)、InstVL-1K(video)；其中 img-zero 来自 COYO，引入分布偏移以检验泛化性。

### 2.2 两阶段训练流程

**阶段一：自监督掩码视频建模（教师-学生框架）**

- 冻结 ViT 教师（CLIP-ViT-L）处理全部 token，得到自注意力图；按每 token 被注意力平均得分排序，遮蔽得分最低的 $\omega L$ 个 token（注意力引导掩码，比例 80%）。
- 学生视频 Transformer 仅接收可见 token，输出隐藏向量；损失为可见 token 上学生与教师特征的归一化回归（feature regression，而非像素重建），避免低层重建目标与高层语言对齐冲突，且更省显存。
- 移除 [CLS] token，所有 patch token 在空间与时间上联合注意力，保留教师空间语义并支持时空推理。
- 阶段一在 K710、HDVILA、WebVid 视频上预训练 800 epochs，选 Kinetics-400 上 Top-1 最高的检查点（87.84% top-1）作为阶段二初始化。

**阶段二：实例感知全局-局部时空对齐学习**

- 视觉编码器输出 token 序列与池化向量，文本编码器（BERT）输出 token 与 [CLS] 向量，经线性投影映射到共享空间。
- **全局对齐损失**：
  - $\mathcal{L}_{VTC}$：双向视频-文本对比损失（带可学习温度）；
  - $\mathcal{L}_{VTM}$：融合 Transformer 处理视觉+文本 token，匹配头输出二分类 logits，BCE 损失；
  - $\mathcal{L}_{MLM}$：对 caption 随机遮蔽 token，由融合 Transformer 恢复。
- **实例级对齐损失**：
  - 每个实例的 crop 经视频编码器得到 patch token 与池化嵌入，再通过**交叉注意力**（crop tokens 作 Query，全场景特征作 Key/Value）注入全局上下文，得到实例感知嵌入 $Z_{i,k}$，池化并投影；
  - $\mathcal{L}^{inst}_{VTC}$：实例 crop 与所有实例 caption 做对比学习，但对**同一视频/图像内的非匹配 caption 置零权重**，以避免同一场景多实例描述重叠导致的假阴性；
  - $\mathcal{L}^{inst}_{VTM}$：复用共享融合 Transformer 与匹配头做实例级匹配；
  - $\mathcal{L}^{inst}_{MLM}$：给定交叉注意力后的实例视觉上下文恢复被遮蔽的实例 caption token。
- **总损失**：$\mathcal{L} = \mathcal{L}_{rec} + \mathcal{L}_{global} + \mathcal{L}_{inst}$，各分量有独立权重系数。

## 3. 实验设计

- **数据集/场景**：
  - 主评测：InstVL-1K/10K（图像）、InstVL-1K/10K（img-zero）、InstVL-1K（video），分 instance 与 global 两种划分，报告 T2V/V2T R@1；
  - 零样本文到视频检索：MSR-VTT、DiDeMo、MSVD、LSMDC、ActivityNet；
  - 视觉 grounding：在 InstVL-1K 各划分上接 3 层 MLP 框回归头，用 L1+GIoU 微调，报告 IoU@{50,70,90}。
- **对比方法**：VideoPrism、CLIP4Clip、CoCa、ViCLIP、OpenCLIP、CLIP-ViP、MCQ、SigLIP、UMT-L，以及**两个同语料对照基线** UMT-L(InstVL; g)（仅全局 caption）和 UMT-L(InstVL; g+i)（所有 caption 当全局用），用于隔离框架贡献与数据规模贡献。
- **公平性处理**：实例级任务上基线使用裁剪区域/轨迹输入（文中说明这比全帧更强）；所有同语料基线共享相同训练语料。
- **消融实验**：
  - 表 4：$\mathcal{L}_{rec}+\mathcal{L}_{global}$ vs. 加入 $\mathcal{L}_{inst}$；
  - 表 5：基线 → +实例温度 → +加权实例损失 → +caption 子采样 → +50K 视频轨迹数据；
  - 另有采样帧数实验（4/8/16/24/32 帧，16 帧最佳）和 caption 采样策略分析。
- **定性/错误分析**：梯度加权激活图可视化、实例检索对比图、1,500 个实例检索错误归因。

## 4. 资源与算力

- **阶段一（掩码视频建模）**：320 块 NVIDIA H100 GPU，800 epochs，8 帧 224×224 片段，batch size 64，学习率 1.5×10⁻⁴，AdamW。
- **阶段二（实例感知对齐）**：200 块 NVIDIA B200 GPU（每块 180 GB 显存），15 epochs，16 帧 224×224，AdamW + 余弦调度。
- 文中明确给出两阶段 GPU 型号与数量；训练时长未以小时/天数明确说明，但给出了 epoch 数。

## 5. 实验数量与充分性

- **实验规模**：主对比表覆盖 3 大测试划分（图像/零样本图像/视频）× 2 粒度 × 2 检索方向；零样本检索覆盖 5 个标准视频基准；grounding 覆盖 3 个划分 × 3 个 IoU 阈值；2 组消融表（共约 6 个消融变体）；另有帧数采样实验与 1,500 例错误分析。
- **充分性评价**：整体较为充分，覆盖检索、grounding、零样本泛化、定性可视化与错误分析多个维度。
- **客观/公平性**：亮点是设置了**同语料对照基线**（UMT-L g / g+i），能有效区分“数据红利”与“方法红利”；基线在实例任务上使用裁剪输入以适配任务，处理方式合理；零样本划分用 COYO 避免训练分布记忆。但对比方法多为较早期模型，与最新视频基础模型的横向比较略显不足；部分基线（如 ActivityNet 上 CLIP4Clip）结果缺失。

## 6. 主要结论与发现

- **实例级检索大幅领先**：InstAP 在所有 InstVL 划分上同时超越全局与实例指标；在 InstVL-1K(video) 实例检索达 60.63 T2V R@1，显著高于 UMT-L(InstVL; g+i) 的 40.38。
- **增益源于框架而非数据**：在完全相同语料下，InstAP 在 InstVL-10K(img) 实例检索为 44.05 vs. UMT-L(g+i) 的 34.83，直接证明实例感知对齐目标的有效性。
- **实例预训练反哺全局理解**：零样本检索在 MSR-VTT 达 41.1 R@1、DiDeMo 达 54.0 R@1，刷新 SOTA；而 UMT-L 在 InstVL 上朴素微调后反而退化，InstAP 不仅避免退化还超越原 UMT-L。
- **grounding 能力显著增强**：视频划分 IoU@90 从 14.44 提升至 25.13。
- **$\mathcal{L}_{inst}$ 是细粒度关键**：加入后 InstVL-1K(video) 实例平均召回从 57.71 升至 75.32（+17.61），同时全局基准也同步提升（如 DiDeMo 65.98→70.01）。
- **消融发现**：可学习实例温度、实例损失加权（$\omega_{inst}=0.1$）、caption 子采样、视频轨迹数据依次带来增益，其中 50K 视频轨迹数据贡献最大（视频划分 +16.35）。
- **错误模式**：多实例遮挡/杂乱混淆 44.6%、背景主导或小尺度 crop 视觉证据不足 24.6%、跨样本语义匹配 13.1%，合计 82.3%。

## 7. 优点与亮点

- **范式层面**：将实例感知嵌入预训练核心目标，而非事后嫁接检测器/分割头，形成统一表示同时服务全局与实例理解。
- **数据贡献**：InstVL 是首个大规模、通用领域、同时提供自由形式句子与完整视频轨迹 grounding 的资源，并配套五个互斥测试划分（含分布偏移的零样本划分）。
- **损失设计精巧**：实例对比中屏蔽同视频非匹配 caption，规避重叠描述导致的假阴性；可学习实例温度与独立加权系数便于平衡稀疏实例数据。
- **训练策略合理**：注意力引导掩码 + 教师特征回归（无重解码器）提升效率；两阶段“掩码视频建模 → 跨模态对齐”衔接清晰；图像作为单帧视频统一处理。
- **实验严谨性**：同语料 UMT-L 对照实验干净地隔离了方法增益；基线输入适配（crop 优于全帧）说明评测公平性；同时给出定量、定性、错误分析三类证据。
- **反直觉且重要的发现**：细粒度实例对齐不仅不损害全局性能，反而提升全局表示鲁棒性。

## 8. 不足与局限

- **数据噪声风险**：InstVL 标注依赖 GroundingDINO + SAM2 + 大型 VLM 自动生成，可能继承检测/跟踪误差与 VLM 偏见；虽有“多轮人工检查”，但人工审核规模、覆盖率与一致性指标未量化。
- **下游任务覆盖有限**：评测集中在检索与框回归 grounding，未涉及视频问答、生成式 captioning、时序定位（moment retrieval）等任务，实例感知表示的通用性仍有待验证。
- **失败模式未解决**：多实例遮挡/杂乱（44.6%）与背景主导/小尺度 crop（24.6%）是主要误差来源，说明密集场景与小目标仍是瓶颈；实例数变长时的计算与对比策略扩展性未讨论。
- **长 caption 处理**：因超出 tokenizer 长度而采用随机子采样循环，可能丢失跨句语义关联；虽然消融显示子采样有益，但其最优策略未深入探索。
- **算力门槛高**：320 H100 + 200 B200 的两阶段训练成本极高，复现与工业落地受限；文中未报告训练时长与推理开销。
- **对比方法时效性**：主要对手为 CLIP4Clip、CoCa、UMT-L 等，缺少与最新视频基础模型/多模态大模型的直接比较；部分基准结果缺失。
- **域外泛化证据有限**：零样本测试仅用 COYO 图像与标准视频基准，对领域差异极大（如医疗、工业、第一人称）场景的泛化未验证。
- **公平性细节**：UMT-L 对照基线是作者自行训练（g/g+i 变体），其训练超参是否与 InstAP 完全对齐未详述，可能影响对比结论的严格性。

（完）

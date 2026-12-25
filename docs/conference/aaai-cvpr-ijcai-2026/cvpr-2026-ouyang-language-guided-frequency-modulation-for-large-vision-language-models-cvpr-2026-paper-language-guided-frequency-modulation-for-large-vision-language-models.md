---
title: Language-guided Frequency Modulation for Large Vision-Language Models
title_zh: 面向大型视觉语言模型的语言引导频率调制
authors: "Ouyang, Shuyi, Fang, Gongfan, Ma, Xinyin, Chen, Yen-Wei, Lin, Lanfen, Wang, Xinchao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Ouyang_Language-guided_Frequency_Modulation_for_Large_Vision-Language_Models_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 语言引导频率调制细化高频局部视觉细节，服务于LVLM细粒度感知
tldr: 现有大型视觉语言模型多在空间域处理视觉表征，难以显式区分高频局部细节与低频全局上下文，限制细粒度视觉控制与语言对齐。论文提出语言引导频率调制LFM，以即插即用方式根据语言指令自适应调整视觉特征的频率成分，从而强化细节或全局信息的层次化表达。该方法有助于提升模型对局部细节的感知，并改善视觉表征与语言的层次对齐，为细粒度视觉推理提供新的表征调控手段。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1000, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 800, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 860, \"height\": 439}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 1382, \"height\": 842}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 753, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 500, \"height\": 375}]"
motivation: LVLM视觉表征多停留在空间域，缺少区分高频局部细节和低频全局上下文的机制。
method: 提出即插即用的语言引导频率调制LFM，按语言需求自适应调整视觉特征的频率成分。
result: 可强化局部细节或全局上下文的层次化表达，改善视觉表征与语言的细粒度对齐。
conclusion: 为LVLM细粒度视觉感知提供可插拔的频率域调控方案。
---

## Abstract
Large Vision-Language Models (LVLMs) have demonstrated remarkable capabilities in visual reasoning across diverse tasks. These tasks place different demands on visual representations: some prioritize high-level global context, while others emphasize fine-grained local details. However, most existing methods operate on visual representations primarily in the spatial domain, lacking an explicit mechanism for distinguishing between high-frequency local details and low-frequency global context. This limitation hinders fine-grained control of visual representations and complicates their hierarchical alignment with language. To address this issue, we introduce Language-guided Frequency Modulation (LFM), a plug-and-play approach that adaptively refines visual signals in the frequency domain under linguistic guidance. By selectively enhancing critical regions and details, LFM enables more structured and precise visual processing. Crucially, it adds no extra training parameters, relying solely on a lightweight learnable projector to refine visual tokens before integration into the LLM, thereby ensuring minimal computational overhead. Extensive experiments across diverse vision-language benchmarks highlight LFM's scalability, effectiveness, and broad applicability to LVLMs.

---

## 论文详细总结（自动生成）

# 论文总结：Language-guided Frequency Modulation for Large Vision-Language Models（面向大型视觉语言模型的语言引导频率调制）

## 1. 核心问题与整体含义

- **背景**：大型视觉语言模型（LVLM）在视觉推理上表现突出，但不同下游任务对视觉表征的需求差异明显：有的任务（如“图中有几名球员”的计数）依赖**低频全局上下文**，有的任务（如“日历上的年份是多少”或人群中的细小目标）依赖**高频局部细节**。
- **核心问题**：现有 LVLM 的视觉细化方法（线性投影、Q-Former、Dense Connector、视觉提示、额外视觉编码器等）几乎都在**空间域**处理视觉表征，模型只能隐式地混合细节与全局信息，**缺乏显式区分高低频成分的机制**，导致对视觉表征的细粒度控制困难，也难以与语言本身的层次结构（整体语义 → 局部修饰）进行分层对齐。
- **整体含义**：论文主张把视觉细化从空间域迁移到**频率域**，并在**语言引导**下自适应地增强或抑制特定频带，从而在几乎不增加参数与计算开销的前提下，实现视觉—语言的分层对齐，提升细粒度视觉感知与推理能力。论文提供了一个可插拔的通用模块 LFM。

## 2. 方法论

### 2.1 核心思想
- 视觉特征经傅里叶变换后，**低频位于频谱中心（代表形状/整体区域）、高频位于边缘（代表局部细节）**；语言描述天然具有“整体对象 + 修饰细节”的层次结构，两者在频带上可建立直观映射。
- 用语言特征与视觉频谱之间的**相关性（余弦相似度）**生成一张“强调图（emphasis map）”，作为自适应滤波器对频谱做逐点调制，再逆变换回空间域，从而按语言需求选择性增强关键频带。
- 关键优势：频域逐点乘法等价于空间域全局卷积，**无需额外可训练参数**，仅有轻量 MLP 投影器。

### 2.2 关键技术细节与流程
1. **频域调制形式化**：对特征图做二维 DFT 得频谱 X̂(u,v)；由频谱与语言特征 T 构造动态滤波器 M(u,v)=f(X̂(u,v), T)；调制为 X̂′=X̂⊙M；再经 IDFT 得到 X′。由卷积—乘法定理，该操作等价于用**语言条件化的动态卷积核**做空间卷积，因此兼具可解释性与全局操作能力。
2. **视觉/语言编码**：ViT 视觉编码器输出各层中间特征 Vl、V̂l（P²×D）；语言编码器输出 T∈R^D（CLIP 类编码器用配套文本编码器，其他模型用 CLIP 文本编码器）。
3. **分组特征变换**：将 L 层视觉特征划分为 K 组（默认 K=3，层数分配为 ⌊L/3⌋、⌊L/3⌋、L−2⌊L/3⌋），组内对各层 V̂l 求平均聚合，再做 FFT 得复数频谱 Fk∈C^(P²×D)。目的是利用不同深度层关注不同信号的特征，同时控制开销。
4. **语言引导调制**：计算 Fk 与 T 的余弦相似度得强调图 Sk∈C^(P²)；调制公式为 **F̂k^p = Fk^p · (1 + αk·Sk^p)**，其中 αk 为调制系数（默认 0.25，采用**递减策略**，步长 0.03，如三组为 0.25/0.22/0.19）。
5. **回空间域与残差融合**：V_fk = 组内各层 Vl 的平均 + β·Re(IFFT(F̂k))，β 为超参数。
6. **送入 LLM**：将 K 组特征沿通道维拼接，经两层 MLP（中间 GELU）投影到 LLM 隐维度，再与文本嵌入拼接输入 LLM。
7. **训练策略**：两阶段（预训练 + 指令微调）。CLIP 类编码器下，预训练时冻结视觉/语言编码器与 LLM，仅更新 MLP（1 epoch，batch 24/GPU，lr 5e-4）；非 CLIP 编码器时预训练解冻语言编码器以对齐特征空间；指令微调阶段全参数优化（1 epoch，batch 64，lr 1e-5）。

## 3. 实验设计

- **训练数据**：LLaVA-1.5（558K 图文对 + 665K 指令数据）、Mini-Gemini（1.2M + 1.5M）、InternVL-1.2 SFT（1.2M）；默认配置为 LLaVA-1.5 预训练 + InternVL-1.5 指令微调。
- **评测 Benchmark（覆盖面较广）**：
  - 通用 VQA：GQA、SQA I、TextVQA、MME、MMBench（EN/CN）、MMBv1.1、MME-RealWorld、MMStar、MM-Vet、LLaVA-Bench-in-the-Wild；
  - 数学/学科推理：MathVista、MMMU；
  - OCR 类：ChartQA、DocVQA、InfoVQA、SEED-Bench-2-Plus、CharXiv；
  - 视频 QA（零样本，附录）：MSVD-QA、ActivityNet-QA、MSRVTT-QA，以及生成质量指标 CI/DO/CU/TU/CO。
- **对比方法**：
  - 表1：MobileVLM V2、TinyLLaVA、mPLUG-Owl2、Qwen-VL-Chat、LLaVA-v1.5、ShareGPT4V、LLaMA-VID、SPHINX-Plus、LLaVA-LLaMA3、CuMo、MM1、VILA、MGM、Dense Connector（DC）等，覆盖 2.7B–34B、不同分辨率与数据规模。
  - 表2：与 LLaVA、MGM 基线在视觉编码器（CLIP-L / SigLIP-SO / ConvX-L）、分辨率（336/384/336+768）、数据规模上的缩放对比。
  - 表3：集成到 SoTA 模型 InternVL2.5（1B/8B）与 Qwen2.5-VL（7B），与 LLaVA-OneVision、InternVL2、MiniCPM-V2.6、Qwen2-VL 等对比。
- **消融实验**：
  - 交互策略消融（表4）：无交互 / 空间域 vs 频域 × {Cross-Attention、点积调制、余弦调制}，在 Qwen2.5-VL-3B + 32 层 ViT 上做。
  - 分组数与 α 系数策略消融（图4，MMB EN）。
  - 定性案例（图5）：数学几何推理与细粒度人群识别各一例。

## 4. 资源与算力

- 文中仅说明：**所有模型在 Nvidia A6000（48GB 显存）GPU 上训练**；训练轮数为预训练 1 epoch、指令微调 1 epoch，batch size 分别为 24/GPU 与 64。
- **未明确说明**：GPU 具体数量、单次实验总时长、总 GPU 时、是否使用混合精度或梯度累积等。
- 论文强调该模块“无额外训练参数、计算开销极小”，但**未给出参数量、FLOPs、显存/时延的定量对比**。

## 5. 实验数量与充分性

- **规模**：正文含 4 张主表 + 1 张消融表 + 1 张分组/系数曲线 + 1 张定性图，覆盖约 20 余个 benchmark 指标；表1含 5 组 LFM 配置、表2含 4 组、表3含 3 组集成实验、表4含 7 组消融，另有视频与生成评测置于附录，整体实验量较大。
- **充分性**：
  - 较充分的部分：跨 LLM 规模（1B–34B）、跨视觉编码器、跨分辨率与数据规模的兼容性验证较系统；消融覆盖了“交互方式 × 是否频域”的正交组合，能支撑“频域余弦调制更优”的结论。
  - 仍可加强的部分：
    - 消融主配置仅限 **Qwen2.5-VL-3B** 单一设置，分组数与 α 的调优也仅基于 **MMB(EN) 单一指标**，存在对单一基准过拟合的风险；
    - 未报告多次运行的方差/误差棒，多数提升幅度在 0.5–2 个百分点量级，统计显著性未验证；
    - 未与同等参数预算的强模块（如 Dense Connector、Cross-Attention）做严格“等参数/等 FLOPs”对照（表4中 Cross-Attention 引入额外参数，比较并非严格受控）；
    - 缺少对频率域设计本身必要性的补充验证（如频带选择可视化、随机掩码对照、频域 vs 空间域在相同聚合策略下的更多设置）；
    - 视频、生成类结果只在附录，正文结论无法直接核查。
- **公平性**：表1中 LFM 使用 384 分辨率与更多/不同数据时与 336 分辨率方法对比，比较条件并非完全一致（文中用分栏方式区分，但仍需谨慎解读）；部分对比方法结果标注 * 表示用官方模型复测，整体可追溯性尚可。
- **数据一致性提示**：表4中“In Frequency Domain / Dot Product Modulation”一行标注“+1.57”，但 54.93 相对基线 55.36 实际为下降（约 −0.43），与标注不符，疑似报告或排版错误，影响该行结论的可信度。

## 6. 主要结论与发现

- LFM 在 LLaVA 框架下**一致优于**基线 LLaVA-1.5 及多种同类方法；在 Vicuna-13B 配置下，SQA 76.2、MME 1631、MM-Vet 43.2 等指标领先，在更大数据（1.2M+1.5M）下 SQA 达 80.7、MMB 79.9。
- **可扩展性**：换用更强视觉编码器（SigLIP-SO）、更高分辨率与更大数据（MGM 配置）时增益保持；集成到 InternVL2.5（1B/8B）与 Qwen2.5-VL（7B）后，MME、MMB、MM-Vet、MME-RealWorld、MMStar、MathVista 等全面上升（如 Qwen2.5-VL 7B 的 MMVet 由 67.1→69.8、MME-RealWorld 68.5→70.4）。
- **交互机制结论**：显式跨模态交互均优于无交互；**频域交互显著优于空间域**；**余弦调制**在频域中最优且无需额外参数。
- **分组与系数**：3 组最优；α 采用**递减策略**（浅层大、深层小）优于恒定与递增。
- **定性发现**：在几何相似三角形求解与细粒度人群计数任务上，LFM 给出正确答案，而 Qwen2.5-VL 出现明显错误，说明其能更好地平衡全局与局部信息。

## 7. 优点

- **视角新颖且可解释**：将 LVLM 视觉细化从空间域迁移到频率域，利用“低频=全局、高频=局部”的既有结论，与语言层次结构建立自然映射，动机清晰、可解释性强。
- **真正轻量、即插即用**：除标准 MLP 投影器外**不引入任何额外可训练参数**，不需要修改 LLM 或视觉编码器结构，可无缝接入 LLaVA、MGM、InternVL2.5、Qwen2.5-VL 等多种主流框架，工程友好。
- **理论支撑**：借助卷积—乘法定理说明频域逐点调制等价于语言条件化的动态卷积，为方法提供了信号处理层面的解释。
- **分组多深度利用**：按层分组聚合，兼顾 ViT 不同深度层对不同频段的关注差异，避免仅用末层特征的信息损失，同时控制了计算量。
- **实验覆盖广**：跨 1B–34B 模型规模、多种视觉编码器、分辨率与数据规模、通用/数学/OCR/视频多类任务，并给出交互策略的正交消融，说服力较强。
- **经验性超参结论具体**：给出“3 组 + 递减 α”的可复现默认配置。

## 8. 不足与局限

- **算力与效率报告不完整**：未给出 GPU 数量与训练时长，也未提供 FLOPs/时延/显存的定量分析，“计算开销极小”主要停留在定性表述。
- **提升幅度与统计性**：多数指标提升有限（常在 0.5–2 点），无误差棒或显著性检验；在部分对比中 LFM 并未全面领先（如 MathVista 在若干配置下低于 DC、MM1、LLaVA-LLaMA3 等），论文对这类现象缺乏讨论。
- **报告瑕疵**：表4中频域点积调制的增益标注与数值不符，存在数据报告错误的风险；表1中多处指标缺失（以“–”表示），影响完整比较。
- **超参依赖人工设定且调优范围窄**：α 为手工设定的常数序列（非学习得到），组数与 α 策略仅在单一模型与单一基准（MMB EN）上调优，存在迁移性未知和过拟合单一基准的风险。
- **设计层面的局限**：分组数固定为 3、调制依赖余弦相似度这一较弱的相似性度量；对非 CLIP 编码器需外接 CLIP 文本编码器，可能引入跨编码器特征空间不一致问题（论文仅以“解冻语言编码器”缓解，未量化分析）。
- **适用范围与偏差风险**：评测以 LLaVA 系训练数据与主流学术 benchmark 为主，与预训练数据可能存在重叠，存在数据污染风险；视频、生成类指标仅置于附录，正文结论的覆盖面受限。
- **缺少必要的过程性验证**：未给出强调图/频谱调制的可视化分析（如调制前后频带能量变化），也未验证“语言引导”相对于“固定频率滤波器”的增益来源，机制归因不够充分。
- **应用限制**：FFT/IFFT 在超高分辨率与多图/视频场景下的实际开销未评估；对细粒度定位、指代分割等任务仅作为展望提及，未做实验验证。

（完）

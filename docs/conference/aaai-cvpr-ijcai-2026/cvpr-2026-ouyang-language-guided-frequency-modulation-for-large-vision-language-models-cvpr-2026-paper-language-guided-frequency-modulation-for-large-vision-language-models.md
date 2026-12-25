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
score: 7.0
evidence: 频域分离局部细节与全局语境，实现LVLM视觉表征细粒度控制
tldr: 大型视觉语言模型在不同任务中对视觉表征的需求各异，有的依赖全局语境，有的强调局部细节，而现有方法主要在空间域操作，缺乏区分高低频信息的显式机制，难以实现细粒度控制与语言层次对齐。为此本文提出语言引导频率调制LFM，作为即插即用模块依据语言指令自适应精炼视觉表征的高低频分量。实验表明该方法能有效提升视觉表征的细粒度可控性并改善跨模态对齐，为LVLM视觉编码提供新的频率视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1000, \"height\": 667}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 800, \"height\": 600}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 860, \"height\": 439}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 1382, \"height\": 842}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 8, \"index\": 11, \"width\": 753, \"height\": 407}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-ouyang-language-guided-frequency-modulation-for-large-vision-language-models-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 8, \"index\": 12, \"width\": 500, \"height\": 375}]"
motivation: 现有LVLM视觉表征多在空间域处理，缺乏区分高频局部细节与低频全局上下文的显式机制，难以实现细粒度控制。
method: 提出即插即用的语言引导频率调制LFM，依据语言指令自适应精炼视觉表征中的高频局部细节与低频全局成分。
result: 该模块可实现视觉表征的细粒度控制，并改善视觉信息与语言之间的层次化对齐效果。
conclusion: 为LVLM提供显式的频率分离机制，缓解全局语境与局部细节难以兼顾的问题。
---

## Abstract
Large Vision-Language Models (LVLMs) have demonstrated remarkable capabilities in visual reasoning across diverse tasks. These tasks place different demands on visual representations: some prioritize high-level global context, while others emphasize fine-grained local details. However, most existing methods operate on visual representations primarily in the spatial domain, lacking an explicit mechanism for distinguishing between high-frequency local details and low-frequency global context. This limitation hinders fine-grained control of visual representations and complicates their hierarchical alignment with language. To address this issue, we introduce Language-guided Frequency Modulation (LFM), a plug-and-play approach that adaptively refines visual signals in the frequency domain under linguistic guidance. By selectively enhancing critical regions and details, LFM enables more structured and precise visual processing. Crucially, it adds no extra training parameters, relying solely on a lightweight learnable projector to refine visual tokens before integration into the LLM, thereby ensuring minimal computational overhead. Extensive experiments across diverse vision-language benchmarks highlight LFM's scalability, effectiveness, and broad applicability to LVLMs.

---

## 论文详细总结（自动生成）

# 论文总结：Language-guided Frequency Modulation for Large Vision-Language Models (LFM, CVPR 2026)

## 1. 核心问题与研究动机

- **背景**：大型视觉语言模型（LVLM）在多样化视觉推理任务中表现优异，但不同任务对视觉表征的需求不同：计数、整体场景理解等任务依赖**低频全局语境**，而日历年份识别、细小目标辨认等任务依赖**高频局部细节**。
- **核心痛点**：现有视觉表征精炼方法（线性投影、Q-Former、Dense Connector、视觉提示等）几乎都在**空间域**操作，视觉表征中高频细节与低频全局信息隐含混合，**缺乏显式区分与细粒度控制机制**，难以与语言本身“从全局语义到局部修饰”的层次结构对齐。
- **论文主张**：在**频域**进行语言引导的视觉信号调制，可显式分离高低频分量，实现视觉—语言层次化对齐，且几乎不增加计算/参数开销。
- **辅助观察**：ViT 不同层关注不同信号（图 2 注意力图与幅度谱），因此需要对视觉编码器做**分层分组**处理。

## 2. 方法论

### 2.1 核心思想
- 将视觉特征经 FFT 变换到频域，用**语言特征与频域表征的余弦相似度**构造“强调图”（emphasis map），对频域表征做逐元素调制（增强关键频段、抑制无关频段），再经 IFFT 回到空间域。
- 理论解释：由卷积—乘法定理，频域逐元素乘积等价于空间域与“语言条件化的动态卷积核”做卷积，兼具可解释性与灵活性。

### 2.2 关键公式（文字说明）
- 傅里叶变换：将 H×W 特征图 X(h,w) 变换为频域 X̂(u,v)，高低频分量显式可辨。
- 自适应滤波器：M(u,v) = f(X̂(u,v), T)，T 为语言特征。
- 调制：X̂′(u,v) = X̂(u,v) ⊙ M(u,v)，逐元素乘积。
- 逆变换：X′(h,w) = F⁻¹{X̂′}，等价于 X(h,w) * F⁻¹{M(u,v)}（动态卷积视角）。

### 2.3 实现流程（LFM 模块）
1. **编码**：ViT 视觉编码器 L 层，取中间特征 V_l、V̂_l ∈ R^{P²×D}；语言编码器（CLIP 文本编码器或模型自带）输出 T ∈ R^D。
2. **分组特征变换**：将 L 层分为 K 组（默认 3 组，层数为 ⌊L/3⌋、⌊L/3⌋、L−2⌊L/3⌋）；组内特征平均聚合后做 FFT 得到 F_k ∈ C^{P²×D}。
3. **语言引导调制**：计算 S_k = Cos(F_k, T) ∈ C^{P²}；调制 F̂_k^p = F_k^p · (1 + α_k·S_k^p)，α_k 为系数（默认递减策略，基准 0.25，步长 0.03）。
4. **回写空间域**：V_k^f = 组内 V_l 均值 + β·Re(IFFT(F̂_k))，β 为超参。
5. **注入 LLM**：各组 V_k^f 沿通道维拼接，经两层 MLP（GELU）投影到 LLM 隐层维度 D_llm，与文本 embedding 拼接后输入 LLM。
6. **训练**：两阶段（预训练 + 指令微调）。CLIP 类编码器预训练阶段冻结视觉/语言/LLM，仅更新 MLP（1 epoch，batch 24/GPU，lr 5e-4）；非 CLIP 编码器预训练阶段解冻语言编码器以对齐特征空间；指令微调阶段全参数优化（1 epoch，batch 64，lr 1e-5）。

## 3. 实验设计

- **训练数据**：LLaVA-1.5（558K 预训练 + 665K 指令）、Mini-Gemini（1.2M + 1.5M）、InternVL-1.2（1.2M SFT）。
- **Benchmark 覆盖**：
  - 通用 VQA：GQA、SQA-I、TextVQA、MME、MMBench/MMBv1.1、MME-RealWorld、MMStar、MM-Vet、LLaVA-Bench-in-the-Wild；
  - 数学/推理：MathVista、MMMU；
  - OCR 类：ChartQA、DocVQA、InfoVQA、SEED-Bench-2-Plus、CharXiv；
  - 视频零样本 QA：MSVD-QA、ActivityNet-QA、MSRVTT-QA（附录）；
  - 生成式评测指标：CI/DO/CU/TU/CO（附录）。
- **对比方法**：表 1 对比 MobileVLM V2、TinyLLaVA、mPLUG-Owl2、Qwen-VL-Chat、LLaVA-v1.5、ShareGPT4V、LLaMA-VID、SPHINX-Plus、LLaVA-Llama3、CuMo、MM1、VILA、MGM、Dense Connector 等十余种；表 3 集成到 LLaVA-OneVision、InternVL2/2.5、Qwen2-VL、MiniCPM-V2.6、Qwen2.5-VL 等 SoTA 模型。
- **消融**：交互策略（无交互 / 空间域 vs 频域 × Cross-Attention、点积调制、余弦调制，共 7 组）；分组数（No-Group、2/3/… 组）；α 系数策略（递增/常数/递减）；β 等超参（附录）。
- **定性案例**：图 5 展示数学解题（相似三角形求边长）与细粒度细节推理（观众中穿绿衣人数）的对比。

## 4. 资源与算力

- 文中明确：**所有模型在 Nvidia A6000 GPU（48GB 显存）上训练**。
- **未明确说明**：GPU 数量、总训练时长、单次实验耗时均未报告，仅给出 batch size 与学习率；可复现性信息不完整。

## 5. 实验数量与充分性

- **规模**：约 6 大类实验——主对比（表 1，约 14 个基线 + 5 个 LFM 配置）、兼容性/可扩展性（表 2，视觉编码器、分辨率、数据规模 3 维度）、SoTA 模型集成（表 3，1B/7B/8B 共 7 个模型）、交互策略消融（表 4，7 组）、分组与 α 消融（图 4）、定性案例（图 5），外加附录中的视频与超参实验，总量达数十组。
- **充分性**：覆盖 LLM 规模 2B→34B、多种视觉编码器（CLIP-L、SigLIP-SO、InternViT-300M、Qwen2.5-VL 32 层 ViT）、多种训练数据规模与分辨率，验证面较广。
- **公平性**：消融均在同一配置（Qwen2.5-VL-3B、32 层 ViT）下做控制变量，较为严谨；但表 1 中部分基线数字为引用结果（标注 *）或采用不同分辨率/训练数据，跨论文数字直接对比存在轻微不可比性；部分结果标注“使用官方模型评估”，评估口径差异风险仍在。

## 6. 主要结论与发现

- LFM 在 LLaVA 框架下全面超越同类方法（如 Vicuna-13B 384 分辨率下 SQA 76.2、MMB 74.8、MME 1631；1.2M+1.5M 数据下 SQA 80.7、MMB 79.9、MME 1648），并在 LLaVA-Bench-Wild 上取得 70.1（7B）等突出结果。
- 可无缝扩展到更强视觉编码器（SigLIP-SO 384）、更高分辨率与更大数据（MGM 336+768）、更大 LLM（Yi-34B LoRA 下 SQA 83.9、MMB 81.1）。
- 集成到 InternVL2.5（1B/8B）与 Qwen2.5-VL（7B）后，MME、MMB、MMVet、MMStar、MathVista 等均一致提升（如 Qwen2.5-VL-7B：MME 2385.3、MMB 85.0/84.7、MMVet 69.8、MathVista 69.8）。
- 频域交互显著优于空间域交互；**余弦调制 + 频域**组合最佳（MMStar +2.18、MMB +3.18）。
- 最优配置为 **3 组分组 + 递减 α 策略**。
- 案例分析表明 LFM 在数学空间关系推理与细粒度目标识别上明显改善（x=2.1 vs 5.83；识别 3 人 vs 2 人）。
- 调制过程本身**无需额外可训练参数**，仅保留原有 MLP 投影器。

## 7. 优点

- **视角新颖**：首次系统地将语言引导的频率域调制引入 LVLM 视觉表征精炼，显式分离高低频并与语言层次结构建立自然映射，附有卷积—乘法定理的理论解释。
- **轻量即插即用**：频域调制无额外参数，可迁移到多种 LVLM 架构（单/双分支、高分辨率），部署成本低。
- **分组利用多层信息**：对

- **分组利用多层信息**：对 ViT 多层特征按深度分组聚合后再做频域调制，既避免了只用单层导致的语义/细节失衡，也避免了逐层调制带来的冗余计算；分组消融（No-Group vs 2/3/… 组）为其提供了经验支撑。
- **训练开销可控**：预训练阶段仅更新 MLP 投影器，指令微调阶段全参数优化，整体训练成本与基线 LLaVA 流水线基本一致，便于社区复现与迁移。
- **消融设计有针对性**：把“交互域（空间/频域）× 交互方式（Cross-Attention/点积/余弦）”做成 7 组对照，能够较清晰地把性能增益归因到“频域 + 余弦调制”这一具体设计，而非笼统的“加了模块”。

## 8. 局限性与可改进空间

- **可解释性证据偏弱**：论文以卷积—乘法定理给出理论解释，但缺乏对“具体语言 token 究竟增强了哪些频段”的直接可视化或定量分析（如按词性/语义类别统计强调图 S_k 的能量分布），语言—频率对应的实证链条尚不完整。
- **超参依赖人工经验**：分组数 K（默认 3）、α 的递减基准与步长、β 等均为手工设定，缺少自适应学习或基于层间统计量的自动确定机制；正文对 α 策略的敏感性讨论较简略，主要依赖附录。
- **频域假设与分辨率扩展性**：FFT 操作隐含二维规则网格假设，对非方形特征图、动态分辨率、多裁剪（multi-crop）等场景的处理细节需额外说明；虽然复杂度为 O(P² log P²)、相对注意力开销很小，但在超高分辨率（如 768 以上、多图输入）下“几乎零开销”的结论仍需更充分的实测支撑。
- **分组策略缺乏理论指导**：为何 3 组最优、分组边界是否应与 ViT 的语义层级（浅层纹理/深层语义）对齐，论文以经验消融为主，未给出可推广到不同深度模型的选取准则。
- **逐通道调制的粒度限制**：余弦相似度在通道维逐元素计算，隐含假设各通道频域响应相互独立，可能忽略通道间相关性；是否引入通道混合或低秩约束以进一步提升，尚未探讨。
- **任务与模态覆盖有限**：评测以图像 VQA/OCR/数学推理为主，视频仅在附录做零样本 QA，未涉及 3D、多图交错、长视频、文档版面等更复杂场景；生成式指标（CI/DO/CU/TU/CO）也置于附录，权重较低。
- **复现信息不完整**：仅报告 A6000 48GB，未给出 GPU 数量、训练总时长与单次实验成本，复现门槛与算力估算存在不确定性。
- **对比公平性的残余风险**：表 1 中部分基线为引用数字或采用不同分辨率/训练数据，尽管作者做了标注，跨论文直接比较仍可能存在口径差异；表 3 的“官方模型评估”也需注意评估脚本与提示模板的一致性。

## 9. 其他观察

- **写作与组织**：问题动机（高低频需求差异 + 空间域混合）→ 方法（频域调制 + 分组）→ 理论（卷积定理）→ 实验（主对比 / 可扩展性 / SoTA 集成 / 消融 / 定性）的叙事链条完整，逻辑自洽；公式与流程图配合清晰，附录补充了视频与超参细节，整体完成度较高。
- **图表信息密度**：图 2（注意力图与幅度谱）直观支撑了“不同层关注不同频率”的动机；图 5 的定性对比能体现数学推理与细粒度计数两类典型增益场景，但案例数量偏少（2 例），说服力可进一步加强。
- **与相关工作的定位**：论文将自身与 Dense Connector、CuMo 等“多层特征融合”路线区分开，强调“在频域显式分离并语言引导调制”这一差异点，定位较清晰；不过与频域相关的视觉骨干工作（如 FFC、频域注意力）的关联讨论相对有限。
- **总体评价**：这是一项**轻量、即插即用、视角新颖**的视觉表征精炼方法，实验覆盖面与消融严谨度在同类工作中属中上水平，主要短板在于可解释性实证、超参自适应性与复现信息完整性；若补充语言—频段对应的可视化分析与更广模态验证，方法的说服力与通用性可进一步提升。

（完）

---
title: "Same Attention, Different Truths: Put Logit-Lens over Visual Attention to Detect and Mitigate LVLM Object Hallucination"
title_zh: 同样的注意力，不同的真相：用对数透镜审视视觉注意力以检测并缓解LVLM物体幻觉
authors: "Wang, Zichuan, Yang, Songlin, Peng, Bo, Tang, Zhenchen, Li, Yang, Dong, Beibei, Dong, Jing"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Same_Attention_Different_Truths_Put_Logit-Lens_over_Visual_Attention_to_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 以注意力区域解码进行可解释性分析并缓解LVLM幻觉
tldr: 大型视觉语言模型的物体幻觉通常被归咎于视觉注意力不足，但本文发现真实物体与幻觉物体在中后层获得的视觉注意力强度几乎相同，问题关键不在注意多少而在于注意何处及其原因。作者用对数透镜解码高注意力区域的视觉特征，发现真实物体区域可被正确解码为目标词元，而幻觉区域无法解码。基于这一观察，论文提出相应的幻觉检测与缓解方法，为从注意力可解释性角度理解并抑制LVLM幻觉提供了新证据与新工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1280, \"height\": 1082}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1454, \"height\": 1479}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 884, \"height\": 774}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 1011, \"height\": 1008}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 1200, \"height\": 900}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 1200, \"height\": 900}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 1024, \"height\": 1024}]"
motivation: LVLM物体幻觉常被归因于视觉注意力不足，但真实与幻觉物体在中后层获得的注意力强度并无差异。
method: 使用Logit Lens解码高注意力区域的视觉特征，据此区分真实与幻觉区域并进行幻觉检测与缓解。
result: 真实物体的高注意力区域可被正确解码为目标词元，而幻觉区域无法解码，形成可用的检测信号。
conclusion: 揭示幻觉关键不在注意多少而在注意什么，为注意力级可解释性与幻觉缓解提供依据。
---

## Abstract
Large Vision-Language Models (LVLMs) often suffer from object hallucination, generating objects that are absent from the image. Prior work largely attributes this to insufficient visual attention. However, in this work, we are surprised to find that both real and hallucinated objects receive equally strong visual attention in the model's mid-to-late layers. This indicates that the key issue may not be how much the model attends, but **what it attends to and why**. To this end, we decode the visual features of high-attention regions using Logit Lens, and observe that high-attention regions corresponding to real objects can be correctly decoded to the target object token, whereas those for hallucinated objects cannot. Building on this, we identify two distinct hallucination mechanisms: **(i) visual uncertainty**, triggered by semantically similar or confusable regions, masking these regions eliminates the hallucination. **(ii) contextual prior**, triggered by strong co-occurrence priors, even when the initially attended region is masked, the hallucination persists and attention drifts to other regions. Based on these findings, we propose a simple yet effective training-free **Detect-Mitigate framework** comprising a Logit-Lens Consistency Check to detect hallucination and targeted remedies: High-Attention Regions Masking (HARM) for visual uncertainty hallucination, and Visual Evidence Enhanced Decoding (VEED) for contextual prior hallucination, which leverages genuine visual evidence to suppress erroneous priors. Our approach achieves state-of-the-art results on multiple hallucination benchmarks.

---

## 论文详细总结（自动生成）

# 论文结构化总结

## 1. 核心问题与研究动机

- **研究背景**：大型视觉语言模型（LVLM）在跨模态任务上表现优异，但仍普遍存在**物体幻觉**，即生成图像中并不存在的物体，严重影响可靠性与实际部署。
- **既有观点的不足**：已有工作大多将幻觉归因于**视觉注意力不足**，认为文本先验压制了视觉信号，或视觉信息处理不当导致显著区域注意力不够；因此许多方法试图放大或重分配注意力。
- **本文的核心再审视**：作者通过注意力统计发现，**真实物体与幻觉物体在中后层获得的视觉注意力强度几乎相同**（图1的注意力热图与 COCO 子集上的平均注意力幅值），因此问题的关键不是“注意多少（how much）”，而是“**注意什么、为什么注意**（what & why）”，即“同样的注意力，不同的真相”。
- **整体含义**：论文从可解释性（Logit Lens）角度重新刻画了物体幻觉的成因，将幻觉区分为两种因果机制，并据此构建了一个**免训练（training-free）的“检测—缓解”框架**，为注意力层面的幻觉诊断与抑制提供了新证据与新工具。

## 2. 方法论

### 2.1 分析基础：注意力四阶段与 Logit Lens

- **注意力分层规律**（以 LLaVA-1.5-7B、500 张 COCO 2014 val 图像、提示“Describe this image.”为例）：物体 token 的图像注意力呈现四阶段——
  - 初始化阶段（第 1–2 层）：图像与文本注意力均高；
  - 文本注意阶段（第 3–19 层）：文本主导；
  - **图像注意阶段（Image-Attention Stage，第 20–27 层）**：图像注意力上升并占主导；
  - 语言组织阶段（第 28–32 层）：图像注意力回落、文本注意力回升。
  - 非物体 token 的图像注意力始终很低，可据此区分物体 token。
- **核心观察**：在图像注意阶段，真实与幻觉物体 token 的注意力**幅值相当**且都聚焦于特定区域；但用 **Logit Lens**（将中间层隐藏状态经输出头 $W_U$ 投影到词表）解码这些高注意力区域时：
  - 真实物体：区域可解码出与目标 token 语义一致的结果（如“suitcase”解码出“suit/lug”）；
  - 幻觉物体：区域无法解码出目标 token（如“blurry patch on the ground”被解成“cell phone”），出现**语义不一致**。

### 2.2 干预实验与两类幻觉机制

- **掩码干预**：在图像注意阶段，计算目标物体 token 对各图像 token 的平均注意力 $\bar{\alpha}_{tj}=\frac{1}{|S_{IA}|}\sum_{l\in S_{IA}}\alpha^{(l)}_{tj}$，取 Top-$k$ 高注意力图像 token 对应的图像块进行掩码后重新生成，观察幻觉是否消失。
- **识别出两种机制**：
  1. **视觉不确定性幻觉（Visual Uncertainty）**：高注意力区域本身模糊、语义含糊（如陶瓷状圆形区域被当成“bowl”），模型强行从不可靠视觉证据中抽取语义；**掩码后幻觉消失**。
  2. **上下文先验幻觉（Contextual Prior）**：由强共现先验主导（如厨房场景中凭空生成“microwave”）；**掩码后幻觉仍在，注意力漂移到其他区域**，而这些区域可被 Logit Lens 正确解码，但被强先验压制。此时注意力更像一种“例行程序”（模型只需“先注意某处”即可满足内部流程）。
- **统计结果**：在 500 张图像上，LLaVA-1.5-7B 的“视觉不确定性：上下文先验”比例约为 **2:1**，说明单一缓解策略难以通吃。

### 2.3 检测模块：Logit-Lens 一致性检查（LLCC）

三步流程：

1. **物体 token 识别**：计算每个生成 token 在图像注意阶段的平均图像注意力 $A_{img}(o_t)$，大于阈值 $\tau_{attn}$（取 0.15）则判为物体 token，从而避免对非物体 token 的冗余计算。
2. **语义一致性检查**：取该 token 的 Top-$k$（$k=3$）高注意力图像 token，对其隐藏状态施加 Logit Lens，取最高概率解码词 $v_t^i$；用 WordNet 等语义相似度 $\mathrm{Sim}(\cdot,\cdot)$ 比较 $o_t$ 与 $v_t^i$，超过阈值 $\tau_{sim}$（取 0.8）判为真实，否则判为幻觉。
3. **幻觉分类**：对判为幻觉的 token，掩码其高注意力区域后重新生成；若该 token 不再出现则为 Type 1（视觉不确定性），仍出现则为 Type 2（上下文先验）。

### 2.4 缓解模块：按机制对症下药

- **高注意力区域掩码（HARM，针对 Type 1）**：构造二值掩码 $M$ 覆盖 Top-$k$ 高注意力图像块，用均值颜色或零向量 $\mu$ 替换，得到 $I_{mask}=(1-M)\odot I+M\odot\mu$，再用同一提示重新生成；移除不可靠视觉锚点即可消除该类幻觉。
- **视觉证据增强解码（VEED，针对 Type 2）**：将高注意力区域的视觉语义直接注入解码 logits。设该步最受关注视觉区域的隐藏状态为 $h(\omega^{max}_t)$，其视觉 logits 为 $z^{vis}_t=W_U h(\omega^{max}_t)$；掩码图像下的解码 logits 为 $z^{mask}_t=\mathrm{logits}_\theta(y_t\mid y_{<t}, I_{mask})$；融合后分布为
  $$p_t=\mathrm{softmax}\big((1-\alpha)\cdot z^{vis}_t+\alpha\cdot z^{mask}_t\big)$$
  $\alpha$ 越小，越强调视觉证据、越抑制错误上下文先验。
- **框架流程**：LLCC 实时检测 → HARM 掩码并生成中间输出（同时完成类型划分）→ 若检出 Type 2，再经 VEED 生成最终输出。整个框架**无需任何训练**。

## 3. 实验设计

- **数据集 / 场景**：
  - **CHAIR**：COCO 2014 验证集随机采样 **500 张图像**，指标为 CHAIR_S（句子级幻觉率）与 CHAIR_I（实例级幻觉率），越低越好；用 CHAIR 标注真实/幻觉物体。
  - **AMBER**：**1004 张**带细粒度物体标注的图像，生成式设置下报告 CHAIR、Cover（物体覆盖，越高越好）、Hal（含幻觉的回答比例）、Cog（易诱发认知偏差的目标物倾向）。
- **被评测模型**：CHAIR 上为 LLaVA-1.5-7B、LLaVA-1.5-13B、Shikra-7B、Qwen2-VL-7B；AMBER 上为 LLaVA-1.5-7B、LLaVA-1.5-13B、Shikra-7B。
- **对比方法**：
  - 检测对比：Uncertainty Score、InterConf、SVAR（共 3 个基线），指标为 Precision / Recall / F1。
  - 缓解对比：3 种解码策略（Greedy、Beam、Nucleus）+ 5 种代表性方法（VCD、OPERA、DeCo、Devils、PAI），共 8 个基线。
  - 配置说明：VCD 配 nucleus 采样，OPERA 与 DeCo 基于 beam search，Devils 与 PAI 配 greedy；本文方法也以 greedy 为默认（beam 用 $n_{beam}=3$，nucleus 用 top-$p=0.9$、温度 0.7）。
- **参数设置**：$\tau_{attn}=0.15$、$k=3$、$\tau_{sim}=0.8$；更详细的参数实验放在附录。

## 4. 资源与算力

- 文中仅说明**所有实验在单张 NVIDIA A100 40GB GPU 上完成**。
- 由于方法是**免训练**的，**没有训练时长、训练数据规模、参数量等训练成本信息**。
- **未报告推理开销**（如额外前向次数、显存、延迟、吞吐量），尽管方法包含掩码后重新生成与多次 Logit Lens 解码，这些成本在文中未被量化。

## 5. 实验数量与充分性

- **正文可见实验规模**：
  - 检测实验 1 组（1 个模型 × 500 图像，对比 3 个基线）；
  - CHAIR 缓解实验：4 个模型 × 8 个基线（部分基线在 Qwen2-VL 上缺失，标为“–”）；
  - AMBER 缓解实验：3 个模型 × 8 个基线 × 4 项指标；
  - 机制统计 1 组（500 图像上 Type1:Type2 ≈ 2:1）；
  - 另有注意力分层分析、Logit Lens 定性分析、掩码干预的定性案例（图 2–6）。
  - 论文明确提到**消融实验与参数敏感性实验放在附录**，但正文提取内容中不可见，因此消融的具体组数无法核实。
- **充分性评估**：
  - **较充分**：覆盖 2 个主流基准、4 个不同架构/规模的 LVLM、8 个强基线，验证了有效性与跨模型泛化性；检测与缓解分别独立评测，逻辑闭环。
  - **公平性**：基线配置遵循各自原论文的最佳实践，本文方法也置于同等设置下比较，属常见且可接受的做法；但**不同基线的解码策略并不统一**（beam/nucleus/greedy 混合），严格意义上存在解码设置差异带来的干扰。此外基线在 Qwen2-VL 上缺失，导致跨模型比较不完全。
  - **客观性**：指标为社区标准指标（CHAIR_S/I、Cover、Hal、Cog），且同时报告了覆盖度，避免“靠少说话降幻觉”的误导，评价较为客观。

## 6. 主要结论与发现

- **“同样的注意力，不同的真相”**：物体幻觉不是注意力不足所致，真实与幻觉物体 token 在图像注意阶段具有相近的注意力幅值。
- **语义不一致是关键信号**：真实物体 token 的高注意力区域可被 Logit Lens 正确解码为目标语义，幻觉 token 则不能，形成可用于检测的判别信号。
- **幻觉可分为两类因果机制**：视觉不确定性（掩码即消失，约占 2/3）与上下文先验（掩码后仍存在并注意力漂移，约占 1/3），因此需要差异化的缓解手段。
- **方法有效性**：
  - 检测：LLCC 达到 **Precision 0.7870 / Recall 0.7955 / F1 0.7932**，显著优于 SVAR（0.6842）、InterConf（0.6811）、Uncertainty Score（0.6182）。
  - 缓解：CHAIR 上全面领先——LLaVA-1.5-7B 从 Greedy 的 49.8/20.4 降至 **26.8/10.0**；LLaVA-1.5-13B 31.3/12.4；Shikra-7B 31.4/12.7；Qwen2-VL-7B 24.0/8.3。
  - AMBER 上获得最低幻觉率（如 LLaVA-1.5-7B：CHAIR 2.8、Hal 14.7、Cog 1.2），且 **

- AMBER 上获得最低幻觉率（如 LLaVA-1.5-7B：CHAIR 2.8、Hal 14.7、Cog 1.2），且 **在 Cover 指标上仍保持与基线相当或更高的物体覆盖度**，说明幻觉率下降并非以“少说物体、少描述”为代价，而是“说得更准”。
- **跨模型一致性**：上述优势在 LLaVA-1.5-7B/13B、Shikra-7B、Qwen2-VL-7B 上均成立，表明该框架不依赖特定模型结构或训练数据，具有较强的模型无关性与即插即用特性。

## 7. 局限性与潜在问题

- **假设与阈值的手工性**：四阶段注意力分层规律、$\tau_{attn}=0.15$、$k=3$、$\tau_{sim}=0.8$ 均为人工设定，且分层分析仅在 LLaVA-1.5-7B 上以单一提示验证；换用更长回答、多轮对话、指令跟随或不同注意力实现（如 FlashAttention、GQA 结构）时，阈值是否稳定缺乏证据。
- **对 Logit Lens 与词义相似度的依赖**：Logit Lens 解码结果受中间层表征质量影响；WordNet 语义相似度对同义词、上下位词、细粒度类别（如“cup/mug”“cabinet/fridge”）以及复合词较敏感，可能产生误判，并进而影响类型划分与缓解路径选择。
- **流程为串行多阶段，开销未量化**：至少需要一次掩码重生成（Type 2 还需第二次生成）加多次中间层解码，但文中未报告额外前向次数、显存占用、延迟或吞吐量，实际部署成本难以评估。
- **评测覆盖面**：CHAIR/AMBER 主要针对**物体幻觉**，未涉及属性幻觉、关系幻觉、计数与空间错误；CHAIR 仅 500 张图像，缺少方差/显著性检验；自动评测基于规则匹配，存在标注与匹配噪声。
- **比较公平性**：基线解码策略不统一（beam/nucleus/greedy 混用），且 Qwen2-VL 上部分基线缺失，跨模型比较不完整。
- **二分法的简化风险**：视觉不确定性与上下文先验在真实样本中可能叠加（弱视觉证据 + 强共现先验），硬阈值划分在边界样本上可能不稳定；VEED 中的 $\alpha$ 为经验超参，线性 logits 融合对视觉与语言 logits 的尺度差异敏感，缺乏理论保证。

## 8. 可拓展方向

- **阈值自适应化**：用少量无标注数据做免训练校准或轻量拟合，替代全局固定阈值，提升跨模型迁移稳健性。
- **降低开销**：共享一次前向的注意力与隐藏状态、对 LLCC 做 token 级批处理或缓存，减少重生成次数。
- **幻觉类型扩展**：将“注意力 + Logit Lens 一致性”框架推广到属性、关系、计数幻觉，以及视频、多图、医学影像报告等场景。
- **与训练式方法结合**：作为前置诊断模块为 DPO/微调提供伪标签，或在解码端与 VCD/OPERA 等策略叠加。
- **理论化分析**：解释为何“高注意力 ≠ 正确语义”，以及先验压制视觉证据的量化条件。

## 9. 总体评价

- **贡献层面**：论文完成了一次有说服力的“问题重述”——把物体幻觉从“注意力不够”转向“注意力对象与语义不一致”，并以 Logit Lens 为桥梁给出可操作判据；机制二分（视觉不确定性 / 上下文先验）在统计比例（约 2:1）与干预实验上形成闭环。
- **方法层面**：LLCC + HARM + VEED 组成“检测—诊断—对症缓解”流水线，免训练、模型无关，工程友好；检测 F1（0.7932）与缓解指标均明显优于现有基线，且同时报告覆盖度，避免指标投机。
- **不足层面**：超参敏感性与跨场景泛化性验证不足，推理开销缺失，基线解码配置不统一，评测局限于物体幻觉。
- **综合判断**：这是一篇视角新颖、证据链完整、实验较扎实的可解释性驱动型工作；其最大价值不仅在于性能提升，更在于提供了“注意力—语义一致性”这一可复用的幻觉诊断视角。若后续补齐开销量化、阈值自适应与更广幻觉类型的验证，实用性与影响力会进一步提升。

（完）

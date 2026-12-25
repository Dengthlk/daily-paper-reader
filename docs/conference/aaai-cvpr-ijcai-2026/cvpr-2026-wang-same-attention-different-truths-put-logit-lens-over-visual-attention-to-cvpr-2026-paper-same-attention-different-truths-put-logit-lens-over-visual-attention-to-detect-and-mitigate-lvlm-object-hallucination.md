---
title: "Same Attention, Different Truths: Put Logit-Lens over Visual Attention to Detect and Mitigate LVLM Object Hallucination"
title_zh: 同样的注意力，不同的真相：将Logit-Lens置于视觉注意力之上以检测并缓解LVLM物体幻觉
authors: "Wang, Zichuan, Yang, Songlin, Peng, Bo, Tang, Zhenchen, Li, Yang, Dong, Beibei, Dong, Jing"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Same_Attention_Different_Truths_Put_Logit-Lens_over_Visual_Attention_to_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 用Logit Lens解码高注意力视觉区域以解释并缓解LVLM幻觉
tldr: 现有工作多将LVLM物体幻觉归因于视觉注意力不足，但本文发现真实物体与幻觉物体在中后层获得的视觉注意力强度相当，问题在于模型关注了什么而非关注了多少。作者据此在高注意力区域的视觉特征上施加Logit Lens解码，观察到真实物体区域可正确解码出目标物体词元而幻觉区域不能。基于这一可解释信号，论文提出了幻觉检测与缓解方法，并在实验中取得有效结果。该工作为跨模态路由与幻觉的机制性分析提供了新的可解释视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 1280, \"height\": 1082}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1454, \"height\": 1479}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 884, \"height\": 774}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 672, \"height\": 672}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 1011, \"height\": 1008}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 1200, \"height\": 900}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 1200, \"height\": 900}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-wang-same-attention-different-truths-put-logit-lens-over-visual-attention-to-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 1024, \"height\": 1024}]"
motivation: LVLM物体幻觉常被归因于视觉注意力不足，但真实与幻觉物体获得的注意力强度其实相当，说明根因在于模型关注的内容而非关注量。
method: 论文对高注意力区域的视觉特征施加Logit Lens解码，比较真实物体与幻觉区域能否解码出对应目标词元，并据此构建幻觉检测与缓解策略。
result: 实验显示真实物体所在的高注意力区域能被正确解码为目标物体词元，幻觉区域则不能，从而提供了区分二者的可解释信号。
conclusion: 视觉注意力强度并非幻觉根因，基于Logit Lens的区域级解码为可解释的幻觉检测与缓解提供了新途径。
---

## Abstract
Large Vision-Language Models (LVLMs) often suffer from object hallucination, generating objects that are absent from the image. Prior work largely attributes this to insufficient visual attention. However, in this work, we are surprised to find that both real and hallucinated objects receive equally strong visual attention in the model's mid-to-late layers. This indicates that the key issue may not be how much the model attends, but **what it attends to and why**. To this end, we decode the visual features of high-attention regions using Logit Lens, and observe that high-attention regions corresponding to real objects can be correctly decoded to the target object token, whereas those for hallucinated objects cannot. Building on this, we identify two distinct hallucination mechanisms: **(i) visual uncertainty**, triggered by semantically similar or confusable regions, masking these regions eliminates the hallucination. **(ii) contextual prior**, triggered by strong co-occurrence priors, even when the initially attended region is masked, the hallucination persists and attention drifts to other regions. Based on these findings, we propose a simple yet effective training-free **Detect-Mitigate framework** comprising a Logit-Lens Consistency Check to detect hallucination and targeted remedies: High-Attention Regions Masking (HARM) for visual uncertainty hallucination, and Visual Evidence Enhanced Decoding (VEED) for contextual prior hallucination, which leverages genuine visual evidence to suppress erroneous priors. Our approach achieves state-of-the-art results on multiple hallucination benchmarks.

---

## 论文详细总结（自动生成）

# 论文结构化总结

## 1. 核心问题与研究动机

- **研究对象**：大型视觉语言模型（LVLM）中的**物体幻觉**（object hallucination），即模型在生成描述时输出图像中并不存在的物体，损害可靠性与实用性。
- **主流归因**：现有工作普遍将幻觉归因于**视觉注意力不足**——要么文本先验压过视觉聚焦，要么视觉信息处理不当导致显著区域注意力不够。据此衍生出放大/重分配注意力、注入额外视觉引导等大量方法。
- **本文的反直觉发现**：作者以 LLaVA-1.5-7B 为例，在 COCO2014 验证集 500 张图像上统计发现，**真实物体词元与幻觉物体词元在中后层（第 20–27 层，即"图像注意力阶段"）获得的视觉注意力强度基本相当**（Fig.1 定性+定量）。因此幻觉并非"关注得不够多"，而是**"关注了什么、以及为什么关注"**出了问题。
- **核心命题**："Same Attention, Different Truths"——相同的注意力强度下，真实物体与幻觉物体对应区域的语义可解码性截然不同。

## 2. 方法论：Detect–Mitigate 免训练框架

### 2.1 分析基础

- **注意力阶段划分**（Fig.2）：物体词元的图像注意力呈现四阶段——初始化（1–2 层）→ 文本注意力阶段（3–19 层）→ **图像注意力阶段（20–27 层，SIA）**→ 语言组织阶段（28–32 层）；非物体词元对图像的注意力始终很低，可据此区分词元类型。
- **Logit Lens 语义解码**：将 SIA 中高注意力图像 token 的中间层隐状态 $h^{(l)}$ 通过输出头 $W_U$ 投影到词表空间（$p_{lens}=\text{softmax}(W_U h^{(l)})$），发现：
  - 真实物体：高注意力区域可被解码为与目标词语义一致的 token（如 suitcase → "suit"/"lug"）；
  - 幻觉物体：高注意力区域解码结果与目标词**语义不一致**（如 cell phone 对应"地面上的模糊斑块"）。
- **因果干预（掩码实验）**：对 SIA 内平均注意力 top-k 的图像 token 做掩码并重新生成，据此区分两类机制：
  - **视觉不确定性幻觉**（visual uncertainty）：高注意力区域本身模糊/语义混淆（如陶瓷状区域→"bowl"），掩码后幻觉消失；统计显示与第二类比例约 **2:1**（LLaVA-1.5-7B）。
  - **上下文先验幻觉**（contextual prior）：由强共现先验驱动（如厨房场景→"microwave"），掩码后幻觉仍在、注意力漂移到其他区域，且这些区域经 Logit Lens 可正确解码；注意力机制在此更像满足"必须先关注某处"的**程序性 routine**。

### 2.2 检测模块：Logit-Lens Consistency Check（LLCC）

1. **对象词元识别**：计算词元 $o_t$ 在 SIA 各层对全部图像 token 的平均注意力 $A_{img}(o_t)$，超过阈值 $\tau_{attn}$ 判为对象词元，避免对非对象词元做冗余计算。
2. **语义一致性检查**：取 $o_t$ 在 SIA 的 top-k 高注意力图像 token 集合 $\Omega_t$，对每个 token 的隐状态施加 Logit Lens 取最高概率解码词 $v_t^i$；用 WordNet 等相似度函数 $\text{Sim}(o_t, v_t^i)$ 与阈值 $\tau_{sim}$ 比较，低于阈值则判为幻觉。
3. **幻觉类型判定**：掩码高注意力区域后重新生成，若目标词不再出现 → Type 1（视觉不确定性）；若仍出现 → Type 2（上下文先验）。

### 2.3 缓解模块（分类施策）

- **HARM（High-Attention Regions Masking）**——针对 Type 1：将所有幻觉对象词元的 top-k 高注意力图像 token 构造二值掩码 $M$，用均值色或零向量 $\mu$ 替换被掩码区域（$I_{mask}=(1-M)\odot I + M\odot \mu$），再以同一 prompt 重新生成，直接移除不可靠视觉证据。
- **VEED（Visual Evidence Enhanced Decoding）**——针对 Type 2：将最强注意力视觉区域的 Logit Lens 视觉 logits $z_t^{vis}=W_U h(\omega_t^{max})$ 与掩码图像下的解码 logits $z_t^{mask}$ 按系数 $\alpha$ 融合：
  $$p_t=\text{softmax}\big((1-\alpha)\cdot z_t^{vis}+\alpha\cdot z_t^{mask}\big)$$
  $\alpha$ 越小，视觉语义注入越强，用以压制上下文先验、放大真实视觉证据。
- **整体流程**：LLCC 在线检测 → HARM 做类型分类并产出中间输出 → 若存在 Type 2 幻觉，再由 VEED 精修得到最终输出；**全流程 training-free**。

## 3. 实验设计

- **数据集 / Benchmark**：
  - **CHAIR**：COCO2014 验证集随机采样 500 张图像，报告句子级 CHAIR_S 与实例级 CHAIR_I（越低越好）；
  - **AMBER**：1004 张图像、细粒度物体标注，报告生成设置下 CHAIR、Cover（越高越好）、Hal、Cog（越低越好）四项指标。
- **评测模型**：LLaVA-1.5-7B、LLaVA-1.5-13B、Shikra-7B、Qwen2-VL-7B（CHAIR 四个模型；AMBER 三个模型）。
- **检测基线**（Tab.1，500 图 LLaVA-1.5-7B）：Uncertainty Score、InterConf、SVAR；指标 Precision / Recall / F1。
- **缓解基线**（Tab.2、Tab.3）：Greedy、Beam、Nucleus 三种解码策略，以及 VCD、OPERA、DeCo、Devils、PAI 五种代表性方法。
- **关键超参**：$\tau_{attn}=0.15$、$k=3$、$\tau_{sim}=0.8$；Beam $n=3$、Nucleus top-p=0.9、temperature=0.7；对比方法按各自原文设置配对（VCD 配 nucleus、OPERA/DeCo 配 beam、Devils/PAI 配 greedy）。

## 4. 资源与算力

- 文中明确说明：**所有实验在单张 NVIDIA A100 40GB GPU 上完成**。
- **未明确说明**：具体推理时长、每张图的平均耗时/延迟、以及总实验小时数；由于方法是 training-free，不涉及训练算力与训练时长。论文也未给出显存峰值或相对基线的额外开销对比。

## 5. 实验数量与充分性评估

- **实验规模**：
  - 检测实验 1 组（500 张 COCO 图、仅 LLaVA-1.5-7B 上验证，对比 3 个基线）；
  - 缓解实验覆盖 4 个模型 × CHAIR、3 个模型 × AMBER，共约 7 组模型-数据集组合，对比 8 个基线；
  - 机制分析实验（注意力层间统计、Logit Lens 解码可视化、掩码干预、2:1 比例统计）；
  - 文中多处提及"参数实验与消融实验见附录"，**正文未展示**。
- **充分性判断**：
  - **较充分处**：主实验跨模型、跨 benchmark，指标维度较全（幻觉率+覆盖率），且同时报告"缓解后 Cover 是否下降"，对方法公平性有较强说服力；基线的解码策略配对遵循原文设置，比较相对公平。
  - **不足处**：检测模块仅在单一模型上评测；CHAIR 仅用 500 张图，样本量偏小；正文缺失消融（如 $\alpha$、$k$、$\tau$ 敏感性、LLCC 各阶段贡献、HARM 与 VEED 各自贡献）与统计显著性/方差报告；Qwen2-VL 上 DeCo、Devils 结果缺失，跨模型对比不完全对称；未报告推理开销，效率维度的公平性无法评估。

## 6. 主要结论与发现

- **机制层面**：物体幻觉的根因不是视觉注意力"量"的不足，而是**高注意力区域视觉语义与输出词元之间的语义不一致**；且幻觉存在两种异质机制——视觉不确定性（约 2/3）与上下文先验（约 1/3）。
- **检测层面**：LLCC 取得 **P=0.7870、R=0.7955、F1=0.7932**，全面优于 Uncertainty Score（F1 0.6182）、InterConf（0.6811）、SVAR（0.6842）；且是唯一能区分幻觉**因果类型**的方法。
- **缓解层面**：
  - CHAIR 上四模型均取得最佳：LLaVA-1.5-7B 26.8/10.0、LLaVA-1.5-13B 31.3/12.4、Shikra-7B 31.4/12.7、Qwen2-VL-7B 24.0/8.3（对比 PAI 等 SOTA）；
  - AMBER 上 hallucination 率最低（如 LLaVA-1.5-7B CHAIR 2.8、Hal 14.7），同时 **Cover 不降反略有提升**（51.2 vs 原始 51.0），区别于多数基线以牺牲有效内容换取低幻觉；
  - 跨模型、跨规模下相对排名稳定，说明方法具备泛化性。

## 7. 优点与亮点

- **视角新颖且具反证力**：用定量注意力统计+定性热图直接反驳"注意力不足"的通行解释，提出"关注什么/为什么"的问题重述，问题意识清晰。
- **可解释性分析链条完整**：注意力层间剖面 → Logit Lens 语义解码 → 掩码因果干预，层层递进，形成"现象—语义—机制"的闭环证据。
- **因果归因驱动方法设计**：先诊断再施治，HARM 与 VEED 分别对应两类机制，避免"一刀切"策略；VEED 直接复用检测阶段已算出的视觉 logits，计算复用度高。
- **training-free 且即插即用**：无需额外训练数据或微调，可直接叠加在多种 LVLM 上，工程落地成本低。
- **"保内容"的评价取向**：同时关注幻觉率与物体覆盖率，避免以牺牲信息量换取低幻觉的伪提升；掩码只作用于极少量图像 token，VEED 只对 Type 2 触发，对原始表达扰动小。
- **实验覆盖面**：跨 4 个模型、2 个 benchmark、8 个基线，并额外给出两种机制的定量比例，分析较扎实。

## 8. 不足与局限

- **超参依赖与泛化风险**：$\tau_{attn}$、$\tau_{sim}$、$k$、$\alpha$ 均为人工设定，论文仅在 LLaVA 系列上给出经验值；不同架构（尤其 Qwen2-VL 这类不同视觉 token 组织方式）的注意力层分布可能不同，SIA 区间（20–27 层）是否可迁移缺乏系统论证。
- **幻觉类型覆盖有限**：仅处理**物体**幻觉，未涉及属性、关系、计数、动作等幻觉；WordNet 相似度对上下位词/细粒度同义关系的判定可能引入误检或漏检。
- **检测评测不充分**：LLCC 的检测实验只在 LLaVA-1.5-7B 上做，缺少跨模型检测性能与误报率（False Positive）分析，也未评估对正常描述被误删的影响。
- **方法本身的代价未量化**：HARM 需要掩码后**重新生成**，VEED 需要额外的掩码图像前向，均带来额外推理开销，但论文未报告延迟/吞吐对比，实际部署性价比不明。
- **掩码策略较粗糙**：使用均值色或零向量替换，可能破坏图像上下文与邻域语义，在密集场景或多目标图像上存在副作用风险。
- **实验细节披露不足**：消融、参数敏感性、统计显著性（多次采样方差）均置于附录，正文不可见；CHAIR 仅 500 张图，样本量偏小；部分基线在 Qwen2-VL 上缺失导致对比不完全对称。
- **机制比例的普适性**：2:1 的比例只在 LLaVA-1.5-7B 上统计，未说明其他模型是否一致，因而"分类施策"的收益结构在不同模型上可能变化。

（完）

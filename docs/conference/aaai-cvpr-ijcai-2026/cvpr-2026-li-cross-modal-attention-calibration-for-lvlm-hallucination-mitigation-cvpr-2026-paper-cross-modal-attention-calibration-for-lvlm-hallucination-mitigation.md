---
title: Cross-Modal Attention Calibration for LVLM Hallucination Mitigation
title_zh: 面向LVLM幻觉缓解的跨模态注意力校准
authors: "Li, Jiaming, Zhang, Jiacheng, Jie, Zequn, Ma, Lin, Li, Ming, Luo, Xiaonan, Li, Guanbin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Cross-Modal_Attention_Calibration_for_LVLM_Hallucination_Mitigation_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 跨模态注意力校准与模态间解码
tldr: 大视觉语言模型在复杂生成中仍会产生与图像不一致的幻觉，现有对比解码等推理期干预主要针对语言先验，忽略了位置偏置与虚假跨模态关联导致的幻觉。论文提出免训练跨模态注意力校准方法CMAC，设计跨模态解码模块以校准注意力分布、抑制错误的图文关联。实验表明该方法在多个幻觉评测基准上稳定降低幻觉率，同时保持生成质量，为从注意力机制层面理解与缓解跨模态路由缺陷提供了实用手段。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-cross-modal-attention-calibration-for-lvlm-hallucination-mitigation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 785, \"height\": 548}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-cross-modal-attention-calibration-for-lvlm-hallucination-mitigation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 765, \"height\": 610}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-li-cross-modal-attention-calibration-for-lvlm-hallucination-mitigation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 742, \"height\": 609}]"
motivation: 现有推理期干预只关注语言先验，忽视位置偏置与虚假跨模态关联引发的幻觉。
method: 提出免训练的跨模态注意力校准CMAC，并设计模态间解码模块校准注意力分布。
result: 在多个幻觉基准上降低幻觉率并保持生成质量。
conclusion: 注意力层面的跨模态校准是缓解幻觉的有效且通用途径。
---

## Abstract
Large vision-language models (LVLMs) have shown remarkable capabilities in visual-language understanding. Despite their success, LVLMs still suffer from generating hallucinations in complex generation tasks, leading to inconsistencies between visual inputs and generated content. To address this issue, some approaches have introduced inference-time interventions, such as contrastive decoding, to reduce overreliance on language priors. However, these approaches overlook hallucinations stemming from position bias and spurious inter-modality correlations. In this paper, we propose a Cross-Modal Attention Calibration (CMAC) method to mitigate hallucinations in LVLMs in a training-free manner. In this method, we design an Inter-Modality Decoding (IMD) module to alleviate hallucination by a novel contrastive decoding mechanism. IMD masks the value vectors associated with significant cross-modal attention weights as distortion, which addresses both uni-modality overreliance and misleading inter-modality correlations. Additionally, a Cross-Modal Position Calibration (CMPC) module shrinks the position gap of image tokens, alleviating the position bias in cross-modal attention. Experimental results on diverse hallucination benchmarks validate the superiority of our method over existing state-of-the-art techniques in reducing hallucinations for LVLM. Our code will be available.

---

## 论文详细总结（自动生成）

# 论文总结：Cross-Modal Attention Calibration for LVLM Hallucination Mitigation（面向LVLM幻觉缓解的跨模态注意力校准）

---

## 1. 核心问题与整体含义（研究动机与背景）

- **核心问题**：大视觉语言模型（LVLM）在复杂生成任务中仍会产生"幻觉"——生成文本语义通顺但与图像内容不一致，严重影响其在图像描述、视觉问答等场景中的可靠性。
- **现有方法的局限**：当前主流的免训练推理期干预方法——对比解码（Contrastive Decoding, CD）——通过扭曲输入（如对视觉特征加噪、剪枝图像token、改写文本指令）来抑制语言先验的过度依赖，但存在两个被忽视的缺陷：
  1. **无法区分真实视觉依据与虚假跨模态关联**：LVLM从网络数据中学到表面共现关系（如"食物"与"餐桌"），即使图中没有餐桌也可能因出现食物而幻觉出餐桌。现有CD方法全局扭曲视觉输入，无法隔离和惩罚这类虚假关联。
  2. **跨模态注意力存在系统性位置偏置**：由于LVLM解码器中的旋转位置编码（RoPE），模型在自回归生成时天然更关注图像token序列的后部，导致图像前部对应的对象更易被忽略或幻觉。
- **研究意义**：论文从注意力机制层面剖析了幻觉产生的两类根源（虚假跨模态关联 + 位置偏置），提出免训练校准框架CMAC，为理解与缓解LVLM跨模态路由缺陷提供了新视角。

---

## 2. 提出的方法论

### 核心思想
CMAC（Cross-Modal Attention Calibration）是一个**免训练**的推理期框架，包含两个模块：**IMD（Inter-Modality Decoding）** 与 **CMPC（Cross-Modal Position Calibration）**，分别针对虚假跨模态关联和位置偏置。

### 关键技术细节

#### （1）IMD（模态间解码）

- **问题定位**：现有CD通过输入扰动制造"幻觉分布"，但扭曲过于粗糙；IMD改为在**注意力层面**进行精细干预。
- **跨模态段提取**：从注意力logits $A^l \in \mathbb{R}^{(n+m)\times(n+m)}$ 中分离出跨模态段：
  $$A^l_{cross} = A^l[m_b+n : m+n,\ m_b : m_b+n]$$
  即后续文本token与图像token之间的注意力权重。
- **自适应显著注意力掩码**：以均值阈值筛选高注意力权重：
  $$M_{cross} = \mathbb{I}(A^l_{cross} > \mu(A^l_{cross}))$$
  其中 $\mu(\cdot)$ 为均值，$\mathbb{I}$ 为指示函数；随后零填充为全局掩码 $M$。
- **Value向量扭曲**：对高跨模态注意力权重对应的value向量，用**逐维度均值** $\mu(V)$ 替代（而非加噪或剪枝），形成扭曲的注意力输出：
  $$\tilde{O} = (M \cdot A)\mu(V) + ((1-M)\cdot A)V$$
  即：仅扭曲高权重的跨模态交互，保留低权重交互与模态内知识交换。
- **对比解码**：分别计算原始logits $l_t$ 与扭曲logits $\tilde{l}_t$，按对比解码公式融合：
  $$p_\theta(Y_t|T,X) = \text{softmax}((1+\alpha)l_t - \alpha \tilde{l}_t)$$
  超参数 $\alpha = 3$。

#### （2）CMPC（跨模态位置校准）

- **问题定位**：RoPE位置编码下，图像token的位置索引跨度大，文本token倾向于更多关注图像序列后部，前部被忽视。
- **位置索引缩放**：将原始位置索引 $P = [\{i\}_{i=1}^{m+n}]$ 替换为精炼索引：
  $$P_c = [\{i\}_{i=1}^{m_b},\ \{m_b + i\gamma\}_{i=1}^{n},\ \{i + n\gamma\}_{i=m_b+1}^{m}]$$
  其中 $\gamma$ 为缩放因子（实验取 $\gamma = 2$），从而缩小图像token在旋转矩阵中的角度差距。
- **注意力logits替换**：用缩放位置计算新的注意力logits $A^c$，并将跨模态部分替换原logits：
  $$\tilde{A}^l_{i,j} = \begin{cases} A^c_{i,j}, & \text{若 } j > m_b+n \text{ 且 } m_b+n > i \ge m_b \\ A^l_{i,j}, & \text{其他} \end{cases}$$
  该修正同时应用于原始输入与扭曲输入的估计。

### 算法流程（文字版）
1. 前向传播得到原始注意力矩阵与输出 → 2. 提取跨模态段，生成显著注意力掩码 → 3. 用均值扭曲高权重value向量得到 $\tilde{O}$ → 4. 同时用CMPC缩放位置索引并替换跨模态注意力logits → 5. 分别计算原始与扭曲logits，做对比解码融合 → 6. 输出最终token。

---

## 3. 实验设计

### 数据集 / 场景
| 数据集 | 用途 | 设置 |
|---|---|---|
| **POPE** | 对象存在性幻觉的二分类VQA评估 | 9个子集（MS-COCO、AOKVQA、GQA × Random/Popular/Adversarial负采样）；每子集500图×6问 |
| **CHAIR** | 图像描述任务的长序列幻觉评估 | MS-COCO验证集随机500图，prompt为"Please describe this image in detail" |
| **MME** | 综合能力与多类型幻觉评估 | 14个子任务；重点报告幻觉子集（对象存在、计数、位置、颜色）及MME全集 |

### 评估模型
- **LLaVA-1.5**、**InstructBLIP**、**Qwen-VL**（均以Vicuna 7B为语言模型）

### 对比方法
- 标准解码（Baseline）、**VCD**、**ICD**、**OPERA**、**PAI**

### 评估指标
- POPE：Accuracy、F1
- CHAIR：$C_i$（对象级）、$C_s$（句子级）、Recall、F1
- MME：各子任务分数及总分

### 采样设置
- 同时考察 **greedy search** 与 **nucleus sampling**（top-p=1）

---

## 4. 资源与算力

- **论文未明确说明**所使用的GPU型号、数量、训练时长或推理耗时等具体算力信息。
- 由于CMAC是**免训练（training-free）**方法，不存在训练阶段算力消耗；但推理阶段的额外计算开销（对比解码需两次前向）文中也未给出定量报告，仅定性声称"因视觉部分注意力过程不变，key/value可直接从原始前向获取，推理速度快于其他CD方法"。

---

## 5. 实验数量与充分性

### 实验规模概览（约10+组）
- **主实验**：POPE（3模型 × 6种采样/策略设置）、CHAIR（3模型 × 2采样方式）、MME幻觉子集（3模型 × 4类任务）、MME全集14子任务（Figure 4）
- **消融实验**：
  1. 模块消融：IMD、CMPC单独及组合（Table 4）
  2. 扭曲方式消融：Attention mask / Value noise addition / Value mask（Table 5）
  3. 虚假跨模态关联分析：共现对象有无对比的TNR/FNR（Figure 5）
  4. 位置偏置分析：图像token前/中/后部的幻觉分布（Table 6）

### 充分性与客观性评价
- **优点**：覆盖3个主流LVLM、3个基准、多种采样策略，消融链完整（模块→扭曲方式→机理分析），对两个核心动机均有专门验证实验，实验设计较为系统。
- **需注意**：部分对比方法结果"复制自原论文或基于官方代码复现"，复现条件可能存在差异；OPERa部分设置缺失（表中以"-"标注），横向比较的完全公平性有限。

---

## 6. 主要结论与发现

1. **性能优越**：CMAC在POPE、CHAIR、MME上均稳定优于VCD、ICD、PAI、OPERA等SOTA方法；在greedy search这一对分布更敏感的设置下仍保持领先，体现泛化能力。
2. **IMD贡献最大**：单独加入IMD带来约+5.12% Accuracy与+5.34% F1提升；CMPC在此基础上进一步带来约+1.02% F1提升。
3. **扭曲策略更优**：Value mask（均值替代）优于attention mask与value noise addition，说明修改注意力权重会导致对图像区域幻觉的高估/低估。
4. **机理验证**：
   - 统计显著的跨模态共现关系确实显著提高幻觉率（TNR与FNR均上升），CMAC可同时降低两类幻觉；
   - 基线幻觉集中在图像token前部（Head 28% vs Tail 15%），加入CMPC后分布更均匀（Head降至11%）。
5. **任务边界**：CMAC在感知类任务上提升显著，但在数值计算、文本翻译等依赖语言推理的任务上收益有限（作者也如实承认）。

---

## 7. 优点

- **视角新颖**：首次明确指出并系统处理"虚假跨模态关联"与"位置偏置"两类被现有CD方法忽视的幻觉根源，问题洞察有深度。
- **干预精细**：IMD在注意力层面选择性扭曲高权重跨模态value向量，避免全局输入扭曲带来的粗粒度问题；且不改变注意力权重本身，估计更精确。
- **免训练、可即插即用**：无需额外数据或微调，兼容多种LVLM架构，实用性强。
- **推理效率设计**：视觉部分注意力过程不变，key/value可复用原始前向结果，相对其他CD方法有速度优势。
- **实验闭环完整**：不仅有性能对比，还专门设计了针对虚假关联（共现分析）与位置偏置（分位置统计）的机理验证实验，支撑动机。
- **诚实报告局限**：主动指出在语言推理类子任务上效果有限。

---

## 8. 不足与局限

- **算力与开销未量化**：未报告GPU资源、推理延迟或对比解码双前向带来的实际计算成本，效率优势仅为定性描述。
- **超参数敏感性**：$\alpha=3$、$\gamma=2$ 为经验设定，未提供敏感性分析，不同模型/任务下的最优值可能不同。
- **模型覆盖有限**：仅在Vicuna-7B规模的语言解码器上验证（LLaVA1.5、InstructBLIP、Qwen-VL），未涉及更大规模或不同架构（如MoE、非RoPE编码）模型。
- **任务覆盖偏差**：评测集中在英文基准与对象级/属性级幻觉，对中文、多图、视频、长文档等场景未涉及；MME全集上在数值计算、文本翻译等任务表现不佳。
- **基准与复现公平性**：部分对比方法结果来自原论文或复现，OPERa在多设置下缺失数据，横向比较存在一定不完全公平风险。
- **CMPC机理阐释略简**：对RoPE位置偏置的数学分析主要放在补充材料，正文对缩放因子γ如何影响全局语义关系的讨论较少。
- **位置偏置的通用性**：CMPC假设固定线性缩放可缓解偏置，但对不同分辨率、不同图像token数量的适应性未充分讨论。

---

（完）

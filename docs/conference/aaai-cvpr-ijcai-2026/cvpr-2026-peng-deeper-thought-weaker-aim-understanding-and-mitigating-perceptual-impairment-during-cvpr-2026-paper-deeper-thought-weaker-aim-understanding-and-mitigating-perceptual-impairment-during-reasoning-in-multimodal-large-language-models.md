---
title: "Deeper Thought, Weaker Aim: Understanding and Mitigating Perceptual Impairment during Reasoning in Multimodal Large Language Models"
title_zh: 思之愈深，视之愈浅：理解并缓解多模态大模型推理中的感知退化
authors: "Peng, Ruiying, Wu, Xueyu, Lei, Jing, Hou, Lu, Ma, Yuanzheng, Li, Xiao-Hui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Peng_Deeper_Thought_Weaker_Aim_Understanding_and_Mitigating_Perceptual_Impairment_during_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 注意力分散导致推理过程中视觉感知受损与关键区域失焦
tldr: 该文指出多模态大模型在长链推理模式下会出现视觉感知受损，即在视觉问答中逐渐脱离与问题相关的图像区域。作者通过分析注意力图发现，推理提示显著降低了模型对关键区域的注意，并揭示图像Token总体注意力与空间分散度之间的强相关关系。据此提出缓解方案以约束注意力漂移，实验显示在多种推理设置下感知表现得到恢复，为理解推理与感知的权衡提供了新视角。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1012, \"height\": 848}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 2681, \"height\": 1843}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 3803, \"height\": 1297}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 3739, \"height\": 1656}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-peng-deeper-thought-weaker-aim-understanding-and-mitigating-perceptual-impairment-during-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 5047, \"height\": 2623}]"
motivation: 多模态大模型在长步推理时视觉注意力分散，导致对关键图像区域的感知能力下降。
method: 通过注意力图分析定位注意力分散现象，揭示其与空间分散度的相关性并提出缓解策略。
result: 实验表明推理提示显著削弱关键区域注意力，所提方法可恢复部分细粒度感知表现。
conclusion: 该工作揭示了推理深度与视觉聚焦之间的权衡，为缓解感知退化提供依据。
---

## Abstract
Multimodal large language models (MLLMs) often suffer from perceptual impairments under extended reasoning modes, particularly in visual question answering (VQA) tasks. We identify attention dispersion as the underlying cause: during multi-step reasoning, model's visual attention becomes scattered and drifts away from question-relevant regions, effectively "losing focus" on the visual input. To better understand this phenomenon, we analyze the attention maps of MLLMs and observe that reasoning prompts significantly reduce attention to regions critical for answering the question. We further find a strong correlation between model's overall attention on image tokens and the spatial dispersiveness of model's attention within the image. Leveraging this insight, we propose a training-free Visual Region-Guided Attention (VRGA) framework that selects visual heads based on an entropy-focus criterion and reweights their attention, effectively guiding the model to focus on question-relevant regions during reasoning. Extensive experiments on vision-language benchmarks demonstrate that our method effectively alleviates perceptual degradation, leading to improvements in visual grounding and reasoning accuracy, while offering interpretable insights into how MLLMs process visual information.

---

## 论文详细总结（自动生成）

# 论文总结：Deeper Thought, Weaker Aim（思之愈深，视之愈浅）

> **出处**：CVPR 2026，作者来自清华大学深圳国际研究生院、华为技术有限公司、国防科技大学测试中心

---

## 1. 核心问题与研究动机

- **现象**：多模态大模型（MLLM）在采用长链思维链（CoT）推理时，VQA 任务的准确率反而不如直接作答，即存在"推理越深、感知越弱"的悖论。
- **既有解释的不足**：先前工作把这种退化归因于"推理链中感知能力下降"，并提出通过工具提取图像区域、或在推理步骤中注入图像 token 来补救。
- **本文的新观察**：作者在 TextVQA 上分析失败案例，发现**多数失败样本的感知描述本身是正确的**，却仍给出错误最终答案。这说明问题不在"看到了什么"，而在"如何处理"——是**注意力分配**问题。
- **核心诊断**：CoT 提示（如"think step by step"）导致视觉注意力**空间上分散**，漂离与问题相关的图像区域，模型在推理中"失去焦点"。
- **研究问题**：
  1. CoT 提示是否系统性地使注意力远离问题相关区域，且该分散与答案准确率相关？
  2. 在注意力头层级，视觉接地能力强的头是否同时具备更集中的空间注意力模式？

---

## 2. 方法论：VRGA（Visual Region-Guided Attention）框架

### 2.1 核心思想
- 免训练（training-free）、推理时动态干预：先用注意力统计自动识别"视觉聚焦头"并定位问题相关区域，再在生成阶段对这些头的注意力做定向重加权，从而在不修改输入、不重新训练的前提下恢复视觉接地。

### 2.2 关键分析指标（第 3 节）
- **RRAR（相关区域注意力比例）**：衡量某头对问题相关区域（真值框 $B$）相对于整幅图像平均的注意力倍数，$\Gamma^{(l,h)} = \frac{\frac{1}{|B|}\sum_{i\in B} a_i}{\frac{1}{|V|}\sum_{j\in V} a_j}$。$\Gamma>1$ 表示更聚焦于相关区域。
- **图像注意力比例 $R_{img}$**：该头分配给视觉 token 的注意力占全部 token 的比例，刻画"看图像多少"。
- **图像注意力熵 $H_{img}$**：对视觉 token 内的归一化注意力求熵，刻画"看图像多散"（熵低=空间集中）。

### 2.3 核心发现（支撑方法）
- 正确样本在各层、各模型上均具有更高 RRAR；CoT 提示下 $\Gamma_{reason} < \Gamma_{direct} < \Gamma_{region-guided}$。
- $R_{img}$ 与 $H_{img}$ 呈**强线性关系** $R_{img}=k\cdot H_{img}+b$，5 个模型 Pearson $r>0.9$、截距 $|b|<0.1$；真正聚焦相关区域的头位于 $R_{img}$-熵 空间的**左上区域**（高图像注意力 + 低熵）。
- 结论：**高图像注意力本身不等于有效视觉处理**，必须同时空间集中。

### 2.4 第一阶段：问题相关区域定位
1. **自适应头选择（Entropy–Focus Criterion, EFC）**：定义熵-焦点比 $EFR = H_{img}/R_{img}$，结合 $R_{img}$ 选出"视觉聚焦头"集合 $H_v$（高 $R_{img}$、低 EFR）。
2. **抑制注意力噪声（背景头减法）**：在早期层识别"背景视觉头"集合 $H_b$（低图像注意力、空间分散），用于捕捉跨头一致出现的非信息性 sink token；构造精炼注意力图：
   $$A_{refined} = \mathrm{Norm}\Big(\tfrac{1}{|H_v|}\sum_{h\in H_v}A_h - \lambda\cdot\tfrac{1}{|H_b|}\sum_{h\in H_b}A_h\Big)$$
3. **区域选取**：在 $A_{refined}$ 中超过阈值 $\tau$ 的视觉 token 构成问题相关 token 集合 $T_q$。整个定位过程**无需真值框标注**。

### 2.5 第二阶段：生成阶段注意力重加权
- **验证头的角色**：将选中头对视觉 token 的注意力置零（masking）做因果验证，结果显示准确率大幅下降，说明所选头确实承载关键视觉证据。
- **重加权**：仅对 $H_v$ 中的头，在生成响应时将 $T_q$ 内 token 的注意力权重乘以 $(1+\gamma)$，其余保持不变，最后重新归一化以保持注意力总量。设计意图是"只在需要处做选择性、上下文感知的增强"，避免全局注入无关视觉细节。

---

## 3. 实验设计

- **分析用数据集**：
  - TextVQA：1,450 样本（三种提示策略对比：Direct / Reason / Region-Guided）；头级分析用 1,500 样本；头部 mask 实验亦用 TextVQA。
- **主评测基准**（3 个，均偏视觉推理/幻觉诊断）：
  - **MMStar**（真实视觉推理能力）
  - **HallusionBench**（语言幻觉与视觉错觉）
  - **HaloQuest**（视觉幻觉与推理）
- **基座模型**：Qwen3-VL-30B、Qwen2.5-VL-3B、Qwen2.5-VL-7B、Qwen2-VL-7B（每个都对比 baseline 与 +VRGA）。
- **对比方法**：CCoT（结构化组合推理）、ICoT（交错模态 CoT），以及各模型原始基线。
- **评测指标**：
  - 二元正确性 $A\in\{0,1\}$
  - 无关度 $I\in[0,1]$
  - 综合分数 $S = A\times(1-\alpha I)$（$\alpha$ 为惩罚系数）

---

## 4. 资源与算力

- **论文未明确说明**所用 GPU 型号、数量、训练/推理时长或显存开销。
- 可推断的事实：方法本身是 **training-free**（无训练阶段），因此不涉及训练算力；但推理时需读取注意力张量并做头级统计与重加权，**额外推理开销未在文中量化**（如相对基线的时延/显存增幅）。这一点属于报告的空白。
- 分析阶段规模为 5–7 个模型 × 1,450–1,500 样本量级的注意力统计，属于中等规模实验，但具体硬件环境未披露。

---

## 5. 实验数量与充分性

**实验组数概览**：
- 跨模型注意力分析：7 个模型 × 3 种提示策略 × 1,450 样本（层/头级 RRAR，Fig.2、Fig.3）。
- 头级线性回归统计：5 个模型 × 1,500 样本（Table 1）。
- 头部 masking 因果验证：3 个模型 × 3 种掩码策略（Random / Low-Visual / EFR-Guided）+ 基线（Table 2）。
- 主基准实验：4 个模型 × 3 个基准 ×（基线、VRGA、部分模型加 CCoT/ICoT）（Table 3）。
- 头选择消融：EFR+R_img vs 仅 R_img vs 层平均（Fig.4 右）。

**充分性与客观性评估**：
- **优点**：跨 7 个模型、多尺度（2B/3B/4B/7B/30B）、多架构的注意力分析覆盖面较好；头部 mask 实验提供了因果性证据；与 CCoT/ICoT 的对比使"注意力重加权"路线与"延长/结构化推理"路线可比。
- **不足**：
  - 主基准实验仅覆盖 4 个模型，且全部来自 **Qwen 系列**，对 LLaVA、Gemma、Ovis 等其他架构缺少端到端性能验证（这些架构只出现在分析部分）。
  - Table 3 存在若干**缺失数据**（以"//"占位），部分模型-基准组合未报告，削弱横向对比完整性。
  - 与 training-based 方法（ICoT/DeepEyes 等）的对比数量有限，且未与更多推理模式（如更长 CoT）系统性对照。
  - 超参数（$\lambda$、$\tau$、$\gamma$、$\alpha$）的敏感性分析未在正文给出。
  - 指标中的 $\alpha$ 惩罚系数取值未清晰说明，可能影响综合分数的可复现性。

---

## 6. 主要结论与发现

1. **机制层面**：CoT 提示系统性地**分散视觉注意力**、降低对问题相关区域的 RRAR，且 RRAR 与答案正确率正相关——这为 CoT 导致的 VQA 性能退化提供了机制性解释。
2. **头层级洞察**：$R_{img}$ 与 $H_{img}$ 存在跨模型稳健的强线性相关（$r>0.9$，截距近 0）；**仅有"高图像注意力 + 空间集中"的头才真正处理问题相关视觉信息**，单纯高图像注意力不足以保证有效视觉处理。
3. **方法有效性**：VRGA 在三个基准、多种模型尺度上稳定提升综合分数（约 1–6 分）；提升主要来自**无关推理显著减少**（如 Qwen2.5-VL-3B 在 HaloQuest 上 $I$ 从 0.601 降至 0.405），准确率提升在部分设置中较为温和。
4. **可解释性**：注意力图可视化直观展示了 Direct / Region-Guided / Reason 三种策略下的聚焦差异，提供对 MLLM 视觉信息处理的可解释洞察。
5. **未来方向**：作者提出用强化学习训练模型实现"视觉接地的推理"，以超越事后注意力重加权。

---

## 7. 优点与亮点

- **问题诊断精准**：区分"感知缺失"与"注意力分配失当"，纠正了此前对 CoT 退化的归因偏差，洞察新颖且有说服力。
- **免训练、即插即用**：不修改输入、不重新训练、不全局注入视觉 token，保留推理流畅性，工程落地门槛低。
- **无监督的头识别准则**：利用 $R_{img}$–$H_{img}$ 线性关系在推理时自动识别视觉头，无需真值框；并在 5 个模型上验证了该关系的跨架构稳健性。
- **细致的粒度和干预设计**：将分析从层级推进到头级；用"背景头减法"显式处理 attention sink 噪声，用 masking 做因果验证，方法论链条完整（诊断→识别→干预→验证）。
- **跨尺度泛化验证**：覆盖 2B 到 30B 模型与多代 Qwen 架构，并给出可解释的注意力可视化。
- **指标设计兼顾答案与推理忠实度**：引入无关度 $I$ 与综合分数 $S$，比单一准确率更能反映幻觉与推理漂移。

---

## 8. 不足与局限

- **模型覆盖偏窄**：端到端主实验只在 Qwen 系列上进行；LLaVA-1.5、Gemma-3、Ovis2.5 等仅用于注意力分析，未验证 VRGA 在异构架构上的性能增益。
- **准确率增益有限**：部分设置下（如 MMStar 上 Qwen2.5-VL-7B）准确率几乎持平或略降，主要收益来自"无关度下降"；综合分数的提升依赖于 $\alpha$ 的选取，存在指标依赖风险。
- **超参数与敏感性缺失**：$\lambda$（背景减法强度）、$\tau$（token 阈值）、$\gamma$（增强系数）、$\alpha$（惩罚系数）的取值与敏感性分析未充分报告，复现与调参成本存疑。
- **计算开销未量化**：需要获取并处理注意力张量、做头级统计与两阶段聚合，推理时延与显存增量未讨论。
- **依赖白盒注意力**：方法要求可访问内部注意力图，对仅提供 API 的闭源 MLLM 不适用。
- **数据完整性问题**：Table 3 中存在多处缺失值（"//"），部分模型-基准组合无结果，横向比较的公平性受一定影响。
- **分析所用真值框**：RRAR 与头级分析依赖 TextVQA 的 ground-truth 边界框；虽推理时不需要标注，但"相关区域"概念本身在分析中依赖标注，可能引入数据集特定偏差。
- **推理长度控制未涉及**：论文强调 CoT 提示导致注意力分散，但未讨论在更长推理链（如 R1 类长思考）下的表现，也未给出与"控制推理长度"类方法的直接对比。
- **因果性证据范围有限**：masking 实验证明所选头重要，但"重加权即可恢复"的因果链条主要通过基准指标间接体现，缺少对注意力重加权后机制变化的更深层验证。

---

（完）

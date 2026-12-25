---
title: "RIVS: Mitigating Hallucination in Large Vision-Language Models via Representation Intervention on Visual Grounding Shift"
title_zh: RIVS：基于视觉定位偏移表征干预的大视觉语言模型幻觉缓解
authors: "Xuanyu Yin, Xiaoye Qu, Wei Wei"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://www.ijcai.org/proceedings/2026/0094.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 基于视觉注意力偏移的表征干预缓解幻觉
tldr: 大视觉语言模型的物体幻觉问题多依赖训练或解码策略缓解，但对生成过程中内部表征如何演化缺乏探索。论文从动态表征偏移视角出发，设计自适应阈值方法定位生成中的视觉注意力骤降点，发现幻觉token往往伴随视觉注意力衰减，并提出基于视觉定位偏移的表征干预方法RIVS。实验表明在多个基准上有效降低幻觉并提升视觉定位一致性，为从内部表征机制理解跨模态信息路由提供新视角。
source: IJCAI-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 6069, \"height\": 2469}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 500, \"height\": 375}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 1256, \"height\": 389}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 500, \"height\": 333}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 1256, \"height\": 390}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1259, \"height\": 394}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 314, \"height\": 436}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 314, \"height\": 431}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-94/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 314, \"height\": 431}]"
motivation: 现有幻觉缓解方法依赖训练或解码策略，缺乏对生成中内部表征演化的机制性探索。
method: 用自适应阈值定位视觉注意力骤降点，并提出基于视觉定位偏移的表征干预方法。
result: 在多个幻觉基准上降低幻觉率并提升视觉定位一致性。
conclusion: 从内部表征动态视角揭示了幻觉与视觉注意力衰减的关联。
---

## Abstract
Large Vision-Language Models (LVLMs) demonstrate powerful generative capabilities yet remain prone to object hallucinations. Most existing methods mitigate this issue through training or decoding strategies, but provide limited exploration of how hallucinations arise from internal representations during generation. 
In this work, we study hallucination from the perspective of dynamic representation shift during generation and propose Representation Intervention based on Visual Grounding Shift (RIVS). Specifically, we first design an adaptive threshold-based method to identify visual attention drop points within the generation, finding that hallucinated tokens usually occur with decay of visual attention. Based on this observation, we construct a hallucination-related subspace from representation differences around these points on a small calibration set, without constructing contrast samples or extra supervision. 
During inference, we leverage the resulting hallucination-related subspace to perform an online projection-based intervention on intermediate hidden states to suppress the hallucination-related directions, mitigating hallucinations while preserving language quality.
Our RIVS is training-free and computationally efficient. Experiments on four hallucination and two reasoning datasets demonstrate that RIVS consistently reduces hallucinations in both long and short sequence generation tasks.

---

## 论文详细总结（自动生成）

# RIVS 论文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：大视觉语言模型（LVLM）在图像理解、多模态推理等任务上表现强劲，但仍普遍存在**物体幻觉**（object hallucination），即生成图像中并不存在的物体、属性或关系，尤其在开放式生成场景中严重影响可靠性。
- **现有方法局限**：
  - **训练类方法**（数据分布重构、反事实样本、对比学习目标）计算开销大、扩展性受限；
  - **推理类方法**（对比解码 VCD/HALC/SID/VASparse、过度信任惩罚 OPERA、注意力重加权 VAF）虽轻量但**可解释性有限**，且多为对输出分布的"事后矫正"；
  - **后处理类方法**需额外模型或校正器，增加计算复杂度；
  - **表征工程类方法**（如 VTI）依赖正/负对比样本、先验信息或精心设计的对比数据，对"幻觉如何在自回归生成过程中从内部表征中涌现"缺乏机制性探索。
- **论文核心命题**：从**生成过程中动态表征偏移**的视角重新审视幻觉——观察发现视觉注意力随生成推进逐渐衰减，幻觉 token 往往出现在视觉注意力**显著骤降点**之后，意味着模型内部表征正从"视觉定位（visually grounded）"漂移向"语言主导（language-dominated）"状态。
- **整体含义**：RIVS 将"幻觉缓解"转化为对内部表征空间中**幻觉相关方向的在线投影抑制**问题，属于训练无关（training-free）、计算高效的机制性干预框架，为理解 LVLM 跨模态信息路由提供新视角。

---

## 2. 方法论

### 2.1 核心思想
两阶段框架：**（一）表征偏移识别**——用小规模校准集定位视觉注意力骤降点，提取骤降点前后的隐状态差异向量，聚合构建低维"幻觉相关子空间"（无需对比样本、无需额外监督）；**（二）表征干预**——推理时对中间层隐状态做轻量投影，将表征从幻觉相关子空间"推离"。

### 2.2 关键技术细节

**（a）视觉注意力轨迹与骤降点检测（自适应阈值）**
- 对第 $l$ 层、生成步 $t$，计算生成 token 对视觉 token 集合 $I$ 的平均注意力权重（跨注意力头平均）：$m_t^{(l)} = \frac{1}{|I|}\sum_{h}\sum_{k\in I} A^{(l,h)}_t[y_t,k]$。
- 对整条轨迹做标准化（减均值除标准差+$\epsilon$），再施加**高斯平滑**抑制噪声，得到 $\hat{m}^{(l)}$。
- 计算一阶离散导数 $\Delta^{(l)}(t)=\hat{m}^{(l)}_t-\hat{m}^{(l)}_{t-1}$，负值表示注意力下降。
- 定义自适应阈值 $\tau^{(l)}$ 为导数分布的 **$\gamma$ 分位数（通常 $\gamma=0.1$）**；取**最早**满足 $\Delta^{(l)}(t)\le \tau^{(l)}$ 的步作为显著骤降点 $t_\star^{(l)}$；若无满足点，则取导数最小值处作为最显著转折点。

**（b）差异向量提取**
- 以骤降点为锚，取前窗 $B=\{t_\star-w,\dots,t_\star-1\}$ 与后窗 $A=\{t_\star,\dots,t_\star+w-1\}$（窗宽 $w$），分别对隐状态求均值 $\bar{h}_{pre},\bar{h}_{post}$。
- 归一化差异向量：$d^{(l)}=(\bar{h}_{post}-\bar{h}_{pre})/\|\bar{h}_{post}-\bar{h}_{pre}\|_2$，刻画视觉定位不稳引发的表征漂移方向。

**（c）线性可分性验证（LAT 范式）**
- 在 MSCOCO 上做**线性探针**：以差异向量为输入、以锚点后是否发生幻觉为二值标签，训练逻辑回归，5 折交叉验证；第 25 层结果 **AUC 81.67、准确率 73.79**，显著优于标签打乱、特征打乱、随机噪声等对照（$p<0.001$），说明幻觉相关信息在差异向量中**线性可分离**。

**（d）幻觉子空间构建**
- 跨多层集合 $\mathcal{L}$ 与 $N$ 个校准样本收集差异向量，拼接为矩阵 $D\in\mathbb{R}^{M\times d}$（$M=N\times|\mathcal{L}|$），做中心化后 **SVD/PCA**，取前 $k$ 个右奇异向量构成视觉幻觉子空间 $U_{vis}=[v_1,\dots,v_k]$。

**（e）语言子空间与正交约束**
- 仅用文本输入收集隐状态并做 PCA，得到语言主导子空间 $U_{lang}$。
- 正交化：$U_{hall}=U_{vis}-\beta\, U_{lang}(U_{lang}^{\top}U_{vis})$，再归一化；$\beta\in[0,1]$ 控制正交约束强度，以在抑制视觉漂移时**不破坏语言语义结构**。

**（f）在线投影干预**
- 对 $l\in\mathcal{L}$ 的隐状态：$H'^{(l)}=H^{(l)}-\alpha\cdot H^{(l)}U_{hall}U_{hall}^{\top}$，$\alpha$ 控制干预强度；**无需重训练、无需修改权重**，仅增加一次投影运算。

**（g）实现超参**：校准样本 $N=100$，$k=3$，$\alpha=0.1$；$\beta$ 分别为 0.5/0.8/0.2/1.0，窗宽 $w$ 分别为 100/6/100/100（对应 LLaVA-1.5、InstructBLIP、Qwen-VL、Qwen2.5-VL）。

---

## 3. 实验设计

- **模型（均为 7B）**：LLaVA-1.5、InstructBLIP、Qwen-VL、Qwen2.5-VL。
- **幻觉基准（4 个）**：
  - **CHAIR**（MSCOCO val2014 随机 500 图，prompt "Please describe this image in detail."，max new tokens 512；指标 CS/CI↓、Recall↑、Length）；
  - **POPE**（MSCOCO，random/popular/adversarial 三设置，报告平均 Acc/F1↑）；
  - **AMBER**（生成+判别双任务，报告 CHAIR、Cover、Hal、Cog、Acc/P/R/F1 及 AMBER Score↑）；
  - **MME**（10 项感知子任务，报告幻觉子集分数与总分）。
- **推理/综合能力基准（2 个）**：**ScienceQA**（准确率）、**MM-Vet**（GPT-4 打分）。
- **对比方法**：Greedy 解码、VCD、OPERA、HALC、SID、VTI、VAF、VASparse（均用原论文默认设置与开源代码复现）。
- **消融设计（表 7）**：① 随机差异向量；② 随机正交基构成的随机子空间；③ 随机位置提取差异向量；④ 不做语言正交化的视觉子空间；⑤ 投影**放大**（加而非减）。

---

## 4. 资源与算力

- 论文**未明确报告**训练/推理所使用的 GPU 型号、数量或训练时长（该方法为 training-free，仅需小规模校准集前向推理，理论上开销很低）。
- 仅提供了**效率对比图（Fig. 4）**：在 LLaVA-1.5、max new tokens=512 设置下，以 token-by-token 方式测量**推理延迟（对数坐标，约 0.02–2.56 秒区间）与 GPU 显存占用（约 14000–22000 MB 区间）**，气泡面积对应 POPE F1；结果显示 RIVS 在推理速度与显存占用上均具优势。
- **结论**：算力细节（硬件规格、校准耗时、总 GPU 小时数）缺失，仅能推断方法本身极轻量。

---

## 5. 实验数量与充分性

- **实验规模概览**：
  - 主结果表 6 组（CHAIR、POPE、MME、AMBER、Qwen 系列、推理基准）+ 消融表 1 组 + 效率图 1 组 + 线性探针对比图 1 组，共约 **8–9 组定量实验**，覆盖 4 个模型、6 个基准。
- **充分性评价**：
  - **较充分之处**：覆盖长序列生成（CHAIR/AMBER 生成任务）与短序列判别（POPE/MME）两类场景；兼顾幻觉指标与推理能力（ScienceQA/MM-Vet），验证"不牺牲能力"；消融从差异向量随机性、子空间随机性、位置随机性、正交约束必要性、投影方向正负 5 个角度系统拆解，逻辑闭环较好；探针实验带统计显著性检验（$p<0.001$）。
  - **不够充分之处**：
    - 缺少对关键超参（$k$、$\alpha$、$\beta$、$w$、$N$、阈值分位数 $\gamma$）的**敏感性分析**，而 $\beta$ 与 $w$ 在不同模型上取值差异较大（0.2–1.0；6–100），调参依赖性与可迁移性未讨论；
    - 未报告主结果的方差/多次运行置信区间；
    - 部分基线在部分模型上缺失（表中"-"），VTI 仅在 LLaVA-1.5 上对比，跨模型比较**不完全对齐**；
    - 探针实验仅在第 25 层报告，层间趋势未展开；
    - 效率对比仅限 LLaVA-1.5 单一模型与单一最大长度。

---

## 6. 主要结论与发现

1. **机制发现**：LVLM 生成中视觉注意力逐步衰减，幻觉 token 多出现在视觉注意力**显著骤降点之后**；骤降点前后的表征差异向量在潜空间中与幻觉发生**线性可分**（AUC 81.67）。
2. **有效性**：RIVS 在四个模型上一致降低幻觉——CHAIR 上 LLaVA-1.5 CS 从 51.6 降至 **39.2**、CI 从 13.6 降至 **10.3**；InstructBLIP CS 从 50.3 降至 **34.0**；POPE 平均 Acc/F1 在 LLaVA-1.5 达 **86.8/86.5**、InstructBLIP 达 **85.4/85.3**；MME 幻觉子集较最优基线再提升 22（LLaVA-1.5）与 39（InstructBLIP）分；AMBER Score 达 **89.2 / 88.4**，为表中最高。
3. **对更强模型同样有效**：Qwen-VL（POPE 87.5/87.0，AMBER 92.1）与 Qwen2.5-VL（87.5/86.2，92.0）均在原始 Greedy 基础上稳定提升。
4. **保持内容覆盖与语言质量**：相比 VTI 以大幅缩短输出（Length 38.9、Recall 54.5）换取低幻觉，RIVS 在降低幻觉同时保持 Recall（76.8）与 Length（98.5），AMBER Cover 率（51.3）甚至高于 Greedy（50.5）。
5. **不损害推理能力**：ScienceQA 64.9、MM-Vet 32.8，均优于 Greedy（64.3/31.5）及 VCD、VTI（后者明显下滑）。
6. **消融结论**：随机差异向量收益有限；随机位置与未正交的视觉子空间虽降幻觉但牺牲 Recall/长度；随机子空间与投影放大会**恶化**幻觉（CS 52.6 / 57.8），反向证明所构建子空间确实编码幻觉相关信息，且**语言正交约束**是保语言质量的关键。
7. **效率优势**：训练无关、参数不改动，推理延迟与显存占用为对比方法中最优/领先。

---

## 7. 优点

- **视角新颖**：从"自回归生成中的动态表征偏移"切入，而非仅做输出分布矫正，具有机制解释性。
- **无需对比样本与额外监督**：用自适应阈值自动定位注意力骤降

点，避免人工标注幻觉位置；差异向量与子空间由 SVD/PCA 闭式求解，校准仅需约 100 个样本的前向传播，工程落地门槛低。
- **方法设计"轻"而"机制性强"**：干预仅是中间层隐状态的一次线性投影 $H' = H - \alpha H U_{hall}U_{hall}^{\top}$，不修改模型权重、不重训练、不引入外部模型或校正器，可与现有推理框架直接叠加，且易于解释——本质上是把表征从"幻觉方向"推离。
- **正交约束体现对多模态路由的细致考量**：显式构造语言子空间 $U_{lang}$ 并做正交化（$\beta$ 控制强度），针对"抑制视觉漂移但不破坏语言语义"这一现实矛盾给出了可操作方案，消融也证明该约束是保持 Recall/生成长度的关键，属于有洞察力的设计而非堆砌模块。
- **验证链条完整**：从"现象观察（注意力衰减）→ 机制假设（表征漂移）→ 可分离性检验（线性探针 AUC 81.67，$p<0.001$）→ 子空间构建 → 干预验证 → 消融反证"形成闭环，尤其"投影放大反而恶化幻觉（CS 57.8）"这一反向实验，为子空间的因果相关性提供了较强证据。
- **指标覆盖均衡**：同时报告幻觉指标（CS/CI、POPE Acc/F1、AMBER Hal/Cog）与内容保持指标（Recall、Cover、Length），并额外用 ScienceQA/MM-Vet 检验通用能力，避免了"用缩短输出换低幻觉"的常见陷阱，与 VTI 的对比突出了这一优势。
- **跨模型可迁移性有一定证据**：在 LLaVA-1.5、InstructBLIP、Qwen-VL、Qwen2.5-VL 四个不同架构/训练配方的 7B 模型上均有效，说明"视觉注意力骤降—表征漂移"现象并非单一模型特例。
- **效率维度被显式纳入评估**：提供延迟—显存—性能的气泡对比图，契合"training-free 轻量方法"的定位，具有较强的实用说服力。

---

## 8. 局限与不足

- **超参敏感性与可迁移性存疑**：$\beta$（0.2–1.0）、窗宽 $w$（6–100）在不同模型间差异极大，论文未给出敏感性曲线或选取准则，实际上暗示需要针对每个模型做一定调参；$\alpha=0.1$、$k=3$、$N=100$、$\gamma=0.1$ 等取值是否稳健缺乏系统验证，这削弱了"即插即用"的主张。
- **统计严谨性不足**：主结果未报告多次运行的方差或置信区间；部分基线在部分模型上缺失（表中"-"），VTI 仅与 LLaVA-1.5 对比，跨模型比较未完全对齐；探针实验仅报告第 25 层，层间趋势与所选层集合 $\mathcal{L}$ 的依据不充分。
- **校准集与目标域的分布依赖**：子空间由 MSCOCO 上约 100 个样本构建，若目标场景（如医学影像、图表、文档、细粒度属性问答）与校准分布差异较大，视觉注意力骤降模式与漂移方向是否仍一致未被讨论，存在域偏移风险。
- **"骤降点"定义的经验性**：以标准化后一阶导数的 $\gamma$ 分位数取"最早满足点"作为锚点，对生成长度、注意力平滑度、序列噪声较敏感；窗口 $w$ 固定为生成步数而非相对比例，在短输出（如 POPE 单词式回答）场景下的语义合理性未被充分解释。
- **子空间维度与层选择的机制解释有限**：$k=3$ 的低维假设、所选干预层集合 $\mathcal{L}$ 的确定方式、以及不同层"幻觉方向"是否共享结构，均缺少定量分析；正交化仅针对语言子空间，未考虑其他潜在干扰方向（如位置、格式、模板偏置）。
- **仅覆盖 7B 规模模型**：未验证在更大模型（13B/70B 级）或不同视觉编码器/投影结构上是否同样有效，规模外推性未知。
- **算力与复现细节缺失**：未报告 GPU 型号、数量、校准总耗时与总 GPU 小时数，效率对比也仅限 LLaVA-1.5 单一模型、单一最大长度设置；缺乏对校准阶段一次性成本与推理阶段增量成本的分解说明。
- **评测基准的局限**：CHAIR/POPE/AMBER/MME 均为英文、以 MSCOCO 图像为主的经典幻觉基准，缺少对多语言、开放域真实用户查询、长视频/多图输入、以及"关系/属性幻觉"（而非物体存在性幻觉）的针对性评估。

---

## 9. 启发与可改进方向

- **自适应/在线化超参**：可将 $\alpha$ 与骤降检测阈值改为随生成步或注意力熵动态调整，或在校准阶段用少量标注自动搜索 $\beta$、$w$，降低跨模型调参成本。
- **层级与子空间的结构化分析**：绘制各层差异向量的奇异值谱与相似度矩阵，明确"幻觉方向"是否在层间共享；进而用少量共享基向量替代逐层子空间，减少存储与计算，并给出层选择的原理性准则。
- **域自适应校准**：探索无标注目标域样本上的自校准（如以注意力骤降统计量或生成自一致性作为代理信号），缓解 MSCOCO 校准集带来的分布依赖。
- **与现有方法互补融合**：RIVS 作用于中间表征、VCD/OPERA 作用于输出分布，二者理论上正交，可研究"表征投影 + 对比解码"的叠加收益与开销权衡。
- **扩展幻觉类型与模态**：将框架推广至属性/关系/计数幻觉，以及视频、多图、文档理解场景；并检验在更大规模模型与不同视觉编码器上的普适性。
- **更严格的实验规范**：补充多次运行的均值±标准差、完整基线矩阵、超参敏感性热图与失败案例分析（哪些样本上 RIVS 反而变差），提升可复现性与可信度。
- **效率评估细化**：给出校准一次性的墙钟时间与显存峰值，并在多模型、多最大生成长度下报告延迟—显存—性能的完整 Pareto 前沿。

---

## 10. 总体评价

RIVS 是一篇**机制驱动、工程轻量**的物体幻觉缓解工作。其最大贡献不在于刷新某个单一指标，而在于把幻觉问题重新表述为"自回归生成过程中表征从视觉定位向语言主导漂移"的可观测、可干预现象：先用视觉注意力骤降点自动定位漂移发生时刻，再用线性探针证明该时刻前后的差异向量与幻觉线性可分，最后以低维子空间在线投影实现训练无关的干预。方法设计简洁（一次投影、约 100 个校准样本、无权重改动），却在四个 7B 模型、六个基准上取得一致改进，且在降低幻觉的同时较好地保住了 Recall、生成长度与通用推理能力，优于以"缩短输出"换取低幻觉的 VTI 类做法；消融中的"投影放大反而恶化幻觉"更提供了难得的反向因果证据。

其主要短板在于**实验严谨性与泛化性论证**：关键超参（尤其 $\beta$、$w$）跨模型取值差异大却缺少敏感性分析，主结果无方差报告，部分基线矩阵不完整，校准集单一且仅验证 7B 规模模型，算力与复现细节亦未充分披露。因此，本文更适合被视为一个**有说服力的机制性原型与研究方向的开端**，而非即插即用的成熟方案；若后续能补齐超参自适应、层级结构分析与跨域/跨规模验证，其影响力有望进一步提升。

（完）

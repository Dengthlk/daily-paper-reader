---
title: Online Self-Calibration Against Hallucination in Vision-Language Models
title_zh: 面向视觉语言模型幻觉的在线自校准
authors: "Minghui Chen, Chenxu Yang, Hengjie Zhu, Dayan Wu, Qingyi Si, Zheng Lin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://www.ijcai.org/proceedings/2026/0111.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 监督-感知失配迫使模型拟合超出感知能力的细节
tldr: 现有基于强模型蒸馏的偏好对齐会造成监督-感知失配，使学生模型被迫拟合超出其感知能力的细节，从而加剧幻觉。作者发现视觉语言模型在判别式验证上明显优于开放式生成，即存在生成-判别差距，据此提出在线自校准框架 OSCAR，利用自身判别能力提供可靠自监督信号。实验表明该方法可减少幻觉并提升描述与图像的一致性，为摆脱外部强模型监督提供了新路径。
source: IJCAI-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 2004, \"height\": 785}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1783, \"height\": 730}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 1479, \"height\": 726}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 640, \"height\": 481}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1783, \"height\": 737}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 426, \"height\": 640}]"
motivation: 离线偏好对齐造成监督-感知失配，学生模型被迫对齐超出其感知能力的细粒度细节。
method: 利用模型在判别验证上优于生成的特点，提出在线自校准框架，以自身判别结果作为自监督信号。
result: 在线自校准后模型幻觉减少，生成描述与图像内容更加一致。
conclusion: 表明利用模型自身判别能力可缓解感知不足导致的幻觉问题。
---

## Abstract
Large Vision-Language Models (LVLMs) often suffer from hallucinations, generating descriptions that include visual details absent from the input image. Recent preference alignment methods typically rely on supervision distilled from stronger models such as GPT. However, this offline paradigm introduces a Supervision-Perception Mismatch: the student model is forced to align with fine-grained details beyond its perceptual capacity, learning to guess rather than to see. To obtain reliable self-supervision for online learning, we identify a Generative-Discriminative Gap within LVLMs, where models exhibit higher accuracy on discriminative verification than open-ended generation. Leveraging this capability, we propose Online Self-CAlibRation (OSCAR), a framework that integrates Monte Carlo Tree Search with a Dual-Granularity Reward Mechanism to construct preference data and iteratively refines the model via Direct Preference Optimization. Extensive experiments demonstrate that OSCAR achieves state-of-the-art performance on hallucination benchmarks while preserving general multimodal capabilities.

---

## 论文详细总结（自动生成）

# 论文总结：Online Self-Calibration Against Hallucination in Vision-Language Models（OSCAR）

## 1. 核心问题与整体含义

- **研究背景**：大型视觉语言模型（LVLM）普遍存在**幻觉**问题，即在图像描述中生成视觉输入中并不存在的物体、属性或空间关系。这严重限制了其在自动驾驶、医学影像、机器人等安全攸关场景中的应用。
- **现有做法及其局限**：当前主流的幻觉缓解方案是偏好对齐（RLHF / DPO），其偏好数据通常来自人工标注，或来自 GPT 等**更强专有模型的蒸馏**。这属于一种**离线监督范式**。
- **论文指出的关键问题——监督-感知失配（Supervision-Perception Mismatch）**：教师模型的视觉感知能力更强，会产出包含大量细粒度细节（小物体、微小属性）的描述；而学生模型的感知能力有限，被强行要求复现这些超出其感知能力的细节时，只能依赖**语言先验和统计捷径**去"猜"，而非真正"看"，结果生成另一种同样缺乏视觉依据的内容，反而**加剧幻觉**。
- **实证支撑（预实验）**：作者用 Qwen3-VL-8B-Instruct 在 LLaVA-150k 上生成细节描述，用不同规模（2.5k/5k/7.5k/10k）微调 LLaVA-1.5-7B。尽管教师模型 POPE F1 达 88.91%，学生微调后 POPE F1 却持续低于原始基线 85.87%，且**数据越多退化越严重**；AMBER 的 CHAIR、Cog 指标同样恶化。
- **整体含义**：论文主张从"离线蒸馏对齐"转向**在线自校准学习**，让训练数据尊重模型自身的内在感知边界，并回答了"一个本身会幻觉的模型能否提供可信自监督"这一问题——答案是肯定的，依据是作者发现的**生成-判别差距（Generative-Discriminative Gap）**。

## 2. 方法论：OSCAR 框架

### 2.1 核心思想

- **利用生成-判别差距获得自监督信号**：模型在开放式自回归生成时容易受"语言惯性"支配，但在**判别式验证**任务上（如"图中是否有钟表？"）准确率明显更高。作者在 COCO 的 500 张随机图上验证：先生成描述、检测其中幻觉物体，再让同一模型判别"Is there a/an x in the image?"，若回答"No"则从描述中剔除该物体，CHAIR S 从 49.0% 降至 36.0%，CHAIR I 从 14.3% 降至 9.3%。
- **整体流程**：用 MCTS 探索生成空间 → 用双粒度奖励机制评估节点与轨迹 → 从搜索树中抽取偏好对 → 用 DPO 更新模型 → 迭代（每轮由当前策略重新生成偏好数据）。

### 2.2 MCTS 引导生成

- **搜索粒度**：以**句子**为节点（由终止标点切分），节点表示部分响应状态，动作是生成一个完整句子。
- **四个阶段**：
  1. **选择（Selection）**：从根节点出发，按 **PUCT** 准则选择子节点，综合动作价值 Q、经长度惩罚归一化的策略概率 p(a|s) = πθ(a|s)/|a|^λ，以及访问计数 N(s)、N(s,a) 和探索系数 c_puct。
  2. **扩展（Expansion）**：在叶节点用温度采样生成 K 个候选句子，并过滤嵌入相似度超过阈值 τ_sim 的候选，以保证多样性。
  3. **评估（Evaluation）**：用双粒度奖励机制为扩展节点打分。
  4. **回传（Backpropagation）**：将叶节点统计量回传至根，Q(st,a) = r(st,a) + γ·V(st+1)，V(st) 按子节点访问数加权平均 Q，即时奖励 r 定义为相邻状态价值之差。
- **动机**：贪心/束搜索只做局部优化，存在两个缺陷：① 当前看似安全的 token 可能在下游引发级联幻觉；② 每步最小化即时幻觉率会牺牲逻辑一致性与流畅性。MCTS 的前瞻能力可评估 token 的长期价值。

### 2.3 双粒度奖励机制（Dual-Granularity Reward）

- **过程奖励（节点级 / Process Reward）**：对每个生成句子构造判别式验证 prompt（"该句是否提及图中不存在的物体？A. Yes B. No"），取模型回答"No"的概率作为奖励：
  - r_proc(a_t) = p_θ("No" | v, P_proc(a_t))
  - 作用：复用模型自身的判别能力，实现细粒度句级幻觉检测。
- **门控结果奖励（轨迹级 / Gated Outcome Reward）**：从当前状态贪心 rollout 得到完整响应，先做**忠实性门控**——抽取响应中的物体名词并映射到 COCO 规范类别，若所提物体集合 O(y) 是真实物体集合 O_gt 的子集则门控为 1，否则为 0；仅当门控通过时，才让模型对逻辑一致性、语言流畅性、冗余度三维度打 0–10 分并归一化：
  - r_out(y) = score_quality/10（若 g(y)=1），否则为 0
  - 作用：强制严格忠实性，避免"低幻觉但质量差"的轨迹被选中。
- **最终价值**：value(s_t, a_t) = r_proc + r_out，通过回传把轨迹级信号传播到根，从而提升"通向忠实且高质量完成的早期 token"的估计价值。

### 2.4 偏好对提取与迭代 DPO

- **全局路径比较**：在整棵树中选累计 Q 值最高的完整轨迹为 y⁺、最低的为 y⁻。
- **兄弟比较**：沿最优路径逐层遍历，将选中的节点与其表现最差的兄弟节点配对，若二者 Q 值差超过阈值 δ_Q 则构成一个偏好对；单棵树可产出多个偏好对，提高数据利用率。
- **DPO 训练**：标准 DPO 目标，损失为 -E[log σ(β·h_θ(y⁺,y⁻))]，其中 h_θ 为策略与参考策略（当前迭代前的检查点）对数概率比的差。
- **在线迭代**：第 m 轮用当前策略 π_θ^(m) 通过 MCTS 生成新偏好数据，再更新为 π_θ^(m+1)，使训练分布随模型能力同步演进。
- **关键超参**：c_puct = 1.0，长度惩罚 λ = 1.25，δ_Q = 0.05；LoRA rank = 128、α = 256，学习率 1×10⁻⁵，DPO 温度 β = 0.1，共迭代 3 轮；每轮构造约 120k 偏好对（图像与指令采自 LLaVA-150k）。

## 3. 实验设计

- **基座模型**：LLaVA-1.5-7B、LLaVA-1.5-13B。
- **评测基准**：
  - **生成式任务**：Object-HalBench（CHAIR_S、CHAIR_I）、AMBER 生成指标（CHAIR、Cover、Hal、Cog）、MM-VET（综合多模态能力）。
  - **判别式任务**：AMBER 判别指标（Accuracy、F1）、POPE（F1）。
- **对比方法（三类）**：
  1. 其他开源 LVLM：InstructBLIP、MiniGPT-4、mPLUG-Owl2；
  2. 面向幻觉缓解的数据驱动偏好学习方法：STIC、POVID、SIMA；
  3. 自建的 **Self-Rewarding 基线**：使用相同的幻觉检测奖励，但用**束搜索**而非 MCTS 构造偏好数据。
- **消融实验**：在 LLaVA-1.5-7B、单次迭代下分别去除过程奖励（PR）、门控结果奖励（GOR）、MCTS，共 5 组配置。
- **在线学习有效性分析**：固定 10k 训练样本，对比三种 SFT 数据源——Qwen3-VL 蒸馏数据、LLaVA 自生成数据、OSCAR 构造的 chosen 样本，在 AMBER 上比较。
- **定性案例**：Fig. 5 给出 LLaVA-1.5 与 OSCAR 在同一图片上的描述对比。
- **动机验证实验**：第 3.1 节教师蒸馏规模扫描（2.5k–10k），第 3.2 节生成-判别差距量化（COCO 500 张图的自验证）。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长或总算力消耗。
- 仅给出可复现的训练配置信息：LoRA（rank 128、α 256）、Adam 优化器、学习率 1×10⁻⁵、β = 0.1、3 轮迭代、每轮约 120k 偏好对。
- 值得注意的是，MCTS 在线搜索需要大量 rollout 与判别式调用，**推理/搜索成本显著**，但文中同样未量化其开销，这属于信息缺失。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主结果表 1 组：2 个基座模型 × 3 轮迭代 × 6 个指标维度，并对比 8 个基线；
  - 消融实验 1 组（5 个配置，单迭代、仅 7B）；
  - 数据源对比实验 1 组（4 行，10k 样本）；
  - 定性案例 1 组；
  - 动机验证 2 组（蒸馏规模扫描、生成-判别差距量化）。
- **充分性评价**：
  - 优点：覆盖生成式与判别式两类幻觉评测，既有客观指标也有定性分析，消融逐项拆解三组件，迭代曲线能体现在线学习的效果，Self-Rewarding 基线（同奖励、不同搜索方式）设计得比较公平，能有效隔离 MCTS 的贡献。
  - 局限：消融只在 7B、单轮设定下进行；未报告多次运行的方差或置信区间；未在 13B 上重复消融；未与其他模型架构（如 Qwen-VL、InternVL 等）或更新版本 LVLM 上验证泛化性；POPE 上 OSCAR（86.22）略低于 POVID（86.90），文中以"可比"表述，说服力有限。

## 6. 主要结论与发现

- **发现一（监督-感知失配）**：离线蒸馏强模型数据会**反直觉地加重**学生模型幻觉，且随数据量增加而恶化——这为"必须在线学习、尊重模型感知边界"提供了直接证据。
- **发现二（生成-判别差距）**：同一模型在判别式验证上的表现显著优于开放式生成；仅靠自验证剔除幻觉物体，CHAIR S 即可从 49.0% 降至 36.0%。
- **方法有效性**：
  - LLaVA-1.5-7B：CHAIR S 49.0→27.6、CHAIR I 14.3→8.2；AMBER Hal 31.2→17.2、Cog 3.6→1.6；MM-VET 32.5→**34.6**（通用能力不降反升）；AMBER 判别 Acc 72.2→75.8、F1 75.5→80.2；POPE F1 86.22。
  - LLaVA-1.5-13B：CHAIR S 44.8→**5.4**（降 87.9%）、CHAIR I 11.8→**2.6**（降 78.0%）。
- **迭代自改进**：Iter1→Iter2→Iter3 指标持续改善（7B 的 AMBER Hal 22.1→19.4→17.2；13B 的 CHAIR S 16.4→7.8→5.4），说明模型能力提升后 MCTS 生成的数据质量也同步提升，形成正循环。
- **消融结论**：三组件均贡献显著且互补——加 MCTS 使 CHAIR S 46.7→32.0，加门控

结果奖励则进一步压低幻觉率并提升逻辑一致性（Cog），而去除 MCTS（改用束搜索构造偏好数据）会使性能明显回落——这与 Self-Rewarding 基线（同奖励、束搜索）落后于 OSCAR 的结果相互印证，说明**奖励信号决定"评价什么"，搜索机制决定"能否找到值得评价的轨迹"**，二者不可互相替代。

- **数据源对比结论**：在固定 10k 训练样本的条件下，用 OSCAR 构造的 chosen 样本做 SFT 的效果优于 Qwen3-VL 蒸馏数据与 LLaVA 自生成数据。这直接呼应第 1 节的动机实验：**高质量不等于"教师模型的高细节"，而等于"落在学生感知能力之内的高质量"**；自生成数据虽然"在能力范围内"，但缺乏判别式筛选因而含幻觉，两者都不如经过在线自校准筛选的样本。

## 7. 局限性与批判性评价

- **方法层面的局限**
  - **依赖模型的判别能力**：整个自监督闭环建立在"判别优于生成"这一前提上。若某模型的判别能力本身较弱（如更小的模型或领域外图像），过程奖励与忠实性门控都会失真，可能出现"用错误的裁判训练错误的选手"的自我强化偏差。论文未检验该前提在不同规模/架构模型上是否稳健。
  - **门控的类别映射约束**：忠实性门控依赖将响应中的物体名词映射到 COCO 规范类别，这一设计在 COCO/LLaVA 分布内可行，但**难以直接迁移到开放域**（属性幻觉、关系幻觉、计数幻觉、OCR 错误等并未被门控覆盖）。论文的评测也集中在物体级幻觉（CHAIR/POPE/AMBER），对属性与关系幻觉的缓解效果缺乏专门证据。
  - **质量评分的主观性**：结果奖励中的三维度 0–10 打分由模型自评，缺少与人工评分的相关性校验，存在评分漂移与"自评偏好"风险。
  - **搜索成本**：MCTS 需要对每个候选句子做判别式调用、对叶节点做贪心 rollout 与质量打分，**单条偏好数据的生成开销远高于束搜索或单次采样**。论文完全未报告这一成本，而这恰恰是该方法能否被社区复现与推广的关键瓶颈。
- **实验层面的局限**
  - 消融仅在 7B、单轮设定下完成，未在 13B 上验证组件贡献是否一致；也**缺少"迭代轮数"与"每轮数据量"的敏感性分析**（例如 3 轮是否已饱和、更多轮是否会出现自奖励坍塌）。
  - 无多次运行的方差/置信区间报告，主表中若干提升幅度较小（如 MM-VET 32.5→34.6、AMBER Cover 的细微变化）是否超出随机波动难以判断。
  - 对比基线偏旧（InstructBLIP、MiniGPT-4、mPLUG-Owl2 等），未与同期更强的开源 LVLM 或更新的幻觉缓解方法对比，**时效性说服力有限**。
  - POPE 上未超过 POVID，作者以"可比"带过，缺少对"为何判别式基准提升有限"的分析——一种合理解释是 POPE 的判别式设定本就接近模型强项，天花板效应明显，但论文未展开讨论。
- **表述层面的局限**
  - "在线自校准"的"在线"指**迭代式数据再生**，而非严格意义上的 on-policy 在线 RL；每轮仍要预先构造约 120k 偏好对再离线 DPO，与真正的在线交互式优化仍有距离，术语上略有夸大之嫌。
  - 第 3.1 节以"更强模型蒸馏导致退化"作为核心动机，但该实验只用了单一教师（Qwen3-VL-8B）与单一学生（LLaVA-1.5-7B），且未做"教师数据经判别式过滤后再蒸馏"的对照，因此无法完全排除"退化源于数据分布偏移或训练超参"这一替代解释。

## 8. 启示与更广泛意义

- **对幻觉缓解范式的启示**：论文把问题从"如何获得更好的监督信号"重构为"**如何获得与模型感知能力匹配的监督信号**"。这一视角解释了为何单纯扩大蒸馏数据规模会适得其反，也为"弱模型能否自我提升"提供了可操作的正面证据——**关键不在于模型是否完美，而在于能否找到一种任务形式，让模型在该形式下比在生成时更可靠**。
- **对自奖励/自博弈研究的启示**：生成-判别差距可视为一种**内生的、无需外部标注的"验证器"来源**。这一思路可推广到其他模态与任务（如代码生成中的自测试、数学推理中的自检验），其一般化条件是：模型存在某个"比生成更容易做对"的判别性子任务。
- **对搜索与对齐结合的启示**：论文表明**搜索（MCTS）与偏好学习（DPO）是互补而非替代关系**——搜索负责发现高质量轨迹，偏好学习负责把搜索发现的能力内化为策略的直觉。这为"推理时搜索 → 训练时内化"的两阶段范式提供了一个具体范例。
- **实践价值**：方法不需要外部强模型或人工标注，仅依赖模型自身，因而**成本结构从"标注/调用强模型"转向"推理算力"**，对资源受限但有一定推理预算的团队具有吸引力；若后续能压缩搜索开销（如用更轻的验证器、剪枝策略或缓存），落地前景会更明确。

## 9. 一句话总结

OSCAR 通过 MCTS 引导的在线自校准与双粒度奖励，把模型自身"判别强于生成"的不对称性转化为可用的偏好监督信号，在不依赖外部强模型与人工标注的前提下显著缓解 LVLM 的物体级幻觉，并首次系统地指出并验证了"离线蒸馏强模型会因监督-感知失配而加剧学生幻觉"这一反直觉现象。

（完）

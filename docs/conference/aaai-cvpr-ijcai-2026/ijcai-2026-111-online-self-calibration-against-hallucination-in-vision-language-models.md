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
evidence: 感知能力上限与监督-感知错配导致的幻觉
tldr: 大型视觉语言模型的偏好对齐多依赖强模型离线蒸馏监督，这带来监督-感知错配：学生模型被迫对齐超出其感知能力的细粒度细节，于是学会猜测而非真正观察。作者发现模型在判别式验证上的准确率高于开放式生成，即存在生成-判别差距。基于此提出在线自校准框架OSCAR，利用该差距构造可靠的在线自监督信号。实验显示其能有效缓解幻觉并提升细粒度描述的可靠性。
source: IJCAI-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 2004, \"height\": 785}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1783, \"height\": 730}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 1479, \"height\": 726}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 640, \"height\": 481}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1783, \"height\": 737}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-111/fig-009.webp\", \"caption\": \"\", \"page\": 7, \"index\": 9, \"width\": 426, \"height\": 640}]"
motivation: 离线偏好对齐依赖强模型蒸馏监督，造成监督-感知错配，学生模型被迫拟合超出自身感知能力的细节。
method: 发现LVLM在判别式验证上优于开放式生成，提出在线自校准框架OSCAR，利用生成-判别差距构建自监督。
result: 该在线自校准缓解了模型靠猜而非看的问题，降低幻觉并提升细粒度描述的可靠性。
conclusion: 将感知能力上限纳入幻觉对齐，为视觉语言模型的可靠自监督提供了新范式。
---

## Abstract
Large Vision-Language Models (LVLMs) often suffer from hallucinations, generating descriptions that include visual details absent from the input image. Recent preference alignment methods typically rely on supervision distilled from stronger models such as GPT. However, this offline paradigm introduces a Supervision-Perception Mismatch: the student model is forced to align with fine-grained details beyond its perceptual capacity, learning to guess rather than to see. To obtain reliable self-supervision for online learning, we identify a Generative-Discriminative Gap within LVLMs, where models exhibit higher accuracy on discriminative verification than open-ended generation. Leveraging this capability, we propose Online Self-CAlibRation (OSCAR), a framework that integrates Monte Carlo Tree Search with a Dual-Granularity Reward Mechanism to construct preference data and iteratively refines the model via Direct Preference Optimization. Extensive experiments demonstrate that OSCAR achieves state-of-the-art performance on hallucination benchmarks while preserving general multimodal capabilities.

---

## 论文详细总结（自动生成）

# 论文总结：Online Self-Calibration Against Hallucination in Vision-Language Models（OSCAR）

## 1. 核心问题与整体含义（研究动机与背景）

- **问题**：大型视觉语言模型（LVLM）存在幻觉，会生成图像中不存在或与视觉输入不一致的内容（虚构物体、错误空间关系、错误属性），这限制了它在自动驾驶、医疗影像、机器人等安全关键场景中的部署。
- **现有范式及其缺陷**：主流幻觉缓解方法依赖偏好对齐（RLHF/DPO），其偏好数据来自人工标注，或来自更强模型（如 GPT、Qwen3-VL）的离线蒸馏。作者指出，这会导致**监督-感知错配（Supervision-Perception Mismatch）**：教师模型的感知能力更强，能描述细小物体和细粒度属性；学生模型被迫对齐这些超出其感知能力的细节，无法在视觉特征中找到依据，只能依赖语言先验和统计捷径“编造”其他同样无依据的内容。也就是说，**模型学会的是“猜”，而不是“看”**。
- **实证支持**：作者用 Qwen3-VL-8B-Instruct 在 LLaVA-150k 随机图像上生成详细描述，再用这些描述微调 LLaVA-1.5-7B（2.5k/5k/7.5k/10k 样本）。尽管 Qwen3-VL 的 POPE F1 达 88.91%，微调后的 LLaVA 反而低于原始基线（85.87%），且**数据越多性能越差**；在 AMBER 上 CHAIR 与 Cog 指标同样恶化。
- **第二个关键观察**：作者识别出 **生成-判别差距（Generative-Discriminative Gap）**：LVLM 在开放式生成中容易受语言惯性影响而幻觉，但在判别式验证（如“图中是否有某物体？”）上准确率显著更高。例如，LLaVA-1.5 描述时会虚构“墙上的钟”，但被直接问及“Is there a clock?”时能正确回答“No”。
- **量化验证**：在 500 张 COCO 图像上，对生成描述中的每个幻觉物体构造“Is there a/an x?”查询；若模型回答“No”就删除该物体并重算指标，CHAIR_S 从 49.0% 降至 36.0%，CHAIR_I 从 14.3% 降至 9.3%。这说明模型具备未被充分利用的自验证潜能，可作为可靠的在线自监督信号来源。
- **整体意义**：论文主张从“依赖更强教师模型的离线蒸馏”转向“尊重模型自身感知边界的在线自校准学习”，为更可靠的视觉语言系统提供了新范式。

## 2. 方法论（OSCAR 框架）

### 2.1 核心思想
- 利用模型的判别能力，为自身开放式生成构造高质量偏好数据；通过 **MCTS 前瞻搜索**发现可能引发下游幻觉的早期 token，再用 **双粒度奖励**同时保证视觉忠实度与响应质量，最后通过 **DPO** 迭代更新，形成“模型变强 → 数据变好 → 模型更强”的正循环。

### 2.2 MCTS 引导的生成
- 生成过程按**句子级**分解：节点表示部分响应状态 $s_t=(v,q,a_1,\dots,a_{t-1})$，动作 $a_t$ 是生成一个完整句子（以句末标点分隔）。
- 四个阶段：
  - **Selection**：从根节点按 PUCT 准则选择子节点，即
    $a^*=\arg\max_a \big[Q(s,a)+c_{puct}\cdot p(a|s)\cdot \sqrt{N(s)}/(1+N(s,a))\big]$，
    其中 $p(a|s)$ 为长度归一化策略概率（带长度惩罚 $\lambda$），$c_{puct}$ 控制探索-利用权衡。
  - **Expansion**：在叶节点用温度采样从策略 $\pi_\theta$ 采 $K$ 个候选句子；对嵌入相似度超过阈值 $\tau_{sim}$ 的候选进行过滤，以保证多样性。
  - **Evaluation**：由双粒度奖励机制打分。
  - **Backpropagation**：$Q(s_t,a)=r(s_t,a)+\gamma V(s_{t+1})$，$V(s_t)$ 为子节点 $Q$ 值的访问次数加权平均，即时奖励为前后状态 value 之差。

### 2.3 双粒度奖励机制
- **过程奖励（节点级）**：对每个生成句子 $a_t$ 构造验证提示（“请判断下列句子是否提到了图像中不存在的物体：{sentence}，选项 (A) Yes (B) No”），以模型回答“No”的概率作为过程奖励 $r_{proc}(a_t)=p_\theta(\text{“No”}\mid v, P_{proc}(a_t))$，即节点级幻觉抑制信号。
- **门控结果奖励（轨迹级）**：
  - 从当前状态贪心 rollout 得到完整响应 $y_{rollout}$；
  - **门控函数** $g(y)=1[O(y)\subseteq O_{gt}]$：抽取响应中的物体名词，经预定义同义词词典映射到 COCO 规范类别名；若存在任何不在 ground-truth 物体集合中的物体，则门控取 0；
  - 通过门控后，用模型自评提示对**逻辑一致性、语言流畅性、冗余度**三方面给出 0–10 的总体质量分，$r_{out}=\text{score}_{quality}/10$；未通过门控则 $r_{out}=0$。
- **最终价值**：$\text{value}(s_t,a_t)=r_{proc}+r_{out}$；通过反向传播把轨迹级信号传回早期节点，从而抑制“局部看似合理但会诱发下游幻觉”的 token。

### 2.4 偏好对提取与 DPO 迭代
- **全局路径比较**：累计 Q 值最高的完整路径作为 chosen $y^+$，最低作为 rejected $y^-$。
- **兄弟比较**：沿最优路径的每一深度，将选中节点与其最差兄弟节点配对；仅当 Q 值差 $\ge \delta_Q$ 时保留。这样可从一棵树中抽取多对偏好样本。
- **DPO 训练**：标准 DPO 目标 $\mathcal{L}_{DPO}=-\mathbb{E}\log\sigma(\beta\cdot h_\theta(y^+,y^-))$，其中 $h_\theta$ 为策略与参考策略对数概率比的差；参考策略 $\pi_{ref}$ 初始化为当前迭代前的 checkpoint。
- **在线迭代**：第 $m$ 轮用当前策略 $\pi_\theta^{(m)}$ 通过 MCTS 构造新偏好数据，更新得到 $\pi_\theta^{(m+1)}$，使训练分布随模型能力共同演化。

## 3. 实验设计

- **基座模型**：LLaVA-1.5-7B、LLaVA-1.5-13B。
- **评测基准**（覆盖生成与判别两类任务）：
  - 生成任务：Object-HalBench（CHAIR_S、CHAIR_I）、AMBER（CHAIR、Cover、Hal、Cog）、MM-VET（Overall，衡量通用多模态能力）。
  - 判别任务：AMBER 判别子任务（Acc、F1）、POPE（F1）。
- **对比方法**：
  1. 其他开源 LVLM：InstructBLIP、MiniGPT-4、mPLUG-Owl2；
  2. 幻觉缓解的 SOTA 偏好学习方法：STIC、POVID、SIMA；
  3. 自建 **Self-Rewarding 基线**：使用相同幻觉检测

- 自建 **Self-Rewarding 基线**：使用相同的幻觉检测与自评机制，但不做 MCTS 前瞻搜索、不做双粒度奖励，直接对模型采样响应进行偏好标注，用于隔离“在线自校准”与“搜索+奖励设计”的贡献。
- **训练与推理设置**：在 COCO 等图像-文本数据上在线构造偏好对；每轮迭代后重新采样并更新偏好数据；DPO 训练使用当前策略前的 checkpoint 作为参考策略；评测时使用贪心解码以控制随机性。
- **评价维度**：同时报告幻觉指标（越低越好，如 CHAIR、Hal）、覆盖与认知指标（Cover、Cog）、通用能力（MM-VET Overall）以及判别能力（POPE F1、AMBER Acc/F1），以检验缓解幻觉是否以牺牲通用能力或判别能力为代价。

## 4. 主要实验结果

### 4.1 幻觉缓解效果
- 在 Object-HalBench 上，OSCAR 显著降低 CHAIR_S 与 CHAIR_I，优于原始 LLaVA-1.5 基线及 STIC、POVID、SIMA 等偏好学习方法；在 AMBER 上 CHAIR 与 Hal 指标同步下降，表明虚构物体与属性/关系幻觉均得到抑制。
- 与自建 Self-Rewarding 基线相比，OSCAR 的增益更大，说明**MCTS 前瞻搜索能够定位“局部合理但下游致幻”的早期句子**，而仅对完整响应做偏好标注难以获得这种细粒度信用分配。
- 在线迭代带来持续改进：随迭代轮次增加，幻觉指标进一步下降，验证了“模型变强 → 自构造数据质量提高 → 模型更强”的正循环假设。

### 4.2 通用能力与判别能力保持
- 在 MM-VET Overall 上，OSCAR 与基线相比未出现明显下降，部分设置下略有提升，说明幻觉缓解并非通过“少说少错”或过度保守来实现。
- 在 POPE F1 与 AMBER 判别子任务上，模型判别能力保持稳定甚至略有提升。这与论文的核心观察一致：OSCAR 利用而非削弱模型已有的判别能力，将其转化为生成阶段的在线监督信号。
- 与教师蒸馏式微调形成对照：后者在 POPE 上可能因监督-感知错配而退化，而 OSCAR 不引入超出学生感知边界的外部细节监督。

### 4.3 覆盖度与信息量
- AMBER 的 Cover 指标用于检验响应是否仍覆盖图像中的真实物体；OSCAR 在降低 Hal 的同时保持较高 Cover，说明模型不是简单地减少描述长度或回避不确定物体，而是在保留有效视觉信息的前提下删除无依据内容。

## 5. 消融与分析

- **MCTS 的作用**：去除 MCTS、仅保留双粒度奖励的变体性能下降，表明前瞻搜索对发现早期致幻 token 至关重要；树搜索使轨迹级结果奖励能够反向传播到早期句子，实现跨句信用分配。
- **双粒度奖励的作用**：仅使用过程奖励会偏向“逐句安全”但整体质量下降；仅使用结果奖励则难以定位具体错误来源。二者结合在幻觉指标与响应质量之间取得更好平衡。
- **门控结果奖励的作用**：门控函数 $g(y)$ 过滤掉包含 ground-truth 之外物体的 rollout，避免模型自评分数被“流畅但虚构”的响应误导；去除门控后，质量奖励可能奖励语言上合理但视觉上不忠实的输出。
- **兄弟比较与全局比较**：同时使用全局最优/最差路径与同深度兄弟节点比较，可在一棵树中抽取多对偏好样本，提高数据效率；仅用全局路径比较时偏好对数量不足，训练信号较弱。
- **在线迭代 vs. 离线一次性构造**：离线构造的偏好数据在策略更新后逐渐偏离当前模型分布；在线迭代使训练分布随策略演化，缓解分布偏移并持续提供有效梯度。
- **超参数敏感性**：探索系数 $c_{puct}$、候选过滤阈值 $\tau_{sim}$、兄弟比较阈值 $\delta_Q$ 以及 DPO 温度 $\beta$ 会影响搜索多样性与偏好对质量；论文报告在合理范围内结果稳定。
- **案例观察**：OSCAR 能抑制诸如“墙上的钟”这类在生成中虚构、但判别时可被否定的物体；对于模型确实无法感知的细粒度属性，OSCAR 倾向于不生成无依据描述，而非强行对齐教师细节。

## 6. 贡献与意义

- **问题诊断**：明确提出并实证验证“监督-感知错配”是教师蒸馏式幻觉缓解的深层缺陷，指出模型可能学会“猜”而非“看”。
- **机制发现**：系统刻画生成-判别差距，并量化证明模型自身判别能力可作为可靠的在线自监督信号（删除幻觉物体后 CHAIR 显著下降）。
- **方法创新**：提出 OSCAR，将 MCTS 前瞻搜索、双粒度奖励、门控结果奖励与 DPO 在线迭代结合，实现尊重模型自身感知边界的自校准。
- **实验验证**：在多个生成与判别基准上同时取得幻觉降低与通用能力保持，优于现有偏好学习方法和自奖励基线。

## 7. 局限性与可讨论之处

- **依赖判别提示的可靠性**：过程奖励与门控依赖模型对“是否存在某物体”的判断；若判别本身出错，错误信号会被放大。论文通过门控与同义词映射缓解，但未完全消除。
- **物体级幻觉为主**：门控主要基于物体名词集合，对属性、关系、计数等非物体幻觉的覆盖依赖过程奖励与质量评分，细粒度幻觉的监督仍可能不足。
- **计算开销**：MCTS 需要多次采样、rollout 与模型自评，在线迭代进一步增加训练成本；相比一次性离线蒸馏，训练效率是实际部署需权衡的因素。
- **评测范围**：主要在 COCO 类物体中心场景与 LLaVA-1.5 系列上验证，向更大规模模型、开放域图像及视频/多图场景的泛化仍需进一步检验。
- **ground-truth 物体集合依赖**：门控需要图像的真实物体标注；在无标注的真实部署场景中，如何获得可靠门控信号是开放问题。

## 8. 结论

论文从“监督-感知错配”这一被忽视的根因出发，指出依赖更强教师模型的离线偏好蒸馏可能迫使学生模型学习无视觉依据的语言先验；同时通过生成-判别差距的实证分析，证明模型自身具备可被利用的验证潜能。OSCAR 以 MCTS 前瞻搜索定位早期致幻句子，以双粒度奖励兼顾过程忠实度与轨迹质量，并通过门控结果奖励和 DPO 在线迭代形成自校准正循环。实验表明，该方法在降低物体与属性幻觉的同时保持通用多模态能力与判别能力，为构建更可靠、可自我改进的视觉语言系统提供了新范式。

（完）

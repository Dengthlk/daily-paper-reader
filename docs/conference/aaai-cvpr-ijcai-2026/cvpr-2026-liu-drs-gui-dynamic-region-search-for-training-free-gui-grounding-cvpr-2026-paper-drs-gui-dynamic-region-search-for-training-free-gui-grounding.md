---
title: "DRS-GUI: Dynamic Region Search for Training-Free GUI Grounding"
title_zh: DRS-GUI：面向免训练GUI定位的动态区域搜索
authors: "Liu, Yichao, Shen, Huawen, Yu, Liu, Liu, Shiyu, Chen, Zeyu, Zhou, Yu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_DRS-GUI_Dynamic_Region_Search_for_Training-Free_GUI_Grounding_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 通过主动区域搜索实现GUI截图元素细粒度定位
tldr: 多模态大模型驱动的GUI智能体需从高分辨率、元素杂乱的截图中定位与指令相关的界面元素，现有方法难以准确完成。本文提出免训练的DRS-GUI动态区域搜索框架，引入轻量UI感知器模拟人类调整感知范围的行为，通过聚焦、平移、散开三种动作逐步探索界面并生成候选区域，从而可无缝集成到现有MLLM中。该框架以主动搜索与局部放大的方式提升GUI定位精度，为高分辨率截图细粒度理解提供新思路。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1448, \"height\": 421}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 441, \"height\": 387}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1024, \"height\": 725}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 456, \"height\": 264}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1898, \"height\": 1068}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1769, \"height\": 995}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 1630, \"height\": 917}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1625, \"height\": 914}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 457, \"height\": 668}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 8, \"index\": 29, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 2288, \"height\": 1590}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 2880, \"height\": 1800}]"
motivation: 高分辨率截图中界面元素密集且含大量无关组件，现有MLLM难以准确定位与指令相关的界面元素。
method: 提出免训练动态区域搜索框架DRS-GUI，用轻量UI感知器执行聚焦、平移与散开三种类人动作逐步探索界面并生成区域。
result: 该框架可无缝集成到现有MLLM中，显著提升高分辨率复杂GUI截图中的元素定位准确性。
conclusion: 以主动视觉搜索与局部放大思路缓解高分辨率GUI截图的细粒度布局理解难题。
---

## Abstract
GUI agents powered by Multimodal Large Language Models (MLLMs) have demonstrated impressive capability in understanding and executing user instructions. However, accurately grounding instruction-relevant elements from high-resolution screenshots cluttered with irrelevant UI components remains challenging for existing approaches. Inspired by how humans dynamically adjust their perceptual scope to locate task-related regions on complex screens, we propose DRS-GUI, a training-free dynamic region search framework for GUI grounding that can be seamlessly integrated into existing MLLMs. DRS-GUI introduces a lightweight UI Perceptor that performs three human-like perceptual actions (Focus, Shift, and Scatter) to progressively explore the interface and generate region proposals. To dynamically schedule these actions, we further design an Action Planner based on Monte Carlo Tree Search (MCTS). A region quality reward is employed to evaluate and select the highly instruction-relevant region, efficiently pruning redundant UI elements. Experiments demonstrate that DRS-GUI yields a 14% improvement on ScreenSpot-Pro for general and GUI-specific MLLMs (Qwen2.5-VL-7B and UGround-V1-7B), significantly enhancing grounding performance and generalization.

---

## 论文详细总结（自动生成）

# DRS-GUI 论文总结

## 1. 核心问题与整体含义

- **研究背景**：由多模态大模型（MLLM）驱动的 GUI 智能体正从规则脚本转向自然语言交互，其可靠性核心在于 **GUI grounding**——根据用户指令在截图中准确定位可执行的 UI 元素。
- **核心痛点**：真实 GUI 截图分辨率高、元素密集、无关组件多，MLLM 容易被视觉干扰，难以隔离与指令相关的目标。现有方法分为两类：
  - **单步全屏预测**（如 SeeClick、OS-Atlas、UGround）：缺乏注意力控制，在密集界面中定位不稳定；
  - **多步裁剪/缩放细化**（如 ECP、R-VLM、DiMo-GUI、LASER）：虽然逐步聚焦，但过程**单向不可逆**，一旦早期判断偏离语义线索，错误会累积且无法回溯。
- **人类启发**：人类在复杂界面中会动态调整感知范围，必要时回退、平移或重新扫描，并持续评估当前注意力是否接近目标。
- **论文目标**：提出 **DRS-GUI**，一个**免训练、即插即用**的动态区域搜索框架，在基础 MLLM 做最终坐标预测前，先通过可逆的区域搜索锁定与指令高度相关的紧凑区域，从而缓解视觉冗余与误差累积问题。

## 2. 方法论

### 2.1 核心思想

- 将 GUI grounding 重构为 **“先搜索、再预测”（search-then-predict）** 两阶段流程：
  - 区域搜索策略 \(\pi_S\) 先从全屏 \(S_{full}\) 与指令 \(T\) 中选出指令相关区域 \(R_{best}\)；
  - 基础定位模型 \(M\) 仅在 \(R_{best}\) 内进行坐标预测，即 \(R_{best}=\pi_S(S_{full},T),\ p=M(R_{best},T)\)。
- 框架由两个模块协同构成：**UI Perceptor**（感知与动作生成）与 **MCTS Action Planner**（动作调度与区域选择）。

### 2.2 UI Perceptor

- 使用 **OmniParser V2** 将当前区域解析为结构化 UI 元素集合 \(U=\{u_i=[b_i,d_i,i_i]\}\)，其中 \(b_i\) 为边界框、\(d_i\) 为 OCR 文本或图标描述、\(i_i\in\{0,1\}\) 表示是否可交互。
- 使用 **Instructor-large** 文本嵌入器，为指令和元素描述分别拼接**领域特定前缀** \(P_d\)（依据 GUI 应用类型与系统类型设计），再编码并均值池化，得到统一语义空间中的向量 \(e_T\) 与 \(e_{d_i}\)。
- 计算每个元素的语义相关度 \(s_i=\cos(e_T,e_{d_i})\)，作为动作执行与区域奖励评估的核心线索。

### 2.3 三种类人感知动作

- **Focus（聚焦）**：选取相关度 top-p% 元素，剔除偏离聚类中心的离群点，用最小外接框形成紧凑裁剪；若收缩不足则迭代剪枝直至满足目标收缩比。作用是压缩语义内容、抑制视觉杂乱。
- **Shift（平移）**：当高相关线索出现在与当前视图空间分离的区域时，按一致布局方向分组并将注意力重定位到该区域，同时尽量降低与上一区域的重叠（IoU ≤ 0.3）。作用是跳出无信息区域、结构化探索剩余界面。
- **Scatter（散开）**：当当前区域缺乏强或连贯语义线索时，纳入外部高相关元素并扩大视野，同时施加尺度约束（面积扩张上限 1.5×）以避免过度扩张。作用是恢复上下文感知、防止陷入过窄局部区域。

### 2.4 MCTS Action Planner

- 将每个区域状态 \(S=(R,U,\{s_i\})\) 视为搜索树节点，动作空间 \(A=\{\text{Focus},\text{Shift},\text{Scatter}\}\) 构成树边。
- 根节点由对全图执行一次 Focus 初始化，获得粗略全局视图。
- 在固定预算下迭代执行四阶段：
  - **节点选择**：按 UCT 策略平衡利用与探索，\(a^*=\arg\max_a [Q(S,a)+c\sqrt{\ln V(S)/V(S,a)}]\)；
  - **扩展**：在叶节点执行未尝试动作，生成新区域状态并插入为子节点；
  - **模拟与回传**：用复合区域质量奖励评估新区域，并将奖励沿访问路径回传，更新 Q 值与访问计数；
  - **终止选择**：搜索结束后选取奖励最高的区域 \(R_{best}=\arg\max_R r(R,T)\) 送入基础 MLLM。
- 关键参数：rollout 预算 \(N=8\)、深度上限 \(H=3\)、UCT 探索常数 \(c=1\)。

### 2.5 Region Quality Reward（区域质量奖励）

复合奖励由三项加权构成 \(r(R,T)=\alpha r_{rel}+\beta r_{cov}+\gamma r_{con}\)，权重 \(\alpha=0.4,\ \beta=0.4,\ \gamma=0.2\)：

- **Interaction Weighted Relevance**：对可交互元素赋权 \(w_i=1\)，非交互元素赋权 \(\lambda\in(0,1)\)，计算加权相关度 \(r_{rel}=\sum w_i s_i/\sum w_i\)，鼓励区域中的高相关线索对应可操作目标。
- **UI Coverage Consistency**：计算检测到的 UI 元素面积占区域面积比例 \(r_{cov}=\sum \text{Area}(b_i)/\text{Area}(R)\)，偏好包含真实 UI 结构的区域而非空白或装饰背景。
- **Semantic Concentration**：对相关度做温度 \(\tau\) 归一化得到 \(p_i\)，计算归一化熵的补 \(r_{con}=1-\frac{-\sum p_i\log p_i}{\log(N+\varepsilon)}\)，值越高表示语义焦点越集中。

## 3. 实验设计

- **数据集 / Benchmark**：
  - **ScreenSpot-V1** 与 **ScreenSpot-v2**：覆盖 Mobile、Web、Desktop 的通用 GUI 领域；
  - **ScreenSpot-Pro**：高分辨率专业软件界面，含 23 个真实软件、更密集复杂的 UI 布局，难度显著更高。
  - 评估指标：预测点落入真值边界框即判为正确，报告 grounding accuracy。
- **被集成的基础模型**：
  - 通用 MLLM：Qwen2.5-VL-3B-Instruct、Qwen2.5-VL-7B-Instruct；
  - GUI 专用模型：UGround-V1-2B、UGround-V1-7B。
- **对比方法**：QwenVL-7B、GPT-4o、SeeClick、Qwen2-VL-7B、OS-Atlas-4B/7B、ShowUI-2B、CogAgent-18B、Aria-UI、UGround-7B、Claude Computer Use、UI-TARS-7B、InternVL2-8B/4B、Fuyu-8B、Llama 3.2-V-11B 等。
- **消融实验**：
  - 动作空间组合（Focus / Focus+Shift / Focus+Shift+Scatter）；
  - 奖励项组合（\(r_{rel}\) / \(r_{rel}+r_{cov}\) / 三项全用）；
  - 感知迭代预算 \(N\) 的影响（图 8）；
  - 冗余减少分析（图 3：原始 vs. 最佳区域的平均像素面积与 UI 元素数量）；
  - 定性可视化（MCTS 搜索树、Focus/Shift/Scatter 动作案例、与 Qwen2.5-VL 的对比案例）。

## 4. 资源与算力

- 论文明确说明：**所有实验在 2 块 NVIDIA A6000 GPU 上完成**。
- 由于方法是**免训练**的（OmniParser V2 与 Instructor-large 均直接使用开源权重，不做微调），文中**未报告训练时长**。
- 文中**未量化推理时延、显存占用或 MCTS 搜索的额外计算开销**，仅通过迭代预算实验说明 \(N=8\) 在精度与效率间取得平衡。

## 5. 实验数量与充分性

- **实验规模**：3 个 benchmark 主实验（Table 1–3）+ 3 组消融（Table 4、Table 5、图 8）+ 冗余分析（图 3）+ 多组定性可视化（图 4–7），覆盖 4 个基础模型、6 个专业应用领域、多个参数量级。
- **充分性**：
  - 主实验同时验证通用 MLLM 与 GUI 专用模型，且覆盖 2B/3B/7B 不同规模，能支撑“即插即用”和“泛化性”的主张；
  - 消融实验系统拆解了动作空间与奖励项，并给出迭代预算的边际收益曲线，设计较为完整。
- **客观性与公平性考量**：
  - 对比方法结果大多**直接引用原论文**，并非在统一环境下重跑；不同方法的输入分辨率、训练数据、模型规模存在差异；
  - DRS-GUI 额外引入了 OmniParser V2 与 Instructor-large 等外部组件，与纯基础模型对比时并非严格等资源比较，论文对此未做计算开销归一化；
  - 消融实验主要在 UGround-V1-7B + ScreenSpot-V2 上进行，对其他模型/数据集的消融覆盖有限；
  - 整体实验设计在同类工作中属较充分，但公平性仍受上述因素约束。

## 6. 主要结论与发现

- **ScreenSpot-Pro 大幅提升**：Qwen2.5-VL-7B 从 26.8% 提升至 40.9%（+

+14.1 个百分点），UGround-V1-7B 从 31.7% 提升至 47.9%（+16.2 个百分点），在专业软件密集界面上的增益最为显著，说明可逆区域搜索对高分辨率、强干扰场景的缓解作用最强。
- **ScreenSpot-V2 / V1 稳定提升**：在通用 GUI 基准上，Qwen2.5-VL-3B/7B 与 UGround-V1-2B/7B 均获得一致提升，且提升幅度在 2B/3B 小模型上同样明显，表明该方法对小规模基础模型尤其友好，可作为低算力场景下的有效增强手段。
- **即插即用与模型无关性**：同一套免训练框架在通用 MLLM 与 GUI 专用模型、不同参数量级上均有效，验证了“先搜索、再预测”范式的通用性，而非依赖特定模型的训练先验。
- **动作空间消融结论**：Focus 单独使用已带来主要增益；加入 Shift 后进一步提升，说明结构化探索分离区域有助于定位远离初始焦点的目标；再加入 Scatter 后在缺乏强语义线索的场景下带来额外收益，三者互补构成完整类人感知循环。
- **奖励项消融结论**：仅用 \(r_{rel}\) 时已有效，加入 \(r_{cov}\) 后抑制了空白/装饰区域的误选，加入 \(r_{con}\) 后进一步偏好语义集中的紧凑区域，三项组合取得最佳效果，验证了复合奖励设计的必要性。
- **冗余减少分析**：最佳区域相对原始全屏在平均像素面积与 UI 元素数量上均显著下降，说明搜索过程确实实现了“语义压缩”，把基础模型的注意力约束到与指令相关的紧凑子区域，而非简单放大或平移。
- **迭代预算的边际收益**：随 \(N\) 增大精度先升后趋饱和，\(N=8\) 附近在精度与搜索开销之间取得较好平衡，过大的预算收益递减。
- **定性观察**：MCTS 搜索树可视化显示规划器能自适应选择 Focus/Shift/Scatter；对比案例中，基线模型在密集界面易被无关组件误导，而 DRS-GUI 通过区域收敛稳定命中目标。

## 7. 局限与启示（补充评价）

- **方法层面**：
  - 框架依赖 OmniParser V2 的元素检测与 Instructor-large 的语义嵌入，**感知模块的漏检/误检与嵌入质量会成为性能上限**；论文未系统分析感知误差对最终定位的影响。
  - 语义相关度基于文本嵌入的余弦相似度，对**纯图标、无 OCR 文本或描述模糊的元素**可能不够稳健，尽管 OmniParser 提供图标描述可部分缓解。
  - MCTS 的动作选择与奖励评估均为启发式设计，超参数（\(\alpha,\beta,\gamma,\lambda,\tau,p\%\)、IoU 阈值、面积扩张上限等）较多，论文未给出完整的敏感性分析。
- **实验层面**：
  - 缺少与多步裁剪类方法（如 DiMo-GUI、LASER）在**同等外部组件与计算预算**下的直接对比；
  - 未报告端到端推理时延与显存开销，实际部署中的效率代价尚不明确；
  - 消融覆盖面偏窄（主要集中在单一模型与单一数据集），跨模型、跨数据集的消融稳健性有待补充。
- **启示**：
  - 将“区域搜索”与“坐标预测”解耦，是把昂贵的基础模型调用留给高价值子区域的通用思路，可迁移到其他视觉定位与文档理解任务；
  - 可逆、可回退的感知动作设计，为缓解多步细化方法的误差累积提供了可借鉴的范式；
  - 未来可与学习式搜索策略、更强感知模块或轻量化嵌入器结合，以降低外部组件依赖与推理成本。

（完）

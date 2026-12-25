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
evidence: 面向GUI元素定位的免训练动态区域搜索，含聚焦、平移与散布等感知动作
tldr: 现有MLLM在杂乱高分辨率GUI截图中精确定位指令相关元素仍然困难，难以从大量无关界面组件中找到目标。受人类动态调整感知范围的启发，论文提出免训练的动态区域搜索框架DRS-GUI，引入轻量UI感知器执行聚焦、平移与散布三种类人感知动作，逐步探索界面并生成候选区域。该框架可无缝集成到现有MLLM中，在GUI定位任务上取得显著提升。工作将主动视觉搜索与局部放大思想引入细粒度界面元素理解。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1448, \"height\": 421}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 441, \"height\": 387}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1024, \"height\": 725}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 456, \"height\": 264}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1898, \"height\": 1068}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1769, \"height\": 995}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 1630, \"height\": 917}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1625, \"height\": 914}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 457, \"height\": 668}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 8, \"index\": 29, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 2288, \"height\": 1590}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 2880, \"height\": 1800}]"
motivation: 高分辨率GUI截图包含大量无关界面组件，现有MLLM难以准确找到并定位指令相关的界面元素。
method: 论文提出免训练的DRS-GUI框架，用轻量UI感知器执行聚焦、平移、散布三种类人感知动作，动态探索界面并生成候选区域。
result: 该框架可直接集成到现有MLLM中，在GUI元素定位基准上显著优于已有方法。
conclusion: 将类人主动区域搜索引入GUI理解，为高分辨率截图上的细粒度界面元素定位提供了通用免训练方案。
---

## Abstract
GUI agents powered by Multimodal Large Language Models (MLLMs) have demonstrated impressive capability in understanding and executing user instructions. However, accurately grounding instruction-relevant elements from high-resolution screenshots cluttered with irrelevant UI components remains challenging for existing approaches. Inspired by how humans dynamically adjust their perceptual scope to locate task-related regions on complex screens, we propose DRS-GUI, a training-free dynamic region search framework for GUI grounding that can be seamlessly integrated into existing MLLMs. DRS-GUI introduces a lightweight UI Perceptor that performs three human-like perceptual actions (Focus, Shift, and Scatter) to progressively explore the interface and generate region proposals. To dynamically schedule these actions, we further design an Action Planner based on Monte Carlo Tree Search (MCTS). A region quality reward is employed to evaluate and select the highly instruction-relevant region, efficiently pruning redundant UI elements. Experiments demonstrate that DRS-GUI yields a 14% improvement on ScreenSpot-Pro for general and GUI-specific MLLMs (Qwen2.5-VL-7B and UGround-V1-7B), significantly enhancing grounding performance and generalization.

---

## 论文详细总结（自动生成）

# DRS-GUI 论文结构化总结

## 1. 核心问题与研究动机

- **背景**：由多模态大模型（MLLM）驱动的 GUI Agent 正从规则脚本控制转向自然语言交互，其可靠性根本上取决于 **GUI Grounding**（将用户指令准确映射为屏幕上的可执行 UI 元素坐标）。
- **核心痛点**：真实 GUI 截图往往**高分辨率、视觉密集**，包含大量与指令无关的冗余组件，会分散 MLLM 注意力，导致定位失败。
- **现有两大范式的不足**：
  - **单步全屏预测**（SeeClick、OS-Atlas、UGround 等）：无显式注意力控制，在密集高分辨率界面上性能显著退化。
  - **多步迭代细化/裁剪放大**（ECP、R-VLM、DiMo-GUI、LASER 等）：虽具渐进聚焦能力，但过程是**单向不可逆**的——早期一旦偏离语义线索，误差不可恢复、持续累积。
- **类人启发**：人类在复杂屏幕上的搜索并非单调收窄，而是“扫描布局 → 逐步聚焦 → 不确定时后退或切换注意力”的**自适应、可逆**过程，并天然伴随“当前注意力是否靠近目标”的评估信号。
- **论文主张**：可靠的 GUI Grounding 框架应具备两项能力——(1) **动态感知**（可修正/切换视野，而非承诺单一路径）；(2) **区域质量评估**（每步提供可度量信号，防止早期误差累积）。
- **整体含义**：论文将 GUI Grounding 重构为“**先搜索、后预测**”（search-then-predict）的流程，在基座 MLLM 做最终坐标预测之前，先动态搜索并确定一个语义相关的推理区域；且全过程**免训练**，可作为即插即用模块集成到现有 MLLM。

## 2. 方法论

### 2.1 问题形式化
- 传统形式：指令 $T \rightarrow$ 全屏 $S_{full}$ 中的坐标 $p=(x,y)$。
- 论文重写为：先由搜索策略 $\pi_S$ 找到指令相关区域 $R_{best}\subset S_{full}$，再由基座模型 $M$ 仅在该区域内定位：
  $$R_{best}=\pi_S(S_{full},T),\quad p=M(R_{best},T)$$
- 目标：将 $\pi_S$ 实现为高效、**可逆**的动态搜索流程，不重训模型。

### 2.2 UI Perceptor（UI 感知器）
- **元素解析**：采用 OmniParser V2 提取结构化 UI 元素 $U=\{u_i\mid u_i=[b_i,d_i,i_i]\}$，其中 $b_i$ 为框、$d_i$ 为语义描述（OCR 文本或图标描述）、$i_i\in\{0,1\}$ 表示是否可交互。
- **领域对齐语义嵌入**：使用 instructor-large 嵌入器，在指令与元素描述前拼接**按应用类型/系统类型设计的领域特定前缀 $P_d$**：
  $$e_T=\text{Embedder}(P_d\oplus T),\quad e_{d_i}=\text{Embedder}(P_d\oplus d_i)$$
  经末层隐状态均值池化得到定长向量，并计算余弦相关性 $s_i=\cos(e_T,e_{d_i})$。
- **三种类人感知动作**（基于相关性分数列表 $\{s_i\}$ 调整视野）：
  - **Focus（聚焦）**：取相关性 top-$p\%$ 元素，剔除框中心偏离聚类质心的空间离群点，用最小外接框形成紧凑裁剪；若收缩不足，则迭代剪除最远元素直至满足目标收缩比。
  - **Shift（平移）**：当高相关线索出现在空间分离区域时，按一致布局方向（上/左等）分组并重新居中，构造与前一区域**最小重叠（IoU ≤ 0.3）**的新区域，实现有目的的注意力迁移。
  - **Scatter（散布/扩展）**：当当前区域缺乏强/一致语义线索时，收集区域外高相关元素并扩大视野，同时施加尺度约束（面积扩张 ≤ 1.5×）避免过度扩张，恢复上下文感知。

### 2.3 基于 MCTS 的 Action Planner
- **状态定义**：节点 $S=(R,U,\{s_i\})$，即当前裁剪区域 + 解析元素集 + 元素级相关性分数；动作空间 $A=\{\text{Focus},\text{Shift},\text{Scatter}\}$，动作直接生成子区域，构成搜索树边。
- **流程四阶段**（固定搜索预算下迭代）：
  1. **节点选择**：根节点由全图一步 Focus 初始化；按 UCT 策略遍历：
     $$a^*=\arg\max_{a\in A(S)}\left[Q(S,a)+c\sqrt{\tfrac{\ln V(S)}{V(S,a)}}\right]$$
     平衡高奖励区域的利用与未充分访问分支的探索，直至到达叶节点。
  2. **扩展**：在叶节点执行未尝试动作 $a$ 生成新状态 $s'$ 并作为子节点插入；若动作已耗尽或达最大搜索次数则跳过。
  3. **模拟与反向传播**：用复合区域质量奖励评估新区域，奖励沿访问路径回传，更新 $Q$ 值与访问计数 $V$。
  4. **最终选择**：搜索终止后取奖励最高区域 $R_{best}=\arg\max_R r(R,T)$ 送入基座 MLLM 做最终定位。
- **超参数**：迭代预算 $N=8$、树深上限 $H=3$、UCT 探索常数 $c=1$。

### 2.4 Region Quality Reward（区域质量奖励）
复合奖励由三项加权构成：
1. **交互加权相关性**：交互元素更可能是定位目标，权重 $w_i=1$（可交互）或 $\lambda\in(0,1)$（否则），
   $$r_{rel}=\frac{\sum_i w_i s_i}{\sum_i w_i+\epsilon}$$
2. **UI 覆盖率一致性**：区域内检测到的 UI 元素面积占比，
   $$r_{cov}=\frac{\sum_i \text{Area}(b_i)}{\text{Area}(R)}$$
   高覆盖代表含真实界面结构而非空白/装饰。
3. **语义集中度**：以温度 $\tau$ 归一化相关性为 $p_i$，计算归一化熵的补，
   $$r_{con}=1-\frac{-\sum_i p_i\log p_i}{\log(N+\epsilon)}$$
   越高表示语义焦点越清晰。
- **总奖励**：$r(R,T)=\alpha r_{rel}+\beta r_{cov}+\gamma r_{con}$，默认 $\alpha=0.4,\beta=0.4,\gamma=0.2$。

## 3. 实验设计

- **数据集 / Benchmark**：
  - **ScreenSpot-V1** 与 **ScreenSpot-v2**：覆盖 Mobile / Web / Desktop 通用 GUI 域。
  - **ScreenSpot-Pro**：高分辨率专业软件场景，含 23 个真实软件界面，元素更密集复杂，难度显著更高。
  - **评价指标**：预测点落在真值边界框内即判定正确，报告 Grounding 准确率。
- **基座模型（验证通用性与即插即用）**：
  - 通用 MLLM：Qwen2.5-VL-3B-Instruct、Qwen2.5-VL-7B-Instruct。
  - GUI 专用模型：UGround-V1-2B、UGround-V1-7B。
- **对比方法**：
  - ScreenSpot-Pro（Tab.1）：QwenVL-7B、GPT-4o、SeeClick、Qwen2-VL-7B、OS-Atlas-4B、ShowUI-2B、CogAgent-18B、Aria-UI、UGround-7B、Claude Comp.Use、OS-Atlas-7B、UI-TARS-7B 等十余个基线。
  - ScreenSpot-V1/V2（Tab.2/3）：Llama 3.2-V-11B、GPT-4V、Fuyu-8B、InternVL2-8B/4B、CogAgent-18B、SeeClick、OS-Atlas-4B、UGround-7B、Qwen2-VL-7B、Qwen2.5-VL-7B、UGround-V1-7B 等。
- **消融实验**：
  - 感知动作空间组合（Focus / Shift / Scatter，Tab.4）。
  - 区域质量奖励项组合（$r_{rel}$ / $r_{cov}$ / $r_{con}$，Tab.5）。
  - 感知迭代预算 $N$ 的影响曲线（Fig.8）。
- **其他分析**：冗余削减统计（平均像素面积与 UI 元素数对比，Fig.3）、MCTS 搜索树可视化（Fig.4）、三种感知动作的定性示例（Fig.5）、与基线模型的定性对比（Fig.6/7）。
- **实现配置**：Focus 保留 top 15% 相关元素；Scatter 追加 top 10% 外部元素且面积扩张限 1.5×；Shift 以 top 15% 外部锚点重定位、IoU ≤ 0.3。

## 4. 资源与算力

- 论文明确说明：**全部实验在两块 NVIDIA A6000 GPU 上完成**。
- 由于方法是**完全免训练**的（不微调、不额外训练任何模型），因此**未涉及训练时长、训练数据规模或训练算力**

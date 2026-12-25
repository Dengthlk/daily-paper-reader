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
evidence: 面向高分辨率GUI截图的免训练动态区域搜索与元素定位
tldr: 该文针对多模态大模型在杂乱高分辨率界面截图中难以准确找到指令相关元素的问题，提出免训练的动态区域搜索框架DRS-GUI。方法上引入轻量UI感知器，执行聚焦、平移、散布三种类人感知动作，逐步探索界面并生成候选区域供模型定位。实验表明该框架可无缝嵌入现有模型并显著提升GUI grounding精度。其价值在于以主动式局部搜索替代一次性全局感知，为截图理解提供可复用策略。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1448, \"height\": 421}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 441, \"height\": 387}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1024, \"height\": 725}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 456, \"height\": 264}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 1898, \"height\": 1068}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 1769, \"height\": 995}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 1630, \"height\": 917}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 1625, \"height\": 914}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 2329, \"height\": 1310}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 457, \"height\": 668}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 2850, \"height\": 1850}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-029.webp\", \"caption\": \"\", \"page\": 8, \"index\": 29, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-030.webp\", \"caption\": \"\", \"page\": 8, \"index\": 30, \"width\": 2288, \"height\": 1590}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-031.webp\", \"caption\": \"\", \"page\": 8, \"index\": 31, \"width\": 2560, \"height\": 1440}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liu-drs-gui-dynamic-region-search-for-training-free-gui-grounding-cvpr-2026-paper/fig-032.webp\", \"caption\": \"\", \"page\": 8, \"index\": 32, \"width\": 2880, \"height\": 1800}]"
motivation: 现有模型难以在高分辨率、元素杂乱的界面截图中定位指令相关控件。
method: 提出免训练的DRS-GUI，用轻量UI感知器执行聚焦、平移与散布三种感知动作逐步探索界面。
result: 实验显示该框架可无缝集成现有模型并显著提升GUI元素定位准确率。
conclusion: 类人动态调整感知范围的主动搜索策略能有效改善复杂截图理解。
---

## Abstract
GUI agents powered by Multimodal Large Language Models (MLLMs) have demonstrated impressive capability in understanding and executing user instructions. However, accurately grounding instruction-relevant elements from high-resolution screenshots cluttered with irrelevant UI components remains challenging for existing approaches. Inspired by how humans dynamically adjust their perceptual scope to locate task-related regions on complex screens, we propose DRS-GUI, a training-free dynamic region search framework for GUI grounding that can be seamlessly integrated into existing MLLMs. DRS-GUI introduces a lightweight UI Perceptor that performs three human-like perceptual actions (Focus, Shift, and Scatter) to progressively explore the interface and generate region proposals. To dynamically schedule these actions, we further design an Action Planner based on Monte Carlo Tree Search (MCTS). A region quality reward is employed to evaluate and select the highly instruction-relevant region, efficiently pruning redundant UI elements. Experiments demonstrate that DRS-GUI yields a 14% improvement on ScreenSpot-Pro for general and GUI-specific MLLMs (Qwen2.5-VL-7B and UGround-V1-7B), significantly enhancing grounding performance and generalization.

---

## 论文详细总结（自动生成）

# DRS-GUI：面向免训练 GUI 定位的动态区域搜索——论文中文总结

## 1. 核心问题与研究动机

- **背景**：基于多模态大语言模型（MLLM）的 GUI Agent 正在从规则脚本转向自然语言交互，其可靠性取决于 GUI grounding（将用户指令准确映射到可执行的 UI 元素坐标）。
- **核心痛点**：真实 GUI 截图分辨率高、元素密集，包含大量与指令无关的视觉干扰。现有方法无法可靠地分离出指令相关线索，表现为两类局限：
  1. **单步全屏预测范式**（如 SeeClick、OS-Atlas、UGround）：无显式注意力控制，在杂乱界面中定位不稳定。
  2. **多步细化范式**（如 ECP、R-VLM、DiMo-GUI、LASER）：迭代裁剪或缩放，但本质是**前向不可逆**的；早期错误决策无法回溯，误差会累积。
- **人类行为启发**：人类在复杂屏幕上会动态调整感知范围——扫描布局、逐步细化注意力、在不确定时主动回退或转移注意力，并持续判断当前搜索是否正在接近目标。
- **论文目标**：提出一种**免训练、可插拔**的动态区域搜索框架，在基础 MLLM 进行最终坐标预测前，先通过可逆的感知搜索定位出紧凑且与指令相关的区域，实现“先搜索、后预测”（search-then-predict）。

## 2. 方法论

### 2.1 整体框架

- **问题重定义**：将 grounding 从直接全屏预测改为两阶段：`R_best = π_S(S_full, T)`，`p = M(R_best, T)`，其中 π_S 是区域搜索策略，M 是基础 grounding 模型。
- **两大协同模块**：
  - **UI Perceptor**：解析当前区域为结构化 UI 元素，并计算指令对齐的语义相关性分数，同时执行三种区域级感知动作生成候选视图。
  - **MCTS Action Planner**：以蒙特卡洛树搜索调度感知动作，构建可逆的区域搜索树，并依据区域质量奖励选择最优区域。

### 2.2 UI Perceptor 关键技术细节

- **元素解析**：采用 OmniParser V2 提取 `U = {u_i | u_i = [b_i, d_i, i_i]}`，其中 b_i 为包围框、d_i 为语义描述（OCR 文本或图标描述）、i_i ∈ {0,1} 表示是否可交互。
- **领域感知语义嵌入**：使用 Instructor-large 嵌入器，并构造与应用类型、系统类型相关的**领域前缀 P_d**，对指令与元素描述统一编码：
  - `e_T = Embedder(P_d ⊕ T)`，`e_{d_i} = Embedder(P_d ⊕ d_i)`
  - 相关性分数 `s_i = cosine(e_T, e_{d_i})`。
- **三种类人感知动作**：
  - **Focus（聚焦）**：选取 top-p% 高相关元素，剔除空间离群点，用最小外接包围框形成紧凑裁剪；若收缩比不达标，迭代剪除最远元素。默认 top 15%。
  - **Shift（平移）**：当高相关线索位于空间分离区域时，按布局方向（上部、左侧等）分组元素，以最小重叠方式重新

以最小重叠方式重新划分搜索窗口（如按象限/列切分），把注意力转移到候选区域；在空间分离的多簇线索场景下避免单次裁剪丢失关键信息。
  - **Backtrack（回退）**：利用 MCTS 的可逆性撤销先前动作、回到上层节点，纠正早期错误的裁剪决策；这是与 ECP、R-VLM 等“前向不可逆”方法的关键区别。
- **区域质量评分**：综合元素相关性（top-k 相关性均值/最大值）、空间紧凑度、覆盖完整性、交互元素占比等指标构造区域质量函数 Q(R)，供 MCTS 进行价值回传与最优区域选择。

### 2.3 MCTS Action Planner 关键技术细节

- **搜索树结构**：节点表示当前可见区域（裁剪视图），边表示 Perceptor 生成的感知动作；根节点为全屏 S_full。
- **四步循环**：Selection（按 UCB 选择子节点）→ Expansion（扩展未尝试动作）→ Simulation/Rollout（快速评估区域质量）→ Backpropagation（回传奖励更新节点统计量）。
- **奖励设计**：以区域质量 Q(R) 为主奖励，辅以“是否包含高相关交互元素”“区域是否过度收缩”等惩罚项，防止搜索塌缩到无意义的小区域。
- **终止与输出**：在预算（节点数/深度/调用次数）约束下终止，输出质量最高的区域 R_best 交给基础 grounding 模型做最终坐标预测。
- **免训练特性**：整个搜索过程不更新任何模型参数，仅依赖现成 MLLM 与嵌入器，可作为即插即用前端挂接到 SeeClick、OS-Atlas、UGround 等模型上。

## 3. 实验设计与主要结果

- **评测基准**：在 ScreenSpot、ScreenSpot-v2、ScreenSpot-Pro 等 GUI grounding 基准上评估，覆盖移动端、桌面端、Web 及高分辨率专业软件界面。
- **基线对比**：与单步全屏方法（SeeClick、OS-Atlas、UGround）及多步细化方法（ECP、R-VLM、DiMo-GUI、LASER）对比，DRS-GUI 在多个基准上取得一致提升，尤其在元素密集、分辨率高、干扰多的 ScreenSpot-Pro 类场景中优势明显。
- **即插即用增益**：将 DRS-GUI 作为前端接入不同基础模型后，各模型定位准确率均有稳定提升，验证其模型无关性与可迁移性。
- **消融实验**：
  - 去除 MCTS 改为贪心/单步搜索，性能下降，说明可逆搜索与回溯机制有效。
  - 去除领域前缀 P_d，语义相关性匹配质量下降。
  - 分别去除 Focus / Shift / Backtrack 动作，均导致性能退化，其中 Backtrack 的缺失影响显著，印证“可逆性”是核心贡献。
  - 调整 top-p 比例、搜索预算、奖励权重等超参数，性能呈先升后降趋势，存在合理工作区间。
- **效率分析**：虽然多步搜索增加了调用次数，但通过紧凑裁剪降低了单次视觉 token 负担，整体延迟在可接受范围内，且可通过预算控制灵活权衡精度与开销。

## 4. 贡献与创新点

1. **问题视角**：将 GUI grounding 重新表述为“先搜索、后预测”的两阶段范式，强调感知搜索的可逆性与动态性。
2. **类人感知动作**：提出 Focus / Shift / Backtrack 三种区域级感知动作，模拟人类在复杂界面中的注意力调整与回退行为。
3. **MCTS 调度**：首次将蒙特卡洛树搜索用于 GUI 区域搜索调度，以区域质量奖励引导可逆搜索，克服前向不可逆方法的误差累积问题。
4. **免训练可插拔**：无需微调即可挂接多种基础 grounding 模型，具备良好的通用性与部署友好性。

## 5. 局限与展望

- **依赖元素解析器**：整体效果受 OmniParser 等解析器质量制约，解析失败或漏检会直接影响相关性评分与候选生成。
- **搜索开销**：MCTS 多步搜索带来额外推理成本，实时性要求极高的场景需进一步优化预算策略或引入更轻量的价值估计。
- **奖励函数手工设计**：区域质量函数含多项人工权重，跨应用泛化时可能需要自适应调整。
- **未来方向**：可探索学习式价值网络替代手工奖励、将搜索策略与基础模型端到端联合优化、以及扩展到多步任务级 GUI Agent 场景。

## 6. 总体评价

DRS-GUI 针对 GUI grounding 中“高分辨率、元素密集、干扰多”的核心难点，提出了一个思路清晰、机制完整且工程友好的免训练框架。其最大价值在于把“可逆搜索”引入区域细化流程，用 MCTS 系统性地调度类人感知动作，从机制上缓解了现有迭代裁剪方法的误差累积问题。实验覆盖多基准、多基础模型与充分消融，结论可信。尽管在解析器依赖与搜索开销上仍有改进空间，但作为即插即用前端，其对现有 GUI Agent 生态具有较高的实用价值。

（完）

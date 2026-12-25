---
title: "UI-Lens: Assessing General MLLMs' Potential to Automate UI Display Quality Assurance"
title_zh: UI-Lens：评估通用多模态大模型自动化UI显示质量保障的潜力
authors: "Xiang, Wei, Wu, Yexinrui, Chen, Xinli, Li, Xinran, Chen, Shi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_UI-Lens_Assessing_General_MLLMs_Potential_to_Automate_UI_Display_Quality_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 构建基准评测MLLM对UI元素边界、内容缺失与布局缺陷的细粒度理解
tldr: 该文针对通用多模态大模型能否胜任真实复杂界面显示缺陷检测缺乏系统验证的问题，构建了首个中文UI显示质量检测基准UI-Lens。该基准包含设计专家精细标注的4759个页面，覆盖六类显示缺陷，重点考察细粒度元素边界理解、内容缺失检测与界面语义一致性推理。作者系统评测了10个主流模型，揭示了当前MLLM在细粒度UI理解上的能力边界与不足。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2058, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 3870, \"height\": 2936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 3728, \"height\": 1698}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 4256, \"height\": 1414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 3296, \"height\": 712}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 6108, \"height\": 1408}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1476, \"height\": 1530}]"
motivation: 真实复杂界面的显示缺陷检测需要细粒度元素边界理解与内容缺失推理，但MLLM能力尚未被验证。
method: 构建首个中文UI显示缺陷基准UI-Lens，含4759页专家标注页面与六类缺陷，并系统评测10个主流模型。
result: 评测揭示了主流多模态模型在细粒度UI元素边界与缺失内容检测上的明显能力短板。
conclusion: 为GUI截图细粒度元素理解与布局质量评估提供了首个多维度基准与实证诊断。
---

## Abstract
User Interface (UI) display defect detection poses challenges far beyond UI understanding, requiring fine-grained element boundary understanding, missing-content detection, and reasoning about sequential interface semantic consistency. However, the capabilities of multimodal large language models (MLLMs) and vision-language models (VLMs) for detecting UI defects in realistic, complex interfaces have not been systematically validated. To fill this gap, we present UI-Lens, the first multi-dimensional UI display detection benchmark for Chinese-language UI scenarios. The dataset comprises 4,759 pages meticulously annotated by design experts, covering six core display defect categories. We conduct a systematic evaluation of 10 mainstream models (8 closed-source, 2 open-source). Results show clear shortcomings in current models: for tasks requiring fine-grained element boundary understanding, performance is near random, with task-average F1 scores of 20.36% and 31.21% on Text Overflow and Container Overlap, respectively; for sequential interface semantic consistency (e.g., Text Inconsistency), the task-average F1 score is only 10.61%, indicating severe underperformance. We release UI-Lens to catalyze research toward more robust UI display defect detection with fine-grained boundary awareness in realistic, complex interfaces.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：通用 MLLM/VLM 在“识别 UI 是什么”上表现较好，但 UI 显示缺陷检测要求判断“内容是否被部分渲染、遮挡、裁剪或跨页面不一致”，属于更细粒度的视觉辨别与界面语义推理任务。
- **现实背景**：文本溢出、内容裁剪、容器重叠、内容未显示、异常省略、文本不一致等显示缺陷在复杂商业应用中普遍存在，会损害可用性与用户信任。
- **研究空白**：现有 UI 理解/OCR 基准多关注干净页面或组件识别；移动 UI 缺陷检测又常依赖较老的 RICO 等数据，难以反映现代商业应用的复杂样式与交互逻辑。当前 MLLM/VLM 在真实复杂界面上的显示缺陷检测能力缺乏系统验证。
- **整体含义**：论文构建 **UI-Lens** 基准，系统评估主流多模态模型在真实商业 UI 显示缺陷检测中的能力边界，揭示其在细粒度边界理解与跨界面语义一致性推理上的严重不足。

## 2. 方法论

- **核心思想**：构建一个面向真实商业移动 UI 的多维度显示缺陷检测基准，以专家标注的细粒度缺陷类型和任务形式，评估通用 MLLM/VLM 是否具备自动化 UI 显示质量保障潜力。
- **数据构建**：
  - 从 11 个商业应用、21 种设备、4 类操作系统采集真实 UI，覆盖社交、电商、生活服务、拍摄创作、图文阅读等场景。
  - 显式纳入大字体模式、深色模式、旋转等挑战性条件。
  - 因真实缺陷稀缺，邀请 8 名资深 UI/UX 设计专家基于真实界面用 Figma 合成 1,030 个中文正样本。
  - 合成数据与真实数据一致性验证：平均准确率 62.82% vs. 61.81%，类别间 Pearson 相关系数 \(r=0.88\)。
- **缺陷分类体系**：六类缺陷分为三大类：
  - **元素边界缺陷**：Text Overflow、Cropped Content、Container Overlap；
  - **内容缺失缺陷**：Undisplayed Content、Abnormal Text Ellipsis；
  - **语义不一致缺陷**：Text Inconsistency，通常需跨多个界面判断。
- **标注流程**：
  - 8 名专家共同制定标注规范；
  - 两阶段：初标边界框，再由不同专家交叉复核与仲裁；
  - 在 1,000 个多专家标注实例上计算 Krippendorff’s alpha = 0.8417，表明标注可靠性较高。
- **任务形式**：
  - **单界面缺陷检测**：对五类单界面缺陷分别做二分类，数据集保持约 1:1 正负样本，因此 50% 准确率代表随机猜测；使用 Accuracy、Precision、Recall、F1。
  - **序列界面缺陷检测**：针对 Text Inconsistency，构造跨页面答案集，采用开放召回评估，引入 judge model 判断模型输出与标准答案在页面交集和问题描述上的一致性；主要使用 Precision、Recall、F1。
- **指标公式**：
  - \(\text{Accuracy}=(TP+TN)/(TP+TN+FP+FN)\)
  - \(\text{Precision}=TP/(TP+FP)\)
  - \(\text{Recall}=TP/(TP+FN)\)
  - \(\text{F1}=2\times \text{Precision}\times \text{Recall}/(\text{Precision}+\text{Recall})\)
- **评测协议**：零样本 CoT，统一 prompt 工程；每个模型在每种设置下运行两次并取平均。

## 3. 实验设计

- **数据集/场景**：
  - 中文版 UI-Lens：4,759 个 UI 页面，5,356 个缺陷实例；其中单界面缺陷 4,156 张图，正样本 2,078 张，4,621 个实例，平均每图 2.22 个缺陷；序列缺陷含 89 个序列，平均 6.8 个界面、8.1 个标注实例，共 735 个实例。
  - 论文还提到将开源英文版，含 3,392 个英文界面；正文实验主要报告中文子集。
- **Benchmark 任务**：
  - 五个单界面二分类任务：Text Overflow、Cropped Content、Container Overlap、Undisplayed Content、Abnormal Text Ellipsis。
  - 一个序列界面任务：Text Inconsistency。
- **对比模型**：正文评测 9 个主流模型：
  - 闭源：Seed1.6、Seed1.6-Vison、Seed1.5-VL、GPT-5、GPT-4.1、GPT-4o、Gemini-2.5-Pro；
  - 开源：Qwen3-VL-235B-A22B、GLM-4.5V。
- **额外实验**：
  - 提示策略对比：0-shot、Self-correction、FGVP、One-shot CoT，在 Gemini-2.5-Pro 与 Seed1.6-Vison 上测试。
  - 单界面错误分析：重点分析 Gemini-2.5-Pro 的错误类型与成因。
  - 序列界面错误分析：分析召回/未召回样本特征。
- **评估指标**：Accuracy、Precision、Recall、F1；序列任务不使用 Accuracy。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、数量、训练时长或推理算力规模。
- 该工作主要是基准构建与零样本评测，未报告模型训练过程；因此无法从文中判断具体算力消耗。
- 文中仅说明对模型进行零样本 CoT 评测、每个设置运行两次取平均，但未给出硬件配置与运行成本。

## 5. 实验数量与充分性

- **实验规模**：
  - 9 个模型 × 5 个单界面任务 + 1 个序列任务，形成约 54 组模型-任务评测；
  - 2 个 SOTA 模型 × 4 种提示策略的对比；
  - 合成数据与真实数据一致性验证，基于 35,308 个预测；
  - 1,000 个实例的多专家标注一致性统计；
  - 针对最佳模型的单界面错误分类与序列错误分析。
- **充分性**：
  - 覆盖闭源/开源、多厂商模型，任务涵盖边界、内容缺失、跨页语义一致性，具有较好的多维诊断性。
  - 1:1 正负平衡使随机基线明确，便于解释准确率。
  - 专家标注、交叉复核、一致性系数和合成数据验证增强了可信度。
- **客观性与公平性**：
  - 统一零样本 CoT prompt，两次运行取平均，模型间比较相对公平。
  - 但未报告置信区间、显著性检验或方差；部分模型在个别任务出现 N/A；序列任务依赖 judge model，可能引入评估偏差。
  - 未进行微调或领域适应实验，因此结论主要反映“通用零样本能力”，不能直接等同于经过 UI 专项训练后的上限。

## 6. 主要结论与发现

- **整体性能差**：多数模型任务平均准确率仅约 50%–75%，最佳模型如 Seed1.6-Vison、Gemini-2.5-Pro 的模型平均 F1 也仅约 64%–66%。
- **细粒度边界任务接近随机**：
  - Text Overflow 任务平均 F1 仅 22.19%；
  - Container Overlap 为 33.75%；
  - Cropped Content 为 42.05%；
  - 对应准确率分别约 50.04%、54.14%、54.07%，接近随机猜测。
- **跨界面语义一致性最困难**：Text Inconsistency 任务平均 F1 仅 11.44%，显示跨页面推理能力严重不足。
- **内容缺失任务相对可管理**：Undisplayed Content 平均 F1 为 57.78%，Abnormal Text Ellipsis 为 75.24%。
- **精确率-召回率权衡明显**：Gemini-2.5-Pro 倾向高召回但低精确率；Seed1.5-VL 倾向高精确率但低召回，均难以直接用于高覆盖或低误报场景。
- **提示策略增益有限**：Self-correction、FGVP、One-shot 等策略带来的 F1 提升仅约 +0.60 至 +2.48，说明仅靠 prompt 难以解决细粒度视觉辨别问题。
- **错误类型揭示能力缺陷**：
  - “Minor Defect”占比最高（29.5%），模型难以发现像素级文本截断或缺失元素；
  - 存在“Hallucination”，把正常留白误判为缺陷；
  - 难以区分设计意图与真实缺陷；
  - 缺乏交互语境理解，将可滚动区域的正常裁剪误判为缺陷；
  - 序列任务中模型偏重浅层数字/文本比较，缺乏路径级状态跟踪。

## 7. 优点

- **基准定位清晰**：聚焦真实商业 UI 显示缺陷，而非一般 UI 理解或 OCR，填补系统评测空白。
- **数据真实性与多样性较好**：覆盖 11 个商业应用、21 种设备、4 类 OS，并包含大字体、深色模式等挑战场景。
- **专家标注质量高**：8 名 UI/UX 专家参与，两阶段交叉验证，Krippendorff’s alpha 达 0.8417。
- **合成数据补充有验证**：针对真实缺陷稀缺问题合成 1,030 个正样本，并通过准确率与相关性验证其与真实数据的一致性。
- **任务设计多维**：同时考察细粒度边界理解、内容缺失感知和跨界面语义一致性，任务分类体系较系统。
- **评估较全面**：覆盖 9 个主流闭源/开源模型，报告 Accuracy、Precision、Recall、F1，并做提示策略对比与错误分析。
- **诊断价值强**：不仅给出分数，还分析错误类型与能力瓶颈，为后续方法改进提供方向。
- **公开基准**：承诺发布 UI-Lens 及英文版本，有利于复现和后续研究。

## 8. 不足与局限

- **数据规模相对有限**：中文子集 4,759 页，且真实缺陷稀缺，部分依赖专家合成；合成样本虽经一致性验证，仍可能存在分布偏差。
- **语言与平台覆盖有限**：正文实验主要基于中文移动 UI；英文版将开源但未充分报告实验结果；未覆盖桌面 Web、平板以外更广泛平台。
- **任务形式较简化**：单界面任务被形式化为二分类，虽有边界框标注，但主评测未要求模型输出精确定位框；序列任务采用开放召回 + judge model，评估流程较复杂且可能受 judge 偏差影响。
- **模型版本与可复现性**：多个闭源模型版本未完全固定或难以复现；不同模型推理参数、上下文限制等可能影响比较。
- **实验统计不足**：未报告置信区间、显著性检验或多次运行的方差；部分任务/模型存在 N/A。
- **未探索训练与领域适应**：仅评测零样本/提示策略，未系统比较微调、RAG、工具调用、专用检测器等方法，因此不能说明该任务的可解上限。
- **错误分析覆盖有限**：单界面错误分析主要针对 Gemini-2.5-Pro，序列错误分析也以定性为主，未必能代表所有模型。
- **算力信息缺失**：未报告 GPU 型号、数量、推理时长等资源信息，不利于评估成本与复现开销。
- **文本内部数字存在不一致**：正文摘要与元数据摘要中模型数量、部分 F1 数值存在差异；阅读和引用时需以正文表格为准并注意版本差异。

（完）

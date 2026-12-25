---
title: "UI-Lens: Assessing General MLLMs' Potential to Automate UI Display Quality Assurance"
title_zh: UI-Lens：评估通用MLLM自动化UI显示质量保障的潜力
authors: "Xiang, Wei, Wu, Yexinrui, Chen, Xinli, Li, Xinran, Chen, Shi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_UI-Lens_Assessing_General_MLLMs_Potential_to_Automate_UI_Display_Quality_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 面向MLLM细粒度UI元素边界与显示缺陷检测的基准
tldr: "UI显示缺陷检测需要细粒度元素边界理解、缺失内容发现和界面语义一致性推理，但现有MLLM能力尚未系统验证。本文构建首个中文UI显示缺陷检测多维基准UI-Lens，包含4,759个由设计专家标注的页面，覆盖六类核心缺陷。作者系统评测10个主流模型，揭示其在真实复杂界面中的能力与不足。该基准为评估MLLM在GUI/网页截图细粒度理解上的可靠性提供了重要工具。"
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2058, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 3870, \"height\": 2936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 3728, \"height\": 1698}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 4256, \"height\": 1414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 3296, \"height\": 712}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 6108, \"height\": 1408}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1476, \"height\": 1530}]"
motivation: UI显示缺陷检测超越一般UI理解，需要细粒度元素边界、缺失内容和界面语义一致性判断。
method: "构建UI-Lens中文UI显示缺陷检测基准，含4,759个专家标注页面和六类核心缺陷，并系统评测10个主流模型。"
result: 揭示主流MLLM在真实复杂界面缺陷检测中的细粒度理解能力与局限。
conclusion: 为MLLM自动化UI质量保障和细粒度截图理解提供标准化评估基础。
---

## Abstract
User Interface (UI) display defect detection poses challenges far beyond UI understanding, requiring fine-grained element boundary understanding, missing-content detection, and reasoning about sequential interface semantic consistency. However, the capabilities of multimodal large language models (MLLMs) and vision-language models (VLMs) for detecting UI defects in realistic, complex interfaces have not been systematically validated. To fill this gap, we present UI-Lens, the first multi-dimensional UI display detection benchmark for Chinese-language UI scenarios. The dataset comprises 4,759 pages meticulously annotated by design experts, covering six core display defect categories. We conduct a systematic evaluation of 10 mainstream models (8 closed-source, 2 open-source). Results show clear shortcomings in current models: for tasks requiring fine-grained element boundary understanding, performance is near random, with task-average F1 scores of 20.36% and 31.21% on Text Overflow and Container Overlap, respectively; for sequential interface semantic consistency (e.g., Text Inconsistency), the task-average F1 score is only 10.61%, indicating severe underperformance. We release UI-Lens to catalyze research toward more robust UI display defect detection with fine-grained boundary awareness in realistic, complex interfaces.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：通用 MLLM/VLM 在常规 UI 理解、OCR、组件识别上表现较好，但 UI 显示缺陷检测要求更细粒度的视觉辨别能力：判断内容是“部分渲染/被遮挡”还是正常显示，理解元素边界、缺失内容和跨页面语义一致性。
- **背景问题**：真实商业 App 中文本溢出、内容裁剪、容器重叠、内容未显示、异常省略、文本不一致等缺陷普遍存在，严重影响可用性与用户信任；但现有 UI 基准多基于较旧或较简单的数据（如 RICO），缺乏对现代商业级复杂界面的系统评估。
- **整体含义**：论文提出 **UI-Lens**，一个面向真实、复杂、多语言 UI 场景的显示缺陷检测基准，系统评估主流 MLLM/VLM 的潜力与短板，推动自动化 UI 显示质量保障研究。

## 2. 方法论：核心思想与关键技术细节

- **核心思想**：构建专家标注的真实商业 App UI 显示缺陷基准，将缺陷检测细分为三类、六种缺陷，并设计单界面与序列界面两类评测任务，以检验模型的细粒度边界理解、内容缺失感知和跨页面语义一致性推理能力。
- **缺陷分类体系**：
  - **元素边界缺陷**：Text Overflow（文本溢出）、Cropped Content（内容裁剪）、Container Overlap（容器重叠）。
  - **内容缺失缺陷**：Undisplayed Content（内容未显示）、Abnormal Text Ellipsis（异常文本省略）。
  - **语义不一致缺陷**：Text Inconsistency（文本不一致），通常需要跨多个页面推理。
- **数据构建流程**：
  - 手工采集 11 个商业应用、21 种设备、4 种操作系统，覆盖社交、电商、生活服务、拍摄创作、图文阅读等场景，并包含大字体、暗色模式等挑战性设置。
  - 真实缺陷稀缺，邀请 8 名资深 UI/UX 设计专家基于真实界面用 Figma 合成 1,030 个中文正样本；通过 35,308 次预测验证合成与真实数据一致性：平均准确率 62.82% vs. 61.81%，Pearson 相关系数 r=0.88。
  - 标注采用两阶段流程：专家用边界框初标缺陷区域；另一专家交叉复核，分歧由专家组仲裁；1,000 个实例上 Krippendorff’s alpha=0.8417，表明标注可靠性较高。
- **任务与评价流程**：
  - **单界面缺陷检测**：对除 Text Inconsistency 外的五类缺陷做二分类；数据集正负样本约 1:1，因此 50% 准确率代表随机猜测。指标为 Accuracy、Precision、Recall、F1。
  - **序列界面缺陷检测**：针对 Text Inconsistency，构建结构化答案集，包含缺陷所在界面、违反的规格细节和问题描述；采用开放式召回任务，引入 judge model 对模型输出与标准答案进行页面交集判断和问题细节一致性验证，计算 Precision、Recall、F1。
  - 指标计算文字说明：Accuracy=(TP+TN)/(TP+TN+FP+FN)；Precision=TP/(TP+FP)；Recall=TP/(TP+FN)；F1=2×Precision×Recall/(Precision+Recall)。

## 3. 实验设计：数据集、Benchmark 与对比方法

- **数据集/Benchmark**：
  - 中文版 UI-Lens 含 4,759 张 UI 图像、5,356 个缺陷实例；英文版含 3,392 个界面（论文称将开源）。
  - 单界面缺陷部分：4,156 张图像，其中 2,078 个正样本，共 4,621 个缺陷实例，平均每图 2.22 个缺陷；正负比约 1:1。
  - 序列缺陷部分：89 个序列，平均每序列 6.8 个界面、8.1 个缺陷实例，共 735 个实例。
  - 六类缺陷统计：Text Overflow 716 样本/835 实例；Cropped Content 790/831；Container Overlap 872/921；Undisplayed Content 850/878；Abnormal Text Ellipsis 928/1,156；Text Inconsistency 603 样本/735 实例。
- **对比模型**：系统评测 9 个主流模型（正文口径）：Seed1.5-VL、Seed1.6、Seed1.6-Vison、GPT-5、GPT-4.1、GPT-4o、Gemini-2.5-Pro、Qwen3-VL-235B-A22B、GLM-4.5V。
- **评测设置**：全部采用零样本 CoT，提示工程在各子任务间保持一致；每个模型每种设置运行两次并取平均。另在 SOTA 模型上比较 0-shot、Self-correction、FGVP、One-shot CoT 四种提示策略。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长或推理算力消耗。
- 该工作主要是基准构建与零样本评测，未涉及模型训练；但推理评测的硬件配置、批量大小、总调用成本等均未说明。

## 5. 实验数量与充分性

- **实验规模**：
  - 9 个模型 × 6 类缺陷任务，每设置 2 次运行取平均。
  - 4 种提示策略在 2 个 SOTA 模型上比较。
  - 合成数据与真实数据一致性验证：35,308 次预测、Pearson 相关分析。
  - 标注一致性验证：1,000 个实例、Krippendorff’s alpha。
  - 错误分析：对最佳模型 Gemini-2.5-Pro 的单界面错误分类；对序列任务召回/未召回样本做特征分析。
- **充分性与公平性**：
  - 覆盖闭源与开源模型、单界面与序列任务、多种提示策略，评测协议统一，正负样本平衡，整体较系统。
  - 但提示策略比较仅覆盖 2 个模型；错误分析主要基于单一最佳模型；未包含微调/训练基线；开放序列任务的 judge model 细节未充分展开；不同模型版本和推理参数可能影响可比性。
  - 注：论文正文报告 9 个模型及 F1 22.19%/33.75%/11.44%，而元数据摘要版本写 10 个模型及 20.36%/31.21%/10.61%，存在版本口径差异，阅读时需以正文表格为准。

## 6. 主要结论与发现

- **整体性能差**：任务平均准确率约 50%–75%，多数模型接近 50% 随机基线；最佳模型 Seed1.6-Vison、Gemini-2.5-Pro 的模型平均 F1 仅约 64%–66%。
- **细粒度边界任务接近随机**：Text Overflow、Cropped Content、Container Overlap 的任务平均准确率分别为 50.04%、54.07%、54.14%；任务平均 F1 分别为 22.19%、42.05%、33.75%。
- **序列语义一致性最弱**：Text Inconsistency 任务平均 F1 仅 11.44%，跨页面推理严重不足。
- **内容缺失任务相对可处理**：Undisplayed Content 与 Abnormal Text Ellipsis 的任务平均 F1 分别为 57.78% 和 75.24%。
- **精确率—召回率权衡明显**：Gemini-2.5-Pro 倾向高召回但低精确率；Seed1.5-VL 高精确率但召回率很低，难以满足高覆盖需求。
- **提示策略收益有限**：Self-correction、FGVP、One-shot CoT 仅带来约 +0.60 至 +2.48 F1 的边际提升，说明模型缺乏对 UI 惯例的认知模型。
- **错误类型**：单界面错误中“Minor defect”占 29.5%，还包括幻觉、设计意图误判、正常边缘截断误报等；序列任务中模型偏向浅层数值比较，缺乏路径级状态跟踪。

## 7. 优点

- **任务定义新颖且贴近真实**：将 UI 显示缺陷细分为元素边界、内容缺失、语义不一致三大类六子类，超越常规 UI 理解/OCR 任务。
- **数据质量高**：来自最新商业应用和多设备、多系统、多模式场景；8 名专家参与标注与交叉验证，标注一致性较高。
- **合成数据有验证**：针对真实缺陷稀缺问题合成正样本，并通过准确率与相关性分析验证其与真实数据分布接近。
- **评测系统**：同时覆盖单界面二分类与序列开放式召回，统一零样本 CoT 协议，报告多指标并做错误归因。
- **结论有警示价值**：明确指出当前 MLLM 在细粒度 UI 缺陷检测上的根本短板，为后续研究提供方向。

## 8. 不足与局限

- **数据规模与覆盖有限**：4,759 张中文页面、89 个序列，相对于大规模 UI 数据仍偏小；应用和场景虽多样但仅 11 个 App，泛化性需进一步验证。
- **合成样本比例与分布风险**：中文测试集加入 1,030 个合成正样本；虽有一致性验证，但合成缺陷与真实缺陷的细微差异仍可能影响结论。
- **任务设置偏理想化**：单界面任务正负样本约 1:1，而真实生产环境中缺陷通常稀疏；零样本评测未覆盖领域微调或专用检测器。
- **开放任务评估依赖 judge model**：序列任务的 judge model 选择、提示和误差未详细说明，可能引入评估偏差。
- **实验覆盖不足**：提示策略仅比较 2 个模型；错误分析主要针对 Gemini-2.5-Pro；未报告推理算力与成本；英文版未在正文中给出完整评测结果。
- **应用限制**：当前模型在细粒度边界和跨页面一致性上接近随机，尚不足以直接替代人工 UI 质量保障，实际部署仍需大量人工复核。

（完）

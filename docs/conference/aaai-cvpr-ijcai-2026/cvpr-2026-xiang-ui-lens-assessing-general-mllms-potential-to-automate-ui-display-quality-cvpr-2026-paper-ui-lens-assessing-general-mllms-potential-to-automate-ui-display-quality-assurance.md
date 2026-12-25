---
title: "UI-Lens: Assessing General MLLMs' Potential to Automate UI Display Quality Assurance"
title_zh: UI-Lens：评估通用 MLLM 自动化 UI 显示质量保障的潜力
authors: "Xiang, Wei, Wu, Yexinrui, Chen, Xinli, Li, Xinran, Chen, Shi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_UI-Lens_Assessing_General_MLLMs_Potential_to_Automate_UI_Display_Quality_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 8.0
evidence: 面向 UI 截图缺陷检测的基准，要求细粒度元素边界理解与布局一致性推理
tldr: UI 显示缺陷检测需要细粒度元素边界理解、内容缺失检测与界面语义一致性推理，但多模态大模型在真实复杂界面上的能力尚未被系统验证。本文构建 UI-Lens，首个面向中文 UI 场景的多维度显示缺陷检测基准，包含 4759 个由设计专家精细标注的页面，覆盖六类核心缺陷。作者系统评测了 10 个主流模型，揭示其在细粒度元素理解与缺陷识别上的短板，为 GUI 截图理解与界面质量保障提供了评测基础。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2058, \"height\": 411}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 3870, \"height\": 2936}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 3728, \"height\": 1698}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 4256, \"height\": 1414}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 3296, \"height\": 712}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 6108, \"height\": 1408}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-xiang-ui-lens-assessing-general-mllms-potential-to-automate-ui-display-quality-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1476, \"height\": 1530}]"
motivation: UI 显示缺陷检测需要细粒度元素边界理解与语义一致性推理，但 MLLM 在该任务上的能力缺乏系统验证。
method: 构建首个中文 UI 显示缺陷检测基准 UI-Lens，含 4759 个专家标注页面与六类缺陷，并系统评测 10 个主流模型。
result: 评测揭示主流 MLLM 在细粒度元素边界理解与缺陷识别上仍存在明显短板。
conclusion: 为 GUI 截图理解与 UI 质量保障提供了多维度评测基础。
---

## Abstract
User Interface (UI) display defect detection poses challenges far beyond UI understanding, requiring fine-grained element boundary understanding, missing-content detection, and reasoning about sequential interface semantic consistency. However, the capabilities of multimodal large language models (MLLMs) and vision-language models (VLMs) for detecting UI defects in realistic, complex interfaces have not been systematically validated. To fill this gap, we present UI-Lens, the first multi-dimensional UI display detection benchmark for Chinese-language UI scenarios. The dataset comprises 4,759 pages meticulously annotated by design experts, covering six core display defect categories. We conduct a systematic evaluation of 10 mainstream models (8 closed-source, 2 open-source). Results show clear shortcomings in current models: for tasks requiring fine-grained element boundary understanding, performance is near random, with task-average F1 scores of 20.36% and 31.21% on Text Overflow and Container Overlap, respectively; for sequential interface semantic consistency (e.g., Text Inconsistency), the task-average F1 score is only 10.61%, indicating severe underperformance. We release UI-Lens to catalyze research toward more robust UI display defect detection with fine-grained boundary awareness in realistic, complex interfaces.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：通用多模态大模型（MLLM）与视觉语言模型（VLM）在常规 UI 理解、OCR、组件识别等任务上表现较好，但“识别对象是什么”不等于“判断界面呈现是否正确”。UI 显示缺陷检测要求模型判断内容是否被截断、溢出、遮挡、缺失，或跨页面语义是否一致，属于更细粒度的视觉辨别与界面语义推理任务。
- **核心问题**：现有 MLLM/VLM 能否在真实、复杂、商业级移动 UI 中自动检测显示缺陷？论文指出该能力此前缺乏系统验证，且现有数据集多基于较老的 RICO 等开源数据，难以覆盖现代商业应用的复杂样式与缺陷形态。
- **整体含义**：论文构建 **UI-Lens** 基准，面向中文 UI 场景，系统评估主流模型在六类 UI 显示缺陷上的能力，揭示当前模型在细粒度元素边界理解和跨界面语义一致性审计上的严重短板，为自动化 UI 质量保障研究提供评测基础。
- **任务定位**：UI 显示缺陷检测不同于 OCR 和一般 UI 理解，需要同时具备：
  - 细粒度元素边界理解；
  - 内容缺失感知；
  - 跨页面/序列界面的语义一致性判断。

## 2. 方法论：核心思想、关键技术与流程

- **核心思想**：构建一个高密度、专家标注、贴近真实商业应用的 UI 显示缺陷检测基准，并将缺陷检测拆分为“单界面缺陷检测”和“序列界面缺陷检测”两类任务，以系统评估模型能力。
- **缺陷分类体系**：将 6 类缺陷归为三大类：
  - **元素边界缺陷**：Text Overflow（文本溢出）、Cropped Content（内容裁切）、Container Overlap（容器重叠）。
  - **内容缺失缺陷**：Undisplayed Content（内容未显示）、Abnormal Text Ellipsis（异常文本省略）。
  - **语义不一致缺陷**：Text Inconsistency（文本不一致），通常需要跨多个界面推理。
- **数据构建流程**：
  - 从 11 个商业应用、21 种设备、4 种操作系统收集真实 UI，覆盖社交、电商、生活服务、拍摄创作、图文阅读等场景，并包含大字体模式、暗色模式等挑战性设置。
  - 真实缺陷样本稀缺，因此邀请 8 名资深 UI/UX 设计专家，基于真实界面通过 Figma 合成 1,030 个中文正样本。
  - 合成数据与真实数据一致性验证：在 35,308 个预测上，平均准确率为 62.82% vs. 61.81%，类别间 Pearson 相关系数 \(r=0.88\)。
- **标注流程**：
  - 专家共同制定 6 类缺陷标注指南；
  - 第一阶段：专家用边界框标出缺陷区域；
  - 第二阶段：交叉复核与仲裁，分歧由专家组讨论解决；
  - 在 1,000 个多专家标注样本上计算 Krippendorff’s alpha = 0.8417，高于常用 0.80 阈值。
- **评测任务设计**：
  - **单界面缺陷检测**：对除 Text Inconsistency 外的 5 类缺陷分别做二分类；数据集保持约 1:1 正负样本，因此 50% 准确率代表随机猜测。报告 Accuracy、Precision、Recall、F1。
  - **序列界面缺陷检测**：针对 Text Inconsistency，构造结构化答案集，包含缺陷发生界面、违反的规格细节和问题描述；采用开放召回式评测，引入 judge model 做页面交集判断和问题细节一致性验证，报告 Precision、Recall、F1，不报告 Accuracy。
- **指标公式**：
  - Accuracy = \((TP+TN)/(TP+TN+FP+FN)\)
  - Precision = \(TP/(TP+FP)\)
  - Recall = \(TP/(TP+FN)\)
  - F1 = \(2 \times Precision \times Recall/(Precision+Recall)\)
- **实验协议**：所有模型采用零样本 CoT 提示，统一提示工程；每个模型在每个设置下运行两次并取平均。序列任务使用 judge model 评估模型输出与标准答案的一致性。

## 3. 实验设计：数据集、Benchmark 与对比方法

- **数据集/基准**：
  - 中文版 UI-Lens：4,759 个 UI 页面，5,356 个缺陷实例；其中单界面缺陷 4,156 张图，2,078 个正样本，4,621 个缺陷实例，平均每图 2.22 个缺陷；序列缺陷包含 89 个序列，平均每序列 6.8 个界面、8.1 个缺陷实例，共 735 个实例。
  - 英文版：论文称包含 3,392 个英文界面，并计划开源；正文实验主要报告中文版结果。
  - 缺陷类型统计：Text Overflow 716 样本/835 实例；Cropped Content 790/831；Container Overlap 872/921；Undisplayed Content 850/878；Abnormal Text Ellipsis 928/1,156；Text Inconsistency 603 样本/735 实例。
- **对比模型**：正文系统评估 9 个主流模型：
  - 闭源：Seed1.6、Seed1.6-Vison、Seed1.5-VL、GPT-5、GPT-4.1、GPT-4o、Gemini-2.5-Pro；
  - 开源：GLM-4.5V、Qwen3-VL-235B-A22B。
- **提示策略消融**：在 Gemini-2.5-Pro 和 Seed1.6-Vison 上比较 0-shot、Self-correction、FGVP、One-shot CoT 四种提示策略。
- **错误分析**：对最佳模型之一 Gemini-2.5-Pro 的单界面错误进行分类统计；对序列任务分析召回/未召回样本特征。
- **说明**：论文正文摘要写“9 个模型（7 闭源、2 开源）”，而所给元数据/另一版摘要写“10 个模型（8 闭源、2 开源）”；正文表格与实验部分为 9 个模型。另正文报告 TO/CO/TI 平均 F1 为 22.19%/33.75%/11.44%，所给另一版摘要为 20.36%/31.21%/10.61%。本总结以论文正文表格和实验部分为准。

## 4. 资源与算力

- 论文**未明确报告**训练或评测所使用的 GPU 型号、数量、训练时长、推理总时长等算力信息。
- 从任务性质看，本文主要是**基准构建与零样本推理评测**，未训练新模型；实验涉及 9 个模型的推理调用、两次运行及 judge model 评估，但具体推理硬件与成本未披露。
- 因此，无法从论文文本判断其算力规模或复现实验的完整计算成本。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 6 类缺陷任务 × 9 个模型的主评测；
  - 每个模型每个设置运行 2 次取平均；
  - 4 种提示策略 × 2 个 SOTA 模型的提示消融；
  - 合成数据与真实数据一致性验证；
  - 专家标注一致性验证；
  - Gemini-2.5-Pro 单界面错误类型统计；
  - 序列任务召回/未召回样本分析。
- **充分性评价**：
  - **较充分之处**：覆盖闭源与开源模型、单界面与序列任务、多类缺陷、提示策略、标注可靠性和错误分析，主实验较系统；1:1 平衡设计使随机基线明确。
  - **仍有限之处**：
    - 英文版 3,392 个界面未在正文中展开系统评测；
    - 提示策略消融仅覆盖 2 个模型；
    - 每个设置仅 2 次运行，未报告方差、置信区间或显著性检验；
    - 序列任务依赖 judge model，评测本身可能引入噪声；
    - 单界面任务虽标注了边界框，但主实验主要做二分类，未系统评估缺陷定位/边界框精度；
    - 缺少微调、专用检测器或传统视觉方法的对比，难以判断“通用 MLLM 不足”与“任务本身难度”之间的边界。
- **客观与公平性**：
  - 统一零样本 CoT 提示、两次运行取平均、1:1 正负样本平衡，整体较公平；
  - 但闭源模型版本与推理参数细节主要在附录，正文可复现信息有限；不同模型对提示格式的敏感性也可能影响比较。

## 6. 主要结论与发现

- **总体性能差，细粒度边界任务接近随机**：
  - 单界面任务平均准确率约 50%–75%，多数模型接近 50% 随机基线；
  - Text Overflow 平均准确率 50.04%、F1 22.19%；
  - Cropped Content 平均准确率 54.07%、F1 42.05%；
  - Container Overlap 平均准确率 54.14%、F1 33.75%。
- **序列语义一致性任务最困难**：
  - Text Inconsistency 任务平均 F1 仅 11.44%，显示跨界面推理能力严重不足。
- **内容缺失类任务相对可处理**：
  - Undisplayed Content 平均 F1 57.78%；
  - Abnormal Text Ellipsis 平均 F1 75.24%。
- **明显的 precision–recall 权衡**：
  - Gemini-2.5-Pro 倾向高召回（平均召回 81.41%）但精确率低（56.85%）；
  - Seed1.5-VL 倾向高精确率（75.7%）但召回低（27.07%），难以满足高覆盖自动化 QA 需求。
- **提示工程收益有限**：
  - 相比 0-shot，one-shot 等策略仅带来约 +0.60 至 +2.48 的 F1 提升；
  - 说明模型缺乏对 UI 惯例和布局语义的认知模型，单靠提示难以解决细粒度视觉缺陷。
- **错误分析揭示能力缺陷**：
  - 细粒度感知不足：漏检像素级文本截断等轻微缺陷；
  - 布局理解失败：产生“幻觉”，把正常间距误判为异常；
  - 设计意图推断不足：难以区分有意占位符与真实缺失；
  - 静态分析与交互上下文不匹配：把可滚动区域的正常裁切误判为缺陷；
  - 序列任务以浅层数值比对为主，85% 的 Top-20 召回样本是简单数值不一致；
  - 缺乏路径级状态跟踪，难以发现跨用户旅程的语义不一致。

## 7. 优点

- **基准定位清晰**：聚焦真实商业 UI 的显示缺陷，而非一般 UI 理解或 OCR，填补了细粒度 UI 质量保障评测空白。
- **数据质量较高**：由 8 名资深设计专家参与标注与仲裁，Krippendorff’s alpha 达 0.8417；同时用合成数据缓解真实缺陷稀缺问题，并做了合成/真实一致性验证。
- **任务设计有层次**：将缺陷分为元素边界、内容缺失、语义不一致三大类，并区分单界面与序列界面任务，较贴近真实 UI QA 场景。
- **评测较系统**：覆盖 9 个主流闭源/开源模型、6 类缺陷、多种提示策略，并提供错误类型分析。
- **平衡设计合理**：单界面任务保持约 1:1 正负样本，使 50% 准确率具有明确随机基线含义。
- **结论具有警示性**：明确揭示当前 MLLM 在细粒度边界感知和跨页面语义审计上的短板，对后续研究有方向性价值。

## 8. 不足与局限

- **实验覆盖限制**：
  - 正文主要报告中文版；英文版虽称将开源，但未系统展示评测结果。
  - 仅覆盖 11 个商业应用和有限场景，对全球多样化 UI 风格、低端设备、不同语言布局的泛化性仍待验证。
  - 序列任务样本量相对较小（89 个序列、735 个实例），且仅覆盖 Text Inconsistency 一类。
- **评测方法限制**：
  - 单界面任务主要是二分类，未充分利用专家标注的边界框进行定位精度评估；无法区分“检测到缺陷”与“准确定位缺陷”。
  - 序列任务依赖 judge model，可能引入评测偏差；开放召回任务的“真负例”定义本身困难。
  - 每个设置仅两次运行，缺少统计显著性、方差和置信区间报告。
- **数据偏差风险**：
  - 1,030 个合成正样本虽经一致性验证，但仍可能与真实缺陷分布存在差异；
  - 数据集强调中文商业应用，应用类型和缺陷类型分布不均衡，Text Inconsistency 样本明显少于其他类别。
- **应用限制**：
  - 当前模型表现不足以直接替代人工 UI QA；高召回模型需要大量人工复核，高精确率模型漏检严重。
  - 模型对滚动容器、动态交互、路径级状态变化等真实交互上下文理解不足，静态截图评测与真实动态界面仍有差距。
- **可复现性限制**：
  - 未报告算力与推理硬件；
  - 闭源模型版本和推理参数细节主要依赖附录，外部复现存在不确定性；
  - 未与专用缺陷检测器、微调模型或传统视觉方法进行系统对比

（接上文第 8 点）

- 未与专用缺陷检测器、微调模型或传统视觉方法进行系统对比，因此难以判断通用 MLLM 的短板在多大程度上来自任务固有难度、提示方式，还是缺少专用架构与领域适配。
- 错误分析以定性归纳为主，未进一步提出并验证可操作的改进方案；对动态交互、滚动容器、页面跳转后的状态变化等真实使用情境覆盖不足。
- 未报告推理延迟、调用成本与人工复核成本，难以评估该基准结论在实际 UI QA 流水线中的部署可行性。

## 9. 对后续研究与工程实践的启示

- **基准建设方向**：
  - 扩充真实缺陷样本，降低对合成数据的依赖，并覆盖更多语言、平台、设备形态与低端机场景；
  - 增加动态交互序列、跨页面用户旅程和可访问性相关缺陷；
  - 在二分类之外，系统评估缺陷定位精度（如边界框 IoU）、缺陷类型细粒度识别和严重程度分级。
- **模型能力方向**：
  - 需要增强细粒度视觉编码与元素边界感知，避免像素级截断、轻微溢出被忽略；
  - 引入 UI 布局层级、视图树/DOM、可访问性树、OCR 与设计规范知识，辅助判断“有意裁切”与“异常裁切”；
  - 加强跨页面状态跟踪与语义一致性审计，而非仅做浅层数值比对；
  - 可探索专用检测器、微调模型、规则引擎与 MLLM 的混合方案，以弥补零样本通用模型的不足。
- **评测方法方向**：
  - 序列任务应尽量减少对 judge model 的依赖，建立更确定性的结构化指标；
  - 报告多次运行的方差、置信区间与显著性检验；
  - 统一并公开提示模板、模型版本与推理参数，增加微调基线和专用方法基线；
  - 将推理成本、延迟和人工复核负担纳入评测维度。
- **工程落地建议**：
  - 当前模型不宜直接替代人工 UI QA，更适合作为高召回初筛工具，再结合人工复核；
  - 应与截图差分、动态测试、可访问性检查、布局规则校验等传统手段组合使用；
  - 对高精确率模型需关注漏检风险，对高召回模型需控制误报带来的人工成本。

## 10. 总体评价

- 论文的核心贡献是构建了一个面向真实商业 UI 的中文显示缺陷检测基准，并通过系统性零样本评测揭示当前 MLLM/VLM 在细粒度元素边界理解和跨界面语义一致性审计上的明显不足。
- 其数据构建与标注流程较扎实，任务分层清晰，结论具有警示性和方向性价值；但实验覆盖、统计严谨性、评测方法和与专用方法的对比仍有提升空间。
- 总体而言，这是一篇问题导向明确、数据质量较高、实证结论有启发性，但方法学上偏重基准构建与评测分析的论文。

（完）

---
title: Boosting Document Parsing Efficiency and Performance with Coarse-to-Fine Visual Processing
title_zh: 以由粗到精的视觉处理提升文档解析的效率与性能
authors: "Cui, Cheng, Sun, Ting, Liang, Suyin, Gao, Tingquan, Zhang, Zelun, Liu, Jiaxuan, Wang, Xueqing, Zhou, Changda, Liu, Hongen, Lin, Manhui, Zhang, Yue, Zhang, Yubo, Zhang, Jing, Zhang, Jun, Wei, Xing, Liu, Yi, Yu, Dianhai, Ma, Yanjun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Cui_Boosting_Document_Parsing_Efficiency_and_Performance_with_Coarse-to-Fine_Visual_Processing_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 高分辨率文档解析中的视觉Token开销与区域冗余
tldr: 文档解析是细粒度任务，高分辨率输入能提升性能却使视觉Token数量平方级增长。本文提出PaddleOCR-VL，设计由粗到精的处理架构与轻量有效区域聚焦模块，聚焦语义相关区域并抑制背景冗余。实验表明其在减少视觉Token与计算量的同时提升了解析精度，为高分辨率文档理解提供了高效方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 7635, \"height\": 3390}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 12592, \"height\": 4292}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 7680, \"height\": 3288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 1440, \"height\": 436}]"
motivation: 文档解析对分辨率敏感，但高分辨率输入导致视觉Token平方级膨胀与背景冗余。
method: 提出PaddleOCR-VL由粗到精架构，并用有效区域聚焦模块筛选语义相关区域。
result: 在文档解析基准上以更少视觉Token取得更优的解析精度与效率。
conclusion: 证明区域聚焦式视觉Token压缩可同时改善文档理解的效果与成本。
---

## Abstract
Document parsing is a fine-grained task where image resolution significantly impacts performance. While advanced research leveraging vision-language models benefits from high-resolution input to boost model performance, this often leads to a quadratic increase in the number of vision tokens and significantly raises computational costs. We attribute this inefficiency to substantial visual regions redundancy in document images, like background. To tackle this, we propose PaddleOCR-VL, a novel coarse-to-fine architecture that focuses on semantically relevant regions while suppressing redundant ones, thereby improving both efficiency and performance. Specifically, we introduce a lightweight Valid Region Focus Module (VRFM) which leverages localization and contextual relationship prediction capabilities to identify valid vision tokens. Subsequently, we design and train a compact yet powerful 0.9B vision-language model (PaddleOCR-VL-0.9B) to perform detailed recognition, guided by VRFM outputs to avoid direct processing of the entire large image. Extensive experiments demonstrate that PaddleOCR-VL achieves state-of-the-art performance in both page-level parsing and element-level recognition. It significantly outperforms existing solutions, exhibits strong competitiveness against top-tier VLMs, and delivers fast inference while utilizing substantially fewer vision tokens and parameters, highlighting the effectiveness of targeted coarse-to-fine parsing for accurate and efficient document understanding. The source code and models are publicly available at https://github.com/PaddlePaddle/PaddleOCR.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究背景

- **问题**：文档解析是细粒度任务，小字号文本、表格、公式等高度依赖高分辨率输入；但高分辨率会使视觉 Token 数量近似平方级增长，显著提高视觉编码与语言模型处理成本。
- **关键观察**：文档图像中语义有效区域分布高度不均匀，大量区域是背景或装饰性内容。文中基于 OmniDocBench v1.5 的分析称，PowerPoint 文档有效视觉区域仅约 39%，报纸等密集文档约 60%，平均不足 50%。
- **整体含义**：作者认为现有端到端 VLM 对整页高分辨率图像做统一处理存在严重视觉冗余；应把计算集中到语义相关区域，在保持高分辨率识别精度的同时降低视觉 Token 与推理成本。
- **提出方案**：PaddleOCR-VL，一个“由粗到精”的两阶段文档解析框架：粗阶段用轻量 VRFM 定位有效区域并预测阅读顺序，细阶段用 0.9B 视觉语言模型对裁剪区域做元素级识别。

## 2. 方法论

### 2.1 核心思想

- 将文档解析解耦为**布局定位/阅读顺序预测**与**元素内容识别**两个阶段。
- 粗阶段过滤背景和无关区域，只把信息密集的有效区域送入下游 VLM，减少视觉 Token。
- 细阶段针对单个元素区域识别，使模型容量集中于文本、表格、公式、图表等内容，避免直接处理整页大图。

### 2.2 有效区域聚焦模块 VRFM

- 基于 **RT-DETR** 构建，用于检测并分类文档元素，输出候选布局区域表示。
- 在检测表示之上加入 **Pointer Network**，建模检测区域之间的成对关系，预测一个 \(N \times N\) 矩阵，编码区域间相对阅读顺序。
- 统一完成区域定位、类别预测和阅读顺序估计，并过滤无关背景。
- 训练分两阶段：
  - 先用 PP-DocLayout Plus-L 权重初始化 RT-DETR 核心，在 20k+ 样本上训练 100 个 epoch；
  - 冻结检测核心，仅训练 Pointer Network 200 个 epoch，使用噪声鲁棒的 Generalized Cross Entropy Loss、AdamW、恒定学习率 \(2\times10^{-4}\)。

### 2.3 元素识别模型 PaddleOCR-VL-0.9B

- 架构参考 LLaVA：视觉编码器 + MLP 投影器 + 语言模型。
- 视觉编码器采用 **NaViT 风格动态分辨率**，由 Keye-VL 初始化，按图像原生分辨率处理，避免固定分辨率/切块造成的失真和幻觉。
- 投影器为 **2 层 MLP + GELU**。
- 语言模型采用 **ERNIE-4.5-0.3B**，并加入 **3D-RoPE** 位置表示，以降低推理延迟和显存占用。
- 训练分两阶段：
  - **Stage 1 预训练对齐**：29M 图文对，1 个 epoch，最大分辨率 \(1280\times28\times28\)，序列长度 16384，batch size 128，学习率 \(5\times10^{-5}\to5\times10^{-6}\)。
  - **Stage 2 指令微调**：2.7M 样本，2 个 epoch，最大分辨率 \(2048\times28\times28\)，学习率 \(5\times10^{-6}\to5\times10^{-7}\)。
- 微调任务包括：OCR 文本识别、表格识别并输出 OTSL 结构、公式识别并转写为 LaTeX、图表识别并转为 Markdown 表格。

### 2.4 数据构建与标注流程

- 数据来源包括开源数据、合成数据、网络抓取数据和内部数据，总量超过 30M 样本。
- 自动标注流程：先用 PP-StructureV3 生成初始伪标签，再用 ERNIE-4.5-VL 和 Qwen2.5-VL 细化，最后进行幻觉过滤。
- 通过人工构建细粒度评测集识别弱项，再用 XeLaTeX、浏览器和字体/语料资源合成难例数据，进行 hard case mining。

## 3. 实验设计

### 3.1 评测基准与场景

- **页面级文档解析**：OmniDocBench v1.5，共 1,355 页，覆盖中英文及文本、公式、表格等元素，整体指标为文本、公式、表格指标的加权组合。
- **表格识别**：OmniDocBench-Table-block，指标为 TEDS、Structural TEDS、Edit Distance。
- **文本识别**：从 OmniDocBench v1.5 提取 17,148 个文本块，构建 OmniDocBench-OCR-block，按 PPT、学术文献、书籍、彩色教材、试卷、杂志、报纸、笔记、研究报告等类别评估编辑距离。
- **公式识别**：从 OmniDocBench v1.5 裁剪 1,050 个公式子图，构建 OmniDocBench-Formula-block，使用 CDM 指标。
- **图表识别**：内部基准，1,801 个人工核验样本，11 类图表，851 英文、950 中文，使用 RMS-F1。
- **推理性能**：在 OmniDocBench 数据集上以 batch size 512、单张 NVIDIA A100、vLLM 0.10.2 后端测试总时间、Pages/s、Tokens/s 和平均显存。

### 3.2 对比方法

- Pipeline 工具：Marker-1.8.2、MinerU2-pipeline、PP-StructureV3。
- 通用 VLM：GPT-4o、InternVL3-76B、InternVL3.5-241B、Qwen2.5-VL-72B、Gemini-2.5 Pro。
- 专用文档 VLM：Dolphin、OCRFlux-3B、Mistral OCR、POINTS-Reader、olmOCR-7B、MinerU2-VLM、Nanonets-OCR-s、DeepSeek-OCR-Gundam-M、MonkeyOCR 系列、dots.ocr、MinerU2.5 等。
- PaddleOCR-VL 提供 S/M/L 三种视觉 Token 配置，分别对应不同输入分辨率范围，权重相同但视觉 Token 数不同。

## 4. 资源与算力

- **训练算力未明确说明**：论文未给出训练所用 GPU 型号、数量、总训练时长或能耗。
- 文中仅给出训练超参：VRFM 检测核心 100 epoch、Pointer Network 200 epoch；PaddleOCR-VL-0.9B 两阶段分别为 1 epoch/29M 样本和 2 epoch/2.7M 样本，batch size 均为 128，最大序列长度 16384。
- **推理算力有说明**：单张 NVIDIA A100 GPU，batch size 512，vLLM 0.10.2 后端。
- 因此，训练成本与可复现性信息不足，无法从论文直接估算总 GPU 小时。

## 5. 实验数量与充分性

- 主要实验表约 6 组：
  - 表 2：OmniDocBench v1.5 页面级综合对比；
  - 表 3：表格块级识别；
  - 表 4：文本块级识别，覆盖 9 类文档；
  - 表 5：公式块级识别；
  - 表 6：内部图表识别；
  - 表 7：端到端推理性能。
- 对比方法数量较多，覆盖 pipeline、通用 VLM 和专用 VLM，页面级与元素级均有评测，整体实验覆盖面较广。
- **充分性判断**：
  - 优点：在多个公开/内部基准上验证，元素级拆分评测较细，推理效率也有实测。
  - 不足：论文没有明确给出消融实验，例如 VRFM 的贡献、动态分辨率的作用、视觉 Token 数量与精度的权衡、数据管线各来源的贡献等；也缺少对 VRFM 漏检/错序导致误差传播的定量分析。
  - 公平性：不同方法的参数规模、视觉 Token 数、是否使用外部数据、推理后端等并不完全一致；部分比较只能视为“系统级”对比，而非严格控制变量。
  - 图表识别仅使用内部基准，公开可比性有限；109 语言支持虽有声称，但实验展示以中英文为主。

## 6. 主要结论与发现

- PaddleOCR-VL 在 OmniDocBench v1.5 上取得 SOTA 综合表现：PaddleOCR-VL-L 总体 92.62，使用 2,561 个视觉 Token、0.9B 参数；文本编辑距离 0.035、公式 CDM 90.90、表格 TEDS 90.48、TEDS-S 94.19、阅读顺序编辑距离 0.043。
- 相比 MinerU2.5 的 90.67/3,256 tokens，PaddleOCR-VL-L 以更少视觉 Token 取得更高总体分数；相比 DeepSeek-OCR-Gundam-M 的 86.46/1,854 tokens，总体高 6 分以上。
- 元素级结果：
  - 表格：Overall TEDS 0.9046、Edit Distance 0.0681，整体优于对比方法；
  - 文本：在 PPT、学术文献、书籍、教材、试卷、杂志、报纸、笔记、研究报告等多数类别取得最低编辑距离；
  - 公式：CDM 0.9404，英文 0.9773、中文 0.9035；
  - 图表：内部基准 RMS-F1 0.8440，优于 PP-StructureV3 和 Qwen2.5-VL-72B。
- 推理效率：单 A100 上总时间 605.2s，1.6192 Pages/s、2,470.7 Tokens/s、平均显存 42.1GB；相比 MinerU2.5 页面吞吐提升 53.1%、Token 吞吐提升 49.9%，相比 dots.ocr 显存降低约 46%。
- 结论：聚焦有效区域、丢弃冗余背景的由粗到精解析，可以在较小模型和较少视觉 Token 下同时提升文档解析精度与推理效率。

## 7. 优点

- **问题切入准确**：抓住文档图像有效区域稀疏、视觉 Token 成本高的核心矛盾，动机清晰。
- **架构解耦合理**：VRFM 负责布局与阅读顺序，0.9B VLM 负责元素识别，各模块可独立优化，降低整页高分辨率处理负担。
- **动态分辨率设计**：NaViT 风格视觉编码器避免固定切块带来的失真，有利于文本密集文档。
- **模型轻量且效率高**：0.9B 参数配合较少视觉 Token，在精度和吞吐上均有竞争力。
- **数据工程扎实**：30M+ 多源数据、自动伪标签细化、幻觉过滤和难例挖掘形成较完整的数据闭环。
- **评测维度较全面**：同时覆盖页面级、文本/表格/公式/图表元素级和端到端推理性能。

## 8. 不足与局限

- **两阶段误差传播风险**：VRFM 若漏检、误分类或阅读顺序预测错误，会直接影响下游识别；论文未系统量化该风险。
- **缺少消融实验**：未明确验证 VRFM、动态分辨率、数据合成、难例挖掘等各模块的独立贡献。
- **训练资源不透明**：未说明训练 GPU 型号、数量和时长，影响复现与成本评估。
- **对比公平性有限**：不同方法的参数规模、视觉 Token 预算、训练数据和推理配置差异较大，部分比较并非严格同条件。
- **图表评测覆盖不足**：图表识别仅用内部基准，公开基准上的泛化性仍需验证。
- **语言覆盖验证不充分**：声称支持 109 种语言，但实验主要展示中英文，其他语言的系统评测有限。
- **应用限制**：对复杂版面、密集表格、手写/历史文档等仍依赖检测质量；实际部署需同时运行 VRFM 与 VLM，系统复杂度高于单模型方案。
- **统计与鲁棒性**：缺少多次运行方差、置信区间或显著性检验，推理性能也仅报告单卡单配置结果。

（完）

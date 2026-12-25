---
title: Boosting Document Parsing Efficiency and Performance with Coarse-to-Fine Visual Processing
title_zh: 用由粗到细视觉处理提升文档解析效率与性能
authors: "Cui, Cheng, Sun, Ting, Liang, Suyin, Gao, Tingquan, Zhang, Zelun, Liu, Jiaxuan, Wang, Xueqing, Zhou, Changda, Liu, Hongen, Lin, Manhui, Zhang, Yue, Zhang, Yubo, Zhang, Jing, Zhang, Jun, Wei, Xing, Liu, Yi, Yu, Dianhai, Ma, Yanjun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Cui_Boosting_Document_Parsing_Efficiency_and_Performance_with_Coarse-to-Fine_Visual_Processing_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 9.0
evidence: 由粗到细视觉处理减少高分辨率文档视觉词元并提升OCR解析
tldr: 文档解析是细粒度任务，图像分辨率对性能影响显著，但高分辨率输入会使视觉词元数量呈平方增长并带来高昂计算成本。论文提出PaddleOCR-VL由粗到细架构，利用轻量有效区域聚焦模块识别并保留语义相关区域，抑制文档图像中的背景等冗余区域。该设计在提升解析性能的同时降低视觉词元开销，为高分辨率OCR与文档理解提供兼顾效率与精度的视觉处理方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 7635, \"height\": 3390}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 12592, \"height\": 4292}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 7680, \"height\": 3288}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-cui-boosting-document-parsing-efficiency-and-performance-with-coarse-to-fine-visual-processing-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 1440, \"height\": 436}]"
motivation: 文档解析依赖高分辨率输入，但视觉词元随分辨率平方增长，计算成本高。
method: 提出PaddleOCR-VL由粗到细架构，用有效区域聚焦模块保留语义区域并抑制冗余背景。
result: 在提升文档解析性能的同时减少冗余视觉词元，兼顾效率与精度。
conclusion: 为高分辨率OCR与文档理解提供可扩展的视觉词元优化方案。
---

## Abstract
Document parsing is a fine-grained task where image resolution significantly impacts performance. While advanced research leveraging vision-language models benefits from high-resolution input to boost model performance, this often leads to a quadratic increase in the number of vision tokens and significantly raises computational costs. We attribute this inefficiency to substantial visual regions redundancy in document images, like background. To tackle this, we propose PaddleOCR-VL, a novel coarse-to-fine architecture that focuses on semantically relevant regions while suppressing redundant ones, thereby improving both efficiency and performance. Specifically, we introduce a lightweight Valid Region Focus Module (VRFM) which leverages localization and contextual relationship prediction capabilities to identify valid vision tokens. Subsequently, we design and train a compact yet powerful 0.9B vision-language model (PaddleOCR-VL-0.9B) to perform detailed recognition, guided by VRFM outputs to avoid direct processing of the entire large image. Extensive experiments demonstrate that PaddleOCR-VL achieves state-of-the-art performance in both page-level parsing and element-level recognition. It significantly outperforms existing solutions, exhibits strong competitiveness against top-tier VLMs, and delivers fast inference while utilizing substantially fewer vision tokens and parameters, highlighting the effectiveness of targeted coarse-to-fine parsing for accurate and efficient document understanding. The source code and models are publicly available at https://github.com/PaddlePaddle/PaddleOCR.

---

## 论文详细总结（自动生成）

# 论文总结：Boosting Document Parsing Efficiency and Performance with Coarse-to-Fine Visual Processing（PaddleOCR-VL）

## 1. 核心问题与研究动机

- **任务背景**：文档解析是细粒度任务，需识别文本、公式、表格、图表等元素并确定阅读顺序，是构建 LLM 训练语料与 RAG 应用的关键技术。
- **核心矛盾**：高分辨率输入对细粒度文本/表格/公式识别至关重要，但视觉 token 数量随分辨率**平方增长**，计算成本急剧上升。
- **关键洞察**：文档图像中视觉信息分布高度不均——有效语义区域稀疏，背景/装饰等冗余区域占比大。作者在 OmniDocBench v1.5 上统计：PowerPoint 类文档有效区域仅约 **39%**，信息密集的报纸约 **60%**，平均不足 50%。
- **现有方法局限**：
  - 流水线方法（Pipeline）：模块多、误差传播、复杂版面适应性差；
  - 通用 VLM：手写/结构化文档易幻觉、识别错误、阅读顺序混乱，计算开销大；
  - 专用 VLM：端到端模型参数大、长文档效率瓶颈；VLM 组装流水线在密集版面存在坐标漂移；统一视觉 token 压缩（如 DeepSeek-OCR）会损失细粒度版面精度。
- **整体含义**：提出「由粗到细（coarse-to-fine）」范式，将计算集中到语义相关区域、抑制冗余区域，同时实现高分辨率精度与计算效率。

## 2. 方法论

### 2.1 总体架构：解耦的两阶段框架

- **粗阶段**：轻量级 **Valid Region Focus Module（VRFM）** 定位有效视觉区域、预测类别与阅读顺序；
- **细阶段**：紧凑的 **PaddleOCR-VL-0.9B** 对裁剪出的有效区域做元素级精细识别；
- 最终按预测的阅读顺序将识别结果重组成结构化文档。
- 优势：① 避免处理大块无关背景，减少送入 VLM 的视觉 token；② 定位与识别解耦，各模块可专精优化。

### 2.2 VRFM（有效区域聚焦模块）

- 基于 **RT-DETR** 骨干做文档元素检测与分类，产生区域级表示；
- 在其上扩展 **Pointer Network**，建模检测区域间的成对关系，预测 **N×N 排序矩阵**编码相对阅读顺序；
- 统一完成区域定位、类别预测、阅读顺序估计，并显式过滤无关背景。

### 2.3 PaddleOCR-VL-0.9B（元素识别模型）

- 借鉴 LLaVA 架构：视觉编码器 + MLP 投影器 + 语言模型；
- **视觉编码器**：NaViT 风格（原生动态分辨率），初始化自 Keye-VL，避免固定分辨率/切块带来的失真与幻觉；
- **投影器**：2 层 MLP + GELU；
- **语言模型**：ERNIE-4.5-0.3B，引入 3D-RoPE 位置编码；
- 总参数约 0.9B，兼顾低延迟与小显存。

### 2.4 数据构建与自动标注

- **数据来源（30M+ 样本）**：开源数据集（CASIA-HWDB、UniMER-1M、MathWriting、ChartQA、PlotQA、Unichart 等）、合成数据、网络爬取数据（论文/报纸/手写扫描）、多年积累的内部数据；
- **自动标注流水线**：PP-StructureV3 生成初始伪标签 → ERNIE-4.5-VL 与 Qwen2.5-VL 精炼 → 幻觉过滤，产出高质量标签；
- **困难样本挖掘**：构建人工标注评测集（按文本/表格/公式/图表细分），用 EditDist、TEDS、RMS-F1、BLEU 定位弱点，再用 XeLaTeX、浏览器等渲染工具定向合成新数据。

### 2.5 训练配方

- **VRFM**：两阶段——① 用 PP-DocLayout Plus-L 初始化 RT-DETR 核心，在 20k+ 样本上训练 100 epochs；② 冻结核心，仅训练 Pointer Network 200 epochs，采用噪声鲁棒 Generalized Cross Entropy Loss、AdamW、恒定学习率 2e-4。
- **PaddleOCR-VL-0.9B**（基于 ERNIEKit）：
  - **Stage 1 预训练对齐**：29M 图文对、1 epoch、batch 128、序列长度 16384、最大分辨率 1280×28×28、学习率 5e-5→5e-6；
  - **Stage 2 指令微调**：2.7M 样本、2 epochs、最大视觉 token 提至 2048、最大分辨率 2048×28×28、学习率 5e-6→5e-7；
  - 微调任务：OCR、表格识别（OTSL 格式）、公式识别（LaTeX，区分行内/行间）、图表识别（转 Markdown 表格）。

## 3. 实验设计

### 3.1 评测场景与 Benchmark

- **页面级解析**：OmniDocBench v1.5（1355 页，中英文更平衡，公式采用 CDM 评测），指标包括 Overall、Text Edit、Formula CDM、Table TEDS、Table TEDS-S、Reading Order Edit。
- **元素级识别**（基于 OmniDocBench v1.5 切块构建）：
  - **表格**：OmniDocBench-Table-block，TEDS / Edit Distance；
  - **文本**：OmniDocBench-OCR-block（17,148 个块级子图），按 9 类文档分别评测；
  - **公式**：OmniDocBench-Formula-block（1050 个子图），CDM；
  - **图表**：内部 benchmark（1801 人工校验样本，11 类图表，851 英文 + 950 中文），RMS-F1。
- **推理性能**：OmniDocBench 数据集，batch 512，单卡 NVIDIA A100，vLLM 0.10.2 后端，测总耗时、Pages/s、Tokens/s、平均显存。

### 3.2 对比方法（三大类）

- **流水线**：Marker-1.8.2、MinerU2-pipeline、PP-StructureV3；
- **通用 VLM**：GPT-4o、InternVL3-76B、InternVL3.5-241B、Qwen2.5-VL-72B、Gemini-2.5 Pro；
- **专用 VLM**：Dolphin、OCRFlux-3B、Mistral OCR、POINTS-Reader、olmOCR-7B、MinerU2-VLM、Nanonets-OCR-s、DeepSeek-OCR-Gundam-M、MonkeyOCR 系列、dots.ocr、MinerU2.5。

### 3.3 模型配置

- PaddleOCR-VL 的 S/M/L 为**同一套权重**，仅输入视觉分辨率范围不同：
  - S：[3136, 235200]，1898 token；M：[3136, 392000]，2259 token；L：[3136, 627200]，2561 token。

## 4. 资源与算力

- **推理评估**：单张 NVIDIA A100 GPU，batch 512，vLLM 0.10.2 后端。
- **训练配置**：batch 128、序列长度 16384，Stage 1（29M 样本 × 1 epoch）与 Stage 2（2.7M 样本 × 2 epochs）；VRFM 100 + 200 epochs。
- **未明确说明**：训练所用 GPU 型号与数量、总训练时长、训练总 token 数/FLOPs 均未在文中披露，复现与算力评估受限。

## 5. 实验数量与充分性

- **实验规模**：
  - 页面级主对比 1 组（OmniDocBench v1.5，含 S/M/L 三种配置）；
  - 元素级 4 类任务：表格、文本（9 类文档子项）、公式、图表；
  - 推理性能对比 1 组（4 个模型）；
  - 对比方法覆盖 20+ 个模型，横跨三大技术路线，**横向对比较充分**。
- **充分性评价**：
  - **优点**：对比面广、指标多样（编辑距离、TEDS、CDM、RMS-F1 等），元素级评测通过切块隔离了版面检测误差的影响，较客观；
  - **不足**：**缺少消融实验**——未定量验证 VRFM 的必要性（有无 VRFM 的对比）、NaViT 动态分辨率 vs. tiling 的贡献、Pointer Network 对阅读顺序的增益、各数据来源的贡献比例、自动标注/幻觉过滤的效果等；
  - 图表评测仅使用**内部 benchmark**，未公开，外部可复现性受限；
  - 元素级测试集从 OmniDocBench 切出，与训练数据可能存在潜在重叠，未讨论去重策略。

## 6. 主要结论与发现

- **页面级 SOTA**：PaddleOCR-VL-L 在 OmniDocBench v1.5 取得 Overall **92.62**，仅用 2561 视觉 token、0.9B 参数，超过 MinerU2.5（90.67，3256 token）；比同视觉 token 量级的 DeepSeek-OCR-Gundam-M 高 6 分以上。
- **子任务领先**：Text Edit **0.035**（最低）、Formula CDM **90.90**（最高）、Table TEDS **90.48** / TEDS-S **94.19**、Reading Order Edit **0.043**。
- **元素级 SOTA**：
  - 表格：Overall TEDS 0.9046、Edit Dist 0.0681 均为最优（结构 TEDS 略低于 MinerU2.5）；
  - 文本：9 类文档中 9 类均取得最低错误率；
  - 公式：CDM 0.9404（EN 0.9773、ZH 0.9035）；
  - 图表：RMS-F1 0.8440，超过 72B 级 Qwen2.5-VL-72B（0.7300）。
- **推理效率**：相比最强基线 MinerU2.5，页面吞吐提升 **53.1%**（1.6192 vs 1.0574 Pages/s），token 吞吐提升 **49.9%**；相比 dots.ocr 显存降低 **46%**。
- **语言覆盖**：支持 109 种语言，在手写与历史文档等困难场景表现稳健。

## 7. 优点与亮点

- **问题洞察精准**：通过定量统计揭示文档图像有效区域不足 50%，把「视觉冗余」作为效率瓶颈的根本原因，动机扎实。
- **架构解耦合理**：粗阶段轻量检测+排序、细阶段紧凑 VLM 识别，各模块可独立优化，避免端到端大模型的坐标漂移与长序列成本。
- **极致参数/Token 效率**：0.9B 参数 + 1898~2561 视觉 token 即达 SOTA，参数与视觉 token 均显著少于竞品。
- **原生动态分辨率**：NaViT 风格视觉编码器避免固定分辨率失真，减少幻觉，对文本密集任务友好。
- **数据工程完备**：30M+ 多源

数据工程完备：30M+ 多源异构数据（开源、合成、爬取、内部），配合伪标签生成—双 VLM 精炼—幻觉过滤的自动标注流水线，并以困难样本挖掘形成数据闭环，体现长期工程积累。

- **工程可落地性强**：推理侧基于 vLLM，单卡 A100 即可跑出高吞吐；S/M/L 三档仅调整视觉分辨率范围、共享同一套权重，便于按硬件条件与精度需求灵活部署。
- **评测维度立体**：页面级与元素级双轨评测，覆盖文本、表格、公式、图表四大核心元素，并单独量化阅读顺序误差与推理效率，避免只看单一综合指标。
- **对比基线新且全**：纳入 DeepSeek-OCR、dots.ocr、MinerU2.5 等近期专用模型及 GPT-4o、Gemini-2.5 Pro 等通用 VLM，横向参照充分，结论具备时效性。

## 8. 局限与可改进方向

- **缺少消融实验**：VRFM 的作用、Pointer Network 对阅读顺序的贡献、NaViT 动态分辨率相对固定分辨率/tiling 的收益、各数据源与自动标注策略的贡献均未做定量剥离，核心设计选择的有效性只能间接推断。
- **粗阶段误差传播风险**：解耦框架的代价是 VRFM 漏检/误检区域将直接导致细阶段信息丢失，文中未报告 VRFM 的检测召回率、区域裁剪失败率及其对最终指标的影响。
- **阅读顺序建模的边界情形**：N×N 排序矩阵在超多元素页面（如密集报纸）下的可扩展性、对多栏/图文混排/跨页续表等复杂版面结构的处理能力缺少分析。
- **图表评测不可复现**：仅依赖内部 benchmark（1801 样本），未公开数据与标注规范，外部难以复核其 RMS-F1 优势。
- **潜在数据污染未讨论**：元素级测试集由 OmniDocBench v1.5 切块构建，与 30M 训练语料是否存在重叠、是否做了去重与污染检测，文中未说明。
- **效率对比口径不完整**：推理性能仅对比 4 个模型、单一 batch 512 与单卡 A100 场景，缺少低 batch/实时场景、不同分辨率档位下的延迟分布，以及训练成本（GPU 型号/数量、总时长、总 token/FLOPs）的披露。
- **泛化性验证有限**：页面级评测集中在 OmniDocBench 单一基准，未在更多公开页面级数据集（如 DocLayNet、PubLayNet 类任务或其它多语言版面基准）上验证，109 种语言的实际覆盖质量也缺乏分语言量化结果。
- **公式与表格的细粒度指标**：表格结构 TEDS 略低于 MinerU2.5，说明结构识别仍有提升空间；公式 CDM 中文（0.9035）明显低于英文（0.9773），中文复杂公式仍是短板。

## 9. 总体评价与启示

- **定位**：本文是一篇典型的「系统级工程创新 + 范式主张」论文，核心贡献不在于提出全新网络结构，而在于提出并验证了「由粗到细视觉处理」这一文档解析范式，并以 0.9B 参数、约 2000 视觉 token 的极小预算达成页面级与元素级双 SOTA。
- **方法论价值**：「先定位语义有效区域、再对区域做高分辨率精细识别」的思路，本质上是把视觉 token 预算从「均匀铺满整图」重新分配到「信息密度高的区域」，这一视角对 OCR 之外的其它高分辨率视觉理解任务（如长文档 VQA、屏幕截图理解、遥感小目标）具有迁移意义。
- **工程价值**：解耦架构使检测/排序模块与识别 VLM 可分别迭代、分别部署，配合共享权重的分辨率档位设计，兼顾了精度、吞吐与显存，具备较强的产业落地属性。
- **证据强度**：横向对比充分、指标覆盖全面，但纵向（消融、误差传播、数据贡献）证据不足，部分结论（尤其是各模块的独立贡献与效率优势的普适性）仍需补强实验支撑。
- **可复现性**：模型与推理框架信息较完整，但训练算力细节缺失、图表评测集未公开、测试集去重策略未说明，完全复现有一定障碍。

（完）

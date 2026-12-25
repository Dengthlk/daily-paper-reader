---
title: "PAS: Prelim Attention Score for Detecting Object Hallucinations in Large Vision-Language Models"
title_zh: PAS：用于检测大视觉语言模型物体幻觉的前置注意力分数
authors: "Hoang, Nhat, Vu, Minh, Thai, My T., Bhattarai, Manish"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Hoang_PAS_Prelim_Attention_Score_for_Detecting_Object_Hallucinations_in_Large_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 基于注意力的图像依赖缺失幻觉检测
tldr: 大视觉语言模型常出现物体幻觉，论文发现许多幻觉预测中模型实际上忽略了图像，转而依赖先前生成的输出token来推断新物体。作者以条件互信息量化这种弱图像依赖，证明其与幻觉强相关，并提出Prelim Attention Score，仅从对前置token的注意力权重即可在线计算，无需额外前向传播。实验显示该信号可有效检测幻觉，为分析跨模态注意力分配与幻觉的因果关系提供了轻量可解释工具。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hoang-pas-prelim-attention-score-for-detecting-object-hallucinations-in-large-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 640, \"height\": 640}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-hoang-pas-prelim-attention-score-for-detecting-object-hallucinations-in-large-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 640, \"height\": 439}]"
motivation: 许多幻觉预测中模型忽略图像而依赖先前生成的token，需要轻量检测手段。
method: 用条件互信息量化图像依赖程度，并提出基于前置token注意力权重的在线评分PAS。
result: PAS无需额外前向传播即可有效检测物体幻觉。
conclusion: 弱图像依赖与幻觉强相关，注意力信号可作为可解释检测工具。
---

## Abstract
Large vision-language models (LVLMs) are powerful, yet they remain unreliable due to object hallucinations. In this work, we show that in many hallucinatory predictions the LVLM effectively ignores the image and instead relies on previously generated output ("prelim") tokens to infer new objects. We quantify this behavior via the mutual information between the image and the predicted object conditioned on the prelim, demonstrating that weak image dependence strongly correlates with hallucination. Building on this finding, we introduce the Prelim Attention Score (PAS), a lightweight, training-free signal computed from attention weights over prelim tokens. PAS requires no additional forward passes and can be computed on the fly during inference. Exploiting this previously overlooked signal, PAS achieves state-of-the-art object-hallucination detection across multiple models and datasets, enabling real-time filtering and intervention.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究背景

- **研究对象**：大视觉语言模型（LVLM）中的**物体幻觉**，即模型在图像描述中提及实际不存在的物体。该问题直接影响模型在事实正确性要求较高场景中的可信度与可靠性。
- **现有检测方法的局限**：
  - 依赖人工标注/参考描述或外部 judge 模型的方法，在缺乏参考或外部模型不可靠时受限。
  - 训练无关、无参考的方法主要利用输出 logits、图像 token 注意力或中间隐藏状态，**普遍关注信息量较高的图像 token，而忽略先前生成的输出 token（prelim）**。
- **核心观察与假设**：许多幻觉预测中，模型实际上“忽略图像”，转而依赖先前生成的 prelim token 推断新物体；这种对 prelim 的过度依赖对应一种不可靠的“替代运行模式”。论文希望回答：**将 prelim 信息纳入检测，能否得到更好的物体幻觉检测器？**
- **整体含义**：论文提出一种轻量、训练无关、无参考的在线检测信号 PAS，并试图从信息论和注意力机制两个角度解释“弱图像依赖/强 prelim 依赖”与幻觉之间的关系。

## 2. 方法论

- **问题形式化**：
  - 输入为图像 token \(v\) 与指令 token \(t\)，输出 token 序列为 \(y\)。自回归生成中，第 \(k\) 个 token \(y_k\) 依赖输入 \(x=(v,t)\) 和先前生成的 prelim \(y_{<k}\)。
  - 定义检测评分 \(D(y_k,y,x)\)，分数越高越可能是幻觉；通过阈值 \(\tau\) 判定 \(D\ge\tau\) 为幻觉。
- **信息论验证**：
  - 提出用条件互信息衡量图像对当前预测的贡献：\(I(v;Y_k\mid y_{<k},t)\)。
  - 检测分数定义为负互信息：\(D_{\mathrm{MI}}=-I(v;Y_k\mid y_{<k},t)\)，即图像依赖越弱，越可能是幻觉。
  - 条件互信息写为熵差：\(H(Y_k\mid y_{<k},t)-H(Y_k\mid y_{<k},x)\)。
  - 由于 \(Y_k\mid y_{<k},t\) 不可直接获得，论文用一组参考图像 \(I\) 对图像边缘化估计：\(\Pr(y\mid y_{<k},t)=\mathbb{E}_{I}[\Pr(y\mid y_{<k},(I,t))]\)。实现上为每类物体随机取一张图，参考集大小等于物体类别数。
  - 还比较了 KL 散度、logit 差等 \(\Delta\) 变体，但最终发现注意力型 PAS 更高效且性能更好。
- **PAS 核心思想**：
  - 在自注意力中，输出 token 对各 token 类型的注意力权重可近似反映信息依赖。若生成某物体 token 时对 prelim token 的注意力高，则更可能是幻觉。
  - 对第 \(l\) 层、第 \(h\) 个注意力头，令 \(A^{(l,h)}(k,j)\) 表示从第 \(j\) 个 token 到物体 token \(y_k\) 的注意力权重。
  - PAS 定义为对 prelim token 区间的注意力求和，并在所有头上平均：
    \[
    s_{\mathrm{prel}}(y_k,y,x)=\frac{1}{H}\sum_{h=1}^{H}\sum_{j=m+1}^{k-1}A^{(l,h)}(k,j)
    \]
  - 检测器直接使用 \(D_{\mathrm{PAS}}=s_{\mathrm{prel}}\)。
  - 默认使用**第 0 层**、所有头平均；无需额外前向传播，可直接在推理时利用已有注意力权重计算。
  - 自注意力 softmax 满足 \(s_{\mathrm{BOS}}+s_{\mathrm{img}}+s_{\mathrm{ins}}+s_{\mathrm{prel}}=1\)，论文也对比了 BOS、图像、指令等 token 类型的注意力分数。

## 3. 实验设计

- **模型**：LLaVA-1.5-7B、MiniGPT-4、Shikra，均为 7B 规模；greedy decoding，max new tokens=512。
- **数据集/场景**：
  - MSCOCO：从 val2014 随机采样 5,000 张图像，80 个物体类别。
  - Pascal VOC：使用完整 val2012，共 5,823 张图像，20 个物体类别。
  - 任务为开放式图像描述，prompt 固定为“Please help me describe the image in detail.”；通过字符串匹配识别物体 token，沿用 CHAIR 式幻觉评估。
- **评价指标**：物体幻觉检测 AUROC；另给出 ROC、PRC、分数分布等分析。
- **对比基线**：
  - Logits 类：NLL、Entropy。
  - 注意力类：SVAR（关注图像 token 注意力）。
  - 表示类：Internal Confidence（IC）、GLSim。
  - 另与信息论 \(D_\Delta\) 的熵差、KL、logit 差变体比较。
- **实验组**：
  - 主对比：3 个模型 × 2 个数据集。
  - 不同 \(\Delta\) 变体对比；不同层消融；不同 token 类型注意力对比；不同解码策略；显存消耗；ROC/PRC；分数分布；定性案例与注意力相关性分析。

## 4. 资源与算力

- 论文方法为**训练无关**，不需要训练阶段，因此未报告训练 GPU 型号、数量或训练时长。
- 文中仅报告推理显存开销：在 LLaVA-1.5-7B、float16、batch size 1 下，Entropy 约 16GB，IC 约 30GB，GLSim 约 19GB，SVAR 与 PAS 均约 18GB。
- 论文正文**未明确说明实验所用 GPU 型号与数量**；更多实现细节称在附录中，但所给提取文本未包含附录具体算力信息。

## 5. 实验数量与充分性

- **实验数量**：正文至少包括：
  - 6 组主模型-数据集结果；
  - 3 种信息论距离变体与 PAS 的对比；
  - 不同层（约 0–30 层）消融；
  - 4 类 token 注意力分数对比，含全局与第 0 层两种设置；
  - 4 种解码策略对比；
  - 显存对比、ROC/PRC、分布可视化、相关性分析和定性案例。
- **充分性**：覆盖多个主流 LVLM、两个物体类别规模不同的数据集、多个基线类型和多种消融，整体较充分；PAS 的优势并非仅依赖单一模型或单一数据集。
- **客观与公平性**：基线在同一模型、同一数据样本和同一评价指标下比较；参数化基线尽量采用原论文参数。但正文模型均为 7B，固定 prompt 和开放式描述设置，未报告统计显著性检验；更大模型结果称在附录，提取文本中不可见。因此公平性总体较好，但外部有效性仍有限。

## 6. 主要结论与发现

- 幻觉 token 的 PAS 分布显著高于真实物体 token；PAS 高表示更可能幻觉。
- 信息论分数和 PAS 都能有效检测幻觉，支持“prelim 过度依赖与幻觉相关”的假设；但 PAS 无需额外前向传播，且平均性能优于 \(D_\Delta\) 变体。
- 主结果中 PAS 平均 AUROC 约 **85.0%**，高于 SVAR 的 80.3%、IC 的 71.9%、Entropy 的 67.4%、GLSim 的 65.6%、NLL 的 62.2%。但并非每个设置都第一，例如 MiniGPT-4 在 MSCOCO 上 SVAR 为 88.0%，高于 PAS 的 85.6%。
- 第 0 层注意力通常效果最好，符合早期层更偏向信息汇聚的观察。
- 第 0 层下 prelim 注意力平均 84.8%，优于图像注意力 82.1%；但指令注意力也达到 84.7%，且与 prelim 注意力高度相关，说明 softmax 约束下不同 token 类型分数存在相关性，PAS 并非简单等同于低图像注意力。
- 不同解码策略下 PAS 仍保持较强检测性能；显存开销与 SVAR 相当，低于隐藏状态类方法。
- 定性上，幻觉 token 的 prelim 注意力更集中，非幻觉 token 更分散；论文据此认为 prelim 注意力是模型转向不可靠运行模式的更直接信号。

## 7. 优点

- **新信号发现**：将此前被忽视的低信息 prelim token 转化为有效幻觉检测信号，视角新颖。
- **理论解释**：用条件互信息和“替代运行模式”解释弱图像依赖与幻觉的关系，不只是经验性打分。
- **轻量实用**：训练无关、无参考、无需额外前向传播，可直接利用推理时注意力权重在线计算，适合实时过滤与干预。
- **跨模型跨数据集验证**：在 3 个 LVLM 和 2 个数据集上验证，并覆盖多种基线类型。
- **消融较全面**：层选择、token 类型、解码策略、显存、分布和相关性均有分析，增强可解释性。
- **工程友好**：显存开销低，代码开源，具备实际部署潜力。

## 8. 不足与局限

- **任务覆盖有限**：仅研究物体存在性幻觉，未覆盖关系、属性等幻觉；实验限于开放式图像描述，未验证 VQA 等任务。
- **模型规模有限**：正文仅 7B 模型，更大模型结果在附录中，提取文本未体现；跨更大规模模型的结论需谨慎。
- **注意力机制限制**：依赖标准自注意力；对稀疏注意力、线性注意力等变体，输出 token 可能不再关注所有 token 类型，假设可能不成立。
- **理论估计有噪声**：信息论验证需要有限参考图像集估计边缘分布，可能引入偏差；PAS 本身不需要参考，但理论解释与检测信号之间并非严格因果证明。
- **阈值与校准问题**：检测依赖阈值 \(\tau\)，不同模型/数据/任务下阈值可能需校准；论文虽展示 ROC/PRC，但未系统讨论部署时的阈值选择。
- **相关性而非因果性**：prelim 注意力与指令注意力高度相关，PAS 优势可能部分来自注意力分数间的耦合；论文未进行严格因果干预。
- **实验设置固定**：固定 prompt、英文描述和字符串匹配物体识别，可能存在数据集/提示偏差；未报告多次运行方差或统计显著性。
- **头选择未优化**：简单平均所有注意力头，论文承认选择特定头可能更优但留待未来。

## 9. 延伸讨论与启示

- **从“检测”走向“干预”**：PAS 的价值不限于事后判别。由于它直接刻画生成当前 token 时对 prelim 的依赖程度，理论上可在解码阶段对高 prelim 注意力 token 进行惩罚、重加权或触发复核，从而探索在线抑制幻觉的干预策略。论文尚未系统验证干预效果，但该信号为解码时控制提供了可操作入口。
- **统一无参考检测视角**：条件互信息框架可将“图像依赖弱—幻觉风险高”形式化，PAS 可视为该框架下的一种高效注意力近似。未来可进一步比较更精确的互信息估计、校准方法与其他注意力统计量，厘清不同无参考信号之间的互补性。
- **评测协议的细化空间**：CHAIR 式字符串匹配适合物体存在性幻觉，但对同义词、代词指代、复数/单复数、细粒度类别和否定表达较敏感。后续研究可引入语义匹配、人工复核或更细粒度标注，以降低评测噪声对 AUROC 的影响。
- **部署层面的考虑**：PAS 训练无关、无需额外前向传播，工程上较友好；但实际部署仍需模型暴露注意力权重、支持在线提取，并针对不同模型/数据分布进行阈值校准或采用排序式过滤。其低显存优势使其更适合实时监控场景。
- **可复现性提示**：论文方法本身不依赖训练，代码开源有利于复现；但所给提取文本未包含附录中的更大模型结果与具体算力信息，完整复现与外部验证需结合原文附录。

## 10. 总体评价

论文围绕 LVLM 物体幻觉检测提出了一个简洁、轻量且具有理论动机的新信号 PAS：将此前被忽视的 prelim token 注意力转化为无参考、训练无关的在线检测分数，并通过条件互信息与注意力分析解释其合理性。实验覆盖多个主流 7B LVLM、两个数据集、多类基线和较充分的消融，主结果与工程开销均显示出较强竞争力。其主要局限在于任务范围仍限于物体存在性幻觉与开放式描述、模型规模有限、注意力机制假设依赖标准自注意力，且“prelim 依赖—幻觉”关系更多是相关性证据而非严格因果证明。总体而言，这是一项方法创新明确、实证较扎实、具备实际部署潜力的工作，也为后续在线干预和更精细的无参考幻觉检测提供了可延展的方向。

（完）

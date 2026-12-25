---
title: "Envision, Attend, Then Respond: Counterfactual Hallucination Mitigation in Large Vision-Language Models"
title_zh: 先想象、再注意、后回答：大视觉语言模型的反事实幻觉缓解
authors: "Liang, Yuxuan, Shi, Fan, Zhu, Rui, Li, Xu, Chen, Xiaolei, Liu, Zhe, Li, Bin, Xue, Xiangyang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_Envision_Attend_Then_Respond_Counterfactual_Hallucination_Mitigation_in_Large_Vision-Language_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 7.0
evidence: 利用视觉先验引导注意力并对比解码缓解反事实幻觉
tldr: 该文关注大视觉语言模型在视觉证据与世界知识冲突的反事实场景下容易产生幻觉的问题。作者提出无需训练的EnAR框架，先借助扩散先验对输入做潜在扰动生成视觉印象，再经视觉编码器比对定位反事实元素并构造填充输入，最后在原始与反事实输入间进行对比解码。实验表明该框架能有效抑制反事实幻觉，为注意力层面的幻觉机制与干预提供了实用方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3013, \"height\": 1736}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 633, \"height\": 636}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 768, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 436, \"height\": 301}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 1032, \"height\": 578}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 867, \"height\": 289}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 427, \"height\": 425}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 688, \"height\": 695}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 684, \"height\": 683}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 272, \"height\": 2148}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 1536, \"height\": 1236}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 528, \"height\": 526}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 657, \"height\": 401}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-019.webp\", \"caption\": \"\", \"page\": 8, \"index\": 19, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-020.webp\", \"caption\": \"\", \"page\": 8, \"index\": 20, \"width\": 768, \"height\": 766}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-021.webp\", \"caption\": \"\", \"page\": 8, \"index\": 21, \"width\": 768, \"height\": 766}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-022.webp\", \"caption\": \"\", \"page\": 8, \"index\": 22, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-023.webp\", \"caption\": \"\", \"page\": 8, \"index\": 23, \"width\": 792, \"height\": 790}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-024.webp\", \"caption\": \"\", \"page\": 8, \"index\": 24, \"width\": 1152, \"height\": 794}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-025.webp\", \"caption\": \"\", \"page\": 8, \"index\": 25, \"width\": 1152, \"height\": 794}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-026.webp\", \"caption\": \"\", \"page\": 8, \"index\": 26, \"width\": 1000, \"height\": 1000}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-027.webp\", \"caption\": \"\", \"page\": 8, \"index\": 27, \"width\": 989, \"height\": 688}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-liang-envision-attend-then-respond-counterfactual-hallucination-mitigation-in-large-vision-language-cvpr-2026-paper/fig-028.webp\", \"caption\": \"\", \"page\": 8, \"index\": 28, \"width\": 512, \"height\": 512}]"
motivation: 当图像证据与世界知识冲突时，大视觉语言模型容易生成反事实幻觉内容。
method: 用扩散先验构造视觉印象定位反事实元素，引导注意力并做对比解码，无需训练。
result: 实验显示该框架能有效定位反事实区域并显著降低相应幻觉输出。
conclusion: 该工作提供了免训练的注意力引导与对比解码幻觉缓解路径。
---

## Abstract
Large Vision-Language Models (LVLMs) often hallucinate when visual evidence conflicts with world knowledge, i.e., in counterfactual scenarios. We propose Envision-Attend-Respond (EnAR), a training-free framework that leverages visual priors to steer the model's attention toward counterfactual elements in the image. The Envision stage constructs a visual impression by invoking a diffusion prior to perform latent perturbations, yielding a prior-consistent counterpart of the input image. The Attend stage processes the original image and its visual impression through the LVLM's vision encoder to localize counterfactual elements, forming a corresponding padded input. The Respond stage performs contrastive decoding between the original and padded inputs to suppress bias and enhance visual understanding. Empirically, EnAR consistently mitigates hallucinations and improves response fidelity, achieving a 10.82% gain on VLMBias and an average 6.9% improvement on POPE, demonstrating robustness across both counterfactual and general hallucination settings. Moreover, the framework remains effective across heterogeneous LVLM architectures, offering a new perspective for hallucination governance in multimodal reasoning.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究问题**：大视觉语言模型（LVLM）在图像内容与世界知识冲突的“反事实场景”下容易产生幻觉。例如图像中是一只五条腿的羊驼，模型却因语言先验回答“四条腿”。
- **问题本质**：LLM 在网页规模预训练中积累了大量世界知识，生成时语言先验可能压过视觉证据，导致模型“按常识回答”而非“按图像回答”。
- **背景与动机**：现有幻觉缓解方法多针对一般幻觉，包括数据增强、多视觉编码器、强化学习、对比解码等，但对“视觉证据违背常识”的反事实幻觉缺乏专门处理；即使是先进 LVLM 在该场景下也显著退化。
- **整体含义**：论文提出受人类认知启发的 **Envision-Attend-Respond（EnAR）** 框架，通过“先想象视觉印象—再注意反事实元素—最后对比解码回答”的流程，在不额外训练的情况下缓解反事实幻觉，并兼顾一般幻觉。

## 2. 方法论

### 2.1 核心思想

- 模仿人类面对异常场景时的“认知冲突”机制：先根据视觉先验形成“应该是什么样”的视觉印象，再与真实图像对比，定位不一致的反事实元素，最后在解码时抑制先验偏差、强化视觉证据。
- 框架分为三阶段：**Envision（想象）→ Attend（注意）→ Respond（回答）**，全程 **training-free**。

### 2.2 Envision：视觉印象生成

- 使用预训练扩散模型 **Stable Diffusion v1.5** 作为真实世界视觉先验。
- 对输入图像 \(V\) 经 VAE 编码为 \(z_0\)，用确定性 **DDIM Forward** 反演到中间扩散步 \(z_T\)，文中设置 \(T=30\)（总步数 \(T_{\max}=50\)）。
- 在 \(z_T\) 上做 **退火 Langevin 动力学** 潜在扰动：
  - 利用 Tweedie 估计的梯度场 \(G=\nabla_{z_T}\log p(z_T)\)，近似由噪声预测网络给出；
  - 更新形式为 \(z_T \leftarrow z_T + \eta G + \sqrt{2\eta\tau}\varepsilon\)，其中步长 \(\eta\) 从 \(10^{-2}\) 退火到 \(10^{-4}\)，温度 \(\tau=0.1\)，迭代 \(M=10\) 次。
- 扰动后经 DDIM Reverse 和 VAE 解码得到视觉印象 \(\hat V\)，即在保留正常结构的同时把不合理区域拉向先验更可能的样子。
- 通过 \(K\) 次扰动生成多个印象，计算逐像素方差得到 **不确定性图 \(U\)**；并选择与输入图像偏差最大的印象作为最终视觉印象。

### 2.3 Attend：反事实元素定位

- 将原始图像 \(V\) 与视觉印象 \(\hat V\) 分别送入 LVLM 的视觉编码器，提取第 \(L\) 层注意力图：
  - 有 CLS token 的模型：取 CLS 对 patch token 的注意力；
  - 无 CLS token 的模型（如 Qwen-VL 系列）：对各 token 的 incoming attention 求和并按 head 平均。
- 计算对比注意力图：
  \[
  \Delta A = |\mathrm{Attn}^{(L)}(V) - \mathrm{Attn}^{(L)}(\hat V)|
  \]
  差异大的 token 被认为更可能对应反事实元素。
- 选取 \(\Delta A\) 最高的 top-\(K\%\) token 构成 \(H_{\text{attn}}\)；同时将不确定性图 \(U\) 中 top 5% 的位置映射到 token 构成 \(H_{\text{unc}}\)；两者取并集得到反事实 token 集合 \(H\)。
- 将原始视觉 embedding 序列中 \(H\) 对应 token 替换为模型内置 `<pad>` token，形成 padded 视觉输入 \(v'\)。文中统一采用第 6 层视觉编码器、10% padding token 比例。

### 2.4 Respond：对比解码

- 对原始视觉输入 \(v\) 与 padded 输入 \(v'\)，分别计算下一 token 概率，采用 VCD 风格对比解码：
  \[
  p(y|x,v,v')=(1+\varepsilon)p(y|x,v)-\varepsilon p(y|x,v')
  \]
- 通过对比抑制由语言先验或反事实区域引发的错误 token，增强对真实视觉证据的依赖；\(\varepsilon\) 等超参跟随 VCD 配置。

## 3. 实验设计

- **评估模型**：3 个异构 LVLM 骨干：
  - InternVL3.5-8B
  - Qwen2.5VL-7B
  - LLaVA-v1.5-7B
- **基准数据集**：
  - **VLMBias**：反事实视觉幻觉基准，包含 Animals、Chess Pieces、Flags、Game Boards、Logos、Optical Illusion、Patterned Grid 七类，报告准确率。
  - **PhD**：选用 Counting 子集，更贴近反事实计数场景。
  - **WHOOPS**：26 类反常识/组合图像，归为 Social、Natural、Symbolic 三类，报告准确率。
  - **HallusionBench**：评估语言幻觉与视觉错觉，报告 aAcc、fAcc、qAcc。
  - **POPE**：一般对象幻觉基准，含 Random、Popular、Adversarial 三种设置，报告 Accuracy、Precision、Recall、F1。
- **对比方法**：Regular（原始解码）、VCD、M3ID、RITUAL、DeGF、AGLA，共 6 种 decoding-level 幻觉缓解方法。
- **实验类型**：
  - 主实验：3 骨干 × 5 基准；
  - 消融：去掉不确定性图、去掉视觉印象、完整 EnAR；
  - 超参分析：视觉编码器层选择、padding token 比例；
  - 机制分析：用 HKU-IS 显著目标检测数据集计算 top-K% 注意力 token 与显著区域的 IoU；
  - 定性案例：五条腿羊驼、车标星形点数等。

## 4. 资源与算力

- 论文正文 **未明确说明** GPU 型号、数量、训练时长或推理时延。
- 方法为 **training-free**，不需要额外训练 LVLM；但推理阶段需调用 Stable Diffusion v1.5 进行 DDIM 反演、多次 Langevin 扰动和 \(K\) 次印象生成，并需对原始与 padded 输入做两次 LVLM 前向/对比解码。
- 正文提到附录 E 讨论效率与降低推理成本的潜在方案，但提取文本未包含具体算力数字，因此无法量化实际资源消耗。

## 5. 实验数量与充分性

- **实验规模**：主实验覆盖 3 个骨干、5 个基准、6 个对比方法；另有三模型消融、层选择与 padding 比例扫描、HKU-IS 上 4,447 样本的 IoU 分析及案例可视化，整体较充分。
- **充分性**：
  - 覆盖反事实基准（VLMBias、PhD、WHOOPS）、视觉错觉/语言幻觉基准（HallusionBench）和一般对象幻觉基准（POPE），场景较全面。
  - 跨三种异构架构验证，支持模型无关性。
  - 消融能说明视觉印象与不确定性图的互补作用。
- **公平性**：
  - 作者称所有对比方法采用论文最佳配置，并基于公开代码/文档复现，EnAR 与 VCD 解码超参保持一致，比较相对公平。
  - 但正文未报告多次运行的均值/方差或显著性检验；部分基线复现细节在附录，主文无法完全核查；超参（第 6 层、10% padding、top 5% 不确定性）统一固定，未逐模型精细调优。
- **覆盖限制**：Chess Pieces 类别所有方法均为 0，说明基准子任务可能超出当前模型能力；部分提升在强模型或 HallusionBench 上较小。

## 6. 主要结论与发现

- EnAR 在 VLMBias 上取得一致提升：InternVL3.5-8B 从 19.83% 升至 31.36%，Qwen2.5VL-7B 从 22.63% 升至 28.02%，LLaVA-v1.5-7B 从 16.92% 升至 22.20%；摘要报告 VLMBias 提升 10.82%，表中各骨干提升约 5.28–11.53 个百分点。
- 在 PhD 和 WHOOPS 上均优于对比方法，WHOOPS 提升尤其明显，例如 InternVL3.5-8B 从 62.45% 升至 74.15%。
- 在 HallusionBench 上取得小幅但一致的提升，说明对语言幻觉和视觉错觉也有缓解作用。
- 在 POPE 三种设置下均提升，LLaVA-v1.5-7B 的 F1 分别提升 8.1%、8.0%、6.9%，摘要称平均提升约 6.9%。
- 消融表明视觉印象和不确定性图均重要；去掉任一组件性能下降，完整 EnAR 最佳。
- 视觉编码器浅层（约第 6 层）更适合定位反事实元素；padding 比例约 10% 最优。
- 定性案例显示 EnAR 能将五条腿羊驼修正为“5 条腿”，并突出车标星形点数等反事实区域。

## 7. 优点

- **认知启发明确**：将人类“视觉印象—认知冲突—注意重定向”机制转化为可执行的三阶段流程。
- **无需训练**：可直接作为解码阶段插件，模型无关，便于部署到不同 LVLM。
- **定位机制较精细**：结合扩散先验生成视觉印象、对比视觉编码器注意力、像素级不确定性图，并以 token 级 padding 构造反事实对照输入。
- **实验覆盖较广**：同时验证反事实幻觉、视觉错觉和一般对象幻觉，跨三种异构模型。
- **消融与机制分析较完整**：对关键组件、编码器层、padding 比例和注意力显著性均有分析。
- **工程可复现性较好**：使用 Stable Diffusion v1.5 和公开代码，方法流程清晰。

## 8. 不足与局限

- **依赖扩散先验的“常识”**：若反事实内容超出扩散模型先验能力，或先验本身有偏，视觉印象可能无法正确纠正异常区域，甚至引入伪影。
- **推理成本较高**：需 DDIM 反演、多次 Langevin 扰动、\(K\) 次印象生成及双输入对比解码；论文未给出具体时延/显存数据，实际部署成本存疑。
- **超参启发式较强**：第 6 层、top

5% 不确定性比例、10% padding 比例及扰动步数等均以固定值应用于全部模型；虽然文中对编码器层和 padding 比例做了扫描，但未针对不同骨干、数据集或图像类型自适应调整，超参选择的泛化性仍需验证。
- **反事实定位失败会放大误差**：EnAR 的效果依赖注意力差异图与不确定性图能覆盖真正的反事实元素。若反事实区域较小、与背景纹理混杂，或视觉编码器注意力本身不可靠，padding 可能误删正常视觉信息，使对比解码获得错误对照信号。
- **扩散视觉印象可能引入结构漂移**：DDIM 反演与 Langevin 扰动在拉近“常识合理外观”的同时，也可能改变非反事实区域的结构、纹理或语义细节；在复杂场景、细粒度对象或文字/符号类图像中，这种漂移可能削弱视觉印象作为“正常参照”的可靠性。
- **对扩散模型先验的依赖较强**：方法以 Stable Diffusion v1.5 作为世界视觉先验，若目标域超出其训练分布，或先验本身带有文化、物种、物体形态偏差，视觉印象可能无法正确纠正异常区域，甚至把合理但少见的视觉内容误判为反事实。
- **基准覆盖与统计严谨性有限**：VLMBias 中 Chess Pieces 类别所有方法均接近或等于 0，说明该子任务可能超出当前模型能力，也可能受标注/评价方式影响；部分基准仅使用子集，类别规模和难度不均衡。正文未报告多次运行的均值、方差或显著性检验，提升的稳定性仍不充分。
- **对比基线类型较单一**：主要与 decoding-level 幻觉缓解方法比较，未充分纳入需要训练/微调的反事实幻觉方法、更强推理时干预方法或专门的反事实数据增强方法；因此 EnAR 相对“训练型方案”的优势边界不清晰。
- **一般幻觉提升的归因不够细**：POPE 等一般对象幻觉基准上的提升，可能部分来自 VCD 风格对比解码的通用效应，而非 Envision/Attend 组件的特定贡献；需要更细粒度的组件归因或与“随机 padding + 对比解码”等强对照比较。
- **推理效率与部署成本缺少量化**：论文未给出 GPU 型号、显存占用、单样本时延或吞吐量；扩散反演、多次扰动、多次印象生成和双输入前向在实际服务场景中的成本可能限制可用性。虽然附录提及效率优化，但主文无法核查其实际开销。
- **潜在误用风险**：方法目标是在“图像证据违背常识”时增强视觉证据，但若视觉印象或不确定性估计有误，可能压制模型正确的常识判断；在真实异常图像、医学/工业检测等高风险场景中，需要额外校准与人工复核机制。

## 9. 总体评价

EnAR 的核心贡献在于把“反事实视觉幻觉”从一般幻觉中单独提出，并用“视觉印象—注意定位—对比解码”的 training-free 流程将人类认知冲突机制转化为可操作的推理时干预。其在 VLMBias、PhD、WHOOPS 等反事实基准上取得一致提升，并在 HallusionBench、POPE 上表现出一定泛化性；跨三种异构 LVLM 的实验和组件消融也增强了结论可信度。与此同时，方法对扩散先验、反事实定位准确性和固定超参的依赖，以及推理成本和统计严谨性方面的不足，意味着其更适合作为推理阶段插件进行进一步验证与工程优化，而非已完全解决反事实幻觉问题的通用方案。

（完）

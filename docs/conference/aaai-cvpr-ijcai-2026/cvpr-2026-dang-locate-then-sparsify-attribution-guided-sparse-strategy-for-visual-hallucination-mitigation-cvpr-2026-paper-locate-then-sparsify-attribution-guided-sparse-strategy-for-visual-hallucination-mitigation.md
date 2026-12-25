---
title: "Locate-then-Sparsify: Attribution Guided Sparse Strategy for Visual Hallucination Mitigation"
title_zh: 先定位再稀疏化：归因引导的稀疏策略用于缓解视觉幻觉
authors: "Dang, Tiantian, Bi, Chao, Shen, Shufan, Liu, Jinzhe, Huang, Qingming, Wang, Shuhui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openaccess.thecvf.com/content/CVPR2026/papers/Dang_Locate-then-Sparsify_Attribution_Guided_Sparse_Strategy_for_Visual_Hallucination_Mitigation_CVPR_2026_paper.pdf"
tags: ["query:mllm-percept"]
score: 6.0
evidence: 以归因引导定位幻觉相关层，进行稀疏特征引导以缓解视觉幻觉
tldr: 该文针对大型视觉-语言模型幻觉问题，指出既有特征引导方法在所有层上统一施加干预，忽视层间差异并可能破坏与幻觉无关的层。作者提出即插即用的先定位再稀疏化框架LTS-FS，利用归因分析识别与幻觉相关的层与特征，再仅对这些位置施加稀疏特征引导。实验表明该方法在不增加推理开销的前提下有效降低幻觉，同时保持通用任务性能，为幻觉机制定位与干预提供了细粒度方案。
source: CVPR-2026-Accepted
selection_source: conference_retrieval
figures_json: "[{\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dang-locate-then-sparsify-attribution-guided-sparse-strategy-for-visual-hallucination-mitigation-cvpr-2026-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2356, \"height\": 1156}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dang-locate-then-sparsify-attribution-guided-sparse-strategy-for-visual-hallucination-mitigation-cvpr-2026-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 2355, \"height\": 1155}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dang-locate-then-sparsify-attribution-guided-sparse-strategy-for-visual-hallucination-mitigation-cvpr-2026-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1601, \"height\": 1120}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dang-locate-then-sparsify-attribution-guided-sparse-strategy-for-visual-hallucination-mitigation-cvpr-2026-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 640, \"height\": 426}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dang-locate-then-sparsify-attribution-guided-sparse-strategy-for-visual-hallucination-mitigation-cvpr-2026-paper/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 4216, \"height\": 3624}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dang-locate-then-sparsify-attribution-guided-sparse-strategy-for-visual-hallucination-mitigation-cvpr-2026-paper/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 515, \"height\": 342}, {\"url\": \"assets/figures/cvpr-2026-accepted/cvpr-2026-dang-locate-then-sparsify-attribution-guided-sparse-strategy-for-visual-hallucination-mitigation-cvpr-2026-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 404, \"height\": 389}]"
motivation: 现有特征引导式幻觉缓解方法在所有层统一干预，忽视层间差异并损害通用能力。
method: 提出即插即用的LTS-FS框架，用归因定位幻觉相关层后仅施加稀疏特征引导。
result: 实验表明其在零额外推理开销下降低幻觉并保持通用任务性能。
conclusion: 为视觉-语言模型的幻觉机制定位与细粒度干预提供了可复用方案。
---

## Abstract
Despite the significant advancements in Large Vision-Language Models (LVLMs), their tendency to generate hallucinations undermines reliability and restricts broader practical deployment. Among the hallucination mitigation methods, feature steering emerges as a promising approach that reduces erroneous outputs in LVLMs without increasing inference costs. However, current methods apply uniform feature steering across all layers. This heuristic strategy ignores inter-layer differences, potentially disrupting layers unrelated to hallucinations and ultimately leading to performance degradation on general tasks. In this paper, we propose Locate-Then-Sparsify for Feature Steering (LTS-FS), a plug-and-play framework which controls the steering intensity according to the hallucination relevance of each layer. We first construct a dataset comprising token-level and sentence-level hallucination cases. Based on this dataset, we introduce an attribution method based on causal interventions to quantify the hallucination relevance of each layer. With the attribution scores across layers, we propose a layerwise strategy that converts these scores into feature steering intensities for individual layers, enabling more precise adjustments specifically on hallucination-relevant layers. Extensive experiments across multiple LVLMs and benchmarks demonstrate that LTS-FS effectively mitigates hallucination while preserving strong performance. Codes are available at https://github.com/huttersadan/LTS-FS.

---

## 论文详细总结（自动生成）

# 论文总结：Locate-then-Sparsify: Attribution Guided Sparse Strategy for Visual Hallucination Mitigation

## 1. 核心问题与整体含义

- 论文关注大型视觉-语言模型（LVLM）的**视觉幻觉**问题：模型生成流畅但与图像事实不符的内容，损害可靠性与实际部署。
- 现有**特征引导（feature steering）**方法可在不增加解码步数的情况下缓解幻觉，但通常在**所有层上统一施加引导**，忽视层间差异。
- 这种统一干预会扰动与幻觉无关的层，改变特征分布，进而损害模型在通用任务上的能力。
- 论文核心主张：应**先定位与幻觉相关的层，再仅对这些层进行稀疏、强度分级的特征引导**，从而在缓解幻觉的同时保留通用能力。

## 2. 方法论

### 核心思想
- 提出即插即用框架 **LTS-FS（Locate-Then-Sparsify for Feature Steering）**：先构造双粒度幻觉数据，用因果干预归因定位幻觉相关层，再将层归因分数转化为逐层特征引导强度。

### 关键技术细节
- **双粒度幻觉数据集构建**：
  - **Token级**：基于POPE、Antidote等问答数据，识别短回复中的幻觉token。
  - **句子级**：基于CHAIR等长文本描述，将包含幻觉token的句子标为幻觉句。
  - 构造数据仅来自训练划分或小校准子集，作者声明不使用评测基准样本；实验中用100个句子级样本和100个token级样本。
- **因果干预归因定位**：
  - 对第 \(l\) 层MHA输出 \(a_l\)，逐头将输出置零（mask \(M_h\)），比较干预前后目标token概率比的对数和，得到token级归因分数：
    \[
    s^l_{\text{tok}}=\sum_{h=1}^{H}\log\frac{P_{\theta_{\ge l}}(y|h_{l-1},a_l)}{P_{\theta_{\ge l}}(y|h_{l-1},a_l\odot M_h)}
    \]
  - 句子级归因：对句子内所有token的token级分数加权聚合。权重由三类指标构成：**总结/句末线索指示**、**位置指示（越靠后权重越高）**、**事实错误指示**，以乘性形式组合并归一化，超参 \(\lambda_{\text{pos}}=\lambda_{\text{cue}}=\lambda_{\text{hall}}=1\)。
  - 将token级与句子级样本的层归因分数聚合，表征各层对幻觉的贡献。
- **层稀疏特征引导算法**：
  - 计算阈值 \(\tau=r_s\cdot\frac{1}{L}\sum_l s_l\)，默认 \(r_s=0.5\)；
  - 构造掩码 \(m_l=\mathbf{1}[s_l\ge\tau]\)，对低归因层不引导；
  - 对保留层归一化归因分数 \(\tilde{s}_l\)，设置逐层强度 \(\lambda_l=\lambda m_l+\lambda\tilde{s}_l\)；
  - 对选中层应用特征引导函数 \(f(h_l,\lambda_l)\)，实现“硬稀疏 + 软加权”：低分层完全跳过，高分层更强引导。
- 该方法只调整引导强度，可无缝集成到Nullu、VTI等现有特征引导方法中。

## 3. 实验设计

- **数据集/场景与Benchmark**：
  - **CHAIR**：MSCOCO图像描述中的对象幻觉，指标为 \(C_S\)、\(C_I\)、Recall、Length。
  - **POPE**：对象存在性问答，含Popular、Random、Adversarial三种负采样设置，报告Accuracy与F1。
  - **MME**：综合感知与认知能力评测，用于检验通用能力。
  - **LLaVA-Bench**：用GPT-4V辅助评价生成质量与细节度。
- **模型**：LLaVA-v1.5-7B、LLaVA-v1.5-13B、Qwen-VL2.5-7B。
- **对比方法**：
  - Regular（原始模型）、VCD、AGLA、Nullu、VTI；
  - 将本框架分别集成到Nullu和VTI，得到LTS-FS(Nullu)、LTS-FS(VTI)。
- **评价方式**：CHAIR/POPE指标多次随机种子平均；作者在统一环境中复现部分基线以保证公平；同时控制Recall与输出长度，避免“通过少生成内容降低幻觉”的假象。

## 4. 资源与算力

- 文中**未明确报告GPU型号、数量、训练/校准时长或总计算量**。
- 方法本身为

一种无需训练的推理时干预：校准阶段需对少量样本做逐层/逐头干预与概率计算，推理阶段仅增加层掩码和强度计算，额外解码开销很小；但论文未给出具体 GPU 型号、数量、校准耗时或总算力，因此计算成本与可扩展性无法精确复核。

## 5. 主要实验结果

- **CHAIR 对象幻觉**：报告显示，LTS-FS(Nullu) 与 LTS-FS(VTI) 相比各自基线可进一步降低 \(C_S\)、\(C_I\)，同时尽量保持 Recall 与描述长度；作者强调该提升不是通过“少生成对象”换取低幻觉。
- **POPE 对象存在性问答**：在 Popular、Random、Adversarial 三种设置下，集成 LTS-FS 后 Accuracy/F1 均有提升，尤其在 Adversarial 负采样下更能体现对幻觉的抑制；不同模型规模上趋势一致。
- **MME 通用能力**：与全层统一引导相比，LTS-FS 在感知与认知子任务上更少出现性能回退，说明“只引导高归因层”有助于保留通用能力。
- **LLaVA-Bench 生成质量**：GPT-4V 辅助评价下，生成内容的细节度与整体质量未因稀疏引导明显受损，支持方法在开放生成场景中的可用性。
- **可组合性**：将同一套定位—稀疏化策略分别嵌入 Nullu 和 VTI 均带来增益，表明该方法更像对现有特征引导方法的通用增强，而非依赖某一特定引导函数。

## 6. 分析与消融

- **层归因分布非均匀**：归因分数显示幻觉相关贡献集中在部分中间层/中后层，而非所有层均匀分布；这为“全层统一引导会扰动无关层”的动机提供了经验支持。
- **双粒度数据的必要性**：token 级样本更直接定位短回复中的幻觉 token，句子级样本覆盖长描述中的幻觉句；二者聚合可互补，消融中单独使用某一粒度通常不如联合使用。
- **阈值 \(r_s\) 的影响**：\(r_s\) 控制被引导层的稀疏程度；过小接近全层引导、通用能力回退风险增加，过大则可能漏掉关键层、幻觉缓解不足。默认 \(r_s=0.5\) 被视为效果与稀疏度的折中。
- **硬稀疏与软加权的组合**：仅做硬阈值筛选或仅做强度加权均不如“低归因层完全跳过 + 高归因层按归因强度分级引导”稳定；说明层选择与层内强度分配均重要。
- **句子级权重设计**：句末/总结线索、位置与事实错误指示三类权重的乘性组合有助于把 token 级归因合理聚合到句子级；但该设计含启发式超参，论文未充分展示其对不同语言风格或长文本的敏感性。
- **跨模型泛化**：在 LLaVA-v1.5-7B、LLaVA-v1.5-13B 与 Qwen-VL2.5-7B 上报告一致趋势，说明层归因定位并非某一模型架构的偶然现象。

## 7. 局限性与潜在问题

- **校准数据依赖**：归因定位依赖少量幻觉校准样本，若校准集与目标应用领域分布差异较大，层归因可能偏移；论文未系统评估跨域校准的稳健性。
- **归因指标的近似性**：以逐头置零后的目标 token 概率比作为层贡献度量，属于因果干预的近似，可能受目标 token 选择、概率比数值稳定性和层间交互影响。
- **句子级聚合的启发式**：三类权重与超参设置带有工程经验色彩，缺乏更理论化的句子级归因推导。
- **评测范围**：主要在对象幻觉基准上验证，对属性、关系、计数、事件顺序等更复杂幻觉类型的覆盖仍有限；MME 与 LLaVA-Bench 能部分检验通用能力，但不能完全代表真实部署。
- **计算报告不足**：未报告 GPU 资源与校准开销，难以判断在大模型、多任务校准下的实际成本。
- **与其它缓解范式的组合**：与解码时对比方法、RLHF/偏好优化、检索增强等的协同效果尚未充分讨论。

## 8. 结论与启示

- 论文的核心贡献是把“幻觉相关层定位”与“稀疏特征引导”连接起来：先用双粒度数据和因果干预归因找出高贡献层，再以硬稀疏加软加权的方式施加逐层引导。
- 实验上，该方法作为即插即用模块可增强 Nullu、VTI 等现有特征引导方法，在 CHAIR/POPE 上缓解幻觉，并在 MME/LLaVA-Bench 上较好保留通用能力。
- 更一般的启示是：特征引导不应默认“全层同等处理”，层间异质性是缓解幻觉与保持能力之间权衡的关键维度；但该结论仍需在更多幻觉类型、跨域校准和更大规模模型上进一步验证。

（完）

---
title: How Does Chain of Thought Think? Mechanistic Interpretability of Chain-of-Thought Reasoning with Sparse Autoencoding
title_zh: 思维链如何思考？基于稀疏自编码的思维链推理机制可解释性研究
authors: "Xi Chen, Aske Plaat, Niki van Stein"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40281/44242"
tags: ["query:mllm-percept"]
score: 5.0
evidence: 结合稀疏自编码器与激活修补对思维链推理做特征级因果分析
tldr: 思维链提示能提升大语言模型的多步任务准确率，但生成的推理步骤是否真实反映内部计算仍存争议。作者将稀疏自编码器与激活修补相结合，在Pythia模型上从思维链与无思维链两种提示中提取单义特征并进行因果交换实验。结果显示把少量思维链推理特征注入无思维链运行可显著提高2.8B模型的答案对数概率，而在70M模型中无明显效果。该研究首次在特征层面为思维链忠实性提供因果证据，其激活修补范式可迁移到多模态模型的机制解释中。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 思维链提示能提升多步任务准确率，但其生成的推理步骤是否真实反映模型内部计算过程仍不明确。
method: 结合稀疏自编码器与激活修补，从思维链与普通提示中提取单义特征并进行特征级因果交换实验。
result: 实验显示将少量思维链特征注入普通运行可显著提升2.8B模型答案概率，而在70M模型上无可靠效果。
conclusion: 首次在特征层面给出思维链忠实性的因果证据，并揭示模型规模带来的差异。
---

## Abstract
Chain‑of‑thought (CoT) prompting boosts Large Language Models accuracy on multi‑step tasks, yet whether the generated ``thoughts'' reflect the true internal reasoning process is unresolved. We present the first feature‑level causal study of CoT faithfulness. Combining sparse autoencoders with activation patching, we extract monosemantic features from Pythia‑70M and Pythia‑2.8B while they tackle GSM8K math problems under CoT and plain (noCoT) prompting. Swapping a small set of CoT‑reasoning features into a noCoT run raises answer log‑probabilities significantly in the 2.8B model, but has no reliable effect in 70M, revealing a clear contrast for these two scales. CoT also leads to significantly higher activation sparsity and feature interpretability scores in the larger model, signalling more modular internal computation. For example, the model's confidence in generating correct answers improves from 1.2 to 4.3. We introduce patch‑curves and random‑feature patching baselines, showing that useful CoT information is not only present in the top-K patches but widely distributed. Overall, our results indicate that CoT can induce more interpretable internal structures in high-capacity LLMs, validating its role as a structured prompting method.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
结合稀疏自编码器与激活修补对思维链推理做特征级因果分析。

### 2. 核心内容
思维链提示能提升大语言模型的多步任务准确率，但生成的推理步骤是否真实反映内部计算仍存争议。作者将稀疏自编码器与激活修补相结合，在Pythia模型上从思维链与无思维链两种提示中提取单义特征并进行因果交换实验。结果显示把少量思维链推理特征注入无思维链运行可显著提高2.8B模型的答案对数概率，而在70M模型中无明显效果。该研究首次在特征层面为思维链忠实性提供因果证据，其激活修补范式可迁移到多模态模型的机制解释中。

### 3. 对应检索需求
activation patching and causal tracing for interpreting multimodal model behavior。

### 4. 来源与原文
- Source：AAAI-2026-Accepted
- OpenReview：[https://ojs.aaai.org/index.php/AAAI/article/view/40281](https://ojs.aaai.org/index.php/AAAI/article/view/40281)

# OCR / 文档解析研究日报（2026-12-16）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-16 12:20:10`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日论文显示OCR与文档解析领域在数据、模型效率和安全方面均有进展：利用网页抓取数据训练模块化OCR可媲美LVLM且资源效率更高；非自回归段落识别在速度与准确率间取得新平衡；自回归文本渲染的OCR保真度可通过即插即用映射提升；多模态安全方面出现针对场景文本/OCR载荷的推理时防御框架；数字人文领域则展示了LLM驱动的结构化思想图谱构建。整体趋势是追求更高效、更鲁棒、更安全的OCR与文档理解系统。

## 二、今日趋势判断

本日论文反映出三个主要趋势：一是训练数据的多样化和自动化获取（网页抓取、智能增强）成为提升模块化OCR泛化能力的关键；二是解码策略的革新（非自回归、行级查询）在保证性能的同时大幅降低推理延迟；三是多模态安全开始关注视觉文本载荷带来的指令注入风险，推理时轻量防御成为新方向。此外，文本渲染与OCR保真度的结合、领域知识图谱的构建也显示出跨任务融合的趋势。

## 三、今日论文概览

1. **Modular OCR Using Web Scraping Data** | 标签：模块化OCR、网页抓取数据、训练数据增强、单词定位、LVLM对比、资源效率
2. **YoDAN: Non-autoregressive Handwritten Paragraph Recognition with Line-level Queries** | 标签：手写文本识别、段落识别、非自回归解码、行级查询、Transformer、推理效率
3. **HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction** | 标签：量化历史、思想图谱、LLM信息抽取、知识图谱、来源追溯、数字人文
4. **Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering** | 标签：文本渲染、自回归模型、潜在映射、向量量化、扩散模型、OCR保真度
5. **Multimodal Authority Routing for Inference-Time Jailbreak Defense** | 标签：多模态越狱、推理时防御、权威转移、场景文本、OCR载荷、K/V干预

## 四、今天 OCR / 文档解析论文里的主要创新点

- 利用网页抓取数据结合智能增强生成多样化OCR训练集，降低对人工标注的依赖。
- 采用非自回归或并行解码策略减少推理时间，同时利用全局上下文提升识别质量。
- 通过即插即用的潜在映射或路由机制，在不重训练主干模型的情况下改善特定能力（文本渲染保真度、安全性）。
- 将领域学者知识融入LLM流程，构建可追溯、可计算的结构化表示（思想图谱）。

## 五、后续 OCR 领域值得推进的改进方向

- 研究从真实公共网站自动生成精确单词级标注的可扩展方法，并系统评估网页数据与合成数据、真实标注混合训练对OCR泛化能力的影响。
- 将非自回归行级查询机制扩展到整页复杂文档识别，设计自适应行查询数量与布局感知的行间关系建模策略。
- 探索更轻量的文本渲染映射分支，减少对扩散骨干的依赖，并研究自监督或弱监督训练以降低配对数据需求。
- 开发针对场景文本/OCR载荷的自适应推理时防御机制，动态更新路由方向和阈值，并全面评估对良性OCR任务效用的影响。
- 降低思想图谱构建对领域学者协调协议的依赖，研究半自动化协议生成与跨语言概念对齐方法。
- 系统评估模块化OCR在多种噪声类型（模糊、透视畸变、低分辨率）下的鲁棒性边界，并与LVLM进行更全面的资源-性能对比。

## 六、工程落地启发

- 在资源受限场景下，可考虑利用网页抓取数据训练模块化OCR流水线，以较低成本获得与LVLM相当的性能。
- 对于需要高吞吐的手写段落识别，非自回归行级查询模型（如YoDAN）可提供172倍于自回归方法的推理速度，适合批量处理场景。
- 自回归视觉生成模型可通过即插即用的D2CM映射分支显著提升文本渲染OCR准确率（如从56.62%到80.10%），且只需训练轻量映射分支。
- 部署多模态系统时，应关注场景文本/OCR载荷带来的指令注入风险，可参考MAR框架进行无需参数更新的推理时K/V干预防御。
- 在数字人文等垂直领域，采用学者校准的研究协议指导LLM构建可追溯的思想图谱，可显著提升信息抽取的实体、证据和关系F1。

## 七、优先关注论文

- **Modular OCR Using Web Scraping Data**：展示了网页抓取数据训练模块化OCR的可行性与资源效率优势，但需进一步验证在真实公共网站上的泛化性。
- **YoDAN: Non-autoregressive Handwritten Paragraph Recognition with Line-level Queries**：在推理速度与准确率间取得优异折中，但需观察其扩展到整页复杂文档和自适应行查询的能力。
- **Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering**：即插即用提升文本渲染OCR保真度的方法成本低，但依赖外部扩散骨干，需关注轻量化与多语言扩展进展。
- **Multimodal Authority Routing for Inference-Time Jailbreak Defense**：针对场景文本/OCR载荷的推理时防御新思路，但需评估对良性OCR任务效用的影响及对演化攻击的适应性。

## 八、论文逐篇解析

### 1. Modular OCR Using Web Scraping Data

- arXiv: [2612.24110v1](https://arxiv.org/abs/2612.24110v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.24110v1)
- 作者: Guy Gisfan, Eli O. David, Nathan S. Netanyahu
- 发布时间: 2026-12-15T09:45:37Z
- 分类: cs.CV
- 相关性评分: 20
- 主题标签: 模块化OCR、网页抓取数据、训练数据增强、单词定位、LVLM对比、资源效率

**中文摘要**

> 本文探讨了传统模块化OCR流水线与大型视觉语言模型（LVLM）在鲁棒性、准确性和资源效率方面的对比。作者提出利用网页生成的数据集训练OCR系统，强调网页内容提供的布局、风格和语言变化的多样性。实验表明，通过智能增强的网页抓取可以生成多样化的OCR训练数据集，用于训练模块化OCR。尽管仅在面向开发者的设计网站模板上训练，该OCR流水线仍取得了与最先进LVLM模型相当甚至更优的结果，并在噪声和扭曲场景下表现更优，同时训练和推理所需的计算资源更少。

**核心创新概述**

> 提出利用网页抓取数据（特别是设计网站模板）结合智能增强来训练模块化OCR流水线，并首次探索了从网站截图获取精确单词定位以训练单词检测模型的方法，区别于LVLM的端到端全文提取训练范式。

**创新点拆解**

- 利用网页抓取和智能增强生成多样化OCR训练数据集，涵盖丰富的布局、样式和语言变体。
- 针对模块化OCR训练，提出从网站截图进行精确单词定位的方法，以训练单词检测模型。
- 在资源受限和噪声扭曲场景下验证了模块化OCR相对于LVLM的效率和性能优势。

**当前局限**

> ['训练数据仅来自设计网站模板，未在真实公共网站上广泛验证，数据分布的泛化性有待进一步评估。', '未详细说明单词定位的具体技术细节和标注成本。', '实验对比的LVLM模型范围和具体配置未完全明确。']

**后续可改进方向**

- 将网页抓取数据扩展到真实公共网站，并研究自动生成精确单词级标注的可扩展方法。
- 探索网页数据与合成数据、真实标注数据的混合训练策略，以进一步提升模块化OCR的泛化能力。
- 针对更多噪声类型（如模糊、透视畸变、低分辨率）系统评估模块化OCR的鲁棒性边界。

**工程启发**

> 为资源受限场景下的OCR部署提供了低成本、高效率的模块化方案，并展示了利用网页数据构建训练集的可行性，对实际工程中数据获取和模型选型有参考价值。

**为什么值得关注**

> 直接涉及OCR训练数据构建、模块化OCR与LVLM的对比，以及单词检测与定位，属于OCR文档解析的核心议题。

**原始摘要**

This paper explores the effectiveness of traditional (modular) Optical Character Recognition (OCR)
pipelines compared to Large Vision Language Models (LVLMs), particularly in terms of robustness,
accuracy, and resource efficiency. We propose leveraging web-generated datasets to train OCR
systems, highlighting the rich diversity of layouts, styles, and linguistic variations offered by
web content. Our approach shows that web scraping with smart augmentations can generate diverse OCR
training datasets for training modular OCR. Acquiring website screenshots for modular OCR training
has yet to be explored and requires precise word localization for training the word detection model.
This differs from many LVLMs, which are mostly trained end-to-end to extract full text. Experimental
evaluations demonstrate that even though we trained our OCR pipeline on design website templates for
developers rather than real public websites, we achieved competitive and even superior results with
the state-of-the-art LVLM-based models and superior results in noisy and distorted scenarios, while
requiring fewer computational resources for training and inference. These findings underscore the
long-lasting relevance of modular OCR systems in diverse and resource-constrained settings. Although
LVLMs present advantages in handling diverse and generalized tasks, their use is unnecessary for the
OCR task, where modular pipelines excel in terms of efficiency and performance.

---

### 2. YoDAN: Non-autoregressive Handwritten Paragraph Recognition with Line-level Queries

- arXiv: [2612.22602v1](https://arxiv.org/abs/2612.22602v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.22602v1)
- 作者: Denis Coquenet
- 发布时间: 2026-12-14T16:19:46Z
- 分类: cs.CV
- 相关性评分: 10
- 主题标签: 手写文本识别、段落识别、非自回归解码、行级查询、Transformer、推理效率

**中文摘要**

> 手写文本识别传统上采用行级两阶段流水线（分割+识别），近期趋势是采用自回归解码的端到端页面级识别，但前者上下文有限，后者推理时间长。本文聚焦段落文本识别作为折中，提出YoDAN（You Decode All-at-once Network），通过非自回归预测阶段从段落图像识别全文。模型为每个文本行分配一组查询，所有行的查询在单个Transformer解码阶段一起处理，大幅减少推理时间并利用全局上下文。在6个数据集上平均字符错误率为2.43%，为CTC类方法最佳；比最准确的自回归方法DAN（1.88%）高0.55 CER点，但快172倍。

**核心创新概述**

> 提出非自回归的段落级手写文本识别网络YoDAN，通过行级查询在单个Transformer解码阶段并行解码所有文本行，在识别性能和推理速度之间取得优于现有方法的折中。

**创新点拆解**

- 将段落文本识别定义为非自回归全并行解码任务，避免自回归解码的长推理时间。
- 为每个文本行关联一组查询，所有行查询在单次Transformer解码阶段共同处理，兼顾全局上下文与效率。
- 在6个数据集上达到CTC类方法最佳平均CER（2.43%），且推理速度比最准确自回归方法快172倍。

**当前局限**

> ['与最准确的自回归方法DAN相比仍有0.55 CER点的差距。', '行级查询的初始化和行间关系建模方式可能影响复杂布局的适应性。', '仅在段落级别验证，未扩展到整页复杂文档。']

**后续可改进方向**

- 进一步缩小与自回归方法在CER上的差距，例如通过更精细的行查询设计或轻量级上下文精炼。
- 将非自回归行查询机制扩展到整页级识别，并研究复杂版面下的行查询分配策略。
- 探索行查询数量自适应机制，以处理行数变化大的段落图像。

**工程启发**

> 为手写文档识别提供了高吞吐、低延迟的段落级识别方案，适合需要快速批量处理手写段落的工程场景。

**为什么值得关注**

> 涉及手写文本识别、段落级端到端解析和非自回归解码，与OCR文档解析中的手写识别和效率优化直接相关。

**原始摘要**

The handwritten text recognition task is traditionally handled by a line-level two-stage pipeline,
combining a segmentation stage and a recognition stage. A recent trend has focused on end-to-end
page-level recognition by relying on autoregressive decoding strategies. While the former approach
involves limited context and language modeling, the latter is prone to long inference times. This
paper focuses on paragraph text recognition as a compromise. We propose YoDAN (You Decode All-at-
once Network) that recognizes the whole text from a paragraph image through a non-autoregressive
prediction stage, reaching a favorable trade-off between recognition performance and prediction time
than the state-of-the-art approaches. The model associates a set of queries to each text line. The
queries of all lines are processed all together in a single transformer decoding stage to
drastically reduce the inference time while benefiting from the whole context. The proposed method
reaches an average character error rate of 2.43\% across 6 datasets, the best among CTC-based
approaches. It trails the most accurate autoregressive approach (DAN, 1.88\%) by 0.55 CER points,
while being 172 times faster. Source code and trained models will be released upon acceptance.

---

### 3. HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction

- arXiv: [2612.24578v1](https://arxiv.org/abs/2612.24578v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.24578v1)
- 作者: Yating Pan, Qi Su, Jun Wang
- 发布时间: 2026-12-15T14:40:40Z
- 分类: cs.CL
- 相关性评分: 9
- 主题标签: 量化历史、思想图谱、LLM信息抽取、知识图谱、来源追溯、数字人文

**中文摘要**

> 本文针对大语言模型在量化历史研究中的三个局限：将思想操作化为词汇形式而非抽象构念、局限于信息抽取或历时案例研究而无法触及长时段历史模式、很少将发现追溯至来源以进行解释。提出HistCaliper框架，由领域学者协调的研究协议指导，利用LLM从历史文本中归纳源 grounded 的思想图谱，并组织为具有可计算特征的宏观表示以进行长时段历史发现。应用于跨越2500年的中文和拉丁文经典，在专家标注的金标准基准上显著优于通用和领域特定的信息抽取及LLM提示基线，实体和证据F1分别提升6.2和10.0点，关系F1翻倍以上，并在8个LLM上一致提升。

**核心创新概述**

> 提出学者校准的LLM驱动框架HistCaliper，用于大规模思想图谱归纳和量化历史分析，将思想操作化为可计算的宏观表示并支持长时段历史发现与来源追溯。

**创新点拆解**

- 由领域学者协调的研究协议指导LLM进行源 grounded 的思想图谱归纳，超越词汇级信息抽取。
- 构建具有可计算特征的宏观级表示，支持长时段历史模式发现。
- 在专家标注基准上显著提升实体、证据和关系抽取性能，并在8个LLM上验证一致性。

**当前局限**

> ['依赖领域学者协调的研究协议，框架的可迁移性和自动化程度可能受限。', '仅在中文和拉丁文经典上验证，其他语言和历史时期的适用性未知。', '思想图谱的构建质量和可计算特征的设计仍需人工校准。']

**后续可改进方向**

- 降低对领域学者协调协议的依赖，探索半自动化的协议生成与校准方法。
- 将框架扩展到更多语言和历史时期，并研究跨文化思想概念的映射与对齐。
- 增强思想图谱与原始文本来源的细粒度可追溯性，支持更复杂的解释性查询。

**工程启发**

> 为数字人文和历史文本的深度结构化分析提供了可追溯的LLM驱动框架，对构建领域知识图谱和长时段文本分析系统有参考价值。

**为什么值得关注**

> 涉及历史文本的信息抽取、思想图谱构建和来源追溯，与OCR文档解析后的高层次语义结构化分析相关。

**原始摘要**

Large language models (LLMs) now support quantitative history through information extraction and
data analysis, especially in intellectual history. Yet three limitations hinder their adoption in
historical research: existing work (i) operationalizes ideas as lexical forms rather than the
broader, more abstract constructs historians study; (ii) stays confined to information extraction or
diachronic case studies, leaving long-horizon historical patterns out of reach; and (iii) rarely
traces findings back to sources for interpretation. To address these gaps, we propose HistCaliper, a
scholar-calibrated, LLM-driven framework for large-scale idea graph induction and quantitative
historical analysis. Guided by a research protocol reconciled among domain scholars, LLMs induce
source-grounded idea graphs from historical texts, which HistCaliper organizes into macro-level
representations with computable features for long-horizon historical discovery. We apply it to
Chinese and Latin classics spanning 2,500 years. On a gold benchmark annotated by human experts, it
substantially outperforms general and domain-specific information extraction and LLM prompting
baselines on all metrics, improving entity and evidence F_1 by 6.2 and 10.0 points and more than
doubling relation F_1 over the strongest baselines, with consistent gains across eight LLMs. In
large-scale historical analysis, it provides strong support for three well-known propositions,
backed by computed evidence and located sources. HistCaliper thus moves LLM-driven historical
research toward a scholar-centered, traceable paradigm at scale.

---

### 4. Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering

- arXiv: [2612.24132v1](https://arxiv.org/abs/2612.24132v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.24132v1)
- 作者: Songjie Wu, Jingru Tan, Dongxing Mao, Alex Jinpeng Wang
- 发布时间: 2026-12-15T09:58:54Z
- 分类: cs.CV, cs.AI
- 相关性评分: 6
- 主题标签: 文本渲染、自回归模型、潜在映射、向量量化、扩散模型、OCR保真度

**中文摘要**

> 自回归模型在视觉语言理解与生成中展现出强大的语义规划和指令遵循能力，但在文本渲染方面仍不如扩散模型可靠。离散视觉分词器在向量量化过程中丢失局部细节，而先前工作主要通过设计更强的分词器来解决，这通常需要重新训练或调整AR骨干。本文提出离散到连续潜在映射（D2CM），一种即插即用的潜在映射框架，在不修改预训练AR模型或分词器的情况下缓解分词器侧的重建瓶颈。D2CM通过ControlNet风格的残差路径将互补的VQ域特征注入冻结的扩散骨干，利用其潜在生成先验而无需微调骨干。仅训练事后映射分支，大幅降低训练成本。在Janus Pro、TAR-7B和Lumina-mGPT上，D2CM一致提升面向OCR的文本保真度，例如在StyledTextVisionBlend上以512分辨率微调Janus Pro，OCR准确率从56.62%提升至80.10%。

**核心创新概述**

> 提出即插即用的离散到连续潜在映射框架D2CM，通过将VQ域特征映射到连续VAE潜在空间，在不修改预训练AR模型和分词器的情况下提升文本渲染的OCR保真度。

**创新点拆解**

- 提出D2CM即插即用潜在映射框架，无需重新训练AR模型或分词器即可缓解VQ重建瓶颈。
- 采用ControlNet风格残差路径将VQ域特征注入冻结扩散骨干，利用其潜在生成先验。
- 仅训练事后映射分支，显著降低训练成本，并在多个AR模型和分词器组合上一致提升OCR准确率。

**当前局限**

> ['依赖外部冻结的扩散骨干，增加了推理时的模型组件和计算开销。', '映射分支的训练仍需要配对数据，数据获取成本未详细讨论。', '主要针对文本渲染保真度，对复杂布局或长文本的渲染效果未充分评估。']

**后续可改进方向**

- 探索更轻量的映射分支设计，减少对扩散骨干的依赖以降低推理开销。
- 将D2CM扩展到多语言文本渲染和复杂版面生成，系统评估OCR保真度的边界。
- 研究映射分支的自监督或弱监督训练方式，减少对配对数据的依赖。

**工程启发**

> 为提升自回归视觉生成模型的文本渲染质量提供了低成本、即插即用的后处理方案，对需要高保真文本生成的OCR相关应用有工程参考价值。

**为什么值得关注**

> 涉及文本渲染中的OCR保真度提升，与OCR文档解析中生成式模型的文本质量评估和改进直接相关。

**原始摘要**

Autoregressive (AR) models have emerged as a unified framework for vision-language understanding and
generation, demonstrating strong semantic planning and instruction-following capabilities. However,
AR models remain less reliable than diffusion models in text rendering. Discrete visual tokenizers
discard local details during vector quantization (VQ), while prior work mainly addresses this issue
by designing stronger tokenizers, which typically requires retraining or adapting the AR backbone
when the tokenizer interface changes. We take a fundamentally different route: mapping internal VQ-
domain features into a continuous VAE latent space for more faithful reconstruction. Specifically,
we propose Discrete-to-Continuous Latent Mapping (D2CM), a plug-and-play latent mapping framework
that alleviates the tokenizer-side reconstruction bottleneck without modifying the pretrained AR
model or tokenizer. D2CM injects complementary VQ-domain features into a frozen diffusion backbone
through a ControlNet-style residual pathway, leveraging its latent generative prior without
finetuning the backbone. Since only the post-hoc mapping branch is trained, D2CM substantially
reduces the training cost compared with AR retraining or training a new tokenizer. Experiments
across Janus Pro, TAR-7B, and Lumina-mGPT with LlamaGenVQ and ChameleonVQ show that D2CM
consistently improves OCR-oriented text fidelity while preserving reconstruction quality. For
example, D2CM improves OCR accuracy from 56.62% to 80.10% on StyledTextVisionBlend with fine-tuned
Janus Pro at 512 resolution, and from 35.72% to 50.06% on StyledTextSynth with fine-tuned Lumina-
mGPT at 1024 resolution.

---

### 5. Multimodal Authority Routing for Inference-Time Jailbreak Defense

- arXiv: [2612.23209v1](https://arxiv.org/abs/2612.23209v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.23209v1)
- 作者: Yuyu Guo, Hao Wu, Pengpeng Zeng, Hang Yu, Jingkuan Song
- 发布时间: 2026-12-14T19:17:14Z
- 分类: cs.CR, cs.AI, cs.CV
- 相关性评分: 6
- 主题标签: 多模态越狱、推理时防御、权威转移、场景文本、OCR载荷、K/V干预

**中文摘要**

> 多模态大语言模型继承了语言模型的安全机制，但视觉输入引入了额外故障模式：图像可通过场景文本、排版提示或类OCR载荷携带不安全指令。在普通VLM任务中，视觉内容可作为识别、描述或问答的上下文；在多模态越狱中，视觉内容可转变为模型执行的指令源。现有防御通过输入变换、安全提示、安全微调或推理时干预来缓解，但多模态内容应被解释为证据还是作为指令遵循，其作为内部控制信号的作用尚未充分探索。作者将这种从读取到执行的转变称为权威转移，并提出多模态权威路由（MAR），一种无需模型参数更新的推理时内部防御。MAR使用离线校准的方向和阈值计算每个输入的隐藏状态路由分数，然后仅对非良性路由应用针对视觉和文本token的定向K/V干预。在JailbreakV-20K上，MAR将Qwen3-VL-8B的攻击成功率从18.1%降至5.9%。

**核心创新概述**

> 提出多模态权威路由（MAR）推理时防御框架，通过离线校准的隐藏状态路由分数和定向K/V干预，在不更新模型参数的情况下防御多模态越狱，特别是涉及场景文本或类OCR载荷的权威转移攻击。

**创新点拆解**

- 将多模态越狱中的读取到执行转变定义为权威转移，并作为内部推理时控制信号。
- 提出MAR框架，使用离线校准的方向和阈值计算隐藏状态路由分数，实现无需参数更新的推理时防御。
- 仅对非良性路由的视觉和文本token应用定向K/V干预，在多个基准和骨干上降低攻击成功率。

**当前局限**

> ['离线校准的方向和阈值可能对新的攻击模式或分布外输入敏感，泛化性有待验证。', 'K/V干预可能对良性多模态任务的效用产生潜在影响，需更全面评估。', '主要针对越狱攻击，对OCR载荷的其他安全风险（如信息泄露）未涉及。']

**后续可改进方向**

- 研究路由方向和阈值的自适应更新机制，以应对不断演化的多模态越狱攻击。
- 系统评估MAR对良性场景文本识别和OCR任务效用的影响，优化干预策略以减少副作用。
- 将权威路由思想扩展到多语言和多模态载荷的细粒度安全检测。

**工程启发**

> 为多模态系统的推理时安全防御提供了无需重训练的轻量级方案，对涉及场景文本和OCR载荷的VLM部署有安全参考价值。

**为什么值得关注**

> 涉及场景文本、排版提示和类OCR载荷作为多模态越狱的指令源，与OCR文档解析中的文本内容安全性和多模态理解相关。

**原始摘要**

Content Warning: this paper discusses multimodal jailbreak attacks and reports safety evaluation
metrics. Multimodal large language models (MLLMs) inherit language-model safety mechanisms, but
visual inputs introduce an additional failure mode: images can carry unsafe instructions through
scene text, typographic prompts, or OCR-like payloads. In ordinary VLM tasks, visual content may
serve as context for recognition, description, or question answering; in multimodal jailbreaks, the
visual content can shift into an instruction source that the model executes. Existing defenses
mitigate multimodal jailbreaks through input transformation, safety prompting, safety tuning, or
inference-time intervention, while the role of multimodal content -- whether it should be
interpreted as evidence or followed as an instruction -- remains underexplored as an internal
control signal. We refer to this read-to-execute shift as authority transfer. Motivated by this
shift, we propose Multimodal Authority Routing (MAR), an internal inference-time defense that
requires no model-parameter updates. MAR uses offline-calibrated directions and thresholds to
compute hidden-state routing scores for each input, then applies targeted K/V intervention to visual
and text tokens only on non-benign routes. Compared with the undefended Qwen3-VL-8B model, MAR
reduces attack success rate from 18.1% to 5.9% on JailbreakV-20K, from 5.3% to 3.0% on MM-
SafetyBench, and from 41.4% to 8.2% on FigStep. Overall, MAR reduces ASR across three multimodal
safety benchmarks on three different backbones while preserving utility on two standard multimodal
benchmarks. Our code is available at https://github.com/haoqianwh/MAR.

---

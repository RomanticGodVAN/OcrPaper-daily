# OCR / 文档解析研究日报（2026-12-25）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-25 07:39:00`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日论文覆盖三类方向：中小规模视觉语言模型在泰语文档/手写OCR上的微调与强化学习、历史手写文本识别的细粒度评估数据集、以及面向多轮查询的视觉KV缓存压缩。最实用的工程信号是：Inthanon OCR以0.85B模型在ThaiOCRBench上取得69.02（领先2B Typhoon OCR约6分），但页面解析和通用基准未明显增益，说明基准对齐训练有效但泛化有限；Augsburger Zechzettel显示域外CER可从0.0669升至0.2711，历史手写仍有显著域偏移；BatonKV在仅保留25%视觉KV组时达到全KV性能的99%以上，为长文档多轮OCR推理的显存与吞吐优化提供可落地路径。

## 二、今日趋势判断

第一，OCR专用小模型通过基准风格数据与轻量强化学习提升特定语种表现，但存在基准过拟合与奖励误用风险；第二，评估从聚合CER转向置信度校准与元数据条件化误差分析，强调模型在难读行、非标准语言和人名地名片段上的失败模式；第三，视觉语言模型的服务化推理开始关注KV缓存压缩，静态组选择与离线探针成为降低多轮文档查询成本的手段。

## 三、今日论文概览

1. **Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model** | 标签：OCR、泰语文档识别、手写识别、视觉语言模型、强化学习、基准评估
2. **The Augsburger Zechzettel Dataset: Evaluating Handwritten Text Recognition Beyond Error Rates** | 标签：手写文本识别、历史文档、数据集、TrOCR、置信度评估、字符错误率
3. **BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models** | 标签：视觉语言模型、KV缓存压缩、多轮查询、OCR、分组查询注意力、高效推理
4. **eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals** | 标签：临床文本、数据集、去标识化、自然语言处理、信息抽取、跨机构泛化

## 四、今天 OCR / 文档解析论文里的主要创新点

- 以中等规模视觉语言模型结合公开、合成与私有数据微调，面向特定语种OCR任务。
- 采用小规模多轮强化学习优化关键信息抽取任务，但奖励设计需防虚假结构化输出。
- 构建带手写风格与语言特征标注的细粒度评估数据集，超越单一CER指标。
- 利用GQA头维度的静态视觉KV组选择，在零在线开销下压缩多轮查询缓存。
- 将置信度与错误率按元数据切片分析，用于定位领域外失败模式。

## 五、后续 OCR 领域值得推进的改进方向

- 为泰语等低资源语种设计不依赖单一基准风格的训练数据混合与奖励函数，并在页面解析、表格一致性上单独设验证集。
- 在Augsburger Zechzettel类历史手写数据上评估视觉语言模型OCR与TrOCR的置信度校准，建立按手写风格、非标准语言、人名地名分片的误差报告。
- 将BatonKV的静态KV组选择扩展到超长文档OCR与多页问答，验证在15%以下组保留率时对表格、公式和手写区域的召回损失。
- 针对强化学习OCR训练加入结构化输出合法性约束，显式惩罚无表格处生成表格等奖励误用行为。
- 建立跨语种、跨机构的OCR/HTR泛化基准，把域外CER、置信度一致性与页面解析指标分开报告，减少基准过拟合。
- 探索历史文档与临床笔记等私有/敏感语料的去标识化与OCR联合流程，并在开放许可下提供可复现评估子集。

## 六、工程落地启发

- Inthanon OCR的ThaiOCRBench提升主要来自关键信息任务和基准风格训练，若用于真实页面解析应额外校验表格与布局输出，不能直接外推通用OCR增益。
- 历史手写HTR部署前应按手写风格和语言特征切片监控CER与置信度，域外CER 0.27提示需要人工复核阈值。
- BatonKV可在多轮文档查询中将视觉KV压缩到约25%组并保持接近全KV准确率，适合作为视觉语言模型OCR服务的显存优化候选，但需在目标模型和查询分布上复验。
- 强化学习OCR训练必须审计奖励函数，避免出现无表格生成表格等系统性幻觉。
- 开放临床文本与历史手写数据集的工程价值在于评估与适配，使用前仍需处理残余隐私风险和机构间记录差异。

## 七、优先关注论文

- **Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model**：0.85B模型在泰语OCR基准领先，但页面解析无显著增益且存在强化学习奖励缺陷，需关注后续奖励修正与跨基准泛化。
- **The Augsburger Zechzettel Dataset: Evaluating Handwritten Text Recognition Beyond Error Rates**：提供带风格与语言特征标注的历史手写评估集，域外CER升至0.2711，适合作为HTR置信度校准和失败模式诊断的基准。
- **BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models**：25%视觉KV组保留即可接近全KV性能，对长文档多轮OCR推理的显存和吞吐优化有直接工程价值，需关注跨架构与生产延迟验证。
- **eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals**：930万条意大利急诊临床笔记以CC-BY 4.0开放，可作为临床文本OCR后处理与信息抽取的大规模适配资源，但需关注去标识化残余风险。

## 八、论文逐篇解析

### 1. Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model

- arXiv: [2612.39360v1](https://arxiv.org/abs/2612.39360v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.39360v1)
- 作者: Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon, Phatthanasak Kraiduang, Kritpawit Soongswang, Narabodee Rodjananant, Phasin Petluechai, Saksorn Ruangtanusak
- 发布时间: 2026-12-23T15:36:44Z
- 分类: cs.CL, cs.CV
- 相关性评分: 25
- 主题标签: OCR、泰语文档识别、手写识别、视觉语言模型、强化学习、基准评估

**中文摘要**

> 本文介绍了Inthanon OCR，一个拥有8.53亿参数的视觉语言模型，用于识别泰语文档、手写体及页面标记区域。该模型基于开源解析器OvisOCR3微调，使用了公开、合成和私立学校数据，并进行了三轮小规模强化学习训练。在ThaiOCRBench上，当所有系统的小图像均被放大时，Inthanon OCR得分为69.02，优于OvisOCR3的49.85和参数量为其2.6倍的Typhoon OCR 2 2B的63.00。领先Typhoon 6.03分（95%置信区间4.74至7.29），在HTML表格布局一致时领先4.84分（3.62至6.05）。约一半的领先优势来自两个关键信息任务，其训练问题模仿了基准测试风格。在页面解析方面，未发现相对于基础模型的明显增益。在MDPBench的泰语页面上得分为86.5（OvisOCR3为85.9），在SEA-DocBench的泰语页面上错误率为0.086（OvisOCR3为0.083），差异均不显著。在OmniDocBench上得分为95.54，低于OvisOCR3的96.04；在olmOCR-bench上得分为83.2，低于OvisOCR3的83.8和Typhoon的84.8。在MDPBench、OmniDocBench和SEA-DocBench上领先于Typhoon，但在MDPBench的泰语页面上领先不显著。最终模型未达到自设测试页面的一个限制，作为例外保留。文中报告了训练中的有效与有害因素，包括一个教会模型在无表格处生成表格的奖励。ThaiOCRBench指导了整个开发过程。

**核心创新概述**

> 针对泰语文档与手写识别，构建了8.53亿参数的视觉语言模型，结合公开、合成与私有数据微调及强化学习训练，并在多个泰语OCR基准上取得领先表现。

**创新点拆解**

- 基于OvisOCR3的视觉语言模型微调，融合公开、合成与私立学校数据
- 采用三轮小规模强化学习训练范式
- 针对ThaiOCRBench风格设计训练问题，提升关键信息任务表现
- 支持泰语文档、手写体及页面标记区域的统一识别

**当前局限**

> ['在页面解析任务上未显著优于基础模型OvisOCR3', '在OmniDocBench和olmOCR-bench上得分低于OvisOCR3或Typhoon', '在MDPBench泰语页面上领先Typhoon不显著', '强化学习奖励设计存在缺陷，导致模型在无表格处生成表格', '评估受ThaiOCRBench指导，可能存在基准过拟合风险']

**后续可改进方向**

- 改进强化学习奖励设计，避免虚假表格生成等错误行为
- 增强页面解析能力，缩小与基础模型在OmniDocBench等基准上的差距
- 在更多样化的泰语数据集上验证泛化性，减少对特定基准的依赖
- 探索更有效的训练数据混合策略，平衡合成数据与真实数据

**工程启发**

> 为泰语文档与手写识别提供了可用的中等规模视觉语言模型方案，在泰语OCR基准上表现领先，对泰语场景的文档数字化具有应用价值。

**为什么值得关注**

> 该论文聚焦泰语文档与手写OCR，涉及视觉语言模型微调与强化学习训练，与OCR研究直接相关，且提供了训练经验与基准评估。

**原始摘要**

We describe Inthanon OCR, a vision-language model with 853M parameters that reads Thai documents,
Thai handwriting and marked regions of a page. It is the open parser OvisOCR3, fine-tuned on public,
synthetic and private school data and then trained with three small rounds of reinforcement
learning. On ThaiOCRBench, with small images enlarged for all systems, it scores 69.02, against
49.85 for OvisOCR3 and 63.00 for Typhoon OCR 2 2B, which has 2.6 times as many parameters. The lead
over Typhoon is 6.03 points (95% confidence interval 4.74 to 7.29), or 4.84 (3.62 to 6.05) when the
HTML tables of both have the same line layout. About half of the 6.03 points comes from two key
information tasks for which we wrote training questions in the style of the benchmark. In page
parsing we find no clear gain over the base model. On the Thai pages of MDPBench Inthanon OCR scores
86.5 and OvisOCR3 85.9, and on the Thai pages of SEA-DocBench the errors are 0.086 and 0.083;
neither difference is significant. On OmniDocBench it scores 95.54, below the 96.04 of OvisOCR3, and
on olmOCR-bench 83.2, below OvisOCR3 (83.8) and Typhoon (84.8). It is ahead of Typhoon on MDPBench,
OmniDocBench and SEA-DocBench, but on the Thai pages of MDPBench alone that lead is not significant.
The final model missed one of the limits we had set on our own test pages. We kept it as an
exception, decided before we knew its public scores. We report what helped and what did harm in
training, including a reward that taught the model to write tables where there are none.
ThaiOCRBench guided the whole development, so its scores are development results and not results on
an unseen test.

---

### 2. The Augsburger Zechzettel Dataset: Evaluating Handwritten Text Recognition Beyond Error Rates

- arXiv: [2612.38585v1](https://arxiv.org/abs/2612.38585v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.38585v1)
- 作者: Fabio Mariani, Helmut Graser, B. Ann Tlusty, Annemarie Friedrich
- 发布时间: 2026-12-23T08:37:32Z
- 分类: cs.CV, cs.CL
- 相关性评分: 20
- 主题标签: 手写文本识别、历史文档、数据集、TrOCR、置信度评估、字符错误率

**中文摘要**

> 本文介绍了Augsburger Zechzettel数据集，包含471幅人工审阅的16世纪文档图像和3259行对齐文本，用于手写文本识别（HTR）评估。该数据集通过人机协同工作流构建，结合专家转写与手写风格及语言特征分类体系。研究者在现有转写历史德语手稿上微调了TrOCR模型，并对字符错误率（CER）和模型置信度进行了深入评估。结果显示，该异构数据集极具挑战性：语料级CER从域内参考测试集的0.0669上升至Zechzettel数据的0.2711。行级置信度与观察到的字符准确率总体一致，但CER和置信度随数据集元数据特征而变化。被描述为难以阅读的行表现出更高的错误率和更低的置信度，而非标准语言形式及与人名、地名相关的片段则表现出较低的置信度，尽管其观察到的平均错误率相似或更低。

**核心创新概述**

> 构建了包含手写风格与语言特征标注的16世纪德语历史文档数据集，并超越聚合错误率，深入评估HTR模型在不同特征下的错误与置信度变化。

**创新点拆解**

- 发布包含471幅图像和3259行对齐文本的Augsburger Zechzettel数据集
- 构建手写风格与语言特征分类体系，支持细粒度误差分析
- 采用人机协同工作流结合专家转写与元数据标注
- 评估模型置信度与错误率在不同特征下的关系，超越聚合CER

**当前局限**

> ['数据集规模相对有限（471幅图像）', '仅评估了TrOCR一种模型架构', '集中于16世纪德语手写文档，领域特定性强', '置信度与错误率在部分特征上不一致，需进一步校准']

**后续可改进方向**

- 扩展数据集规模并涵盖更多历史时期与语言
- 评估更多HTR模型架构（如基于视觉语言模型的OCR）在该数据集上的表现
- 研究置信度校准方法，使其更可靠地反映不同特征下的错误率
- 利用元数据特征设计自适应识别或后处理策略

**工程启发**

> 为历史手写文档识别提供了带细粒度标注的评估资源，有助于诊断模型在特定手写风格和语言特征下的失败模式，指导更鲁棒的HTR系统开发。

**为什么值得关注**

> 该论文涉及手写文本识别（HTR）的数据集构建与评估，关注错误率与置信度分析，与OCR研究中的历史文档识别和模型评估直接相关。

**原始摘要**

Purpose. Handwritten text recognition (HTR) enables large-scale access to historical manuscripts,
but recognition performance can deteriorate when models encounter handwriting styles and linguistic
patterns that differ from those seen during training. Aggregate error rates quantify recognition
performance but provide limited insight into how errors vary across such characteristics or whether
model confidence reliably reflects these differences. Methods. We introduce the Augsburger
Zechzettel ("drinking slips") Dataset, comprising 471 manually reviewed sixteenth-century document
images and 3,259 aligned text lines. Constructed through a human-in-the-loop workflow, the dataset
combines expert transcriptions with a taxonomy of handwriting styles and linguistic characteristics.
Using our new resource, we test TrOCR, a transformer-based HTR model, fine-tuned on existing
transcribed historical German manuscripts, performing an in-depth evaluation of character error rate
(CER) and model confidence. Results. Our new heterogeneous dataset is highly challenging: corpus-
level CER increases from 0.0669 on the in-domain reference test set to 0.2711 on the Zechzettel
data. Line-level confidence shows relatively close aggregate agreement with observed character
accuracy, yet CER and confidence vary across characteristics captured in the dataset's metadata.
Lines described as difficult to read exhibit higher error and lower confidence, whereas nonstandard
linguistic forms and spans associated with person and location names show lower confidence despite
similar or lower observed mean error. Conclusion. These findings show that confidence scores
extracted from TrOCR do not uniformly reflect recognition difficulty and highlight the importance of
considering historically meaningful characteristics such as writing practices and linguistic
variation when interpreting HTR confidence scores.

---

### 3. BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models

- arXiv: [2612.39449v1](https://arxiv.org/abs/2612.39449v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.39449v1)
- 作者: Xiyao Wang, Peijiang Yuan, Haoran Wang, Feng Su
- 发布时间: 2026-12-23T16:23:43Z
- 分类: cs.CV, cs.AI
- 相关性评分: 13
- 主题标签: 视觉语言模型、KV缓存压缩、多轮查询、OCR、分组查询注意力、高效推理

**中文摘要**

> 本文提出BatonKV，一种用于视觉语言模型在多轮查询中压缩视觉KV缓存的方法。BatonKV沿分组查询注意力（GQA）头维度分配视觉KV：静态二值掩码在选定的KV组上保留所有视觉位置，在其余组上保留四个均匀空间锚点，同时完整保留文本KV，且在线选择开销为零。通过24个GUI和24个文档的仅答案探针离线选择组，分析GQA组和中的softmax前（1-m）敏感性衰减，并通过softmax后插值避免该问题，还将部署二值化成本分解为连续损失加硬Top-K投影误差。在Qwen3-VL-32B-Instruct上，统一四任务未见查询后续平均中，BatonKV达到83.23（两轮参考）和83.75（一轮主实验），而全KV为83.78，仅使用25%的组（约25.5%视觉KV），优于Task-KV（+49.30 pp）、KVzip（+35.83 pp）、Ada-KV（+24.01 pp）、官方SynthDoG-1000 SparseMM（+14.71 pp）和DuoAttention-Text（+8.40 pp）。在15%组（77/512）时，BatonKV达到81.42（联合一轮82.06），超过快速零梯度变体BatonKV-AttnMass在32B上+4.75 pp，在8B上+18.01 pp（p=0.0001）。在12个掩码、80个GUI和100个严格不相交OCR对上，反事实移植预测留出15% Macro-4（r=0.901，p=0.0005）和分布外OSWorld-G（r=0.934）。在严格的每图像物理INT8字节预算下（0/350违规），将节省的缓存重新分配给更高分辨率，使32B grounding提升+28。

**核心创新概述**

> 提出一种无需在线选择的视觉KV缓存压缩方法，通过GQA头维度的静态组选择保留关键视觉信息，在多轮查询中实现高压缩率下的性能保持。

**创新点拆解**

- 沿GQA头维度进行视觉KV组选择，静态二值掩码保留选定组全位置与其余组空间锚点
- 离线选择组，零在线选择开销，完整保留文本KV
- 通过softmax后插值避免GQA组和中的敏感性衰减
- 将部署二值化成本分解为连续损失与硬Top-K投影误差
- 在严格字节预算下将节省的缓存重新分配给更高分辨率以提升grounding

**当前局限**

> ['组选择依赖离线探针，可能对未见任务或分布外查询泛化有限', '在15%组压缩率下性能仍有下降（81.42 vs 83.78）', '实验主要基于Qwen3-VL系列模型，跨架构泛化性需验证', '未在真实多轮交互延迟场景中全面评估']

**后续可改进方向**

- 探索更自适应的组选择策略，减少对离线探针的依赖
- 在更高压缩率下进一步减少性能损失
- 验证方法在不同视觉语言模型架构上的泛化性
- 结合在线轻量选择机制以应对分布外查询

**工程启发**

> 为视觉语言模型在多轮查询场景下的高效部署提供了KV缓存压缩方案，可在保持性能的同时显著降低内存占用，对OCR等文档理解应用具有工程价值。

**为什么值得关注**

> 该论文涉及视觉语言模型的视觉KV缓存压缩，并在OCR对（100个OCR对）上进行了评估，与OCR文档理解模型的高效推理相关。

**原始摘要**

Compressing a vision-language model's visual key-value (KV) cache before subsequent questions arrive
can discard fine-grained details needed in later turns. BatonKV allocates visual KV along the
grouped-query attention (GQA) head dimension: a static binary mask retains every visual position on
selected KV groups and four uniform spatial anchors on remaining groups, keeping all text KV intact
with zero online selection overhead. To select groups offline from 24 GUI and 24 document answer-
only probes, we analyze pre-softmax (1-m) sensitivity attenuation in GQA group sums, avoid it via
post-softmax interpolation, and decompose deployment binarization cost into continuous loss plus
hard Top-K projection error. On Qwen3-VL-32B-Instruct under a unified four-task unseen-query follow-
up average, BatonKV attains 83.23 (two-round reference) and 83.75 (one-round primary) versus 83.78
for Full KV at 25% groups (~25.5% visual KV), beating Task-KV (+49.30 pp), KVzip (+35.83 pp), Ada-KV
(+24.01 pp), official SynthDoG-1000 SparseMM (+14.71 pp), and DuoAttention-Text (+8.40 pp). At 15%
groups (77/512), BatonKV reaches 81.42 (82.06 joint one-round), surpassing our fast zero-gradient
variant (BatonKV-AttnMass) by +4.75 pp on 32B and +18.01 pp on 8B (p=0.0001). Across 12 masks on 80
GUI and 100 strictly disjoint OCR pairs, counterfactual transplantation predicts held-out 15%
Macro-4 (r=0.901, p=0.0005) and out-of-distribution OSWorld-G (r=0.934). Under strict per-image
physical INT8 <=-byte budgets (0/350 violations), reallocating saved cache to higher resolution
boosts 32B grounding by +28.5 pp on OSWorld-G and +50.0 pp on ScreenSpot-Pro (p=0.0001), while gains
narrow on coarse semantic benchmarks and hybrid architectures.

---

### 4. eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals

- arXiv: [2612.41323v1](https://arxiv.org/abs/2612.41323v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.41323v1)
- 作者: Pietro Ferrazzi, Martina Calderaro, Pedro Gabriel Campana, Felice Catania, Lisa Fontana, David Frontini, Giulia Ghilardi, Tiziano Labruna, Alberto Lavelli, Giovanni Nattino, Fabiola Signorini, Manuela Speranza, Roberto Zanoli, Daniela Zatelli, Guido Bertolini, Bernardo Magnini
- 发布时间: 2026-12-24T17:48:26Z
- 分类: cs.CL
- 相关性评分: 6
- 主题标签: 临床文本、数据集、去标识化、自然语言处理、信息抽取、跨机构泛化

**中文摘要**

> 本文介绍了eCREAM-medCorpus-v1.1，一个来自意大利五家医院急诊科的大规模去标识化临床笔记数据集，包含930万条自由文本临床笔记和2.936亿词。该资源以CC-BY 4.0许可证发布，旨在支持临床自然语言处理、信息抽取、语言模型适配与评估以及跨机构泛化研究。文中描述了数据生成、去标识化程序与验证以及发布格式。

**核心创新概述**

> 发布了大规模、多机构、去标识化的意大利急诊临床笔记数据集，以开放许可证提供，促进临床NLP研究。

**创新点拆解**

- 构建包含930万条笔记、2.936亿词的大规模临床文本数据集
- 数据来自五家意大利医院急诊科，具有多机构来源
- 采用去标识化程序并进行验证，以CC-BY 4.0开放许可发布
- 支持临床NLP、信息抽取和跨机构泛化研究

**当前局限**

> ['仅涵盖意大利语急诊科临床笔记，语言和领域特定', '去标识化可能仍存在残余隐私风险', '未提供下游NLP任务的基准评估结果', '数据质量与标注一致性依赖各医院记录实践']

**后续可改进方向**

- 扩展至更多语言和临床科室的数据集
- 建立去标识化效果的量化评估与隐私审计方法
- 提供下游临床NLP任务的基准评测以促进可比研究
- 探索跨机构数据异构性对模型泛化的影响

**工程启发**

> 为临床自然语言处理提供了大规模开放数据资源，可用于语言模型适配、信息抽取和跨机构泛化研究，对医疗文本处理工程具有支撑价值。

**为什么值得关注**

> 该论文涉及大规模临床文本数据集，与OCR文档解析中的文本信息抽取和语言模型评估相关，但非直接OCR技术。

**原始摘要**

While clinical notes serve as a backbone for several research fields, access to large-scale real-
world clinical text remains limited by privacy, governance, and data-quality challenges. We present
eCREAM-medCorpus-v1.1, a large-scale dataset of de-identified emergency department clinical notes
collected from five Italia hospitals, composed by 9.3 million free-text clinical notes and 293.6
million words. The resource is released1 under a Creative Common Attribution licence (CC-BY 4.0),
and it is intended to support clinical natural language processing, information extraction, language
model adaptation and evaluation, and research on cross-institutional generalisation. We describe the
data-generation, the de-identification procedures and validation, and the release format.

---

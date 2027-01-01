# OCR / 文档解析研究日报（2027-01-01）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2027-01-01 08:11:11`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日四篇论文分别覆盖金融文档可靠解析与证据锚定、VLM版面表征可解释性、低资源历史手写OCR合成数据控制实验、以及结构化输出的模式感知投机解码。共同信号是：文档解析正从单一识别精度走向“解析—证据—计算”可审计链路，同时推理效率优化开始针对结构化输出中的确定性部分做专门设计；但多篇工作仍缺少字段级误差、误引用率、收敛成本与跨模型泛化的系统报告，工程落地需补齐评测与成本曲线。

## 二、今日趋势判断

趋势上，金融等高价值文档场景强调解析结果与源文档位置、计算步骤的可追溯对齐，并尝试用离线评估与在线解析器递归迭代提升可靠性；模型内部版面表征研究开始区分几何与逻辑版面的分层可解码性，为结构约束注入和错误诊断提供依据；合成数据研究从“是否有效”转向“在什么标注预算与划分条件下有效”，并暴露随机行级划分的数据泄漏风险；推理加速从通用投机解码细化到结构化生成中模式固定部分零成本验证，直接面向OCR后处理与信息抽取JSON输出。

## 三、今日论文概览

1. **FinixDoc 2.0: Reliable Parsing and Evidence-Grounded Understanding of Financial Documents** | 标签：文档解析、金融文档、OCR、证据对齐、投机解码、自我改进训练、可审计性、智能体框架
2. **SLIDE: Semantic Layout Information Decodability and Evolution in Vision-Language Models for Document Understanding** | 标签：文档理解、版面分析、视觉语言模型、可解释性、线性探测、稀疏自编码器、表征分析
3. **When Does Synthetic Calligraphy Help? A Controlled Study of Transfer to Historical Arabic Text Recognition** | 标签：OCR、历史手写文本识别、阿拉伯语、合成数据、数据增强、基准评测、数据泄漏审计、低资源学习
4. **DChord: Schema-Aware Speculative Decoding for Structured Generation** | 标签：投机解码、结构化生成、推理加速、信息抽取、OCR后处理、并发服务、状态机

## 四、今天 OCR / 文档解析论文里的主要创新点

- 多篇工作把文档解析与下游证据引用、计算校验或结构化输出串联，强调端到端可审计而非孤立OCR指标。
- 针对文档与结构化输出中的重复、固定模式部分做专门优化，包括重复生成后训练、模式状态机注入与确定性验证。
- 用严格对照、分层探测或递归闭环来刻画方法有效边界，而非只报告单一平均指标。
- 关注小模型与推理加速组合，在精度、时延和部署成本之间做面向在线服务的权衡。

## 五、后续 OCR 领域值得推进的改进方向

- 在金融OCR解析中引入字段级置信度、金额/条款编号数值一致性校验与误引用率指标，形成可复现的解析可靠性评测。
- 把证据对齐与引用校验前移到识别和版面分析阶段，联合优化文本识别、单元格/段落定位与计算步骤。
- 将模式感知投机解码与文档解析模型的字段化JSON输出联合验证，报告嵌套表格、长字段值和动态schema下的接受率与吞吐。
- 系统量化递归自我改进的样本选择策略、token成本、收敛稳定性与精度收益曲线，并与普通迭代微调做等预算比较。
- 在DocLayNet/PubLayNet之外扩展到扫描退化、多语言和表格阅读顺序任务，验证VLM版面表征分层规律并建立激活干预到解析性能的因果评测。
- 在历史手写OCR和低资源场景中默认执行重复审计与按来源分组划分，并给出标注量、真实行比例、风格配比与合成数据增益的条件表。
- 针对长文档、跨页表格和低质量扫描件建立分层基准，报告字符错误率、字段级准确率、重复率、去重后覆盖率和端到端问答正确率。

## 六、工程落地启发

- 金融文档流水线应先保证解析输出可定位到源页坐标，再接入引用校验和计算核对，避免仅靠最终答案后验审核。
- 低资源OCR在标注不足时可优先尝试合成书法数据，但全量真实数据场景应使用真实数据精调并设置等量增强对照，避免把数据扩充收益误判为合成收益。
- OCR评测划分必须按文档来源分组并做重复样本审计，否则随机行级划分可能高估模型与合成数据收益。
- 固定schema的信息抽取和OCR结构化输出适合采用模式感知投机解码，工程上需评估状态机维护成本及动态schema下的收益衰减。
- 0.8B级解析模型配合投机解码可作为低成本批量处理候选，但上线前需补充字符错误率、字段级准确率和引用错误率的分层报告。
- 可解释性研究提示版面几何信息在视觉编码器早期可解码、逻辑信息多在语言模型中间层达峰，可在中间层加入版面约束做错误诊断，但需以任务性能验证实际收益。

## 七、优先关注论文

- **FinixDoc 2.0: Reliable Parsing and Evidence-Grounded Understanding of Financial Documents**：直接面向金融文档可审计解析，但摘要缺少字符错误率、字段级准确率和误引用率，需等待完整实验与递归自我改进成本数据。
- **DChord: Schema-Aware Speculative Decoding for Structured Generation**：与OCR后处理和信息抽取JSON输出高度相关，吞吐提升明显，但强依赖固定schema，需观察动态schema与长字段值下的接受率。
- **When Does Synthetic Calligraphy Help? A Controlled Study of Transfer to Historical Arabic Text Recognition**：提供合成数据增益条件和数据泄漏审计方法，工程评测价值高，但仅覆盖两个识别器和阿拉伯语手写，需跨架构与文字系统复现。
- **SLIDE: Semantic Layout Information Decodability and Evolution in Vision-Language Models for Document Understanding**：为版面表征与可解释性提供分层探测工具，但尚未证明激活干预能转化为OCR或文档问答性能提升。

## 八、论文逐篇解析

### 1. FinixDoc 2.0: Reliable Parsing and Evidence-Grounded Understanding of Financial Documents

- arXiv: [2612.47992v1](https://arxiv.org/abs/2612.47992v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.47992v1)
- 作者: Guoliang Xu, Pengyue Lu, Zhuoran Zhao, Yunfei Du, Hang Wang, Yadong Li, Wenkang Huang, Xingzhong Xu, Xiao Xu
- 发布时间: 2026-12-30T08:27:03Z
- 分类: cs.AI
- 相关性评分: 15
- 主题标签: 文档解析、金融文档、OCR、证据对齐、投机解码、自我改进训练、可审计性、智能体框架

**中文摘要**

> 针对金融文档中数字与条款具有严格业务含义、误读或证据错配会扭曲分析结论的问题，提出FinixDoc 2.0，由文档解析模型FinixDoc-VL与智能体框架Agentic FinixDoc组成，兼顾可靠解析与基于证据的理解。FinixDoc-VL强化后训练并针对整页转录中的重复生成进行优化，0.8B参数模型在FinixDocBench上总体得分86.57（百分制），在对比模型中排名第一；推理端采用投机解码策略，相对自回归解码取得3.54倍加速。此外，通过离线案例评估与在线解析器构成的递归自我改进流程，以更多token换取更高精度，实现线上与离线阶段的协同演化。Agentic FinixDoc基于转录输出将引用段落与计算数值链接到源文档位置，并在答案提交时校验引用，使结论与计算步骤可审计、可追溯。

**核心创新概述**

> 提出解析模型与证据锚定智能体框架协同的金融文档处理方案，并将离线评估与在线解析器组织为递归自我改进闭环，同时用投机解码提升推理效率。

**创新点拆解**

- 将整页转录中的重复生成问题作为专门目标进行后训练优化，提升金融文档解析的可靠性
- 构建离线案例评估与在线解析器的递归自我改进流程，以token换取精度并实现线上线下协同演化
- 在Agentic FinixDoc中把引用段落与计算数值逐一对齐源文档位置，并在提交答案时校验引用，使结论与计算步骤可审计
- 将投机解码应用于文档解析模型推理，相对自回归解码取得3.54倍加速
- 发布覆盖复杂金融文档的基准，并报告0.8B小模型在FinixDocBench上取得对比模型第一的总体成绩

**当前局限**

> ['摘要未给出可复现的量化误差指标（如字符错误率、字段级准确率）或误引用率，难以评估解析与证据对齐的实际可靠性', '递归自我改进依赖离线案例评估与在线解析器的循环，未说明成本、收敛性与稳定性', 'Agentic框架中证据校验仅在答案提交阶段进行，摘要未体现对计算错误或语义误读的深层纠错能力', '未见对金融文档类型多样性与长文档场景的系统性消融分析']

**后续可改进方向**

- 在OCR解析端引入字段级置信度与数值一致性检查，对数字、条款编号、金额等关键实体做结构化校验与纠错
- 对重复生成问题建立可量化的度量（重复率、去重后覆盖率）并设计针对性解码约束或重复惩罚机制
- 将证据对齐与校验前移到识别阶段，形成解析—证据—计算联合优化，而非仅在提交时后验校验
- 公开递归自我改进的样本选择策略、token成本与精度收益曲线，便于比较不同文献中的迭代式训练方法
- 在金融基准上补充长文档、跨页表格、扫描件低质量图像等困难场景的分层评测

**工程启发**

> 面向金融文档解析与合规审计场景，提供可审计、可追溯的解析与问答流水线；0.8B级模型配合3.54倍推理加速，适合低成本批量部署与在线服务的精度—时延权衡。

**为什么值得关注**

> 该工作直接面向OCR文档解析模型的可靠性与证据可追溯性，涉及整页转录优化、推理加速与解析输出到下游理解的对齐，是OCR解析向文档理解与审计应用延伸的典型代表。

**原始摘要**

Misreading content or mismatching evidence in financial documents---where numbers and clauses carry
strict business meanings---can distort analytical conclusions. Effective processing must therefore
faithfully preserve the original content and structure while grounding downstream judgments and
calculations in traceable source evidence. We propose FinixDoc 2.0, which combines the document
parsing model FinixDoc-VL with Agentic FinixDoc, an agent execution framework for complex financial
document understanding, balancing reliable parsing with evidence-grounded comprehension. In version
2.0, FinixDoc-VL strengthens post-training and targets repetitive generation in full-page
transcription. On FinixDocBench, the 0.8B-parameter FinixDoc-VL achieves an overall score of 86.57
(out of 100), ranking first among the compared models. For inference performance, we apply a
speculative decoding strategy for acceleration, achieving a 3.54$\times$ speedup over autoregressive
decoding. To enhance hard-case training and speed up model iteration, offline case evaluation and
online parser are organized into a recursive self-improvement pipeline that trades tokens for
accuracy, enabling co-evolution between online and offline stages. In addition, built upon FinixDoc-
VL's transcription outputs, Agentic FinixDoc links every cited passage and numerical value used in
calculations to its location in the source document, and verifies citations upon answer submission
so that both conclusions and computation steps are auditable and traceable. We release a complex
financial document benchmark covering ultra-long insurance policy terms and massive cash-value
tables. Compared with other general-purpose agent architectures, Agentic FinixDoc balances answer
accuracy and evidence completeness on this benchmark.

---

### 2. SLIDE: Semantic Layout Information Decodability and Evolution in Vision-Language Models for Document Understanding

- arXiv: [2612.51009v1](https://arxiv.org/abs/2612.51009v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.51009v1)
- 作者: Rayane Bencharef, Mohamed Cheriet
- 发布时间: 2026-12-31T17:56:47Z
- 分类: cs.CV
- 相关性评分: 14
- 主题标签: 文档理解、版面分析、视觉语言模型、可解释性、线性探测、稀疏自编码器、表征分析

**中文摘要**

> 针对视觉语言模型在文档理解中如何内部表征版面信息尚不清楚的问题，在DocLayNet与PubLayNet上对三个VLM的所有核心模块逐层进行稠密、与问题无关的patch级线性探测，考察几何版面与逻辑版面信息的可解码性。结果显示：几何成分在视觉编码器早期层即可解码，而多数逻辑成分在语言模型中间层达到峰值可解码性；具有一致视觉与空间模式的逻辑成分是该二分规律的显著例外。在视觉与空间扰动下，各模块呈现不同敏感度，提示其依赖的表征线索不同。此外使用稀疏自编码器识别出少量潜在特征，并通过定向激活干预调整布局探测logits，使其指向特定布局类别。

**核心创新概述**

> 以逐层、patch级、与问题无关的线性探测刻画VLM内部版面表征的动态演化，并结合稀疏自编码器与激活干预验证版面信号的潜在特征级可控性。

**创新点拆解**

- 提出统一的可解码性分析框架，覆盖视觉编码器与语言模型全部核心模块的逐层线性探测
- 区分几何版面与逻辑版面的表征分层规律，发现逻辑信息多在语言模型中间层达峰，并指出视觉/空间一致的逻辑成分为例外
- 通过视觉与空间扰动实验揭示不同模块对版面信号敏感性的差异及潜在表征线索差异
- 用稀疏自编码器定位与版面信号相关的少量潜在特征，并以定向激活干预实现探测logits的布局类别可控

**当前局限**

> ['分析局限于DocLayNet与PubLayNet两个数据集，且为与问题无关的线性探测，未验证与具体OCR/文档问答任务的因果关联', '仅在三个VLM上观察规律，模型规模与架构覆盖有限，结论泛化性有待检验', '稀疏自编码器找到的潜在特征为后验描述，激活干预对布局探测的作用尚未证明能转化为识别或解析性能提升', '摘要未说明扰动类型与强度的设计细节及统计显著性']

**后续可改进方向**

- 将层间可解码性结论用于设计布局感知的架构或层间融合策略，并在具体文档OCR任务上验证性能增益
- 扩展到更多输入分辨率、图片/扫描件退化条件与多语言文档，检验逻辑版面表征的分层规律是否稳定
- 建立版面特征干预与解析/问答性能之间的因果评测协议，将可转向性转化为可用性
- 结合表结构、阅读顺序等更细粒度版面任务，分析几何与逻辑信息的耦合与解耦机制

**工程启发**

> 为文档解析模型的结构设计与可解释性调试提供内部表征依据，可指导在视觉编码器与语言模型中间层注入版面约束，并为版面错误诊断与定向干预提供工具化思路。

**为什么值得关注**

> 该研究聚焦VLM内部版面表征的可解码性与可控性，直接关联文档OCR解析中的版面信息利用与模型可解释性，可为OCR解析器的架构改进与错误分析提供依据。

**原始摘要**

Despite the growing capabilities of Vision-Language Models (VLMs) in document understanding, how
they internally represent document layout remains poorly understood. We investigate the layer-wise
decodability of geometric and logical layout information across all core modules of three VLMs using
dense, question-independent linear probing at the individual patch level on DocLayNet and PubLayNet.
Our results reveal distinct representational dynamics: geometric components become decodable from
early vision encoder layers, whereas most logical components reach peak decodability in intermediate
language model layers. Logical components exhibiting consistent visual and spatial patterns
constitute notable exceptions to this dichotomy. We further investigate layout signals under visual
and spatial perturbations, revealing distinct sensitivities across modules and suggesting different
underlying representational cues. As a complementary study, we use sparse autoencoders to
investigate whether small sets of latent features can be associated with specific layout signals.
Through targeted activation interventions, we identify small sets of latent features whose
activations can be modulated to steer layout probe logits toward specific layout classes. Together,
these findings provide insights into the internal organization, representational dynamics, and
steerability of semantic layout signals in VLMs. They lay the groundwork for further
interpretability studies in visual document understanding and could inform the design of more
layout-aware architectures and targeted layout-level interventions.

---

### 3. When Does Synthetic Calligraphy Help? A Controlled Study of Transfer to Historical Arabic Text Recognition

- arXiv: [2612.50554v1](https://arxiv.org/abs/2612.50554v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.50554v1)
- 作者: Omar Ramadan, Tamara Fakih, Dana Kossaybati, Lynn Ariss, Taline Chehade, Mariette Awad
- 发布时间: 2026-12-31T14:13:41Z
- 分类: cs.CV, cs.CL, cs.LG
- 相关性评分: 14
- 主题标签: OCR、历史手写文本识别、阿拉伯语、合成数据、数据增强、基准评测、数据泄漏审计、低资源学习

**中文摘要**

> 研究合成书法字体文本行对真实历史阿拉伯语手写文稿识别的作用条件。基于HICMA手写行数据、CalligraNet合成语料以及零样本测试集Muharaf，重建HICMA并做重复审计与按来源分组划分（随机行级划分下有78.1%测试行来自训练中已出现页面，审计发现259对重复样本、其中57对转写冲突），在等优化预算下比较训练方案，并控制数据量、真实行占比与风格配比。结果显示：对TrOCR，在全部4010条标注行上按自然真实—风格配比加入6340条合成行，达到±1 CER点的等效判据（-0.3点，95% CI [-0.9, 0.4]）；对QARI-OCR，风格平衡混合配方的两项比较均不结论；8000步下TrOCR混合配方比仅真实训练差5.0 CER点，比规模与风格匹配的增强对照好9.5点；1000条标注行时合成数据使TrOCR CER降低5.4点[3.7, 7.3]，等量增强对照则不降低，在Muharaf上三个预算下CER降低5.6至11.0点。

**核心创新概述**

> 以严格的对照实验设计（按来源分组划分、重复审计、等预算比较、固定数据量/真实行比例/风格配比、页面与随机种子不确定度分离、等效性判据）重新检验合成书法数据对真实历史阿拉伯语识别的迁移收益。

**创新点拆解**

- 重建HICMA数据集并实施重复样本审计与按来源分组划分，量化随机行级划分带来的数据泄漏规模
- 设计等优化预算下的对照训练方案，分别控制数据总量、真实行比例与风格平衡，以区分合成数据收益与单纯数据扩充效应
- 采用页面与随机种子两级不确定度分离与成对对比的等效边界判定，使结论具有可复现的统计判据
- 发现合成数据收益依赖标注规模：低资源（1000行）时显著降低CER，而在全量数据下加入合成行仅达等效；并给出零样本Muharaf上的跨集合迁移结果

**当前局限**

> ['结论仅覆盖TrOCR与QARI-OCR少数识别器，未验证对现代端到端序列识别模型与CTC模型等更广架构的适用性', '对QARI-OCR的风格平衡混合配方比较不结论，合成数据收益的条件边界尚未完整刻画', '仅在阿拉伯语手写文稿上验证，其他低资源文字或书法系统上的可迁移性未知', '摘要未报告训练步数之外的算力成本与合成数据生成成本的权衡']

**后续可改进方向**

- 在OCR评测中系统性引入重复审计与按来源分组划分，避免因页面共享划分高估合成数据收益
- 当标注量不足时采用合成书法数据扩充，而当真实数据达到全量时改用真实数据精调或采用等量增强对照
- 进一步完善数据量、真实占比与风格配比的联合实验设计，以给出明确的合成数据增益条件
- 在不同识别器架构与语言/书写系统上重复该对照实验，建立合成数据使用指南

**工程启发**

> 为低资源历史手写文献OCR的合成数据使用策略提供可操作的工程依据，并提示评测划分与去重审计是报告真实收益的必要环节。

**为什么值得关注**

> 该工作直接研究合成数据对OCR识别器的迁移增益及其条件边界，涉及数据构建、评测划分规范与训练方案设计，对OCR领域的低资源数据采集与基准评测具有方法论意义。

**原始摘要**

Synthetic text lines rendered from calligraphy fonts can ease the scarcity of annotated historical
Arabic manuscripts, but reported benefits often rest on test sets that mix synthetic and real lines,
on page-sharing splits or on weak baselines. We ask when synthetic calligraphy helps a recogniser
read real historical Arabic, using the HICMA manuscript lines, the CalligraNet synthetic corpus and,
as a zero-shot test, the Muharaf collection. We rebuild HICMA with a duplicate audit and a source-
grouped split (in a random line-level split, 78.1% of test lines came from pages also represented in
training; the audit identified 259 duplicate pairs, 57 with conflicting transcriptions), and compare
training regimes at equal optimisation budgets with controls that fix the amount of data, the share
of real lines and the style balance; uncertainty over pages and over seeds is separated, and paired
contrasts are judged against an equivalence margin. With all 4,010 labelled lines, for TrOCR, adding
6,340 synthetic lines at the natural real-style mix met the +/-1 CER point equivalence criterion
(-0.3 points, 95% CI [-0.9, 0.4]). For QARI-OCR, both comparisons of the style-balanced mixing
recipe were inconclusive. At 8,000 steps, the TrOCR mixing recipe scored 5.0 CER points worse than
real-only training and 9.5 points better than the size- and style-matched augmentation control. With
1,000 labelled lines synthetic data lowers TrOCR CER by 5.4 points [3.7, 7.3], whereas equal-volume
augmentation does not, and on Muharaf it lowers CER by 5.6 to 11.0 points across the three budgets,
although absolute error stays above 60%. We found no conclusive improvement in HICMA recognition
from style or text matching, or from the image transformations tested. Feature distances separated
domains but did not consistently explain the observed transfer effects.

---

### 4. DChord: Schema-Aware Speculative Decoding for Structured Generation

- arXiv: [2612.49951v1](https://arxiv.org/abs/2612.49951v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.49951v1)
- 作者: Yushan Huang, Yixiao Teng, Yun Li, Lejing Zhang, Tianyu Liu, Xu Lin
- 发布时间: 2026-12-31T07:12:05Z
- 分类: cs.AI
- 相关性评分: 6
- 主题标签: 投机解码、结构化生成、推理加速、信息抽取、OCR后处理、并发服务、状态机

**中文摘要**

> 针对结构化生成（信息抽取、工具调用、动作指令）中重复性工作共享预定义字段名、字段顺序与序列化格式，而模型只需预测短的、输入相关字段值的场景，提出DChord——模式感知的投机解码框架，包含PairDraft与PairCut两部分。PairDraft仅预测字段值与结束标记，通过解码状态编码器以当前解码位置为条件；配对状态机跟踪该位置并在预测边界注入模式决定的结构，重建完整草稿。在并发服务中，PairCut在验证决策中将模式决定的结构视为确定，从而以可忽略的目标模型额外时延提升接受长度。在Qwen3.5-4B、Qwen3.6-35B-A3B与Gemma4-12B上对四类模式决定任务评测，与自回归解码及四种近期投机解码方法比较，并发16时相对自回归吞吐提升最高3.63倍，相对最强竞争方法最高1.63倍。

**核心创新概述**

> 把结构化输出的模式决定部分与需预测部分显式分离，用配对状态机在草稿中注入固定结构，并在验证阶段将其视为确定，从而避免为可确定token浪费投机预测位置与触发不必要的拒绝。

**创新点拆解**

- 将投机解码的预测目标缩减为仅字段值与结束标记，模式结构由配对状态机在预测边界注入，减少无效投机位置
- 提出解码状态编码器以当前解码位置为条件进行草稿预测，支持跨字段的位置感知预测
- PairCut在验证中把模式决定的结构视为确定，在不显著增加目标模型时延的前提下提高接受长度
- 面向并发服务场景进行评测，在多模型规模与四类模式决定任务上相对自回归吞吐最高3.63倍加速

**当前局限**

> ['方法强依赖输出模式高度固定（字段名、顺序与序列化一致）的前提，对动态schema、自由文本字段或长结构化值的收益可能下降', '摘要未给出字段值内部长序列的草稿质量与接受率分布，对复杂嵌套结构的适用性不明', '需要在服务端维护配对状态机与解码状态编码器，实现复杂度高于通用投机解码', '评测仅在特定模型族与四类任务上进行，缺少对更多模式表达式（如JSON Schema约束差异）的鲁棒性分析']

**后续可改进方向**

- 将模式感知的草稿裁剪与固定结构零成本验证思想推广到自由形式与半结构化文本，如字段值中的长序列或嵌入的自然语言
- 在OCR抽取类结构化输出（表格/键值对/字段化JSON）中验证该加速策略与解析模型的联合收益
- 设计对动态与未知schema的自适应机制，使结构常量注入在模式不完整时也能维持接受长度优势
- 开源或详细描述状态机与解码状态编码器的实现细节及显存/时延开销，便于工程复现

**工程启发**

> 可直接用于文档信息抽取与OCR结构化输出的推理加速，降低固定schema负载的时延与成本；对并发部署场景的吞吐提升尤为契合在线OCR服务与批量抽取流水线。

**为什么值得关注**

> 该工作处理结构化生成的解码加速，与OCR解析后处理、信息抽取中固定schema输出的高效推理直接相关，可为OCR解析模型的部署优化提供技术参考。

**原始摘要**

Agents and embodied systems increasingly rely on large language models to produce structured
generation for information extraction, tool invocation, and action commands. Recurring workloads are
widely applied in practical scenarios, where requests from the same task share predefined field
names, field order, and serialization, while the model predicts short, input-dependent field values.
Recent work has explored speculative decoding to accelerate these structured generation workloads.
However, these methods typically draft the complete serialized token sequence, allocating prediction
positions to schema-determined structure and risking avoidable rejections on tokens that need not be
predicted. We present DChord, a schema-aware speculative decoding framework with two components:
PairDraft and PairCut. PairDraft predicts only field values and end markers, conditioned on the
current decoding position through a decoding state encoder. A pair state machine tracks this
position and injects schema-determined structure at the predicted boundaries to reconstruct the
complete draft. For concurrent serving, PairCut treats schema-determined structure as certain in its
verification decisions, increasing acceptance length with negligible additional target latency. We
evaluate DChord on Qwen3.5-4B, Qwen3.6-35B-A3B, and Gemma4-12B across four schema-determined tasks,
comparing against autoregressive decoding (AR) and four recent speculative decoding methods. At
concurrency 16, DChord achieves up to 3.63x throughput speedup over AR and up to 1.63x the
throughput of the strongest competing speculative method.

---

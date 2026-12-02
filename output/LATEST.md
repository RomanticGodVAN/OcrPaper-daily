# OCR / 文档解析研究日报（2026-12-02）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-02 22:41:20`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日两篇论文分别从评估与工程应用两个方向推进：第一篇指出多模态大模型视觉token剪枝评估存在证据保留盲区，提出以OCR/场景图/物体标注对齐证据token并用等量恢复实验建立因果关联，对OCR密集与文档理解推理加速的选型评估有直接参考价值；第二篇展示通用LLM加Neo4j从口语化医疗日记抽取结构化记录的完整流水线，强调固定字段模板与原文逐字引用保证可回溯，但缺少准确率量化与标注对照。

## 二、今日趋势判断

当前OCR/文档解析研究正从单一精度指标转向过程可解释与证据可追溯：评估侧关注剪枝后问题相关证据（含OCR证据）是否被保留，应用侧关注抽取结果能否回溯到原文并结构化入库。

## 三、今日论文概览

1. **Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs** | 标签：视觉token剪枝、多模态大模型评估、证据保留、OCR证据对齐、推理效率
2. **From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction** | 标签：信息抽取、知识图谱、LLM应用、医疗文本结构化、Neo4j

## 四、今天 OCR / 文档解析论文里的主要创新点

- 引入外部结构化标注（OCR、场景图、物体标注或原文引用）作为对齐和验证抽取结果的依据。
- 采用可回溯设计：剪枝评估通过恢复实验定位证据丢失，信息抽取通过逐字引用原文句子支持人工核验。
- 将通用大模型能力与轻量工程组件（token剪枝、Neo4j图数据库）结合以降低部署与使用成本。

## 五、后续 OCR 领域值得推进的改进方向

- 将证据保留指标扩展到文档解析任务，按OCR文本块、表格单元格和版面区域构建证据单元，量化剪枝或压缩对问题相关证据的保留率。
- 设计面向OCR密集场景的剪枝评估协议：在固定token预算下分别恢复OCR证据token与版面/背景token，比较性能回升幅度以分离证据丢失贡献。
- 研究推理链与多跳视觉证据的保留评估方法，弥补现有工作主要覆盖单跳问题相关证据的不足。
- 将逐字引用的可追溯机制与OCR置信度、抽取置信度结合，自动标记低置信记录供人工复核，而不仅依赖人工回溯。
- 在文档解析抽取流水线中引入可量化的准确率/召回率评估与人工标注对照集，补齐当前仅做少量案例展示的验证缺口。
- 探索将结构化抽取结果写入图数据库后进行一致性校验与冲突检测，形成从OCR解析到知识图谱的可审计闭环。

## 六、工程落地启发

- 视觉token剪枝上线评估除聚合准确率外，应补充证据保留指标，避免OCR密集和文档理解场景被准确率掩盖证据丢失风险。
- 剪枝方法选型可用等token数证据/非证据恢复对照做快速验证，成本低于全量人工评测。
- 通用LLM加固定字段模板与逐字引用可低成本构建口语化医疗文本的结构化流水线，但需补充准确率与一致性量化评估。
- 按段落边界分块并约束JSON输出可提升LLM抽取的结构一致性，结果通过MERGE写入Neo4j便于查询与可视化。

## 七、优先关注论文

- **Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs**：证据保留评估协议依赖场景图、OCR与物体标注质量，且未覆盖多跳推理链，其指标在文档解析场景的可迁移性值得持续跟踪。
- **From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction**：流水线仅基于单一个体小规模数据且未报告抽取准确率与召回率，后续是否补充标注对照与泛化验证决定其工程可复用程度。

## 八、论文逐篇解析

### 1. Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs

- arXiv: [2612.01178v1](https://arxiv.org/abs/2612.01178v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.01178v1)
- 作者: Kahyeon Kim, Byeonggeuk Lim, YoungBin Kim
- 发布时间: 2026-12-01T07:30:03Z
- 分类: cs.CV
- 相关性评分: 9
- 主题标签: 视觉token剪枝、多模态大模型评估、证据保留、OCR证据对齐、推理效率

**中文摘要**

> 本文关注多模态大模型（MLLM）视觉token剪枝评估中仅看重整体准确率与效率、忽视问题相关视觉证据是否被保留的问题。作者以证据为中心，将剪枝后保留的token与场景图、OCR和物体标注对齐，并通过在相同token数量下分别恢复被丢弃的证据token与非证据token，检验证据丢失是否导致剪枝引发的错误。实验覆盖多种剪枝方法、token预算和MLLM，结果表明恢复证据token带来的性能回升显著大于恢复等量非证据token；相似的任务准确率可能掩盖截然不同的证据保留行为。作者据此提出证据保留应作为评估视觉token剪枝的重要补充指标。

**核心创新概述**

> 提出以证据保留为核心的可解释评估视角，用外部结构化标注（场景图、OCR、物体标注）定位问题相关证据token，并通过等token数恢复实验将证据丢失与剪枝错误建立因果性关联，而非仅报告聚合准确率。

**创新点拆解**

- 评估范式从聚合准确率转向证据保留，定义可量化的证据对齐与恢复实验协议
- 利用场景图、OCR和物体标注构建问题相关证据token的定位方法
- 设计token数量匹配的证据/非证据恢复对照，隔离证据丢失对剪枝误差的贡献
- 揭示准确率相近的剪枝方法在证据保留上存在显著差异，为评估指标补充提供依据

**当前局限**

> 证据定位依赖场景图、OCR与物体标注的质量和覆盖范围；实验主要针对问题相关证据，对推理链、多跳视觉证据及生成式任务的证据保留讨论有限；恢复实验为干预式分析，未直接给出可部署的剪枝算法。

**工程启发**

> 为视觉token剪枝的选型与上线评估提供可操作的补充指标，帮助工程团队避免被聚合准确率掩盖的证据丢失风险，尤其适用于OCR密集、文档理解和细粒度定位类MLLM推理加速场景。

**为什么值得关注**

> 论文直接涉及OCR标注作为证据定位来源之一，并讨论视觉token剪枝对文本/证据保留的影响，与OCR文档理解中的视觉压缩评估高度相关。

**原始摘要**

Multimodal large language models (MLLMs) achieve strong performance across vision--language tasks,
but processing hundreds of visual tokens incurs substantial inference cost. Visual token pruning
reduces this overhead, yet current evaluations mainly focus on aggregate accuracy and efficiency.
This leaves an important question unanswered: does pruning preserve question-relevant visual
evidence associated with correct prediction? We study this from an evidence-centric perspective by
aligning retained tokens with scene-graph, OCR, and object annotations. Using token-count-matched
restoration of dropped evidence and non-evidence tokens, we test whether evidence loss contributes
to pruning-induced errors. Across multiple pruning methods, token budgets, and MLLMs, restoring
evidence yields substantially greater recovery than restoring the same number of non-evidence
tokens, while similar task accuracy can conceal markedly different evidence-preservation behavior.
Our findings highlight evidence preservation as an important complementary criterion for evaluating
visual token pruning.

---

### 2. From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction

- arXiv: [2612.01462v1](https://arxiv.org/abs/2612.01462v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.01462v1)
- 作者: Leye Zhang, Shijiao Tang, Hongjun Zhang
- 发布时间: 2026-12-01T10:15:53Z
- 分类: cs.CL, cs.AI
- 相关性评分: 6
- 主题标签: 信息抽取、知识图谱、LLM应用、医疗文本结构化、Neo4j

**中文摘要**

> 本文以第三人称撰写的十年肩周炎治疗日记为数据源，使用通用大模型进行信息抽取并构建肩周炎知识图谱。抽取记录采用固定四字段形式（事物、疾病、效果、记录），其中事物指药物、食物、行为等作用于疾病的因素，疾病限定为肩周炎与肱三头肌酸痛，效果限定为有效、无效和加重，每条记录逐字引用原文句子以便人工回溯。4232字日记按段落边界切分为6块，逐块送入云端豆包大模型输出JSON数组，整体抽取耗时43秒，得到127条记录；随后通过MERGE语句写入Neo4j图数据库，形成含103个节点、127条关系的知识图谱。结果表明，口语化治疗日记可经通用大模型信息抽取转化为可视化、可查询的知识图谱。

**核心创新概述**

> 将口语化、非结构化的个人长期治疗日记作为数据源，采用固定四字段模板与原文逐字引用机制，结合通用大模型与Neo4j构建可追溯的肩周炎知识图谱。

**创新点拆解**

- 面向口语化治疗日记设计固定的四字段抽取模式（事物、疾病、效果、记录）
- 要求每条记录逐字引用原文句子，保证抽取结果可人工回溯与核验
- 采用按段落边界分块加JSON数组输出的LLM抽取流程，兼顾效率与结构一致性
- 将抽取结果通过MERGE写入Neo4j，形成节点与关系的可视化知识图谱

**当前局限**

> 数据仅来自单一个体十年日记，规模小、代表性有限；疾病与效果类别预先限定，泛化到其他病种需重新设计模式；依赖云端通用LLM，未评估抽取准确率、召回率与一致性；缺少对抽取错误的系统量化与人工标注对照。

**工程启发**

> 展示了通用LLM加图数据库的低成本知识图谱构建流水线，对个人健康记录、病历文本等口语化医疗文本的结构化与可查询化具有直接工程参考价值。

**为什么值得关注**

> 论文涉及从日记文本中进行信息抽取并保留原文引用，属于OCR/文档解析下游的文本结构化与知识图谱构建环节，与文档智能情报相关。

**原始摘要**

Taking a ten-year treatment diary of frozen shoulder written by the third author as the data source,
this paper uses a large language model(LLM) to perform information extraction and construct a frozen
shoulder knowledge graph. Each extracted record takes a fixed four-field form (thing, disease,
effect, record), in which 'thing' denotes drugs, foods, behaviors and other factors acting on the
disease, 'disease' is confined to frozen shoulder and triceps brachii soreness, and 'effect' is
confined to effective, ineffective and aggravating; each record quotes the corresponding original
sentence verbatim so that it can be traced back manually. The 4232-character diary is split at
paragraph boundaries into 6 chunks, each of which is sent to the cloud-based Doubao LLM to output a
JSON array; the whole extraction takes 43 s and yields 127 records. The records are then written
into the Neo4j graph database with MERGE statements, forming a knowledge graph of 103 nodes and 127
relationships. The results show that a colloquial treatment diary can be converted, through
information extraction with a general-purpose LLM, into a visualizable and queryable knowledge
graph.

---

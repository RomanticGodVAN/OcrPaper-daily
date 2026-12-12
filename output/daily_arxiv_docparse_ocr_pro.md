# OCR / 文档解析研究日报（2026-12-12）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-12 15:33:42`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日清单仅含一篇论文，CMed-Eval 提出了面向中文医疗场景的 LLM 系统性评测基准，按显式知识挖掘、隐式知识利用、医疗伦理三层递进任务组织，覆盖 19 个子数据集与 121 种罕见病。其核心发现是指令微调收益随任务知识复杂度上升而递减：显式知识任务提升最大，隐式知识次之，伦理任务最有限。对 OCR/文档解析团队而言，该工作本身不涉及版面或识别建模，但为医疗文档信息抽取类系统的下游能力分层评估提供了可借用的任务分层思路与基线设计参考。

## 二、今日趋势判断

当前 OCR/文档解析研究正从单一识别精度竞争转向面向下游任务的能力分层评估，尤其在医疗、金融等强合规领域，评测开始区分知识记忆、知识推理与伦理/合规判断三类能力。CMed-Eval 的三层递进任务族与罕见病数据纳入，反映中文垂直领域基准正从问答/考试型向信息抽取与真实诊疗场景迁移，同时暴露出自动指标与专家判断校准不足的共性问题。

## 三、今日论文概览

1. **CMed-Eval: A Systematic Chinese Medical Benchmark for Evaluating Large Language Models** | 标签：中文医疗基准、大语言模型评测、信息抽取、医疗伦理、罕见病、指令微调

## 四、今天 OCR / 文档解析论文里的主要创新点

- 按知识使用复杂度划分显式知识挖掘、隐式知识利用、医疗伦理三层递进任务族，使评测从知识记忆延伸到知识应用与伦理决策。
- 将结构化信息抽取、知识密集型任务与伦理判断统一到同一中文医疗评测框架，并集成覆盖 121 种罕见病的诊疗数据。
- 在零样本、少样本与指令微调三种设置下对比 9 个 LLM，揭示指令微调收益随任务知识复杂度上升而递减的规律。

## 五、后续 OCR 领域值得推进的改进方向

- 在医疗文档解析流程中引入与 CMed-Eval 对应的分层评估：对 OCR 抽取字段单独衡量显式知识准确率，对跨字段推理衡量隐式知识利用率，对合规输出单独设伦理判定集。
- 构建面向扫描病历与检验报告的端到端基准，将 OCR 文本质量（字符错误率、表格结构还原）与下游抽取/推理指标联合报告，量化识别误差对 LLM 任务性能的传导。
- 针对罕见病与长尾实体设计文档解析专项测试集，检验 OCR 后处理与实体链接环节在低资源术语上的召回缺口。
- 引入临床专家分层人工评分，校准自动指标与专家判断的一致性，并在伦理任务上公开评分细则与人工复核流程。
- 扩展指令微调实验到更多模型规模与训练范式，验证收益递减规律在文档理解模型（含版面与表格输入）上是否成立。
- 针对隐式知识与伦理任务做细粒度错误类型分析，定位失败环节落在识别、抽取、推理还是合规判断，为文档解析流水线提供可归因的改进信号。

## 六、工程落地启发

- 医疗文档信息抽取系统上线前应拆分评估显式抽取、隐式推理与合规判断三类能力，避免用单一总分掩盖短板。
- 指令微调对 OCR 下游抽取类任务的收益可能随推理复杂度上升而衰减，工程上应优先为隐式推理环节配置检索或规则兜底，而非只靠微调。
- 建立中文医疗 LLM 选型基线时可直接复用 CMed-Eval 的三层任务划分作为评测框架骨架，但需自行补充数据集规模与标注质量核验。
- 将罕见病与长尾术语纳入回归测试集，防止通用文档解析模型在低资源病历字段上静默降级。

## 七、优先关注论文

- **CMed-Eval: A Systematic Chinese Medical Benchmark for Evaluating Large Language Models**：提供可借用的三层递进任务框架与指令微调收益递减结论，但其子数据集规模、标注质量控制与伦理评分细则未公开，需跟踪后续是否补充数据来源与专家一致性验证。

## 八、论文逐篇解析

### 1. CMed-Eval: A Systematic Chinese Medical Benchmark for Evaluating Large Language Models

- arXiv: [2612.16947v1](https://arxiv.org/abs/2612.16947v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.16947v1)
- 作者: Mengchen Zhao, Shuoran Jiang, Yang Yang, Xiangping Wu, Mushi Liu, Huiyuan Guo, Fen Yang, Qingcai Chen
- 发布时间: 2026-12-10T15:38:44Z
- 分类: cs.CL, cs.AI
- 相关性评分: 6
- 主题标签: 中文医疗基准、大语言模型评测、信息抽取、医疗伦理、罕见病、指令微调

**中文摘要**

> 该研究构建了CMed-Eval，一个面向中文医疗场景的大语言模型系统性评测基准，包含19个子数据集，按显式知识挖掘、隐式知识利用和医疗伦理评估三类递进任务组织，并纳入覆盖121种罕见病的诊疗数据。研究在零样本和少样本设置下评测了9个LLM，并对两个代表性模型进行指令微调对比，发现模型在不同任务族上性能差异显著，指令微调在显式知识任务上提升最大，隐式知识任务次之，医疗伦理任务提升最有限。

**核心创新概述**

> 将结构化信息抽取、复杂知识密集型任务与医疗伦理判断统一到同一中文医疗评测框架中，并按知识使用复杂度组织为递进式任务族，同时引入罕见病诊疗数据，区别于以问答或考试为主的中文医疗基准。

**创新点拆解**

- 提出三层递进式任务族划分：显式知识挖掘、隐式知识利用、医疗伦理评估，使评测粒度从知识记忆延伸到知识应用与伦理决策
- 构建包含19个子数据集的中文医疗基准，并集成121种罕见病的诊断与治疗数据，扩展了罕见病覆盖
- 在零样本、少样本及指令微调三种设置下对9个LLM进行系统对比，揭示指令微调效果随任务知识复杂度上升而递减的规律

**当前局限**

> 摘要未说明各子数据集的规模、标注质量控制与数据来源构成；伦理评估部分的评价标准与判定方式未展开；指令微调仅涉及两个代表性模型，结论的普适性有限；未报告与临床专家人工评分的相关性验证。

**后续可改进方向**

- 补充各子数据集的数据来源、标注规范与一致性指标，并公开伦理任务的评分细则与人工复核流程
- 将评测扩展到更多模型规模与训练范式，检验指令微调收益递减规律的稳健性
- 引入临床专家参与的分层人工评价，校准自动指标与专家判断之间的一致性
- 针对隐式知识与伦理任务设计更细粒度的错误类型分析，定位模型失败环节

**工程启发**

> 可作为中文医疗LLM选型与上线前能力评估的参考基准，尤其适用于需要区分知识记忆、知识推理和伦理合规三类能力的医疗问答、病历信息抽取与辅助决策系统评测。

**为什么值得关注**

> 该基准中的显式知识挖掘任务涉及结构化信息抽取，与OCR后医疗文本的信息抽取和知识利用直接相关，可为文档解析下游的医疗信息处理能力评测提供任务定义与指标参考。

**原始摘要**

Comprehensively evaluating the diverse medical capabilities of large language models (LLMs) remains
challenging, particularly in Chinese-language contexts. This study aims to develop a comprehensive
Chinese medical benchmark that jointly evaluates medical knowledge acquisition, knowledge
application, and ethical decision-making. We developed CMed-Eval, comprising 19 sub-datasets
organized into three progressively challenging task families: explicit knowledge mining, implicit
knowledge exploitation, and medical ethics evaluation. Unlike existing benchmarks centered primarily
on medical question answering or examinations, CMed-Eval integrates structured information
extraction, complex knowledge-intensive tasks, and medical ethics within a unified framework. It
also incorporates diagnosis and treatment data covering 121 rare diseases. Nine LLMs were evaluated
under zero-shot and few-shot settings, and two representative models were further instruction-tuned
for comparison. The evaluated models exhibited substantial performance variation across task
families. Instruction tuning produced the largest improvements on explicit-knowledge tasks, smaller
gains on implicit-knowledge tasks, and the most limited gains on medical-ethics tasks, indicating
that its effectiveness decreases as tasks require more complex knowledge application and ethical
reasoning. CMed-Eval provides a systematic and fine-grained framework for assessing Chinese medical
capabilities in LLMs. Its innovative integration of progressively organized knowledge tasks, medical
ethics evaluation, and rare-disease scenarios enables a more comprehensive identification of model
strengths and limitations and offers guidance for the targeted development of medical LLMs.

---

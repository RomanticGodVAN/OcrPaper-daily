# OCR / 文档解析研究日报（2026-12-10）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-10 15:20:58`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日五篇论文中，与 OCR/文档解析直接相关的主要有三类工作：一是面向 OCR 前处理的 CzurDoc 两阶段多任务流水线，在 Wild-OmniDocBench 上提升多个测试 OCR 系统整体得分（Small 模型口径，OmniDocBench v1.5 协议下配合 PaddleOCR-VL-1.8 达 91.81），可作为可插拔预处理模块；二是 UniTabBank 大规模多语言、多版式、多格式表格检测数据集（55,443 页、82,114 个表格实例），配套 YOLO 基线 UniTabDet 在九个基准中的八个上领先，补齐了表格检测训练与评测资源；三是一项预注册实验证伪了“版面复杂度可预测文本抽取损失”的直觉性路由信号，MSRI 闭式评分与人类评分均不能预测损失（Spearman rho 分别为 -0.22 与 -0.06），提示流水线调度应直接以抽取损失为监督目标，而不是依赖版面复杂度代理。另两篇为领域信息抽取应用（白质纤维束文献元分析、手术风险计算器输入判定），其中词表引导与 IE 增强 RAG 的范式可迁移到文档解析中的术语标准化与结构化决策场景。

## 二、今日趋势判断

文档解析研究正从“单点模型”转向“流水线级工程优化”：一方面，预处理（矫正与增强）被重新作为提升 OCR 下游得分的杠杆，并以多任务与教师蒸馏整合主观质量监督；另一方面，数据资源建设强调多语言、多版式、多格式的真实场景覆盖，表格检测的规模化基准正在补齐。同时，出现了对流水线调度假设的严格检验（预注册实验），表明“先做什么、用什么工具做”的路由决策需要以任务损失而非人工直觉为监督信号。

## 三、今日论文概览

1. **CzurDoc: A Two-Stage Multitask Pipeline for Document Rectification and Mode-Conditioned Enhancement** | 标签：文档矫正、文档增强、多任务学习、混合专家、知识蒸馏、OCR预处理
2. **UniTabBank: A Large Scale Multi-Lingual, Multi-Layout, Multi-Type, Multi-Format Dataset for Table Detection** | 标签：表格检测、数据集构建、多语言文档、文档解析、目标检测
3. **Layout Complexity Does Not Predict Extraction Loss: A Pre-Registered Test of a Routing Signal for Small and Large Language Models** | 标签：文档路由、文本抽取、版面分析、预注册实验、成本优化
4. **A standardized schema for automated meta-analysis of white-matter tracts literature** | 标签：信息抽取、大语言模型、本体与词表、文献元分析、生物医学文本
5. **Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools** | 标签：信息抽取、检索增强生成、命名实体识别、电子病历、临床决策支持

## 四、今天 OCR / 文档解析论文里的主要创新点

- 将预处理的前置知识（几何、光照、遮挡）统一为多任务预测，并用统一坐标变换在原始分辨率采样，降低高分辨率处理成本。
- 用任务专用教师模型将人类审阅的序数质量标签蒸馏到学生模型，把主观质量评价转化为可训练监督。
- 以多语言、多版式、多类型、多格式四个维度系统构建数据集，并用强基线检测器验证数据价值而非仅做数据发布。
- 以预注册实验和替代基线对比，严谨检验“代理信号有效”这一常见工程假设，避免无依据的路由策略。
- 把领域本体/词表注入 LLM 抽取流程，提升术语标准化与抽取一致性。

## 五、后续 OCR 领域值得推进的改进方向

- 构建以实际抽取损失（如与参考解析器的序列或结构差异）为回归目标的轻量路由器，替代版面复杂度代理，并在多抽取器上验证其跨工具可迁移性。
- 研究用 OCR 识别置信度或下游 OCR 任务损失替代固定质量代理，对预处理（矫正/增强）教师模型做端到端蒸馏优化。
- 将表格检测数据集扩展到表格结构识别与单元格级抽取，测量检测到结构的级联误差，并补充标注一致性与难例分层统计。
- 在 CzurDoc 类预处理流水线上专门评估拍照畸变、手指遮挡与低质量扫描三类难例的增益来源，并报告与未预处理基线相比的逐样本差异。
- 探索外观增强模式的可学习路由机制（如基于输入图像质量预测最优渲染目标），替代手工模式条件化。
- 将文档预处理扩展到连续拍摄或视频流场景，验证几何矫正与手指掩码预测的时序一致性，并研究轻量帧间复用策略。
- 构建“先廉价抽取、按需抽样校验页面”的损失估计方法，用少量页面的人工/参考校验估计全文抽取质量，降低路由信号获取成本。
- 把领域词表引导的 LLM 抽取扩展到全文表格、图注等多模态文档区域，并研究词表对未登录术语的覆盖与鲁棒性。
- 在多个 OCR 引擎与多种文档类型上系统评估预处理增益的迁移性，并公开失败案例分析，形成可复现的预处理评测协议。

## 六、工程落地启发

- CzurDoc 可作为 OCR 前处理模块插入现有流水线，统一坐标变换方案能在低分辨率预测、原始分辨率采样之间取得成本平衡，适合作为默认预处理候选。
- 在接入预处理前，应先用自有文档集做 A/B 测试：摘要仅报告 Small 模型与内部 PSNR/SSIM 评估，大模型规模与大规模主观质量尚未验证。
- 不要采用“版面复杂度高就走 OCR/VLM”的直觉路由规则，预注册实验显示该信号与抽取损失无关（rho 为 -0.22 与 -0.06），直接测量抽取损失更可靠。
- UniTabBank 可用于训练和选型表格检测前端，但需注意其方法创新有限，部署前应在自有拍照畸变与低质量扫描样本上复测。
- 若需术语敏感的结构化抽取，可采用词表/本体引导的 LLM 抽取范式；注意两阶段 IE+RAG 方案存在误差级联，需做阶段级监控。
- 预处理与路由模块的评估应以 OCR 系统整体得分为主指标，而非仅看图像质量指标（PSNR/SSIM），后者与下游识别收益不一定一致。

## 七、优先关注论文

- **CzurDoc: A Two-Stage Multitask Pipeline for Document Rectification and Mode-Conditioned Enhancement**：是目前少见的将几何矫正、遮挡分割与外观增强统一为两阶段多任务流水线并直接报告 OCR 系统级增益的工作，工程可插拔性强；但大模型规模表现与大规模主观质量评估缺失，需跟踪后续版本。
- **UniTabBank: A Large Scale Multi-Lingual, Multi-Layout, Multi-Type, Multi-Format Dataset for Table Detection**：补齐了表格检测的多语言、多格式真实场景数据缺口，配套 UniTabDet 基线在八个基准领先；需关注其向表格结构识别扩展的后续工作及标注一致性公开情况。
- **Layout Complexity Does Not Predict Extraction Loss: A Pre-Registered Test of a Routing Signal for Small and Large Language Models**：以预注册实验证伪常见路由假设，直接影响流水线调度设计；其 MSRI 评分与后续“直接以抽取损失为监督”的路由研究值得跟踪。
- **Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools**：两阶段 IE+RAG 的误差级联与跨机构泛化问题对文档结构化决策场景有普遍参考价值，适合作为领域文档解析流水线的设计参照。

## 八、论文逐篇解析

### 1. CzurDoc: A Two-Stage Multitask Pipeline for Document Rectification and Mode-Conditioned Enhancement

- arXiv: [2612.14922v1](https://arxiv.org/abs/2612.14922v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.14922v1)
- 作者: Tianyu Huang, Haowei Li, Kaikai Pang, Nannan Teng, Zhiwei Wang, Chunyu Xi, Kang Zhou, Baozhu Zou
- 发布时间: 2026-12-09T12:57:08Z
- 分类: cs.CV
- 相关性评分: 20
- 主题标签: 文档矫正、文档增强、多任务学习、混合专家、知识蒸馏、OCR预处理

**中文摘要**

> 提出CzurDoc两阶段多任务、多模式文档预处理流水线，面向OCR下游任务与页面留存：DocPriorNet从512x512输入联合预测逆UV坐标、光照、手指分割掩码与图像级外观类别，经统一坐标变换与原始RGB对齐；CMUNet通过共享低层处理、全尺度模式条件化与稀疏MoE模块支持不同渲染目标；采用任务专用教师监督，几何与外观教师在冻结质量代理上预训练并精调后蒸馏给学生模型。在Wild-OmniDocBench上提升所有测试OCR系统整体得分，PaddleOCR-VL-1.8配合该方案在OmniDocBench v1.5协议下取得91.81分。

**核心创新概述**

> 将文档几何矫正与外观增强统一为多任务、多模式的两阶段流水线，并以教师蒸馏方式引入人类审阅的序数质量标签作为监督信号。

**创新点拆解**

- DocPriorNet多任务联合预测逆UV坐标、光照、手指掩码与外观类别，实现几何与内容先验的统一建模
- 统一坐标变换将低分辨率预测先验对齐到原始分辨率RGB采样，降低高分辨率处理成本
- CMUNet采用全尺度模式条件化与稀疏混合专家，支持按渲染目标切换增强模式
- 教师模型以冻结质量代理拟合人类审阅序数标签，再蒸馏至学生模型，将主观质量评价转化为可训练监督

**当前局限**

> 摘要仅报告Small模型，未给出大模型规模下的表现；外观质量主要依赖内部PSNR/SSIM与少量RealDAE样例定性评估，缺乏大规模主观评测；OmniDocBench协议下排名为公开报告方法中的比较，未覆盖全部商用系统。

**后续可改进方向**

- 将手指掩码与几何矫正的联合预测扩展至视频流或连续拍摄场景，验证时序一致性
- 探索以OCR识别置信度或下游任务损失作为教师蒸馏的端到端优化目标，替代固定质量代理
- 在更多OCR引擎与更多文档类型上系统评估预处理增益的迁移性，并报告失败案例分析
- 将外观模式条件化与生成式文档增强结合，研究模式选择的可学习路由机制

**工程启发**

> 可作为OCR前处理模块直接插入现有流水线，提升多种OCR系统在野生文档上的整体得分，具备明确的部署价值与模型小型化路径。

**为什么值得关注**

> 直接面向文档矫正与增强以服务下游OCR，属于OCR预处理环节的方法与工程贡献。

**原始摘要**

CzurDoc is a two-stage multitask, multimode system for document preprocessing, designed to assist
downstream optical character recognition (OCR) and provide page images for reading and retention.
DocPriorNet jointly predicts inverse UV coordinates, illumination, finger segmentation masks and
image-level appearance classes from 512x512 inputs. A common coordinate transform aligns these
priors with RGB sampled from the original image. CMUNet combines shared low-level processing, mode
conditioning at all scales and sparse mixture-of-experts modules to support different rendering
objectives. Task-specific teachers provide supervision; geometry and appearance teachers undergo
pretraining and refinement with frozen quality proxies fitted to human-reviewed ordinal labels
before their outputs are distilled to students. On Wild-OmniDocBench, using CzurDoc improves the
overall scores of all tested OCR systems under the reported evaluation protocols. In particular,
PaddleOCR-VL-1.8 with CzurDoc achieves an overall score of 91.81 under the OmniDocBench v1.5
evaluation protocol, ranking first among the publicly reported methods compared under this protocol.
Internal PSNR and SSIM measure fidelity to teacher references, while selected RealDAE examples
assess appearance qualitatively on unseen data. These complementary evaluations distinguish
recognition benefits from rendering quality. This report describes the architecture, inference and
training of the released Small model.

---

### 2. UniTabBank: A Large Scale Multi-Lingual, Multi-Layout, Multi-Type, Multi-Format Dataset for Table Detection

- arXiv: [2612.14386v1](https://arxiv.org/abs/2612.14386v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.14386v1)
- 作者: Ajoy Mondal, Saumya Mundra, Avijit Dasgupta, C. V. Jawahar
- 发布时间: 2026-12-09T05:43:58Z
- 分类: cs.CV
- 相关性评分: 19
- 主题标签: 表格检测、数据集构建、多语言文档、文档解析、目标检测

**中文摘要**

> 构建UniTabBank大规模表格检测数据集，具备多语言（28种）、多版式（单栏/多栏）、多类型（年报、书籍、报纸、杂志等）、多格式（扫描、拍照、PDF）与规模标注质量五方面特性，含55,443页图像与82,114个表格实例；并提出基于YOLO的UniTabDet模型，在九个表格检测基准中的八个上优于现有方法，跨基准评估显示更强泛化能力。

**核心创新概述**

> 以多语言、多版式、多类型、多格式四维多样性构建大规模表格检测数据集，并配套强基线检测器验证数据价值。

**创新点拆解**

- 数据集设计维度明确：28种语言、单双栏版式、多文档类型、扫描/拍照/PDF多格式
- 规模与标注质量兼顾：5.5万余页图像与8.2万余个精确标注表格实例
- 提出YOLO-based UniTabDet检测器作为配套基线，在八个基准上取得领先
- 通过跨基准评估系统验证数据集的泛化增益

**当前局限**

> 方法层面以YOLO基线为主，架构创新有限；标注质量仅以准确标注描述，缺少标注一致性统计；未报告表格结构识别等下游任务的端到端影响。

**后续可改进方向**

- 补充标注一致性度量与难例分层统计，支撑检测器误差分析
- 将数据集扩展至表格结构识别与单元格级抽取任务，验证检测到结构的级联增益
- 研究针对拍照畸变与低质量扫描的检测鲁棒性增强方法
- 探索多语言版面先验与检测器的联合建模，提升跨语言零样本迁移

**工程启发**

> 为表格检测提供覆盖真实场景的大规模训练与评测资源，可直接用于训练和选型文档解析前端检测模型。

**为什么值得关注**

> 表格检测是文档解析与OCR流水线的关键前置环节，该数据集与基线对OCR系统表格处理有直接支撑作用。

**原始摘要**

Tables play a key role in conveying structured data across documents. Accurate table detection is
crucial for downstream tasks such as structure recognition and information extraction. However,
current datasets lack diversity in format, language, and layout, limiting their generalization to
real-world scenarios. This underscores the need for well-annotated datasets that are multilingual,
layout diverse, document agnostic, and format rich. To address these limitations, we introduce
UniTabBank, a large-scale and diverse table detection dataset designed to reflect realistic use
cases. UniTabBank is characterized by five key attributes: (i) Multi-Lingual: supporting 28
languages, including Arabic, English, and Hindi; (ii) Multi-Layout: encompassing both single-column
and multi-column documents; (iii) Multi-Type: covering a wide range of document genres, such as
annual reports, books, newspapers, and magazines; (iv) Multi-Format: comprising scanned documents,
photographed pages, and PDFs; and (v) Scale and Annotation Quality: consisting of 55,443 document
page images with 82,114 accurately annotated table instances, providing both scale and annotation
precision. Additionally, we introduce UniTabDet, a YOLO-based model for table detection, which
outperforms state-of-the-art methods on eight out of nine table detection benchmarks. Cross-
benchmark evaluation highlights the strong generalization capability of UniTabBank compared to
existing benchmarks. The dataset and models are publicly available.

---

### 3. Layout Complexity Does Not Predict Extraction Loss: A Pre-Registered Test of a Routing Signal for Small and Large Language Models

- arXiv: [2612.14284v1](https://arxiv.org/abs/2612.14284v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.14284v1)
- 作者: Riddhiman Sherlekar
- 发布时间: 2026-12-09T04:09:54Z
- 分类: cs.AI, cs.CL, cs.IR
- 相关性评分: 19
- 主题标签: 文档路由、文本抽取、版面分析、预注册实验、成本优化

**中文摘要**

> 检验文档处理路由信号假设：仅凭版面结构复杂度能否预测廉价文本抽取的内容损失。构建五级评分细则，双标注90份五类原生数字PDF（加权Cohen kappa=0.56）；提出基于pdfplumber的闭式版面评分MSRI（中位0.8秒/文档），其留一kappa=0.38，与XGBoost（0.33）和原始布局框计数（0.37）统计相当，3B零样本VLM仅0.06且约慢280倍。预注册实验以Docling为参考测量pdfplumber文本损失，发现MSRI与人类评分均不能预测损失（4-gram序列损失Spearman rho分别为-0.22与-0.06）。

**核心创新概述**

> 以预注册实验方式证伪“版面复杂度可预测抽取损失”这一直觉性路由信号，并给出低成本闭式评分基线与多方法对比。

**创新点拆解**

- 构建可见版面五级难度评分细则并开展双标注一致性评估
- 提出MSRI闭式版面评分，在CPU上以毫秒级成本近似人类判断
- 将零样本VLM、XGBoost与布局框计数纳入同一信号有效性比较框架
- 采用预注册实验与Docling参考校验，严格测量抽取损失并检验相关性

**当前局限**

> 标注一致性中等（kappa=0.56），样本仅90份PDF；参考真值依赖Docling且仅30页人工校验；结论限于所测文档族与抽取工具，外推需谨慎。

**后续可改进方向**

- 构建直接以抽取损失为监督目标的路由信号，替代版面复杂度代理
- 在更广文档族与更多抽取器上复现实验，检验结论稳健性
- 结合VLM轻量特征与文本统计量构建混合路由评分，并优化其延迟成本
- 研究以抽样校验页面估计全文损失的方法，降低路由信号获取成本

**工程启发**

> 为文档处理流水线中“廉价抽取还是走OCR/VLM”的调度决策提供实证依据，避免基于版面复杂度的无效路由策略。

**为什么值得关注**

> 直接讨论何时需要触发OCR与视觉语言模型的文档解析路由问题，与OCR系统部署成本优化密切相关。

**原始摘要**

A document pipeline can save on inference by routing each PDF. If its text extracts cleanly, plain
text extraction and a small language model (SLM) can handle it; if not, it goes to OCR, a vision-
language model (VLM) or a larger model. The routing signal has to be computed before inference and
cost little next to the inference it saves. A natural choice is how structurally complex a document
looks. We test whether that signal predicts whether cheap text extraction will lose content. We
build a five-tier rubric on which annotators judge, from the visible layout alone, how hard a
document will be for automated extraction, and double-annotate 90 born-digital PDFs from five
document families (weighted Cohen's kappa = 0.56 on a first independent pass). MSRI (Multimodal
Structural Richness Index), a closed-form layout score computed with pdfplumber in a median 0.8 s
per document on a CPU, reaches leave-one-out kappa = 0.38, statistically tied with XGBoost (0.33)
and a raw layout-box count (0.37); a 3B zero-shot VLM scores 0.06 and runs about 280 times slower on
a 139-page filing. In a pre-registered experiment we then measure how much text pdfplumber loses
against a Docling reference checked on 30 sampled pages. Neither MSRI nor the human ratings predict
it. Spearman's rho with 4-gram sequence loss is -0.22 for MSRI (95% CI -0.43 to -0.003; the upper
bound reaches zero after a disclosed markup correction) and -0.06 for the human tiers. SEC 10-K
filings, rated among the most complex, lose 2.5% to 7.4% of their word sequence; arXiv papers lose a
median of 51%, mostly because on 32 of 47 the extractor drops the spaces between words, a failure
found at every complexity tier. Since text lost at extraction never reaches the model, we argue that
a router should choose the extraction path from a direct quality signal before it chooses between
small and large language models.

---

### 4. A standardized schema for automated meta-analysis of white-matter tracts literature

- arXiv: [2612.13658v1](https://arxiv.org/abs/2612.13658v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.13658v1)
- 作者: Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, Franco Pestilli
- 发布时间: 2026-12-08T18:40:24Z
- 分类: q-bio.NC, cs.CL, q-bio.QM
- 相关性评分: 6
- 主题标签: 信息抽取、大语言模型、本体与词表、文献元分析、生物医学文本

**中文摘要**

> 面向白质纤维束文献的自动化元分析，构建基于模式的LLM驱动抽取框架，融合来自图谱、TractSeg等流水线与Uberon、SNOMED CT本体的统一纤维束词表；在人工标注的痴呆主题PubMed文章数据集上评估，四个（共五个）LLM的纤维束抽取F1提升最多18%（均q<0.001），表明词表引导的LLM抽取可扩展白质研究综合。

**核心创新概述**

> 将生物医学本体与图谱词表引入LLM抽取流程，以标准化模式解决白质纤维束文献报告不一致问题。

**创新点拆解**

- 构建跨图谱、处理流水线与生物医学本体的统一纤维束词表
- 提出模式驱动的LLM抽取框架，用于白质纤维束文献的自动化元分析
- 在人工标注数据集上以统计显著性验证词表引导对多个LLM的抽取增益

**当前局限**

> 评估仅限痴呆主题的PubMed文章子集；未覆盖全文复杂表格与图注中的纤维束信息；词表覆盖度与跨主题泛化能力未系统检验。

**后续可改进方向**

- 将抽取扩展至全文、表格与图注等多模态文档区域，提升元分析信息覆盖
- 构建可迭代更新的本体词表维护机制，并评估对未登录纤维束名称的抽取鲁棒性
- 研究抽取结果的不确定性校准，以支持下游元分析的质量加权
- 在更多神经科学主题与期刊格式上验证跨领域迁移

**工程启发**

> 为特定领域文献信息抽取提供可复用的词表引导LLM范式，可迁移至其他需要标准化术语的文档解析场景。

**为什么值得关注**

> 涉及从科学文献中自动抽取结构化信息，属于文档信息抽取与领域知识标准化方法，与OCR后处理及结构化解析相关。

**原始摘要**

Coordinated communication between cortical regions relies on white matter (WM) structural
connectivity, which makes up half of human brain volume and is vital for understanding development,
aging, and disease. Advances in diffusion MRI (dMRI) and tractography allow in vivo mapping of major
WM tracts across individuals. However, rapid literature growth and a lack of standardized reporting
hinder automated information extraction. To address this, we developed a schema-based, LLM-driven WM
extraction framework featuring a harmonized tract vocabulary derived from atlases, pipelines (e.g.,
TractSeg), and biomedical ontologies (Uberon, SNOMED CT). Evaluated on a manually annotated dataset
of PubMed articles on dementia, our framework significantly improved tract extraction F1 scores by
up to 18% across four of five LLMs (all q < 0.001). This demonstrates that vocabulary-guided LLM
extraction can scale WM research synthesis, advancing large-scale meta-analysis.

---

### 5. Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools

- arXiv: [2612.14857v1](https://arxiv.org/abs/2612.14857v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.14857v1)
- 作者: Bo Yang, Konosuke Temmei, Shinji Takamune, Rui Sugeta, Miho Hashimoto, Akinori Kuriyama, Kengou Higashi, Toshiharu Sassa, Hideyuki Tanaka, Sumihiro Shirai, Hidehisa Soejima, Koichi Nakao, Shuhei Noyori, Junko Watanabe, Mieko Shimizu, Keiichirou Okamoto, Masahiro Kubo
- 发布时间: 2026-12-09T12:06:03Z
- 分类: cs.AI, cs.CL
- 相关性评分: 3
- 主题标签: 信息抽取、检索增强生成、命名实体识别、电子病历、临床决策支持

**中文摘要**

> 针对手术风险计算器输入查询自动判定问题，提出由命名实体识别与LLM抽取相关信息增强的RAG流水线：第一阶段从文本中界定相关信息范围，第二阶段基于抽取信息做输入值决策。在匿名真实医院数据上，精确率、召回率、F1分别为0.8258、0.8356、0.8073，优于直接使用LLM的最佳基线（0.6404、0.7009、0.6067）。

**核心创新概述**

> 将信息抽取与检索增强生成结合为两阶段决策流水线，用于自动确定临床风险计算器的二值输入项。

**创新点拆解**

- 两阶段设计：先基于NER与LLM界定相关文本范围，再依据抽取信息做输入决策
- 以抽取的相关信息增强RAG检索，结合相似信息与输入值示例进行检索
- 在真实匿名医院EMR数据上验证相较直接LLM基线的显著提升

**当前局限**

> 仅评测特定临床场景与有限输入项类型；两阶段误差会级联传播，未单独分析各阶段贡献；依赖单一机构数据，跨机构泛化未验证。

**后续可改进方向**

- 引入阶段级错误分析与端到端联合训练，缓解两阶段级联误差
- 扩展至更多风险计算器与多值/连续型输入项的判定
- 研究跨机构与跨电子病历系统的迁移能力及领域自适应策略
- 增加决策可解释性输出，支持临床复核与审计

**工程启发**

> 为电子病历信息的自动化结构化利用提供可落地流水线，可减少人工查阅与录入成本，具备临床信息系统集成潜力。

**为什么值得关注**

> 核心是从非结构化医疗文档中抽取与判定输入信息，属于文档信息抽取与LLM应用，与OCR后的结构化理解环节相关。

**原始摘要**

It is inefficient and expensive to have clinicians manually pull information from electronic medical
records (EMRs) and decide the inputs for systems like surgical risk calculators, such as extracting
relevant information from multiple EMR notes for deciding whether to input "yes" or "no" for
"hypertension history" or "smoking history". Recent advances in large language models (LLMs) enable
context aware extraction of relevant information from EMRs, but performance is suboptimal without
task-specific fine-tuning. We propose a novel pipeline with retrieval-augmented generation (RAG)
enhanced by related information extracted on the basis of named entity recognition (NER) and LLMs,
for determining the input queries of surgical risk calculators automatically. The proposed
methodology consists of two stages with a simple idea: the first stage identifies the scope of
relevant information from a certain text, while the second stage makes decisions based on the
information extracted in the first stage. Using anonymized real-world hospital data, we demonstrated
the effectiveness of an information-extraction-based RAG approach that identifies input values by
retrieving similar information together with examples of input values achieved precision, recall,
and f1-score of 0.8258, 0.8356, and 0.8073, respectively, outperforming the best baseline that uses
LLMs directly, which achieved 0.6404, 0.7009, and 0.6067.

---

# OCR / 文档解析研究日报（2026-12-04）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-04 01:58:31`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日四篇论文指向同一组工程信号：文档解析正从"全量识别"转向"按关系与相关性组织输出"。PaddleOCR-VL-1.8 在 0.9B 识别模型不变的前提下，用四边形版面框加几何矫正修复拍摄形变，用后继—先后联合建模替代单一阅读顺序，并在 OmniDocBench v1.6（97.44）、Real5（94.67）、17 语言 MDPBench（91.02）上取得所测最高，单张 A100 达 4.34 页/秒，说明两阶段轻量架构仍是产线主力。D²RO 从方法论上把阅读顺序拆为局部直接后继与全局相对关系，端到端单次前向完成定位与排序，且优势随版式复杂度扩大，直接挑战 PaddleOCR 式两阶段排序。Nuqta OCR 以 0.89B 与 4.75B 开放权重解决阿拉伯语变音符号幻觉，给出每 100 字母新增 0.08–0.16 个标记的可度量口径。NavOCR 则把任务收窄为导航相关文本检测，用开放地图地名弱监督在一天内完成数据到训练闭环。整体看，精度提升越来越依赖数据闭环与关系建模而非单纯放大模型。

## 二、今日趋势判断

趋势有三条主线。第一，版面表示从矩形框升级为四边形框与几何矫正，配合四点框关系推理，直接服务手机拍摄与扫描形变场景。第二，阅读顺序从单一全局排列或全对相对关系，转向分层双关系（局部后继+全局相对），并强调复杂度越高增益越大。第三，长尾能力靠数据工程而非模型扩容：PaddleOCR-VL 的去污挖掘、共识标注、定向合成、错误驱动迭代，与 Nuqta 的反事实孪生、循环定向强化学习，本质都是针对特定错误模式定向造数据。同时出现任务收窄倾向，NavOCR 明确排除广告价签等无关文本，识别目标从"看见就识别"转向"与下游任务相关才输出"。

## 三、今日论文概览

1. **PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing** | 标签：文档解析、版面分析、阅读顺序、多语言OCR、长尾字符、数据合成、轻量VLM
2. **D$^2$RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis** | 标签：文档版面分析、阅读顺序预测、端到端模型、查询式检测、四点框、鲁棒性评估
3. **NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots** | 标签：文本检测、数据集生成、机器人导航、视觉语言嵌入、开放地图、轻量模型
4. **Nuqta OCR: Open Vision-Language Models for Arabic Document OCR with Faithful Diacritics (Tashkeel)** | 标签：阿拉伯语OCR、视觉语言模型、变音符号、开放权重、强化学习、幻觉抑制、端侧部署

## 四、今天 OCR / 文档解析论文里的主要创新点

- 用四边形/四点框替代轴对齐框，并引入页面几何估计以矫正拍摄与透视形变。
- 阅读顺序采用分层双关系建模：局部直接后继与全局相对关系联合预测，再用聚合模块协调两者。
- 针对长尾错误模式定向构造训练数据，如去污挖掘、共识标注、定向合成、反事实孪生与错误驱动迭代。
- 在保持轻量识别模型（0.9B 级）的前提下提升精度与吞吐，维持单卡或端侧可部署性。
- 建立可量化的幻觉/忠实度指标，如每 100 字母新增变音标记数与变音符号 F1。
- 以弱监督信号自动构建数据集，如开放地图地名加视觉—语言嵌入过滤，替代人工筛选。
- 强化学习用于抑制解码退化，如从贪心解码重复起点分支 rollout 的循环定向训练。

## 五、后续 OCR 领域值得推进的改进方向

- 在 OmniDocBench v1.6 同一基准上，对两阶段方案（PaddleOCR-VL-1.8）与端到端方案（D²RO）做阅读顺序编辑距离与吞吐的公平对比，明确各自适用的版式复杂度区间。
- 为 PaddleOCR-VL-1.8 补充消融：分别量化四边形框加几何矫正、后继—先后联合建模，以及数据管线中共识标注、定向合成、错误驱动迭代对长尾字符与复杂表格指标的独立贡献。
- 将 D²RO 的分层双关系与 S2R 模块接入两阶段识别前端，检验端到端排序相对独立排序模块在畸变页面上的增益与延迟代价。
- 把 Nuqta 的反事实孪生与循环定向强化学习迁移到其他带变音符号文字（希伯来文、乌尔都文）以及中文生僻字场景，验证跨文种可迁移性。
- 将 NavOCR 的开放地图地名弱监督与视觉—语言相关性过滤，从机器人导航扩展到文档产线的"业务相关字段"预筛，量化过滤阈值对精确率—召回率的敏感曲线。
- 统一长尾数据合成流程的评估协议：把去污挖掘、共识标注、定向合成、错误驱动迭代拆为可复现步骤，报告每步的数据量与指标增量。
- 在高分辨率与低资源设备两端测量吞吐—精度折中曲线，补齐 4.34 页/秒在不同分辨率与批大小下的条件说明，以及 0.89B 模型在手机端长文档与表格上的内存占用。
- 改进标记级诊断指标的灵敏度，使短程训练中即可发现幻觉与循环退化，替代失效的标记存活台账类检查。
- 探索将导航相关性判定与文本检测联合训练，替代后置过滤，减少阈值调参与误判级联。

## 六、工程落地启发

- 需要处理手机拍摄与扫描形变的产线，优先评估 PaddleOCR-VL-1.8 的四边形版面加几何矫正，投入产出比高于更换识别模型。
- 对时延敏感的前端（如实时版面分析）可考虑 D²RO 单次前向完成定位与排序，省去独立排序阶段；但需实测四点框带来的计算开销。
- 阿拉伯语证件、护照等高隐私场景可直接采用 Nuqta 0.89B 开放权重离线部署，并用每 100 字母新增标记数作质量门控阈值。
- 长尾字符与少民文字不要靠换大模型解决，应按 PaddleOCR-VL 的做法建立错误驱动迭代的数据闭环，按错误类型定向合成。
- 阅读顺序评估必须纳入畸变与复杂版式场景，平整扫描件上的编辑距离不能代表真实产线表现。
- 机器人或垂直场景可借鉴 NavOCR 的任务收窄与弱监督建数据集，用紧凑检测模型替代大模型推理以降低端侧成本。
- 开放权重、公开评分器与预测（Nuqta）值得优先纳入内部基准体系，降低复现成本并与自研模型对齐口径。
- 部署前需明确吞吐报告的分辨率与批大小条件，避免用不可比的页/秒数字做容量规划。

## 七、优先关注论文

- **PaddleOCR-VL-1.8**：所测基准上精度与吞吐同时领先，且两阶段 0.9B 架构部署友好，最可能成为下一代文档数字化产线默认组件；关注其消融与更高分辨率条件。
- **D²RO**：把阅读顺序重定义为分层双关系，优势随复杂度扩大，可能改变端到端版面分析的设计范式；需跟踪其绝对编辑距离与延迟数据。
- **Nuqta OCR**：开放权重加可量化的变音符号幻觉指标，代表"忠实转写"评价口径的转变；关注其反事实孪生与强化学习在其他文字上的迁移效果。
- **NavOCR**：代表任务收窄与弱监督自动建数据集的方向，单日闭环流程对快速适配新环境有直接工程价值；需观察地图覆盖不足时的召回表现。

## 八、论文逐篇解析

### 1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing

- arXiv: [2612.04209v1](https://arxiv.org/abs/2612.04209v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.04209v1)
- 作者: Cheng Cui, Zhichao Liu, Yubo Zhang, Mengjie Wang, Jiyu Zhuang, Yizhan Huang, Changda Zhou, Yannian Fu, Qunyi Xie, Xiaolong Ma, Hongbin Zhang, Yi Yang, Lei Jia
- 发布时间: 2026-12-02T17:32:17Z
- 分类: cs.CV
- 相关性评分: 25
- 主题标签: 文档解析、版面分析、阅读顺序、多语言OCR、长尾字符、数据合成、轻量VLM

**中文摘要**

> PaddleOCR-VL-1.8 延续该系列的两阶段架构与 0.9B 识别模型，重点修复拍摄与形变页面上的版面错误，以及识别器少见的长尾内容。新版版面模型 PP-DocLayoutV4 预测四边形框，估计页面几何用于矫正，并对元素的后继关系与先后关系联合建模以确定阅读顺序。识别数据围绕生僻字、少数民族文字、复杂表格和公式，通过去污挖掘、共识标注、定向合成和错误驱动迭代重建。该系统在 OmniDocBench v1.6 得 97.44、Real5-OmniDocBench 得 94.67、17 语言 MDPBench 得 91.02、Wild-OmniDocBench 得 91.18，在所评估的专用 OCR 模型和通用多模态模型中最高；在表格、古籍、生僻字、文本行和文本检测的内部测试中排名第一，CMLOCRBench 达 0.868（1-CER），八种中国少数民族语言达 0.868（最强基线 0.703），单张 A100 上每秒解析 4.34 页，为所测系统中最快。

**核心创新概述**

> 在保持两阶段轻量架构的前提下，将版面预测从矩形框升级为四边形框并引入页面几何矫正，同时用后继与先后关系联合建模替代单一阅读顺序；识别侧以去污数据挖掘、共识标注、定向合成与错误驱动迭代构成可复用的长尾数据闭环。

**创新点拆解**

- 版面模型 PP-DocLayoutV4 预测四边形框并估计页面几何，用于拍摄与形变页面的矫正
- 阅读顺序通过联合建模后继关系与先后关系确定，而非单一序列预测
- 识别数据围绕生僻字、少数民族文字、复杂表格与公式，构建去污挖掘、共识标注、定向合成、错误驱动迭代的数据管线
- 维持 0.9B 识别模型的两阶段设计，在精度提升的同时保持单卡高吞吐

**当前局限**

> 摘要未给出与通用多模态大模型在开放域、任意版式上的对比细节；四类基准上的提升是否主要来自数据重建而非架构改动缺少消融说明；4.34 页/秒的吞吐未说明页面分辨率与批大小条件。

**后续可改进方向**

- 补充四边形框与几何矫正相对矩形框在形变页面上的消融量化
- 报告数据管线各环节（共识标注、定向合成、错误驱动迭代）对长尾字符与表格指标的独立贡献
- 在更高分辨率或更低资源设备上评估吞吐与精度的折中曲线
- 将后继—先后关系建模与端到端阅读顺序方法（如 D²RO）做同基准对比

**工程启发**

> 两阶段架构与 0.9B 识别模型对部署友好，四边形版面加几何矫正直接面向手机拍摄与扫描形变场景；多语言与少数民族文字覆盖及单卡 4.34 页/秒的吞吐使其适合批量文档数字化产线。

**为什么值得关注**

> 该工作直接面向文档解析的版面、阅读顺序与长尾识别三类核心误差，其四边形版面建模和数据重建策略对 OCR 流水线设计有直接参考价值。

**原始摘要**

PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL
series and targets the errors that remain: layout mistakes on photographed and deformed pages, and
long-tail content the recognizer rarely sees. Its new layout model, PP-DocLayoutV4, predicts
quadrilateral boxes, estimates page geometry for rectification and orders elements by jointly
modeling successor and precedence relations. The recognition data are rebuilt around rare
characters, ethnic-minority scripts, complex tables and formulas through decontaminated mining,
consensus labeling, targeted synthesis and error-driven iteration. PaddleOCR-VL-1.8 scores 97.44 on
OmniDocBench v1.6, 94.67 on Real5-OmniDocBench, 91.02 on the 17-language MDPBench and 91.18 on Wild-
OmniDocBench, the highest among the specialized OCR models and general-purpose multimodal models we
evaluate. It also ranks first on in-house tests of tables, ancient books, rare characters, text
lines and text detection, reaches 0.868 (1-CER) on CMLOCRBench, eight Chinese ethnic-minority
languages (strongest baseline 0.703), and parses 4.34 pages per second on a single A100 GPU, the
fastest among the systems we time.

---

### 2. D$^2$RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis

- arXiv: [2612.03383v1](https://arxiv.org/abs/2612.03383v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.03383v1)
- 作者: Jiyu Zhuang, Yongkun Du, Cheng Cui, Tingquan Gao, Changda Zhou, Xueqing Wang, Ting Sun, Yi Liu, Pinxuan Chen, Zhixian Li, Zhineng Chen
- 发布时间: 2026-12-02T08:20:21Z
- 分类: cs.CV
- 相关性评分: 19
- 主题标签: 文档版面分析、阅读顺序预测、端到端模型、查询式检测、四点框、鲁棒性评估

**中文摘要**

> 端到端文档版面分析在单次前向中联合完成元素定位与阅读顺序预测。作者指出阅读顺序并非单一平坦关系，而是跨不同范围与语义层级的结构化关系；现有方法将其建模为单一全局排列或所有元素对上的单一全局相对关系，把不同范围的顺序证据压到同一平面。为此提出 D²RO，在纯视觉、基于查询的分析器上构建分层双关系框架：从共享元素查询联合预测局部直接后继关系与全局相对关系，并通过 Successor-to-Relative（S2R）模块协调局部路径与全局顺序，四点框支持真实畸变下的关系推理。在一个原始场景与五个真实场景、三个难度级别、四种识别后端上，D²RO 取得最低阅读顺序编辑距离，且优势随复杂度增长而扩大。

**核心创新概述**

> 将阅读顺序重新定义为局部直接后继与全局相对关系的分层双关系，并把该原则贯穿任务定义、模型架构与解码过程；S2R 模块显式协调局部路径与全局排序。

**创新点拆解**

- 阅读顺序的任务定义从单一平坦排列改为局部后继与全局相对的分层双关系
- 在纯视觉查询式分析器上从共享元素查询联合预测两种关系
- Successor-to-Relative 模块将局部后继路径聚合为全局相对顺序
- 以四点框替代轴对齐框，支持畸变页面下的关系推理
- 在六类场景、三档难度、四种识别后端上系统评估阅读顺序鲁棒性

**当前局限**

> 摘要未给出绝对编辑距离数值与推理延迟；四点框与双关系头带来的参数量和计算开销未量化；对扫描件、手写与多栏古籍等极端版式的表现未单独说明。

**后续可改进方向**

- 报告不同难度与后端下阅读顺序编辑距离的绝对值及端到端时延
- 分析局部后继与全局相对两支的消融贡献及 S2R 的误差传播路径
- 将四点框关系推理扩展到曲线文本与严重透视畸变场景
- 与两阶段版面加排序方案在同基准上做公平对比

**工程启发**

> 端到端单次前向完成定位与排序，四点框适配真实拍摄畸变，适合对时延敏感的文档解析前端；分层双关系可作为阅读顺序模块嵌入现有版面分析器。

**为什么值得关注**

> 阅读顺序是文档解析中影响下游结构化输出的关键环节，该文对阅读顺序的建模方式与鲁棒性评估对 OCR 版面模块设计有直接借鉴意义。

**原始摘要**

End-to-end document layout analysis jointly performs element localization and reading-order
prediction (ROP) within a single forward pass and has attracted attention for its simplicity and
efficiency. ROP, as a critical subtask, arranges layout elements into an intended sequence with
human reading conventions. Existing methods model it in a single flat manner -- as one global
permutation, or as a single global relative relation over all element pairs -- collapsing order
evidence of different scopes onto one plane. However, reading order is not a single flat relation
but a structured one spanning different scopes and semantic levels. We therefore rethink reading-
order formulation in end-to-end layout analysis and characterize it hierarchically with two
relations -- a local direct-successor and a global relative relation -- capturing local step-by-step
continuity and global overall ordering, and thread this local-global dual-relation principle through
task formulation, model architecture, and decoding. Building on this, we propose D$^2$RO, a
hierarchical dual-relation framework on a purely visual, query-based analyzer: it jointly predicts
both relations from shared element queries and coordinates local paths with global order via a
Successor-to-Relative (S2R) module, while a four-point box supports relation reasoning under real-
world distortions. Across one original and five real-world scenarios, three difficulty levels, and
four recognition backends, D$^2$RO consistently attains the lowest reading-order Edit Distance, with
its advantage widening as complexity grows -- the Edit Distance reduction over the prior best method
rising from 18.99% on Easy to 41.38% on Hard; it also adapts to diverse recognition models and
improves their parsing performance.

---

### 3. NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots

- arXiv: [2612.03322v1](https://arxiv.org/abs/2612.03322v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.03322v1)
- 作者: Chaehyeuk Lee, Sehyeon Yoon, Sooyong Shin, Youngsun Je, Jinmyoung Lee, Seula Lee, Tu Vo, Sheir A. Zaheer, Chan Y. Park
- 发布时间: 2026-12-02T07:30:44Z
- 分类: cs.RO, cs.CV
- 相关性评分: 14
- 主题标签: 文本检测、数据集生成、机器人导航、视觉语言嵌入、开放地图、轻量模型

**中文摘要**

> 导航相关文本（房间名、店招、楼层标签）为移动机器人提供语义线索，但常规 OCR 系统与数据集会检测所有可见文本，包括广告与价签，产生噪声语义。人工筛选现有 OCR 数据集成本高。作者提出 NavOCR，一个无需人工筛选的导航相关文本检测数据集生成器：利用常规 OCR、开放地图资源，并以视觉—语言嵌入模型过滤，判定哪些文本实例是机器人导航中的地点标识，并从网络图像构建数据集，目标是在一天内完成从数据采集到模型训练的完整流程，以快速适配新环境与语言。在 NavOCR 生成数据上训练的紧凑模型在检测精度上优于大语言模型与开放词汇检测器，且计算效率显著更高；检测导航相关文本还能提升机器人定位与建图中语义线索的质量。

**核心创新概述**

> 以开放地图地名作为弱监督信号，结合常规 OCR 与视觉—语言嵌入过滤，自动判定导航相关文本实例，将数据集构建从人工标注转为端到端自动流水线。

**创新点拆解**

- 任务定义从全量文本检测转为导航相关文本检测，明确区分地点标识与广告价签等无关文本
- 利用常规 OCR、开放地图资源与视觉—语言嵌入模型联合过滤，无需人工筛选标注
- 构建当日完成采集到训练的快速适配流水线，支持新环境与新语言
- 验证紧凑模型在该任务上优于大语言模型与开放词汇检测器

**当前局限**

> 依赖开放地图资源覆盖度，地图稀疏或名称不一致区域可能漏检；嵌入模型的过滤阈值与误判率未量化；仅在机器人导航场景评估，未给出跨城市、跨语言的规模化结果。

**后续可改进方向**

- 量化地图覆盖不足与名称歧义对召回的影响，并引入多源地名词典补全
- 报告视觉—语言过滤的精确率—召回率权衡及阈值敏感性
- 扩展到多语言、多城市的大规模验证并测量端到端建图精度增益
- 探索将导航相关性判定与文本检测联合训练以替代后置过滤

**工程启发**

> 以紧凑检测模型替代大模型推理，适合机器人端侧部署；单日完成数据采集到训练的流程便于面向新场景快速迭代，可直接接入定位与建图的语义层。

**为什么值得关注**

> 该文将 OCR 从全量文本识别转向任务相关文本检测，并提供自动数据生成方案，对限定场景下的 OCR 数据构建与轻量部署有参考价值。

**原始摘要**

Textual cues provide important navigation-relevant semantic information like room names, store
signs, and floor labels. However, conventional optical character recognition (OCR) systems and
datasets are designed to detect all visible text, including advertisements and price tags,
regardless of their relevance to navigation tasks. This characteristic of OCR can produce noisy
semantic cues, making it difficult to identify which text is useful for robot navigation. A
straightforward solution is to curate existing OCR datasets by retaining only navigation-relevant
text and removing irrelevant annotations, but this process requires substantial manual effort. To
address this problem, we introduce NavOCR, a dataset generator for navigation-relevant text
detection that does not require manual curation. By leveraging conventional OCR, open map resources,
and filtering with a vision- language embedding model, NavOCR identifies which text instances serve
as place identifiers for robot navigation and constructs datasets from images available on the web.
NavOCR aims to complete the entire process within a single day, from data collection to model
training, enabling rapid adaptation to diverse environments and languages. Compact models trained on
datasets generated by NavOCR achieve higher detection accuracy and substantially better
computational efficiency than large language models and open vocabulary detectors. We further show
that detecting navigation-relevant text improves the quality of semantic cues used for localization
and mapping in robot navigation applications. Our code is available at https://github.com/kc-
ml2/NavOCR.

---

### 4. Nuqta OCR: Open Vision-Language Models for Arabic Document OCR with Faithful Diacritics (Tashkeel)

- arXiv: [2612.03484v1](https://arxiv.org/abs/2612.03484v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.03484v1)
- 作者: Salah AlHaismawi, Mohamed Saleh Tulib, Ahmed ElSayed Mohamed Ibrahim
- 发布时间: 2026-12-02T09:32:49Z
- 分类: cs.CV, cs.CL
- 相关性评分: 13
- 主题标签: 阿拉伯语OCR、视觉语言模型、变音符号、开放权重、强化学习、幻觉抑制、端侧部署

**中文摘要**

> Nuqta OCR 发布两个开放权重阿拉伯语文档 OCR 视觉语言模型，参数量 0.89B 与 4.75B，可将书籍、扫描件、照片、表格、证件与护照转为纯文本或含 HTML 表格的 Markdown，并能复现页面印刷的变音符号（tashkeel），在留出页上每 100 字母仅新增 0.08 与 0.16 个标记。KITAB-Bench 上 4.75B 模型宏平均字符错误率为 0.111（已发表最佳系统为 0.13），0.89B 模型为 0.132，与之持平；Misraj-DocOCR 上 4.75B 模型 MARS 为 81.0（最佳已发表系统 77.8），0.89B 模型为 76.3 并可在手机上完全离线运行。五项措施经测量有效：干净数据上的标注审计与退火、反事实孪生（同一文本以不同或无标记渲染）、在贪心解码开始重复处分支 rollout 的循环定向强化学习、将小页面放大到训练分辨率的分页规则、以及插入两个全注意力层。标记存活台账与点存活检查在短程受控实验中未显示可测量效果。与保留印刷标记的公开参照相比，Misraj-DocOCR 与 KITAB-Bench 的 SynthesizeAR 行上变音符号 F1 为 0.88 至 0.93，另两个开放系统为 0.72 至 0.78。权重、库、评分器与预测均已公开。

**核心创新概述**

> 针对阿拉伯语变音符号的忠实复现问题，提出反事实孪生数据与循环定向强化学习等训练手段，并以每百字母新增标记数作为幻觉度量，在开放权重模型上同时给出精度与离线部署两档配置。

**创新点拆解**

- 任务定义强调变音符号的忠实转写，并以每 100 字母新增标记数量化幻觉
- 反事实孪生数据：同一文本以不同或无标记渲染，用于抑制标记臆造
- 循环定向强化学习：在贪心解码开始重复处分支 rollout，针对循环退化
- 分页规则将小页面放大到训练分辨率，缓解小字号页面的识别退化
- 在模型中插入两个全注意力层以改善长程与细粒度符号建模
- 提供 0.89B 与 4.75B 两档开放权重，覆盖手机离线到服务器部署

**当前局限**

> 仅在阿拉伯语及变音符号场景验证，跨文种迁移未知；标记存活台账与点存活检查在短程实验中未见效果，说明部分诊断手段灵敏度不足；强化学习与反事实数据的具体收益幅度未在摘要中给出完整消融。

**后续可改进方向**

- 给出五项措施在 KITAB-Bench 与 Misraj-DocOCR 上的逐项消融与误差分解
- 将反事实孪生与循环定向强化学习迁移到其他带变音符号的文字（如希伯来文、乌尔都文）
- 改进标记级诊断指标，使其在短程训练中具备足够灵敏度
- 评估手机端 0.89B 模型在长文档与表格上的时延与内存占用

**工程启发**

> 开放权重加公开评分器便于复现与集成；0.89B 模型可离线运行于手机，适合证件与护照等隐私敏感场景的端侧处理；变音符号幻觉度量可直接用于阿拉伯语文档数字化产线的质量门控。

**为什么值得关注**

> 该文聚焦阿拉伯语变音符号的忠实识别与幻觉抑制，并提供端侧可用的小模型，对多语言 OCR 的字符级保真与轻量部署有直接参考价值。

**原始摘要**

We present Nuqta OCR, two open-weights vision-language models for Arabic document OCR, at 0.89B and
4.75B parameters. Both read books, scans, photos, tables, IDs and passports into plain text or
Markdown with HTML tables, and both copy the diacritics (tashkeel) printed on the page and rarely
add any: 0.08 and 0.16 invented marks per 100 letters on held-out pages. On KITAB-Bench the 4.75B
model reaches a macro character error rate of 0.111, against 0.13 for the best published system, and
the 0.89B model is level with that system at 0.132. On Misraj-DocOCR the 4.75B model reaches MARS
81.0 against 77.8 for the best published system; the 0.89B model scores 76.3 and runs fully offline
on a phone. Five steps have a measured effect: label audits with annealing on clean data,
counterfactual twins (the same text rendered with different or no marks), loop-targeted
reinforcement learning that branches rollouts where a greedy reading starts to repeat, a page rule
that enlarges small pages to the training resolution, and two inserted full-attention layers. A mark
survival ledger and a dot-survival check showed no measurable effect in short controlled runs.
Against public references that keep the printed marks, on Misraj-DocOCR and KITAB-Bench's
SynthesizeAR lines, diacritic F1 is 0.88 to 0.93, against 0.72 to 0.78 for two other open systems.
Weights, library, scorer and predictions are public.

---

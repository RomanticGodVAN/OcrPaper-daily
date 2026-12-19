# OCR / 文档解析研究日报（2026-12-19）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-19 06:08:57`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日论文围绕OCR与文档解析的实际落地问题，覆盖多语种无标签域自适应、文档模型可解释性配置、多模态记忆中的OCR贡献量化以及高利害AI生成文本图像检测基准。共性在于利用预训练模型、伪标签、多模态互补和可解释性诊断来降低标注成本并提升系统鲁棒性；工程上可直接借鉴伪标签迭代、OCR表示用于解释和记忆压缩、以及用OCR辅助构建检测基准等做法。

## 二、今日趋势判断

研究重心正从单一识别精度转向低标注成本下的域适应、模型行为可解释性、多模态信息融合效率以及面向高利害场景的鲁棒评测。伪标签与半监督训练继续在低资源语种上延伸，OCR作为结构化证据在解释、记忆和生成内容检测中扮演更核心角色，同时评测基准更强调场景覆盖与扰动鲁棒性。

## 三、今日论文概览

1. **Label-Free Adaptation of Indic Printed OCR** | 标签：OCR、印度语系文字、无标签域自适应、半监督学习、伪标签、历史文档数字化
2. **When Segmentation Shapes Explanation: A Preliminary Study of LIME Reliability in Administrative Document Image Classification** | 标签：文档图像分类、可解释性、LIME、OCR表示、RVL-CDIP、评估方法
3. **Quantifying Modality Contribution in Continuous User Memory** | 标签：多模态记忆、OCR文本、桌面代理、记忆巩固、模态融合、效率权衡
4. **A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications** | 标签：AI生成图像检测、文本丰富图像、OCR辅助标注、基准数据集、高利害场景、鲁棒性

## 四、今天 OCR / 文档解析论文里的主要创新点

- 利用预训练OCR模型生成伪标签并进行置信度筛选，实现无人工标注的跨域自适应训练。
- 将OCR输出的区域或文本作为中间表示，用于提升文档分类可解释性的稳定性。
- 量化屏幕、OCR、可访问性树等模态的互补贡献，并设计命题合并策略以压缩持续增长的记忆。
- 采用OCR辅助筛选结合人工复核构建大规模高利害文本图像检测基准，并标注提示文本与渲染文本差异。
- 在受控实验和基准评测中系统考察分割表示、扰动预算、生成模型版本等变量对模型可靠性的影响。

## 五、后续 OCR 领域值得推进的改进方向

- 研究基于伪标签不确定性和字形一致性的噪声鲁棒损失，抑制印度语系退化文档迭代自训练中的错误累积。
- 设计控制表示维度的对照实验，将OCR语义结构优势与低维效应解耦，并评估OCR噪声对LIME解释稳定性的影响。
- 开发融合OCR置信度的模态选择与记忆去重机制，在桌面代理长时程运行中控制存储增长和信息漂移。
- 扩展HiTRI基准至跨语种、跨版式和低质量扫描场景，并建立随生成模型版本持续更新的防过拟合评测协议。
- 将OCR稳定性指标纳入文档分类模型训练与模型选择流程，形成可操作的审计准则。
- 探索多语种共享表示与语种自适应路由，在零标注条件下改善低资源印度语种的印刷OCR泛化边界。

## 六、工程落地启发

- 在历史档案和多语种印刷文档数字化中，可先部署置信度筛选的迭代伪标签流程，以较低标注成本获得域适应收益。
- 为文档图像分类器选择LIME解释配置时，优先考虑OCR派生的低维表示和较小的扰动预算，以提升解释稳定性并降低审计风险。
- 桌面代理的记忆系统可优先采用可访问性树与交互元数据组合，在算力受限下平衡记忆质量与计算效率，并对OCR失败做置信度感知回退。
- 高利害文档真实性检测应使用HiTRI类基准进行训练和选型，并针对压缩、缩放、模糊等实际扰动做鲁棒性验证。
- 在伪标签迭代中需监控置信度阈值与轮次对计算开销和错误累积的影响，设定可复现的早停与人工抽检策略。

## 七、优先关注论文

- **Label-Free Adaptation of Indic Printed OCR**：零标注域自适应与伪标签筛选管线对低资源多语种历史文档数字化有直接落地价值，需关注其量化提升与退化图像上的偏差控制。
- **When Segmentation Shapes Explanation: A Preliminary Study of LIME Reliability in Administrative Document Image Classification**：揭示了OCR表示在解释稳定性上的优势部分源于低维效应，对文档模型审计配置有指导意义，但需验证跨数据集与OCR噪声条件下的泛化性。
- **Quantifying Modality Contribution in Continuous User Memory**：为桌面代理的OCR模态选型和记忆压缩提供量化依据，后续需关注真实长时程轨迹上合并策略对检索准确率与存储增长的影响。
- **A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications**：HiTRI规模大、场景覆盖广，可作为凭证合同真实性检测的评测基准，但需跟踪生成模型演进导致的时效性下降和跨语种低质OCR表现。

## 八、论文逐篇解析

### 1. Label-Free Adaptation of Indic Printed OCR

- arXiv: [2612.28429v1](https://arxiv.org/abs/2612.28429v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.28429v1)
- 作者: Akash Manna, Radha Krishna Deshpande, Ajoy Mondal, C. V. Jawahar
- 发布时间: 2026-12-17T11:27:53Z
- 分类: cs.CV, cs.AI
- 相关性评分: 20
- 主题标签: OCR、印度语系文字、无标签域自适应、半监督学习、伪标签、历史文档数字化

**中文摘要**

> 针对印度语系印刷体OCR在未见字体、退化印刷质量与复杂背景域中性能显著下降的问题，提出无需人工标注的无标签域自适应框架。该方法从预训练OCR模型出发，利用大规模无标注词图像语料生成高置信度伪标签，并通过基于置信度的筛选机制过滤噪声预测，进行迭代式半监督训练。在含多样印刷字体和多印度语种的历史退化文档上取得更优性能，适用于多语言、资源受限场景的大规模数字化项目。

**核心创新概述**

> 将迭代式半监督自训练与置信度筛选结合，用于印度语系印刷OCR的零标注跨域适应，面向历史档案退化文档。

**创新点拆解**

- 提出零人工标注的印度语系印刷OCR域自适应框架
- 采用迭代式半监督训练管线，从预训练模型逐步细化
- 设计基于置信度的伪标签筛选机制以抑制噪声预测
- 面向多样字体、多种印度语种和退化历史文档的适配设定
- 强调大规模无标注词图像语料的可扩展利用

**当前局限**

> ['摘要未给出具体数据集、基线对比与量化提升幅度', '伪标签置信度筛选可能在严重退化图像上仍引入系统性偏差', '未说明对低资源语种与未见字体的泛化边界', '迭代训练的计算开销与收敛性未量化']

**后续可改进方向**

- 研究更细粒度的伪标签不确定性估计与噪声鲁棒损失，减少退化图像上的错误累积
- 引入字符级或字形级一致性约束，提升未见字体下的识别稳定性
- 探索多语种共享表示与语种自适应路由，改善低资源印度语种表现
- 系统分析迭代轮次、筛选阈值与计算成本的权衡，给出可复现配置

**工程启发**

> 可直接用于历史档案与低资源多语种印刷文档的大规模数字化流程，降低逐域标注成本，具备较强落地价值。

**为什么值得关注**

> 该工作直接针对印刷OCR的域自适应与伪标签训练范式，与OCR鲁棒性及无标注数据利用高度相关。

**原始摘要**

Optical Character Recognition (OCR) for Indic scripts faces severe performance drops when models are
deployed in domains with unseen fonts, degraded print quality, or complex background common in
historical and low-resource archives. Annotating new data for each domain is costly and often
impractical. We present a label-free adaptation framework for Indic printed OCR requiring zero
manual annotations. Our method uses an iterative semi-supervised training pipeline, starting from a
pre-trained OCR model and refining it with high-confidence pseudo-labels from large unlabeled word-
image corpora. A confidence-based selection mechanism filters noisy predictions, enabling effective
domain adaptation even under heavy image degradation. Our adapted OCR demonstrates superior
performance on degraded, historically significant documents featuring diverse printed fonts and
multiple Indic languages. The proposed approach enables scalable and efficient OCR adaptation across
varied domains and archive conditions by eliminating the need for manual annotations. It is
particularly suited for large-scale digitization projects in multilingual, resource-constrained
settings. All code and models will be publicly released to foster further research and real-world
adoption.

---

### 2. When Segmentation Shapes Explanation: A Preliminary Study of LIME Reliability in Administrative Document Image Classification

- arXiv: [2612.28747v1](https://arxiv.org/abs/2612.28747v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.28747v1)
- 作者: Quentin Telnoff, Emanuela Boros, Mickael Coustaty, Robin Jarry, Fabrice Crohas, Antoine Doucet
- 发布时间: 2026-12-17T14:13:14Z
- 分类: cs.CV, cs.AI
- 相关性评分: 13
- 主题标签: 文档图像分类、可解释性、LIME、OCR表示、RVL-CDIP、评估方法

**中文摘要**

> 对RVL-CDIP行政文档图像分类中的LIME解释开展受控实证研究，使用ResNet-50分类器，联合考察分割方式、掩码基线、距离函数、核宽度、模型输出与扰动预算等设计选择，并从一致性、正确性与局部保真度评估解释质量。结果显示分割方式通过定义可解释表示及其维度强烈影响稳定性，扰动预算控制代理估计的变异性；粗网格与基于OCR的表示在更少扰动下即可获得稳定解释，且OCR区域与文档文本对齐，但其优势部分源于维度更低而非仅语义结构。

**核心创新概述**

> 系统联合考察LIME在文档图像上的多个配置维度，并量化分割表示维度对解释稳定性的影响。

**创新点拆解**

- 面向文档图像分类的LIME多因素受控实验设计
- 联合考察分割、掩码基线、距离函数、核宽度、输出与扰动预算
- 以一致性、正确性和局部保真度构建多维评估口径
- 比较粗网格、超像素、混合与OCR派生表示的解释稳定性
- 指出OCR表示的优势部分来自低维表示而非纯语义结构

**当前局限**

> ['仅为初步研究，局限于RVL-CDIP单一数据集与ResNet-50单一分类器', '未覆盖其他后解释方法或端到端可解释模型对比', '结论是否可迁移到其他文档类型与OCR噪声条件尚不明确', 'OCR表示的低维效应与语义效应未被进一步解耦']

**后续可改进方向**

- 在更多文档数据集与多种分类器上验证分割与扰动预算的交互规律
- 设计控制表示维度的对照实验，解耦OCR语义结构与低维效应
- 研究OCR噪声、识别错误对解释稳定性的影响
- 将解释稳定性纳入文档模型训练或模型选择流程的可操作准则

**工程启发**

> 为文档图像分类器的可解释性配置提供实践指导，可降低审计场景中解释不稳定的风险。

**为什么值得关注**

> 该研究涉及OCR派生表示在文档理解与解释中的作用，与OCR下游应用及可解释性评估相关。

**原始摘要**

Local post-hoc explanations are widely used to interpret deep document classifiers, yet their
reliability depends on design choices rarely examined jointly. We present a controlled empirical
study of LIME on RVL-CDIP using a ResNet-50 classifier, investigating segmentation, masking
baseline, distance function, kernel width, model output, and perturbation budget. We evaluate
explanations through consistency, correctness, and local fidelity properties. Segmentation strongly
affects stability by defining the interpretable representation and its dimensionality, while the
perturbation budget governs the variability of surrogate estimates. Coarse grids and OCR-based
representations achieve stable explanations with fewer perturbations than finer superpixel or hybrid
segmentations. OCR-derived regions additionally align with document text, although their observed
advantage partly reflects lower dimensionality rather than semantic structure alone. Our findings
highlight interactions between representation, sampling, and locality, providing practical guidance
for configuring LIME for document images.

---

### 3. Quantifying Modality Contribution in Continuous User Memory

- arXiv: [2612.29118v1](https://arxiv.org/abs/2612.29118v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.29118v1)
- 作者: Yurii Laba, Kyrylo Yemets, Viktor Zozulia, Yana Kurliak, Mariya Hirna
- 发布时间: 2026-12-17T16:48:13Z
- 分类: cs.AI, cs.CL, cs.HC, cs.IR
- 相关性评分: 12
- 主题标签: 多模态记忆、OCR文本、桌面代理、记忆巩固、模态融合、效率权衡

**中文摘要**

> 研究个性化桌面代理如何将连续多模态用户活动轨迹转化为紧凑且可检索的持久记忆，量化屏幕像素、OCR文本、可访问性树与交互元数据四种模态的贡献及其互补性，并比较四种命题合并策略以降低冗余、融入时间信息并控制记忆增长。结果表明屏幕与OCR是单模态中准确且稳定的来源，所有成对组合可进一步提升；可访问性树与交互元数据组合在性能与计算效率间取得最佳权衡。

**核心创新概述**

> 以量化方式比较桌面多模态观察对持久记忆的贡献，并提出模态组合与命题合并的记忆巩固方案。

**创新点拆解**

- 面向持续用户记忆的四种桌面模态贡献量化评估
- 系统性比较单模态与成对组合的性能与效率权衡
- 提出四种命题合并策略，区分冗余、更新与周期性信息
- 将时间信息纳入记忆巩固以控制增长
- 联合考量模态选择与记忆巩固对记忆质量的影响

**当前局限**

> ['摘要未给出具体数据集规模与评测指标细节', '命题合并策略对长时程记忆漂移的影响未充分刻画', 'OCR模态在屏幕内容复杂或识别失败时的稳健性未展开', '个性化隐私与用户适应性问题未讨论']

**后续可改进方向**

- 引入OCR置信度与识别失败感知的模态融合，提升记忆抽取稳健性
- 研究面向长期更新的记忆去重与版本化机制，抑制信息漂移
- 设计按任务与计算预算自适应的模态选择策略
- 在真实桌面轨迹上评估不同合并策略对检索准确率与存储增长的影响

**工程启发**

> 为桌面代理的个性化记忆系统提供模态选型与记忆压缩依据，有助于在算力受限下构建可扩展记忆。

**为什么值得关注**

> OCR文本作为核心观察模态被量化评估，与OCR在多模态记忆与代理系统中的应用直接相关。

**原始摘要**

Personalized desktop agents must transform continuous, multimodal traces of user activity into a
memory that contains enough useful information for retrieval while remaining compact over time.
However, it remains unclear which observation modalities capture the most useful user knowledge, how
complementary those modalities are, and how repeated observations should be consolidated without
losing meaningful updates or recurring behavior. Our work quantifies how different modalities
contribute to persistent memory representations and proposes methods for consolidating complementary
modality-specific information into a compact and compute-efficient combination of modalities. We
evaluate four desktop modalities: screen pixels, OCR text, accessibility trees, and interaction
metadata, individually and in combinations. We additionally compare four proposition-merging
strategies that reduce redundancy, incorporate temporal information, and control memory growth.
Because repeated observations may restate existing knowledge, reflect updates, or capture recurring
patterns, effective consolidation must distinguish redundant from novel, updated, and cyclic
information. Our results show that Screen and OCR are the most accurate and stable individual
modalities, with further gains from all pairwise combinations. At the same time, accessibility trees
combined with interaction metadata offer the best overall trade-off between performance and
computational efficiency. These findings highlight the complementary roles of modality selection and
memory consolidation: modalities determine what user knowledge is captured, while consolidation
determines what persists over time. Quantifying modality contribution together with proposition
consolidation provides a principled basis for building compact, informative user representations for
personalized and agentic information retrieval systems.

---

### 4. A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications

- arXiv: [2612.28031v1](https://arxiv.org/abs/2612.28031v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.28031v1)
- 作者: Wenpeng Mu, Xianglong Wu, Haolin Huang, Xun Li, Xinyue Xiong, Junhao Li, Yunrui Hu, Qiang Xu, Tanfeng Sun, Xinghao Jiang, Jing Zhao
- 发布时间: 2026-12-17T06:46:07Z
- 分类: cs.CV
- 相关性评分: 9
- 主题标签: AI生成图像检测、文本丰富图像、OCR辅助标注、基准数据集、高利害场景、鲁棒性

**中文摘要**

> 针对高利害场景中AI生成文本丰富图像（合同、交易记录、凭证等）检测覆盖不足的问题，提出HiTRI大规模基准，含38.8万以上图像（28万以上生成图像、10.8万以上真实图像），覆盖六类应用场景，生成子集横跨14个模型及版本。采用OCR辅助筛选与人工复核，标注提示文本与渲染文本差异，并划分检测器训练与评测集。实验显示通用数据集训练的检测器在HiTRI上平均准确率最高仅62.9%，而在HiTRI上训练后八种方法可达94.4%以上，并对压缩、缩放与模糊呈现方法依赖的敏感性。

**核心创新概述**

> 构建面向高利害文本丰富图像的大规模检测基准，并提供OCR辅助筛选与文本差异标注。

**创新点拆解**

- 提出HiTRI大规模高利害文本丰富图像基准，规模达38.8万以上
- 覆盖六类高风险应用场景与14个生成模型及版本
- 采用OCR辅助筛查结合人工复核的构建流程
- 标注提示文本与渲染文本之间的差异
- 设置明确的检测器训练与评测划分并开展九种检测器系统评测

**当前局限**

> ['文本差异标注的覆盖范围与一致性未给出量化统计', '生成模型版本持续演进可能导致基准时效性下降', '鲁棒性测试仅涉及压缩、缩放与模糊等有限扰动', '对检测器在跨语种与低质OCR条件下的表现讨论有限']

**后续可改进方向**

- 引入更系统的OCR文本一致性度量与细粒度差异标注协议
- 扩展跨语种、跨版式与低质量扫描条件下的评测子集
- 研究对生成模型新版本的持续更新与防过拟合评测设计
- 结合OCR文本证据设计检测器，提升对文本渲染异常的判别能力

**工程启发**

> 可用于凭证、合同与交易记录等高利害文档的图像真实性检测模型训练与选型，支撑风控与内容审核。

**为什么值得关注**

> 基准构建与评测依赖OCR辅助筛选及文本差异标注，与OCR在文档真实性检测中的应用相关。

**原始摘要**

Advances in image generation enable the fabrication of convincing text-rich materials, such as
contracts, transaction records, and credentials, creating opportunities for misuse in high-stakes
applications. However, general-purpose image detection benchmarks provide limited coverage of these
materials, leaving detector reliability in high-stakes text-rich settings insufficiently
characterized. To support systematic evaluation and detector development in these settings, we
introduce HiTRI (High-Stakes Text-Rich Images), a large-scale benchmark containing 388k+ images:
280k+ generated images and 108k+ real images collected from public sources. HiTRI covers six
application categories to capture diverse high-stakes use cases. The generated subset spans 14
models and versions, covering open-weight and proprietary systems and multiple releases within
selected families, enabling evaluation across diverse generation systems and model releases. We
combine OCR-assisted screening and manual review with annotations of discrepancies between prompted
and rendered text, and establish explicit partitions for detector training and evaluation.
Experiments with nine representative detectors reveal both a substantial transfer gap and the value
of target-domain training: detectors trained on a general-purpose dataset achieve at most 62.9\%
average accuracy on HiTRI, whereas training on HiTRI enables eight methods to reach at least 94.4\%.
Robustness tests reveal method-dependent sensitivity to compression, resizing, and blur, informing
detector selection for text-rich images circulated online. HiTRI complements existing benchmarks
with curated training data and systematic evaluation protocols for developing more reliable
detection in high-stakes text-rich applications. The HiTRI dataset is publicly available on
\href{https://www.modelscope.cn/datasets/Jason0123/HiTRI}{ModelScope}.

---

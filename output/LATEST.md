# OCR / 文档解析研究日报（2026-12-18）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-18 06:32:06`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日论文集中，零样本与无监督方法在OCR域适应、文档质量评估中展现潜力，多模态记忆与可解释性研究为文档理解系统提供新视角，中文语义排版与AI生成文档检测拓展了OCR的应用边界。工程上，多种方法无需标注即可部署，但需关注泛化性与效率。

## 二、今日趋势判断

文档解析研究正从依赖标注数据转向利用预训练模型内部信号与半监督学习，强调低资源适应与可解释性；同时，多模态融合与生成内容检测成为新兴热点，反映文档理解系统向更鲁棒、可信方向发展。

## 三、今日论文概览

1. **Label-Free Adaptation of Indic Printed OCR** | 标签：OCR、域适应、半监督学习、印度语系、伪标签、历史文档
2. **When Segmentation Shapes Explanation: A Preliminary Study of LIME Reliability in Administrative Document Image Classification** | 标签：LIME、可解释性、文档图像分类、OCR表示、事后解释、可靠性
3. **Zero-Shot Document Image Quality Assessment from a Vision-Language Model's Internal States** | 标签：文档图像质量评估、视觉语言模型、零样本、内部状态、OCR置信度、SmartDocQA
4. **Quantifying Modality Contribution in Continuous User Memory** | 标签：多模态记忆、OCR文本、桌面代理、模态贡献、记忆合并、个性化
5. **GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography** | 标签：语义排版、中文、矢量优化、OCR准确率、扩散模型、笔画变形
6. **A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications** | 标签：AI生成图像检测、文本丰富图像、基准、OCR辅助、高风险应用、鲁棒性
7. **LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models** | 标签：信息抽取、token级定位、多粒度学习、动态模式、决策模型、后训练、OCR后处理

## 四、今天 OCR / 文档解析论文里的主要创新点

- 利用预训练模型内部状态（如置信度、注意力）实现零样本或弱监督适应，减少对标注数据的依赖。
- 采用迭代半监督或自训练框架，结合伪标签筛选与一致性正则化提升跨域泛化能力。
- 将OCR文本作为结构化表示融入可解释性分析、信息抽取和多模态记忆，增强语义利用。
- 关注文档退化与生成内容检测，推动鲁棒性评估与基准构建。

## 五、后续 OCR 领域值得推进的改进方向

- 研究跨语系OCR域适应的伪标签质量评估与自适应阈值方法，结合不确定性估计提升历史文档识别鲁棒性。
- 开发基于VLM内部信号的可读性评估与转录错误检测联合模型，并在多语言、多版式文档上验证信号普适性。
- 探索将token级信息抽取与OCR行/版面结构联合建模，解决跨行跨度定位与动态模式扩展问题。
- 设计文档图像分类的混合可解释性表示（视觉+文本），分离降维与语义贡献，并发展自适应LIME配置。
- 构建多语言文本丰富图像检测基准，研究利用OCR文本一致性特征的专用检测器及对抗鲁棒性。
- 研究桌面代理中自适应模态选择与记忆合并算法，平衡记忆完整性与计算开销，并评估端到端任务效用。

## 六、工程落地启发

- 无标签域适应框架可低成本部署于历史档案数字化，但需验证源域与目标域差异对伪标签质量的影响。
- 零样本文档质量评估可直接集成OCR流水线，自动筛选低质量图像，无需训练或标注。
- 文档图像分类可解释性实践中，优先采用粗网格或OCR区域表示以提高LIME稳定性，但需注意其降维效应。
- 动态模式信息抽取可选用UniDecision统一决策头配合SDPT后训练，提升Macro-F1，并支持重叠跨度标注。
- 中文语义排版生成可编辑SVG时，结构保持正则化与路径选择性蒸馏能提升OCR可识别性，但计算成本较高。
- AI生成文本图像检测在高风险场景需领域内训练数据，通用检测器迁移差距大，建议构建OCR辅助的筛选流程。

## 七、优先关注论文

- **Label-Free Adaptation of Indic Printed OCR**：无需标注的域适应框架对低资源语言历史文档数字化有直接工程价值，代码模型将公开，可复现性高。
- **Zero-Shot Document Image Quality Assessment from a Vision-Language Model's Internal States**：利用VLM内部信号实现零样本质量评估，方法新颖且性能接近前沿模型，有望成为OCR流水线质量过滤组件。
- **LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models**：统一序列级与token级信息抽取，SDPT后训练提升Macro-F1，适合集成到结构化抽取系统，需关注效率与扩展性。
- **When Segmentation Shapes Explanation: A Preliminary Study of LIME Reliability in Administrative Document Image Classification**：为文档分类模型可解释性提供配置指南，OCR区域表示稳定性优势值得工程借鉴，但需注意其语义贡献分离问题。
- **A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications**：首个大规模文本丰富图像检测基准，揭示迁移差距，对防伪与内容审核系统有参考价值，多语言扩展值得期待。

## 八、论文逐篇解析

### 1. Label-Free Adaptation of Indic Printed OCR

- arXiv: [2612.28429v1](https://arxiv.org/abs/2612.28429v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.28429v1)
- 作者: Akash Manna, Radha Krishna Deshpande, Ajoy Mondal, C. V. Jawahar
- 发布时间: 2026-12-17T11:27:53Z
- 分类: cs.CV, cs.AI
- 相关性评分: 20
- 主题标签: OCR、域适应、半监督学习、印度语系、伪标签、历史文档

**中文摘要**

> 该论文提出了一种针对印度语系印刷OCR的无标签域适应框架，无需人工标注即可适应未见字体、退化印刷质量和复杂背景的文档。方法采用迭代半监督训练流程，从预训练OCR模型开始，利用大规模无标注词图像语料生成高置信度伪标签进行细化，并通过基于置信度的选择机制过滤噪声预测。实验表明，该方法在退化、历史性文档上表现优异，支持多语言印度语系，适用于资源受限环境下的大规模数字化项目。代码和模型将公开。

**核心创新概述**

> 提出了一种完全无需标注的印度语系印刷OCR域适应框架，通过迭代半监督训练和置信度筛选伪标签实现跨域适应，特别针对历史文档和复杂退化条件。

**创新点拆解**

- 设计迭代半监督训练范式，从预训练模型逐步细化，无需人工标注
- 引入基于置信度的伪标签选择机制，有效过滤噪声预测
- 针对多语言印度语系印刷文档的退化、历史字体和复杂背景进行域适应

**当前局限**

> ['依赖初始预训练模型的质量，若源域与目标域差异过大可能影响伪标签质量', '未明确说明置信度阈值的选择策略及对训练稳定性的影响', '实验主要针对印度语系，跨语系泛化能力未验证']

**后续可改进方向**

- 探索更鲁棒的伪标签筛选策略，如结合不确定性估计或一致性正则化
- 研究自适应置信度阈值调整方法，以适应不同退化程度和语言
- 将该框架扩展至其他低资源语系或手写体OCR场景

**工程启发**

> 为多语言历史档案的大规模数字化提供了一种低成本、可扩展的OCR适应方案，减少人工标注需求，适合资源受限环境部署。

**为什么值得关注**

> 直接涉及印刷OCR的域适应和无监督学习，与OCR研究中的低资源场景和模型鲁棒性主题高度相关。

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
- 主题标签: LIME、可解释性、文档图像分类、OCR表示、事后解释、可靠性

**中文摘要**

> 该论文对LIME在行政文档图像分类中的可靠性进行了初步研究，使用RVL-CDIP数据集和ResNet-50分类器，系统考察了分割方式、掩码基线、距离函数、核宽度、模型输出和扰动预算对解释一致性和局部保真度的影响。研究发现分割显著影响稳定性，粗网格和基于OCR的表示能以更少扰动获得稳定解释，且OCR区域与文档文本对齐，但其优势部分源于较低维度而非语义结构。

**核心创新概述**

> 首次联合考察LIME在文档图像分类中的多个设计选择对解释可靠性的影响，并比较了不同分割表示（超像素、粗网格、OCR区域）的效果。

**创新点拆解**

- 系统性地评估LIME在文档图像分类中的多项超参数和表示选择
- 提出使用OCR衍生区域作为可解释表示，并分析其稳定性优势
- 通过一致性、正确性和局部保真度多维度评估解释质量

**当前局限**

> ['仅针对RVL-CDIP和ResNet-50进行研究，泛化性有限', '未提出改进LIME本身的新方法，主要是经验性分析', 'OCR表示的优势部分归因于维度降低，语义贡献需进一步分离']

**后续可改进方向**

- 开发针对文档图像的自适应LIME配置方法，自动选择分割和扰动预算
- 研究结合文本语义和视觉结构的混合解释表示，超越单纯降维带来的稳定性
- 将分析扩展到更多文档分类模型和数据集，验证结论的普适性

**工程启发**

> 为文档图像分类模型的可解释性工程实践提供了配置指南，帮助选择更稳定和忠实的LIME参数，提升模型审计和调试效率。

**为什么值得关注**

> 涉及OCR衍生表示在可解释AI中的应用，与文档图像理解和OCR下游任务的可解释性相关。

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

### 3. Zero-Shot Document Image Quality Assessment from a Vision-Language Model's Internal States

- arXiv: [2612.27669v1](https://arxiv.org/abs/2612.27669v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.27669v1)
- 作者: Gwang Gook Lee, Jay Mohta, Kenan Emir Ak, Yan Xu, Dimitrios Dimitriadis
- 发布时间: 2026-12-17T00:10:25Z
- 分类: cs.CV, cs.AI
- 相关性评分: 13
- 主题标签: 文档图像质量评估、视觉语言模型、零样本、内部状态、OCR置信度、SmartDocQA

**中文摘要**

> 该论文提出了一种零样本文档图像质量评估方法，利用视觉语言模型（VLM）在转录页面时的内部信号（如输出置信度、图像注意力和层级信号）来评估可读性，无需训练质量头或提示评分。在SmartDocQA上，输出置信度的Spearman相关系数达到0.77，四种内部信号等权平均达到0.86，优于同一模型的提示评分（0.45），接近前沿模型评分（0.73）。研究还发现基准自带的OCR准确率标签已过时，所有零样本方法与其相关性较低。

**核心创新概述**

> 首次利用VLM转录过程中的内部状态（输出置信度、注意力等）进行零样本文档图像质量评估，而非直接评分图像或依赖标注数据。

**创新点拆解**

- 提出从VLM转录生成的内部信号中提取质量评估指标，无需额外训练或提示
- 设计多信号融合策略（输出置信度、图像注意力、层级信号）提升评估性能
- 揭示基准标签过时问题，并基于现代开放权重阅读器构建新可读性标签

**当前局限**

> ['依赖VLM的内部信号可获取性，不同模型架构的信号可用性和一致性需进一步验证', '评估仅基于SmartDocQA，跨数据集泛化能力未充分测试', '内部信号与人类可读性感知的对齐程度未直接验证']

**后续可改进方向**

- 探索更高效的多信号融合方法，如学习加权或轻量级校准，减少对开发集的依赖
- 将方法扩展到更多VLM架构和文档类型，验证信号普适性
- 结合OCR错误检测任务，研究内部信号对转录错误的预测能力

**工程启发**

> 提供了一种无需训练和标注的文档质量评估方案，可集成到OCR流水线中自动筛选低质量图像，提升大规模文档处理效率。

**为什么值得关注**

> 直接关联OCR转录过程中的置信度信号和文档图像质量评估，对OCR系统质量监控有实用价值。

**原始摘要**

Document Image Quality Assessment (DIQA) estimates how readable a captured document page is.
Existing methods score the image itself, with handcrafted features from the pixels, a quality
regressor trained on labels, or a vision-language model (VLM) prompted to rate the image. Instead of
scoring the image, we ask the model to read the page and judge the reliability of that transcription
from the model's own internal signals as it generates it. We hypothesize that a VLM asked simply to
transcribe a page already encodes how readable that page is. One normal transcription pass yields
per-token output confidence, image attention, and layer-wise signals, each reduced to one score per
image, with no quality head trained, no labels at inference, and no rating prompted. We evaluate on
SmartDocQA, choosing every configuration on a small labeled development split and building the
readability label from three current open-weight readers. Pooling all test images, the model's
output confidence over its first 128 generated tokens reaches a Spearman correlation of 0.77, above
the same model's prompted quality rating (0.45) and close to a frontier model's rating (0.73). An
equal-weight average of four internal signals reaches 0.86. Across six open models, output
confidence is the most stable signal (0.65 to 0.81). We also find that the OCR-accuracy label
shipped with the benchmark was produced by OCR engines run when it was released in 2015, and every
zero-shot method, ours and prompted ratings alike, scores low against it (SRCC 0.23 to 0.46).
Current readers recover more than half of the text on pages the shipped label scores zero, so we re-
ground the label on current readers.

---

### 4. Quantifying Modality Contribution in Continuous User Memory

- arXiv: [2612.29118v1](https://arxiv.org/abs/2612.29118v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.29118v1)
- 作者: Yurii Laba, Kyrylo Yemets, Viktor Zozulia, Yana Kurliak, Mariya Hirna
- 发布时间: 2026-12-17T16:48:13Z
- 分类: cs.AI, cs.CL, cs.HC, cs.IR
- 相关性评分: 12
- 主题标签: 多模态记忆、OCR文本、桌面代理、模态贡献、记忆合并、个性化

**中文摘要**

> 该论文量化了不同模态对持续用户记忆表示的贡献，并提出了将互补模态信息整合为紧凑高效组合的方法。评估了屏幕像素、OCR文本、无障碍树和交互元数据四种桌面模态及其组合，并比较了四种命题合并策略以减少冗余、融入时间信息并控制记忆增长。结果显示屏幕和OCR是准确且稳定的单模态，所有两两组合均有增益，而无障碍树与交互元数据组合在性能和计算效率间取得最佳平衡。

**核心创新概述**

> 系统量化了多模态桌面活动痕迹对用户记忆的贡献，并比较了模态组合与记忆合并策略，为个性化桌面代理的记忆设计提供实证依据。

**创新点拆解**

- 首次量化比较屏幕像素、OCR文本、无障碍树和交互元数据对用户记忆的贡献
- 提出并比较四种命题合并策略，区分冗余、更新和周期性信息
- 揭示模态组合在性能与计算效率间的权衡关系

**当前局限**

> ['实验限于桌面环境，未涵盖移动端或其他交互场景', '记忆合并策略的长期效果和可扩展性未充分验证', '用户记忆的评估指标可能未完全反映实际检索效用']

**后续可改进方向**

- 研究自适应模态选择策略，根据任务动态组合模态
- 改进记忆合并算法以更好处理时序更新和周期性模式
- 评估方法在真实个性化助理任务中的端到端效果

**工程启发**

> 为个性化桌面代理的记忆系统设计提供模态选择和合并策略的指导，有助于平衡记忆的完整性与计算开销。

**为什么值得关注**

> 涉及OCR文本作为多模态记忆输入之一，与OCR在用户活动理解和信息提取中的应用相关。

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

### 5. GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography

- arXiv: [2612.26518v1](https://arxiv.org/abs/2612.26518v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.26518v1)
- 作者: Kunchong Shi, Jing Zhang
- 发布时间: 2026-12-16T12:58:13Z
- 分类: cs.CV
- 相关性评分: 12
- 主题标签: 语义排版、中文、矢量优化、OCR准确率、扩散模型、笔画变形

**中文摘要**

> 该论文提出GlyphTune，一种用于中文语义排版的矢量优化框架，通过共享可编辑贝塞尔路径将参考几何正则化与扩散语义引导相结合。结构保持变形正则化（SPDR）在点、骨架和区域层面调节控制点、笔画核心覆盖和前景占用；路径选择性分数蒸馏（PSSD）利用角色-笔画关联选择路径子集进行角色条件掩码蒸馏。联合优化生成可编辑SVG组件，在场景和角色级图文对齐得分上达到最优，OCR准确率较ScDiff提升7.40个百分点。

**核心创新概述**

> 提出了一种耦合几何正则化与扩散语义引导的矢量优化框架，在保持汉字结构可识别性的同时实现语义排版变形。

**创新点拆解**

- 设计结构保持变形正则化（SPDR），结合点、骨架和区域级几何约束
- 提出路径选择性分数蒸馏（PSSD），利用角色-笔画关联进行条件化掩码蒸馏
- 联合优化生成可编辑SVG组件，兼顾语义表达和OCR可识别性

**当前局限**

> ['依赖角色-笔画关联的输入，关联质量影响蒸馏效果', '主要针对中文场景，其他文字系统的泛化性未验证', '优化过程计算成本较高，实时性未讨论']

**后续可改进方向**

- 自动化角色-笔画关联的生成，减少人工依赖
- 探索更轻量的优化策略以降低计算开销
- 将框架扩展到其他复杂文字系统或混合文字场景

**工程启发**

> 为中文语义排版和艺术字生成提供了可编辑矢量输出方案，提升OCR可识别性，可应用于广告设计、教育材料等场景。

**为什么值得关注**

> 涉及OCR准确率作为评估指标，并关注文字结构保持，与OCR在艺术字体和排版场景中的鲁棒性相关。

**原始摘要**

Scene-level Chinese semantic typography requires strokes to depict objects while retaining the
structural cues for character recognition. We present GlyphTune, a vector optimization framework
that couples reference-based geometric regularization with diffusion-based semantic guidance on
shared editable Bezier paths. Structure-Preserving Deformation Regularization (SPDR) combines
point-, skeleton-, and region-level geometric regularization to regulate control-point placement,
stroke-core coverage, and regional foreground occupancy, respectively. Path-Selective Score
Distillation (PSSD) uses supplied role--stroke associations to select and independently render path
subsets for role-conditioned masked distillation, restricting each local branch's direct gradients
to its selected paths. Joint optimization with scene-level diffusion guidance produces editable SVG
components. Ablations support complementary roles for core coverage and occupancy control and show
an incremental role-level alignment gain from PSSD. GlyphTune achieves the highest mean scene- and
role-level image--text alignment scores among the evaluated methods and improves OCR accuracy over
ScDiff by 7.40 percentage points. The code of GlyphTune is available at the following address:
https://github.com/JingVIPLab/GlyphTune.

---

### 6. A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications

- arXiv: [2612.28031v1](https://arxiv.org/abs/2612.28031v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.28031v1)
- 作者: Wenpeng Mu, Xianglong Wu, Haolin Huang, Xun Li, Xinyue Xiong, Junhao Li, Yunrui Hu, Qiang Xu, Tanfeng Sun, Xinghao Jiang, Jing Zhao
- 发布时间: 2026-12-17T06:46:07Z
- 分类: cs.CV
- 相关性评分: 9
- 主题标签: AI生成图像检测、文本丰富图像、基准、OCR辅助、高风险应用、鲁棒性

**中文摘要**

> 该论文介绍了HiTRI基准，用于检测高风险应用中的AI生成文本丰富图像，包含38.8万+图像（28万+生成图像和10.8万+真实图像），覆盖六类应用场景和14个生成模型。结合OCR辅助筛选和人工审核，标注提示文本与渲染文本的差异，并划分训练和评估集。实验显示，通用数据集训练的检测器在HiTRI上平均准确率最高62.9%，而HiTRI训练的八种方法可达94.4%以上，且对压缩、缩放和模糊的鲁棒性因方法而异。

**核心创新概述**

> 构建了首个大规模高风险文本丰富图像检测基准，覆盖多样生成模型和应用场景，并揭示通用检测器在此类场景下的显著迁移差距。

**创新点拆解**

- 构建HiTRI基准，包含38.8万+图像，覆盖六类高风险场景和14个生成模型
- 采用OCR辅助筛选和人工审核，标注提示与渲染文本差异
- 揭示目标域训练对检测器性能的大幅提升，并提供鲁棒性评估

**当前局限**

> ['基准主要针对英文或特定语言文本丰富图像，多语言覆盖有限', '检测器实验集中于现有方法，未提出新的检测算法', '真实图像来源和生成图像分布可能引入偏差']

**后续可改进方向**

- 扩展基准至多语言和更多文档类型，如手写体和复杂版式
- 开发针对文本丰富图像的专用检测方法，利用OCR和文本一致性特征
- 研究检测器在对抗性攻击和未知生成模型下的鲁棒性

**工程启发**

> 为高风险场景（如合同、证件）中的AI生成图像检测提供评估基准和训练数据，有助于开发更可靠的防伪和内容审核系统。

**为什么值得关注**

> 涉及OCR辅助筛选和文本丰富图像检测，与OCR在文档真实性和生成内容识别中的应用相关。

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

### 7. LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models

- arXiv: [2612.26357v1](https://arxiv.org/abs/2612.26357v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.26357v1)
- 作者: Wenzhe Gu, Jiawei Liu, Shaokang Dong, Jingze Song, Longfei Liao, Hongwei Yuan, Shangge Liu, Yukun Chen, Minjin Xie, Ziting Li, Minghang Deng, Xiyang Du, Xianhui Lin, Qian Feng, Borui Kang, Weihong Lin, Peng Zhang
- 发布时间: 2026-12-16T10:58:40Z
- 分类: cs.AI
- 相关性评分: 6
- 主题标签: 信息抽取、token级定位、多粒度学习、动态模式、决策模型、后训练、OCR后处理

**中文摘要**

> 该论文提出 LingDT-Decision-Extract，将基于候选匹配的直接决策模型扩展到 token 级成员预测，以处理动态模式下的信息抽取任务。模型通过竞争性和非竞争性决策头，在单次骨干网络前向传播中同时完成序列级判断和 token 级跨度定位。研究比较了统一决策头（UniDecision）与分离决策头（SepDecision）在联合学习序列级判断与 token 级定位时的表现，并提出了结构化决策后训练（SDPT）方法，先通过奖励引导学习优化完整抽取预测，再利用教师的标签分布细化局部成员决策。实验表明，在仅抽取监督微调下 SepDecision 在四个骨干中的三个上取得更高的抽取 Macro-F1，而加入序列级监督后排名反转，UniDecision 平均反超 3.27 分；SDPT 相比联合监督微调进一步提升了抽取 Macro-F1。

**核心创新概述**

> 将直接决策模型从候选匹配范式推进到 token 级成员预测，统一了序列级判断与 token 级跨度定位，并提出了结构化决策后训练范式。

**创新点拆解**

- 提出竞争性与非竞争性决策头，支持单目标唯一归属与跨目标重叠跨度两种标注场景。
- 设计 UniDecision 与 SepDecision 两种决策层结构，系统比较统一投影与任务特定头对多粒度联合学习的影响。
- 提出结构化决策后训练（SDPT），结合奖励引导的完整抽取优化与教师标签分布蒸馏。
- 在单次骨干前向传播中实现序列级存在性判断与 token 级位置定位。

**当前局限**

> ['实验仅覆盖四种骨干模型，未涉及更大规模或更多样化的架构。', '摘要中未报告推理延迟、吞吐量等效率指标，单次前向传播的实际开销不明确。', 'SDPT 依赖教师模型标签分布，增加了训练阶段的复杂度与对教师质量的依赖。', '未说明在低资源或跨领域动态模式下的泛化表现。']

**后续可改进方向**

- 在更多骨干架构与更大规模模型上验证 UniDecision 与 SepDecision 的排名反转现象是否稳定。
- 探索无教师或自蒸馏版本的结构化后训练，降低对额外教师模型的依赖。
- 将 token 级成员预测与 OCR 文本行/版面结构结合，研究多行、跨行跨度的定位与后处理。
- 补充推理效率与延迟评测，评估单次前向传播在端到端文档解析流水线中的实际收益。
- 研究动态模式数量增长时决策头的扩展性与重叠跨度冲突的消解策略。

**工程启发**

> 为动态模式信息抽取提供了一套可落地的统一决策框架，支持重叠跨度与单目标归属两种业务标注需求，SDPT 后训练流程可直接用于提升抽取模型的 Macro-F1，适合集成到文档解析与结构化抽取系统中。

**为什么值得关注**

> 该工作涉及 token 级跨度定位与序列级判断的联合学习，与 OCR 后处理中的关键信息抽取、动态字段匹配和跨度定位任务直接相关，其决策头设计与后训练方法可为 OCR 下游结构化解析提供参考。

**原始摘要**

Direct decision models based on candidate matching operate over explicit answer options in the
input. Information extraction under dynamic schemas poses a different problem: the model must
determine whether the source text contains a match for a given target, and how many matching spans
exist and where they occur. We introduce LingDT-Decision-Extract, which extends candidate matching
to token-level membership prediction. We develop competitive and non-competitive decision heads: the
former assigns each token to at most one target, while the latter accommodates overlapping spans
across targets. Both recover source spans in a single backbone forward pass. We investigate whether
sequence-level judgment and token-level localization benefit from jointly learning a decision-layer
matching function. Under non-competitive inside-outside (IO) labeling, we compare UniDecision, which
unifies query and key projections across granularities, with SepDecision, which uses task-specific
decision heads. With extraction-only supervised fine-tuning, SepDecision attains higher extraction
Macro-F1 on three of four backbones; sequence-level supervision reverses the ranking on all three.
Averaged across the four backbones, UniDecision moves from a 1.88-point deficit to a 3.27-point
advantage. We further propose Structured Decision Post-Training (SDPT), which first optimizes
complete extraction predictions via reward-guided learning and then refines local membership
decisions using a teacher's label distributions. Relative to joint supervised fine-tuning, SDPT
improves extraction Macro-F1 and Micro-F1 by averages of 3.24 and 3.01 points across eight
configurations of the 4B and Tiny backbones. Although both stages train exclusively on extraction
data and select models by extraction performance, mean single-choice accuracy improves in all eight
configurations, with an average gain of 0.57 points.

---

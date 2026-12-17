# OCR / 文档解析研究日报（2026-12-17）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-17 07:14:08`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日论文围绕OCR与文档解析呈现三条主线：一是模块化OCR利用网页抓取数据在资源效率上抗衡甚至超越LVLM，为低成本部署提供新路径；二是VLM依赖上游定位提示（如边界框）的安全漏洞被揭示，亟需通用防御机制；三是信息抽取与文档解析向动态模式、多粒度决策和端到端自动化发展，同时文本渲染与OCR保真度的结合成为生成式文档处理的新兴方向。

## 二、今日趋势判断

整体趋势显示，文档解析系统正从单一模型向模块化、混合架构和智能体工作流演进；数据来源从人工标注转向网页抓取和合成增强；安全与鲁棒性成为关注焦点；OCR与视觉语言模型、矢量图形生成、信息抽取的深度融合加速。

## 三、今日论文概览

1. **Modular OCR Using Web Scraping Data** | 标签：OCR、模块化OCR、网页抓取数据、LVLM、数据增强、资源效率
2. **Inverse Grounding Under Attack: The Recurrent State of VLMs as a Security Surface** | 标签：VLM安全、逆向接地、边界框攻击、循环状态、免训练防御、文档理解
3. **GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography** | 标签：中文语义排版、笔画变形、矢量优化、扩散模型、OCR准确率、SVG生成
4. **HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction** | 标签：思想图谱、LLM、定量历史分析、信息抽取、可溯源、数字人文
5. **LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models** | 标签：信息抽取、动态模式、令牌级预测、决策模型、后训练、文档解析
6. **LLM-Agent Workflow for Automated Code-Compliant Preliminary Excavation Support Design with Cost-Effective Optimization** | 标签：LLM智能体、信息抽取、基坑支护设计、知识驱动、自动化设计、工程文档
7. **Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering** | 标签：自回归视觉生成、文本渲染、向量量化、潜空间映射、扩散模型先验、OCR文本保真度、文档图像生成

## 四、今天 OCR / 文档解析论文里的主要创新点

- 利用网页抓取和智能增强构建多样化训练数据，降低模块化OCR对人工标注的依赖。
- 将上游定位提示（如边界框）视为安全接口并设计免训练防御，提升VLM在文档阅读中的鲁棒性。
- 采用矢量路径优化与扩散先验结合，实现可控笔画变形并提升OCR对变形文字的识别率。
- 通过学者校准协议和可计算特征表示，将信息抽取结果组织为可溯源的思想图谱。
- 将候选匹配范式扩展到令牌级成员预测，支持动态模式下的信息抽取。
- 编排领域知识（Agent Skills）与确定性计算工具，实现从勘察报告到设计图纸的端到端自动化。
- 采用即插即用的离散到连续潜空间映射，在不重训AR模型的情况下提升文本渲染的OCR保真度。

## 五、后续 OCR 领域值得推进的改进方向

- 扩展网页数据源至真实公共网站，结合领域自适应和弱监督学习，提升模块化OCR在真实场景下的泛化能力。
- 研究不依赖特定骨干架构的通用防御机制，在输入预处理或注意力层实现边界框提示的验证与过滤。
- 将语义排版与OCR反馈闭环结合，自动优化笔画变形参数以提升变形文字的识别鲁棒性。
- 开发协议自动校准方法，降低思想图谱构建对领域学者人工介入的依赖，并扩展至多语言历史文献。
- 将令牌级动态模式抽取方法扩展到多模态文档输入，融合OCR文本与视觉布局信息进行联合抽取。
- 构建勘察报告从扫描版到结构化信息的端到端OCR解析模块，与智能体工作流无缝集成。
- 设计轻量化潜映射分支与自适应残差注入机制，降低D2CM推理开销并增强跨分词器泛化能力。
- 建立分层OCR文本渲染基准（按字号、字体、排版复杂度），系统评估生成式文档图像的文本保真度。

## 六、工程落地启发

- 在资源受限场景下，模块化OCR流水线结合网页抓取数据可作为LVLM的高效替代方案。
- 部署VLM文档阅读系统时需对上游边界框提示进行完整性校验或内容扰动防御，以降低安全风险。
- 语义排版生成的SVG可直接编辑，为艺术字设计提供结构化输出，并间接提升OCR识别率。
- 学者校准的信息抽取框架可产出可溯源的知识图谱，适用于数字人文等对证据链要求高的场景。
- 令牌级决策头支持动态模式抽取，单次前向传播即可恢复跨度，便于集成到文档解析流水线。
- LLM智能体编排领域知识和确定性计算工具，可大幅缩短工程设计周期，但需保证输入报告的结构化质量。
- D2CM作为后处理模块可低成本提升自回归视觉生成模型的文本渲染OCR准确率，适合文档图像合成场景。

## 七、优先关注论文

- **Modular OCR Using Web Scraping Data**：模块化OCR在资源效率和鲁棒性上展现竞争力，其网页数据构建方法可能改变低成本OCR的训练范式。
- **Inverse Grounding Under Attack: The Recurrent State of VLMs as a Security Surface**：首次揭示上游定位提示的安全攻击面，防御方法虽依赖特定架构，但问题定义对文档理解系统部署具有普遍警示意义。
- **GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography**：将矢量优化与扩散引导结合，兼顾语义表达与OCR可识别性，为变形文字生成与识别提供新思路。
- **HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction**：学者校准协议与可溯源思想图谱为历史文献信息抽取树立高质量标杆，其协议自动化值得跟踪。
- **LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models**：令牌级成员预测支持动态模式抽取，统一决策层设计和后训练方法对文档解析中的信息抽取有直接借鉴价值。
- **LLM-Agent Workflow for Automated Code-Compliant Preliminary Excavation Support Design with Cost-Effective Optimization**：智能体编排领域知识与计算工具实现端到端设计，展示了文档解析与工程决策自动化的结合潜力，但需关注样本规模限制。
- **Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering**：即插即用的潜空间映射在不重训AR模型下显著提升OCR文本保真度，为文档图像生成提供低成本增强方案。

## 八、论文逐篇解析

### 1. Modular OCR Using Web Scraping Data

- arXiv: [2612.24110v1](https://arxiv.org/abs/2612.24110v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.24110v1)
- 作者: Guy Gisfan, Eli O. David, Nathan S. Netanyahu
- 发布时间: 2026-12-15T09:45:37Z
- 分类: cs.CV
- 相关性评分: 20
- 主题标签: OCR、模块化OCR、网页抓取数据、LVLM、数据增强、资源效率

**中文摘要**

> 本文探讨了传统模块化OCR流水线与大型视觉语言模型（LVLM）在鲁棒性、准确性和资源效率方面的对比。作者提出利用网络生成的数据集（通过网页抓取和智能增强）来训练模块化OCR系统，强调网页内容具有丰富的布局、风格和语言多样性。实验表明，尽管训练数据仅来自设计网站模板而非真实公共网站，该OCR流水线仍能达到与最先进LVLM竞争甚至更优的结果，并在噪声和扭曲场景下表现更佳，同时训练和推理所需的计算资源更少。

**核心创新概述**

> 提出利用网页抓取数据结合智能增强来构建多样化的OCR训练数据集，并针对模块化OCR训练需要精确词定位的特点，探索了从网站截图获取训练数据的新途径。

**创新点拆解**

- 提出基于网页抓取和智能增强的模块化OCR训练数据生成方法，利用网页布局、样式和语言多样性。
- 针对模块化OCR训练需求，设计了从网站截图进行精确词定位的数据获取流程。
- 系统对比了模块化OCR与LVLM在鲁棒性、准确性和资源效率上的表现，验证了模块化管道在资源受限场景下的优势。

**当前局限**

> ['训练数据仅来源于设计网站模板，而非真实公共网站，数据分布的泛化性有待进一步验证。', '未详细说明智能增强的具体策略及其对不同OCR子任务（检测、识别）的影响。', '实验评估主要集中于与LVLM的对比，缺乏与其它模块化OCR方法的横向比较。']

**后续可改进方向**

- 扩展网页数据来源至真实公共网站，并研究领域自适应方法以提升模型在真实场景下的泛化能力。
- 探索更精细的词级定位标注方法，降低网页截图数据标注成本，并研究弱监督或自监督训练范式。
- 将模块化OCR流水线与LVLM进行混合架构设计，在保持效率的同时提升对复杂布局和罕见字符的鲁棒性。

**工程启发**

> 为资源受限环境下的OCR系统部署提供了低成本、高效率的解决方案，证明了模块化OCR在特定场景下可替代LVLM，具有较高的工程实用价值。

**为什么值得关注**

> 直接涉及OCR训练数据构建、模块化OCR与LVLM的对比，以及资源效率问题，与OCR文档解析研究密切相关。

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

### 2. Inverse Grounding Under Attack: The Recurrent State of VLMs as a Security Surface

- arXiv: [2612.25271v1](https://arxiv.org/abs/2612.25271v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.25271v1)
- 作者: Mikhail Tregubov, Pavel Kuznetsov, Yaroslav Starikov
- 发布时间: 2026-12-15T10:52:27Z
- 分类: cs.CR, cs.CV, cs.LG
- 相关性评分: 17
- 主题标签: VLM安全、逆向接地、边界框攻击、循环状态、免训练防御、文档理解

**中文摘要**

> 本文研究了视觉语言模型（VLM）在文档阅读中依赖上游提供的定位提示（如OCR或布局模型给出的边界框）所带来的安全问题，称为“逆向接地”。攻击者仅控制边界框的四个整数即可显著降低VLM的问答准确率（如Qwen3.5-9B的ANLS从0.83降至0.41）。作者分析了边界框通过“权威性”和“内容”影响模型输出的机制，并提出一种无需训练的、保持范数的内容置换防御方法，在混合骨干网络的循环状态层面进行干预，保留正确边界框的益处同时减轻攻击损害。

**核心创新概述**

> 首次将VLM对上游定位提示的依赖定义为安全接口，并揭示了攻击者通过操纵边界框坐标即可破坏模型性能的机制，提出基于循环状态置换的免训练防御。

**创新点拆解**

- 定义“逆向接地”概念，将上游边界框提示视为VLM的安全攻击面。
- 分析边界框的权威性与内容对模型输出的不同影响路径，指出模型内部缺乏逐项信任信号。
- 提出一种训练无关的、保持范数的内容置换防御，在混合骨干的循环状态中对提示内容进行重排，保留权威性并降低内容信息量。

**当前局限**

> ['防御方法依赖于具有显式循环状态的混合骨干架构（如线性注意力层），对纯Transformer架构的适用性未验证。', '自适应攻击下仍保留62%的益处并恢复73%的损害，防御效果尚不完美。', '实验主要针对文档问答任务，对其他多模态任务的泛化性有待评估。']

**后续可改进方向**

- 研究不依赖特定骨干架构的通用防御机制，例如在输入预处理或注意力层进行提示验证与过滤。
- 探索可学习的提示信任度估计模块，使模型能够逐项判断边界框内容的可靠性。
- 将防御扩展到更多样化的文档解析任务（如表格理解、图表问答）和更多VLM架构中。

**工程启发**

> 揭示了OCR/布局模型输出作为上游提示时的安全风险，为构建鲁棒的文档理解系统提供了防御思路，对实际部署中的安全防护有参考价值。

**为什么值得关注**

> 涉及OCR/布局模型输出与VLM的交互安全，属于文档解析系统安全性的重要研究方向。

**原始摘要**

A vision-language model reading a document is routinely handed a localisation hint - a bounding box
from an OCR or layout model upstream, or from an annotator - and treats it as evidence it did not
verify. We call reading such a box inverse grounding and show that it is a security interface: an
attacker who controls only those four integers breaks answers a VLM gives correctly without a box:
on Qwen3.5-9B its ANLS falls from 0.83 with the correct box to 0.41. A box acts through its
authority, which a correct and a random box share and an attack raises, and its content, which
decides whether it helps or hurts; no signal we found inside the model tells per item which content
to trust, so filtering boxes does little better than dropping them. We therefore defend inside the
model. In hybrid backbones, whose linear-attention layers carry an explicit recurrent state, the
hint is written at the keys of its own tokens and its influence reaches later reads only through
their span, where authority is one direction and content a low-rank rest. A training-free, norm-
preserving permutation of the content, drawn afresh per request, keeps the authority and makes the
content less informative: the hint is moved rather than erased, and a correct box still helps.
Against an adaptive attacker re-run on the defended model, on the same backbone it keeps 62% of the
benefit while recovering 73% of the damage.

---

### 3. GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography

- arXiv: [2612.26518v1](https://arxiv.org/abs/2612.26518v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.26518v1)
- 作者: Kunchong Shi, Jing Zhang
- 发布时间: 2026-12-16T12:58:13Z
- 分类: cs.CV
- 相关性评分: 12
- 主题标签: 中文语义排版、笔画变形、矢量优化、扩散模型、OCR准确率、SVG生成

**中文摘要**

> 本文提出GlyphTune，一个用于中文语义排版的矢量优化框架，旨在控制笔画变形以在保持字符可识别结构的同时描绘物体。该方法在共享的可编辑贝塞尔路径上耦合了基于参考的几何正则化与基于扩散的语义引导。结构保持变形正则化（SPDR）结合点、骨架和区域级几何正则化；路径选择性分数蒸馏（PSSD）利用角色-笔画关联选择路径子集进行角色条件掩码蒸馏。实验表明GlyphTune在场景级和角色级图文对齐得分上优于对比方法，并将OCR准确率较ScDiff提升7.40个百分点。

**核心创新概述**

> 提出一个矢量优化框架，通过几何正则化与扩散语义引导的联合优化，实现可控的笔画变形，生成可编辑的SVG组件，兼顾语义表达与字符可识别性。

**创新点拆解**

- 设计结构保持变形正则化（SPDR），从点、骨架和区域三个层面约束控制点位置、笔画核心覆盖和前景占据。
- 提出路径选择性分数蒸馏（PSSD），利用角色-笔画关联对路径子集进行独立渲染和掩码蒸馏，实现角色条件语义引导。
- 将场景级扩散引导与可编辑矢量路径优化结合，生成可编辑的SVG语义排版结果，并验证了OCR准确率的提升。

**当前局限**

> ['方法依赖于预先提供的角色-笔画关联，自动化获取该关联的流程未详细说明。', '评估主要针对中文语义排版，对其他文字系统（如拉丁字母）的适用性未验证。', '扩散引导的计算成本可能较高，实时性未讨论。']

**后续可改进方向**

- 研究自动或半自动的角色-笔画关联学习方法，减少人工标注依赖。
- 将框架扩展到多语言和多文字系统的语义排版，并评估跨语言泛化能力。
- 优化扩散引导的效率，探索轻量化蒸馏或加速采样策略以支持交互式应用。

**工程启发**

> 为中文语义排版提供了一种可编辑、结构可控的矢量生成方法，可应用于艺术字设计、广告排版等场景，并间接提升OCR对变形文字的识别率。

**为什么值得关注**

> 涉及中文文字形变与OCR识别准确率，与OCR文档解析中的文字识别鲁棒性相关。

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

### 4. HistCaliper: A Scholar-Calibrated LLM Framework for Quantitative Historical Analysis via Idea Graph Induction

- arXiv: [2612.24578v1](https://arxiv.org/abs/2612.24578v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.24578v1)
- 作者: Yating Pan, Qi Su, Jun Wang
- 发布时间: 2026-12-15T14:40:40Z
- 分类: cs.CL
- 相关性评分: 9
- 主题标签: 思想图谱、LLM、定量历史分析、信息抽取、可溯源、数字人文

**中文摘要**

> 本文提出HistCaliper，一个由学者校准的LLM驱动框架，用于大规模思想图谱归纳和定量历史分析。针对现有工作将思想操作化为词汇形式、局限于信息抽取或历时案例研究、且难以溯源的问题，该框架在领域学者协调的研究协议指导下，从历史文本中归纳出基于来源的思想图谱，并组织为具有可计算特征的宏观表示。在跨越2500年的中文和拉丁文经典上应用，在人工标注的金标准基准上显著优于通用和领域特定的信息抽取及LLM提示基线，实体和证据F1分别提升6.2和10.0点，关系F1翻倍以上。

**核心创新概述**

> 提出学者校准的LLM驱动框架，将思想图谱归纳与定量历史分析结合，支持长时段历史模式的发现与溯源。

**创新点拆解**

- 构建学者校准的研究协议，指导LLM从历史文本中归纳基于来源的思想图谱。
- 设计宏观层面的可计算特征表示，支持长时段历史模式的定量发现。
- 在中文和拉丁文经典上验证，实体、证据和关系抽取F1显著优于基线，并提供可溯源的计算证据。

**当前局限**

> ['框架依赖于领域学者制定的研究协议，跨领域迁移可能需要重新校准。', '评估主要集中于思想史文本，对其他类型历史文献（如档案、碑刻）的适用性未充分验证。', '摘要未详细说明计算特征的具体定义和长时段模式的分析方法。']

**后续可改进方向**

- 探索协议自动校准或半自动生成方法，降低对领域学者人工介入的依赖。
- 扩展至多语言、多类型历史文献，并研究跨语言思想图谱对齐方法。
- 将思想图谱与OCR/文档解析流程集成，实现从原始扫描文献到可计算图谱的端到端处理。

**工程启发**

> 为数字人文研究提供了可溯源、可计算的定量分析工具，对历史文献的信息抽取与知识组织具有工程参考价值。

**为什么值得关注**

> 涉及历史文献的信息抽取与结构化，与OCR文档解析后的知识提取任务相关。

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

### 5. LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models

- arXiv: [2612.26357v1](https://arxiv.org/abs/2612.26357v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.26357v1)
- 作者: Wenzhe Gu, Jiawei Liu, Shaokang Dong, Jingze Song, Longfei Liao, Hongwei Yuan, Shangge Liu, Yukun Chen, Minjin Xie, Ziting Li, Minghang Deng, Xiyang Du, Xianhui Lin, Qian Feng, Borui Kang, Weihong Lin, Peng Zhang
- 发布时间: 2026-12-16T10:58:40Z
- 分类: cs.AI
- 相关性评分: 6
- 主题标签: 信息抽取、动态模式、令牌级预测、决策模型、后训练、文档解析

**中文摘要**

> 本文提出LingDT-Decision-Extract，将基于候选匹配的直接决策模型扩展到动态模式下的信息抽取，通过令牌级成员预测判断源文本是否包含目标匹配及其位置。作者设计了竞争性和非竞争性决策头，分别处理每个令牌至多属于一个目标和允许跨目标重叠跨度的情况，并在单次骨干前向传播中恢复源跨度。研究比较了统一决策层（UniDecision）与任务特定决策头（SepDecision）在联合学习序列级判断和令牌级定位时的表现，并提出结构化决策后训练（SDPT）方法，先通过奖励引导学习优化完整抽取预测，再用教师标签分布细化局部成员决策。

**核心创新概述**

> 将候选匹配范式扩展到令牌级成员预测，实现动态模式下的信息抽取，并系统研究了序列级与令牌级联合学习的决策层设计。

**创新点拆解**

- 提出令牌级成员预测的决策头设计，支持竞争性和非竞争性两种模式，单次前向传播恢复源跨度。
- 比较UniDecision与SepDecision在不同监督设置下的表现，揭示序列级监督对决策层设计排序的影响。
- 提出结构化决策后训练（SDPT），结合奖励引导的完整预测优化与教师标签分布蒸馏，提升抽取Macro-F1。

**当前局限**

> ['实验主要在四个骨干模型上进行，未涵盖更大规模或更多样化的LLM架构。', '动态模式抽取的评估数据集和任务类型未在摘要中详细说明，泛化性证据有限。', 'SDPT的训练成本与推理开销未讨论。']

**后续可改进方向**

- 将方法扩展到多模态文档输入，结合OCR文本与视觉布局信息进行动态模式抽取。
- 研究更高效的联合训练范式，减少对序列级标注的依赖，探索弱监督或自监督设置。
- 在更多领域和语言上评估动态模式抽取的鲁棒性，并分析错误传播机制。

**工程启发**

> 为动态模式信息抽取提供了统一的令牌级决策框架，可应用于文档解析中的实体抽取、关系抽取等任务，具有较好的工程可集成性。

**为什么值得关注**

> 涉及信息抽取与文档结构化，与OCR文档解析后的信息提取任务直接相关。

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

### 6. LLM-Agent Workflow for Automated Code-Compliant Preliminary Excavation Support Design with Cost-Effective Optimization

- arXiv: [2612.25975v1](https://arxiv.org/abs/2612.25975v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.25975v1)
- 作者: Wen-Bo Chen, Jian-Da Deng, Yeui-Lung Lei, Pan Zhang, Dong Su, Wan-Huan Zhou, Xiang-Sheng Chen
- 发布时间: 2026-12-16T06:20:54Z
- 分类: cs.CE, cs.AI
- 相关性评分: 6
- 主题标签: LLM智能体、信息抽取、基坑支护设计、知识驱动、自动化设计、工程文档

**中文摘要**

> 本文提出PIT（基坑支护智能团队），一个知识驱动的LLM智能体工作流，用于自动化初步基坑支护系统设计。从岩土工程勘察报告中，PIT自动完成场地信息抽取、符合规范的方案生成、基于粒子群优化的成本优化、基于多准则决策的方案推荐、设计图纸生成和报告编制。领域知识通过任务特定的Agent Skills逐步传递，智能体编排确定性计算工具进行稳定性和变形验算及成本优化。在20份勘察报告上用两个独立开发的LLM评估，抽取F1超过0.98，设计通过率超过94%，图纸准确率超过97%，初步设计耗时约1小时，而人工需2-3个工作日。消融实验表明可靠性主要源于知识和计算围绕模型的组织方式，而非模型本身。

**核心创新概述**

> 提出知识驱动的LLM智能体工作流，将领域知识以Agent Skills形式逐步注入，并编排确定性计算工具完成规范合规的基坑支护设计全流程。

**创新点拆解**

- 设计任务特定的Agent Skills机制，逐步传递领域知识，实现知识驱动的方案生成。
- 智能体编排粒子群优化和多准则决策等确定性计算工具，完成成本优化与方案推荐。
- 实现从勘察报告信息抽取到设计图纸和报告生成的端到端自动化流程，并验证了高抽取F1和设计通过率。

**当前局限**

> ['评估仅基于20份勘察报告，样本规模有限，统计显著性未讨论。', '方法针对基坑支护设计这一特定工程领域，向其他工程设计的迁移需重新组织知识和工具。', '摘要未说明图纸生成的具体技术路线和错误处理机制。']

**后续可改进方向**

- 扩展评估数据集规模并涵盖更多地质条件和工程场景，验证工作流的鲁棒性。
- 研究知识组织方式的自动化构建方法，降低Agent Skills的人工编写成本。
- 将勘察报告的信息抽取模块与OCR/文档解析技术结合，支持从扫描版报告直接输入。

**工程启发**

> 展示了LLM智能体在工程设计中编排确定性工具和领域知识的可行性，可显著缩短设计周期，具有较高的工程应用潜力。

**为什么值得关注**

> 涉及勘察报告的信息抽取与文档解析，以及自动化设计报告生成，与OCR文档解析在工程领域的应用相关。

**原始摘要**

Excavation support system (ESS) design is a technically demanding, time-consuming, multi-stage task.
This paper presents PIT (Pit-support Intelligent Team), a knowledge-driven LLM-agent workflow for
preliminary ESS design. From a geotechnical investigation report, PIT automates site information
extraction, code-compliant scheme generation, Particle Swarm Optimization-based cost optimization,
multi-criteria decision-making-based scheme recommendation, design drawing generation, and report
compilation. Domain knowledge is delivered progressively through task-specific Agent Skills, and the
agents orchestrate deterministic calculation tools for stability and deformation checking and cost
optimization. Evaluated on 20 geotechnical investigation reports with two independently developed
LLMs, PIT achieved extraction F1 scores above 0.98, design pass rates above 94%, and drawing
accuracies above 97%, completing preliminary design in approximately 1 h versus 2-3 working days
manually. An ablation study indicates this reliability derives primarily from how knowledge and
computation are organized around the model, rather than the model itself.

---

### 7. Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering

- arXiv: [2612.24132v1](https://arxiv.org/abs/2612.24132v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.24132v1)
- 作者: Songjie Wu, Jingru Tan, Dongxing Mao, Alex Jinpeng Wang
- 发布时间: 2026-12-15T09:58:54Z
- 分类: cs.CV, cs.AI
- 相关性评分: 6
- 主题标签: 自回归视觉生成、文本渲染、向量量化、潜空间映射、扩散模型先验、OCR文本保真度、文档图像生成

**中文摘要**

> 论文针对自回归（AR）视觉生成模型在文本渲染上弱于扩散模型的问题，指出现有方法依赖改进视觉分词器并需重训或适配AR骨干。作者提出即插即用的离散到连续潜空间映射框架D2CM，将分词器内部VQ域特征通过ControlNet式残差通路注入冻结的扩散骨干，在不修改预训练AR模型与分词器的情况下缓解重建瓶颈。实验在Janus Pro、TAR-7B、Lumina-mGPT及LlamaGenVQ、ChameleonVQ上进行，称持续提升OCR导向的文本保真度，例如Janus Pro在512分辨率下OCR准确率由56.62%提升至80.10%。

**核心创新概述**

> 提出不改动AR骨干和分词器的后处理潜空间映射范式，将VQ离散特征的细节补入连续VAE潜空间，用冻结扩散模型先验替代重训分词器或AR模型。

**创新点拆解**

- 提出D2CM即插即用潜映射框架，把VQ域内部特征映射到连续VAE潜空间以补偿矢量量化造成的局部细节丢失
- 采用ControlNet式残差通路向冻结扩散骨干注入VQ域特征，仅训练后处理映射分支，避免AR骨干微调
- 将AR生成输出的离散token问题转化为连续潜空间精修任务，保持原有AR模型与分词器接口不变

**当前局限**

> 仍依赖额外的冻结扩散骨干和后处理分支，推理链路更长；OCR收益主要在特定分辨率与测试集上报告；对结构化排版、小字号文本和复杂背景的鲁棒性仍需系统评估；VQ域特征选择与跨分词器泛化细节尚未充分展开。

**后续可改进方向**

- 研究更轻量的潜映射分支与蒸馏式扩散先验，降低额外扩散骨干带来的推理开销
- 探索可自动选择VQ域补充特征或自适应残差注入的机制，以提升不同分词器和AR模型的跨模型泛化
- 将D2CM与版面感知解码、字符级约束或OCR反馈结合，针对小字号、密集文本和复杂背景增强文本保真度
- 构建更全面的OCR文本渲染基准，按字号、字体、排版复杂度和分辨率分层报告误差与失败模式

**工程启发**

> 提供无需重训AR模型或重新设计分词器的文本渲染增强方案，训练成本较低、接口侵入性小，适合作为现有自回归视觉生成系统的后处理模块，用于OCR场景下的高保真文本生成与文档图像合成。

**为什么值得关注**

> 该工作直接针对视觉生成中的OCR文本渲染可靠性问题，提出保留文本局部细节的潜空间映射方案，与OCR相关的生成式文档图像合成、文本保真度评估和视觉tokenizer瓶颈研究高度相关。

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

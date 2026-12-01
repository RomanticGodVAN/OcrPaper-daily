# OCR / 文档解析研究日报（2026-12-01）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-01 17:21:09`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 本期六篇论文显示，OCR 与文档解析的研究重心正从“识别得更准”转向“在大模型前更省、更稳地筛出证据”：SieveVL 用亚十亿参数的非自回归筛选器完成重排序、区域定位与视觉 token 剪枝，AdaNav 用文档树导航替代嵌入检索以减少送入 VLM 的页面数，两者都在冻结大模型前插入轻量证据筛选层；PRISM 以脚本无关的几何表示提升多语言表格结构识别的跨脚本泛化；长度外推分析则提示注意力架构本身对长文档证据排序有独立影响。工程上可优先关注筛选层与树式导航的组合，但需把版面解析与 OCR 的误差传播作为鲁棒性设计的核心约束。

## 二、今日趋势判断

文档理解系统的研究焦点正从单模型识别能力转向大模型前的证据筛选与上下文预算控制：SieveVL 与 AdaNav 分别以重排序定位和树导航减少送入冻结阅读器的视觉 token，体现“小模型筛选、大模型阅读”的分工趋势。多语言表格解析方面，PRISM 尝试用脚本无关的几何表示替代文本线索依赖。同时，关于长度外推的机制分析表明注意力架构与位置编码对长程证据排序的影响可解耦，为长文档模型选型提供依据。整体看，证据稀疏化、多语言版面几何建模与长上下文证据排序是本周期三条主线。

## 三、今日论文概览

1. **SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation** | 标签：多模态RAG、证据重排序、区域定位、文档理解、视觉token剪枝
2. **AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding** | 标签：长文档理解、文档树导航、多模态智能体、视觉问答、查询自适应检索
3. **PRISM: Pan-Script Table Structure Recognition by Invariant Spatial Modeling** | 标签：表格结构识别、多语言文档解析、表格重建、几何表示学习、基准数据集
4. **Explaining Length Extrapolation Across Attention Architectures** | 标签：长度外推、位置编码、注意力架构、长上下文检索、机制分析
5. **PlaySyn: Mining Creative Patterns for Image Editing Data and Evaluation** | 标签：图像编辑数据、创意模式挖掘、数据筛选、OCR质量校验、评测基准
6. **Wowool: High-Throughput Deterministic Symbolic NLP with Multi-Language C-ABI and Project Panama FFM Interoperability** | 标签：符号化NLP、信息抽取、有限状态转换器、跨语言互操作、确定性处理

## 四、今天 OCR / 文档解析论文里的主要创新点

- 在冻结的大模型阅读器前插入轻量筛选/导航层以削减视觉 token 与页面输入，SieveVL 与 AdaNav 路径不同但目标一致
- 以非自回归前向或树式遍历替代自回归引用与全页输入，强调降低延迟与调用成本
- 解耦子任务：SieveVL 用支持头与双线性指针头分离重排序与区域定位，PRISM 解耦物理与逻辑结构识别
- 把版面的几何/空间表示作为核心信号，而非仅依赖文本线索，以提升跨语言与跨脚本泛化
- 重视数据与评测的筛选协议（PlaySyn 的 OCR/质量门槛、PRISM 的多语言基准）对结论可信度的作用

## 五、后续 OCR 领域值得推进的改进方向

- 把 SieveVL 的固定六条带剪枝改为由版面布局与内容密度自适应决定的候选区域生成，并在跨栏与不规则版面上评测区域定位精度
- 在 OCR 噪声、缺失布局框与低质量扫描条件下系统评估重排序器与指针头的定位鲁棒性，给出误差传播上界
- 设计 AdaNav 文档树导航与嵌入检索的混合回退策略，用路由置信度决定何时回退到稠密检索，避免单一导航路径失效
- 将 PRISM 的脚本无关几何中心表示与少量文本线索结合，在纯几何歧义表格与低资源脚本上验证混合表示收益
- 把物理结构识别与逻辑结构整合推进到端到端联合训练，减少解耦流水线在复杂表格上的误差累积
- 基于长度外推分析中“证据排序与熵稳定性可解耦”的结论，为长文档检索型 OCR 问答模型建立以证据排序为目标的架构选型准则
- 构建统一的文档证据筛选评测协议，同时报告阅读器准确率、视觉 token 削减比例与端到端延迟，便于比较不同筛选层方案
- 把符号化规则引擎作为 OCR 输出的结构化校验层，在受监管场景中与大模型做置信度路由，量化规则与神经方法的互补收益

## 六、工程落地启发

- 可将 SieveVL 类亚十亿筛选器作为大 VLM 阅读器前的部署组件，直接降低视觉 token 成本，但需先评估目标版面上六条带剪枝的覆盖率
- 长文档问答系统可用文档树导航替代全页输入以减少页面数，但树构建依赖版面解析，应记录解析置信度并设置回退机制
- 多语言文档数字化优先采用脚本无关的表格结构识别方案，对非拉丁语种表格重建收益明确，同时保留少量文本线索处理几何歧义
- 图像编辑数据流水线中的 OCR 质量门槛可作为文档类数据工程的通用筛选步骤，但应把 OCR 一致性从筛选门槛升级为训练信号
- 长上下文模型选型不能只看位置编码，需在目标文档长度上实测证据排序准确率，架构差异可能比位置编码影响更大
- 对受监管文本处理场景，可评估确定性符号化抽取作为低延迟、可审计的后处理层，并与大模型输出做交叉校验

## 七、优先关注论文

- **SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation**：亚十亿筛选器同时做重排序、区域定位与 token 剪枝，部署价值高；但剪枝粒度固定且隐藏测试集排名第 5，需跟踪其自适应剪枝与 OCR 噪声鲁棒性后续工作
- **AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding**：文档树导航减少页面输入的路径可落地，但多智能体路由带来调用开销，且解析误差会向上传播；关注其与嵌入检索的混合回退比较
- **PRISM: Pan-Script Table Structure Recognition by Invariant Spatial Modeling**：多语言表格基准 CUSTARD 与 TRIFLE 规模仍小，脚本无关几何表示在低资源脚本与真实扫描表格上的极限待验证
- **Explaining Length Extrapolation Across Attention Architectures**：结论仅为机制分析而非方法，真实长文档证据排序上的可迁移性需验证，但它可能改变长文档模型的架构选型逻辑

## 八、论文逐篇解析

### 1. SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation

- arXiv: [2611.40413v1](https://arxiv.org/abs/2611.40413v1)
- PDF: [下载链接](https://arxiv.org/pdf/2611.40413v1)
- 作者: Haoyue Peng, Yuan Liu, Fanliang Hu, Lei Huang, Wenli Cai
- 发布时间: 2026-11-30T04:30:07Z
- 分类: cs.CV, cs.AI
- 相关性评分: 17
- 主题标签: 多模态RAG、证据重排序、区域定位、文档理解、视觉token剪枝

**中文摘要**

> 提出 SieveVL-0.8B，一个 0.873B 参数的多模态证据筛选器，包含候选重排序、页内区域定位与分层六条带剪枝，在冻结 27B 阅读器前以非自回归前向完成。采用六层 listwise-citation 目标训练，在 MRAG-Bench 上以 58.98% 的 27B 准确率超过 CLIP、2.44 倍大的规范选择器和 8B 重排器，并大幅削减阅读器视觉 token。

**核心创新概述**

> 将重排序、区域定位与分层剪枝统一到亚十亿级非自回归证据筛选中，并以支持头与双线性指针头解耦三项子任务。

**创新点拆解**

- 亚十亿参数统一证据筛选架构：支持头负责 Yes-No 校准、双线性指针头负责区域定位
- 列表式引用（listwise-citation）六层分层训练目标，兼顾候选排序与页内区域引用
- 分层六条带剪枝机制，在冻结大阅读器前动态裁剪视觉 token
- 非自回归、解耦的前向范式，相比自回归引用框架显著降低延迟

**当前局限**

> ['评测主要依赖 MRAG-Bench 与少量文档 QA 数据集，跨领域泛化证据有限', '分层六条带剪枝粒度固定，可能不适应非规则版面或跨栏内容', '依赖 OCR/布局框输入，OCR 错误会传导至区域定位', '隐藏测试集排名第 5，与更强基线仍有差距']

**后续可改进方向**

- 将条带剪枝改为内容/布局自适应的可变粒度候选生成
- 在 OCR 噪声与缺失框条件下评估指针头定位鲁棒性
- 扩展到更多语言与真实扫描文档的多模态 RAG 基准
- 探索与强阅读器端到端联合校准，而非完全冻结解耦

**工程启发**

> 可直接作为大 VLM 阅读器前的轻量筛选层，显著降低视觉 token 成本并提升证据精度，具备部署价值。

**为什么值得关注**

> 涉及文档页级检索、区域定位与 OCR/布局框驱动的视觉 token 剪枝，与 OCR 文档解析下游流程紧密相关。

**原始摘要**

Multimodal retrieval-augmented generation (MRAG) degrades when coarse retrievers pass visually
similar distractors, redundant pages, and unpruned forms to strong readers. Existing 2B-8B rerankers
perform coarse ordering only without calibration, while visual citation frameworks restrict scope to
documents or couple grounding to heavy autoregressive decoding. We propose SieveVL-0.8B, a unified
0.873B evidence sieve (23.68M trainable parameters across unfrozen visual.merger, language-model
LoRA, a Yes-No-initialized support head, and a bilinear pointer head) that executes candidate
reranking, intra-page region localization, and hierarchical six-strip pruning in decoupled, non-
autoregressive forward passes before a frozen 27B reader. Trained under a six-stratum listwise-
citation objective with stripped image titles, one frozen SieveVL-0.8B (Main) checkpoint reaches
58.98% 27B accuracy on MRAG-Bench (+1.85 pp over CLIP, 95% CI [+0.07, +3.67]; ahead of a 2.44 times
larger ACL 2026 canonical selector and an 8B reranker in point accuracy at 1.51-3.13 times lower
latency, reversing CLIP's no-gold distraction drop by +3.02 pp) and outperforms the 2B baseline on
5/6 metrics across all 374 Visual-RAG Section 5.1 pools (62.57% Hit@5; 19.09% Recall@10), cuts
50.9%-84.5% of reader visual tokens across XFUND, MP-DocVQA, and zero-shot English FUNSD given
OCR/layout boxes (96.43% Band Hit@1; 0.0% wrong-field recovery), and attains 0.8755 ANLS and 81.83%
isolated answer-page accuracy on the 5,019-question ICDAR RRC MP-DocVQA hidden test server
(2026-11-26 snapshot, numerically placing #5). Furthermore, its null-anchored listwise calibration
variant (Null-Cal) enables zero-tuning $τ=0$ abstention on MRAG-Bench (57.58% accuracy, -12.5%
visual tokens) and reaches 0.8714 Top-2 ANLS on MP-DocVQA val.

---

### 2. AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding

- arXiv: [2611.41129v1](https://arxiv.org/abs/2611.41129v1)
- PDF: [下载链接](https://arxiv.org/pdf/2611.41129v1)
- 作者: Yiming Xu, Eric López, Artemis Llabrés, Maximiliano Hormazábal, Ernest Valveny, Dimosthenis Karatzas
- 发布时间: 2026-11-30T13:05:50Z
- 分类: cs.AI
- 相关性评分: 15
- 主题标签: 长文档理解、文档树导航、多模态智能体、视觉问答、查询自适应检索

**中文摘要**

> 提出 AdaNav，一种基于多模态文档树的查询自适应导航框架，用于长文档视觉问答。框架分层组织章节、页面与视觉元素，通过问题路由与不同动作空间的专用导航器实现由粗到细的检索粒度自适应，无需嵌入检索模型。在 MMLongBench-Doc 上比现有开源 VLM 智能体系统高 5% 以上。

**核心创新概述**

> 以异构多模态文档树替代嵌入检索与全页输入，并让检索粒度随问题类型自适应。

**创新点拆解**

- 多模态文档树：层次化组织章节、页面与视觉元素，支持结构化导航
- 查询自适应导航：问题路由决定从章节到页面的粗到细检索粒度
- 多智能体系统：问题路由器与不同动作空间的专用导航器协同
- 无需嵌入检索模型即可减少送入 VLM 的页面数

**当前局限**

> ['文档树构建依赖可靠的版面解析与元素识别，解析错误会向上传播', '多智能体路由与导航带来额外调用开销与延迟', '仅在 MMLongBench-Doc 上验证，基准覆盖有限', '未与嵌入检索方法做系统的混合比较']

**后续可改进方向**

- 引入版面解析置信度，使树构建对 OCR/元素识别误差更鲁棒
- 设计树导航与嵌入检索的混合回退策略
- 扩展到表格、图表密集及跨页推理的长文档基准
- 优化导航动作空间与路由，降低多轮调用成本

**工程启发**

> 为长文档 QA 提供可落地的树式导航替代方案，减少全页输入成本，适合文档智能体系统集成。

**为什么值得关注**

> 核心依赖文档版面层级结构与视觉元素组织，直接关联 OCR/版面解析后的长文档检索与理解。

**原始摘要**

Long document understanding remains challenging for Vision-Language Models (VLMs) due to the need to
locate relevant information across dozens of pages with diverse content types like text, tables, and
figures. Existing embedding-based retrieval methods can miss relevant pages when the query-evidence
relation is compositional. Embedding-free approaches avoid this by feeding all pages to VLMs, but
incur high inference cost. Neither exploits the inherent hierarchical structure of documents for
efficient navigation. In this paper, we propose AdaNav, an adaptive tree-based navigation framework
for visual question answering in long documents. AdaNav constructs a multimodal document tree that
hierarchically organizes sections, pages, and visual elements, enabling structured navigation
without embedding retrieval models. We design the navigator to adapt the retrieval granularity to
the question ensuring that content queries navigate from sections to pages in a coarse-to-fine
manner. To support this, we build a multi-agent system with a question router and specialized
navigators that differ in their action spaces, enabling traversal of the multimodal tree at the
appropriate granularity. Experiments on MMLongBench-Doc demonstrate that AdaNav outperforms existing
open-source VLM-based agent systems by over 5% accuracy without requiring embedding models. Compared
to embedding-free approaches, AdaNav retrieves fewer pages through tree-structured navigation. Our
results show that heterogeneous tree representations with query-adaptive navigation offer an
effective alternative to both paradigms for multimodal long document understanding.

---

### 3. PRISM: Pan-Script Table Structure Recognition by Invariant Spatial Modeling

- arXiv: [2611.39900v1](https://arxiv.org/abs/2611.39900v1)
- PDF: [下载链接](https://arxiv.org/pdf/2611.39900v1)
- 作者: Jahanvi Rajput, Dhruv Kudale, Nitin Singh Patel, Saikiran Kasturi, Ganesh Ramakrishnan
- 发布时间: 2026-11-29T17:21:24Z
- 分类: cs.CV, cs.CL
- 相关性评分: 15
- 主题标签: 表格结构识别、多语言文档解析、表格重建、几何表示学习、基准数据集

**中文摘要**

> 提出 PRISM，解耦的多语言表格结构识别流水线，核心 SPECTRUM 为脚本无关的物理 TSR 模型，通过掩码增强学习几何中心表示，无需多语言监督即可提升跨脚本泛化。发布 CUSTARD 与 TRIFLE 两个多语言基准，多语言 TSR 提升 4.9 个百分点，表格重建提升 3.5、复杂表格推理提升 2.8 个百分点。

**核心创新概述**

> 以脚本无关的几何中心表示替代文本线索依赖，实现无需多语言监督的跨脚本表格结构识别。

**创新点拆解**

- SPECTRUM：脚本无关物理 TSR 模型，通过掩码增强学习几何中心表示
- 物理与逻辑结构解耦整合的流水线，支撑表格重建与复杂表格推理
- CUSTARD 与 TRIFLE 两个首个多语言非拉丁表格基准
- 无需多语言监督即提升跨脚本泛化

**当前局限**

> ['物理结构识别与逻辑结构整合解耦，端到端误差可能累积', '非拉丁语言基准规模仍有限（1,215 与 364 表）', '掩码增强对极端低资源脚本的效果未充分验证', '英语基准上仅保持竞争力，未显著超越专用方法']

**后续可改进方向**

- 将物理与逻辑结构识别向端到端联合建模推进
- 扩展更多脚本与真实扫描表格，检验几何表示的极限
- 结合少量文本线索的混合表示以处理纯几何歧义表格
- 将脚本无关表示迁移到表格问答与文档解析下游

**工程启发**

> 可直接提升多语言文档中表格解析与重建的鲁棒性，对非拉丁语种文档数字化有明确工程价值。

**为什么值得关注**

> 表格结构识别是 OCR 文档解析的核心子任务，多语言泛化与基准发布对解析流水线有直接意义。

**原始摘要**

Table Structure Recognition (TSR) is a fundamental task in document intelligence, underpinning
downstream applications such as Table Reconstruction (TR) and Complex Table Reasoning (CTR).
Existing TSR methods are largely English-centric and often rely on script-specific textual cues,
limiting their generalization to non-Latin languages. We present PRISM, a decoupled multilingual TSR
pipeline that integrates physical and logical structures to generate faithful table reconstructions,
enabling robust multilingual TR and CTR. At its core, PRISM employs SPECTRUM, a script-agnostic
Physical TSR model. SPECTRUM learns geometry-centric representations through masking-based
augmentation and substantially improves cross-script generalization without requiring multilingual
supervision. We demonstrate that the improved TSR achieved by PRISM consistently translates to
downstream gains in both TR and CTR. To facilitate comprehensive evaluation, we introduce two first-
of-their-kind multilingual benchmarks: CUSTARD (1,215 TSR-annotated tables in 12 non-Latin
languages) and TRIFLE (364 diverse non-Latin tables for TR and CTR). Extensive experiments show that
PRISM improves multilingual TSR by 4.9 p.p., yielding downstream gains of 3.5 p.p. in TR and 2.8
p.p. in CTR while maintaining competitive performance on standard English benchmarks. We release our
code, models, and benchmark at https://github.com/JahanviRajputTIH/PRISM.git.

---

### 4. Explaining Length Extrapolation Across Attention Architectures

- arXiv: [2611.40623v1](https://arxiv.org/abs/2611.40623v1)
- PDF: [下载链接](https://arxiv.org/pdf/2611.40623v1)
- 作者: Xinying Hu, Xiang Hu, Xinyu Wei, Kewei Tu
- 发布时间: 2026-11-30T07:50:53Z
- 分类: cs.CL
- 相关性评分: 10
- 主题标签: 长度外推、位置编码、注意力架构、长上下文检索、机制分析

**中文摘要**

> 通过受控比较位置编码与注意力架构，联合分析位置泛化、注意力熵稳定性与证据检索准确率，解释长上下文外推差距。发现无显式位置编码的模型仍会过拟合训练窗内的绝对位置模式；相同位置编码的架构可保持相近熵稳定性却在证据排序上差异显著；单一架构内改变位置编码会同时影响熵漂移与长程证据排序。

**核心创新概述**

> 将位置泛化、注意力熵稳定性与证据排序三者联合归因，系统解释注意力架构长度外推差异。

**创新点拆解**

- 位置泛化、注意力熵稳定性与证据检索准确率的联合受控分析框架
- 揭示无显式位置编码模型仍过拟合绝对位置模式
- 证明熵稳定性与证据排序能力可解耦，架构本身影响显著
- 在单一架构内建立位置编码与长程证据排序的因果联系

**当前局限**

> ['分析以探针与受控实验为主，未提出新的外推方法', '结论主要基于合成或受控检索任务，真实长文档场景验证不足', '仅覆盖有限的位置编码与注意力架构组合', '未给出可直接应用的训练或推理改进方案']

**后续可改进方向**

- 基于证据排序而非仅熵稳定性设计新的注意力外推目标
- 将分析结论用于长文档检索型 OCR 问答模型的架构选型
- 在真实长文档基准上验证位置泛化与证据排序的关联
- 探索架构层面与位置编码层面的联合外推改进

**工程启发**

> 为长文档解析与检索模型在架构与位置编码选择上提供可解释依据，降低长上下文部署风险。

**为什么值得关注**

> 长上下文证据检索是文档理解与 OCR 下游问答的关键能力，分析结论可指导解析系统架构选择。

**原始摘要**

Long-context modeling supports document understanding and long-horizon interaction. Selective access
to the key-value cache offers one way to process very long contexts, with recent methods enabling
retrieval far beyond the training window. However, poor length generalization in attention limits
the context length over which models can reliably retrieve information. Although prior work has
improved extrapolation through positional encoding, attention scaling, and sparse retrieval, some
methods remain limited in range. What enables some attention architectures to retrieve evidence
reliably far beyond the training window remains unclear. Through controlled comparisons of
positional encodings and attention architectures, we jointly analyze positional generalization,
attention entropy stability, and evidence retrieval accuracy to explain the observed extrapolation
gaps. First, our probes suggest that a model without explicit positional encoding can still overfit
to absolute-position patterns learned within the training window. Second, we find that architectures
using the same positional encoding can maintain similarly stable attention entropy yet differ
sharply in how highly they rank the required evidence. Third, our comparisons within a single
architecture show that changing the positional encoding affects both entropy drift and evidence
ranking at longer lengths. These findings explain how positional generalization, attention
stability, and evidence selection jointly support reliable retrieval far beyond the training window.

---

### 5. PlaySyn: Mining Creative Patterns for Image Editing Data and Evaluation

- arXiv: [2611.40655v1](https://arxiv.org/abs/2611.40655v1)
- PDF: [下载链接](https://arxiv.org/pdf/2611.40655v1)
- 作者: Yuxiang Jiang, Cong Guo, Ke Lin, Youzheng Wu, Xiaodong He
- 发布时间: 2026-11-30T08:18:33Z
- 分类: cs.CV
- 相关性评分: 6
- 主题标签: 图像编辑数据、创意模式挖掘、数据筛选、OCR质量校验、评测基准

**中文摘要**

> 构建 PlaySyn-100K，从约 150 万真实编辑中挖掘创意模式，为每个模式记录 CreativeDNA 并转化为固定的 CreativeBrief，经新参考实例化与保真、身份、解剖、OCR 与质量筛选。提出 PlayBench 评测集，含 2,050 个冻结任务与点式硬门槛及位置随机化成对比较。

**核心创新概述**

> 从真实编辑交互中挖掘可复用创意模式而非直接使用原始配对作为监督，并用含 OCR 校验的筛选流水线保证数据质量。

**创新点拆解**

- 从约 150 万真实编辑中挖掘可复用创意模式的数据构建范式
- CreativeDNA 与 CreativeBrief 的结构化模式表示，明确可变与需保留内容
- 含 OCR、保真、身份与解剖检查的多重数据筛选流水线
- PlayBench：点式硬门槛与位置随机化成对比较的评测协议

**当前局限**

> ['模式挖掘与筛选流程复杂，复现与扩展成本较高', 'OCR 检查仅作为质量门槛，未深入分析文字编辑一致性问题', '评测偏重创意与趣味性，对信息保真与文档场景覆盖有限', '依赖特定生成模型基线，结论迁移性待验证']

**后续可改进方向**

- 将模式挖掘思想迁移到文档图像编辑与版面重排数据构建
- 加强 OCR 一致性作为训练信号而非仅筛选门槛
- 扩展评测到文字密集、表格与表单编辑场景
- 研究模式表示对数据效率与泛化的定量影响

**工程启发**

> 提供可复用的创意编辑数据挖掘与质量筛选流程，OCR 校验环节对图像编辑数据工程有借鉴意义。

**为什么值得关注**

> 数据构建与评测中显式引入 OCR 检查，与 OCR 在生成数据质量保障中的作用相关。

**原始摘要**

Creative image editing has two failure modes: an output can satisfy every instruction and still look
dull, or look striking and lose the person's identity. Existing editing datasets mostly cover atomic
operations, so they rarely capture recurring creative patterns. We build PlaySyn-100K, 105,724
reference-guided samples from patterns mined from about 1.5M real edits. For each pattern, we record
a CreativeDNA (visual hook, contrast, story, required edits, and reference roles) and turn it into a
CreativeBrief that fixes what must change and what must be preserved. We instantiate each brief with
new references, generate candidates, and keep only those that pass fidelity, identity, anatomy, OCR,
and quality checks. PlayBench adds 2,050 frozen tasks with Pointwise hard gates and position-
randomized Pairwise comparison. On PlayBench, MOSS-Image-Edit-PlaySyn and Qwen-Image-2.1-PlaySyn-
LoRA are both preferred over Qwen-Image-2.1 for image quality and interestingness. Mining real edits
for reusable patterns, rather than using the raw interactions as training pairs, is therefore a
useful source of supervision for creative editing.

---

### 6. Wowool: High-Throughput Deterministic Symbolic NLP with Multi-Language C-ABI and Project Panama FFM Interoperability

- arXiv: [2611.40042v1](https://arxiv.org/abs/2611.40042v1)
- PDF: [下载链接](https://arxiv.org/pdf/2611.40042v1)
- 作者: Rik Doclo, Carolina Rubio De Hita, Philippe Forest, Djamel Grine
- 发布时间: 2026-11-29T20:17:07Z
- 分类: cs.CL
- 相关性评分: 6
- 主题标签: 符号化NLP、信息抽取、有限状态转换器、跨语言互操作、确定性处理

**中文摘要**

> 介绍 Wowool，一个确定性符号化语言处理引擎，包含 C++ 核心、共享内存黑板、有限状态转换器与声明式规则语言，并提供 Python 与 Java（含 Project Panama FFM）集成。论文给出可复现基准协议，讨论其在信息抽取及与生成模型协同中的使用，面向标准处理器与敏感文本本地处理。

**核心创新概述**

> 以确定性符号化引擎提供高吞吐、可本地部署的语言处理，并通过 C-ABI 与 Project Panama 实现跨语言互操作。

**创新点拆解**

- 确定性符号化 NLP 引擎架构：C++ 核心、共享内存黑板与有限状态转换器
- 声明式规则语言驱动的信息抽取流水线
- 多语言 C-ABI 与 Java Project Panama FFM 互操作集成
- 强调可复现的基准测试协议与本地敏感文本处理

**当前局限**

> ['符号化规则方法对开放域与口语化文本覆盖有限', '与生成模型的协同仅作讨论，缺乏系统实验', '基准协议细节与跨系统对比有限', '依赖专有组件，开源可复现性受限']

**后续可改进方向**

- 将符号化抽取结果作为 OCR/文档解析后处理的结构化校验层
- 设计规则引擎与大模型混合的置信度路由机制
- 在文档信息抽取基准上与神经方法做系统对比
- 扩展规则语言对多语言文档版面的表达能力

**工程启发**

> 为受监管场景提供低延迟、确定性的信息抽取替代方案，适合与 OCR 输出结合做结构化后处理。

**为什么值得关注**

> 信息抽取引擎可作为 OCR 文档解析后的确定性结构化处理组件，与解析流水线互补。

**原始摘要**

Modern natural language processing often relies on large language models. Their cost, latency, and
nondeterministic outputs can limit their use in regulated settings. This paper presents Wowool, a
deterministic symbolic language processing engine. It describes the engine architecture, including
its C++ core, shared memory blackboard, finite state transducers, and declarative rule language. It
also describes integrations for Python and Java, including the Java foreign function and memory
interface. The paper outlines a reproducible benchmarking protocol and discusses using Wowool for
information extraction and alongside generative models. The system is designed to run on standard
processors and to support local processing of sensitive text. The paper also discusses its use of
open computational standards and proprietary components.

---

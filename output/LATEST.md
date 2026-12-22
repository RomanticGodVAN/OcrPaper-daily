# OCR / 文档解析研究日报（2026-12-22）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-22 07:30:49`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日论文围绕OCR与文档解析的四大主线：视觉token压缩（BlackHoleMerge）、退化鲁棒性（AgenticDoc）、低资源文字与零样本识别（Turath-Nusantara、IDS-AAD）、以及信息抽取与多模态模型整合（SAMPO、SAFER-IE、SingVL）。核心趋势是通过模型内部信号、智能体决策、神经符号约束和在线蒸馏来提升效率与鲁棒性，减少对标注数据和外部模块的依赖。工程上，BlackHoleMerge和AgenticDoc可直接嵌入现有流水线降本增效；SAFER-IE为无微调抽取提供可控范式；低资源与零样本方法为特殊场景提供新思路。

## 二、今日趋势判断

文档解析VLM正从固定压缩/增强走向内容自适应与智能体驱动；低资源OCR强调基准与符号约束结合；零样本识别利用结构先验；信息抽取则通过偏好优化和schema约束实现无训练适配。统一多模态模型开始整合专家能力，但训练成本仍是瓶颈。

## 三、今日论文概览

1. **BlackHoleMerge: Content-Adaptive Visual Token Compression from Within Document Parsing VLMs** | 标签：视觉token压缩、文档解析VLM、自适应压缩、OCR效率
2. **Perceiving Before Cognizing: Agentic Visual Enhancement for Robust Document Parsing** | 标签：文档解析、视觉增强、智能体、鲁棒性、在线蒸馏
3. **Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul** | 标签：OCR基准、低资源文字、神经符号、Unicode、自动标音
4. **A Radical Is Where It Sits: Slot-Bound Visual-Structural Modeling for Zero-Shot Chinese Character Recognition** | 标签：零样本汉字识别、IDS、部首建模、手写识别
5. **SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models** | 标签：多模态模型、专家能力整合、在线蒸馏、规则评估
6. **SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization** | 标签：信息抽取、零样本、推理优化、偏好优化
7. **SAFER-IE at CCL2026-MGBIE: Schema-Constrained Candidate Arbitration and Entity-Closed Relation Fusion** | 标签：信息抽取、命名实体识别、关系抽取、schema约束、无微调、LLM仲裁、图融合、文档解析

## 四、今天 OCR / 文档解析论文里的主要创新点

- 利用模型内部信号（如ViT Key范数）实现无监督自适应压缩，减少外部依赖。
- 将视觉增强或推理过程建模为可学习的交互决策任务，以任务效用指导优化。
- 引入符号规则或结构先验（Unicode规范、IDS槽位、schema约束）来 guarding 神经模型输出，提升低资源与零样本场景可靠性。
- 采用在线策略蒸馏桥接动作级监督与token级生成，实现跨模型能力迁移。

## 五、后续 OCR 领域值得推进的改进方向

- 研究视觉token压缩与文本识别损失的联合优化，探索在极低压缩率下字符级精度的保持方法。
- 将智能体视觉增强与token压缩结合，形成感知-压缩-解析的端到端自适应流水线，并在多页文档上验证效率-精度权衡。
- 扩展低资源文字基准至更多语种和真实退化样本，并探索可学习的符号规则替代人工规则。
- 将IDS结构先验与视觉退化建模结合，提升零样本汉字识别在真实手写和古籍图像上的鲁棒性。
- 把自适应推理框架（如SAMPO）迁移到OCR和文档解析任务，并设计噪声轨迹筛选机制。
- 将schema约束的LLM仲裁器蒸馏为轻量判别器，降低无微调信息抽取的推理成本并支持可校准门控。
- 探索多教师在线蒸馏在文档解析VLM上的应用，整合压缩、增强和识别专家能力，同时简化训练流程。

## 六、工程落地启发

- BlackHoleMerge可在ViT内部自适应压缩视觉token，无需外部检测器，适合高分辨率文档解析的推理加速。
- AgenticDoc的增强模块可跨解析器复用，部署时需权衡工具调用延迟，建议在退化文档比例高的场景启用。
- Turath-Nusantara的确定性符号工具包可直接用于低资源文字OCR的后处理，保证Unicode规范化和辅音完整性。
- IDS-AAD方法适用于稀有汉字和手写汉字的零样本识别，可降低古籍数字化中对标注数据的依赖。
- SAFER-IE的schema约束仲裁与实体闭合关系融合为无微调领域抽取提供可控流水线，适合标注稀缺的冷启动场景。
- SAMPO通过自生成推理轨迹监督和自适应停止，可减少UIE任务26%的思考token，适合知识库构建等效率敏感场景。
- SingVL的多教师蒸馏和规则评估为构建统一多模态模型提供参考，但训练成本较高，需评估任务迁移收益。

## 七、优先关注论文

- **BlackHoleMerge: Content-Adaptive Visual Token Compression from Within Document Parsing VLMs**：直接降低文档解析VLM视觉token数量，工程集成度高，需关注其密度信号在不同骨干模型上的迁移性和极端压缩率下的精度边界。
- **Perceiving Before Cognizing: Agentic Visual Enhancement for Robust Document Parsing**：提升真实退化图像鲁棒性且增强模块可复用，但需评估其推理延迟和跨领域泛化性。
- **Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul**：为低资源文字提供基准和确定性工具，神经符号混合方案有潜力，但基准规模较小，需观察扩展性。
- **A Radical Is Where It Sits: Slot-Bound Visual-Structural Modeling for Zero-Shot Chinese Character Recognition**：利用IDS结构先验提升零样本汉字识别，对手写和古籍场景有工程价值，需关注IDS解析错误的影响。
- **SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization**：减少UIE思考token并提升零样本性能，但尚未验证OCR/文档解析任务，跨任务迁移值得跟踪。
- **SAFER-IE at CCL2026-MGBIE: Schema-Constrained Candidate Arbitration and Entity-Closed Relation Fusion**：为无微调领域信息抽取提供可落地流水线，但关系抽取得分较低且流程复杂，需关注轻量化改进。
- **SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models**：统一多模态模型构建范式对文档理解系统有参考价值，但训练成本高，需观察专家能力在OCR任务上的迁移效果。

## 八、论文逐篇解析

### 1. BlackHoleMerge: Content-Adaptive Visual Token Compression from Within Document Parsing VLMs

- arXiv: [2612.33950v1](https://arxiv.org/abs/2612.33950v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.33950v1)
- 作者: Mengyu Wu, Cheng Cui, Ting Sun, Suyin Liang, Yi Liu
- 发布时间: 2026-12-21T03:54:42Z
- 分类: cs.CV
- 相关性评分: 21
- 主题标签: 视觉token压缩、文档解析VLM、自适应压缩、OCR效率

**中文摘要**

> 针对文档解析VLM中视觉token数量庞大且密度不均的问题，提出BlackHoleMerge，利用ViT的Key向量L2范数作为内容密度信号，在视觉编码器内自适应压缩视觉token，保留文本和结构密集区域，折叠空白区域，无需外部检测器或预设压缩率。

**核心创新概述**

> 首次利用预训练文档解析VLM内部ViT Key向量的L2范数作为无标注密度信号，实现训练式内容自适应视觉token压缩，将信息折叠而非丢弃。

**创新点拆解**

- 利用ViT Key向量的L2范数作为内在密度信号，无需外部检测器或预定义压缩率
- 在视觉编码器内部根据密度动态分配视觉预算，保留高信息区域细粒度，合并冗余区域
- 训练模型适应压缩后的视觉序列，实现端到端自适应压缩

**当前局限**

> ['依赖预训练模型内部表示的质量，若Key向量范数信号不准确可能影响压缩决策', '需要训练阶段适配压缩序列，增加训练成本', '尚未充分讨论对不同文档布局的泛化性及极端压缩率下的性能边界']

**后续可改进方向**

- 探索密度信号的鲁棒性及在不同骨干模型间的可迁移性
- 结合文本识别损失联合优化压缩决策，进一步保护细粒度字符区域
- 研究动态压缩率下的推理效率与精度权衡，并扩展到多页文档场景

**工程启发**

> 可显著降低高分辨率文档解析VLM的视觉token数量，提升推理效率，且无需额外检测模块，便于集成到现有OCR流水线。

**为什么值得关注**

> 直接针对文档解析VLM的视觉token压缩问题，与OCR效率优化强相关。

**原始摘要**

High-resolution document parsing VLMs typically encode thousands of visual tokens per page, yet the
content of a document page is highly non-uniform: text, formulas, and tables carry most of the
semantic information, while blank margins and background regions occupy large portions of the page.
Existing compression strategies -- fixed downsampling, token pruning, and fixed-ratio merging --
either overlook this density heterogeneity or discard tokens outright, making it hard to reach high
compression rates without degrading fine-grained OCR performance. We propose BlackHoleMerge, a
training-based, content-adaptive method for visual-token compression in document parsing VLMs. Our
approach stems from a simple observation: a pretrained document parsing VLM already embeds an
annotation-free density signal within its own internal representations -- the L2 norm of its ViT Key
(K) vectors -- which reflects the text and structural density of each page region. BlackHoleMerge
translates this intrinsic signal directly into compression decisions inside the visual encoder. It
preserves text- and structure-dense regions at fine granularity, while folding blank and redundant
regions into these informative tokens so that information is compressed rather than discarded. We
then train the model to adapt to the resulting shortened visual sequences. As a result, the model
dynamically reallocates its visual budget according to document density, requiring neither external
detectors nor predefined compression ratios. We validate BlackHoleMerge on multiple end-to-end OCR
backbones: on OmniDocBench v1.6, it achieves almost 70% average visual-token compression while
maintaining nearly lossless parsing accuracy relative to the uncompressed models.

---

### 2. Perceiving Before Cognizing: Agentic Visual Enhancement for Robust Document Parsing

- arXiv: [2612.34107v1](https://arxiv.org/abs/2612.34107v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.34107v1)
- 作者: Boming Chen, Yuanqi Shao, Zining Wang, Da Zhang, Zhentao Guo, Haijie Yuan, Yiming Zhang, Xiao-Hui Li, Fei Yin, Jianqiang Liu, Kai Zhou, Xiaoming Wei, Cheng-Lin Liu
- 发布时间: 2026-12-21T06:19:54Z
- 分类: cs.CV, cs.AI
- 相关性评分: 12
- 主题标签: 文档解析、视觉增强、智能体、鲁棒性、在线蒸馏

**中文摘要**

> 针对文档解析模型在真实退化图像上鲁棒性不足的问题，提出Perceiving Before Cognizing，将视觉增强定义为可独立学习的交互决策任务，并引入AgenticDoc框架和A2T-OPD蒸馏方法，在多个解析器上平均提升7.15分。

**核心创新概述**

> 将视觉增强作为独立的交互决策任务，利用解析效用指导优化，并提出动作到token的在线策略蒸馏方法。

**创新点拆解**

- 定义视觉增强为可独立学习的交互决策任务，支持跨解析器复用增强能力
- 提出Action-to-Token On-Policy Distillation (A2T-OPD)，桥接动作级监督与token级生成策略学习
- 基于解析效用优化增强策略，提升任务相关视觉证据的可访问性

**当前局限**

> ['增强策略依赖中间解析结果评估，可能引入额外推理延迟', '在干净文档上性能保持但提升有限，增强策略可能引入冗余操作', '需针对具体解析器训练反馈，跨领域泛化性有待验证']

**后续可改进方向**

- 优化增强决策的推理效率，减少不必要的工具调用
- 探索无监督或弱监督的增强策略学习，降低对解析效用反馈的依赖
- 扩展至更多退化类型和文档领域，验证增强策略的泛化边界

**工程启发**

> 可提升现有文档解析模型在真实退化图像上的鲁棒性，且增强模块可跨解析器复用，适合部署于文档数字化流水线。

**为什么值得关注**

> 关注文档解析的鲁棒性增强，与OCR在真实场景下的应用直接相关。

**原始摘要**

Modern document parsing models perform well on clean images but remain vulnerable to real-world
visual degradations, motivating input enhancement to improve robustness across parsers. Yet
document-dependent enhancement effects and potentially erroneous tool choices call for adaptive
policies that can reassess intermediate results and explore alternative paths. We propose Perceiving
Before Cognizing, which defines visual enhancement before parsing as an independently learnable
interactive decision-making task, using parsing utility to guide optimization and improve the
accessibility of task-relevant visual evidence. We introduce the AgenticDoc framework to support the
reuse of this enhancement capability across parsers. To support policy learning for this task, we
introduce Action-to-Token On-Policy Distillation (A2T-OPD), which bridges the gap between action-
level teacher supervision and token-level generative policy learning. AgenticDoc improves all 13
evaluated parsers on Wild-OmniDocBench by 7.15 on average, including an average gain of 7.44 across
nine parsers not used for training feedback. Overall performance on OmniDocBench v1.6 documents is
preserved, with an average score change of +0.41. On PureDocBench, average gains across ten parsers
reach 2.48 across the three scenarios.

---

### 3. Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul

- arXiv: [2612.34617v1](https://arxiv.org/abs/2612.34617v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.34617v1)
- 作者: Ridlo Abelian
- 发布时间: 2026-12-21T12:03:23Z
- 分类: cs.CL
- 相关性评分: 11
- 主题标签: OCR基准、低资源文字、神经符号、Unicode、自动标音

**中文摘要**

> 针对东南亚伊斯兰文化遗产文本（Kitab Kuning、Pegon、Jawi及Makna Gandul）缺乏基准和LLM支持的问题，提出Turath-Nusantara v0.2基准和神经符号工具包，集成符号守护的自动标音流程，将纯LLM准确率从23.75%提升至82.08%。

**核心创新概述**

> 构建干净房间的Unicode 16.0基准，覆盖四种文字传统，并提出神经符号守护的自动标音流水线，解决纯LLM在低资源文字上的失败模式。

**创新点拆解**

- 构建240项平衡基准，覆盖Kitab Kuning、Pegon、Jawi和Makna Gandul四条轨道
- 提出零依赖确定性符号工具包，包含34个单元测试和240项自检
- 设计神经符号守护的Auto-Tashkeel流水线，保证辅音完整性和Unicode规范化

**当前局限**

> ['基准规模较小（240项），可能不足以覆盖所有变体', '符号工具包依赖人工规则，扩展至其他语言或文字需额外定制', '仅在4-bit开源模型上评估，未涉及更大规模或专有模型']

**后续可改进方向**

- 扩展基准规模和文字覆盖范围，增加更多真实文档样例
- 研究可学习的符号规则或混合方法，减少对人工规则的依赖
- 探索将神经符号守护机制集成到端到端OCR训练中

**工程启发**

> 为低资源文字OCR提供可复用的基准和确定性工具，神经符号混合方案可提升文化遗产数字化中的文字识别准确率。

**为什么值得关注**

> 涉及OCR基准构建、Unicode规范化和神经符号方法，与OCR研究直接相关。

**原始摘要**

Southeast Asian Islamic textual heritage, spanning unvocalized Classical Arabic (Kitab Kuning
Gundul), Javanese/Sundanese/Madurese Aksara Pegon, Malay Aksara Jawi, and Pesantren interlinear
grammatical glosses (Makna Gandul / rumuz), remains severely underserved by modern large language
models (LLMs). Existing benchmarks fragment this ecosystem into disconnected silos: indigenous
script benchmarks evaluate OCR and transliteration without Classical Arabic diacritization (Auto-
Tashkeel) or Makna Gandul parsing, while Arabic diacritizers silently corrupt Pegon and Jawi
codepoints (collapsing Pegon ga U+06AE vs. DBP Jawi U+0762, Pegon nya U+06D1 vs. Jawi U+06BD, or
stripping the official Unicode 16.0 Pegon pepet U+0897). We introduce Turath-Nusantara v0.2, a
clean-room Apache-2.0 benchmark of 240 balanced items across 4 tracks paired with a zero-dependency
deterministic symbolic toolkit (turath_nusantara.py, 34/34 unit tests, 240/240 oracle self-test
PASS) and a Neuro-Symbolic Guarded Auto-Tashkeel pipeline. Evaluating 4-bit open-weight models
across NVIDIA L4 (aisingapore/Qwen-SEA-LION-v5-9B, NF4) and Apple M4 (mlx-community/Qwen3-8B-4bit,
MLX) on v0.2 (n=240) exposes severe pure-LLM failure modes: zero-shot overall exact accuracy reaches
only 23.75% (SEA-LION) and 9.17% (Qwen3), with 5.00% Unicode 16.0 script normalization and base
consonant hallucination on 23.3%-31.7% of Auto-Tashkeel items. Integrating our Neuro-Symbolic Guard
raises overall exact accuracy to 82.08% (+58.33 pp) and 77.50% (+68.33 pp), enforces 100.00%
consonant integrity, and cuts Auto-Tashkeel DER by 21.4% relative overall (0.2215 to 0.1742) and
32.6% relative on Arabic-Pegon/Jawi code-switched lines (0.4222 to 0.2847).

---

### 4. A Radical Is Where It Sits: Slot-Bound Visual-Structural Modeling for Zero-Shot Chinese Character Recognition

- arXiv: [2612.33026v1](https://arxiv.org/abs/2612.33026v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.33026v1)
- 作者: Jiayu Wang, Haoyang Fan, Jin Qian, Haipeng Zhang
- 发布时间: 2026-12-20T08:45:42Z
- 分类: cs.CV
- 相关性评分: 11
- 主题标签: 零样本汉字识别、IDS、部首建模、手写识别

**中文摘要**

> 针对零样本汉字识别中候选空间大和稀有字缺乏训练数据的问题，提出IDS-AAD方法，通过IDS引导的对齐、聚合和消歧，将结构槽位与图像区域绑定，平均手写零样本准确率从61.62%提升至67.73%。

**核心创新概述**

> 将IDS结构槽位与图像区域显式绑定，利用共享部首原型和槽位类型边进行消息传递，实现零样本汉字识别。

**创新点拆解**

- Align将每个IDS槽位绑定到对应图像区域，恢复部首形态与位置关联
- Aggregate将部首合并为共享原型，通过类型边在消息传递中保留槽位信息
- Disambiguate将槽位相似度转化为无标签概率，结合结构先验对易混字符重新打分

**当前局限**

> ['依赖IDS结构的准确性，若IDS解析错误会影响槽位绑定', '仅在汉字识别上验证，未扩展至其他表意文字系统', '手写场景提升幅度有限，印刷体或退化图像上的表现未充分讨论']

**后续可改进方向**

- 增强IDS解析的鲁棒性，或联合学习结构分解与识别
- 扩展到其他使用部首组合的文字系统，验证方法普适性
- 结合视觉退化建模提升真实场景下的零样本识别性能

**工程启发**

> 可用于稀有汉字和手写汉字的零样本识别，降低对大量标注数据的依赖，适合古籍数字化和生僻字场景。

**为什么值得关注**

> 涉及零样本字符识别和结构建模，属于OCR字符识别范畴。

**原始摘要**

Zero-shot Chinese character recognition faces two long-standing difficulties: the candidate space is
enormous, and most characters are rare, leaving little or no training data. Both motivate
decomposing characters into shared radicals, so that unseen characters can be recognized from
radicals learned in common ones. Existing methods, however, do not bind a candidate's structural
slots to image regions, ignoring that a radical's visual form is tightly coupled with the slot it
occupies: the radical "tian" (U+7530) fills the entire right side of "dian" (U+94BF) but only the
right-bottom slot of "zi" (U+9531), and its appearance changes accordingly. Without this binding,
neither difficulty is fully resolved: radical representations are imprecise, and whole-character
matching drifts toward visually similar candidates when a local region degrades. We propose IDS-
guided Align, Aggregate, and Disambiguate (IDS-AAD), which restores this coupling. Align binds each
IDS slot to its own image region, recovering the form and position link. Since radicals recur across
characters, Aggregate merges each radical into one shared prototype while typed edges preserve slot
information in message passing, so unseen characters inherit trained prototypes. Disambiguate then
turns these slot-wise similarities into label-free probabilities and, under a structural prior from
the character's composition, rescores candidates on the few positions where look-alike characters
actually differ. IDS-AAD raises average handwritten zero-shot accuracy from 61.62% (re-implemented
GRSTR) to 67.73%, retains its gains under localized corruption, and improves practical rare-
character and line-OCR recognition. We release our code, models, and extended version at
https://github.com/ZhangDataLab/IDS-AAD.

---

### 5. SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models

- arXiv: [2612.33738v1](https://arxiv.org/abs/2612.33738v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.33738v1)
- 作者: SingVL Team, Yichen Bai, Jialun Cai, Zhihao Chen, Liangbo He, Yan Hong, Lan Li, Siyuan Li, Wei Li, Yan Li, Zongyi Li, Zhongcai Lyu, Chuanbiao Song, Taoyang Wang, Chao Xu, Zeyu Yan, Xiaofei Yin, Linhan Cao, Xinran Duan, Yatai Li, Zhiheng Li, Ziheng Peng, Haozhan Shen, Lai Wei, Beibei Zhang, Yunxiang Zhang, Yujie Zhou, Jun Lan, Weiqiang Wang, Shuheng Zhou, Huijia Zhu
- 发布时间: 2026-12-20T23:33:09Z
- 分类: cs.AI
- 相关性评分: 8
- 主题标签: 多模态模型、专家能力整合、在线蒸馏、规则评估

**中文摘要**

> 提出SingVL统一多模态模型，通过专家增强SFT、多教师在线策略蒸馏和多维评估，在保持通用能力的同时强化感知、推理和认知等专家能力，支持规则引导的快慢协同评估。

**核心创新概述**

> 提出四阶段构建循环，结合多教师在线策略蒸馏整合专家能力，并设计规则引导的快慢协同评估机制。

**创新点拆解**

- 四阶段构建循环：专家强化、专家增强SFT、多教师在线策略蒸馏、多维评估归因
- 多教师在线策略蒸馏结合任务路由数据与教师分布，监督学生生成轨迹
- 规则引导的快慢协同评估，RI-Mask跨规则分支共享内容计算

**当前局限**

> ['模型构建流程复杂，训练和蒸馏成本较高', '专家能力整合效果依赖教师质量和路由策略', '规则引导评估的规则覆盖范围有限，可能遗漏未定义规则']

**后续可改进方向**

- 简化蒸馏流程，降低多教师训练成本
- 探索自动化规则生成或学习型规则评估，减少人工规则依赖
- 评估专家能力在OCR等具体任务上的迁移效果

**工程启发**

> 提供统一多模态模型构建范式，可强化感知和推理能力，对需要多能力协同的文档理解系统有参考价值。

**为什么值得关注**

> 虽为通用多模态模型，但其感知强化和规则评估机制可启发OCR系统设计。

**原始摘要**

General multimodal competence can coexist with weak local perception, temporal reasoning, perturbed-
text recognition, and domain-knowledge application. Improving these abilities separately does not
ensure that a single model can use them together. We present SingVL, a unified multimodal model that
preserves general capabilities while strengthening and integrating specialist abilities in
perception, reasoning, and cognition, and supports rule-guided fast-slow cooperative assessment. Its
four-stage construction loop begins with specialist strengthening: targeted problem solving across
eight expert tracks develops expertise and supervision sources. Expert-augmented supervised fine-
tuning (SFT) uses demonstrations to establish shared task behavior, narrow the expert--student gap,
and prepare a stronger student. Multi-teacher on-policy distillation (MOPD) then combines task-
routed data and teacher distributions to supervise student-generated trajectories, consolidating and
improving capabilities with general-retention guidance rather than merging expert weights.
Multidimensional evaluation and attribution examine specialist gains, transfer into the unified
model, and general-capability retention, locating errors to guide the next iteration. The unified
model serves general multimodal tasks and rule-guided assessment through complementary fast
judgments and slower evidence-based analysis; RI-Mask shares content computation across isolated
rule branches for multi-rule fast inference only. Content safety provides a demanding application,
adding refusal calibration and safety-knowledge continual pre-training to form a six-stage
adaptation loop. The first-page comparison covers 107 evaluation configurations across four
categories: Public General, Public Safety, In-House Specialist, and End-to-End Content Moderation.
The final SingVL model outperforms its foundation in all four category means.

---

### 6. SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization

- arXiv: [2612.34791v1](https://arxiv.org/abs/2612.34791v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.34791v1)
- 作者: Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado, Richard McCreadie
- 发布时间: 2026-12-21T13:39:03Z
- 分类: cs.AI, cs.CL
- 相关性评分: 6
- 主题标签: 信息抽取、零样本、推理优化、偏好优化

**中文摘要**

> 针对通用信息抽取（UIE）在未见任务上训练密集的问题，提出SAMPO自自适应推理框架，利用自生成推理轨迹监督推理过程，自适应调整推理轨迹和停止条件，在26个零样本UIE基准上提升效果并减少26%思考token。

**核心创新概述**

> 提出基于掩码偏好优化的自自适应推理框架，直接监督自生成推理轨迹，学习每样本的推理轨迹和停止标准。

**创新点拆解**

- SAMPO直接使用自生成推理轨迹监督推理过程
- 学习每样本自适应调整推理轨迹和停止条件，可迁移至未见模式
- 在26个零样本UIE基准上验证，平衡提取效果与计算效率

**当前局限**

> ['依赖自生成推理轨迹的质量，可能引入噪声监督', '仅在UIE任务上验证，未扩展至OCR或文档解析任务', '掩码偏好优化的训练稳定性未充分讨论']

**后续可改进方向**

- 将自适应推理框架迁移至OCR和文档解析任务，验证跨任务泛化
- 改进自生成轨迹的筛选机制，减少噪声监督
- 探索结合视觉信息的UIE推理，扩展至多模态信息抽取

**工程启发**

> 可降低UIE模型对大规模训练数据的依赖，提升零样本抽取效率，适用于知识库构建和智能体信息抽取场景。

**为什么值得关注**

> 涉及信息抽取和推理优化，与OCR后的结构化信息抽取相关。

**原始摘要**

Universal Information Extraction (UIE) systems translate free text into structured knowledge
automatically given a set of target information types to look for. They are an important
foundational technology for the construction of knowledge bases and are increasingly relevant to
agentic AI to extract key facts from long contexts. Developing UIE systems is training-intensive;
generative models learn from large UIE datasets to increase the range of information types they can
accurately recognise. However, it is now common for UIE models be asked to extract content for ad-
hoc tasks for which no training data exists. In this paper, we argue that stacking more training
datasets is not the only answer; models can learn how to reason more effectively about unseen tasks,
and we introduce a new learning framework, SAMPO (Self-Adaptive Reasoning via Masked Preference
Optimization), to do this. SAMPO supervises the reasoning process directly using self-generated
reasoning traces; it learns how to adapt the reasoning trajectory and stopping criteria per example,
a capability that we show transfers to unseen schemas at inference time. Through extensive
experiments over 26 zero-shot UIE benchmarks, we show that SAMPO increases extraction effectiveness
by a statistically significant margin over the strongest baseline, while also reducing thinking
tokens (cost) by 26% on average, balancing extraction effectiveness with computational efficiency on
unseen extraction tasks.

---

### 7. SAFER-IE at CCL2026-MGBIE: Schema-Constrained Candidate Arbitration and Entity-Closed Relation Fusion

- arXiv: [2612.33312v1](https://arxiv.org/abs/2612.33312v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.33312v1)
- 作者: Chenhao Hu, Shi Ho Yin, Jie Wei, ZhiXian Xiao, Ruifeng Xu, Zhiling Zhou
- 发布时间: 2026-12-20T14:31:59Z
- 分类: cs.CL
- 相关性评分: 6
- 主题标签: 信息抽取、命名实体识别、关系抽取、schema约束、无微调、LLM仲裁、图融合、文档解析

**中文摘要**

> 该论文面向CCL2026-MGBIE无微调赛道，提出SAFER-IE系统，用于领域信息抽取。方法核心是：构造检索条件化的候选提案视图，将高精度骨干与偏召回并集分离，并限制LLM仲裁器仅执行保留、删除或符合schema的局部修订动作；在全图审计后冻结实体集合并对关系做单调剪枝；最终融合时把剪枝图作为精度核心，仅在全局一致性、schema校验、独立仲裁与端点闭合均满足时从全审计图或严格共识图恢复边。官方测试集整体得分0.4967，其中NER 0.7358、RE 0.3373，较组织方基线提升4.87个百分点。

**核心创新概述**

> 提出面向无训练领域信息抽取的schema约束候选仲裁与实体闭合关系融合框架，通过将LLM限定为局部修订仲裁者而非自由生成器，缓解多提示候选覆盖与精度之间的结构性矛盾。

**创新点拆解**

- 任务与流程设计：将无微调信息抽取拆解为提案视图构建、精度骨干与召回并集分离、LLM局部仲裁、全图审计、关系单调剪枝与受约束边恢复的多阶段流程。
- 方法设计：限制LLM仲裁器只执行keep、drop或schema合法的局部修复，抑制自由改写带来的span漂移与类型冲突。
- 融合策略：以剪枝图作为精度核心，并引入全局一致性、schema检查、独立仲裁和端点闭合四重门控条件恢复候选边。
- 实体闭合机制：在实体集合冻结后执行单调关系剪枝，保证关系融合阶段不会引入未闭合或不受支持的端点关系。

**当前局限**

> ['关系抽取得分0.3373明显低于NER的0.7358，说明关系融合与边恢复机制在高召回和复杂关系判断上仍有较大提升空间。', '系统依赖多视图提示、LLM仲裁与多阶段审计，推理流程复杂、调用成本较高，且对仲裁器判断质量的敏感度尚未充分量化。', '四重门控条件偏保守，可能压制低频但正确的长尾关系召回。', '缺少与有微调方法在同一数据设定下的充分对照及消融细节，整体提升中各组件的独立贡献不够清晰。']

**后续可改进方向**

- 针对关系抽取低分问题，引入关系类型感知的候选排序与端点一致性校验，减少保守剪枝带来的召回损失。
- 将LLM仲裁器替换为轻量可训练判别器或蒸馏小模型，在保持schema约束的同时降低推理成本并提升可复现性。
- 设计可学习或可校准的门控阈值，而非固定四重条件，以在Precision-Recall曲线上做更细粒度的权衡。
- 补充逐组件消融与错误分析，明确span漂移、类型冲突、关系不支持等错误在流水线各阶段的分布，为后续优化定位瓶颈。
- 探索实体冻结前的类型冲突消解机制，避免错误实体进入后续关系融合阶段造成级联误差。

**工程启发**

> 该工作提供了无微调条件下可落地的领域信息抽取流水线范式，schema约束的局部LLM仲裁与实体闭合关系融合可直接用于对标注数据稀缺、需快速冷启动的业务抽取场景，且其精度优先的核心图加受控边恢复思路便于工程化实现与风险控制。

**为什么值得关注**

> 论文聚焦OCR/文档解析下游的信息抽取任务，处理span漂移、类型冲突与不受支持关系等结构化抽取关键问题，其schema约束仲裁与关系融合方法对文档级实体关系抽取系统设计具有直接参考价值。

**原始摘要**

Training-free domain information extraction exhibits a structural precision-recall dilemma:
diversified prompting improves candidate coverage but amplifies span drift, type conflicts, and
unsupported relations. We present SAFER-IE (Schema-Aware Fusion and Evidence-grounded Revision for
Information Extraction), our system for the CCL2026-MGBIE no-finetuning track. SAFER-IE constructs
retrieval-conditioned proposal views, separates a precision backbone from a recall-oriented union,
and restricts an LLM arbiter to keep, drop, or schema-valid local fix actions. After a full-graph
audit, the entity set is frozen and relations are monotonically pruned. Final fusion treats the
pruned graph as a precision core and recovers an edge from the full-audit and strict-consensus
graphs only when global agreement, schema checks, independent arbitration, and endpoint closure all
hold. On the official test set, SAFER-IE obtains 0.4967 overall, including 0.7358 NER and 0.3373 RE,
improving the organizer baseline by 4.87 absolute points.

---

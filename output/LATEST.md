# OCR / 文档解析研究日报（2026-12-23）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-23 07:12:41`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日论文覆盖教育多模态生成、低资源文字OCR、漫画版面编辑、多语言文档理解及信息抽取推理优化。核心趋势是神经符号方法在低资源文字OCR中显著提升准确率，对话式交互成为文档编辑新范式，开源多语言模型扩展至文档视觉理解，自适应推理降低信息抽取成本。工程上需关注OCR后处理与版面感知校正、符号规则与学习结合、以及推理效率优化。

## 二、今日趋势判断

1) 神经符号方法在低资源文字OCR中表现突出，纯LLM零样本准确率极低，结合确定性符号工具包后大幅提升。2) 对话式交互与空间约束求解结合，实现鲁棒的文档版面编辑，尤其在OCR转写失败时通过字符匹配绕过问题。3) 开源多语言模型向文档视觉理解扩展，多语言文档理解基准成为新评测焦点。4) 信息抽取中自适应推理与偏好优化减少token成本，并提升零样本泛化。

## 三、今日论文概览

1. **HikmaProf: Design and Evaluation of an Integrated Generative AI Framework for Automated Multimodal Educational Content Generation** | 标签：文档解析、多模态生成、教育AI、端到端流水线、TTS、评估生成
2. **Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul** | 标签：低资源文字OCR、Unicode归一化、自动标音、神经符号、基准构建、文化遗产数字化
3. **PanelPatch: Editing Manga Layouts through Dialogue** | 标签：漫画OCR、版面编辑、对话式交互、空间约束求解、字符匹配
4. **Villanova2: Building Competitive Open LLMs for Five European Languages** | 标签：多语言模型、文档理解、视觉语言模型、开源基座、混合专家、分词器
5. **SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization** | 标签：信息抽取、零样本学习、推理优化、偏好优化、自适应推理、结构化抽取

## 四、今天 OCR / 文档解析论文里的主要创新点

- 神经符号集成：将确定性符号规则与神经网络结合，强制Unicode码点完整性并减少幻觉。
- 对话式交互与空间约束求解统一，支持基于引用字符的编辑定位，绕过OCR转写失败。
- 端到端多模态流水线整合文档解析、内容生成与评估，覆盖教育内容生产全链条。
- 自适应推理轨迹学习与掩码偏好优化，实现样本级推理路径与停止准则的动态调整。

## 五、后续 OCR 领域值得推进的改进方向

- 在复杂版面学术文档（含公式、图表、多栏）上系统评估OCR模块准确率，并引入版面感知的OCR后校正。
- 将Unicode 16.0码点完整性约束纳入OCR后处理与语言模型解码阶段，防止Pegon/Jawi码点折叠。
- 研究可学习的符号规则或神经符号联合训练方法，减少对人工规则的依赖并提升对未预见变体的泛化。
- 提升扫描件场景下的候选裁剪生成与字符匹配鲁棒性，引入版面感知的OCR检测与多尺度候选。
- 在文档理解基准中细化OCR子任务评测（文本识别、版面分析、表格解析），并报告低质量扫描件下的性能。
- 将自适应推理框架扩展到OCR后文本或含噪声的文档抽取任务，评估版面与识别错误下的鲁棒性。
- 研究对话中引用消歧与气泡ID持久化机制，处理多轮编辑后的ID漂移与遮挡。
- 探索对解析失败或低置信度区域的交互式修正机制，提升流水线在噪声文档上的鲁棒性。

## 六、工程落地启发

- 低资源文字OCR流水线应集成确定性符号工具包作为后处理，强制码点完整性和辅音完整性。
- 漫画或版面编辑系统在OCR不可靠时，可采用引用字符与候选裁剪直接匹配的定位策略。
- 多语言文档理解可基于开源视觉语言模型微调，但需补充OCR子任务评测和低质量扫描件鲁棒性验证。
- 信息抽取任务可采用自适应推理框架，通过偏好优化学习推理路径与停止准则，降低token成本。
- 教育多模态生成流水线需增加对解析失败区域的交互式修正机制，并系统评估OCR准确率与生成延迟。

## 七、优先关注论文

- **HikmaProf: Design and Evaluation of an Integrated Generative AI Framework for Automated Multimodal Educational Content Generation**：端到端多模态教育内容生成流水线，但文档解析准确率未报告，需关注其后续在复杂学术文档上的评估与交互式修正机制。
- **Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul**：低资源文字OCR基准与神经符号防护方案，显著提升准确率，但基准规模小，需关注扩展至手写/低质量扫描件及可学习符号规则的研究。
- **PanelPatch: Editing Manga Layouts through Dialogue**：对话式漫画版面编辑系统，在扫描件上精确编辑率仅20%，需关注其提升OCR噪声鲁棒性和多轮对话消歧的后续工作。
- **Villanova2: Building Competitive Open LLMs for Five European Languages**：开源多语言模型扩展至文档视觉理解，但OCR子任务性能未细化，需关注其OCR模块集成与低资源语言扩展。
- **SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization**：自适应推理框架降低信息抽取成本，但未评估OCR噪声文本鲁棒性，需关注其在文档版面结构化抽取上的应用。

## 八、论文逐篇解析

### 1. HikmaProf: Design and Evaluation of an Integrated Generative AI Framework for Automated Multimodal Educational Content Generation

- arXiv: [2612.36904v1](https://arxiv.org/abs/2612.36904v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.36904v1)
- 作者: Ahmed Sheikh, Hima Umayya, Ahmed El-Naggar, Zain Ul Abideen Tariq, Farhan Chak, Mowafahouseh
- 发布时间: 2026-12-22T12:20:03Z
- 分类: cs.CY, cs.AI
- 相关性评分: 12
- 主题标签: 文档解析、多模态生成、教育AI、端到端流水线、TTS、评估生成

**中文摘要**

> HikmaProf 是一个端到端生成式 AI 平台，可将上传的学术文档自动转换为结构化幻灯片、带旁白的视频讲座、多说话人教育播客、互动评估以及按需文档智能套件（包括基于文档的 AI 导师、结构化摘要和认证评估生成）。系统集成了文档解析、LLM 驱动的内容结构化、程序化 PowerPoint 渲染、多语言 TTS 与语音克隆、AI 主持人头像合成以及测验/判断题/闪卡生成。使用 DeepSeek 语言模型、XTTS v2 和 FFmpeg。基于特征的结构化评估对比六个竞品平台，显示 HikmaProf 在全部十个评估维度上实现完整覆盖，而竞品仅在窄能力上表现突出。

**核心创新概述**

> 首次将多模态教育内容生成的多个孤立阶段（幻灯片、旁白、播客、评估、文档智能）整合到单一自动化流水线中，并进行了系统的竞品特征覆盖评估。

**创新点拆解**

- 端到端多模态教育内容生成流水线设计，统一文档解析、内容结构化、PPT 渲染、TTS 语音克隆、头像合成与评估生成。
- 基于 DeepSeek 的内容生成与 XTTS v2 个性化语音合成的集成方案。
- 提出十维度特征覆盖评估框架，对六个主流平台进行结构化对比。

**当前局限**

> ['评估仅基于特征覆盖而非用户学习效果或内容质量的实证研究。', '未详细报告文档解析（OCR/版面分析）在复杂学术文档上的准确率与鲁棒性。', '系统依赖第三方模型与工具，缺乏端到端性能基准（如生成延迟、成本）。']

**后续可改进方向**

- 在复杂版面学术文档（含公式、图表、多栏）上系统评估文档解析与 OCR 模块的准确率，并引入版面感知的 OCR 后校正。
- 增加基于真实课堂或学习者的用户研究，量化生成内容的教学有效性与可理解性。
- 探索对解析失败或低置信度区域的交互式修正机制，提升流水线在噪声文档上的鲁棒性。

**工程启发**

> 为教育科技平台提供可复用的多模态内容生成参考架构，降低教师将学术材料转化为课堂资源的劳动成本，具备较高的产品化潜力。

**为什么值得关注**

> 文档解析是流水线的首要环节，该工作展示了 OCR/文档理解在教育内容生成中的集成方式，对 OCR 研究在端到端应用中的定位有参考价值。

**原始摘要**

Transforming academic documents into classroom-ready materials remains a labor-intensive process
that limits the scalability of personalized education. Existing AI-powered tools address isolated
stages of this pipeline, slide design, narration, or assessment generation, but none integrate these
capabilities into a single cohesive workflow. This paper presents HikmaProf, an end-to-end AI
platform that automatically converts uploaded documents into structured slide presentations,
narrated video lectures, multi-speaker educational podcasts, interactive assessments, and an on-
demand document-intelligence suite comprising a grounded AI tutor, structured summarization, and
certified-assessment generation. The system integrates document parsing, large language model-driven
content structuring, programmatic PowerPoint rendering, multilingual text-to-speech synthesis with
voice cloning, AI presenter-avatar compositing, and quiz, true/false, and flashcard generation
within one unified pipeline. HikmaProf leverages DeepSeek language models for content generation,
XTTS v2 for personalized voice synthesis, and FFmpeg for video compositing. A structured feature-
based evaluation against six competing platforms, Beautiful.ai, Gamma, Presentations.AI, Canva AI,
Kimi Slides, and NotebookLM, demonstrates that while each competitor excels in narrow capabilities,
none offers full-pipeline integration within the evaluated configurations. HikmaProf achieves
complete coverage across all ten evaluated feature dimensions, establishing a practical foundation
for scalable, personalized AI-driven educational content production.

---

### 2. Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul

- arXiv: [2612.34617v1](https://arxiv.org/abs/2612.34617v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.34617v1)
- 作者: Ridlo Abelian
- 发布时间: 2026-12-21T12:03:23Z
- 分类: cs.CL
- 相关性评分: 11
- 主题标签: 低资源文字OCR、Unicode归一化、自动标音、神经符号、基准构建、文化遗产数字化

**中文摘要**

> Turath-Nusantara v0.2 是一个针对东南亚伊斯兰文化遗产文本（包括无标音古典阿拉伯语 Kitab Kuning、爪夷文 Pegon、马来 Jawi 以及 Pesantren 行间语法注释 Makna Gandul）的清洁室 Apache-2.0 基准，包含 240 个平衡条目、4 个轨道，并配有一个零依赖确定性符号工具包和神经符号防护的自动标音流水线。评估显示纯 LLM 零样本准确率极低（23.75% 和 9.17%），Unicode 16.0 脚本归一化仅 5.00%，自动标音基础辅音幻觉率达 23.3%-31.7%。集成神经符号防护后整体准确率提升至 82.08% 和 77.50%，辅音完整性达 100%，并显著降低自动标音 DER。

**核心创新概述**

> 首次为 Pegon、Jawi 和 Makna Gandul 等低资源文字体系构建统一基准，并揭示纯 LLM 在 Unicode 16.0 脚本归一化和自动标音中的系统性失败模式，提出神经符号防护方案。

**创新点拆解**

- 构建覆盖 Kitab Kuning、Pegon、Jawi 和 Makna Gandul 四轨道的清洁室基准，填补低资源文字评测空白。
- 提出零依赖确定性符号工具包与神经符号防护的自动标音流水线，强制辅音完整性并保护 Unicode 16.0 码点。
- 系统量化纯 LLM 在 Pegon/Jawi 码点折叠和基础辅音幻觉上的失败模式。

**当前局限**

> ['基准规模较小（240 条），可能不足以覆盖全部变体与长尾书写现象。', '符号工具包依赖人工规则，对未预见书写变体的泛化能力有限。', '评估仅涉及两个 4-bit 量化开源模型，未覆盖更大规模或专门微调的模型。']

**后续可改进方向**

- 扩展基准规模与文字变体覆盖，引入真实手写或低质量扫描件以评估 OCR 鲁棒性。
- 研究可学习的符号规则或神经符号联合训练方法，减少对人工规则的依赖并提升对未预见变体的泛化。
- 将 Unicode 16.0 码点完整性约束纳入 OCR 后处理与语言模型解码阶段，防止 Pegon/Jawi 码点折叠。

**工程启发**

> 为东南亚伊斯兰文本的 OCR、转写和标音系统提供可复用的评测基准与确定性防护工具，可直接用于低资源文字 OCR 流水线的后处理与质量保障。

**为什么值得关注**

> 该工作直接涉及低资源文字 OCR、Unicode 脚本归一化与自动标音，对 OCR 在非拉丁文字和文化遗产数字化中的鲁棒性研究具有直接参考价值。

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

### 3. PanelPatch: Editing Manga Layouts through Dialogue

- arXiv: [2612.36238v1](https://arxiv.org/abs/2612.36238v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.36238v1)
- 作者: Jiaming Liu, Yuze Sun, Xuhui Li, Jun Tang
- 发布时间: 2026-12-22T03:58:42Z
- 分类: cs.AI
- 相关性评分: 10
- 主题标签: 漫画OCR、版面编辑、对话式交互、空间约束求解、字符匹配

**中文摘要**

> PanelPatch 是一个通过对话编辑漫画版面的系统。用户可引用某行文字以加宽对话气泡，再要求将其移开相邻气泡。引用仍标识同一气泡，但所需移动取决于新宽度。当转写失败时，PanelPatch 将引用字符直接与候选裁剪区域评分。系统求解空间约束并以同一气泡 ID 存储新框坐标。在 540 个可行 Manga109 请求上，PanelPatch 精确完成 83.33% 的编辑，而贪心转写为 50.74%；使用 Manga OCR 时精确编辑率分别达 98.52% 和 97.04%。在扫描件上完整系统精确完成 20.00% 的编辑。

**核心创新概述**

> 提出基于引用字符与候选裁剪直接匹配的编辑定位方法，绕过转写失败问题，并将对话式编辑与空间约束求解结合。

**创新点拆解**

- 引用字符直接对候选裁剪评分，避免依赖易失败的 OCR 转写进行气泡定位。
- 将对话式编辑意图解析与版面空间约束求解统一到同一气泡 ID 下的坐标更新。
- 在 Manga109 上构建 540 个可行编辑请求的评测集，并对比贪心转写与 Manga OCR 基线。

**当前局限**

> ['在真实扫描件上精确编辑率仅 20.00%，远低于标注框场景，说明对 OCR 噪声和版面变形敏感。', '系统假设存在可行的空间约束解，未充分处理不可行请求或冲突编辑。', '未评估多轮对话中引用消歧和气泡 ID 漂移的问题。']

**后续可改进方向**

- 提升扫描件场景下的候选裁剪生成与字符匹配鲁棒性，例如引入版面感知的 OCR 检测与多尺度候选。
- 研究对话中引用消歧与气泡 ID 持久化机制，处理多轮编辑后的 ID 漂移与遮挡。
- 扩展至不可行约束的检测与用户反馈，以及更复杂的多气泡联动编辑。

**工程启发**

> 为漫画数字化和本地化工具提供对话式版面编辑的可行方案，尤其在 OCR 转写不可靠时提供基于字符匹配的定位思路。

**为什么值得关注**

> 该工作展示了 OCR 失败时基于字符匹配的替代定位策略，对 OCR 在版面编辑和交互式文档处理中的鲁棒性设计有启发。

**原始摘要**

A manga letterer may quote a line to widen its speech balloon, then ask to move it clear of a
neighbor. The quotation still identifies the same balloon, but the required move depends on its new
width. When transcription fails, PanelPatch scores the quoted characters directly against candidate
crops. It solves the spatial constraints and stores the new box coordinates under the same balloon
ID. On 540 feasible Manga109 requests with annotated boxes, PanelPatch completed 83.33% of edits
exactly, compared with 50.74% for greedy transcription. With Manga OCR on the same boxes, exact edit
rates reached 98.52% for PanelPatch and 97.04% for nearest matching. On scans, the full system
completed 20.00% of edits exactly. For a move to contact, equal errors in the facing edges cancel in
the displacement but persist in the returned coordinates.

---

### 4. Villanova2: Building Competitive Open LLMs for Five European Languages

- arXiv: [2612.35911v1](https://arxiv.org/abs/2612.35911v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.35911v1)
- 作者: Stefano Simonazzi, Luca Tedeschini, Kamyar Zeinalipour, Giuseppe Curci, Matteo Gabburo, Daniela Baiamonte, Anna Murolo, Caterina Zapparoli, Elena Fano, Elisavet Soumaka, Fabrizio Esposito, Giovanni Maggiali, Lydia Stoyanova, Manuel Garcia Arriola, Mirko Bagni, Nataliia Kalugina, Raffaella Tornincasa, Samantha Scorpioni, Sean Cesare Lazzeri, Silvia Arruzzolo, Silvia Gardini, Simona Bisi, Stefania Caprara, Stefania Gentile, Veronica Di Marco, Veronica Villa, Andrea Zugarini
- 发布时间: 2026-12-21T21:57:47Z
- 分类: cs.CL, cs.AI
- 相关性评分: 7
- 主题标签: 多语言模型、文档理解、视觉语言模型、开源基座、混合专家、分词器

**中文摘要**

> Villanova2 是一个完全开源的欧洲五语言（英语、法语、德语、意大利语、西班牙语）语言模型家族，包含从零训练的 Villanova2-2B（2.4B 稠密 Transformer）和 Villanova2-15B-A3B（15.5B 总参数、3.9B 激活的混合专家模型）。两者共享为五语言构建的新分词器和 4.7T token 预训练流水线，上下文扩展至 128k。后训练结合监督微调、偏好优化和可验证奖励强化学习。在 37 个基座基准和 85 个指令微调基准上表现竞争力强。还扩展至视觉，聚焦文档，所得视觉语言模型在多语言文档理解基准 MDU 上在其规模类别中排名第一。

**核心创新概述**

> 构建了完全开源的欧洲多语言模型家族，并系统扩展到以文档为中心的视觉语言能力，在多语言文档理解基准上取得规模类别领先。

**创新点拆解**

- 为五种欧洲语言定制共享分词器，并从零训练 4.7T token 的 128k 上下文预训练流水线。
- 结合监督微调、偏好优化与可验证奖励强化学习的后训练范式。
- 将基座模型扩展到视觉并聚焦文档理解，构建多语言文档理解基准 MDU 并取得规模类别第一。

**当前局限**

> ['论文摘要未详细报告文档理解中 OCR 相关子任务（如文本识别、版面分析）的细粒度性能。', '视觉扩展的训练数据与对齐细节未充分披露，难以复现文档理解能力。', '多语言覆盖限于五种欧洲语言，未涉及非拉丁文字或低资源语言。']

**后续可改进方向**

- 在文档理解基准中细化 OCR 子任务评测（文本识别、版面分析、表格解析），并报告低质量扫描件下的性能。
- 探索将视觉编码器与 OCR 专用模块更紧密结合，提升高密度文本文档的识别与理解。
- 扩展到非拉丁文字和低资源语言，验证分词器与文档理解能力的跨文字泛化。

**工程启发**

> 提供可复用的开源多语言模型与文档理解视觉语言模型，可作为文档 OCR 与理解系统的基座，降低欧洲多语言文档处理的门槛。

**为什么值得关注**

> 该工作包含以文档为中心的视觉语言模型和多语言文档理解基准，与 OCR 及文档解析的基座模型研究直接相关。

**原始摘要**

We present Villanova2, a fully open-source family of language models for English, French, German,
Italian and Spanish. The family has two models, both trained from scratch: Villanova2-2B, a dense
Transformer with 2.4B parameters, and Villanova2-15B-A3B, a hybrid Mixture-of-Experts model with
15.5B total parameters, of which 3.9B are active per token. They share a new tokenizer, built for
the five target languages, and the same 4.7T-token pre-training pipeline, which extends the training
context up to 128k tokens. Post-training combines supervised fine-tuning, preference optimization
and reinforcement learning with verifiable rewards. Across 37 base-model benchmarks, both models
achieve competitive scores among models with comparable numbers of active parameters, trailing
significantly only models with 2-3x more active parameters. Across 85 benchmarks for instruction-
tuned models, Villanova2-2B is the best-performing EU model in its size class, outperforming strong
competitors such as Qwen3.5-2B. Villanova2-15B-A3B is likewise the best EU model in its size class,
competing with Kolibri-1 (78.1B-A3.5B) and Apertus-v1.5-70B despite requiring 4-5x less memory.
Outside English, Villanova2-15B-A3B has the highest average of all the European models we compare.
We also extend both base models to vision, with a focus on documents: the resulting vision-language
models rank first in their size classes on MDU, our multilingual document-understanding benchmark.

---

### 5. SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization

- arXiv: [2612.34791v1](https://arxiv.org/abs/2612.34791v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.34791v1)
- 作者: Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado, Richard McCreadie
- 发布时间: 2026-12-21T13:39:03Z
- 分类: cs.AI, cs.CL
- 相关性评分: 6
- 主题标签: 信息抽取、零样本学习、推理优化、偏好优化、自适应推理、结构化抽取

**中文摘要**

> SAMPO 是一个面向通用信息抽取（UIE）的自适应推理框架，通过掩码偏好优化直接监督自生成推理轨迹，学习为每个样本调整推理路径和停止准则，并将该能力迁移到推理时的未见模式。在 26 个零样本 UIE 基准上，SAMPO 相比最强基线显著提升抽取效果，同时平均减少 26% 的思考 token 成本。

**核心创新概述**

> 提出用自生成推理轨迹直接监督推理过程，并通过掩码偏好优化学习样本级自适应推理轨迹与停止准则，提升零样本 UIE 的泛化与效率。

**创新点拆解**

- 掩码偏好优化框架，利用自生成推理轨迹监督推理过程而非仅监督最终抽取结果。
- 样本级自适应推理路径与停止准则学习，并验证其向未见模式迁移的能力。
- 在 26 个零样本 UIE 基准上同时提升效果并降低平均 26% 的思考 token 成本。

**当前局限**

> ['依赖模型自生成推理轨迹的质量，若自生成轨迹存在偏差可能影响监督信号。', '未详细报告在长文档或 OCR 噪声文本上的信息抽取鲁棒性。', '零样本评估集中于 UIE 基准，未覆盖文档版面结构化抽取等 OCR 相关任务。']

**后续可改进方向**

- 将自适应推理框架扩展到 OCR 后文本或含噪声的文档抽取任务，评估版面与识别错误下的鲁棒性。
- 研究对自生成推理轨迹的质量过滤或验证机制，减少错误推理的监督污染。
- 结合文档结构信息（如版面、表格）设计模式感知的推理停止准则，提升结构化信息抽取效率。

**工程启发**

> 为无需训练数据的临时信息抽取任务提供可迁移的自适应推理方案，可降低知识库构建和智能体长上下文抽取的推理成本，对 OCR 后结构化抽取有借鉴意义。

**为什么值得关注**

> 该工作面向通用信息抽取与零样本模式迁移，与 OCR 后文本的结构化信息抽取和智能体长上下文事实抽取相关。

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

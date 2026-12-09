# OCR / 文档解析研究日报（2026-12-09）

## 报告说明

- 检索源：arXiv API
- 检索查询：`(all:"document parsing" OR all:"document understanding" OR all:"optical character recognition" OR all:OCR OR all:"layout analysis" OR all:"document layout analysis" OR all:"text recognition" OR all:"table recognition" OR all:"form understanding" OR all:"document intelligence" OR all:"page understanding" OR all:"scene text recognition" OR all:"handwritten text recognition" OR all:"information extraction") AND (cat:cs.CV OR cat:cs.AI OR cat:cs.CL OR cat:eess.IV)`
- 生成时间（UTC）：`2026-12-09 12:43:34`
- 大模型综合分析：`开启`

## 一、今日执行摘要

> 今日12篇论文中，与OCR/文档解析直接相关的核心工作集中在三条线：文档安全（SECURERESUME对简历解析做多层防御，注入召回85.83%、假阳性0%）、复杂版式合成与可验证优化（Stockmark-OCR用渲染即标注与可验证DPO/DAPO在日文复杂文档上取得93.58 Overall）、以及细粒度文本理解基准与训练（FineRich的FRBench覆盖90种任务组合）。此外，HalluciText揭示扩散修复中的文本幻觉并给出免训练测试时干预，YoJo展示OCR作为第二读者的多源级联校核；OmniDeBERTa明确将OCR任务排除在评估之外，提示单塔多模态嵌入在文字密集图像上仍是空白。多奖励优化（Harmony）与信息抽取（双尺度图学习、schema化LLM抽取）提供可复用的训练与抽取组件。

## 二、今日趋势判断

本期趋势可概括为四点：一是数据合成从“造数据”走向“按失败模式造数据并用可验证奖励闭环优化”，Stockmark-OCR与FineRich分别以渲染即标注+可验证偏好/策略优化、HTML合成+两阶段训练形成完整范式；二是安全从附加过滤升级为覆盖输入容器、隐藏内容、提示注入、PII与输出护栏的全流程架构；三是OCR与生成模型的边界在模糊，OCR置信度被同时用作幻觉检测信号（HalluciText）与级联验证判据（YoJo）；四是评估走向细粒度组合覆盖（FRBench的90种组合），而多模态嵌入模型（OmniDeBERTa）仍回避OCR任务，说明文字密集理解尚未被通用嵌入架构消化。

## 三、今日论文概览

1. **Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats** | 标签：文档安全、提示注入、OCR安全、简历解析、PII脱敏、多层防御
2. **Stockmark-OCR: Failure-Driven Render-as-Annotation Synthesis with Verifiable Preference and Policy Optimization for Complex Japanese Documents** | 标签：日文OCR、数据合成、偏好优化、策略优化、复杂版式、端到端OCR
3. **HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration** | 标签：文本幻觉、扩散模型、图像修复、OCR置信度、测试时引导、VLM
4. **IntentSum: User Intent Summarization from GUI Trajectories with Lightweight Text Models** | 标签：GUI理解、用户意图、OCR差分、轻量模型、离线推理
5. **FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis** | 标签：细粒度文本理解、多模态大模型、HTML合成、基准构建、GRPO、OCR
6. **Harmony without Uniformity: Towards Weight-Free Multi-Reward Reinforcement Learning** | 标签：多奖励强化学习、无权重优化、奖励空间、OCR奖励、文本到图像
7. **A standardized schema for automated meta-analysis of white-matter tracts literature** | 标签：LLM信息抽取、本体与受控词表、文献元分析、神经影像、schema抽取
8. **Bridging Local and Global Knowledge Gap: An LLM Augmented Dual-Scale Graph Learning Framework for Joint Information Extraction** | 标签：联合信息抽取、图神经网络、大语言模型增强、位置建模、知识图谱
9. **YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video** | 标签：路牌OCR、多源级联验证、地图属性校核、驾驶视频、零训练推断
10. **OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech** | 标签：多模态嵌入、单主干编码器、知识蒸馏、参数高效、语音与视觉编码

## 四、今天 OCR / 文档解析论文里的主要创新点

- 以可验证信号替代人工标注构建训练监督：Stockmark-OCR用原生数字PDF文本层做DPO/DAPO奖励，FineRich用源图像到HTML的可追溯合成标注。
- 按模型失败模式定向生成训练数据，Stockmark-OCR显式惩罚漏文本、文本吞入图形、局部重复、跨页顺序错误等日文排版典型错误。
- 将OCR置信度作为下游决策信号：HalluciText用于加权CFG与VLM引导的测试时纠正，YoJo用于级联采纳/转交/未知判定。
- 免训练、模型无关的测试时干预：HalluciText仅操作噪声预测或潜在表示，YoJo以固定问题-选项概率替代训练专用检测器。
- 多层安全护栏贯穿文档解析流水线：SECURERESUME结合容器验证、隐藏内容检测、语言感知注入筛查、PII脱敏与提取后护栏。
- 轻量化离线方案：IntentSum用247M模型+GUI动作引导OCR差分实现1.014秒/轨迹的离线意图摘要。
- 用本体/受控词表约束LLM抽取：白质纤维束元分析框架将Uberon、SNOMED CT与TractSeg术语统一后约束抽取，F1提升至多18%。

## 五、后续 OCR 领域值得推进的改进方向

- 在Stockmark-OCR的渲染即标注合成上做跨语言扩展：将竖排、注音、跨页等日文模板抽象为可配置的排版参数，验证中文古籍、阿拉伯文右到左文本与韩文混排，并量化真实扫描件与合成页之间的域差距。
- 把可验证偏好/策略优化从原生数字PDF推广到扫描件：先用高质量OCR模型为扫描页生成伪文本层并附置信度，仅在置信度高的区域启用可验证奖励，评估伪标签噪声对DPO/DAPO收敛的影响。
- 对SECURERESUME做攻击面补全：针对伪装文本仅69.39%的阻断率，构造同色/透明/零宽字符、PDF注释层、嵌入图像文字的对抗集，并把隐藏内容检测做成可复用的文档预处理组件。
- 建立文本幻觉的统一评估协议：在HalluciText的OCR置信度代理之外，加入字符级与词级幻觉标注，覆盖文档扫描、老照片、低分辨率截图三类退化，并测量V-TTG的推理开销与精度增益比。
- 在FRBench的90种任务组合上做消融驱动的训练配方研究：分离前缀引导OPSD与多任务GRPO各自的贡献，考察合成34K数据与真实标注混合比例对泛化的影响。
- 填补OmniDeBERTa明确排除的OCR任务空白：在文档与场景文字密集图像上评估单主干编码器的细粒度文字表征，并研究离散码蒸馏能否迁移到文字检测与识别。
- 将YoJo的多源级联验证模式产品化：把决策模型读数、独立OCR读数与实测车速的一致性校验抽象为可插拔规则，扩展到车道数、转向限制等属性，并评估本地化离线推断替代在线API的可行性。
- 把IntentSum的动作引导OCR差分推广到文档工作流：在表单填写、PDF批注等场景中只对变更区域做OCR，测量差分策略相对全页OCR的延迟与精度收益。
- 为文档解析构建奖励空间层面的多目标优化：以Harmony的无权重支配体积方法同时优化文本召回、阅读顺序与幻觉率，避免在漏检与误检之间人工调权重。

## 六、工程落地启发

- 处理不可信上传文档（简历、合同）的系统应参照SECURERESUME把安全控制放在解析前后两侧，并接受约14%的注入漏检，配套人工复核而非宣称完全拦截。
- 日文或复杂多栏竖排文档的OCR可直接评估Stockmark-OCR的0.8B端到端模型，其合成流水线能显著降低标注成本，但扫描件场景需自行补充训练与验证。
- 图像修复或文档增强产品应接入HalluciText式的OCR置信度检查，至少在输出前对低置信文本区域做标记，避免生成看似清晰但错误的文字。
- 有原生数字PDF文本层的场景应优先利用其为训练监督做偏好优化，这比纯人工转录便宜且可规模化。
- 需要离线隐私保护的GUI或文档意图理解可参考IntentSum的轻量路线（247M、约1秒/轨迹），不要默认上7B多模态模型。
- 地图、票据等需要校核的属性抽取可复用YoJo的级联思路：高置信模型读数+独立OCR读数做交叉验证，仅在高一致时提出修正并保留人工确认环节。
- 多目标生成任务（如同时要求文本准确与图像质量）可试点Harmony的无权重多奖励优化，减少权重调参工作量，但需先验证奖励数量增加后的计算开销。
- 搭建细粒度文本理解能力评估时，可直接采用FRBench的6图像类型×3粒度×5任务域组合框架，避免只测单一文档问答任务导致的乐观偏差。

## 七、优先关注论文

- **Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats**：首个覆盖容器验证到输出护栏的简历解析多层防御架构，但注入召回85.83%、伪装文本阻断仅69.39%，漏检率与假阳性对生产可用性的影响需持续跟踪后续版本。
- **Stockmark-OCR: Failure-Driven Render-as-Annotation Synthesis with Verifiable Preference and Policy Optimization for Complex Japanese Documents**：0.8B模型在复杂日文文档上取得93.58 Overall，渲染即标注+可验证优化的组合具备可迁移性；需关注其扫描件适用性与跨语言扩展的实际效果。
- **HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration**：文本幻觉是文档修复类产品的信任隐患，其免训练测试时干预若开源易集成；需验证OCR置信度在低质量字体与退化条件下的可靠性。
- **FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis**：FRBench的90种任务组合可作为细粒度文本理解的评估基线，HTML合成流水线可能成为低成本数据来源；需关注合成与真实分布的差距。
- **OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech**：单主干多模态嵌入在参数效率上有明显优势，但明确排除了OCR任务；其在文字密集图像上的能力空白是文档检索系统的潜在风险点，值得跟踪后续补充评估。
- **YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video**：OCR作为第二读者的级联校核模式可迁移到票据、路牌等属性抽取场景，零训练部署成本低；但实验仅四次自采驾驶，规模化鲁棒性待验证。

## 八、论文逐篇解析

### 1. Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats

- arXiv: [2612.13226v1](https://arxiv.org/abs/2612.13226v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.13226v1)
- 作者: Sai Yashwant, Siddhartha Jain, Shreyash Gupta, Aswin Samayapurathan, Shubham
- 发布时间: 2026-12-08T14:07:50Z
- 分类: cs.AI
- 相关性评分: 27
- 主题标签: 文档安全、提示注入、OCR安全、简历解析、PII脱敏、多层防御

**中文摘要**

> 该论文提出SECURERESUME，一个多层架构，用于保护基于LLM的简历解析系统免受对抗性文档威胁。系统结合容器验证、隐藏内容分析、规范化提示注入筛查、语言感知控制、PII脱敏和提取后护栏。在120份注入简历和67份干净简历上评估，注入召回率85.83%，精度100%，假阴性率14.17%，假阳性率0%。隐藏内容阻断率：伪装文本69.39%，小字体文本86.84%。PII召回率：邮箱100%，电话99.53%，LinkedIn标识符98.68%。在161份文档的字段准确率评估中，安全配置达到87.64%字段准确率，92.08%精度，7.52%幻觉率。

**核心创新概述**

> 针对简历解析场景，系统性地整合了文档容器验证、隐藏内容检测、提示注入筛查、PII脱敏和提取后护栏，形成多层防御架构，并定义了14种语言的安全策略。

**创新点拆解**

- 提出多层防御架构，覆盖从文档输入到结构化输出的全流程安全威胁。
- 设计隐藏内容分析模块，检测人类不可见但机器可读的文本（如伪装文本、小字体文本）。
- 实现语言感知的提示注入筛查，支持14种语言，处理多语言对抗内容。
- 集成PII脱敏与提取后护栏，在生成模型前后均设置安全控制。
- 构建包含注入和干净简历的评估数据集，量化安全与效用权衡。

**当前局限**

> 注入召回率为85.83%，存在14.17%的漏检；隐藏内容阻断率对伪装文本仅69.39%，仍有提升空间；评估数据集规模有限（120+67份），可能未覆盖所有攻击变体；假阳性报警在161份文档中出现2例，可能影响正常简历处理。

**工程启发**

> 为简历解析系统提供了可部署的安全框架，尤其适用于招聘平台和HR系统处理不可信上传文档，能有效降低提示注入和隐私泄露风险，平衡安全性与解析准确率。

**为什么值得关注**

> 论文直接涉及OCR与LLM结合的文档解析系统安全，讨论了OCR提取文本后的提示注入、隐藏内容等威胁，与OCR研究中的文档安全与鲁棒性高度相关。

**原始摘要**

Resume parsing systems increasingly combine local text extraction, optical character recognition
(OCR), vision models, and large language models (LLMs) to transform heterogeneous documents into
structured candidate profiles. This capability creates an untrusted-document boundary: an uploaded
resume can contain instructions directed at an LLM, machine-readable text concealed from human
reviewers, Unicode and encoding evasions, multilingual adversarial content, or sensitive personal
data. We present SECURERESUME, a finalized multi-layer architecture that places container
validation, hidden-content analysis, normalized prompt-injection screening, language-aware controls,
personally identifiable information (PII) redaction, and post-extraction guardrails around the
generative model. The system accepts PDF, Word, text, rich-text, and image inputs; supports native-
text, OCR, and vision routing; and defines security policies for 14 languages. On 120 prompt-
injected and 67 clean resumes, the final evaluation reports 85.83% injection recall, 100% precision,
a 14.17% false-negative rate, and a 0% false-positive rate. Hidden-content blocking reaches 69.39%
for camouflaged text and 86.84% for small-font text, while PII recall is 100% for email, 99.53% for
phone numbers, and 98.68% for LinkedIn identifiers. In the 161-document field-accuracy evaluation,
the security gate passes 157 resumes and blocks four: two with detected hidden keywords and two
false-positive alarms. The security-enabled configuration achieves 87.64% field accuracy, 92.08%
precision, and a 7.52% hallucination rate, compared with 87.45%, 91.18%, and 8.45%, respectively,
with controls disabled. The results demonstrate that representation-aware, defense-in-depth controls
can materially reduce adversarial-document risk while retaining high structured-extraction
precision.

---

### 2. Stockmark-OCR: Failure-Driven Render-as-Annotation Synthesis with Verifiable Preference and Policy Optimization for Complex Japanese Documents

- arXiv: [2612.12515v1](https://arxiv.org/abs/2612.12515v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.12515v1)
- 作者: Shi Chen, Hayato Aida, Makoto Morinaga, Kosuke Arima
- 发布时间: 2026-12-08T05:42:10Z
- 分类: cs.CL
- 相关性评分: 27
- 主题标签: 日文OCR、数据合成、偏好优化、策略优化、复杂版式、端到端OCR

**中文摘要**

> 本文提出Stockmark-OCR，一个0.8B参数的端到端结构化OCR模型，针对复杂日文文档。方法包括：1）失败驱动的渲染即标注合成数据引擎，通过代码描述页面并渲染，直接获得块类别、边界框、阅读顺序和文本，原生覆盖竖排、横排混排、多栏、跨页、注音、合成手写等，根据模型失败模式决定合成内容，支持约60万合成页的课程学习；2）可验证偏好与策略优化，利用原生数字PDF的文本层作为可验证参考，先进行DPO的验证偏好优化，再用DAPO进行验证策略优化，优化复合可验证奖励，显式编码漏文本、文本吞入图形、局部重复、跨页顺序错误等典型失败。在OmniDocBench-JASyn上Overall得分93.58，文本编辑距离0.0579。

**核心创新概述**

> 针对日文文档的复杂排版特性，提出失败驱动的渲染即标注合成数据方法，并结合可验证偏好与策略优化，无需人工转录真实页面。

**创新点拆解**

- 提出渲染即标注的数据合成引擎，将页面描述为代码并渲染，自动生成块类别、边界框、阅读顺序和文本标注，覆盖竖排、注音、跨页等复杂版式。
- 设计失败驱动的合成策略，根据模型当前失败模式决定合成内容，并引入难度分级支持课程学习。
- 利用原生数字PDF文本层作为可验证参考，实现无需人工标注的偏好优化。
- 提出可验证策略优化，使用DAPO在线优化复合可验证奖励，显式惩罚日文文档典型错误（漏文本、文本吞入图形、局部重复、跨页顺序错误）。
- 在DPO阶段使用同策略偏好数据，用模型自身好样本纠正贪心解码路径。

**当前局限**

> 模型参数量0.8B，可能限制对极复杂版式的泛化能力；合成数据与真实文档存在域差距，尽管使用了真实PDF文本层进行偏好优化；仅针对日文文档评估，跨语言泛化性未知；依赖原生数字PDF文本层，对扫描版文档的适用性受限。

**工程启发**

> 为日文文档OCR提供了高精度端到端解决方案，合成数据流水线可显著降低标注成本，可验证优化方法易于集成到现有训练流程，适用于金融、行政等日文文档处理场景。

**为什么值得关注**

> 论文聚焦OCR模型架构、数据合成和训练范式，直接涉及复杂文档解析，与OCR研究核心方向高度相关。

**原始摘要**

We present Stockmark-OCR, a 0.8B-parameter end-to-end structured OCR model for complex Japanese
documents. Mixed vertical and horizontal writing, non-local reading orders induced by multi-column
layouts and two-page spreads, a very large mixed character set, and handwriting make Japanese
documents a weak spot of existing document parsing models. We address this with two methods. The
first is failure-driven render-as-annotation synthesis: a data engine describes pages as code and
renders them, so that block classes, bounding boxes, reading order, and text are all taken directly
from the rendering process. This natively covers vertical typesetting, tate-chu-yoko, warichu,
furigana, two-page spreads, and synthetic handwriting; what to synthesize is decided by the model's
failure patterns, and a difficulty grading supports curriculum learning on about 600K synthetic
pages. The second is verifiable preference and policy optimization: using the text layer of born-
digital PDFs as a verifiable reference, which removes the need for human transcription of real
pages, we first perform Verifiable Preference Optimization with DPO on on-policy preference data,
correcting the model's greedy decoding path with its own good samples, and then Verifiable Policy
Optimization with DAPO, optimizing online a composite verifiable reward that explicitly encodes
typical failures of Japanese documents such as missed text, text swallowed into figures, local
repetition, and spread-order errors. Stockmark-OCR achieves an Overall score of 93.58 and a text
edit distance of 0.0579 on OmniDocBench-JASyn, both the best among all compared models. It obtains
the lowest CER (0.0628) on the real vertical-document benchmark VJRODa, and a 1-CER of 0.8849 on
JaWildText handwriting OCR, the highest among end-to-end document parsing models with up to 3B
parameters.

---

### 3. HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration

- arXiv: [2612.12446v1](https://arxiv.org/abs/2612.12446v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.12446v1)
- 作者: Zhiming Hu, Angela Ye, Ran Zhang, Tristan Ty Aumentado-Armstrong, Samrudhdhi B. Rangrej, Faraz Ali, Dong Huo, Konstantinos Derpanis, Alex Levinshtein, Iqbal Mohomed
- 发布时间: 2026-12-08T04:17:33Z
- 分类: cs.CV, cs.AI
- 相关性评分: 18
- 主题标签: 文本幻觉、扩散模型、图像修复、OCR置信度、测试时引导、VLM

**中文摘要**

> 本文研究扩散模型图像修复中的文本幻觉问题，即模型生成看似清晰但事实错误的文字。通过系统研究发现全局条件不足，OCR置信度能可靠预测词级正确性。提出HalluciText，一种免训练框架，包含两个干预：1）置信度加权无分类器引导（CW-CFG），根据OCR置信度将引导能量集中在文本区域，提高文本召回；2）VLM引导的测试时引导（V-TTG），利用视觉语言模型识别幻觉区域并向忠实参考纠正，提高文本精度。两者仅操作噪声预测或潜在表示，与扩散骨干和文本检测器无关。

**核心创新概述**

> 首次系统研究扩散图像修复中的文本幻觉，并提出基于OCR置信度和VLM的免训练测试时干预方法，无需重新训练模型。

**创新点拆解**

- 揭示扩散修复模型中文本幻觉的系统性失败模式，并证明OCR置信度可预测词级正确性。
- 提出置信度加权无分类器引导（CW-CFG），将引导能量按OCR置信度加权聚焦于文本区域，提升文本召回。
- 提出VLM引导的测试时引导（V-TTG），利用VLM检测幻觉区域并引导修正，提升文本精度。
- 方法免训练、模型无关，仅作用于噪声预测或潜在表示，易于集成到现有扩散修复流程。

**当前局限**

> 依赖OCR置信度作为正确性代理，可能在某些字体或退化条件下不准确；VLM引导增加推理开销；未在极端退化或低分辨率文本上充分评估；可能无法纠正完全缺失的文本区域。

**工程启发**

> 为图像修复产品提供即插即用的文本保真度提升方案，尤其适用于文档扫描、老照片修复等场景，能显著减少误导性文字生成，增强用户信任。

**为什么值得关注**

> 论文涉及OCR置信度在扩散模型文本生成质量评估中的应用，以及文本幻觉检测与纠正，与OCR在生成式模型中的质量保障相关。

**原始摘要**

Diffusion-based image restoration models produce visually compelling results but systematically
hallucinate text, generating characters that appear sharp and legible yet are factually incorrect.
As text fidelity emerges as a key requirement for real-world image restoration, this failure mode
poses a fundamental barrier to wide deployments of diffusion-based models: a model that replaces
degraded-but-faithful text with sharp-but-wrong text misleads users and erodes trust. Recent text-
aware models mitigate this by feeding text extracted from intermediate outputs or low-resolution
(LR) images into the prompt, but they provide no mechanism to detect or correct the hallucinations
that still commonly arise. In this work, we present a systematic study on how to improve text
restoration during denoising, demonstrating that standard global conditioning alone is inadequate
and that optical character recognition (OCR) confidence scores reliably predict word-level
correctness. Grounded in these findings, we propose HalluciText, a training-free framework
consisting of two complementary interventions: (i) Confidence-Weighted Classifier-Free Guidance (CW-
CFG), which concentrates guidance energy on text regions weighted by OCR confidence to improve text
recall; and (ii) VLM-Guided Test-Time Guidance (V-TTG), which leverages a vision-language model
(VLM) to identify hallucinated regions and corrects them towards a faithful reference, improving
text precision. Both operate solely on the noise prediction or latent representation, making them
agnostic to the diffusion backbone and text spotting model. We demonstrate the effectiveness of
HalluciText on state-of-the-art (SOTA) text-aware models, achieving up to 4.42 points of improvement
in end-to-end text recognition F1 on several datasets without degrading image quality.

---

### 4. IntentSum: User Intent Summarization from GUI Trajectories with Lightweight Text Models

- arXiv: [2612.13160v1](https://arxiv.org/abs/2612.13160v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.13160v1)
- 作者: Yirui Zhan, Ji Deng, Jun Gao
- 发布时间: 2026-12-08T13:24:55Z
- 分类: cs.AI
- 相关性评分: 16
- 主题标签: GUI理解、用户意图、OCR差分、轻量模型、离线推理

**中文摘要**

> 本文提出IntentSum，利用本地OCR和小型文本编码器-解码器从GUI交互轨迹中离线推断用户意图。动作引导的OCR差分记录交互后新出现或更新的文本。FLAN-T5-base（247M参数）平均相对BiFact F1比更大基线提升4.1%，端到端推理每轨迹1.014秒（RTX A6000），比7B基线快2.5倍。

**核心创新概述**

> 结合本地OCR与轻量文本模型实现完全离线的用户意图摘要，避免使用计算昂贵的多模态大模型。

**创新点拆解**

- 提出动作引导的OCR差分方法，仅提取交互后新出现或更新的文本，减少冗余信息。
- 使用247M参数的FLAN-T5-base实现高效意图摘要，性能超过更大基线。
- 设计完全离线的端到端流程，保护用户隐私且降低计算成本。

**当前局限**

> 仅利用文本UI元素，忽略视觉布局和图像信息；OCR误差可能传播到意图摘要；评估可能局限于特定GUI环境；未处理动态或非文本交互（如拖拽）。

**工程启发**

> 为个性化助手和推荐系统提供低成本的离线意图理解方案，适合部署在边缘设备，保护隐私的同时实现实时响应。

**为什么值得关注**

> 论文使用OCR作为GUI文本提取的核心组件，并研究OCR结果的下游应用，与OCR在用户界面理解中的角色相关。

**原始摘要**

Summarizing user intent from historical GUI interactions is a key capability for building
personalized user memory, enabling applications such as proactive recommendation and personalized
assistance. But existing approaches often rely on computationally expensive multimodal models. Yet,
many GUI trajectories contain useful intent cues in textual UI elements, while user actions help
identify the most relevant information. Thus we introduce \textbf{IntentSum}, which combines local
optical character recognition (OCR) with a small text encoder--decoder to infer the goal fully
offline. Its action-guided OCR differencing records newly visible or updated text after an
interaction on the same page. With only 247M parameters, FLAN-T5-base (247M) achieves an average
relative BiFact F1 improvement of 4.1\% over larger baselines. End-to-end inference takes 1.014
seconds per trajectory on a single RTX A6000, making IntentSum 2.5$\times$ faster than the 7B
baseline. The source code is available at: https://github.com/marlcplhra/IntentSum.

---

### 5. FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis

- arXiv: [2612.11339v1](https://arxiv.org/abs/2612.11339v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.11339v1)
- 作者: Beibei Zhang, Zongyi Li, Jun Lan, Zhiheng Li, Huijia Zhu, Weiqiang Wang
- 发布时间: 2026-12-07T15:50:56Z
- 分类: cs.CV
- 相关性评分: 14
- 主题标签: 细粒度文本理解、多模态大模型、HTML合成、基准构建、GRPO、OCR

**中文摘要**

> 本文提出FRBench，一个全面基准，覆盖6种图像类型、3个粒度级别和5个任务域的所有90种组合，用于评估细粒度文本丰富图像理解。开发了基于HTML的合成流水线，将源图像转换为HTML并编辑查询相关证据区域以增加局部信息密度，自动构建34K训练集。提出FineRich两阶段训练方法：1）前缀引导的区域到图像OPSD阶段，增强基础细粒度文本识别；2）多任务GRPO训练阶段，使模型专精于多样TIU任务。实验表明FineRich在FRBench上领先，并在其他细粒度TIU和通用OCR基准上提升，展现强泛化能力。

**核心创新概述**

> 构建了全面覆盖细粒度文本图像理解组合的基准FRBench，并提出基于HTML合成的数据构建流水线和两阶段训练方法FineRich。

**创新点拆解**

- 设计FRBench基准，系统覆盖6种图像类型、3种粒度、5种任务域的90种组合，全面评估细粒度TIU。
- 提出基于HTML的合成流水线，将源图像转换为HTML并编辑证据区域，生成源可追溯的TIU标注。
- 自动构建34K训练集，支持大规模训练。
- 提出两阶段训练方法：前缀引导的区域到图像OPSD增强文本识别，多任务GRPO专精多样TIU任务。

**当前局限**

> 合成数据与真实图像可能存在分布差异；基准虽全面但任务定义可能仍有限；两阶段训练增加计算成本；未充分评估极端长文本或复杂布局。

**工程启发**

> 为多模态大模型的细粒度文本理解提供标准化评估和训练方案，可提升文档问答、图表理解等应用的准确性，合成流水线降低标注成本。

**为什么值得关注**

> 论文聚焦文本丰富图像的理解与OCR能力增强，涉及OCR基准构建和训练方法，与OCR在MLLM中的集成和评估密切相关。

**原始摘要**

Fine-grained Text-rich Image Understanding (Fine-grained TIU) is challenging for multimodal large
language models (MLLMs) to accurately perceive and understand textual details from their long visual
contexts. However, existing benchmarks remain limited in scope and cannot comprehensively evaluate
these capabilities. In this paper, we introduce FRBench, a holistic benchmark that systematically
covers all 90 combinations of six image types, three granularity levels, and five task domains,
enabling a thorough evaluation for fine-grained TIU. To construct high-quality data, we develop a
versatile HTML-based synthesis pipeline that renders diverse text-rich images and derives source-
traceable TIU annotations. Specifically, we convert source images into HTML and edit evidence region
related to the query to increase local information density. Using this pipeline, we further
automatically build a 34K training set and propose FineRich, a novel two-stage training method for
fine-grained TIU, which includes: 1) a prefix-guided region-to-image OPSD stage that first
strengthens basic fine-grained text recognition; and 2) a multi-task GRPO training stage further
specializes the model across diverse TIU tasks. Experiments show that FineRich achieves leading
performance on FRBench while improving performance on other fine-grained TIU and general OCR
benchmarks, demonstrating strong fine-grained capabilities and remarkable generalization. Our code
is available at https://github.com/inclusionAI/FineRich.

---

### 6. Harmony without Uniformity: Towards Weight-Free Multi-Reward Reinforcement Learning

- arXiv: [2612.11922v1](https://arxiv.org/abs/2612.11922v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.11922v1)
- 作者: Xu Ma, Yitian Zhang, Xiaohang Zhan, Yilin Wang, Ding Liu, Yuqian Zhou, Difan Liu, Yiqun Mei, Zihan Wang, Songtao Xu, Yun Fu
- 发布时间: 2026-12-07T19:00:38Z
- 分类: cs.CV, cs.LG
- 相关性评分: 9
- 主题标签: 多奖励强化学习、无权重优化、奖励空间、OCR奖励、文本到图像

**中文摘要**

> 本文挑战多奖励强化学习中通过加权求和统一奖励的常见假设，提出无权重多奖励RL方法Harmony。Harmony根据样本在奖励空间中所支配的区域判断，训练策略扩大支配体积，无需权重，受最弱奖励约束，动态强调每个样本在同伴中排名最低的奖励。引入拉格朗日约束以满足特定奖励要求（如图像生成中的OCR）。在文本到图像任务和语言模型上验证，Harmony优于强基线，并能将奖励导向指定目标。

**核心创新概述**

> 提出无权重多奖励RL方法，通过奖励空间支配体积优化实现奖励和谐，避免权重调参和奖励间的权衡。

**创新点拆解**

- 挑战奖励可交换的假设，提出基于奖励空间支配区域的多奖励优化框架。
- 设计无权重训练目标，受最弱奖励约束，动态强调每个样本表现最差的奖励。
- 引入拉格朗日约束，无需手动设置权重即可满足特定奖励要求（如OCR精度）。
- 在文本到图像和语言模型任务上验证方法的通用性和有效性。

**当前局限**

> 支配体积的计算可能随奖励数量增加而复杂；理论保证可能依赖奖励的连续性；未在超大规模模型上验证；拉格朗日约束的收敛性需进一步分析。

**工程启发**

> 为需要多目标优化的生成任务（如图像生成中同时保证文本准确性和美观性）提供无需权重调参的训练方案，简化工程部署，尤其适用于OCR质量作为关键奖励的场景。

**为什么值得关注**

> 论文明确涉及OCR作为图像生成中的奖励约束，与OCR在生成模型质量优化中的应用相关。

**原始摘要**

Rewards can harmonize without uniformity. Multi-reward Reinforcement Learning (RL) has become an
essential post-training stage for frontier models. A common assumption behind current methods is
that rewards can be exchanged through weights, converting a multi-reward learning problem into a
single-reward one by a weighted summation of (normalized) rewards. While simple, we challenge such
an assumption behind. First, rewards resist uniformity, as their entanglement complicates optimal
weighting. Second, harmony is not a trade, demanding simultaneous improvement across all rewards.
Third, uniformity breaks harmony, as it allows easily optimized rewards to dominate. In this work,
we propose a weight-free multi-reward RL method, Harmony. Rather than combining rewards into scalar,
Harmony judges each sample by the region of reward space it dominates, and trains the policy to
enlarge this dominance volume. The rewards are never made uniform, yet they move in harmony.
Requiring no weights, Harmony is bounded by the weakest reward, dynamically emphasizing the rewards
on which each sample ranks lowest among its peers in each iteration. Furthermore, we empower Harmony
with a Lagrangian constraint without hand-set weights to meet real-world scenarios that have
detailed reward requirements, such as OCR in image generation. Experiments across various text-to-
image tasks and RL algorithms demonstrate that Harmony outperforms strong baselines and can steer a
reward toward a specified target when required. Experiments on language models further show its
generalization ability. Code is available at https://github.com/ma-xu/Harmony.

---

### 7. A standardized schema for automated meta-analysis of white-matter tracts literature

- arXiv: [2612.13658v1](https://arxiv.org/abs/2612.13658v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.13658v1)
- 作者: Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, Franco Pestilli
- 发布时间: 2026-12-08T18:40:24Z
- 分类: q-bio.NC, cs.CL, q-bio.QM
- 相关性评分: 6
- 主题标签: LLM信息抽取、本体与受控词表、文献元分析、神经影像、schema抽取

**中文摘要**

> 针对脑白质纤维束文献快速增长且缺乏标准化报告、阻碍自动信息抽取的问题，作者构建了基于模式（schema）、由大语言模型驱动的白质信息抽取框架，其核心是融合脑图谱、TractSeg 等处理流程以及 Uberon、SNOMED CT 等生物医学本体，构建统一的纤维束词表。在手工标注的 PubMed 痴呆症文献数据集上评估，该框架在五个大语言模型中的四个上把纤维束抽取 F1 提升至多 18%（所有 q < 0.001），表明词表引导的大模型抽取可支撑白质研究的大规模元分析。

**核心创新概述**

> 把生物医学本体与影像处理流程的术语统一成受控词表，并用它约束大语言模型完成白质纤维束的文献信息抽取，形成可复用的模式化抽取框架。

**创新点拆解**

- 构建融合脑图谱、TractSeg 等流程与 Uberon/SNOMED CT 本体的统一纤维束词表，缓解术语异质性
- 设计基于 schema 的大语言模型抽取框架，将受控词表作为先验约束引入抽取过程
- 针对白质文献元分析任务定义标准化抽取字段，并建立人工标注评估集

**当前局限**

> 评估仅限 PubMed 痴呆症相关文献与纤维束这一狭窄字段，未覆盖其他脑区、疾病或更丰富的实验参数；依赖人工标注数据，且对本体覆盖范围之外的术语可能失效。

**后续可改进方向**

- 把受控词表扩展到更多影像模态、疾病域与实验条件字段，并评估跨域迁移
- 研究词表未登录术语的自动发现与本体增量更新机制
- 探索该模式化抽取框架与其他文献抽取任务的统一 schema 复用

**工程启发**

> 可作为神经影像文献元分析的数据整理流水线组件，降低人工编码成本，并为构建领域文献数据库提供可配置的抽取模板。

**为什么值得关注**

> 该工作关注文档结构化抽取中的术语标准化与 schema 约束，其词表引导的抽取思路可迁移到 OCR 后处理与领域文档信息抽取任务。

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

### 8. Bridging Local and Global Knowledge Gap: An LLM Augmented Dual-Scale Graph Learning Framework for Joint Information Extraction

- arXiv: [2612.13115v1](https://arxiv.org/abs/2612.13115v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.13115v1)
- 作者: Haolong Xiang, Jiayi Wan, Xiaolong Xu, Kun Yi, Lianyong Qi, Fanzhen Liu, Wei Fan
- 发布时间: 2026-12-08T12:59:42Z
- 分类: cs.CL, cs.AI
- 相关性评分: 6
- 主题标签: 联合信息抽取、图神经网络、大语言模型增强、位置建模、知识图谱

**中文摘要**

> 联合信息抽取是自动构建知识图谱的关键步骤，现有基于依存图的方法多用全连接图建模交互，忽略位置感知与全局语义，导致细粒度信息丢失与依赖建模不准。作者提出双尺度图学习框架：细粒度层面引入神经常微分方程建模连续位置动态，生成位置敏感节点表示，并设计自适应距离衰减机制按关系类型调整节点连接强度；粗粒度层面利用大语言模型构建全局信息提示库，并以密度自适应融合策略平衡局部位置信息与全局语义。在四个基准数据集上优于现有方法。

**核心创新概述**

> 将神经常微分方程用于图结构中的连续位置动态建模，并以大语言模型构建全局提示库，在双尺度上融合局部位置信息与全局语义。

**创新点拆解**

- 用神经常微分方程建模连续位置动态，为图节点表示注入方向性与距离感知
- 设计自适应距离衰减机制，按关系类型动态调节节点间连接强度
- 以大语言模型构建全局信息提示库，并提出密度自适应融合策略平衡局部与全局知识

**当前局限**

> 框架组件较多（NeurIPS 式位置建模、提示库、融合策略），推理开销与可解释性有待评估；摘要未给出跨领域或低资源场景的验证。

**后续可改进方向**

- 评估大语言模型提示库的构建成本与更新频率对抽取性能的影响
- 将该位置感知图建模推广到文档级实体关系抽取与跨文档抽取
- 研究融合权重在不同数据集规模下的自适应与可解释性

**工程启发**

> 可为知识图谱构建流水线提供抽取模块改进方案，其位置感知图表示和全局语义融合对企业级联合抽取系统有参考价值。

**为什么值得关注**

> 该工作涉及文档级结构化信息抽取中的图建模，与 OCR 下游的信息抽取任务直接相关。

**原始摘要**

Joint Information Extraction (IE) serves as a pivotal step in automated Knowledge Graph
construction. Current joint IE methods focus on constructing dependency graphs with identified
entities and triggers to capture cross-instance or cross-task dependencies, thereby facilitating
accurate extraction of information. However, existing graph-based prediction models employ fully
connected graphs to model interactions, neglecting positional awareness and global semantics, which
leads to the loss of fine-grained information and inaccurate dependency modeling. To address these
limitations, we propose a novel Dual-Scale Graph Learning framework that enhances instance
representations at both fine-grained and coarse-grained levels. At the fine-grained level, we
introduce Neural Ordinary Differential Equations to model continuous positional dynamics, generating
position-sensitive node representations that inject directionality and distance-awareness into the
graph structure. Concurrently, an adaptive distance decay mechanism is designed to dynamically
adjust connection strengths between nodes based on relation types, enabling precise modeling of
spatial dependencies at various scales. At the coarse-grained level, we construct a global
information prompt library using a Large Language Model (LLM) and employ a density-adaptive fusion
strategy to dynamically balance local positional information with global semantic knowledge.
Extensive experiments on four benchmark datasets demonstrate that our proposed framework outperforms
state-of-the-art baselines, validating the effectiveness of our framework.

---

### 9. YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video

- arXiv: [2612.13112v1](https://arxiv.org/abs/2612.13112v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.13112v1)
- 作者: Tiago Caldeira, Majid Khonji, Jorge Dias, Pedro U. Lima
- 发布时间: 2026-12-08T12:56:40Z
- 分类: cs.AI, cs.RO
- 相关性评分: 6
- 主题标签: 路牌OCR、多源级联验证、地图属性校核、驾驶视频、零训练推断

**中文摘要**

> 开放道路地图常缺少限速等属性或数值过时。作者提出 YoJo，一种低成本、无需训练的方法：使用类型化决策模型 Jev 对每帧图像问一组带选项的固定问题并返回各选项概率，一次调用即可回答全部问题，仅需摄像头与手机 GPS，迁移到新城市只需修改问题列表。OCR 作为路牌的第二读者，通过级联按置信度决定采纳、转交 OCR 或返回未知；读数被匹配到 OpenStreetMap 道路，当高置信读数、OCR 与实测车速均与地图不一致时提出修正建议，并由人工确认。在阿布扎比四次昼夜驾驶中，置信度高于 0.6 的 33 个限速牌读数全部正确，高置信度读数与独立 OCR 在 24 个可读路牌中有 23 个一致，并发现三处错误限速。

**核心创新概述**

> 以类型化决策模型的固定问题-选项概率输出替代训练专用检测器，并将 OCR 作为第二读者与实测车速一起构成多源级联验证，实现零训练的路图属性校核。

**创新点拆解**

- 采用类型化决策模型按固定问题集输出选项概率，实现单次调用完成多属性判定，免除训练
- 设计置信度驱动的级联策略，在模型读数、OCR 读数与未知之间做决策
- 结合地图道路匹配与实测车速进行多源一致性校验，仅在高一致时提出人工确认的修正

**当前局限**

> 依赖模型 API，存在调用费用与延迟；实验规模较小（四次自采驾驶加两段公开视频），限速以外属性的验证不足；高置信阈值下的召回覆盖有限。

**后续可改进方向**

- 扩展到更多道路属性（车道数、转向限制、施工状态）并评估校核准确率
- 研究降低对在线 API 依赖的本地化部署与批量离线推断方案
- 在更大规模、多城市、多天气条件下评估级联策略的阈值鲁棒性

**工程启发**

> 为地图数据质量维护提供了一种低部署成本、无需标注训练的校核方案，适合作为众包或车队数据的自动质检环节。

**为什么值得关注**

> 该工作将 OCR 作为路牌读数的第二来源并参与置信度级联决策，是 OCR 在自动驾驶地图校验场景中的典型工程应用。

**原始摘要**

Open road maps often lack the attributes that drivers and route planners rely on, such as the speed
limit, or carry values that are out of date. A wrong limit misleads the speed warning of a
navigation app and the free-flow travel time of an autonomous vehicle's planner alike. We present
YoJo (You Only Jev Once), a low-cost and simple method that verifies and corrects these attributes
from driving video with Jev, a typed decision model: it is asked a fixed set of questions with
declared options and returns a probability for every option, so one call per frame answers every
question. It needs a camera, a phone GPS and no training: adapting it to a new city means editing a
list of questions. OCR acts as a second reader of signs, and a cascade uses the confidence to accept
a reading, pass it to OCR or return unknown. Each reading is placed on an OpenStreetMap way, and
where a confident reading, OCR and the driven speed agree against the map, the method proposes a
correction that a person confirms before the map is edited. On four own drives in Abu Dhabi, by day
and night, all 33 readings of speed-limit signs above 0.6 confidence are correct against hand
labels, no other sign is read as a limit above 0.9, and above 0.9 confidence the reading agrees with
an independent OCR reader on 23 of 24 readable signs. The comparison with the map found wrong speed
limits on three drives, among them a street signed 80\,km/h that the map tagged 60, and a person
confirmed each before a correction was proposed. Two public driving videos serve as an additional
check. The API fees of the model are 0.00014\,USD per frame. The code and the map data are public,
and the own drives will be released with them to reproduce every result.

---

### 10. OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech

- arXiv: [2612.11176v1](https://arxiv.org/abs/2612.11176v1)
- PDF: [下载链接](https://arxiv.org/pdf/2612.11176v1)
- 作者: Mykhailo Shtopko, Ihor Stepanov, Dmytro Vodianytskyi, Oleksandr Lukashov
- 发布时间: 2026-12-07T14:23:18Z
- 分类: cs.CL, cs.CV, cs.IR, cs.LG, cs.SD
- 相关性评分: 2
- 主题标签: 多模态嵌入、单主干编码器、知识蒸馏、参数高效、语音与视觉编码

**中文摘要**

> 多模态嵌入模型通常由语言模型、视觉编码器和音频编码器多塔组成，参数量庞大。作者提出 OmniDeBERTa，文本、图像和语音通过单一 DeBERTa 主干加每模态前馈专家处理，从零训练，仅用多塔教师模型 EmbeddingGemma-2 在两层级监督学生：中间层预测教师 patch 与帧特征的离散码，顶层匹配教师嵌入及其邻域；同一主干上的掩码语言建模与跨模态重建使其无需解码器即可做词元级决策并生成标题与转写。300M 版以 115M 激活参数在 MTEB(eng, v2) 得 66.3，MIEB 英文非 OCR 任务达教师 91.5%（每图激活参数少 2.7 倍），MAEB 英语语音任务差距 1.2 分；4 层 100M-A30M 版保留教师 96.7% 的 MTEB 分数；LibriSpeech WER 3.6%/7.3%，NoCaps 零样本 CIDEr 79.0。

**核心创新概述**

> 用单一 DeBERTa 主干加模态专家替代多塔架构，并通过单一多塔教师的中间层离散码预测与顶层嵌入对齐实现跨模态蒸馏。

**创新点拆解**

- 以单主干加每模态前馈专家的架构统一文本、图像与语音嵌入，显著降低激活参数
- 设计两级蒸馏：中层预测教师 patch/帧特征的离散码，顶层对齐嵌入与邻域结构
- 在同一主干内结合掩码语言建模与跨模态重建，使编码器无需解码器即可完成生成式转写与描述

**当前局限**

> 仍略低于教师模型（MTEB 差 1.2 分、MAEB 差 1.2 分），MIEB 评估明确排除了 OCR 相关任务，对文档/场景文字密集图像的嵌入能力未验证；生成能力限于短标题与转写。

**后续可改进方向**

- 在文档与场景文字密集的多模态基准（含 OCR 相关任务）上评估并改进单主干编码器的细粒度文字表征
- 研究离散码蒸馏对识别类任务（文字检测与识别）的迁移效果
- 探索在保持单一主干的前提下扩展更长文档与更高分辨率视觉输入

**工程启发**

> 为多模态检索与嵌入服务提供了参数效率更高的单塔方案，可降低部署成本，对需要统一处理文本、图像与语音的检索系统有直接参考价值。

**为什么值得关注**

> 该工作涉及多模态统一编码与跨模态蒸馏，其省略 OCR 任务的评估恰恰提示 OCR 密集场景仍是单塔模型的薄弱环节，对 OCR 与多模态表征结合的研究有参照意义。

**原始摘要**

Multimodal embedding models are usually built from separate towers, with a language model, a vision
encoder and an audio encoder that together run hundreds of millions of parameters per input. We
present OmniDeBERTa, a family of compact encoders in which text, images and speech pass through one
DeBERTa trunk with a feed-forward expert per modality. The encoder is trained from scratch, and the
only pre-trained network used in training is a multi-tower teacher, EmbeddingGemma-2, which
supervises two depths of the student. A middle layer predicts discrete codes of the teacher's patch
and frame features, and the top layer matches the teacher's embeddings and their neighbourhoods.
Masked language modelling and cross-modal reconstruction in the same trunk let the encoder also make
token-level decisions and write captions and transcripts without a decoder. With 115M active
parameters, OmniDeBERTa-300M-A115M-Embedder scores 66.3 on MTEB(eng, v2), 1.2 points below the
teacher's public results, reaches 91.5% of the teacher on the English non-OCR tasks of MIEB with
2.7x fewer active parameters per image, and comes within 1.2 points of it on the English speech
tasks of MAEB. The 4-layer OmniDeBERTa-100M-A30M-Embedder, with 30M active parameters, keeps 96.7%
of the teacher's MTEB score. OmniDeBERTa-300M-A115M-Base transcribes LibriSpeech with 3.6% and 7.3%
WER on test-clean and test-other, close to Whisper small.en, and reaches 79.0 CIDEr zero-shot on
NoCaps with selection among six candidates. All Embedders share the teacher's vector space and, on
GPU with our fused kernels, encode images and speech 4-18x faster than the teacher.

---

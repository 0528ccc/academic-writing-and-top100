# 130 个项目按用途分类 + 使用指南

> 数据时间：2026-11-28。每个项目只归入一个“主要用途”分类，便于查找；Star 为当时快照。

## 怎么用这份指南

1. 先按“用途”找到对应分类表。

2. 在表中看“解决什么问题”，确认是不是你要找的工具。

3. 按“快速上手”一列操作；AI Skill 类项目需先安装到你的 Agent，模板类需先准备 LaTeX/Node 等运行环境。

4. 任何项目都以仓库 README 为最终说明，Star 高的项目不一定最适合你的场景。


## AI 论文写作与润色（10 个）

通用流程：准备模型 API Key → 把 skill/插件装到 Claude Code、Codex 等 Agent → 在对话中指定“润色摘要/改写引言/生成配图”等任务。涉及论文内容时务必自己复核事实与引用。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [binary-husky/gpt_academic](https://github.com/binary-husky/gpt_academic) | 71,738 | 为大语言模型提供论文阅读、润色、写作、翻译与代码解析的交互界面，支持自定义插件与函数按钮。 | 按 README 装依赖后运行本地 Web 界面，填入模型 API Key 即可阅读/润色/翻译论文。 |
| [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 55,387 | 按 Nature 论文学术表达与科研绘图规范整理的 AI 技能包，帮助写作和配图贴近顶刊风格。 | 把 skills 安装到你的 Agent 技能目录，写论文时调用对应表达/绘图技能。 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,745 | 保留原排版与公式的 PDF 全文双语翻译工具，适合高效阅读外文论文。 | `pip install pdf2zh` 后用 `pdf2zh paper.pdf` 生成双语 PDF，也可用 WebUI。 |
| [Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) | 8,644 | 整理自彭思达老师公开笔记的 ML/CV/NLP 论文写作技能包，覆盖摘要、引言、方法、实验等章节写法。 | 按仓库说明把 skill 装进 Codex/Claude，按章节调用对应写作流程。 |
| [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) | 6,727 | Google 研究的多智能体框架，把想法与实验记录自动组织成可投稿的 LaTeX 稿件，并生成图表与文献综合。 | 配置 LLM Key，输入想法与实验记录，自动生成 LaTeX 初稿与图表。 |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 6,569 | 去除论文和基金申请中的 AI 写作痕迹，同时保持学术语气与引用严谨性。 | 安装 skill 后把论文草稿交给 Agent 执行“去 AI 味”改写。 |
| [Adkid-Zephyr/anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) | 7,443 | 轻量级学术写作 Skill 与提示词，避免论文中的防御性表达，提供中英双语版本。 | 复制 SKILL.md 或安装插件，写作时启用中英双语的反防御性表达规范。 |
| [dwzhu-pku/PaperBanana](https://github.com/dwzhu-pku/PaperBanana) | 7,704 | 自动化学术论文配图工具，把论文内容转成高质量示意图与图表（延续 Google PaperVizAgent）。 | 按 README 部署或调用接口，上传论文内容自动生成学术配图。 |
| [HughYau/AcademicForge](https://github.com/HughYau/AcademicForge) | 2,675 | 面向 Claude Code / OpenCode / Codex 的学术研究 Skills 选配与安装平台，按需搭建科研工作流。 | 在平台上挑选所需学术 skill 一键安装到 Claude Code / Codex / OpenCode。 |
| [PaperDebugger/paperdebugger](https://github.com/PaperDebugger/paperdebugger) | 1,558 | 集成 Overleaf 的 AI 论文审稿与修改助手，模拟“研究 → 评审 → 修订”完整流程。 | 安装 Overleaf/MCP 插件，在编辑器里直接触发审稿意见与结构化修订。 |

## 文献管理与检索（8 个）

通用流程：Zotero 建库 → 安装所需插件 → 导入 PDF/DOI → 在 Word/LaTeX 中引用。中文文献优先装 jasminum 和中文 CSL 样式。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [zotero/zotero](https://github.com/zotero/zotero) | 16,064 | 免费开源的文献管理工具，用于收集、整理、标注、引用和分享研究资料。 | 下载 Zotero 客户端 + 浏览器连接器，抓网页/DOI 建库，写作时在 Word 里插入引用。 |
| [windingwind/zotero-pdf-translate](https://github.com/windingwind/zotero-pdf-translate) | 12,365 | Zotero 插件，可翻译 PDF、EPUB、网页、元数据、注释和笔记，支持 20 多种翻译服务。 | 在 Zotero 插件管理器安装，设置翻译服务后可在 PDF 内右键翻译。 |
| [windingwind/zotero-better-notes](https://github.com/windingwind/zotero-better-notes) | 8,490 | Zotero 笔记管理插件，支持大纲、模板与结构化笔记输出，把阅读笔记留在文献库里。 | 装插件后用模板把阅读笔记整理成大纲/Markdown，留在文献库里。 |
| [retorquere/zotero-better-bibtex](https://github.com/retorquere/zotero-better-bibtex) | 7,333 | 为 LaTeX / Markdown 用户提供稳定引用键与更好的 BibTeX 导出，打通文献库和文本写作工具链。 | 装插件并设置引用键格式，导出 .bib 给 LaTeX/Markdown 使用。 |
| [l0o0/jasminum](https://github.com/l0o0/jasminum) | 7,393 | 面向中文文献的 Zotero 插件，可抓取知网元数据、匹配本地附件并管理 PDF 书签与大纲。 | 装插件后自动抓取知网中文元数据并匹配本地 PDF 附件。 |
| [zotero-chinese/styles](https://github.com/zotero-chinese/styles) | 6,357 | 中文期刊与学位论文的 CSL 引用样式集合，大多基于 GB/T 7714—2015 标准。 | 下载 CSL 文件导入 Zotero 样式管理器，按国标格式生成参考文献。 |
| [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp) | 6,105 | 通过 MCP 把 Zotero 文献库接入 Claude、ChatGPT 等 AI 助手，直接对话检索和引用自己的资料。 | 按 README 配置 MCP Server 到 Claude/ChatGPT，直接对话检索自己文献库。 |
| [papis/papis](https://github.com/papis/papis) | 1,811 | 可扩展的命令行文档与参考文献管理器，适合脚本化、纯文本的学术资料工作流。 | `pip install papis`，用 `papis add paper.pdf` 等命令做纯文本文献管理。 |

## 论文模板与排版（8 个）

通用流程：安装 TeX 发行版（TeX Live / MiKTeX）→ clone 模板 → 编译示例确认环境 → 替换正文内容。Markdown 写作可用 pandoc 模板或 phd_thesis_markdown。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [Wandmalfarbe/pandoc-latex-template](https://github.com/Wandmalfarbe/pandoc-latex-template) | 7,303 | Eisvogel 模板，用 Pandoc 把 Markdown 转成排版精美的 PDF 或 LaTeX 文档。 | 装 pandoc + LaTeX，下载 eisvogel 模板，执行 `pandoc --pdf-engine=xelatex -o out.md.pdf`。 |
| [tuna/thuthesis](https://github.com/tuna/thuthesis) | 5,497 | 清华大学学位论文 LaTeX 模板，覆盖本科综合训练、硕士、博士论文与博士后出站报告。 | clone 模板，用 XeLaTeX 编译示例文件，再替换成自己的章节内容。 |
| [sjtug/SJTUThesis](https://github.com/sjtug/SJTUThesis) | 3,912 | 上海交通大学学位论文 LaTeX 模板与完整示例，含公式、表格、算法、参考文献排版。 | clone 示例仓库，用 XeTeX/LuaTeX 编译，参考示例排公式、表格和参考文献。 |
| [tompollard/phd_thesis_markdown](https://github.com/tompollard/phd_thesis_markdown) | 1,278 | 用 Markdown 撰写博士论文的框架，源自 UCL 提交的真实模板，便于版本控制与协作。 | clone 后改 Markdown 内容，按 Makefile 生成 PDF，适合版本控制式写作。 |
| [Pseudomanifold/latex-mimosis](https://github.com/Pseudomanifold/latex-mimosis) | 1,242 | 简洁现代的学位论文 LaTeX 模板，适合本科、硕士与博士论文。 | clone 模板改 `main.tex`，编译即可得到简洁现代的学位论文版式。 |
| [xinychen/latex-cookbook](https://github.com/xinychen/latex-cookbook) | 1,559 | 清华大学出版社《LaTeX 论文写作教程》配套资源与示例，系统学习论文排版。 | 按章节阅读教程并复制示例代码，系统学习 LaTeX 论文写作。 |
| [ElegantLaTeX/ElegantBook](https://github.com/ElegantLaTeX/ElegantBook) | 2,652 | 优雅的 LaTeX 书籍模板，也适用于长篇学位论文、专著与讲义的排版。 | clone 模板，改配置文件与正文后编译，适合书籍/长篇文档。 |
| [Gostyan/docx-skill-4-cn-paper](https://github.com/Gostyan/docx-skill-4-cn-paper) | 502 | 让 AI Agent 按中文课程论文、毕业设计、数模论文格式编辑 Word，或把 Markdown 转成 docx。 | 安装 skill 到 Agent，让它按中文论文格式直接生成或改写 docx。 |

## 写作规范、查重与技巧（4 个）

通用流程：写作前看技巧手册，投稿前逐条对照清单自查；查重工具仅用于自查，勿用于学术不端。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [MLNLP-World/Paper-Writing-Tips](https://github.com/MLNLP-World/Paper-Writing-Tips) | 4,719 | MLNLP 社区整理的论文投稿常见错误与写作注意事项清单，帮助避开低级问题。 | 投稿前逐条对照清单自查，避免常见低级错误。 |
| [hzwer/WritingAIPaper](https://github.com/hzwer/WritingAIPaper) | 4,182 | AI 会议论文写作新手手册，从选题、实验到成稿给出系统建议。 | 通读手册，按“选题—实验—成稿”流程写 AI 会议论文。 |
| [bohyy/academic-ai-prompt](https://github.com/bohyy/academic-ai-prompt) | 2,451 | 面向研究生与科研人员的 AI 提示词库，覆盖选题、文献查找、综述框架与写作润色。 | 按选题、检索、综述、润色等场景复制提示词直接使用。 |
| [tianlian0/paper_checking_system](https://github.com/tianlian0/paper_checking_system) | 521 | 中文文本与论文查重系统，支持亿字级文本库秒级查重，并提供可集成的 Java SDK。 | 部署服务端或用 Java SDK 接入，对草稿做本地文本查重自查。 |

## AI 智能体、Skills 与编码助手（23 个）

通用流程：确认 Agent 支持的 skill 格式 → 按 README 安装 → 在对话中调用。不要把来路不明的 skill 直接放进生产环境。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,371 | 跨系统运行的通用 AI 执行助手，强调让智能体真正动手完成任务。 | 按 README 安装并配置模型，让智能体在本机执行实际任务。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 334,562 | 面向工程师的 AI 编码技能（Agent Skills）集合。 | 把 skills 复制到 Agent 的技能目录，编码时按需调用。 |
| [obra/superpowers](https://github.com/obra/superpowers) | 328,750 | 智能体技能框架与一套可落地的软件开发方法论。 | 按文档安装框架，遵循其智能体技能与开发方法论。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 312,178 | 面向编码智能体的性能优化系统，包含技能、记忆、安全与研究优先的开发流程。 | 接入 Claude Code 等工具，启用技能、记忆与安全配置。 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 288,279 | DeepSeek 的“一切皆插件”智能体运行框架。 | 按文档以插件形式扩展 DeepSeek 的能力。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 266,676 | 能随使用不断成长的个性化 AI 智能体。 | 按 README 部署并使用具备长期记忆的个性化智能体。 |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 236,506 | 基于 Karpathy 对 LLM 编码常见问题的观察整理的 CLAUDE.md 改进配置。 | 把仓库的 CLAUDE.md 放进项目根目录，改善 Agent 编码行为。 |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | 229,725 | 开源的编码智能体。 | 安装 CLI，在终端里让开源 agent 读写和修改代码。 |
| [anthropics/skills](https://github.com/anthropics/skills) | 201,756 | Anthropic 官方公开的 Agent Skills 示例与规范仓库。 | 按 Anthropic 官方说明把示例 skill 加入 Claude。 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 200,510 | 让 AI 智能体遵循“最好的代码是不用写的代码”原则的技能。 | 安装 skill，让 Agent 遵循“少写代码”原则。 |
| [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code) | 194,697 | 由智能体自主维护的 Rust 实验项目，用于展示无人干预的代理式开发。 | 阅读 demo 了解无人干预的代理式开发，勿直接用于生产。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,210 | 让 AI 自主规划并执行目标的智能体平台。 | 配置模型 Key 后运行平台，让 AI 自主规划并执行目标。 |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 170,804 | 一套模拟 AI 机构各类角色（前端、运营、评审等）的智能体集合。 | 安装后给不同 agent 分派前端、运营、评审等角色。 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 157,768 | 跨平台桌面助手，统一管理 Claude Code、Codex、OpenCode 等编码智能体。 | 下载桌面端，统一管理多个编码 agent 的账号与配置。 |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 157,362 | 运行在终端里的智能编码工具，能理解代码库并执行日常开发任务。 | `npm i -g @anthropic-ai/claude-code`，在终端里运行并让它改代码。 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 155,411 | 为编码智能体提供 UI/UX 设计知识的技能。 | 安装 skill，让编码 agent 生成 UI 时参考设计知识。 |
| [github/spec-kit](https://github.com/github/spec-kit) | 152,546 | 帮助团队上手规范驱动开发（SDD）的工具包。 | 按 docs 初始化规范驱动开发（SDD）流程。 |
| [stablyai/orca](https://github.com/stablyai/orca) | 143,284 | 用自己的订阅额度运行多个编码智能体的平台。 | 按文档用自己的订阅额度运行多个 bot。 |
| [garrytan/gstack](https://github.com/garrytan/gstack) | 142,851 | Garry Tan 使用的 Claude Code 工具与角色配置合集。 | 按 README 安装这套工具与角色配置后直接使用。 |
| [openai/codex](https://github.com/openai/codex) | 136,682 | 在终端中运行的轻量级编码智能体。 | `npm i -g @openai/codex`，在终端里做轻量编码任务。 |
| [earendil-works/pi](https://github.com/earendil-works/pi) | 124,462 | AI 智能体工具包：统一 LLM API、智能体循环、TUI 与编码 CLI。 | 按 README 配置统一 LLM API、agent loop 与 TUI。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 123,442 | 让编码智能体回答更简洁、工具输出更小的技能与本地代理。 | 安装 skill 与本地代理，压缩 Agent 输出和工具返回。 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 122,515 | 为编码智能体补充设计审美、参考图与浏览器校验能力的技能。 | 安装 skill，让 Agent 生成页面时启用参考图与浏览器校验。 |

## 编程学习与面试准备（21 个）

通用流程：选一条路线图 → 按章节学习并动手复现项目 → 用算法/面试手册刷题巩固，重点是写代码而不是只看。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | 566,129 | 通过从零重写数据库、编译器、操作系统等经典项目来学习编程的教程合集。 | 按兴趣挑一个“从零实现”教程，边读边手写代码。 |
| [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 459,690 | 免费编程与计算机科学课程平台及其开源代码。 | 按认证路径在网站上学，或本地跑源码做练习。 |
| [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 402,394 | 免费编程电子书和教程资源汇总。 | 按语言/主题挑免费书直接阅读。 |
| [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | 379,567 | 大规模系统设计学习资料和面试准备指南，附 Anki 记忆卡片。 | 按系统设计主题阅读，并用附带的 Anki 卡片复习。 |
| [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 372,925 | 开发者成长路线图与交互式学习指南。 | 打开交互路线图，按顺序逐块学习。 |
| [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) | 365,159 | 自学成为软件工程师的完整计算机科学学习计划。 | 按 100+ 主题计划逐项学习并配套刷题。 |
| [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 290,630 | 通过动手做项目来学习编程的教程合集。 | 挑一个项目教程完整复现一遍。 |
| [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) | 226,522 | 用 Python 实现的各类算法集合。 | 直接运行对应 Python 脚本，对照理解算法实现。 |
| [ossu/computer-science](https://github.com/ossu/computer-science) | 211,634 | 免费的计算机科学自学路径与课程安排。 | 按课程表逐门自学计算机科学核心课。 |
| [trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) | 196,767 | JavaScript 实现的算法与数据结构，附解释和延伸阅读。 | 运行 JS 脚本学习数据结构与算法。 |
| [jackfrued/Python-100-Days](https://github.com/jackfrued/Python-100-Days) | 188,042 | Python 从新手到大师的 100 天学习教程。 | 按 100 天计划每天学一章并完成练习。 |
| [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) | 186,604 | 技术面试基础知识、LeetCode、操作系统、网络与系统设计笔记。 | 按面试专题阅读笔记并刷 LeetCode。 |
| [getify/You-Dont-Know-JS](https://github.com/getify/You-Dont-Know-JS) | 184,845 | 深入讲解 JavaScript 语言本身的系列图书。 | 按册阅读，边读边写代码验证概念。 |
| [jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line) | 162,849 | 一页式命令行使用与技巧速成指南。 | 通读一页指南，挑不熟的命令实际敲一遍。 |
| [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) | 159,698 | Java 面试与后端开发的实用指南。 | 按 Java 面试专题逐章阅读。 |
| [airbnb/javascript](https://github.com/airbnb/javascript) | 148,016 | Airbnb JavaScript 代码风格指南。 | 在项目中配置 ESLint 的 airbnb 规则。 |
| [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) | 143,760 | 为忙碌工程师整理的技术面试准备资料。 | 按专题刷题、复习基础与系统设计。 |
| [labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm) | 136,104 | 算法刷题教程，重点讲清“为什么”而不只是怎么做。 | 按算法专题读题解，再去刷题验证。 |
| [krahets/hello-algo](https://github.com/krahets/hello-algo) | 132,801 | 动画图解的数据结构与算法教程，提供多种语言实现。 | 选一种语言看动画图解并运行示例代码。 |
| [Chalarangelo/30-seconds-of-code](https://github.com/Chalarangelo/30-seconds-of-code) | 129,626 | 短小实用的编程技巧与代码片段合集。 | 按标签查片段，复制后进自己的代码库。 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,474 | 生成式 AI 入门 21 课。 | 按 21 课顺序完成生成式 AI 入门实践。 |

## 开发框架、语言与 AI 基础设施（19 个）

通用流程：先装运行时（Node/Python/Go/Flutter）→ 用官方脚手架起项目 → 按 quickstart 跑通最小示例再扩展。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [react/react](https://github.com/react/react) | 252,836 | 用于构建 Web 与原生用户界面的 JavaScript 库。 | 用脚手架建项目 or 阅读源码学习界面构建。 |
| [vuejs/vue](https://github.com/vuejs/vue) | 212,494 | Vue 2 前端框架源码（Vue 3 已迁至 vuejs/core）。 | Vue 2 用 `npm i vue@2`，新项目建议用 Vue 3 的 vuejs/core。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | 201,727 | 面向所有人的开源机器学习框架。 | `pip install tensorflow` 后跑官方示例。 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 198,823 | 把 Office 文档等多种文件转换为 Markdown 的 Python 工具。 | `pip install markitdown`，`markitdown a.docx > a.md`。 |
| [ollama/ollama](https://github.com/ollama/ollama) | 188,386 | 在本地运行多种开源大模型的工具。 | `curl -fsSL https://ollama.com/install.sh | sh` 后 `ollama run qwen`。 |
| [flutter/flutter](https://github.com/flutter/flutter) | 181,369 | 用一套代码构建移动端及多平台应用的跨平台 UI 框架。 | `flutter create app` 开始跨平台开发。 |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,113 | 流行的响应式、移动优先前端 UI 框架。 | 引入 CDN 或 npm 安装，按文档使用栅格和组件。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 169,312 | 文本、视觉、音频与多模态模型的定义和训练框架。 | `pip install transformers`，用 `pipeline()` 调模型。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 159,725 | 易用的 AI 对话界面，支持 Ollama、OpenAI API 等后端。 | Docker 部署后连接 Ollama/OpenAI 作为对话前端。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,100 | 面向智能体开发的工程平台。 | `pip install langchain`，按 quickstart 搭 agent。 |
| [vercel/next.js](https://github.com/vercel/next.js) | 143,751 | 流行的 React 全栈框架。 | `npx create-next-app@latest` 建项目。 |
| [golang/go](https://github.com/golang/go) | 139,836 | Go 编程语言官方源码。 | 安装 Go 发行版，阅读源码或写小程序。 |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 136,471 | 用 C/C++ 实现的大模型推理引擎。 | `make` 编译后加载 GGUF 模型跑推理。 |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 136,447 | 手绘风格的在线虚拟白板，适合画示意图。 | 打开网页或用 Docker 自托管画白板。 |
| [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 129,321 | 可复制、可定制的无样式组件集合，用于搭建自己的组件库。 | `npx shadcn@latest init` 后按需添加组件。 |
| [react/react-native](https://github.com/react/react-native) | 127,019 | 用 React 构建原生应用的框架。 | `npx react-native init` 开始原生应用开发。 |
| [electron/electron](https://github.com/electron/electron) | 124,169 | 用 JavaScript、HTML、CSS 构建跨平台桌面应用的框架。 | `npm i electron` 开始桌面应用开发。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 123,993 | 面向金融研究的智能体交易研究框架。 | 按 README 配数据源与 Agent，做金融研究分析。 |
| [nodejs/node](https://github.com/nodejs/node) | 123,917 | Node.js JavaScript 运行时。 | 安装 Node.js 后即可运行 JavaScript 程序。 |

## 自动化工作流与内容生成（8 个）

通用流程：部署服务（Docker 最常见）→ 配好 Key 和数据源 → 在界面里连节点或写脚本跑通一次完整流程。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | 212,351 | 可视化工作流自动化平台，原生支持 AI 与数百种集成。 | Docker/npm 部署，拖拽节点连接工作流。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 212,023 | 为 AI 智能体提供搜索、抓取和访问多数据源的统一 API。 | 申请 API Key，用统一接口抓取网页内容。 |
| [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | 165,399 | Stable Diffusion 的常用 Web 交互界面。 | 按 README 装依赖并启动 WebUI 生成图像。 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,042 | 构建智能体工作流与 RAG 管道的平台，支持云端与自托管。 | Docker 部署后在界面里搭 RAG 与 Agent 工作流。 |
| [langflow-ai/langflow](https://github.com/langflow-ai/langflow) | 156,994 | 可视化构建与部署 AI 智能体和工作流的工具。 | `pip install langflow`，浏览器里拖节点搭 AI 流程。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 154,449 | 把代码库、文档、SQL 结构、配置与 PDF 转成可查询知识图谱的工具。 | 按 README 对代码库/文档生成知识图谱并查询。 |
| [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 148,998 | 基于节点图的模块化扩散模型 GUI、API 与推理后端。 | 按 README 安装，浏览器中连节点生成图像。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 146,103 | 利用 AI 大模型与自动化工作流，按主题一键生成高清短视频。 | 配置 Key 与环境变量后按主题一键生成短视频。 |

## 效率、桌面与命令行工具（11 个）

通用流程：下载安装包或包管理器安装 → 按 README 配置 → 用命令行或托盘图标调用。涉及代理、激活类工具请遵守当地法规与授权要求。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 211,311 | 功能丰富的命令行音视频下载工具。 | `pip install yt-dlp` 后命令行下载音视频。 |
| [DigitalPlatDev/FreeDomain](https://github.com/DigitalPlatDev/FreeDomain) | 209,468 | 免费域名注册服务与实用 DNS 学习资源。 | 按文档申请免费域名并学习 DNS 配置。 |
| [massgravel/Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts) | 201,220 | Windows 与 Office 激活脚本及排障工具集合（请按当地法规与授权合规使用）。 | 按 README 运行脚本（注意授权与合规风险）。 |
| [microsoft/vscode](https://github.com/microsoft/vscode) | 195,708 | Visual Studio Code 编辑器源码。 | 下载安装包或 `code` 命令打开编辑器。 |
| [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 190,856 | 社区驱动的 zsh 配置管理框架，含数百插件和主题。 | 按官网命令安装后挑插件与主题配置。 |
| [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 161,248 | 基于 Tauri 的跨平台代理客户端图形界面。 | 下载客户端并导入配置（注意合规要求）。 |
| [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 155,997 | 通过电脑显示并控制安卓设备。 | `scrcpy` 连接手机后投屏并控制。 |
| [iptv-org/iptv](https://github.com/iptv-org/iptv) | 144,842 | 全球公开 IPTV 频道合集。 | 导入播放列表到播放器（注意授权与合规）。 |
| [ytdl-org/youtube-dl](https://github.com/ytdl-org/youtube-dl) | 141,675 | 从 YouTube 等站点下载视频的命令行工具。 | `pip install youtube-dl` 后命令行下载视频。 |
| [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 141,493 | 提升 Windows 生产力与个性化体验的实用工具集合。 | 从微软商店或 Release 下载安装。 |
| [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 131,912 | 可自建服务器的开源远程桌面，TeamViewer 替代品。 | 安装客户端并可自建中继服务器。 |

## 开源资源清单与索引（13 个）

这类仓库本身不用安装：按目录检索 → 点进具体项目 → 看该项目的 README 再决定是否引入。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [sindresorhus/awesome](https://github.com/sindresorhus/awesome) | 544,205 | 各类“Awesome”优质资源清单的总索引，找某个领域的优秀项目从这里开始。 | 按目录检索，找到子清单后按需取用。 |
| [public-apis/public-apis](https://github.com/public-apis/public-apis) | 501,875 | 免费公开 API 的分类合集，快速找到可用的接口。 | 按分类找 API，看文档申请 Key 后调用。 |
| [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 341,276 | 可在自己服务器上自建的免费网络服务与 Web 应用清单。 | 挑服务并按其文档用 Docker 自建。 |
| [vinta/awesome-python](https://github.com/vinta/awesome-python) | 337,657 | Python 库与工具的分类精选清单，回答“某任务该用哪个库”。 | 按任务找 Python 库，`pip install` 试用。 |
| [trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) | 262,030 | 技术清单、手册、速查表、命令行技巧与实用工具的大合集。 | 按章节查阅命令、手册、工具与技巧。 |
| [avelino/awesome-go](https://github.com/avelino/awesome-go) | 196,469 | Go 语言框架、库与软件的精选清单。 | 按分类找 Go 库，`go get` 试用。 |
| [521xueweihan/HelloGitHub](https://github.com/521xueweihan/HelloGitHub) | 191,741 | 分享 GitHub 上有趣、入门级开源项目的中文清单。 | 按月浏览，挑入门项目实际试用。 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 178,747 | 社区分享、发现和收集提示词的开放平台。 | 搜索场景后复制社区提示词。 |
| [github/gitignore](https://github.com/github/gitignore) | 176,481 | 各类语言与项目的 .gitignore 模板合集。 | 复制对应语言的模板到项目根目录。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 146,006 | 100 多个开源 AI 智能体、技能与 RAG 应用清单。 | 挑应用看源码并在本地跑起来。 |
| [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | 144,897 | 多种 AI 编码工具的系统提示词与模型配置集合。 | 查阅不同 AI 工具的提示词设计思路。 |
| [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) | 144,072 | 面向开发者的免费额度 SaaS、PaaS、IaaS 清单。 | 按服务类型找免费额度并注册试用。 |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 129,540 | 主流品牌设计系统的 DESIGN.md 文件集合，供编码智能体参考。 | 把对应 DESIGN.md 放进项目供编码 Agent 参考。 |

## 系统与容器基础设施（2 个）

通用流程：准备 Linux 环境 → 阅读文档或搭本地集群 → 从小示例开始，不要直接在生产内核/集群上试验。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [torvalds/linux](https://github.com/torvalds/linux) | 256,934 | Linux 内核官方源码树。 | 下载内核源码编译或阅读代码学习。 |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 129,256 | 生产级容器编排与调度系统。 | 用 kind/kubeadm 搭集群，按文档部署容器应用。 |

## 安全与逆向（2 个）

仅在有明确授权的环境中使用，按 README 搭建分析环境并遵守法律与平台条款。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [morluto/rea](https://github.com/morluto/rea) | 481,757 | 用智能体逆向分析应用行为乃至原生二进制的开源工具。 | 按 README 安装 agent 工具，仅在合法授权范围内做应用行为或二进制分析。 |
| [Hack-with-Github/Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) | 126,797 | 渗透测试与安全研究的资源清单合集。 | 按主题查阅安全学习资料，仅在授权环境实践。 |

## 社区与观点（1 个）

以阅读了解为主，无需安装使用。

| 项目 | Star | 解决什么问题 | 快速上手 |
|---|---:|---|---|
| [996icu/996.ICU](https://github.com/996icu/996.ICU) | 277,254 | 围绕 996 工作制议题的开源表态与讨论仓库。 | 阅读议题与讨论，作为行业文化现象了解即可。 |

---

## 推荐的组合用法

- **写中文硕士/博士论文**：Zotero + jasminum + 中文 CSL 样式管理文献 → 学校 LaTeX 模板（如 thuthesis）排版 → gpt_academic / Paper-Writing-Tips 辅助写作与自查。
- **写英文 AI 论文**：paper-orchestra 或 Research-Paper-Writing-Skills 生成初稿 → PaperBanana 生成配图 → academic-humanizer 去 AI 味 → Paper-Writing-Tips 投稿前自查。
- **本地搭 AI 工作流**：ollama 跑模型 → open-webui 或 dify 做界面 → n8n / langflow 串流程 → firecrawl 提供网页数据。
- **从零学编程**：developer-roadmap 定路线 → freeCodeCamp / Python-100-Days 入门 → build-your-own-x 练手写核心系统 → CS-Notes / labuladong 刷面试。

# GitHub 开源 AI 小说创作项目全景研究

> 整理日期：2026-12-04  
> 目标：汇总本次研究中对话提及的候选项目，并补充 GitHub 官方 Topic 目录，供中文长篇网文创作、技术选型与二次开发参考。  
> **核验口径：** 本文为候选项目研究目录，不代表已对全部仓库完成逐项代码审计或统一基准测试。Stars、创建日期、最近活跃时间、许可证和功能状态均可能变化；应以仓库当前页面、README、LICENSE、提交记录和 Release 为准。此前对话中出现过的部分数字未经本次逐项复核，因此不作为确定数据引用。

## 1. 新增发现入口：GitHub ai-novel Topic

- GitHub Topic：<https://github.com/topics/ai-novel>
- 用途：发现被 GitHub 用户标记为 `ai-novel` 的公开仓库，适合持续补充项目池。
- 使用方法：按仓库近期提交、Stars/Forks、README、许可证、Issue/PR 活跃度逐项筛选；同时查看相关 Topics、仓库依赖和 Releases。
- 局限：Topic 是用户自行添加的标签，不是 GitHub 官方认证目录，也不保证收录完整、准确或活跃项目；部分相关项目可能使用 `novel-writing`、`fiction-writing`、`story-generation`、`writing-assistant`、`llm`、`agent` 等其他标签。
- 研究建议：将该 Topic 作为**持续发现入口**，而非项目质量排名或完整项目清单。

## 2. 推荐研究顺序

以下排序是面向“中文长篇小说生产系统”的研究优先级，不是基于统一基准测试得出的质量排名。

| 排名 | 项目 | 项目类型 | 优先研究原因 | 核验状态 |
|---:|---|---|---|---|
| 1 | InkOS | 多 Agent 故事创作系统 | Agent 编排、故事记忆、写作与审稿工作流 | 有仓库地址；元数据待复核 |
| 2 | Pagekin（书童） | 小说桌面创作工作台 | 章节蓝图、人物/时间线、伏笔和修订流程 | 有仓库地址；元数据待复核 |
| 3 | chinese-novelist-skill | 中文小说 Agent Skill | 中文网文创作流程、提示词与技能编排 | 有仓库地址；元数据待复核 |
| 4 | AI Novel Writing Assistant | AI 小说生产工作流 | 研究规划、生成、审稿与修订闭环 | 有仓库地址；与 Biz Novel Studio 关系待核实 |
| 5 | novel-studio（Xiaoyangy） | 多 Agent 小说引擎 | RAG、长程记忆、逐章审核和断点恢复 | 有仓库地址；元数据待复核 |
| 6 | Oh Story | 中文网文 Agent Skill | 网文拆解、规划、章节创作和连载流程 | 有仓库地址；元数据待复核 |
| 7 | NeuroBook | 小说 IDE / 工程化工作台 | 将小说作为长期维护的工程项目管理 | 有仓库地址；成熟度待实测 |
| 8 | NarraLume | 小说协作与审稿工作台 | Story Bible、版本差异、作者确认式修改 | 有仓库地址；元数据待复核 |
| 9 | Reveric | 小说/短剧多媒介创作工具 | 研究故事向短剧及视觉叙事的转换 | 有仓库地址；功能待实测 |
| 10 | StoryForge | 多形态故事创作工作室 | 研究小说、剧本等多形态内容生产 | 地址与项目身份待核验 |
| 11 | Autonovel | 自主式小说生产流水线 | 研究自动规划、生成、评价、修订流程 | 有仓库地址；元数据待复核 |

## 3. 有明确候选仓库地址的项目

### 3.1 InkOS
- 仓库：<https://github.com/Narcooo/inkos>
- 类型：多 Agent 故事/小说创作系统。
- 对话中提及的方向：世界观与人物管理、剧情规划、长期故事记忆、章节写作、审稿修订，以及 CLI/TUI/Web Studio 等交互形态。
- 重点检查：Agent 角色与调用链、记忆写入/检索策略、章节状态管理、审稿能否定位原文并形成可审阅修改。

### 3.2 Pagekin（书童）
- 仓库：<https://github.com/EthanYoQ/Pagekin>
- 类型：中文小说桌面创作工作台。
- 对话中提及的方向：粗纲/细纲、章节蓝图、人物与时间线、伏笔管理、正文生成、审稿修稿、参考作品拆解。
- 重点检查：章节蓝图数据结构、人物状态如何跨章更新、伏笔状态如何追踪、修订是否支持版本回滚。
- 地址口径：本清单采用 `EthanYoQ/Pagekin`；此前对话曾出现另一条疑似地址，未采用。

### 3.3 chinese-novelist-skill
- 仓库：<https://github.com/PenglongHuang/chinese-novelist-skill>
- 类型：中文小说创作 Agent Skill，而非完整桌面软件。
- 对话中提及的方向：世界观/人物/大纲设计、分章生成、续写记忆、Agent 协作、检查与修复。
- 重点检查：Skill 文件结构、提示词版本、上下文注入方式、自动化测试及不同 Agent 环境兼容性。

### 3.4 AI Novel Writing Assistant
- 仓库：<https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant>
- 类型：AI 小说创作与生产工作流。
- 对话中提及的方向：创意/世界观/人物/剧情规划、RAG、章节生成、审核修复及桌面工作流。
- 重点检查：RAG 切分与检索、章节生成输入、审稿结果如何回写、自动修复是否支持人工确认。
- 待核实：Biz Novel Studio 是否为同一项目、旧名、产品名或独立仓库；确认前不要重复计数。

### 3.5 novel-studio（Xiaoyangy）
- 仓库：<https://github.com/Xiaoyangy/novel-studio>
- 类型：Go 语言小说生成/多 Agent 引擎。
- 对话中提及的方向：多智能体推演、剧情弧规划、RAG 长程记忆、逐章审核、断点恢复、OpenAI 兼容模型及向量数据库。
- 重点检查：RAG 检索策略、章节状态持久化、断点恢复边界、Agent 间共享状态和审核规则。

### 3.6 Oh Story
- 仓库：<https://github.com/zenstory-ai/oh-story-claudecode>
- 类型：中文网文 Agent 技能包。
- 对话中提及的方向：网文分析、参考作品拆解、总纲/细纲、章节创作、伏笔和文风控制。
- 重点检查：技能目录、命令/子 Agent 定义、连载上下文如何持久化、对其他 Agent 环境的兼容情况。

### 3.7 NeuroBook
- 仓库：<https://github.com/notnotype/neuro-book>
- 类型：工程化小说 IDE / 创作项目工作台。
- 对话中提及的方向：Markdown 小说项目、本地文件管理、AI Agent、插件扩展及剧情资料管理。
- 重点检查：文件格式是否开放、项目数据是否可迁移、插件接口、版本控制和写作数据安全。

### 3.8 NarraLume
- 仓库：<https://github.com/abligail/narralume>
- 类型：AI 小说协作、Story Bible 与版本审阅工作台。
- 对话中提及的方向：人物关系、时间线、伏笔、章节生成、修改候选、差异对比及备份导出。
- 重点检查：Story Bible 是否为结构化数据、AI 修改是否保留原稿、版本差异能否追溯到具体设定和审稿意见。
- 注意：此前对话对其许可证的说法存在冲突，必须查看仓库当前 LICENSE，不沿用旧结论。

### 3.9 Reveric
- 仓库：<https://github.com/looplj/reveric>
- 类型：小说、短剧和视觉叙事协作工具。
- 对话中提及的方向：小说/短剧剧本、故事板、视觉化导演工作台及 Agent 辅助编辑。
- 重点检查：小说到剧本/分镜转换的数据模型、文本与视觉资产的关联、长篇故事连续性如何保持。

### 3.10 StoryForge
- 对话中曾给出的候选地址：<https://github.com/yuanbw2025/storyforge>
- 类型：多形态 AI 故事创作工作室（项目身份待核验）。
- 对话中提及的方向：小说、剧本、漫画、短剧或 RPG 故事。
- **注意：在核验仓库身份、README 和代码内容前，不应将该地址视为已确认的官方项目入口。**

### 3.11 Autonovel
- 仓库：<https://github.com/NousResearch/autonovel>
- 类型：自主式小说生产流水线。
- 对话中提及的方向：自动生成世界观/人物/大纲/章节，自动评价与修订，并输出电子书格式。
- 重点检查：生成—评价—修订循环、质量门槛、失败重试、成本控制、中文语言适配及结果可复现性。

## 4. 地址或身份尚未核实的候选项目

以下名称在本次对话中出现过，但没有取得足够可靠的官方仓库地址或身份信息。这里保留为待查清单，不猜测仓库所有者和 URL。

| 项目名称 | 对话中描述的方向 | GitHub 搜索入口 | 下一步核验 |
|---|---|---|---|
| Chinese-WebNovel-Skill | 中文网文 Agent Skill | <https://github.com/search?q=Chinese-WebNovel-Skill&type=repositories> | 确认准确仓库、创建时间和技能内容 |
| Easy Writing | 本地 AI 网文桌面软件 | <https://github.com/search?q=%22Easy+Writing%22+novel+AI&type=repositories> | 以 README/界面/提交记录确认项目身份 |
| Goink | AI 小说创作与记忆管理 | <https://github.com/search?q=Goink+novel+AI&type=repositories> | 确认仓库是否存在及是否为小说项目 |
| Vela | 带 RAG 的 AI 小说 IDE | <https://github.com/search?q=Vela+AI+novel+RAG&type=repositories> | 排除同名项目，确认官方仓库 |
| NovelClaw | 长篇小说 AI 工作台 | <https://github.com/search?q=NovelClaw&type=repositories> | 核对项目身份、功能和许可证 |
| QianBi-Novel | AI 网文协作创作工具 | <https://github.com/search?q=QianBi-Novel&type=repositories> | 核对仓库地址、中文功能及活跃度 |
| Biz Novel Studio | AI 小说全流程工作台 | <https://github.com/search?q=%22Biz+Novel+Studio%22&type=repositories> | 确认是否与 AI Novel Writing Assistant 为同一项目 |

## 5. 横向技术评估框架

不要只按 Stars 排名。对长篇网文真正有价值的能力应按统一标准实测。

| 评估维度 | 核心检查问题 | 建议证据 |
|---|---|---|
| 长篇记忆 | 能否在多卷、数百章后准确召回设定和事件？ | 检索测试、记忆存储结构、跨章问答 |
| 世界观管理 | 设定是否结构化、可追踪、可版本化？ | 数据模型、导入导出、设定冲突测试 |
| 人物状态 | 年龄、境界、关系、伤势、能力等是否随剧情更新？ | 人物状态快照、事件日志 |
| 时间线 | 能否发现年龄、日期、事件顺序冲突？ | 时间线数据、自动一致性检查 |
| 伏笔管理 | 能否记录埋设、强化、回收、废弃状态？ | 伏笔台账、回收追踪测试 |
| 章节规划 | 是否支持章目标、场景、冲突、转折和钩子？ | 章节蓝图与实际正文对照 |
| 审稿修订 | 能否给出定位明确、可执行、可回滚的修改建议？ | 审稿报告、差异补丁、版本历史 |
| 可控性 | 能否约束文风、视角、节奏、设定边界？ | 提示词配置、生成对照实验 |
| 工程质量 | 是否易部署、可测试、可备份、可迁移？ | 测试、CI、文档、数据格式 |
| 成本与模型 | 是否支持多模型、上下文预算和失败重试？ | 模型适配层、日志、成本统计 |

## 6. 面向《人间养真录》的系统建设建议

建议将工具能力拆为可组合模块，不依赖单一项目包办全部工作：

1. **世界观数据库**：地理、势力、组织、功法、法器、资源、规则与设定版本。
2. **人物状态数据库**：人物身份、年龄、境界、能力、关系、伤病、物品、当前目标和状态变更记录。
3. **剧情事件时间线**：事件发生时间、地点、参与者、前置条件、结果及其影响章节。
4. **伏笔台账**：伏笔编号、首次埋设、强化节点、预期回收窗口、实际回收章节和未回收风险。
5. **章节蓝图**：章节目标、冲突、场景、信息增量、人物变化、爽点/情绪点、章末钩子。
6. **审稿与修订闭环**：结构审查、逻辑审查、人物审查、设定审查、语言审查；建议以可追踪修改项和差异补丁交付，不直接覆盖原稿。
7. **跨卷一致性审核**：逐卷建立事实基线，检查人物状态、境界体系、时间线、物品归属、势力关系和伏笔回收。

## 7. 项目核验与持续更新清单

对每个候选仓库统一记录：

- 仓库是否存在、是否为官方项目、默认分支。
- GitHub 创建时间与首次公开时间（若可判断），不要混为一谈。
- 最近一次 Commit、最近一次 Release，以及近 90/365 天提交情况。
- 当前 Stars、Forks、Open Issues、近期 PR。
- LICENSE 文件及其适用范围；不能只看 README 徽章。
- README 所列功能与主分支实际代码是否一致。
- 安装步骤能否复现，是否有测试、CI 和可运行示例。
- 数据存储方式、模型接口、向量库、部署方式及隐私风险。

**更新原则：** 先核实仓库身份和当前代码，再评价功能；把“已实现”“实验性”“路线图”分开记录。许可证、活跃度和 Stars 均为动态信息，更新文档时注明核验日期。


## 8. 补充候选：2025-12-04 至 2026-12-04 检索窗口

本节纳入用户补充的候选项目。GitHub 仓库搜索已确认下列仓库地址对应公开仓库（检索日期：2026-12-04）；但仓库存在不等于项目已完成代码审查，也不自动证明其创建于本节所列的一年窗口。**创建日期、近一年提交活跃度、许可证、Stars/Forks、README 功能与可运行性仍须逐项核验**，因此不沿用未经独立复核的数字和许可证声明。

### 8.1 优先候选

| 项目 | 仓库 | 对话中提供的定位 | 研究重点 | 状态 |
|---|---|---|---|---|
| AI-Novel-Writing-Assistant | <https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant> | 全流程小说生产、多 Agent、世界观、RAG、章节审核 | 从创意到章节的生产链路、RAG、审稿回写 | 仓库入口已列入前文；功能/许可证待代码核验 |
| novel-studio（Xiaoyangy） | <https://github.com/Xiaoyangy/novel-studio> | Go、多 Agent 世界推演、角色决策、长程记忆、正史管理 | 角色 Agent、事件因果、状态持久化、断点恢复 | 与下方 bbaz123/novel-studio 是不同仓库 |
| chinese-novelist-skill | <https://github.com/PenglongHuang/chinese-novelist-skill> | 中文小说生成、分批章节生产、创作记忆、悬念设计 | 中文网文方法、Skill 编排、自动校验 | 创建日期和 MIT 声明需以 GitHub 元数据及 LICENSE 复核 |
| Nova Novel | <https://github.com/nyhxiaoning/nova-novel> | 小说 IDE、Agent、互动故事、剧情分支、结构化资料库 | 世界观/角色/地点/势力/物品模型、分支叙事、版本管理 | 已确认公开仓库入口；Beta 版本号及功能范围待 Release/代码核验 |
| novel-studio（bbaz123） | <https://github.com/bbaz123/novel-studio> | 本地优先、Node.js + SQLite，聚焦人物状态、伏笔与世界观连续性 | 本地数据模型、正史与伏笔追踪、状态一致性检查 | 已确认公开仓库；默认分支为 Experimental-Version-v1.0，须特别核查实验分支成熟度 |

### 8.2 其他候选项目

以下仓库地址已通过 GitHub 仓库搜索确认存在且公开；其余功能描述来自本次补充材料，仍应以 README 和代码为准。

| 项目 | 仓库 | 候选用途 | 初步核验备注 |
|---|---|---|---|
| NovelCraft | <https://github.com/Qziky/NovelCraft> | 中文长篇小说 CLI、大纲与逐章写作 | 公开仓库；需核对语言、CLI 工作流和近一年提交 |
| Grizzly | <https://github.com/HarishDvs/Grizzly> | 小说结构诊断、创作记忆 | 公开仓库；需确认是否专为小说创作设计 |
| AuthorAI | <https://github.com/KT-Society/AuthorAI> | 本地 AI 作者工作台、世界观、角色与审稿 | 公开仓库；需核对本地运行方式、模型依赖和审稿实现 |
| novel-companion-bida | <https://github.com/nex-coding2/novel-companion-bida> | VS Code 小说创作辅助 | 公开仓库；需检查扩展形态、兼容版本与维护情况 |
| ai-webnovel-writing-platform | <https://github.com/xihabaike-glitch/ai-webnovel-writing-platform> | 多模型编辑、网文工作流与质量检查 | 公开仓库；需验证工作流是否完整、质量检查是否可复现 |
| novel-agent-harness | <https://github.com/shoestealerz/novel-agent-harness> | 长篇小说 Agent、编辑与翻译 | 公开仓库；默认分支为 dev，需确认开发状态及部署说明 |

### 8.3 暂未确认的候选

- **obsidian-knowledge-vault**：补充材料给出的地址为 <https://github.com/zhouqun197746/obsidian-knowledge-vault>。本次 GitHub 仓库搜索未能确认该仓库，暂不列为已确认项目。可从 <https://github.com/search?q=obsidian-knowledge-vault&type=repositories> 继续查找并核对所有者、仓库状态及其与 AI 小说编排的关系。

### 8.4 一年窗口的严格筛选规则

本专题的时间窗口为 **2025-12-04 至 2026-12-04**。后续维护时应把项目分成三类，避免将“最近有更新”误判为“最近一年新开源”：

1. **窗口内新建**：GitHub `created_at` 落在上述区间，且能确认仓库公开可访问。
2. **窗口内首次开源/公开**：仓库可能更早创建，但能找到窗口内首次公开、首次发布或首次开放源代码的可靠证据；需记录证据来源。
3. **窗口内持续活跃**：仓库创建或开源时间更早，但近一年有实质性提交、Release 或维护活动。此类项目可纳入参考池，但不得标注为“最近一年新开源”。

对每个项目还应单独标记：
- **开源完整度**：完整开源、部分开源/源码可见但关键服务闭源、仅提供 Skill/提示词、仅开放客户端。
- **运行依赖**：是否必须配置付费模型 API；是否支持本地模型；是否依赖云端专有服务。
- **商业使用边界**：以当前 LICENSE 和第三方依赖许可证为准；README 中写“free”不代表开源，也不代表可自由商用。
- **能力证据等级**：README 宣称、代码可见、测试通过、实际部署验证，四者分别记录。

### 8.5 更新后的重点技术对照

| 技术方向 | 首要研究对象 | 对《人间养真录》的潜在价值 |
|---|---|---|
| 全流程小说生产 | AI-Novel-Writing-Assistant | 将构思、设定、章节、审核与返修串成闭环 |
| 多 Agent 世界推演 | Xiaoyangy/novel-studio | 让人物基于目标、知识和约束采取行动，形成事件因果 |
| 中文网文创作方法 | chinese-novelist-skill | 形成符合中文连载节奏的章节规划、悬念与自检规范 |
| 小说 IDE 与结构化资料 | Nova Novel | 管理角色、地点、势力、物品和剧情分支 |
| 本地正史/状态管理 | bbaz123/novel-studio | 追踪人物状态、伏笔与设定变更，减少跨卷矛盾 |
| CLI 连载工作流 | NovelCraft | 评估轻量、可脚本化的章节生产方式 |
| 结构诊断与记忆 | Grizzly | 研究自动诊断与长期创作上下文 |
| 编辑器集成 | novel-companion-bida | 评估将 AI 辅助写作嵌入日常编辑器的成本 |
| Agent 工程化 | novel-agent-harness | 研究 Agent 运行边界、编辑/翻译任务与工具调用 |

**建议排序调整：** 在完成安装和同一组长篇样章测试前，优先把 Nova Novel 与 bbaz123/novel-studio 加入实测候选，而不是直接断言其优于既有项目。对百万字级创作系统，最终应以“跨章节事实召回准确率、人物状态一致性、伏笔追踪完整度、审稿定位准确率、修改可回滚性、部署稳定性和单位章节成本”进行横向评分。

# GitHub 开源 AI 小说创作项目清单（去重版）

> **核验基准日：2026-12-04**  
> **严格检索窗口：2025-12-04 至 2026-12-04**  
> 本文已按 GitHub 仓库身份去重，并以仓库 API 元数据、默认分支 README 和关键 LICENSE 文件复核。Stars、Forks、推送日期为核验日快照，之后会变化。README 功能描述属于项目自述，不等于本次已安装运行验证。

## 1. 去重规则与结论

本清单按**唯一 GitHub 仓库（owner/repository）**计数，而不是按产品别名、仓库简称、Skill/桌面端/CLI 子形态分别计数。

### 已合并的重复名称或别名

| 原先容易重复计数的名称 | 统一保留的项目 | 去重依据 |
|---|---|---|
| AI Novel Writer、书童、Pagekin | **Pagekin** — `EthanYoQ/Pagekin` | README 明确写明“原名 AI 小说作家 / AI Novel Writer”；这是同一产品，不另计一项。 |
| AI-Novel-Writing-Assistant、Biz Novel Studio | **Biz Novel Studio** — `ExplosiveCoderflome/AI-Novel-Writing-Assistant` | 仓库 README 的产品标题为 Biz Novel Studio；按同一仓库、同一产品合并，只保留一个条目。 |
| Xiaoyangy/novel-studio、bbaz123/novel-studio | **保留为两个项目** | 两个不同 owner、不同仓库、不同代码与技术路线，不是重复项目。必须写全仓库所有者以免混淆。 |
| InkOS Studio、TUI、CLI 等入口 | **InkOS** — `Narcooo/inkos` | 属于同一个仓库/产品的不同交互形态，不拆成多个项目。 |
| Oh Story 的 Skill、在线工作台入口 | **Oh Story** — `zenstory-ai/oh-story-claudecode` | 本清单只计这个开源 Skill 仓库；在线产品不另作为一个 GitHub 项目重复计数。 |

### 清理结果

- 当前确认的唯一候选仓库：**19 个**。
- 其中在严格一年窗口内创建：**18 个**。
- 创建时间早于窗口、但窗口内仍有实质更新：**1 个**（Biz Novel Studio）。
- 不再将“Biz Novel Studio”作为 AI-Novel-Writing-Assistant 之外的第二个项目。
- 不再将 Pagekin 的旧产品名“AI Novel Writer”作为独立项目。
- 未能确认官方仓库或无法证明是小说创作项目的名称，移出正式项目清单，见第 5 节。

## 2. 唯一项目总表

**数据口径：** Created 为 GitHub `created_at` 日期；Pushed 为最近一次仓库推送日期；Stars/Forks 为 2026-12-04 API 快照。许可证优先依据仓库 LICENSE 文件；没有 LICENSE 或 GitHub 未识别时明确标注。项目在一年窗口内创建，不代表其已成熟或已完成实际部署测试。

| # | 项目（唯一仓库） | 创建日期 | 最近推送 | Stars / Forks | LICENSE | 一句话定位 |
|---:|---|---|---|---:|---|---|
| 1 | [InkOS](https://github.com/Narcooo/inkos) | 2026-03-12 | 2026-11-30 | 11,588 / 2,079 | AGPL-3.0 | 多形态故事创作 Agent，覆盖小说、剧本、互动内容、记忆、审稿和修订。 |
| 2 | [Pagekin（书童）](https://github.com/EthanYoQ/Pagekin) | 2026-06-20 | 2026-12-04 | 3,057 / 376 | GPL-3.0 | Windows/macOS 长篇小说工作台，章节蓝图、人物时间线、伏笔、审稿和修稿。 |
| 3 | [chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill) | 2026-01-25 | 2026-11-25 | 6,015 / 830 | MIT | 中文小说 Agent Skill，递进问答、创作偏好记忆、中断续写、章节检查与修复。 |
| 4 | [Oh Story](https://github.com/zenstory-ai/oh-story-claudecode) | 2026-04-22 | 2026-12-04 | 9,138 / 1,290 | MIT | 网文写作 Skill，扫榜拆文、大纲细纲、连载、伏笔追踪、去 AI 味和封面流程。 |
| 5 | [Xiaoyangy/novel-studio](https://github.com/Xiaoyangy/novel-studio) | 2026-07-06 | 2026-09-23 | 172 / 30 | Apache-2.0 | Go、本地优先的多 Agent 长篇引擎，角色决策、世界推演、RAG、正史与断点恢复。 |
| 6 | [bbaz123/novel-studio](https://github.com/bbaz123/novel-studio) | 2026-09-02 | 2026-11-23 | 9 / 5 | MIT | Node.js + SQLite 本地写作工作台，人物状态、Story Bible、伏笔和连续性检查。 |
| 7 | [Nova Novel](https://github.com/nyhxiaoning/nova-novel) | 2026-06-13 | 2026-08-29 | 3 / 0 | Apache-2.0 | Agent 小说 IDE，结构化资料库、互动故事、剧情分支和版本管理。 |
| 8 | [NeuroBook](https://github.com/notnotype/neuro-book) | 2026-04-05 | 2026-12-03 | 821 / 80 | AGPL-3.0 | 插件化长篇小说 IDE，Markdown 工作台、事件溯源世界观、情节追踪和 Agent 辅助编辑。 |
| 9 | [NarraLume](https://github.com/abligail/narralume) | 2026-08-20 | 2026-10-22 | 128 / 33 | Apache-2.0 | Story Bible、章节版本、AI 协作与审稿；AI 修改保持候选状态，由作者确认。 |
| 10 | [Reveric（幻界）](https://github.com/looplj/reveric) | 2026-10-22 | 2026-12-01 | 1,127 / 271 | AGPL-3.0 | Agent Native 小说/短剧桌面创作工作台，面向从小说到视听内容的生产。 |
| 11 | [StoryForge（故事熔炉）](https://github.com/yuanbw2025/storyforge) | 2026-04-13 | 2026-12-04 | 1,069 / 177 | MIT | AI 小说创作工作台；需进一步检查其长篇资料管理与连续性能力。 |
| 12 | [Autonovel](https://github.com/NousResearch/autonovel) | 2026-03-14 | 2026-03-20 | 1,714 / 333 | **未发现 LICENSE** | Hermes Agent 的自主小说生成流水线；最近推送较早，维护活跃度需重点复查。 |
| 13 | [NovelCraft](https://github.com/Qziky/NovelCraft) | 2026-06-29 | 2026-07-10 | 1 / 2 | MIT | 中文长篇小说 CLI，项目圣经、人物状态、时间线、伏笔、场景审核和成书导出。 |
| 14 | [Grizzly](https://github.com/HarishDvs/Grizzly) | 2026-06-12 | 2026-08-04 | 1 / 0 | MIT | 面向小说作者的诊断型 Skill，强调结构、记忆、定位问题和作者控制修改。 |
| 15 | [AuthorAI](https://github.com/KT-Society/AuthorAI) | 2026-09-11 | 2026-09-29 | 0 / 0 | MIT（LICENSE 文件） | 本地作者工作台，故事板、角色、世界构建、连贯性和风格检查。 |
| 16 | [笔搭 novel-companion-bida](https://github.com/nex-coding2/novel-companion-bida) | 2026-07-12 | 2026-07-23 | 3 / 0 | MIT | VS Code 扩展，以章节流程管理人物卡、设定、伏笔、时间线和 AI 审稿。 |
| 17 | [AI Webnovel Writing Platform](https://github.com/xihabaike-glitch/ai-webnovel-writing-platform) | 2026-07-01 | 2026-07-09 | 0 / 0 | MIT | 面向网文投稿生产的 AI 编辑部工作流，平台策略、多人设模型岗位、质量闸门和投稿包。 |
| 18 | [Novel Agent Harness](https://github.com/shoestealerz/novel-agent-harness) | 2026-07-12 | 2026-07-17 | 0 / 0 | MIT | 长篇写作 Agent Harness，任务上下文、不可变修改提案、验证、审阅和可逆提交。 |
| 19 | [Biz Novel Studio（仓库名 AI-Novel-Writing-Assistant）](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) | **2025-02-18** | 2026-12-04 | 3,616 / 682 | AGPL-3.0 | 全流程 AI 小说工作台，React/Vite、LangChain/LangGraph、Qdrant RAG、Agent 和桌面版。**创建时间早于本次一年窗口，不能称为窗口内新建项目。** |

## 3. 按用途归类（不重复计数）

### A. 长篇小说引擎与世界/人物连续性

- **Xiaoyangy/novel-studio**：更偏“世界模拟—角色 Agent 决策—章节合同—正文审核—正史入库”的可恢复流水线。值得重点研究其角色认知边界、因果推演和章节状态封存。
- **bbaz123/novel-studio**：更偏轻量本地状态管理，Story Bible、人物状态、伏笔和连续性检查。README 标注当前稳定 Release 为 v1.2.7，仓库默认分支是 Experimental-Version-v1.0；评估时要区分稳定 Release 与开发分支。
- **NovelCraft**：以 CLI 和项目工作区组织大纲、场景、状态账本、审核、修订与导出；适合研究可脚本化、可自动化的创作流水线。
- **NeuroBook**：以 IDE/插件和事件溯源方式管理设定与剧情，值得研究事件记录、插件边界和长篇资料组织。
- **Pagekin**：偏成熟桌面工作台，重点看章节蓝图、人物时间线、伏笔追踪与逐章修订。
- **NarraLume**：偏作者掌控的完整写作工具，值得研究候选修改、版本差异和人工确认机制。

### B. 中文网文方法与 Agent Skills

- **chinese-novelist-skill**：中文创作方法、递进问答、偏好记忆、章节衔接、检查修复。
- **Oh Story**：网文市场研究、拆文、总纲/细纲、连载与包装流程。
- **Grizzly**：以诊断和编辑建议为主，不以自动代写为核心；适合研究“少量、可定位、可采纳”的编辑输出。
- **InkOS**：覆盖范围更广，除小说外还包括剧本、互动叙事和翻译；研究其多 Agent 与故事记忆的通用架构。

### C. 多形态内容生产与桌面工作台

- **Biz Novel Studio**：较完整的小说生产工作台，README 声明使用 LangGraph/LangChain、Qdrant RAG；需验证实际代码与模型成本。
- **StoryForge**：小说工作台，需实测结构化资料管理和连续性检查的深度。
- **Nova Novel**：IDE、结构化资料库、互动叙事和剧情分支。
- **Reveric**：小说与短剧工作流，适合研究跨媒介内容生产。
- **AuthorAI**：本地作者工作台，从故事板、草稿到连贯性和风格检查。
- **AI Webnovel Writing Platform**：平台导向的网文编辑部、投稿包和失败修复流程。
- **笔搭**：将 AI 辅助工作流嵌入 VS Code，强调 AI 只提出建议、作者逐条确认。
- **Novel Agent Harness**：研究 Agent 任务协议、上下文约束、补丁与可逆审阅。
- **Autonovel**：自主生成流水线概念值得参考，但没有 LICENSE，且最近推送日期为 2026-03-20；在许可和维护情况澄清前，不建议直接作为可商用依赖。

## 4. 面向《人间养真录》的优先研究顺序

下面是**技术研究优先级**，不是按 Stars 排名，也不是实测质量排名。

| 优先级 | 项目 | 优先研究模块 | 为什么值得研究 |
|---:|---|---|---|
| 1 | Xiaoyangy/novel-studio | 多 Agent 世界推演、角色认知、事件因果、正史提交 | 对复杂势力、人物动机和跨卷因果最有针对性。 |
| 2 | Pagekin | 章节蓝图、人物时间线、伏笔追踪、逐章审修 | 与现有多部曲逐章精修、跨部对齐工作直接相关。 |
| 3 | bbaz123/novel-studio | 人物状态、Story Bible、伏笔账本、一致性闸门 | 适合构建低依赖、可本地掌控的正史和状态层。 |
| 4 | NovelCraft | 事件日志、状态账本、场景审查、可回滚修订 | CLI 可脚本化，适合与自动审稿工具组合。 |
| 5 | NeuroBook | 事件溯源世界观、插件体系、情节追踪 | 适合把设定变更和剧情事实变成可追踪数据。 |
| 6 | chinese-novelist-skill | 中文网文方法、章节钩子、创作记忆与校验 | 提供中文创作流程和 Agent 技能层。 |
| 7 | InkOS | Agent 编排、记忆、审稿与修订 | 可作为综合工作流和多 Agent 架构参考。 |
| 8 | Oh Story | 扫榜、拆文、细纲和连载方法 | 偏商业网文流程和内容包装。 |

**建议不要一开始就选一个项目做整套底座。** 可以将 Pagekin 的章节工作流、Xiaoyangy/novel-studio 的因果与 Agent 思路、bbaz123/novel-studio 或 NovelCraft 的本地状态账本、chinese-novelist-skill 的中文写作方法拆开评估，再决定是否集成或自研。

## 5. 移出正式清单的名称

以下名称此前出现过，但在本次核验中没有确认到可唯一识别的官方仓库，或其与已确认项目是别名/产品名关系。**不再作为独立项目计数**：

| 名称 | 处理 | 原因 |
|---|---|---|
| AI Novel Writer | 合并到 Pagekin | Pagekin README 明确说明是其原名。 |
| Biz Novel Studio | 合并到 `ExplosiveCoderflome/AI-Novel-Writing-Assistant` | README 产品名与仓库 slug 不同，是同一项目。 |
| Chinese-WebNovel-Skill | 暂不收录 | 未确认唯一官方仓库。 |
| Easy Writing | 暂不收录 | 名称过于宽泛，未确认具体小说项目仓库。 |
| Goink | 暂不收录 | 未确认唯一官方仓库及小说创作定位。 |
| Vela | 暂不收录 | 同名项目较多，未确认对应的 AI 小说仓库。 |
| NovelClaw | 暂不收录 | 未确认唯一官方仓库。 |
| QianBi-Novel | 暂不收录 | 未确认唯一官方仓库。 |
| obsidian-knowledge-vault | 暂不收录 | 提供的仓库地址本次 GitHub 搜索未找到。 |
| `EthanYoQ/AI-Novel-Writer` | 不单独列项 | 旧名称指向 Pagekin 产品，不应与 Pagekin 重复计数；正式仓库入口采用 `EthanYoQ/Pagekin`。 |

## 6. 一年窗口与开源属性的正确解释

### 时间分类

- **窗口内创建：18 个**。以 GitHub `created_at` 在 2025-12-04 至 2026-12-04 为判断依据。
- **窗口外创建但窗口内持续更新：1 个**。Biz Novel Studio 仓库创建于 2025-02-18，最近推送为 2026-12-04。它可作为活跃项目参考，但不能放进“最近一年新建”项目数量。
- “最近推送”只代表仓库有提交，不代表功能成熟；Stars 多也不代表代码质量高。

### 开源与模型成本

- **开源协议不等于免费模型**：多数项目需要用户自行配置模型 API；是否支持 Ollama/本地模型，应逐个查看配置和适配器。
- **本地优先不等于完全离线**：如果调用云模型，正文、设定和提示词仍可能发送给第三方服务。
- **Skill/提示词仓库也是代码资产，但不等同于完整软件**：chinese-novelist-skill、Oh Story、Grizzly 等应与桌面 IDE 或完整生产引擎分开比较。
- **Autonovel 未发现 LICENSE**：公开可读不等于授权开源，未取得明确许可前不要复制、修改或用于商业产品。
- **AuthorAI**：GitHub API 未自动识别 SPDX 许可证，但仓库存在 MIT LICENSE 文件；以该文件为准。
- **商业化前**：除主项目 LICENSE 外，还需检查模型服务条款、素材/字体/模型权重许可证及依赖包许可证。

## 7. 统一实测标准

对 8 个优先候选使用同一组《人间养真录》脱敏样章与设定测试，不按宣传功能直接打分。

| 测试项 | 测试方法 | 关键指标 |
|---|---|---|
| 早期事实召回 | 随机抽取前卷事实，在后卷上下文提问 | 事实准确率、来源定位率 |
| 人物状态连续性 | 测试境界、年龄、伤势、物品、关系变化 | 状态更新正确率、冲突漏检率 |
| 角色认知边界 | 给角色不同信息集，测试是否越权知情 | 未知信息泄漏率 |
| 事件因果 | 给定角色目标和约束，生成多章行动 | 因果完整度、角色动机一致性 |
| 伏笔管理 | 输入埋设、强化、回收和未回收伏笔 | 漏追踪率、误标回收率 |
| 时间线校验 | 注入日期、年龄、路程和事件顺序错误 | 冲突检出率、误报率 |
| 审稿定位 | 注入设定冲突、重复信息、人物 OOC | 问题定位准确率、可执行性 |
| 修订安全 | 对正文提出修改，检查是否覆盖原稿 | 版本保留率、回滚成功率 |
| 长任务恢复 | 中断生成/审核流程后恢复 | 恢复成功率、重复执行副作用 |
| 成本与部署 | 固定模型、固定输入输出预算 | 单章成本、延迟、部署复杂度 |

## 8. 持续维护规则

1. 一个 GitHub 仓库只保留一个主条目；产品别名、旧名称、子命令和 UI 入口不重复计数。
2. 同名仓库必须显示 owner/repo；不同 owner 的独立仓库不能因名称相同而合并。
3. 每次更新都记录核验日期、`created_at`、`pushed_at`、Stars、Forks 和 LICENSE。
4. 严格区分“窗口内创建”“窗口内首次公开”“窗口内仍活跃”。
5. 把 README 宣称、代码可见、测试通过、实际部署验证分成不同证据等级。
6. 删除项目时保留简短去重/排除说明，避免未来再次把旧别名加入清单。

---

**本次整理结论：** 以唯一仓库为单位，正式保留 19 个项目；18 个在严格一年窗口内创建，1 个（Biz Novel Studio）虽持续更新但创建时间早于窗口。Pagekin/AI Novel Writer、Biz Novel Studio/AI-Novel-Writing-Assistant 均已合并；两个不同所有者的 novel-studio 则明确保留为两个独立项目。


## 9. 全项目静态技术审核与综合排序（2026-12-04）

### 9.1 审核范围与证据边界

本轮对正式清单中的 **19 个唯一仓库**进行了第二轮静态审核：重新读取 GitHub 仓库元数据、默认分支 README、可获取的 LICENSE 和最近 Releases；重点核对产品形态、工作流完整性、结构化长篇数据、审稿/修订控制、发布与维护状态。

**重要限制：本轮没有逐个克隆、安装、配置模型并实际跑完长篇生产任务。** 因此本节属于“公开仓库资料与工程证据的静态审核”，不是运行验收或文学质量实测。评分是研究决策辅助，不是客观行业认证；Stars 不直接计入评分。

评分权重：
- 可运行产品与交付成熟度：20%
- 创作工作流覆盖度：20%
- 长篇结构化记忆/人物/时间线/伏笔：20%
- 审稿、修订、版本与作者控制：15%
- 测试、恢复、可观测性和工程证据：15%
- 维护、文档、发布与部署：10%

### 9.2 综合排序：完成度 × 长篇研究价值

| 排名 | 项目 | 综合分 | 完成度判断 | 研究价值判断 | 适合扮演的角色 |
|---:|---|---:|---|---|---|
| 1 | [Pagekin](https://github.com/EthanYoQ/Pagekin) | **93** | 很高 | 很高 | 最适合先作为实际创作工作台试用 |
| 2 | [Xiaoyangy/novel-studio](https://github.com/Xiaoyangy/novel-studio) | **92** | 高 | 极高 | 最值得拆解的多 Agent 长篇引擎 |
| 3 | [InkOS](https://github.com/Narcooo/inkos) | **91** | 很高 | 极高 | 最值得研究的综合 Agent 创作 Harness |
| 4 | [StoryForge](https://github.com/yuanbw2025/storyforge) | **89** | 很高 | 高 | 多形态创作工作台与生产流程参考 |
| 5 | [NarraLume](https://github.com/abligail/narralume) | **87** | 高 | 很高 | Story Bible、人工审批、版本与备份设计 |
| 6 | [NovelCraft](https://github.com/Qziky/NovelCraft) | **86** | 中高 | 极高 | 最值得研究的可脚本化长篇状态机/CLI |
| 7 | [NeuroBook](https://github.com/notnotype/neuro-book) | **85** | 中高（Canary） | 极高 | 事件溯源世界引擎、剧情认知矩阵、插件架构 |
| 8 | [Oh Story](https://github.com/zenstory-ai/oh-story-claudecode) | **84** | 高（Skill 产品） | 高 | 中文网文生产方法、题材包和文件记忆 |
| 9 | [bbaz123/novel-studio](https://github.com/bbaz123/novel-studio) | **82** | 中高 | 很高 | 轻量本地状态库、伏笔与一致性闸门 |
| 10 | [chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill) | **81** | 高（Skill 产品） | 高 | 中文小说规划、章节生产与自动校验方法 |
| 11 | [Reveric](https://github.com/looplj/reveric) | **80** | 高 | 中高 | 桌面创作及小说向短剧/视听内容转化 |
| 12 | [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) | **79** | 中高 | 高 | Agent + RAG + 小说生产流水线参考；创建时间不在一年窗口 |
| 13 | [AuthorAI](https://github.com/KT-Society/AuthorAI) | **76** | 中 | 中高 | 本地六阶段创作、Canon 提取和风格/连贯性检查 |
| 14 | [Novel Agent Harness](https://github.com/shoestealerz/novel-agent-harness) | **75** | Alpha | 极高（工程研究） | 不可变编辑提案、任务上下文、可靠性基准 |
| 15 | [笔搭 novel-companion-bida](https://github.com/nex-coding2/novel-companion-bida) | **73** | 中 | 中高 | VS Code 内作者主笔、AI 建议、逐条采纳的审稿工作流 |
| 16 | [Grizzly](https://github.com/HarishDvs/Grizzly) | **71** | 预发布 | 中高（编辑诊断） | 结构诊断、作者文风保护、少量可审阅修改提案 |
| 17 | [AI Webnovel Writing Platform](https://github.com/xihabaike-glitch/ai-webnovel-writing-platform) | **69** | 早期可运行骨架，完整交付待验证 | 中高（流程治理） | 编辑部岗位、派单回执、质量闸门与投稿包设计 |
| 18 | [Nova Novel](https://github.com/nyhxiaoning/nova-novel) | **66** | 早期 | 中 | 小说 IDE、Agent 与互动分支概念参考 |
| 19 | [Autonovel](https://github.com/NousResearch/autonovel) | **52** | 早期/维护信号弱 | 中 | 自主生成流水线概念参考；缺少 LICENSE，暂不建议作为依赖 |

**如何理解这张表：**
- Pagekin 排第一，是因为它的桌面产品、安装包、章节蓝图、人物状态/关系时间线、伏笔到期提醒、审稿修稿和版本恢复已经形成作者可直接使用的闭环。v1.5.3 为正式 Release，且有 Windows/macOS 安装资产。
- Xiaoyangy/novel-studio 排第二而非第一，不是技术价值不足，而是产品形态更偏工程化 CLI，版本仍在 0.x；它在角色 Agent、世界推演、章节冻结、逐章验收、正史提交和恢复协议上的研究价值极高。
- InkOS 排第三，主要因其覆盖面、Harness、Agent 动作、结构化状态和多交互入口很完整；但它的适用范围比纯长篇小说更广，实际创作工作流需要按项目配置与模型能力验证。
- StoryForge、NarraLume 的产品闭环较完整；前者多媒介能力强，后者尤其重视 Story Bible、候选修改、备份和作者审批。
- NovelCraft 的产品外观不如桌面 IDE，但 CLI 工作流、状态账本、质量闸门、可回滚修订和自动化测试使其工程研究价值非常高。
- NeuroBook 的功能设计很有深度，但截至核验日最新版本标注 Canary，升级前需要备份并验证数据迁移，不应将功能丰富等同于稳定版成熟度。
- Skill 仓库（Oh Story、chinese-novelist-skill、Grizzly）与桌面应用/引擎不是同一类产品；不能因其流程完整就把它们当作独立数据库或可视化 IDE。

### 9.3 产品完成度排名（只看可用产品成熟度）

1. **Pagekin** — 正式桌面发行、跨平台安装包、章节蓝图、人物状态与关系时间线、伏笔到期提醒、审稿/修稿、回收站和章节重开。
2. **StoryForge** — v4.0.12 正式发行、安装包和多形态工作台；长篇、短篇、剧本、漫画与世界引擎已有正式入口，但部分文字冒险/开放世界功能仍在开发。
3. **InkOS** — CLI/TUI/Studio 多入口、统一 Harness、写作/审稿/修订/导出与结构化状态管理；范围较广，仍需实际验证安装与模型适配。
4. **NarraLume** — 可独立手写、导入、Story Bible、AI 候选、审稿、版本、导出、快照与备份；产品流程完整，但 Release 迭代和近期维护频率低于前列。
5. **Reveric** — 桌面应用和高频 v0.10.x 正式 Release，内容生产延伸到短剧/视听；若只写长篇小说，部分多媒体能力不是核心加分项。
6. **NeuroBook** — 桌面版、CLI、插件 SDK、世界引擎和剧情追踪齐全，但 0.19.2 仍明确标注 Canary，功能可用不等于完整人工验收。
7. **Xiaoyangy/novel-studio** — 可安装 Release、CLI、Dashboard、端到端写作/审核/修订/交付及回归测试；更像专业创作引擎而非普通作者桌面软件。
8. **Oh Story** — 14 个 Skill、题材知识包、写作与审稿守卫、文件记忆和多 Agent 适配；依赖外部 Coding Agent 运行，不是独立桌面软件。
9. **bbaz123/novel-studio** — 本地 Node.js + SQLite、零 npm 依赖、无需 API 即可体验；有稳定 v1.2.7 Release，但默认分支是 Experimental-Version-v1.0，需分开判断稳定版与开发线。
10. **chinese-novelist-skill** — v2.4.0 Skill，具备多阶段问答、偏好记忆、并行模式、断点续写、章节检查修复和书房；不是完整小说编辑器。
11. **NovelCraft** — CLI 结构完整，测试、类型检查、质量闸门和工作流细致；但当前无 GitHub Release，主要通过源码/uv 安装。
12. **AuthorAI** — 本地 Web 工作台、六阶段流程、Canon/角色/世界/时间线和连贯性检查；尚无正式 Release，仍需实际安装验证。
13. **笔搭** — 有 VS Code 安装包和较完整的文件化工作流，但 AI 执行主要通过 Kilo Code 等外部插件协作。
14. **AI Webnovel Writing Platform** — 有 Docker/本地运行说明、作品/任务/派单/失败修复/质量闸门页面；README 自述“8/8 平台完成”，仍需逐页和端到端验收。
15. **Novel Agent Harness** — Alpha 核心和 CLI 已开放，协议、测试和基准设计有深度；私有 Web 应用未开放，尚非完整作者产品。
16. **Grizzly** — 预发布的 Skill 编辑器，强调诊断和作者控制，不负责完整写作生产。
17. **Nova Novel** — 有 IDE/Agent 产品方向，但 Release、用户规模和维护证据较弱。
18. **Biz Novel Studio** — 有完整生产链和 RAG/Agent 设计，但近期代码更新不能改变其仓库创建时间早于本次一年窗口；仍需核实安装包、测试和可重复部署。
19. **Autonovel** — 早期自主生成流水线，仓库最近推送停留在 2026-03-20，且未发现 LICENSE；不建议作为生产底座。

> 本排名以可见 Release、README、部署/安装说明、测试和版本管理为证据。不同产品形态的比较存在天然局限：Skill 不应因没有桌面 GUI 被判定为“缺陷”，但也不能与完整桌面工作台等量齐观。

### 9.4 对《人间养真录》最有研究价值的技术排名

这份排序优先考虑跨部曲事实、人物认知边界、修炼境界、法宝/资源、势力关系、历史时间线、伏笔和正史修改安全。

| 技术优先级 | 项目 | 必须拆解的机制 | 借鉴目标 |
|---:|---|---|---|
| 1 | Xiaoyangy/novel-studio | 角色 Agent 的局部认知、目标/资源/压力决策；World Arbiter；弧规划冻结；逐章审稿；正史 promotion | 让人物按自身信息与动机行动，避免全知视角和剧情强行推进 |
| 2 | NovelCraft | 作品圣经、角色动态状态、时间线、伏笔、事件日志、影响分析、状态提案与质量闸门 | 建立可查询、可验证、可回滚的小说事实账本 |
| 3 | InkOS | Harness action、分层上下文、结构化状态、记忆检索、审稿 observation、原子提交与分支推演 | 统一规划/写作/审稿/修订工具协议，减少提示词堆叠 |
| 4 | Pagekin | 章节蓝图、逐章人物状态与关系时间线、伏笔到期提醒、蓝图检查、已定稿章节重开前影响分析 | 直接支撑已有七部作品的跨部对齐、逐章修订与伏笔审查 |
| 5 | NeuroBook | 事件溯源 World Engine、时间切面、角色/读者秘密认知矩阵、目标表、插件机制 | 回放任意章节时点的世界状态，追查事实变化来源 |
| 6 | bbaz123/novel-studio | SQLite 状态数据、Story Bible、人物状态和伏笔连续性闸门 | 作为轻量、可本地部署的正史账本原型 |
| 7 | Novel Agent Harness | 任务边界、不可变编辑提案、来源前置条件、证据回执、确定性可靠性基准 | 保证 AI 修订不静默覆盖正文，任何改动可审阅和撤销 |
| 8 | NarraLume | Canon/关系/时间线/伏笔共用 Story Bible，候选变更、作者批准、运行检查点、备份 | 设计作者最终裁决和作品安全机制 |
| 9 | Oh Story | 中文网文题材包、细纲、七类专职角色、读写守卫、作者真相/读者已知双时间线 | 建立中文网文写作规范和连载操作流程 |
| 10 | chinese-novelist-skill | 三层问答、创作偏好记忆、并行 Agent、章节检查和修复 | 将中文小说创作方法封装为可复用 Skill |

### 9.5 分项目审核结论（19 项全覆盖）

1. **Pagekin — 强烈建议第一批实测。** 正式桌面发行、中文工作流成熟，1.5.3 修复大作品打开/导出/定稿性能和错误提示；1.5.0 已加入人物状态关系时间线、伏笔到期提醒、蓝图 AI 检查、定稿章节重开与后续影响检查。限制：自带模型为空，需要用户提供 API 或 Ollama；API 协议并非任意 URL+Key 都兼容。
2. **Xiaoyangy/novel-studio — 强烈建议代码级研究。** README 描述了 Architect、Character Agent、World Arbiter、Planner、Drafter、Reviewer 分工，阶段化上下文、弧级推演、不可变产物、审核后才进入正史；有安装、Release、测试与恢复文档。限制：0.3.0 仍属早期版本，需验证长篇真实写作质量和本地模型成本。
3. **InkOS — 强烈建议作为 Agent 架构参考。** 统一 CLI/TUI/Studio Harness，具有规划、写作、审稿、修订、状态结算、分支推演、导出和多种内容形态；README 描述 SQLite FTS5/BM25 检索投影与结构化 canonical state。限制：覆盖面广，需筛选纯长篇小说路径；模型与 Agent 运行环境影响结果。
4. **StoryForge — 建议实测产品工作流。** v4.0.12 有正式 Release 和安装资产，长篇/短篇/剧本/漫画等入口较丰富，强调候选生成、作者确认、版本保护与运行证据。限制：多形态范围广，部分互动世界功能仍开发中；需要确认账号/遥测设置和本地数据边界。
5. **NarraLume — 建议作为作者控制与数据安全标杆。** Story Bible、Canon、人物关系、时间线、伏笔、候选修改、审稿、版本、导入导出、快照和完整备份形成闭环；无模型也能手写管理作品。限制：当前可见 Release 为 v0.2.0，需关注后续维护和大项目性能。
6. **NovelCraft — 建议优先做自动化集成原型。** CLI 有作品圣经、角色认知、事件日志、时间线、伏笔、影响分析、场景审核、修订提案、成书质量闸门；README 给出 pytest、覆盖率 80%、ruff、mypy 等验证命令。限制：尚无 GitHub Release，主要靠源码安装；静态测试声明需本地复跑。
7. **NeuroBook — 高价值观察项目，暂缓作为唯一生产底座。** World Engine、时间切面、秘密矩阵、目标表、Agent 和插件体系非常贴合复杂世界观。限制：最新 0.19.2 仍标注 Canary，发布说明明确要求备份并提醒未必经过完整人工验收。
8. **Oh Story — 中文网文方法论价值高。** 14 个 Skill、题材知识包、专职角色、读写守卫、文件记忆、伏笔和双时间线；适合写作方法与提示词流程。限制：它是 Agent Skill 包，不是独立的作品数据库/桌面 IDE；依赖所用 Coding Agent 的工具能力。
9. **bbaz123/novel-studio — 适合低成本本地验证。** Node.js + SQLite、零 npm 依赖、无需 API 即可试用，聚焦 100+ 章人物状态、伏笔与连续性。限制：仓库默认分支为实验开发线，稳定 Release 与默认分支的功能不能混为一谈。
10. **chinese-novelist-skill — 中文生成方法成熟。** v2.4.0，三层问答、偏好记忆、串行/并行/Agent Teams、断点续写、章节检查修复。限制：10–50 章的整书生成能力不代表已验证数百章/百万字连续性；它是 Skill，不是数据库。
11. **Reveric — 适合跨媒介拓展。** v0.10.8 在 2026-12-01 发布，持续增加桌面创作、导入拆书、章节编辑以及图像/视频链路。限制：其核心差异化包含短剧和视听生产，若目标只是长篇文字小说，优先级低于前列。
12. **Biz Novel Studio — 生产流水线参考。** README 定位包含 Agent、LangGraph/LangChain、RAG 和小说工作流。限制：创建于 2025-02-18，不属于近一年新建；在核验可安装包、端到端测试和模型/向量服务部署前，不宜直接作为底座。
13. **AuthorAI — 值得试跑的本地工作台。** README 描述六阶段写作、角色/世界、Canon 提取、时间线、连贯性和风格检查。限制：没有可见 GitHub Release，API 元数据未自动识别 SPDX，需核对 MIT LICENSE 原文及安装过程。
14. **Novel Agent Harness — 工程理念很强但仍是 Alpha。** 有任务上下文边界、不可变编辑提案、来源前置条件、状态变更提案和 Writer Harness Bench；README 报告开发套件 108/108 cells 完成、0.9960 分且无确定性安全失败。限制：该数据是项目自述的开发基准，不代表文学质量；私有 Web 应用未开放。
15. **笔搭 — 作者控制流程值得借鉴。** VS Code 扩展，Markdown/YAML/JSON 文件化，人物/设定/伏笔/时间线，AI 审稿结果逐条接受/拒绝/合并，支持 MCP 只读工具。限制：主要依赖外部 AI 插件执行，不是独立生成引擎。
16. **Grizzly — 适合编辑诊断，不适合作为主写作引擎。** 以问题定位、结构、记忆和文风保护为核心，输出小型可审阅修改建议，不替作者重写。限制：README 明确标注 pre-release，能力范围窄。
17. **AI Webnovel Writing Platform — 流程治理思路值得看。** 任务派发、角色矩阵、回执、质量闸门、失败修复和投稿包有明确产品地图。限制：README 自述的平台完成度和交付闭环需要真实端到端验收；当前更像早期产品骨架。
18. **Nova Novel — 观察名单。** 有 Agent IDE、结构化世界资料和互动故事定位。限制：截至本轮核验，Stars、Release 和近期提交证据都较弱，不宜仅凭功能描述排到成熟产品前列。
19. **Autonovel — 暂不推荐纳入生产依赖。** 自主生成流水线思路有参考价值，但仓库最近推送日期为 2026-03-20，且未发现 LICENSE；公开可访问不等于获得复制、修改和商用授权。

### 9.6 建议的实际选择

如果现在只挑 3 个进行第一轮实测：
- **Pagekin：真实写作工作台**——拿《人间养真录》已定稿章节做导入、人物时间线、伏笔提醒、蓝图检查和返修。
- **Xiaoyangy/novel-studio：世界推演引擎**——用一段包含多角色、多势力、角色信息不对称的剧情，验证角色 Agent 和 World Arbiter 能否避免全知与因果错误。
- **NovelCraft：状态账本与自动化底座**——导入同一批事实，测试人物境界/法宝/伤势/关系/时间线/伏笔状态提取、影响分析、修订提案和质量闸门。

第二批再测试 **InkOS、NarraLume、NeuroBook、StoryForge**。其中 InkOS 重点看 Agent Harness；NarraLume 重点看作者审批和备份；NeuroBook 重点看事件溯源；StoryForge 重点看完整产品体验。

**不建议现在就把任何单一项目认定为《人间养真录》的最终底座。** 更稳妥的路线是：先用 Pagekin 验证作者端工作流，以 NovelCraft 的状态账本/质量闸门作为可脚本化原型，吸收 Xiaoyangy/novel-studio 的角色认知和世界裁决机制，再评估是否用 InkOS 统一 Agent 编排。所有数据层都必须支持 Markdown/JSON/SQLite 导出、版本控制、批量校验和可回滚，避免被单一软件锁定。

### 9.7 本轮主要核验来源

- GitHub 仓库 API 元数据与默认分支 README：19 个仓库，核验日 2026-12-04。
- [Pagekin README 与 1.5.x 功能说明](https://github.com/EthanYoQ/Pagekin)；[Pagekin Releases](https://github.com/EthanYoQ/Pagekin/releases)。
- [InkOS README](https://github.com/Narcooo/inkos)；[InkOS Releases](https://github.com/Narcooo/inkos/releases)。
- [Xiaoyangy/novel-studio README](https://github.com/Xiaoyangy/novel-studio)；[Releases](https://github.com/Xiaoyangy/novel-studio/releases)。
- [StoryForge README](https://github.com/yuanbw2025/storyforge)；[Releases](https://github.com/yuanbw2025/storyforge/releases)。
- [NarraLume README](https://github.com/abligail/narralume)；[Releases](https://github.com/abligail/narralume/releases)。
- [NovelCraft README](https://github.com/Qziky/NovelCraft)。
- [NeuroBook README](https://github.com/notnotype/neuro-book)；[Releases](https://github.com/notnotype/neuro-book/releases)。
- [Oh Story README](https://github.com/zenstory-ai/oh-story-claudecode)；[Novel Agent Harness README](https://github.com/shoestealerz/novel-agent-harness)。


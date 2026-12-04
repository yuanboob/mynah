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

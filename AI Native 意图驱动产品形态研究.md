# AI Native 意图驱动产品新形态洞察

**面向产品、交互与服务设计团队**

## 1. 同一件事，交给软件之后会发生什么？

> “查清上周华东退款率为什么上升，给我一份周会材料。写完先让我看。”

在常见的分析流程里，用户先打开仪表盘，选择时间和区域，确认退款率的计算口径，再按渠道或商品拆解数据，最后把发现写进周会文档。一路上，他既在做判断，也在操作软件。

在意图驱动的产品里，用户可以先说出上面那句话。**AI 接手查数据、选分析路径、整理证据和起草材料。人保留关键判断**，例如采用哪个退款口径、证据能否支持结论、材料是否可以发给团队。这是一个用于说明交互变化的设想，后文用实际产品核验其中哪些环节已经出现。

标题里的两个词各自说的是一件事。**AI Native（AI 原生）**指 AI 是产品完成核心工作的基础。在这个例子里，理解分析目标并组织数据、证据和材料，是这条产品体验的核心。**意图驱动**描述人怎样交代工作：说清想要的结果和约束，把部分实现决策交给系统。IBM 将 AI Native 定义为把 AI 作为核心来设计，Nielsen 将生成式 AI 中这种由用户描述结果的方式称为 *Intent-Based Outcome Specification*。本报告用它们来判断具体任务体验。 [IBM 概念定义](https://www.ibm.com/think/topics/ai-native) · [Nielsen Norman Group 交互范式原文](https://www.nngroup.com/articles/ai-paradigm/)

**两个词放在一起，研究的是：当 AI 能承担核心工作，用户可以用一个目标发起任务，产品该怎样承接任务的开始、执行、判断和交付？**

## 2. 入口、界面、流程和交付怎样跟着变

| 办这件事来到哪一步 | 谁决定什么 | 产品需要提供什么 |
| --- | --- | --- |
| **交代目标** | 用户提出“华东、上周、退款率、周会材料”，系统结合当前数据判断还缺什么 | 从当前看板或任务入口发起，把时间、区域和交付物显示成可修改的条件 |
| **执行与纠偏** | 系统选择查询和拆解路径。如果按订单数和按金额计算会得出不同结论，由用户选业务口径 | 显示采用的数据与口径、当前进度和可改条件。有实质歧义时就具体选项询问 |
| **审阅结果** | 系统起草，人判断数字与结论是否站得住 | 图表旁保留数据表、查询和来源。标明哪些发现是数值变化，哪些原因还待核实 |
| **交付与复用** | 用户决定发给谁、是否保存为团队持续查看的指标 | 可继续编辑的材料、明确的发布确认，以及共享后可反复找到的入口 |

**这四步需要不同的界面。** 对话适合解释“我想查什么”，结果页适合比较“证据够不够”，固定看板适合让团队下周回来继续看。产品的形态变化，就发生在这些界面怎样围绕同一项任务接起来。

## 3. 国内外产品已经出现的三种变化

### 一、用户交代的内容会变成可以核对的工作条件

ChatGPT Deep research 允许用户限定研究来源、修改计划，并在运行中改方向。钉钉悟空的活动策划示例先补充预算和目标，再显示待办步骤。飞书妙搭还允许用户用文字修改定时任务，在任务详情页核对生成的触发规则。

这几种做法解决的是同一个问题：**用户需要看到系统把自己的话理解成了什么，以及哪里可以改。** 做退款分析时，最值得显示的是日期、区域、口径和来源。做自动化时，是触发时间、规则和受影响的对象。 [ChatGPT Deep research](https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt) · [钉钉悟空新任务](https://wukong.dingtalk.com/docs/core-features/new-tasks/) · [飞书妙搭](https://www.feishu.cn/content/article/7592171136612306139)

### 二、谁接手结果，决定它应该出现在哪里

Figma Make 中，设计师可以先点选原型里的元素，再把待提交的修改交给 Agent 应用。百度 Comate 把代码变更带回编辑器，开发者可以逐处审阅。Cursor 的云端任务可以把代码差异交给团队已有的 PR 审阅流程。

**具体操作应落在用户要判断的对象上。** 设计师要看到选中的元素，开发者要看到修改前后的差异，团队审阅者要找到可接手的变更记录。回到退款任务，审核结论时，用户应该能直接从结论定位到口径、查询和相应的数据。 [Figma Make 编辑说明](https://help.figma.com/hc/en-us/articles/42009840449175-Edit-a-Figma-Make-file) · [Comate 代码变更可视化](https://developer.baidu.com/article/detail.html?id=8412276) · [Cursor Web 与移动端](https://cursor.com/blog/agent-web)

### 三、按需生成的结果可以进入固定页面，成为团队资产

Databricks Genie 展示了一次按区域和月份查询后的结果：文字说明、数据表、查看代码的入口和折线图同屏。官方文档也支持将结果图表保存至仪表盘。飞致云 SQLBot 的文档同样支持把智能问数图表整理进可编辑的看板。**两个样本展示了同一种交接：临时问题改变本次呈现，团队的持续工作需要一个稳定入口。** [Genie 查询结果](https://docs.databricks.com/aws/en/genie-agents/talk-to-genie#review-a-response) · [Genie 保存至仪表盘](https://docs.databricks.com/aws/en/genie-agents/talk-to-genie#save-a-visualization-to-a-dashboard) · [SQLBot 仪表板](https://www.dataease.cn/sqlbot/v1/user_manual/dashboard_description/)

![图 1｜Genie 查询结果的表格、代码入口与折线图](<AI Native 研究图证/06-genie.png>)

**图 1｜一次分析的工作视图。** Genie 的官方示例展示了结果表、Show code 入口和折线图。用户可以切换阅读层次并核查查询。 [Genie 官方示例](https://docs.databricks.com/aws/en/genie-agents/talk-to-genie#review-a-response)

![图 2｜SQLBot 中可预览与编辑的销售数据看板](<AI Native 研究图证/11-sqlbot.png>)

**图 2｜供团队反复查看的固定看板。** SQLBot 的官方示例展示了一个包含指标表和多个图表的可编辑看板。同页文档说明问数图表可继续整理进仪表板。两张图来自不同产品与示例，分别提供任务结果与固定看板的界面证据。 [SQLBot 官方示例](https://www.dataease.cn/sqlbot/v1/user_manual/dashboard_description/)

## 4. 用任务条件判断产品该长成什么样

| 用户最费力的环节 | 优先设计的产品形态 | 判断依据 |
| --- | --- | --- |
| 找路径、定义范围 | **对话和可编辑计划** | 问题开放，需要边做边收敛，且能在开始时修正范围 |
| 对一个对象改准、看清变化 | **带 AI 的工作台** | 可以直接选中对象，用户需要频繁对照、操作和验收 |
| 经常处理同类事项，只想知道哪里出了问题 | **后台运行和异常队列** | 触发与授权稳定，用户主要处理偏差，且有运行记录可查 |
| 让同事长期查看或接手结果 | **带固定地址的共享页面** | 对象会反复使用，需要明确口径、版本、可见范围和负责人 |

一个任务可以在这些形态之间切换。退款分析先从对话发起，在工作台审阅，最后进入周会文档或看板。同一目标做熟以后，也可能变成按周执行的例行任务。是否值得后台化，要看核对和纠错成本是否确实下降。产品选择应以任务验收、返工、接手和再次找到证据的成本来验证。

**研究范围。** 报告基于八个国际产品与四个中国大陆产品的公开文档和官方演示，重点比较任务与界面，未做跨市场用户实验。退款分析是贯穿全文的说明场景。附录保留十二个产品案例、三条任务走查、技术机制、未来趋势及设计验收方法。

## 附录 A · 概念边界与任务成立条件

五个概念回答三个不同问题：**核心价值依赖什么、用户怎样指定工作、系统能决定多少执行步骤。** 本报告按具体任务体验判定，同一产品可以同时包含几种形态。

| 概念 | 判定问题 | 例子与边界 |
| --- | --- | --- |
| 传统软件 Traditional Software | 用户是否需要自行选取功能并组合步骤？ | 在 BI 工具选择数据源、设置过滤器、拖拽字段、导出图表。系统可以高度自动化，执行路径仍主要由用户或规则预先指定。 |
| AI 增强型 AI-powered Product | 原有工作流是否仍承担任务组织，AI 在其中改善一个或多个环节？ | 文档工具可以同时辅助起草、润色和摘要。创作对象、权限和发布流程仍由原有工作流承担。 |
| AI 原生 AI Native Product | 移除推断或生成后，核心价值与完成路径是否需要重新设计？ | 从自然语言和数据生成可审查的研究报告。产品可以保留编辑器、菜单和固定数据模型。 |
| 意图驱动 Intent-driven Interaction | 用户能否交代结果与约束，并把至少一个原本需要自己明确的任务决策交给系统解释或选择？ | 用户说“把本周重复反馈归组并保留原链接”，系统解释何为重复、从获准来源中选取材料。选区、表单和事件也可以与这样的目标委托配合。 |
| 智能体驱动 Agentic Product | 系统是否能依据观察结果选择下一步、使用工具并在一定边界内继续？ | 编码代理读仓库、改代码、根据测试反馈再改。自主性可以局限于一个阶段，发布仍由人决策。 |

一种常见的演进路径是 **功能操作 → 单步增强 → 目标委托 → 受控执行 → 可配置的持续服务**。这些路径可以共存，且没有普遍适用的升级顺序。一个根据目标一次生成交互原型的产品可以是 AI 原生、也可以是意图驱动，单次生成本身无法证明自主执行。按时跑固定报表也可以依据明确目标提供服务，是否属于智能体驱动取决于它能否根据数据或工具结果改变后续动作。传统平台也能在特定流程里承接代理任务。工作流与智能体的关键差异是预设代码路径和模型动态选择的分工。 [Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents)

### 用边界案例检验三个维度

| 任务 | 核心价值对 AI 的依赖 | 用户委托的决策 | 系统能否根据执行反馈改路径 |
| --- | --- | --- | --- |
| 预约界面按所选时段预约 | 无 | 用户已选服务、人员和时段，固定规则核对库存 | 无。固定流程照样可以表达目标和自动执行 |
| 文档里从一句话生成一份新的简报 | 对这条生成体验较高，整个文档平台仍有独立价值 | 结构、措辞和哪些资料进入草稿 | 单次生成无法说明能否根据工具反馈重规划 |
| Cursor 从需求到可审阅代码差异 | 对该任务体验较高 | 如何定位代码、选择修改和验证方式 | 可依据仓库与执行反馈迭代，合并决定仍由团队治理 |
| Notion 按事件处理反馈 | 对需要理解语义和分流的任务较高 | 在事先授权的对象和职责内选择如何处理 | 依实际配置判断。定时或事件触发本身只能说明启动方式 |

意图驱动可以和传统直接操控同时出现。一个产品里的自主程度也会随阶段变化，比如先由人框选元素，再让系统实现修改，最后由人决定是否发布。混合主动权（mixed initiative）早在生成式 AI 普及前就关注同一个设计问题：何时自动行动能减少成本，何时不确定性和行动代价使询问或直接操作更有价值。 [Horvitz，CHI 1999](https://www.microsoft.com/en-us/research/publication/principles-mixed-initiative-user-interfaces/)

### 意图驱动任务需要满足什么条件

可以把意图设计成一份**可编辑的任务约定**。最少包含目标、作用对象、范围或限制、交付物，以及允许系统执行哪些动作。复杂任务还要约定成功标准、时限和需要回问的条件。它可以呈现在几枚可改标签、一张任务卡或一组参数中。把对话原文保存下来有助于追溯，但对话原文与可执行约定是两种数据。

从功能驱动迁移时，先验证五个条件：

1. **目标可判定。** 系统能识别结果和作用对象，并区分硬约束与可改默认项。“改善留存”需要明确人群与口径，“把这三个数换成百分比”可以直接执行。
2. **上下文可获得且有出处。** 当前对象、权限、数据最新状态和规则都能被读取，用户能纠正系统选中的对象或来源。
3. **能力可组合且有明确边界。** 系统能选步骤，执行工具能返回成功、失败和实际变更。写入权限由执行系统判定。
4. **任务可观察和干预。** 用户知道当前阶段、已发生的操作和待解决问题，可以暂停、纠正约束或接管。
5. **交付物可验收。** 报告有证据和计算口径，功能改动有差异与测试，业务动作有记录或回执。高价值任务还要有可续接的任务和产物状态。

快速测试一个聊天入口：用户输入自己的目标后，产品能否提供合理的执行路径、接收缺失参数，并把结果提交到用户能继续工作的地方？如果聊天只告知用户“请打开设置并完成七步”，它改善了功能发现，完成任务的路径仍由用户组织。对话能降低表达门槛，开放输入也会降低能力可发现性、精确选择速度和重复执行一致性。设计上应为同一目标提供示例、可选对象和结构化控制，并在合适时让用户直接进入产物。 [Microsoft Research《Guidelines for Human-AI Interaction》](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)

## 附录 B · 国内外案例、截图与证据

### B.1 ChatGPT Deep research · 把回答变成可接续的研究任务

- **定位与入口。** 用户交代研究问题、范围和输出形式，可以提供文件、限定网站或选用已启用的应用。
- **理解与执行。** 产品可先澄清需求并提出可编辑的研究计划，再从网站、文件或连接的数据源取材并综合。公开文档描述的是用户可见流程和工具范围。
- **过程与交付。** 用户能看进度、中断并调整方向。完成后进入带目录、活动记录和引文的报告视图，并可下载 Markdown、Word 或 PDF。
- **设计判断。** 开始前的计划、执行中的进度和结束后的报告分别解决范围、干预、核验三个问题。引文增加可追溯性，仍需检查来源是否真的支持对应结论。通用执行型任务还可能涉及浏览器操作和外部状态，需额外设计权限和提交确认。 [Deep research 帮助中心](https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt) · [ChatGPT agent 发布与历史边界](https://openai.com/index/introducing-chatgpt-agent/)

![图 3｜ChatGPT Deep research 的来源约束](<AI Native 研究图证/01-chatgpt-research.png>)

**图 3｜ChatGPT Deep research 的来源约束。** 画面中已加入 example.com，“允许全网搜索”的开关处于关闭状态。用户可以在执行前控制研究范围。计划编辑、运行进度与报告视图另见官方材料。 [OpenAI 帮助中心](https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt) · [OpenAI 官方运行与报告演示，2026](https://www.youtube.com/watch?v=2gCqVb2lBwk)

### B.2 Claude Artifacts · 让产物脱离消息成为可操作对象

- **定位与入口。** 用户用提示描述要写的文档、可视化或互动应用，再围绕产物继续修改。
- **理解与执行。** Claude 生成并呈现相应产物。文档描述了产物类型和功能，具体规划和内部工具链未在所引资料中完整公开。可操作预览是用户判断生成结果的主要证据。
- **过程与交付。** 用户在独立区域查看产物，可用后续提示修改，部分模板产物还支持直接编辑。例如，选中文档的一段文字后，可以让 Claude 只改标记的内容。分享受产物类型和账户条件约束。
- **设计判断。** 把操作和审阅放到产物上可减少从聊天历史重找结果的成本。复杂协作还要求清晰的版本、数据接口和权限，预览成功本身只覆盖可观察的交互。 [Claude Artifacts 文档](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) · [分享 Artifacts](https://support.claude.com/en/articles/9547008-share-artifacts)

### B.3 Cursor Cloud Agents · 利用仓库和 PR 把开发委托变成可审查变更

- **定位与入口。** 开发者可结合仓库与图片交代需求，复杂改动也可先在本地整理计划，再交给云端代理。
- **理解与执行。** 代理在开发环境中处理代码任务，可以根据仓库和执行反馈迭代。工作可以后台进行，Web 或移动端允许追加指示并审阅结果。
- **过程与交付。** 任务列表让多个运行可追踪。仓库成员可查看差异和 PR。官方还展示了用截图、视频和日志验证部分云端任务的做法。
- **设计判断。** 用户跳过了部分编辑和运行步骤，团队已有的 Git 和 PR 仍提供合并决策的稳定载体。结果质量取决于仓库上下文、环境可复现程度与测试覆盖，审阅负担会随变更范围增长。 [Cursor Web 与移动端](https://cursor.com/blog/agent-web) · [Cursor Cloud Agents](https://cursor.com/blog/cloud-agents)

![图 4｜Cursor 的代码审阅和 PR 入口](<AI Native 研究图证/02-cursor-agent.jpg>)

**图 4｜Cursor 的代码审阅和 PR 入口。** 任务详情页同时出现代码差异、代理执行记录和 Create PR 按钮。它展示了代理工作怎样衔接已有的代码审查流程。 [Cursor 官方发布，2025](https://cursor.com/blog/agent-web)

### B.4 Replit Agent · 把代码工具链压缩成应用构建工作台

- **定位与入口。** 用户描述想做的应用，在集成环境内生成、调试并推进发布。相较于 Cursor 案例，这条体验更强调应用是否能运行，以及用户能否自行迭代。
- **理解与执行。** Agent 把描述转为项目改动，在项目环境中编写和运行应用，官方文档描述了自动测试和创建检查点。具体能力随模式和设置变化。
- **过程与交付。** 用户通过运行结果判断需求是否实现，可以继续对话排错，或用检查点回滚。产物是可继续编辑的项目，并可通过平台的发布流程交付。
- **设计判断。** 当用户更关心“功能跑起来了吗”，预览、检查点、发布状态可以先于文件树出现。上线前仍需分别验证业务正确性、数据和权限，项目回滚的范围也应明确提示。 [Replit Agent 文档](https://docs.replit.com/features/agent/overview)

### B.5 Figma Make · 语言定方向，直接操控收敛细节

- **定位与入口。** 设计师以描述、现有设计或附件为起点，生成能实际操作的原型。
- **理解与执行。** 生成体验把设计上下文转成原型代码。用户可在预览中指向具体元素反馈，也可检查和编辑代码。公开资料不足以确认每种任务的内部拆解方式。
- **过程与交付。** 用户在同一工作区来回比较、修改、体验，可按权限配置发布为链接。
- **设计判断。** 指向元素比用文字反复解释空间位置更有效。用可运行原型讨论交互比静态概念稿更具体，设计系统一致性、边缘状态和可访问性仍需要专门验收。 [Figma Make 发布介绍](https://www.figma.com/blog/introducing-figma-make/) · [编辑 Make 文件](https://help.figma.com/hc/en-us/articles/42009840449175-Edit-a-Figma-Make-file) · [发布与取消发布](https://help.figma.com/hc/en-us/articles/31304586129559-Publish-update-or-unpublish-a-Figma-Make-file)

![图 5｜Figma Make 的提示区与运行预览](<AI Native 研究图证/03-figma-make.png>)

**图 5｜Figma Make 的提示区与运行预览。** 左侧能看到创建音乐播放器的指令，右侧显示生成的播放器。图中的播放器是交付物，包围它的编辑器才是产品的工作界面。 [Figma 官方发布，2025](https://www.figma.com/blog/introducing-figma-make/)

### B.6 Notion Custom Agents · 把个人指令变成团队持续服务

- **定位与入口。** 团队配置规则、触发条件、可读可写资源和目标产物，可以描述职责并审阅 AI 起草的配置。
- **理解与执行。** 定时或工作区事件启动任务。代理使用获授的页面、数据库和连接工具作为上下文，按配置产生报告、整理反馈或更新记录。持续运行依赖显式触发器。
- **过程与交付。** 维护者检查配置、运行记录和结果。交付物进入团队已有页面、数据库或连接渠道。自定义代理拥有自身资源权限，分享代理可能让使用者经由它访问自己无法直接查看的信息。
- **设计判断。** 常驻配置与每次运行是两个需要独立查看的对象。记录的权限、代理的权限和结果的收件人都需要单独展示。此类工作流的主要界面可以是配置页、异常队列和现有工作区。 [Notion Custom Agents](https://www.notion.com/help/custom-agents) · [分享与权限](https://www.notion.com/help/custom-agents-sharing-and-permissions)

![图 6｜Notion Custom Agent 触发器配置](<AI Native 研究图证/04-notion-trigger.png>)

**图 6｜Notion Custom Agent 触发器配置。** 配置页可选定时、Slack 消息、Notion 页面或数据库事件。图示支持“任务可以从事件开始”的判断。 [Notion 官方配置指南](https://www.notion.com/help/guides/build-your-first-custom-agent)

![图 7｜Notion Custom Agent 的运行历史](<AI Native 研究图证/05-notion-activity.png>)

**图 7｜Notion Custom Agent 的运行历史。** 同一个 Agent 有独立的近期活动，示例可筛选成功与失败运行。具备相应权限的维护者可以查看运行活动。Notion 将完整运行日志的查看权限标为 Full Access，Can Edit 角色可以复核活动。 [Notion 官方配置指南](https://www.notion.com/help/guides/build-your-first-custom-agent) · [Notion 官方权限说明](https://www.notion.com/help/custom-agents#permission-levels)

### B.7 Databricks Genie · 让数据问答的口径和证据可复核

- **定位与入口。** 业务用户在特定 Genie Agent 中提问，可用追问细化比较范围。分析人员预先设定表、术语指令、示例查询和已验证的资产。该功能早期称 Genie Spaces。
- **理解与执行。** 系统在配置的业务数据环境里把问题转成 SQL 并运行，必要时可生成图表。业务语义由数据资产和规则支撑，问题范围来自当前会话和空间配置。
- **过程与交付。** 用户得到可查阅的 SQL、表格或图表，可继续追问、反馈或请求复核。可信资产标记提供查询逻辑来源，有助于判断该结果是否采用了团队预先验证的逻辑。
- **设计判断。** 传统仪表盘适合共享共识指标，生成式查询适合回答临时问题。追问“为什么减少”时，产品还应区分统计贡献、可能解释和已证实的因果关系。 [Genie 使用文档](https://docs.databricks.com/aws/en/genie-agents/talk-to-genie) · [Genie 概念与可信资产](https://docs.databricks.com/aws/en/genie-agents/concepts)

### B.8 Salesforce Agentforce for Service · 动态理解，受约束地执行客服动作

- **定位与入口。** 客户在服务渠道里描述诉求，企业在后台配置可处理的范围、指令和动作。公开教学案例覆盖订单查询与转人工。
- **理解与执行。** 系统将诉求路由到相应处理范围并调用配置动作。Agent Script 可为动作配置执行前确认、进度反馈等控制，具体业务能力取决于部署及所接工具。
- **过程与交付。** 用户可以收到查询结果、动作反馈或转人工。企业可设定丢件等升级条件，客户也可以请求人工。实际交付可能是解决诉求、记录变更或带必要上下文的转接。
- **设计判断。** 低风险查询可自动处理。退款、身份变更等应由业务规则判定，审查界面应展示具体对象、动作和影响。客户侧的便利与管理员侧的治理是同一个产品体验的两部分。 [Salesforce 服务案例](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/explore-use-cases-for-agentforce-for-service) · [Agent Script 动作文档](https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html)

![图 8｜Salesforce Agentforce Builder 的执行轨迹](<AI Native 研究图证/07-agentforce-trace.png>)

**图 8｜Salesforce Agentforce Builder 的执行轨迹。** 官方测试示例左侧是订单状态对话，右侧依次显示身份核验、合规检查和订单查询等动作。这是管理员调试视图，演示了如何把一次对话还原为可检查的业务步骤。 [Salesforce Developers 调试示例，2026](https://developer.salesforce.com/blogs/2026/03/agent-script-decoded-how-to-debug-agent-script/)

### B.9 钉钉悟空（中国大陆）· 把聊天的入口变成有状态的工作任务

- **定位与入口。** 用户在“新任务”描述目标，并可加入本地文件、文件夹或钉钉文档。文档展示一次活动策划任务先补预算和目标，再进入执行。
- **理解与执行。** 官方示例把需求转成可见的待办步骤。手册描述在本机电脑执行的能力。企业成员能否通过悟空操作钉钉，受管理员的授权设置约束。官方对该授权场景说明，敏感操作需要员工再次确认。
- **过程与交付。** 任务有自己的对话、进度和文件入口。用户可按暂停按钮请求终止，完成后可回到对应任务查看文件。停止是否能影响已经生效的外部动作，需要按具体动作判断。
- **设计判断。** 与 ChatGPT Deep research 的研究专用路径相比，悟空案例强调本机与组织资源进入同一任务。此时应让用户区分“允许读取哪个资源”“谁能执行写入”“哪个操作还待确认”。设计师也应把终止与撤销分别呈现。 [悟空新任务手册](https://wukong.dingtalk.com/docs/core-features/new-tasks/) · [隐私与安全](https://wukong.dingtalk.com/docs/quick-start/privacy-and-security/)

![图 9｜钉钉悟空的活动策划任务](<AI Native 研究图证/08-wukong.png>)

**图 9｜意图、补充条件和执行状态在同一任务里。** 官方活动策划示例出现预算与目标问答、调研等多项步骤和当前运行状态。此图支撑可见执行计划的判断。企业写入授权与敏感动作确认依据安全手册。 [钉钉悟空官方手册](https://wukong.dingtalk.com/docs/core-features/new-tasks/)

### B.10 飞书妙搭（中国大陆）· 用对话创建应用，用稳定界面管理运行

- **定位与入口。** 用户可用对话、附件和飞书文档描述应用需求。官方材料对比了仅前端页面与完整应用两种起点，帮助用户先决定交付范围。
- **理解与执行。** 平台生成可编辑计划，官方描述包括需求分析、技术方案和任务清单，再执行应用改动。应用可接入数据库、飞书能力和自动化任务，实际调用依应用配置。
- **过程与交付。** 用户可在开发态预览，在自动化配置中查看和调整定时规则，手动触发调试并检查结果。自动化启用后执行线上应用代码，需区分预览、调试和发布状态。
- **设计判断。** 与 Replit 的集成应用构建相似，妙搭把自然语言接到可发布的运行环境。国内样本提供一条具体补证：用户可以用文字起草定时规则，再在常规配置页核对它。容易表达的创作入口和稳定的运维界面，服务于一项工作的前后两个阶段。 [飞书妙搭官方功能与实操文档](https://www.feishu.cn/content/article/7592171136612306139)

![图 10｜飞书妙搭的自然语言与定时配置并置](<AI Native 研究图证/09-miaoda.png>)

**图 10｜从一句话到可核对的配置。** 左侧对话提出调整执行时间，右侧任务详情中显示对应的触发规则，并有调试、日志等入口。图证支持语言生成与表单式管理并存，规则能否按预期运行还需结合调试记录判断。 [飞书妙搭官方示例](https://www.feishu.cn/content/article/7592171136612306139)

### B.11 百度文心快码 Comate（中国大陆）· 把 Agent 改过什么带回编辑器

- **定位与入口。** 开发者在 IDE 里交代编码任务，以工程作为工作上下文。不同智能体的工具与角色范围可按文档配置。
- **理解与执行。** Comate 提供面向规划、编码和测试等阶段的智能体，开发者可按阶段切换，智能体的工具范围随角色变化。官方发布还描述了插件、MCP、技能和子智能体的扩展入口，以及个人级或项目级的生效范围。
- **过程与交付。** Agent 变更可集中查看，也可以打开对应代码文件看内联差异并决定保留或撤销。交付物是可继续编辑和审阅的工程改动。
- **设计判断。** 与 Cursor 相比，两者共有“差异是审阅对象”的原则。这里对照的是 Comate 的 IDE 内聚合与局部审阅，以及 Cursor 云端任务与 PR 的交接，并非完整功能对比。前者适合当前作者快速定位与收敛，后者为把变更交给其他仓库成员审查提供现成入口。 [Comate 官方智能体说明](https://comate.baidu.com/docs/IDE%E5%8A%9F%E8%83%BD/%E6%99%BA%E8%83%BD%E4%BD%93/Agents/) · [百度开发者中心，2026](https://developer.baidu.com/article/detail.html?id=8412276)

![图 11｜文心快码 Comate 的代码差异视图](<AI Native 研究图证/10-comate.jpg>)

**图 11｜生成结果回到熟悉的代码审阅对象。** 官方界面里，Comate Changes 标签页并排显示修改前后的内容。图证支持对比差异的可见性。如何保留或撤销见同篇文档。 [百度开发者中心](https://developer.baidu.com/article/detail.html?id=8412276)

### B.12 飞致云 DataEase SQLBot（中国大陆）· 生成式问数进入可维护的看板

- **定位与入口。** 用户以自然语言问数，基于已接入的数据进行查询。官方资料另展示把问数嵌入 DataEase 的使用方式。
- **理解与执行。** 产品将自然语言转化为数据库查询，并对结果生成图表。数据源、范围和业务语义配置影响结果，公开资料未给出所有模式下的内部选表或规划过程。
- **过程与交付。** 用户获取查询结果和图表。仪表板文档明确支持把智能问数生成的图表继续整理，与文本等组件组合成可编辑的看板。
- **设计判断。** 与 Genie 相似，一次性探索结果可以转成稳定的展示资产。看板侧应明确数据口径、过滤与刷新规则，让其他查看者有足够上下文复核。这个结论来自具体产品机制。两者的数据治理或答案准确性仍需分别评估。 [SQLBot 官方仓库](https://github.com/dataease/SQLBot) · [SQLBot 智能问数](https://www.dataease.cn/sqlbot/v1/user_manual/smart_question_description.html) · [仪表板](https://www.dataease.cn/sqlbot/v1/user_manual/dashboard_description/) · [DataEase 嵌入示例](https://dataease.cn/blog/post-837dab0a-d140-48ea-a57c-38ac0b6095b9.html)

### 三条任务旅程（Task walkthroughs）

以下走查依据官方文档与演示复原。每条使用同一尺度：目标由谁设定、谁选择执行方式、什么状态能被人看到，以及如何验收或继续。传统对照是典型手工路径，用于识别被转移的工作。建议中的产品行为单独标注。

#### A. Figma Make｜把原型里的一个元素改到位

| 阶段 | 用户与系统各做什么 | 界面如何交接 |
| --- | --- | --- |
| 发起 | 设计师在预览里选中需要修改的元素。新 Make 文件可用属性面板改色彩、间距等，也可以画标注并描述目标 | 选区提供明确对象，属性值或标注附着到该对象 |
| 提交 | 修改先出现在待提交区域。设计师点击 Apply 后，Agent 将修改应用到 Make 文件 | 待提交状态提供一个核对范围的机会。用户决定何时应用 |
| 验收 | 设计师回到预览，检查结果及受影响的交互状态。发布另有控制 | 交付是修改后的可操作原型。预览与上线有各自的决策点 |
| 偏差 | 旧 Make 文件的操作方式可能不同，可用属性也随元素类型与生成方式变化。**设计建议：** 若修改影响了邻近元素，让用户能标明只重做当前选区，并展示受影响范围 | 将“选择对象”“提交修改”“结果验收”做成三个明确动作 |

手工对照下，设计师通常直接操作图层或修改实现。这个案例保留直接选取的精度，把如何实现变更部分委托给 Agent。图 5 证明提示和预览并置。Apply、待提交状态和版本差异以编辑文档为依据。 [编辑 Figma Make 文件](https://help.figma.com/hc/en-us/articles/42009840449175-Edit-a-Figma-Make-file) · [发布控制](https://help.figma.com/hc/en-us/articles/31304586129559-Publish-update-or-unpublish-a-Figma-Make-file)

#### B. Notion Custom Agents｜让指定渠道的问题进入后台处理

| 阶段 | 用户与系统各做什么 | 界面如何交接 |
| --- | --- | --- |
| 配置 | 维护者设定职责、数据范围和触发条件。官方示例 “CX Answer Wizard” 搜索帮助中心或内部知识，可配置 Slack 指定频道的消息事件 | 图 6 把触发来源与频道范围变成可审阅的设置 |
| 运行 | 已启用的触发事件启动任务。Agent 在自身获授资源内按指令查找和处理，实际输出位置取决于配置 | 团队预先批准的是一类运行及其资源范围。单次运行形成独立记录 |
| 验收 | 有权限的维护者在 Activity 检查触发、已执行动作和错误。官方示例可筛选成功与失败 | 图 7 说明维护者可以从任务结果回到运行活动，而无需一直盯着对话 |
| 偏差 | 官方指南建议在测试发现异常时通过对话排查，或通过版本历史回退 Agent 配置。**设计建议：** 单独核对已经写入或发出的结果，给外部动作设计补偿入口 | 配置版本和业务副作用属于两个对象，应分别呈现 |

手工对照下，团队成员需要持续查看渠道并组织资料。后台服务把这部分负担转化为配置、例外处理和复核。该做法能否真正降低负担，需要计入维护工时及结果纠偏。图 6 与图 7 是官方配置例图，未记录同一生产事件从触发到成功的完整过程。 [Notion 配置指南](https://www.notion.com/help/guides/build-your-first-custom-agent) · [权限与运行日志](https://www.notion.com/help/custom-agents)

#### C. Salesforce Agentforce｜查询订单状态并处理授权、例外与转接

| 阶段 | 用户与系统各做什么 | 界面如何交接 |
| --- | --- | --- |
| 发起 | 测试对话中，客户输入订单号并请求查状态。Agent 请求账号信息用于身份验证 | 客户在对话里补充具体缺项 |
| 执行 | 测试轨迹依次显示路由、客户核验、合规检查和订单查询等动作 | 业务动作记录在管理员调试面板，客户只需看到与本次问题相关的状态和请求 |
| 交付 | 测试对话返回该订单的状态等信息。此示例展示查询结果，未发生订单修改 | 用户收到可辨识的订单结果，运营人员有对应的测试执行轨迹 |
| 偏差 | Salesforce 服务教学把丢件列为可配置的转人工情形。动作可配置执行前确认。**设计建议：** 转接时让人工核对订单、已完成检查和待处理问题，避免用户重新陈述 | 转接规则与动作确认有官方文档。生产转接效果和数据可见范围随配置变化 |

手工对照下，坐席通常在 CRM 里完成核验和查询，再总结给客户。Agentforce 把面向客户的目标表达与后台业务执行分开。图 8 展示 Builder 的 Live Test 模式，可以核查本次执行步骤。生产可靠性、平均解决耗时和真实客户体验仍需现场数据。 [Salesforce 测试轨迹](https://developer.salesforce.com/blogs/2026/03/agent-script-decoded-how-to-debug-agent-script/) · [服务用例](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/explore-use-cases-for-agentforce-for-service) · [动作设置](https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html)

### 跨案例归纳

| 如果主要价值来自 | 建议优先设计 | 对应案例 |
| --- | --- | --- |
| 开放问题的搜索、取证和综合 | 可编辑计划、来源束、可读报告 | ChatGPT Deep research |
| 对复杂产物的反复修改 | 产物工作区、局部选择、预览与版本 | Claude Artifacts、Figma Make |
| 实施可独立审阅的技术变更 | 任务队列、仓库上下文、差异与验证反馈 | Cursor |
| 快速得到能运行并持续编辑的项目 | 运行预览、检查点、可见发布状态 | Replit |
| 对业务数据提出临时问题 | 口径提示、SQL 与图表共存、反馈复核 | Genie |
| 稳定地处理重复或面向客户的工作 | 触发器、细粒度权限、运行历史、升级条件 | Notion、Agentforce |

可用同一组问题检查差异：**用户下次打开产品时，最先需要找到的是一份产物、一次运行、一项待办判断，还是一条业务记录？** 答案会直接影响首页、导航、通知和结果页的结构。

### 国内外同类任务对照

| 同类任务 | 对照样本及可见差异 | 共同机制与设计取舍 |
| --- | --- | --- |
| 委托一项跨步骤的知识工作 | 钉钉悟空的示例从预算和目标澄清进入任务步骤，并能关联本机或钉钉文件。ChatGPT Deep research 强化来源范围、计划和带引文的报告 | 两者都把对话扩展为有状态的任务。资料可信度是研究工作的主要控制点，访问与写入边界是操作型工作的重要控制点 |
| 生成一个团队可以使用的应用 | 飞书妙搭让自然语言生成的定时规则进入详情、调试和日志。Replit 可从项目运行结果和检查点继续迭代 | 构建、发布和运行要各有可见状态。以应用是否跑通、能否恢复、谁有上线权限验收生成体验 |
| 审阅代理产生的代码 | 文心快码把改动汇回 IDE 差异，Cursor Cloud Agents 在云端任务中衔接审阅和 PR | 个体纠错适合靠近代码对象，团队交付适合接已有的审查流程。一个产品可以同时保留这两类界面 |
| 把临时探索交给团队复用 | SQLBot 支持将问数生成的图表整理进看板，Genie 支持把结果可视化保存进仪表盘 | 临时生成降低探索成本，固定页面支持反复查看与对照。保存时要明确口径、数据更新和共享范围 |

**样本带来的共同结论**是意图驱动有两个不同的生命周期：一次运行从目标走到结果，组织里的产物则可能继续被维护、复用和审批。判断页面是否有价值，要看它在承接临时执行还是在维护长期对象。钉钉和飞书样本也提示，跨应用能力应按具体组织的技术生态和治理条件设计。在部署前，应按角色确认群消息、文档、数据库、审批和外部渠道各由谁授权，用户能否在发生错误时追踪和纠正。以上差异由任务定位和所接生态解释，现有样本无法区分地区文化的独立影响。

### 关键判断如何核验

截图用于核验画面中可见的交互与对象，官方文档用于核验可配置能力。单张演示图的适用范围限于所示界面和场景。跨产品判断还需看任务成功率、返工成本等实测数据，本研究未对这些指标做对照实验。

| 报告判断 | 可复核证据 | 证据边界 |
| --- | --- | --- |
| 目标委托需要让用户控制范围 | 图 3 可看到指定网站及全网开关。发布记录明确描述了执行前改计划、执行中调整方向。 [OpenAI 2026 年 2 月发布记录](https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes) | 证明产品提供这些控制点。研究准确率需另测。 |
| 自然语言和直接操作可在一个工作区共存 | 图 5 可看到提示与预览并置。Figma 文档说明可以点选元素进行修改，Claude 文档说明可以选中文档文字进行局部修改。 [Figma Make 编辑文档](https://help.figma.com/hc/en-us/articles/42009840449175-Edit-a-Figma-Make-file) · [Claude Artifacts 编辑文档](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) | 证明两种交互可以衔接。是否更快取决于任务，需对照测试。 |
| 专业领域沿用已有的审阅与交付对象 | 图 4 显示差异和 PR 入口。Replit 的产品文档则记录用运行环境和检查点迭代项目。 [Cursor 发布](https://cursor.com/blog/agent-web) · [Replit Agent 文档](https://docs.replit.com/features/agent/overview) | 证明两种交付路径，无法从一次演示推知实现能否合并或上线。 |
| 周期性任务需要配置与运行记录 | 图 6 与图 7 对照，显示触发设置和单次执行记录是两个交互对象。 [Notion 官方配置指南](https://www.notion.com/help/guides/build-your-first-custom-agent) | 展示配置和观察路径。按时执行、重试和记录覆盖率需独立验证。 |
| 动态输出可以同时支持探索、复核和复用 | 图 1 显示结果表、代码入口及自动图表。文档说明可以把图表保存进仪表盘。 [Genie 回应与复核](https://docs.databricks.com/aws/en/genie-agents/talk-to-genie#review-a-response) · [Genie 可信资产说明](https://docs.databricks.com/aws/en/genie-agents/concepts) | 证明生成结果可以进入稳定容器。后续复用是否可靠仍取决于口径、权限和查询状态。 |
| 面向客户的简单对话背后可能是分步执行 | 图 8 展示一次测试查询的轨迹。Agent Script 文档记录可逐动作配置确认。 [Salesforce 调试示例](https://developer.salesforce.com/blogs/2026/03/agent-script-decoded-how-to-debug-agent-script/) · [动作配置](https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html) | 图证来自测试环境。是否启用确认及其执行效果取决于配置与验证。 |

## 附录 C · 产品形态对照与底层能力

| 维度 | 功能驱动的常见形态 | 以任务为单位的形态 | 仍适合固定界面的部分 |
| --- | --- | --- | --- |
| 产品入口 | 菜单、搜索、一组功能按钮 | 开放指令、选区就地发起、模板、事件触发 | 高频入口、快捷键和对象查找 |
| 信息架构 | 按功能、资源类型和组织层级排列 | 按项目、运行、待确认、产物组织工作 | 主数据、团队目录和跨任务检索 |
| 交互方式 | 点击、表单、拖拽 | 语言结合附件、截图、选区和结构化选项 | 精确数值、批量选择、直接操控 |
| 任务流程 | 用户逐步决定路径 | 系统从约束出发执行，随结果分支，必要时回问 | 固定合规顺序、重复且明确的流程 |
| 能力组织 | 每个模块有固定功能集 | 通过规则与模型按需调用检索、计算、编辑等服务 | 权限、校验、记录等确定性能力 |
| 信息呈现 | 页面、表格和仪表盘预定义 | 任务阶段决定展示计划、证据、图表、差异或交付物 | 跨期指标、共享视图、统一审阅控件 |
| 用户角色 | 逐步操作者 | 指定目标、处理中间歧义、审阅结果，必要时接管 | 专业判断、实时操控、责任承诺 |
| 控制机制 | 表单校验、保存和撤销 | 分阶段授权、范围预览、暂停、版本和操作记录 | 角色配置、审计台、外部动作确认 |
| 结果交付 | 操作成功提示或界面状态改变 | 可复用文件、可审阅 PR、业务记录和验证回执 | 稳定地址、历史查询、版本对照 |

### 哪些页面会留下，哪些界面会按任务生成

长期存在的数据、稳定的团队权限、共享链接、历史版本和反复比较的指标需要持久地址。适合动态变化的是**针对这一轮任务的工作视图**：查原因时给时间序列与明细，决定时给候选项和比较，提交时给变更差异和确认。通用产品可以只保留工作区、任务收件箱、历史和权限等少数稳定入口，任务内部视图按运行生成。完全消除固定页面仍是推测，因为共享、无障碍、批量操作和主动发现要求跨会话的一致性。

Generative UI 可划分为三个层次，区分依据是系统决定了什么：

| 层次 | 运行时如何决定界面 | 证据与边界 |
| --- | --- | --- |
| 选择组件 | 系统或工具根据结果选用作者预先设计的表格、卡片或表单并填值 | ChatGPT 应用可随工具结果显示开发者提供的交互组件，组件仍由开发者实现。 [OpenAI Apps SDK 发布](https://openai.com/index/introducing-apps-in-chatgpt/) |
| 按结果生成视图 | 系统用查询结果和数据类型决定如何呈现特定内容，容器可保持稳定 | **已观察。** Genie 在固定结果界面中同时呈现结果表、查询入口和可视化，图表可保存进仪表盘。按用户角色实时组装通用界面属于待验证的设计方向。 [Databricks Genie 用户文档](https://docs.databricks.com/aws/en/genie-agents/talk-to-genie#review-a-response) |
| 合成交互控件 | 依据当前编辑意图生成可持续操作的控件，控件绑定具体数据和状态 | DynaVis 在图表编辑中按请求合成控件，并用 24 人研究评估。属于研究原型，外推到通用工作台需要更多证据。 [DynaVis，CHI 2024](https://www.microsoft.com/en-us/research/publication/dynavis-dynamically-synthesized-ui-widgets-for-visualization-editing/) |

生成**产品自身的界面**和生成**作为交付物的界面**需要不同的质量保证。Figma Make 生成的是待测试和发布的原型。产品自身的确认、权限、撤销和错误状态更适合使用稳定组件。设计落地时可让模型提交受约束的界面描述，由前端验证并渲染，校验失败可回到稳定的列表或表单。运行记录需要保存视图所对应的数据和产物版本。

### 底层能力怎样支持任务闭环

| 分层 | 关键能力 | 用户因此得到什么 |
| --- | --- | --- |
| 产品交互层 | 多模态交互、意图澄清、Generative UI、Human-in-the-loop | 能通过自然语言、选区或附件表达范围，查看计划和中间产物，在关键时刻确认或调整 |
| 智能体与编排层 | 意图理解、Context Engineering、Task Planning、Agent Orchestration、Tool Calling | 系统基于上下文和规则选工具，判断下一步，在执行反馈后继续、回问或结束 |
| 基础设施层 | RAG／知识检索、身份授权、数据与工具服务、记忆与持久状态、执行和审计记录 | 数据有来源，动作有权限，运行可续接，交付与操作可复核 |

分层表达主要职责，多项能力会跨层协作。**RAG** 提供与当前问题相关且有权限访问的知识，**记忆** 记录经允许跨时使用的偏好或任务摘要，**运行状态** 则准确记录本轮已经做到哪一步。一次会话里的临时要求不宜直接变成长期偏好，持久记忆需要能查看和删除。上下文构建负责把当前对象、检索证据、记忆和工具返回按相关度、时效、权限组装到当前阶段。 [Anthropic《Effective context engineering for AI agents》](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

```mermaid
flowchart LR
    A["目标、选区或触发事件"] --> B["任务约定与范围"]
    B --> C["选取来源、拟定可执行步骤"]
    C --> D["按权限执行查询或草稿动作"]
    D --> E["验证结果并记录变更"]
    E -->|缺口或错误| C
    E -->|需用户判断| F["澄清、接管或确认具体变更"]
    F -->|修改范围| B
    F -->|确认动作后执行| D
    E -->|达到验收标准| G["交付产物、证据和回执"]
    G --> H["保存版本与反馈"]
```

模型适合处理含糊表达、提出路径和综合证据。权限、金额限制、审批状态、执行时限和重试去重适合用确定性规则。工具负责读取、计算与写入，并报告实际结果。人负责处理不可推断的价值判断和有影响的承诺。前台应显示**可以据此行动的状态**，如使用了哪些数据、卡在哪里、哪些动作已生效、下一步需要谁处理。 [Anthropic《Building effective agents》](https://www.anthropic.com/engineering/building-effective-agents) · [Salesforce Agent Script 动作文档](https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html)

## 附录 D · 趋势、反例与设计评估

下表将已出现的实践与未来判断分开。推测指产品机会，尚不足以判断行业普及程度和时间表。

| 趋势与判断 | 为什么发生 | 已有实践或研究 | 对设计意味着什么 | 主要限制 |
| --- | --- | --- | --- | --- |
| **已观察实践** · 功能导航旁出现多种意图入口 | 用户知道要解决的问题，常不知道工具的具体路径 | ChatGPT 从问题发起研究，Figma Make 允许结合现有设计和选择表达需求 | 支持开放提问、对象就地操作、模板和事件，保留高频快捷路径 | 开放输入难以提示系统能力，语音或文字不适合某些精确任务 |
| **已观察／研究原型** · 固定容器承载动态界面 | 研究、对比、审阅和执行需要不同的呈现方式 | ChatGPT 应用组件、Genie 自动图表、SQLBot 问数图表、DynaVis 研究原型 | 保持交互语义稳定，让任务状态决定组件、证据和动作 | 无障碍、可复现、跨设备适配和生成质量需要验证 |
| **已观察实践** · 从单轮会话转向后台任务和持续服务 | 长任务跨越用户在线时间，重复工作可由日程或事件触发 | Cursor 后台代理，Notion 定时与事件触发，飞书妙搭自动化，ChatGPT Workspace agents | 用任务收件箱、状态、摘要和更新规则替代反复询问进度 | 恢复、并发、重复执行、通知负担与责任归属 |
| **已观察实践** · 从单个执行者走向可验证的并行协作 | 一些搜索路径可独立推进，并行能覆盖更多信息 | Claude Research 主代理与并行子代理 | 先判断任务是否真正可拆，再展示子任务覆盖范围和证据合并结果 | 成本、共享上下文和交叉依赖。Anthropic 披露其多代理研究系统较普通聊天消耗更多 token，数字依赖该团队场景 |
| **已观察实践** · 人工工作向监督、判断和接管集中 | 步骤可委托，授权和业务承诺仍需负责 | Deep research 可中断，钉钉悟空展示暂停入口与敏感操作再次确认，Agentforce 可配置升级 | 在可纠正的时间点展示可核查证据，允许选择局部重试、接管、撤销适用动作 | 审批疲劳、自动化偏误、外部动作无法完全撤销 |
| **已观察实践** · 信息消费扩展到可验收交付 | 文档、代码和业务对象能直接承接下一步工作 | Claude Artifacts、Cursor PR、Figma Make 发布 | 预先定义交付物、验收标准、版本和存放位置 | 成品外观可能掩盖事实、测试或权限缺口 |
| **已观察实践** · 固定流程内出现动态任务编排 | 开放需求需要解释，业务约束需要稳定执行 | Agentforce 可配置受控动作，Anthropic 描述固定流程与自主循环的组合模式 | 模型选择路径、规则校验与执行关键约束，保留人工升级入口 | 上游歧义会沿步骤放大，结果评估与失败恢复有成本 |
| **已观察实践** · 产品内功能扩展到跨应用执行 | 同一项工作常跨来源、处理环境和交付渠道 | ChatGPT Workspace agents、Notion 连接应用 | 让每个动作的执行身份、来源权限和结果可见范围都可核查 | 权限传递、数据泄露、外部状态冲突、集成维护和失败归因 |

相关产品证据及研究见 [OpenAI Workspace agents](https://openai.com/index/introducing-workspace-agents-in-chatgpt/) · [Notion Custom Agents](https://www.notion.com/help/custom-agents) · [Anthropic 多智能体研究系统](https://www.anthropic.com/research/multi-agent-research-system) · [DynaVis](https://www.microsoft.com/en-us/research/publication/dynavis-dynamically-synthesized-ui-widgets-for-visualization-editing/)。其余案例证据见附录 B。

**推测。** 一部分产品会发展成任务执行平台，特别是重复任务密集、连接能力充分、交付标准明确的团队环境。可以用四个门槛识别这类产品。任务有独立生命周期，工具、数据与权限可编排，有指定角色处理异常与交接，系统可以提供交付证据。相当多的专业软件更可能成为这些平台的工作台或执行端，也可以同时拥有自己的任务层。知识、设计和工程对象的长期维护仍依赖各自的结构、规则和历史。

### 哪些观察会改变预测

| 待验证预测 | 最低验证方式 | 反例或反证 |
| --- | --- | --- |
| 按任务生成的视图适合临时探索，稳定页面更适合日常协作 | 用同一数据集比较“一次性排查”和“隔天交接复核”，记录首次得到可用结果与再次找到相同依据的时间 | 动态视图在重复定位、共享或复核时持续增加成本，就应在该场景保留固定入口和可复用视图 |
| 后台执行适合规律性工作 | 以任务为单位比较单位时间内验收成功的结果，并计入维护、复核和异常处理工时 | 异常比例或复核成本持续吃掉节省的操作时间，就应缩小授权范围或回到固定工作流 |
| 独立并行的代理有望帮助开放研究 | 在相同任务、时间和预算约束下，比较单执行者与并行执行的有效证据覆盖、重复率和矛盾解决成本 | 子任务高度依赖同一上下文，或聚合错误抵消覆盖收益时，顺序执行更合适 |

### 对产品与交互设计的启发

### 按任务选择交互形态

| 任务特征 | 合适的主界面 | 典型例子 |
| --- | --- | --- |
| 开放目标，范围需要协商 | 对话与可编辑计划，完成后进入产物视图 | 研究市场机会 |
| 明确对象，频繁迭代 | 编辑器或画布内的选区操作，搭配自然语言 | 微调一个交互原型 |
| 固定口径，高频精确操作 | 稳定导航、表单、快捷键或批处理 | 填写校验字段、处理同类记录 |
| 长任务，过程需干预 | 后台工作队列、阶段状态和待确认卡 | 为现有项目交付可审阅变更 |
| 周期或事件明确，容许自动运行 | 配置页、运行记录和异常收件箱 | 每周反馈归类 |
| 行动影响大或需承担责任 | 有数据出处、差异和授权状态的审批界面 | 发给外部、改客户记录 |

### 决定何时由 AI 自主行动

按四个因素评估每一步：**目标是否明确、动作影响范围、结果可否逆转、系统能否独立验证。** 自主授权应具体到资源与动作。风险上升时可拆成“先准备、再提交”。

- **直接执行。** 定义明确、仅使用已授权来源、低影响且可验证的动作。如运行只读聚合并生成草稿。状态提示可说明选用了哪个范围和口径。
- **按假设执行，并提供更正入口。** 歧义不会造成昂贵返工时，展示所采用的默认值，让用户快速改动。地区、日期或口径一旦改变，应标记哪些结果需要重新计算。
- **先澄清或请用户选择。** 对象、标准或受众有多个合理解释，且错误选择会让后续工作无效。提问应指向具体分歧，并尽可能提供可比较的选项。
- **执行前确认或转人工。** 涉及外部发布、财务承诺、合并、删除、客户权益或数据权限时，展示对象、当前状态、拟变更和预期影响。若规则要求专门权限，人工同意需与身份授权同时满足。
- **执行中暂停或接管。** 提供当前阶段、已完成步骤和副作用。停止按钮应说明阻止了哪些后续行为，已生效动作是否具备撤销或补偿路径。

### 把控制权变成交互规格

| 用户需要做出的判断 | 界面至少提供 | 原型测试问题 |
| --- | --- | --- |
| “它理解了什么？” | 可改的作用对象、范围、假设、交付标准 | 用户能在执行前发现系统选错了对象吗？ |
| “它现在有权做什么？” | 执行身份、读写权限、下一动作、受影响对象 | 用户能说清按下确认后谁会看到什么、什么会改变吗？ |
| “这样处理可以吗？” | 变更预览、关键证据和可比较选项 | 当 AI 给出自信但错误的建议时，用户能识别并拒绝吗？ |
| “出了问题，如何继续？” | 当前运行状态、已生效动作、下一负责人及可恢复位置 | 用户能在部分成功后继续工作，并避免重复提交吗？ |

有确认按钮只能证明系统提供了确认机会。有效监督要看用户能否发现错误、理解后果并采取替代动作。一项 199 人实验发现，主动促使用户检查的交互可降低对错误 AI 建议的过度依赖，也有更差的主观评价等成本。这个结果支持按风险选取检查方式，具体产品仍需在真实时限下验证。 [Buçinca 等，CSCW 2021](https://doi.org/10.1145/3449287) · [Amershi 等，CHI 2019](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)

面向不同市场，优先测试会改变执行结果的表达，例如“上周”“一万”“本地客户”和多语言混写的产品名。让日期区间、时区、币种和对象可以在提交前核对。动态组件上线前应做键盘、屏幕阅读器和窄屏测试，尤其是任务状态更新、暂停后焦点回归、错误提示及确认流程。W3C 对状态消息的可程序化识别和焦点顺序给出可直接检查的标准。 [WCAG 2.2 状态消息](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) · [WCAG 2.2 焦点顺序](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html)

### 先做一个可以对照评估的闭环

1. **选任务和基线。** 从重复出现的完整任务切入，记录现有完成时间、所需工具、用户介入次数、失败与返工类型。优先选择结果可复核、具备清晰数据范围的任务。
2. **先做只读到草稿。** 加上对象选择、证据、任务状态和可继续编辑的产物。以同一批真实任务对照人工流程，记录从输入到首个可用结果的时间及人工修订成本。
3. **少量开放执行。** 先接一项可逆或具备人工确认的写操作，演练权限不足、来源冲突、执行超时、部分成功、重复触发、用户改意图等场景。
4. **扩大范围前检查质量。** 并列比较人工流程、AI 草稿加审阅和受控委托。使用相同任务及评分标准，覆盖熟手、新手与触发异常的场景。以下三类指标需同时看，避免某一路径只在平均速度上领先。

| 指标 | 建议量法 |
| --- | --- |
| 质量与控制 | 验收通过率以满足预设交付标准的任务数除以已发起任务数。另记约束违反及错误外部动作的次数，按影响分级。 |
| 用户的全部投入 | 从受理到达到验收标准，累计输入、澄清、等待期间必须留守的时间、审阅、返工和维护。与日历上的总交付时间分开报告。 |
| 失败可恢复性 | 在权限不足、数据缺失和部分写入等场景记录接管成功率、定位失败原因的时间、恢复后的重复动作和结果缺失。 |

部署前先规定哪些错误必须拦截，再根据业务基线约定可接受的质量、速度和介入成本。速度提早改善也要检查是否把工作转移给下游验收者。

## 参考资料与来源链接

### 标题中的两个概念

- IBM · [What Is AI Native?](https://www.ibm.com/think/topics/ai-native)
- Jakob Nielsen · [AI: First New UI Paradigm in 60 Years，2023](https://www.nngroup.com/articles/ai-paradigm/)

### 产品原始资料

- OpenAI · [Deep research 帮助中心](https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt) · [ChatGPT agent 发布记录，2025](https://openai.com/index/introducing-chatgpt-agent/) · [Workspace agents，2026](https://openai.com/index/introducing-workspace-agents-in-chatgpt/) · [Apps SDK 发布，2025](https://openai.com/index/introducing-apps-in-chatgpt/)
- Anthropic · [Claude Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) · [分享 Artifacts](https://support.claude.com/en/articles/9547008-share-artifacts)
- Cursor · [Web 与移动端后台 Agent，2025](https://cursor.com/blog/agent-web) · [Cloud Agents](https://cursor.com/blog/cloud-agents)
- Replit · [Agent 产品文档](https://docs.replit.com/features/agent/overview)
- Figma · [Figma Make 发布，2025](https://www.figma.com/blog/introducing-figma-make/) · [编辑体验](https://help.figma.com/hc/en-us/articles/42009840449175-Edit-a-Figma-Make-file) · [发布体验](https://help.figma.com/hc/en-us/articles/31304586129559-Publish-update-or-unpublish-a-Figma-Make-file)
- Notion · [Custom Agents 发布，2026](https://www.notion.com/blog/introducing-custom-agents) · [使用文档](https://www.notion.com/help/custom-agents) · [分享与权限](https://www.notion.com/help/custom-agents-sharing-and-permissions)
- Databricks · [Genie Agent 概念和术语](https://docs.databricks.com/aws/en/genie-agents/concepts) · [业务用户使用文档](https://docs.databricks.com/aws/en/genie-agents/talk-to-genie)
- Salesforce · [Agentforce for Service 示例](https://trailhead.salesforce.com/content/learn/modules/agentforce-service-agent-quick-look/explore-use-cases-for-agentforce-for-service) · [Agent Script 动作文档](https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html)

### 中国大陆产品原始资料

- 钉钉 · [悟空新任务](https://wukong.dingtalk.com/docs/core-features/new-tasks/) · [隐私与安全](https://wukong.dingtalk.com/docs/quick-start/privacy-and-security/)
- 飞书 · [妙搭功能与实操文档](https://www.feishu.cn/content/article/7592171136612306139) · [妙搭灵感探索与插件中心发布](https://www.feishu.cn/content/article/7597741503372512473)
- 百度 · [文心快码 Comate 官方智能体](https://comate.baidu.com/docs/IDE%E5%8A%9F%E8%83%BD/%E6%99%BA%E8%83%BD%E4%BD%93/Agents/) · [变更可视化发布，2026](https://developer.baidu.com/article/detail.html?id=8412276)
- 飞致云 · [SQLBot 智能问数](https://www.dataease.cn/sqlbot/v1/user_manual/smart_question_description.html) · [SQLBot 仪表板](https://www.dataease.cn/sqlbot/v1/user_manual/dashboard_description/) · [DataEase 嵌入实例](https://dataease.cn/blog/post-837dab0a-d140-48ea-a57c-38ac0b6095b9.html)

### 设计研究与工程披露

- Horvitz · [Principles of Mixed-Initiative User Interfaces，CHI 1999](https://www.microsoft.com/en-us/research/publication/principles-mixed-initiative-user-interfaces/)
- Buçinca、Malaya 与 Gajos · [To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI，CSCW 2021](https://doi.org/10.1145/3449287)
- W3C · [WCAG 2.2 状态消息](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) · [焦点顺序](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html)

- Amershi 等 · [Guidelines for Human-AI Interaction，CHI 2019](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)
- Vaithilingam 等 · [DynaVis: Dynamically Synthesized UI Widgets for Visualization Editing，CHI 2024](https://www.microsoft.com/en-us/research/publication/dynavis-dynamically-synthesized-ui-widgets-for-visualization-editing/)
- Anthropic · [Building effective agents，2024](https://www.anthropic.com/engineering/building-effective-agents) · [Effective context engineering for AI agents，2025](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [How we built our multi-agent research system，2025](https://www.anthropic.com/research/multi-agent-research-system)

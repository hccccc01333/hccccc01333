<p align="center"><img src=".github/readme/hero.svg" alt="Rainfun: Build it. Measure it. Verify it." width="100%"></p>

# Rainfun

**AI Agent Developer · Data Scientist · Independent Builder**

应用统计硕士在读，关注 Agent 工程、数据生命周期、统计评测与独立产品研发。从数据生产、任务执行到结果验证，构建可运行、可追踪、可复现的系统。

| 代表项目 | 可以直接检查什么 |
| --- | --- |
| **[dsh-eval](https://github.com/hccccc01333/dsh-eval#readme)** · Agent 评测 | 同一批任务的配对比较，沿报告回查单题和运行日志。 |
| **[SkillProof](https://github.com/hccccc01333/skillproof#readme)** · 浏览器任务验证 | 比较操作回放和技能执行；在自建测试应用里复现报告。 |
| **[AgentData Factory](https://github.com/hccccc01333/agent-data-factory)** · Agent 数据基础设施 | 查看执行环境、轨迹溯源与可验证数据生产流程。 |
| **[AMLL](https://github.com/hccccc01333/agent-memory-lifecycle-lab)** · Agent 记忆工程 | 查看记忆写入、检索、冲突与遗忘的生命周期设计。 |
| **[王者荣耀赛训工具](https://hccccc01333.github.io/kpl-scrim-lab-site/)** · 独立产品 | 查看商业版产品与使用指南。 |
| **[dsh-excel-chat](https://github.com/hccccc01333/dsh-excel-chat#readme)** · Excel Agent | 查看公式修改前后差异和自动核验结果。 |

[个人网站](https://hccccc01333.github.io/) · [X @Rainfun_ch](https://x.com/Rainfun_ch) · [Kaggle](https://www.kaggle.com/afterrain42) · [全部仓库](https://github.com/hccccc01333?tab=repositories) · [Email](mailto:rainfun446@gmail.com)

---

## Overview / 研究与开发版图

**Current focus · 2026.12** — Agent 数据工程、长期记忆、真实任务评测、DeepSeek Harness 插件与赛训产品。

我的主要方向不是某一种模型或框架，而是 **把统计分析、机器学习、Agent 工程和产品开发连接起来**。不同领域解决不同问题，但都遵循同一套思路：**定义问题 → 构建基线 → 实现方案 → 验证结果 → 迭代改进**。

| 领域 | 在解决什么问题 | |
| :-- | :-- | :-- |
| **01 · AI Agents & Applications** | 让 AI 在真实业务场景中完成多步任务 | [项目 ↓](#agent-apps) |
| **02 · AI Evaluation & Reliability** | 判断 Agent 的输出是否正确、稳定、可复现 | [项目 ↓](#agent-eval) |
| **03 · Data Science & Statistics** | 用统计、实验和机器学习把数据变成可信结论 | [项目 ↓](#data-science) |
| **04 · Game Data Research & Products** | 开展游戏数据研究，研发商业化分析产品 | [项目 ↓](#esports) |
| **05 · Developer Tools & Open Source** | 改进 AI Coding、工具调用与开发者工作流 | [项目 ↓](#dev-tools) |
| **06 · Frontier AI Research** | 探索 Agent、评测与数据工程的前沿问题 | [项目 ↓](#frontier-ai) |

**Selected results:** Kaggle [ROGII Geology Prediction](https://github.com/hccccc01333/rogii-487th-place-solution) **487 / 6,125 (Top 8%)** · [AI Agent Security](https://github.com/hccccc01333/ai-agent-security-redteam) **Bronze Medal**

<br/>

<a id="agent-apps"></a>
## 01 / AI Agents & Applications
<sub>AGENT PRODUCTS · TOOL USE · WORKFLOWS</sub>

**让 Agent 真正做事，而不是只生成回答。** 我关心它如何理解任务、调用工具、管理状态，以及把结果交付给用户。

- **[dsh-excel-chat](https://github.com/hccccc01333/dsh-excel-chat)** — 自然语言驱动 Excel 操作；围绕 **执行 → 公式校验 → 自动修复 → 复验** 构建可追踪的工作流。
- **[taptap-hotspot-intel](https://github.com/hccccc01333/taptap-hotspot-intel)** — 游戏热点研究 Agent：多源信号采集、证据检索、事件整理与增长创意生成。
- **[TapTap Forecast Agent](https://github.com/hccccc01333/taptap-forecast-agent)** — 基于公开行为预测用户未来 30 天是否继续公开发布内容，生成风险分层与干预队列；不将不可见数据当作已知事实。
- **[AgentData Factory](https://github.com/hccccc01333/agent-data-factory)** — 面向 Agent 的数据生产、执行轨迹、质量控制与可验证反馈基础设施。
- **[Agent Memory Lifecycle Lab](https://github.com/hccccc01333/agent-memory-lifecycle-lab)** — 有状态 Agent 的记忆生命周期工程，覆盖写入策略、检索、冲突处理、遗忘与评测。

<br/>

<a id="agent-eval"></a>
## 02 / Evaluation & Reliability
<sub>BENCHMARKS · VERIFICATION · AGENT SAFETY</sub>

**Agent 的能力需要测量，不能只靠演示。** 我更关注成功率、失败归因、评测协议和不确定性的边界。

- **[dsh-eval](https://github.com/hccccc01333/dsh-eval)** — DeepSeek Harness 评测工具；支持运行轨迹、任务成功率、成本统计、配对实验与可靠性分析。
- **[session2bench](https://github.com/hccccc01333/session2bench)** — 将真实开发会话转化为 benchmark，研究需求抽取、可执行检查与可靠判分之间的产出漏斗。
- **[caliber](https://github.com/hccccc01333/caliber)** — Data Agent 的**指标口径评测集**；研究歧义、错误 Join、时间范围和数据缺失下是否会误答。
- **[skillproof](https://github.com/hccccc01333/skillproof)** — 将浏览器任务转化为可执行 Agent Skill，并为任务完成情况提供检查依据。
- **[AI Agent Security Red Team](https://github.com/hccccc01333/ai-agent-security-redteam)** — Kaggle 铜牌研究；记录多步工具调用安全实验、对照结果与复现流程。

<br/>

<a id="data-science"></a>
## 03 / Data Science & Statistics
<sub>STATISTICAL INFERENCE · MACHINE LEARNING · BUSINESS ANALYTICS</sub>

**先把问题、数据和指标定义清楚，再谈模型。** 关注 EDA、统计推断、实验设计、特征工程和结果解释。

- **[ROGII Wellbore Geology Prediction](https://github.com/hccccc01333/rogii-487th-place-solution)** — Kaggle **487 / 6,125（Top 8%）**；多源序列回归、缺失数据处理、特征与模型融合。
- **[SPSS Data Analysis Portfolio](https://github.com/hccccc01333/spss-data-analysis-portfolio)** — 游戏分析案例：玩家问卷、留存 A/B 实验、关卡异常与付费流失。
- **[Power BI Retail Analysis](https://github.com/hccccc01333/powerbi-retail-analysis)** — 零售经营指标体系和 BI 看板，分析销售、毛利、渠道、商品与目标达成。

<br/>

<a id="esports"></a>
## 04 / Esports Intelligence
<sub>KPL · MATCH ANALYTICS · DRAFT STRATEGY</sub>

**游戏数据研究与商业化产品研发。** 覆盖赛事数据采集、BP 建模、战队复盘与本地赛训工具，也探索游戏社区用户行为预测。

- **[王者荣耀赛训工具 · 商业版](https://hccccc01333.github.io/kpl-scrim-lab-site/)** — 独立研发的本地赛训产品，面向对局数据采集、选手与英雄分析、BP 和训练赛复盘。[产品仓库](https://github.com/hccccc01333/wzry-scrim-tool)。
- **[TapTap Forecast Agent](https://github.com/hccccc01333/taptap-forecast-agent)** — 使用公开行为数据研究用户未来 30 天的内容活跃倾向，输出风险分层与离线验证结果。
- **[KPL Research](https://github.com/hccccc01333/kpl-research)** — 从赛事数据采集到比赛预测、战队/选手比较、时间序列分析与复盘的研究项目。
- **[KPL Data Site](https://github.com/hccccc01333/KPLdata-site)** — 上述研究的交互展示端；[在线体验](https://hccccc01333.github.io/KPLdata-site/)。

**持续探索：** Ban/Pick 决策建模、序列决策、多步搜索和强化学习。研究中会刻意区分**模仿专家决策**与**提高真实胜率**这两类不同目标。

<br/>

<a id="dev-tools"></a>
## 05 / Developer Tools & Open Source
<sub>AI CODING · MCP · DEVELOPER EXPERIENCE</sub>

**把自己遇到的开发摩擦做成别人也能使用的工具。** 侧重可组合、可审计、可复现，而不是增加不必要的复杂度。

- **[MCP Router](https://github.com/hccccc01333/mcp-router)** — 对大量下游 MCP 工具做统一接入与按需检索，缓解工具数量与描述预算限制。
- **[Codex DeepSeek Mini-Router](https://github.com/hccccc01333/codex-deepseek-mini-router)** — 面向不同任务的模型提示与路由实验，附对照基线。
- **[Codex Bridge Toolkit](https://github.com/hccccc01333/codex-bridge-toolkit)** — 将网页端模型的规划与本地 Codex / OpenCode 执行连接起来。
- **[ContextRelay](https://github.com/hccccc01333/trae-context-relay)** — 基于 Git 和文件证据实现 AI Coding 跨会话状态交接与恢复。
- **[DSH Analytics](https://github.com/hccccc01333/dsh-analytics)** — DeepSeek Harness 的 Agent FinOps / token 用量分析插件：本地账本、时间感知定价与成本查询。
- **[DSH Report Card](https://github.com/hccccc01333/dsh-report-card)** — 为 DeepSeek Harness 增加交互式 HTML 报告渲染能力的功能分支。
- **[awesome-dsh-plugin](https://github.com/hccccc01333/awesome-dsh-plugin)** — DeepSeek Harness 插件生态整理与社区资源索引。

**生态索引（Fork）：** [DeepSeek Harness](https://github.com/hccccc01333/deepseek-harness) · [Awesome DeepSeek Harness](https://github.com/hccccc01333/awesome-deepseek-harness) · [Awesome Codex Plugins](https://github.com/hccccc01333/awesome-codex-plugins) · [Awesome Codex CLI](https://github.com/hccccc01333/awesome-codex-cli) · [Awesome Codex CLI (milisp)](https://github.com/hccccc01333/awesome-codex-cli-milisp) —— 均为上游项目的 Fork，用于跟进、同步与贡献，不代表原创项目。

---

## 06 / Open Learning & Research
<sub>MATHEMATICS · REPRODUCIBILITY · LEARNING RESOURCES</sub>

- **[张量几何中文教材](https://github.com/hccccc01333/tensor-geometry-cn)** — 围绕近期张量几何研究手稿整理的中文学习材料；目前为待审校草稿，非官方教材。[在线阅读](https://hccccc01333.github.io/tensor-geometry-cn/)。

---

### How I work

**Problem → Data → Baseline → Build → Evaluate → Improve**

我倾向于把**方法、代码、实验结果和已知限制**一起公开。失败实验也是研究结果；一个演示能跑通，并不等于它已经可靠。

欢迎通过相关仓库的 **Issues / Pull Requests** 交流具体问题、复现结果与改进建议。个人项目的维护节奏取决于研究与开发安排，不承诺所有仓库持续更新或提供长期技术支持。

<div align="center">
  <sub><a href="https://github.com/hccccc01333?tab=repositories">Explore all repositories</a> · <a href="https://github.com/hccccc01333/hccccc01333">Profile source</a> · <a href="mailto:rainfun446@gmail.com">Contact</a></sub>
</div>

<sub>[Project icon · SVG](.github/readme/icon.svg)</sub>

# Agent Skills by alastbing

从真实、反复跑通的工作流里蒸馏出的 Agent Skills，不是纸上谈兵。
Battle-tested Agent Skills distilled from real, repeated workflows — not written from theory.

**无需写代码**：把 Skill 装进你的 AI 智能体，用一句话说清要做什么，智能体读完 Skill 说明书自行执行——抓数、核对、告警、画图都由智能体完成，你不用写一行代码、不用跑脚本。
**No code required**: install a skill into your AI agent and say what you want in one sentence. The agent reads the skill manual and does the fetching, checking, alerting, and charting itself — you write no code and run no scripts.

## Skills 一览 / Skill list

| Skill | 功能 / What it does | 出处 / Born from |
|---|---|---|
| `mirror-consistency-check` | 镜像/迁移页面与源清单逐项核对，渲染层点验完才许报「一致」/ Verifies a mirrored or migrated page against a source inventory in the rendered output before anyone may claim "consistent" | 看板镜像与迁移的真实事故复盘 / Postmortems of real dashboard mirror and migration failures |
| `x-post-verification` | 病毒式帖子逐条拆 claim 核查，四档结论，查概念偷换、外链未披露与利益冲突 / Claim-by-claim verification of viral social posts with a four-grade verdict, concept-swap detection, undisclosed-link and conflict-of-interest audit | 多次热点帖核查：真引言被焊上喊单话术 / Repeated hot-post checks where a real quote was welded to a sales pitch |
| `cognitive-awakening` | 认知觉醒教练：急迫审计、信息审计、草台班子审计、断奶审计、身体审计，落到行动差清单 / Cognitive-awakening coach: urgency, information, stage, weaning and body audits ending in an action-gap list | 长期认知框架与决策复盘蒸馏 / Distilled from a long-running cognition framework and decision reviews |
| `wealth-freedom-coach` | 财富自由教练：自由月数、现金流第一、别归零、30 万坎、财富日九模块 / Wealth-freedom coach: freedom months, cashflow first, never go to zero, the 300k line, nine-module wealth day | Noah《How to master the game of money》框架 + 实跑财务规划 / Noah's "How to master the game of money" framework plus live financial planning |
| `personal-notes` | 个性化记录工具：智能体帮你生成并维护替代笔记类 APP 的私人记录系统，存转录+原图、标签、回忆 / Personal notes: your agent builds and runs a private recording tool replacing commercial notes apps — transcription plus originals, tags, recall | 长期实跑的私人记录系统 / A long-running private recording system in daily use |
| `dashboard-builder` | 可视化看板生成器：一句话生成带服务端持久化的看板，页签模块、状态徽章、渲染层点验、持续维护 / Visual dashboard generator: one sentence builds a persistent server-backed board — tabbed modules, status badge, render-level verification, ongoing maintenance | 数十块实跑看板的构建与维护经验 / Experience from building and maintaining dozens of live dashboards |
| `github-maintainer` | GitHub 全权维护：建仓、代码、双语文档、推送、Pages、Actions、维护日志，一句话全办 / GitHub maintainer: repos, code, bilingual docs, pushes, Pages, Actions, maintenance log — one sentence, all handled | 长期全权维护 GitHub 账号的实跑规则 / Rules from long-running full delegation of a GitHub account |
| `macro-data-watch` | 宏观数据监控：官方源抓取、预期对照、偏离阈值告警、时间线去重、图表关键节点标注 / Macro data monitoring: official-source fetching, expectation comparison, threshold alerts, timeline dedup, chart key-node annotation | 每日中美经济数据监控实跑 / Daily China–US economic data monitoring in production |
| `x-data-fetcher` | 获取 X 数据：免登录三级级联——fxtwitter 抓单帖、syndication 读长串/回复/引用/Article、浏览器兜底 / X data fetcher: login-free three-level cascade — fxtwitter for single posts, syndication for threads/replies/quotes/Articles, browser fallback | 高频 X 帖核查与入库实战 / High-frequency X post verification and filing in production |
| `agent-safety-guard` | 智能体安全守卫：六条长期安全规则——防提示词注入、安装前审查、保护记忆人格、保护敏感信息、高风险确认、异常即停 / Agent safety guard: six standing safety rules — prompt-injection defense, pre-install review, memory/persona protection, sensitive-data protection, high-risk confirmation, stop on anomaly | 长期实跑的安全规则蒸馏 / Distilled from long-running safety rules in daily use |

## 安装 / Install

```bash
npx skills add alastbing/agent-skills
```

或把任意 skill 文件夹复制到你智能体的 skills 目录。每个 skill 就是一份 `SKILL.md`，无代码、无依赖。
Or copy any skill folder into your agent's skills directory. Each skill is a single `SKILL.md` — no code, no dependencies.


## 上架渠道 / Listed on

- **skills.sh**（Vercel）：`npx skills add alastbing/agent-skills`，单装 `npx skills add alastbing/agent-skills --skill <name>` / Install all or one skill via the skills CLI.
- **能市 NengShi**：[alastbing.github.io/nengshi](https://alastbing.github.io/nengshi/) 精选目录收录，中文简介+安全评级 / Curated listing with Chinese intros and safety grades.
- **腾讯 SkillHub**：上架准备中 / Listing in preparation.
- **魔搭 ModelScope Skills 中心**：上架准备中 / Listing in preparation.

## 仓库结构 / Layout

```
agent-skills/
├── README.md                        # 本说明 / This readme
└── skills/                          # 技能目录 / Skills
    ├── mirror-consistency-check/    # 镜像一致性核对 / Mirror consistency check
    │   └── SKILL.md
    ├── x-post-verification/         # X 帖核查 / X post verification
    │   └── SKILL.md
    ├── cognitive-awakening/         # 认知觉醒教练 / Cognitive awakening coach
    │   └── SKILL.md
    ├── wealth-freedom-coach/        # 财富自由教练 / Wealth freedom coach
    │   └── SKILL.md
    ├── personal-notes/              # 个性化记录工具 / Personal notes
    │   └── SKILL.md
    ├── dashboard-builder/           # 可视化看板生成器 / Dashboard builder
    │   └── SKILL.md
    ├── github-maintainer/           # GitHub 全权维护 / GitHub maintainer
    │   └── SKILL.md
    ├── macro-data-watch/            # 宏观数据监控 / Macro data watch
    │   └── SKILL.md
    ├── agent-safety-guard/          # 智能体安全守卫 / Agent safety guard
    │   └── SKILL.md
    └── x-data-fetcher/              # 获取 X 数据 / X data fetcher
        └── SKILL.md
```

一个仓装多个 skill：star 不分散，后续逐个往里加（图表标注、人物关系图证据、交易门控在候选名单上）。
One repo, many skills: stars concentrate instead of splitting, and the repo grows skill by skill (chart annotation, relationship-graph evidence, and trading gates are next candidates).

## 配套项目 / Related

- [cn-macro-watch](https://github.com/alastbing/cn-macro-watch)：中文宏观数据监控工具，`macro-data-watch` skill 的实跑项目 / Chinese macro data monitoring tool; the production project behind the `macro-data-watch` skill.

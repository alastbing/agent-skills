---
name: dashboard-builder
description: Visual dashboard generator — describe a board in one sentence and your agent builds a persistent, server-backed visual dashboard (charts, tables, timelines, tabbed modules, mobile-ready) and keeps it updated. Use when the user wants a dashboard, tracker, monitor board, data visualization page, or personal/work operations panel. 可视化看板生成器：一句话描述，智能体生成带服务端持久化的可视化看板（图表/表格/时间线/页签模块/手机适配）并持续维护。适用于看板、追踪器、监控板、数据可视化页面、个人/工作运营面板。
---

# Dashboard Builder / 可视化看板生成器

**One sentence in, a living board out.** The user describes what to see;
the agent designs, builds, verifies item by item, and maintains it —
new data syncs in the same run it is discovered, no manual refreshing.
**一句话进去，一块活看板出来。** 用户说清想看什么，智能体负责设计、
构建、逐项点验、持续维护——新数据发现的同一轮就同步上板，不用手动刷新。

## Before building / 建板前

1. **Confirm brief first / 先给确认简报**: modules, data sources, update
   cadence, who can see it. Build only after the user approves.
   模块、数据源、更新频率、可见范围，用户拍板再建。
2. **Server-backed by default / 默认带服务端**: entries the user adds
   must persist. A static page that loses user input is a defect.
   用户新增的记录必须持久保存；丢数据的静态页是缺陷。
3. **Private by default / 默认私密**: boards are visible to the owner
   only; public sharing needs explicit permission, per board.
   看板默认仅本人可见；公开分享须逐板明确授权。
4. **Back up before editing / 改板前备份**: snapshot existing data
   before any rebuild; never lose a record the user just added.
   重构前先快照现有数据；绝不丢用户刚加的记录。

## Design rules / 设计规则

- **Tabbed modules / 页签切换**: new modules go in top tabs, never
  appended to the bottom. 新增模块做顶部页签切换，不在底部追加。
- **Status badge / 状态徽章**: every board shows 未公开/已公开
  (private/public) at top right. 每块板右上角带公开状态徽章。
- **Readable first / 可读性优先**: contrast and legibility per standard
  web UI practice; no color is banned, unreadability is.
  按互联网 UI 原则保对比度与可读性；不禁颜色，禁看不清。
- **Mobile real / 手机端真适配**: check at phone width; tab bars may
  scroll horizontally but content must not overflow.
  按手机宽度点验；页签栏可横滑，内容不得溢出。
- **Charts annotate themselves / 图表自带标注**: peaks, troughs,
  turning points, threshold lines, a key-nodes note row, per-chart
  PNG download. 峰值/谷底/转折标注、关口虚线、关键节点注记行、单图下载。

## Data rules / 数据规则

- **Real-time where it matters / 该实时就实时**: market data streams
  tick-by-tick over WebSocket, never minute-level polling.
  行情 tick 级流式更新，不用分钟级轮询。
- **Sync in the same run / 同轮同步**: when a check finds new data, the
  board updates in that same run — and every mirror/link to the board
  updates with it, no stale references.
  检查发现新数据，同一轮上板；所有引用该板的链接同轮更新，不留旧链接。
- **Verify at render layer / 渲染层点验**: before claiming "done" or
  "consistent", open the real page and check item by item — charts
  actually drawn, labels present, counts right. Data in a database is
  not a chart on a page.
  报「完成/一致」前打开真实页面逐项点验——图真画出来、标注在位、计数对。
  数据在库里不等于图在页面上。
- **Mark gaps, never invent / 缺项明标不编造**: missing data shows as
  missing or estimated (visually distinct), never silently filled.
  缺数据明标缺失或约值（视觉区分），不静默填数。

## Maintenance / 维护

- Scheduled checks refresh time-sensitive sections (calendars, rates,
  timelines) every run, even when nothing changed — expired entries
  must not linger. 定时检查每轮刷新时效板块（日历/利率/时间线），
  无变化也要确认，不过期条目不滞留。
- Silence is the default: report only meaningful changes or failures.
  默认静默：只报有意义的变化或失败。
- Fix-it-yourself first: isolate variables, test alternatives, check
  runtime state before asking the user. Only three things go to the
  user: decisions, information only they have, authorizations.
  先自行排查修复；只把拍板、独有信息、授权三类事交给用户。

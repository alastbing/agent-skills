---
name: mirror-consistency-check
description: Verify that a mirrored, migrated, republished, or reimplemented page, dashboard, document, or dataset actually matches its source. Use whenever someone says a copy should be "the same", "fully consistent", "aligned", or "migrated" — and before reporting that it is. Builds a source inventory first, checks the rendered output item by item, and forbids claiming consistency from data presence alone. 镜像一致性核对：核查镜像、迁移、再发布或重实现的页面、看板、文档、数据集是否真的与源头一致。适用于有人说副本应「完全一致/已对齐/迁移完成」时——以及在你汇报一致之前。先建源清单，渲染层逐项点验，禁止凭数据在库就报一致。
---

# Mirror Consistency Check / 镜像一致性核对

The failure this skill prevents: the data is in the repository, the build
succeeded, the agent reports "fully consistent" — and the rendered page is
missing half the charts, has different axes, or dropped the annotations.
Data presence is not rendering. A successful deploy is not a match.

本 skill 防的事故：数据进了仓库、构建成功、智能体报「完全一致」，渲染页却缺一半图、横轴变了、标注掉了。数据在库不等于渲染出来，部署成功不等于一致。

## Rule zero / 第零条

Never say "consistent", "aligned", "all present", or "migration complete"
until every item on the source inventory has been checked **in the rendered
output**, the way a reader sees it. Before that, report progress only:
"7 of 9 charts verified; 2 still unchecked."

源清单每一项没在**渲染输出**里按读者视角点验完，不许说「一致/已对齐/全上/迁移完成」；之前只报进度，如「9 图验完 7 图，2 图未验」。

## Step 1 — Inventory the source first / 先盘源清单

Before touching the mirror, list everything the source contains. Do not work
from memory or from the mirror's own structure.

For each element record:

- **Identity**: title / heading, in order
- **Type**: chart type, table, text block, image, control
- **Dimensions**: for charts — axis meaning and time granularity (annual
  bars vs monthly line is a different chart, even with identical numbers),
  series count, units, range
- **Values**: headline number, latest point, any total
- **Annotations**: key-node markers, threshold lines, footnote / note rows,
  "partial period" or "estimated value" flags
- **Affordances**: download buttons, links, filters, toggles — count them
- **Ordering**: sequence on the page; "latest first" if applicable

Write the inventory down (a table is fine). It is the checklist; nothing
outside it gets verified, so nothing outside it may be claimed.

动镜像前先列源头全部内容，不凭记忆、不按镜像自己的结构。每项记：名称与顺序、类型、维度（图型/横轴粒度/序列数/单位/范围）、数值、标注（关键节点/关口线/注记行/约值标记）、控件（下载/链接/筛选，数清个数）、排序。清单写下来，清单外不验、也不许声称。

## Step 2 — Check the rendered mirror, item by item / 渲染层逐项点验

Open the actual rendered page / document / export — not the source code, not
the data files, not the build log. For every inventory row, mark one of:

- ✅ present and matching (type, dimensions, values, annotations, controls)
- ⚠️ present but different — write the exact difference
- ❌ missing or not rendered (blank chart area, broken image, empty table)

Count explicitly: "9/9 charts rendered, 9/9 note rows, 9/9 download
buttons." Fractions force honesty; adjectives don't.

打开真实渲染页逐项标 ✅ 一致 / ⚠️ 有差异（写明）/ ❌ 缺失未渲染。显式报分数：「图表 9/9、注记行 9/9、下载按钮 9/9」——分数逼人诚实，形容词不会。

## Step 3 — Treat these as differences, not improvements / 这些是差异，不是改进

Unless the user explicitly asked for a redesign, the following are defects:

- Chart type changed (bars → line, stacked → grouped, dual-axis dropped)
- Axis granularity changed (annual → monthly, cumulative → single-period)
- Window changed (series truncated, start year moved, gaps padded)
- Annotations, note rows, or partial-period flags dropped
- Rounding or unit changes that alter the headline number
- Ordering changed

"Better" is the user's call. A mirror's job is sameness. If you believe a
change is an improvement, ship the faithful version first and propose the
change separately.

用户没明说改版时，以下都是缺陷：图型变、横轴粒度变、窗口截断、标注/注记行/约值标记被丢、舍入或单位改变标题数字、排序变。「更好」由用户拍板；先交忠实版，改进另行提议。

## Step 4 — Fix, then re-verify the whole inventory / 修复后全清单复验

After each fix, re-check the full list, not just the item you touched.
Rendering bugs cluster: one broken note row can silently kill six charts.
A fix that restores item 3 may break item 7.

每次修复后复验全清单，不只看动过的那项——渲染 bug 爱扎堆，修好第 3 项可能弄坏第 7 项。

## Step 5 — Report with the checklist attached / 汇报附清单

Report in this shape:

```
Verified against source inventory (N items):
- Charts rendered: 9/9, types and axes match
- Annotations / note rows: 9/9
- Download controls: 9/9
- Values spot-checked: <headline numbers>
Differences remaining: none / <list>
```

If anything is unchecked, say so and say why. "Not yet verified" is a valid
status; a false "consistent" is not.

汇报带核对清单：图表/标注/下载各几分之几、数值抽查、剩余差异。没验的明说没验及原因；「未验」是合格状态，假「一致」不是。

## Common traps / 常见陷阱

- **"The data is in the repo."** Irrelevant. Readers see rendering.
- **Checking at one viewport.** Responsive layouts hide elements; check the
  width the user actually uses.
- **Trusting the builder's report.** Whoever built the mirror (including
  another agent) reporting success is a claim, not evidence. Re-verify.
- **Sampling.** Checking 3 of 9 charts and generalizing is how the other 6
  stay broken. Inventories are usually short; check all of it.
- **Stale references.** After a migration, search for links to the old
  location and update them in the same pass — a perfect mirror nobody can
  reach is still a failed migration.

- 「数据在仓库里」不算数，读者看的是渲染。
- 只查一个视口会漏响应式隐藏元素，按用户实际宽度查。
- 构建者报成功只是声称，不是证据，须复验。
- 抽查 3/9 就推广，剩下 6 个继续坏着；清单通常不长，全查。
- 迁移后同轮更新所有指向旧址的链接。

---
name: x-data-fetcher
description: Fetch X (Twitter) post data without login — single posts via fxtwitter API, quotes/cards via X syndication endpoint (reply chains NOT included — browser or official API needed), browser as fallback. Use whenever the user shares an X link or asks to read/fetch/verify an X post, thread, or article. 获取X数据：免登录抓X帖子——单帖走fxtwitter、引用/卡片走syndication端点（不含回复链，回复需浏览器或官方API）、浏览器兜底；用户甩X链接或让读/抓/核查X帖长串时触发。
---

# X Data Fetcher / 获取X数据

**Give your agent an X link; it reads the post for you — no login, no API key.**
No code required: the agent reads this manual and runs the cascade below.
**把 X 链接发给智能体，它替你读帖——免登录、免 API key。**
无需写代码：智能体读完本说明书，按下面的级联抓取。

## Cascade / 方法级联

### Level 1 — Single post via fxtwitter / 第一级：fxtwitter 单帖（实战验证）

Fastest for one post's text, author, stats. Extract the numeric id from
the URL (`x.com/<user>/status/<id>`), then:
单帖正文/作者/数据最快。从链接取数字 id 后：

```bash
curl -s 'https://api.fxtwitter.com/status/<id>' | python3 -c "import json,sys; t=json.load(sys.stdin)['tweet']; print(t['author']['name'], t['author']['screen_name']); print(t['text'])"
```

Fields / 字段：`tweet.text` 正文、`tweet.author.name/screen_name` 作者、
`created_at` 时间、`likes/retweets/replies/views/bookmarks` 互动数、
`replying_to_status` 回复的原帖 id、`is_note_tweet` 长文标记、
`community_note` 社区笔记、`card/twitter_card` 卡片。
Limit: single post only — no thread chain, no reply list.
局限：只有单帖，没有长串链和回复列表。

### Level 2 — Syndication supplement / 第二级：syndication 补充

Only as a supplement (link-preview card, media variants) or when
Level 1 is rate-limited. Verified 2026-12-17 across long/short/photo/
video/link posts: syndication truncates long-post text (~170 chars,
note_tweet gives only an id), and returns NO reply chain, NO parent
field, NO search. Method credited to nyanshiba/muse-tan (MIT).
仅作补充（链接预览卡片、媒体变体）或第一级被限流时用。
2026-12-17 多类帖实测：长帖正文截断约170字（note_tweet 只给 id），
无回复链、无 parent 字段、无搜索。方法出处 nyanshiba/muse-tan（MIT）。

```bash
curl -s -A 'Mozilla/5.0' 'https://cdn.syndication.twimg.com/tweet-result?id=<id>&lang=en&token=a'
```

Fields / 字段：`text`（可能截断）、`user`、`created_at`、
`favorite_count`、`conversation_count`（仅回复数）、`card`
（链接预览大图/缩略图，fxtwitter 无此字段）、`photos/video`
（媒体与变体）。Deleted/nonexistent id returns HTTP 404.
已删/不存在 id 返回 404。

## Verified comparison (2026-12-17) / 实测对比

| | fxtwitter | syndication |
|---|---|---|
| Long-post text 长帖正文 | full 全文 | truncated ~170 chars 截断 |
| Author/stats 作者互动 | rich (followers, views, bookmarks) 全 | basic (favorite/conversation count) 基础 |
| Media 媒体 | direct mp4/photo URLs 直链 | variants/poster 变体 |
| Link card 链接卡片 | none 无 | preview image 有 |
| Reply chain 回复链 | count only 仅计数 | count only 仅计数 |
| Search 搜索 | none 无 | none 无 |
| Stability 稳定性 | transient 403 under rapid calls, recovers in ~20s 快速连打短暂403 | steady in tests 实测稳定 |
| Deleted post 已删帖 | error/empty 报错 | HTTP 404 |

Quote/poll/Article posts were not in the test set; do not claim them.
引用/投票/Article 未在实测集内，不得宣称支持。

Risk / 风险：this endpoint is unofficial and undocumented; X may change
or retire it without notice — sudden failure means upstream change, fall
back to Level 1/3. Public posts only. Read individual posts you have a
reason to read; do NOT bulk-crawl, poll, or redistribute fetched content.
该端点非官方未文档化，可能随时变更停用，失效退回第一/三级。
仅公开帖。只读单帖，勿批量抓取/轮询/再分发。

### Level 3 — Browser fallback / 第三级：浏览器兜底

If both APIs fail or content is login-walled (protected/age-gated),
use the browser. Tell the user first when a login wall blocks reading;
ask before using saved logins — never log in silently.
两级都失败或遇登录墙（受保护/年龄限制），走浏览器。卡登录墙先
告知用户；用保存登录前先问，绝不擅自登录。

## Rules / 规则

- Report which level the data came from; never present fetched text as
  verified fact — fetching is step one, verification is separate.
  汇报注明数据来自哪一级；抓到≠证实，核查另走核查流程。
- Quote sparingly; summarize long threads instead of reposting them.
  长串以摘要为主，不整段搬运。
- Respect rate limits: space calls out; rapid bursts trigger fxtwitter 403s (recover ~20s) — then fall to Level 2. 一次一帖、间隔调用；连打触发403时退第二级。

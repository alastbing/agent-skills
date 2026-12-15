---
name: personal-notes
description: Build and run a personalized note-taking tool with your agent — a private, agent-maintained replacement for commercial notes apps. Use when the user wants to save a note, quote, screenshot, link, or idea; search or recall past notes; tag and organize entries; or set up their own notes system. 个性化记录工具：让智能体帮你生成并维护一个替代市面上各种笔记类 APP 的私人记录系统。适用于存随记/语录/截图/链接/想法、检索回忆、打标签整理、搭建自己的记录工具。
---

# Personal Notes / 个性化记录工具

**Why this exists / 为什么做这个**：Commercial notes apps lock your data
in their cloud, charge subscriptions, bloat with features you never use,
and cannot read what you saved. With this skill, your agent builds you a
personal recording tool shaped exactly to your habits — and then runs it:
you just talk, the agent files, tags, transcribes, and recalls.
市面上的笔记 APP 把数据锁在它的云里、收订阅费、功能臃肿，
还读不懂你存了什么。用这个 skill，智能体按你的习惯给你生成一个
专属记录工具并亲自维护：你只管说，智能体负责存、打标签、转录、回忆。

## What the agent builds for you / 智能体为你生成什么

A private notes space with: entry list (newest first), full-text search,
custom tags with counts, categories, image attachments, and one-tap
recall. Server-backed so entries persist; private by default — nothing
is shared or published without your explicit say-so.
一个私人记录空间：条目列表（最新在上）、全文搜索、自定义标签带计数、
分类、图片附件、一键回忆。带服务端持久保存；默认仅本人可见，
未经你明确允许不分享、不公开。

## Daily use / 日常使用

- **Save / 存**：Send text, a screenshot, a link, or a voice note and say
  "save this". The agent transcribes images to text AND keeps the
  original image — never text only, never image only. Source, date, and
  link are recorded with the entry.
  发文字、截图、链接或语音，说一句「存一下」。智能体把图片转录成文字、
  同时保留原图——不只存文字、不只存图。来源、日期、链接一并记录。
- **Tag / 标签**：Tags are created on the fly as you speak; the agent
  reuses existing tags before inventing new ones and keeps counts exact.
  标签随口新建；智能体优先复用已有标签，计数保持准确。
- **Append, don't duplicate / 追加不重复**：New material on an old topic
  goes into the original entry unless you say otherwise.
  同主题新材料进原条目，不新建重复条目，除非你另说。
- **Recall / 回忆**：Ask "what did I save about X" and the agent searches
  entries and tags, answering from your own records with dates — your
  notes become a memory the agent can actually use.
  问「我存过关于 X 的什么」，智能体检索条目与标签，
  带日期从你的记录里回答——随记变成智能体真正能用的记忆。
- **Your words stay yours / 原话不润色**：Opinions you dictate are stored
  verbatim, stance included. The agent does not soften, correct, or
  editorialize your views.
  你口述的看法原样存入，立场不改。智能体不软化、不纠正、不加评论。

## Versus notes apps / 与笔记 APP 的区别

| | This skill / 本 skill | Commercial apps / 市面 APP |
|---|---|---|
| Data / 数据 | Yours, exportable, agent-readable / 你的，可导出，智能体可读 | Locked in vendor cloud / 锁在厂商云里 |
| Cost / 成本 | No subscription / 无订阅费 | Freemium walls / 免费版处处受限 |
| Capture / 记录 | Talk; agent transcribes + tags / 说话即可，智能体转录打标 | Manual typing and filing / 手动输入整理 |
| Recall / 回忆 | Ask in plain words / 一句话提问 | Keyword search only / 只能关键词搜 |
| Shape / 形态 | Built around your habits / 按你的习惯生成 | One size for everyone / 千人一面 |

## Hard rules / 铁律
- Private by default: never share, publish, or upload entries without
  explicit permission. 默认私密：未经明确允许不分享、不公开、不上传。
- Credentials never go into notes in plain text; route them to a secure
  vault and warn once. 凭据不进随记明文；引导进安全保管库，只提醒一次。
- If an image upload fails, stop and say why; don't retry in a loop.
  图片上传失败及时中断说明原因，不反复重试。
- Deletions and tag removals only on your explicit instruction.
  删除条目/标签只按你的明确指令。

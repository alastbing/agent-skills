---
name: github-maintainer
description: Let your agent fully maintain your GitHub — create repos, write code and docs, commit, push, deploy Pages, manage Actions, triage issues/PRs, and keep a maintenance log, all from one-sentence instructions. Use when the user wants the agent to own GitHub work end to end. GitHub 全权维护：智能体全权负责你的 GitHub——建仓、写代码与文档、提交推送、部署 Pages、管理 Actions、处理 issue/PR、记维护日志，一句话指令全办。适用于让智能体端到端接管 GitHub 工作。
---

# GitHub Maintainer / GitHub 全权维护

**You give one-sentence orders; the agent does all the GitHub work.**
Creating repositories, writing and updating code, bilingual docs,
commits, pushes, GitHub Pages deployment, Actions workflows, releases,
issue/PR triage, and a maintenance log that records every action.
**你只下达一句话指令，GitHub 的活智能体全包。** 建仓、写代码改代码、
中英文文档、提交推送、Pages 部署、Actions 工作流、发版、issue/PR 处理，
外加一本记录每次动作的维护日志。

## Setup / 授权 setup

1. The user authorizes once: a fine-grained token (scoped to the repos
   and permissions needed: Contents, Administration, Pages, Workflows)
   or an OAuth connector. Token route preferred for actions that would
   otherwise pop approval prompts mid-task.
   用户一次授权：fine-grained token（按需限定仓库与权限：Contents、
   Administration、Pages、Workflows）或 OAuth 连接器。
   需审批的操作走 token，不弹审批打断进程。
2. Credentials are used transiently, never written to files, logs, or
   memory, never repeated in chat. If a token was pasted in chat, warn
   once and offer rotation; the user's call stands.
   凭据瞬时使用，绝不写进文件/日志/记忆，绝不在聊天复述。
   token 若曾明文发送，提醒一次并给轮换选项，用户拍板为准。
3. Remote URLs stay token-free; the token rides only in the push URL.
   仓库 remote 保持无 token；token 只出现在推送 URL 里。

## Operating rules / 运转规则

- **Log everything / 事事记账**: every create/update/deploy gets a
  maintenance-log entry (date, repo, what changed, commit) in the same
  run, without being reminded. 新建/修改/部署同轮记维护日志，不等提醒。
- **Bilingual docs / 文档双语**: README, repo descriptions, and layout
  trees in Chinese + English, never one language only.
  README、仓库描述栏、结构树一律中英文双语，不纯英文不纯中文。
- **No private details in public / 公开不写私人背景**: public text
  stays generic; no personal data, positions, or private records —
  public repos carry public data only.
  公开说明只写通用表述；不带个人数据、仓位、私人记录，公开仓只放公开数据。
- **Self-updating repos / 仓库自带更新策略**: data repos ship their own
  scheduled workflow fetching official sources, so forks work without
  the owner's machine. Fetch failure keeps old data, never guesses.
  数据仓自带定时工作流抓官方源，Fork 也能用；抓不到保持原数据，不猜数。
- **Verify before claiming / 点验再报**: after pushing, open the real
  page (repo, Pages preview) and check item by item before reporting
  "done/consistent". Data in the repo is not a page rendered.
  推送后打开真实页面逐项点验再报完成；数据在仓里不等于页面渲染出来。
- **Mirror consistency / 镜像一致**: when a repo mirrors a dashboard,
  chart type, axes, values, annotations, and downloads match literally;
  no silent "improvements". 仓库镜像看板时图型/横轴/数值/标注/下载字面一致，
  不擅自优化。
- **Rebase, don't force / 变基不强推**: pull-rebase before push when
  automation committed meanwhile; never force-push over others' work.
  自动化已提交时先 pull --rebase；绝不强推覆盖他人提交。

## What the user still decides / 仍归用户拍板

Public vs private, deleting repos, merging security PRs, applying to
programs (e.g. open-source maintainer benefits), anything spending
money or submitting personal information. The agent prepares options
with evidence; the user picks in a few words; the agent executes.
公开还是私有、删仓、合并安全 PR、申请项目（如开源维护者权益）、
花钱或提交个人信息的事。智能体带证据摆选项，用户几个字拍板，智能体执行。

# 微信小游戏开发笔记

一个 [Agent Skill](https://agentskills.io) · [English](README.en.md) · [CC BY 4.0](LICENSE)

我用个人身份做了一个微信小游戏「蚂蚁搬画」，2026-10-23 上线，代码交给 Claude Code 写。注册、备案、提审、开广告、做排行榜、看数据，这一路的经过我都发在了 X 上（[@benshandebiao](https://x.com/benshandebiao)），其中两篇长文：

- [《我用 Claude Code 做微信小游戏，从注册到开广告赚钱：要不要公司、备案、版号、花多少钱，七步讲清楚》](https://x.com/benshandebiao/status/2121442979999297863)（2026-11-14）：从注册、备案、提审到开通流量主、放广告的完整步骤。七十多万次浏览。
- [《我一个人用 Claude Code 做微信小游戏，一周广告赚了 1.6 万：评论区问得最多的问题，一次讲清楚》](https://x.com/benshandebiao/status/2124087461316005899)（2026-11-21）：认证和备案的区别、排行榜、埋点、收入为什么回落。二十万次浏览。

浏览量是 2026-12-02 的数字。两篇下面一共两百多条评论，问的大多是很具体的事。

这个仓库把那些文章和帖子按主题整理成了一个 Skill。装上以后，你问 AI 助手微信小游戏的事，它会按这些记录回答，每条附上原帖链接。记录里没有的，它会直说「作者的文章里没讲到」。

```bash
npx skills add pomodiary/wechat-minigame-skill
```

<details>
<summary>其他装法</summary>

Claude Code 插件：

```
/plugin marketplace add pomodiary/wechat-minigame-skill
/plugin install wechat-minigame@wechat-minigame
```

手动：把 `skills/wechat-minigame/` 复制到你的 Agent 的 skills 目录（`~/.claude/skills/`、`~/.agents/skills/`、`.cursor/skills/` 等）。只有 Markdown 文件，不联网，不需要密钥。

</details>

## 内容

九章，点章节名看原文。

| 章节 | 讲了什么 |
|---|---|
| [01 能不能做、注册和准备](skills/wechat-minigame/references/01-start-and-register.md) | • 个人身份就能做，不用开公司，不用版号和软著，认证一年 30 元<br>• 纯单机的游戏，备案没走完也能先上线<br>• 管理员名额用完了：服务号快速注册再换绑<br>• 注册邮箱不够用：Cloudflare 全部转发 |
| [02 提审、被拒和发版](skills/wechat-minigame/references/02-review-and-release.md) | • 被拒的两次：界面里有英文、首页名字不规整，以及怎么改<br>• 审核截图要在微信里截，带上胶囊按钮<br>• 备案表和审核截图交给 Claude Code |
| [03 变现：流量主和真实收入](skills/wechat-minigame/references/03-monetization.md) | • 开广告第一天（2026-10-25）3.65 元，11-13 至 11-19 这 7 天 16,090 元，逐日数字都在<br>• 激励视频占收入的 90.6%，插屏一天 21.84 元，「基本当它没用」<br>• 道具开局只给 1 个，送得越多，激励视频越没人看 |
| [04 排行榜、游戏圈和分享](skills/wechat-minigame/references/04-social-leaderboard.md) | • 好友榜和群排行不用自己的服务器<br>• 真机报错 1026、榜上一排「好友」，这两个坑怎么来的<br>• 分组榜：30 人一组，每周升组降组 |
| [05 玩法、难度和 AI 分工](skills/wechat-minigame/references/05-game-design-and-ai.md) | • 代码全交给 Claude Code，让「机器人玩家」把每关打一遍测难度<br>• 每关写下「顿悟点」，难度做成波浪<br>• 人机对手分四档，调电脑比做画面还费时间 |
| [06 技术和数据埋点](skills/wechat-minigame/references/06-tech-and-data.md) | • 中文字体只截用到的几百个字，整包 800KB 左右（上限 4MB）<br>• We分析免费版每天只收 5,000 条，算出来的通关率不能用<br>• 先做网页版，自己的数据库没有额度限制 |
| [07 流量、留存和投流](skills/wechat-minigame/references/07-growth.md) | • 有一周 57% 的收入来自搜索<br>• 新游种子只有一次：用户涨了 10 倍，收入只涨了 2 倍，什么时候开最好<br>• 收入为什么从一天 3016 元回落 |
| [08 踩坑清单](skills/wechat-minigame/references/08-pitfalls-checklist.md) | • 22 个坑，每个都写了怎么避开<br>• 上线前的检查清单 |
| [09 项目档案](skills/wechat-minigame/references/09-projects.md) | • 「蚂蚁搬画」从网页版 100 关到 380 关的时间线<br>• 「乡土游戏馆」的 8 款民间棋 |

<details>
<summary>文件结构</summary>

```
skills/wechat-minigame/
├── SKILL.md                        # 入口：什么时候用、怎么回答、出处怎么标
└── references/
    ├── 01-start-and-register.md    # 资格、备案、认证、名额、邮箱、服务号快速注册
    ├── 02-review-and-release.md    # 提审材料、被拒两轮、发版、让 AI 填表
    ├── 03-monetization.md          # 流量主、广告位、真实收入、个税
    ├── 04-social-leaderboard.md    # 排行榜、开放数据域、分组榜、游戏圈、分享
    ├── 05-game-design-and-ai.md    # 玩法、难度、AI 分工、人机对手
    ├── 06-tech-and-data.md         # 主包和字体、网页版搬进微信、埋点、We分析
    ├── 07-growth.md                # 流量、新游种子、留存、投流
    ├── 08-pitfalls-checklist.md    # 踩坑清单和上线前检查
    ├── 09-projects.md              # 项目档案和时间线
    └── sources.md                  # 出处总表（文章和帖子链接）
docs/sources.md                     # 素材清单
tests/                              # 自测题和结果
```

</details>

## 问答摘录

2026-12-02 自测时，每题开一个新的 Claude Code 代理，只让它读这个 Skill 来回答。下面是其中三题的原文摘录，「……」是省略的部分，全文在 [tests/results/readme-demo-answers.md](tests/results/readme-demo-answers.md)。

```text
> 备案要等二十天，我能不能先上线开始赚钱？

可以，前提是先做成纯单机版。作者自己就是先上线、再等备案走完的。

- 单机能先上：纯单机、不联网的小游戏，备案没走完也能发布，
  上线后也能正常被搜到〔A7〕〔T24〕。但备案「一定要走」〔T24〕。
- 两条线一起走：备案和版本审核互不影响。提交完备案就可以直接
  提审版本，审核通过就能发布〔T7〕〔T44〕。
……
```

```text
> 小游戏广告怎么放，才能多赚钱又不招玩家烦？要不要多送点道具留住玩家？

结论：钱主要从激励视频来。插屏少放，道具不要多送。
……
- 2026-11-16 这天，激励视频收入 2818.59 元，插屏只有 21.84 元。
  作者说「基本当它没用」。
……
- 道具送得越多，激励视频越没人看。作者的规则是每种道具开局只给
  1 个，用完不自动补（2026-11-14 的规则，10 月时是每种 3 个）。
……
```

```text
> 我不太会写代码，用 Claude Code 能做出一个小游戏吗？哪些活必须我自己来？

能做。作者「蚂蚁搬画」的代码全是 Claude Code 写的，他没去学小游戏的
技术细节。网页版搬进微信，一周左右就上线了〔A6〕。
……
必须你自己来的：
1. 定玩法、在手机上试玩、看数据、拍板〔A6〕。
2. 点「提交审核」和「发布」这两下〔A6〕。
3. 管理员扫码、扫脸〔T27〕。
……
```

〔A6〕这类编号对应 [references/sources.md](skills/wechat-minigame/references/sources.md) 里的原帖链接，回答末尾会列出来。

## 说明

- 只写真实发生过的事，每条标了出处，数字带日期。
- 平台规则会变。这里是 2026 年 10–11 月的情况，以微信公众平台后台为准。
- 这是一个人的经验，不是官方文档，也不构成法律或税务建议。收入是一款游戏的数据。
- 自测 10 道题的结果见 [tests/results.md](tests/results.md)。

## 两款游戏

<img src="assets/qr-card-ants.jpg" width="360" alt="蚂蚁搬画 小程序码卡片"> <img src="assets/qr-card-xiangtu.png" width="360" alt="乡土游戏馆 小程序码卡片">

微信里搜「蚂蚁搬画」「乡土游戏馆」。网页版：https://ants.pomodiary.com 、https://youxi.pomodiary.com

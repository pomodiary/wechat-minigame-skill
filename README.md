<img src="assets/hero.png" width="100%" alt="开广告第 1 天收入 3.65 元，第 20–26 天这一周收入 16,090 元">

# 一个人做微信小游戏的实战经验，装进你的 AI

[![skills.sh](https://img.shields.io/badge/skills.sh-npx%20skills%20add-black)](https://skills.sh)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757)](#安装)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[English](README.en.md)

我一个人用 Claude Code 做微信小游戏「蚂蚁搬画」：个人身份注册，没开公司，没花钱买量。开广告第一天收入 3.65 元，第 20 天起的那一周收入 16,090 元（2026-11-13 至 11-19）。

这一路我在 X 上发了不少复盘。讲「从注册到开广告赚钱」的那篇长文有七十多万次浏览，讲「评论区问得最多的问题」的那篇有二十万次浏览，两篇下面一共两百多条评论（2026-12-02 的数据）。我把这些经验整理成了一个 [Agent Skill](https://agentskills.io)。装上以后直接问你的 AI，它会用我的真实经历回答，每条都附原帖链接。

## 装上以后，它这样回答

<img src="assets/demo-income.png" width="100%" alt="问：一个人不开公司，做微信小游戏一个月能赚多少？Claude Code 加载本 Skill 后的回答">

<sub>2026-12-02，新开一个 Claude Code 代理，只让它读这个 Skill，问上面这个问题，回答原样排版成图，没有删改。回答原文见 [tests/results/readme-demo-answers.md](tests/results/readme-demo-answers.md)。</sub>

## 安装

```bash
npx skills add pomodiary/wechat-minigame-skill
```

这一行适用于 Claude Code、Codex、Cursor、Gemini CLI 等，通过 [skills.sh](https://skills.sh) 安装。只有 Markdown 文件，不联网，也不需要任何密钥。

<details>
<summary>其他装法：Claude Code 插件、手动复制</summary>

**Claude Code 插件：**

```
/plugin marketplace add pomodiary/wechat-minigame-skill
/plugin install wechat-minigame@wechat-minigame
```

**手动安装：** 把 `skills/wechat-minigame/` 复制到你的 Agent 的 skills 目录（`~/.claude/skills/`、`~/.agents/skills/`、`.cursor/skills/` 等）。

</details>

## 你问，它答

下面是同一天、同样做法得到的回答，摘了几句。

**问：备案要等二十天，我能不能先上线开始赚钱？**

> **可以，前提是先做成纯单机版。** 作者自己就是先上线、再等备案走完的。……备案和版本审核互不影响。提交完备案就可以直接提审版本，审核通过就能发布。
>
> 出处：[2026-11-22 的帖子](https://x.com/benshandebiao/status/2124500370563178687)、[《一周广告赚了 1.6 万》](https://x.com/benshandebiao/status/2124087461316005899)

**问：广告怎么放，才能多赚钱又不招玩家烦？要不要多送点道具？**

> 道具送得越多，激励视频越没人看。作者的规则是每种道具开局只给 1 个，用完不自动补。……2026-11-16 这天，激励视频收入 2818.59 元，插屏只有 21.84 元。作者说「基本当它没用」。
>
> 出处：[《七步讲清楚》](https://x.com/benshandebiao/status/2121442979999297863)、[《一周广告赚了 1.6 万》](https://x.com/benshandebiao/status/2124087461316005899)

**问：没钱投流买量，玩家从哪来？**

> 新游种子：微信给新游戏一次推荐机会，首次发布后 90 天内只能开一次。作者开了之后用户涨了 10 倍，收入只涨了 2 倍。作者建议先开通广告，把留存打磨好，最后再开。……有一周 57% 的收入来自搜索。
>
> 出处：[《七步讲清楚》](https://x.com/benshandebiao/status/2121442979999297863)、[《一周广告赚了 1.6 万》](https://x.com/benshandebiao/status/2124087461316005899)

**问：我不太会写代码，用 Claude Code 能做出来吗？哪些活必须我自己来？**

> **能做。** 作者「蚂蚁搬画」的代码全是 Claude Code 写的……必须你自己来的：定玩法、在手机上试玩、看数据、拍板；点「提交审核」和「发布」这两下；管理员扫码、扫脸。
>
> 出处：[《七步讲清楚》](https://x.com/benshandebiao/status/2121442979999297863)、[2026-11-30 的帖子](https://x.com/benshandebiao/status/2127323590572069043)

还能问：要不要公司、版号、软著；认证和备案的区别；一个人最多能注册几个小游戏；邮箱不够用怎么办；提审材料怎么填、被拒了怎么改；流量主怎么开；排行榜和开放数据域的坑；分组榜怎么设计；埋点和 We分析的额度；收入为什么会回落。

<details>
<summary>目录</summary>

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

## 几点说明

- **只写真实发生过的事。** 每条经验都标了出处，数字都带日期。
- **平台规则会变。** 备案、流量主门槛、名额这些是 2026 年 10–11 月的情况，以微信公众平台后台为准。
- **这是一个人的经验，不是官方文档，也不构成法律或税务建议。** 收入是一款游戏的数据，不代表别的游戏也能做到。

## 我的项目

<img src="assets/qr-card-ants.jpg" width="49%" alt="蚂蚁搬画 小程序码卡片"> <img src="assets/qr-card-xiangtu.png" width="49%" alt="乡土游戏馆 小程序码卡片">

- 蚂蚁搬画：微信里搜「蚂蚁搬画」，网页版 https://ants.pomodiary.com
- 乡土游戏馆：微信里搜「乡土游戏馆」，网页版 https://youxi.pomodiary.com
- X：[@benshandebiao](https://x.com/benshandebiao)，每天更新小游戏的进展

## 许可

文字内容采用 [CC BY 4.0](LICENSE)：可以转载、改编，请注明作者并附上链接。

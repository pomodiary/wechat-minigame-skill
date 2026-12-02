# 微信小游戏实战经验 Skill

[English](README.en.md)

我一个人用 Claude Code 做微信小游戏「蚂蚁搬画」：个人身份注册，没开公司，没花钱买量。开广告第一天收入 3.65 元，一个月后一周收入 1.6 万元。

这一路我在 X 上发了不少复盘。讲「从注册到开广告赚钱」的那篇长文有七十多万次浏览，讲「评论区问得最多的问题」的那篇有二十万次浏览，两篇下面一共两百多条评论（2026-12-02 的数据）。问的大多是很具体的事：备案要多久、能不能先上线、邮箱不够怎么办。帖子太多不好翻，所以我把这些经验整理成了一个 [Agent Skill](https://agentskills.io)。装上以后，直接问你的 AI 助手就行，它会用我的真实经历回答，并附上原帖链接。

## 能问什么

- 个人能不能做？要不要公司、版号、软著？备案要多久？认证和备案有什么区别？
- 提审要填哪些材料？被拒了怎么改？
- 流量主怎么开？激励视频、插屏、Banner 分别放在哪？一个玩家一天能赚多少？
- 排行榜怎么做？开放数据域有哪些坑？分组榜怎么设计？
- 关卡难度怎么调？哪些活可以交给 AI？
- 埋点怎么做？We分析的额度够不够用？
- 流量从哪来？新游种子什么时候开？收入为什么会回落？要不要投流？

比如：

> 备案要多久？
>
> 备案没过之前，能不能先上线？
>
> 注册小游戏时邮箱不够用怎么办？
>
> 一个人最多能注册几个小游戏？
>
> 认证和备案是一回事吗？
>
> 签了单机声明以后，更新版本要不要重新备案？

## 安装

**任意 Agent（Claude Code、Codex、Cursor、Gemini CLI 等）**，通过 [skills.sh](https://skills.sh)：

```bash
npx skills add pomodiary/wechat-minigame-skill
```

**Claude Code 插件：**

```
/plugin marketplace add pomodiary/wechat-minigame-skill
/plugin install wechat-minigame@wechat-minigame
```

**手动安装：** 把 `skills/wechat-minigame/` 复制到你的 Agent 的 skills 目录（`~/.claude/skills/`、`~/.agents/skills/`、`.cursor/skills/` 等）。

这个 Skill 只有 Markdown 文件，不联网，也不需要任何密钥。

## 目录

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

## 几点说明

- **只写真实发生过的事。** 每条经验都标了出处，数字都带日期。
- **平台规则会变。** 备案、流量主门槛、名额这些是 2026 年 10–11 月的情况，以微信公众平台后台为准。
- **这是一个人的经验，不是官方文档，也不构成法律或税务建议。**

## 我的项目

<table>
  <tr>
    <td align="center"><img src="assets/qr-ants.png" width="160" alt="蚂蚁搬画 小程序码"><br>蚂蚁搬画<br>微信扫码即玩</td>
    <td align="center"><img src="assets/qr-xiangtu.png" width="160" alt="乡土游戏馆 小程序码"><br>乡土游戏馆<br>微信扫码即玩</td>
  </tr>
</table>

- 蚂蚁搬画：微信里搜「蚂蚁搬画」，网页版 https://ants.pomodiary.com
- 乡土游戏馆：微信里搜「乡土游戏馆」，网页版 https://youxi.pomodiary.com
- X：[@benshandebiao](https://x.com/benshandebiao)，每天更新小游戏的进展

## 许可

文字内容采用 [CC BY 4.0](LICENSE)：可以转载、改编，请注明作者并附上链接。

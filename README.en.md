# WeChat mini game dev notes

An [Agent Skill](https://agentskills.io) · [中文](README.md) · [CC BY 4.0](LICENSE)

I made a WeChat mini game, "蚂蚁搬画" (Crumb Colony), as an individual, with the code written by Claude Code. It went live on 2026-10-23. I posted the whole process on X ([@benshandebiao](https://x.com/benshandebiao)), including two long posts (in Chinese):

- ["我用 Claude Code 做微信小游戏，从注册到开广告赚钱：要不要公司、备案、版号、花多少钱，七步讲清楚"](https://x.com/benshandebiao/status/2121442979999297863) (2026-11-14), the step-by-step from registration, ICP filing and review to ad revenue. Over 700,000 views.
- ["我一个人用 Claude Code 做微信小游戏，一周广告赚了 1.6 万：评论区问得最多的问题，一次讲清楚"](https://x.com/benshandebiao/status/2124087461316005899) (2026-11-21), answers to the most-asked questions: verification vs. filing, leaderboards, analytics, why revenue fell. 200,000 views.

View counts as of 2026-12-02. The two posts drew over 200 replies, mostly concrete questions.

This repo organizes those posts by topic as a skill. Once installed, ask your AI assistant about WeChat mini games and it answers from these notes, with a link to the original post for each point. Where the notes say nothing, it says so.

```bash
npx skills add pomodiary/wechat-minigame-skill
```

<details>
<summary>Other ways to install</summary>

Claude Code plugin:

```
/plugin marketplace add pomodiary/wechat-minigame-skill
/plugin install wechat-minigame@wechat-minigame
```

Manual: copy `skills/wechat-minigame/` into your agent's skills folder (`~/.claude/skills/`, `~/.agents/skills/`, `.cursor/skills/`, etc.). Markdown only, no network access, no API key.

</details>

## Contents

Nine chapters, in Chinese. Click a chapter to read it.

| Chapter | Highlights |
|---|---|
| [01 Eligibility and registration](skills/wechat-minigame/references/01-start-and-register.md) | • An individual can do it: no company, no game license, no software copyright; verification is ¥30 a year<br>• A single-player game can go live before ICP filing finishes<br>• Out of admin slots: fast-register via a company service account, then rebind the admin<br>• Out of email addresses: Cloudflare catch-all forwarding |
| [02 Review and release](skills/wechat-minigame/references/02-review-and-release.md) | • The two rejections (English text in the UI, an untidy game title) and the fixes<br>• Review screenshots must be taken inside WeChat, capsule button visible<br>• Let Claude Code fill in the filing forms and take the screenshots |
| [03 Monetization and real revenue](skills/wechat-minigame/references/03-monetization.md) | • ¥3.65 on the first ad day (2026-10-25), ¥16,090 for the 7 days 11-13 to 11-19, with daily figures<br>• Rewarded video was 90.6% of revenue; interstitials made ¥21.84 in a day ("basically useless")<br>• One power-up of each kind at the start: the more you give away, the fewer videos get watched |
| [04 Leaderboards, game club, sharing](skills/wechat-minigame/references/04-social-leaderboard.md) | • Friend and group leaderboards need no server of your own<br>• Where error 1026 and a board full of "好友" came from<br>• Grouped leagues: about 30 per group, weekly promotion and relegation |
| [05 Game design and working with AI](skills/wechat-minigame/references/05-game-design-and-ai.md) | • All code by Claude Code, with "bot players" that play every level to measure difficulty<br>• Write down each level's "aha" moment; make difficulty come in waves<br>• Four AI opponent levels; tuning them took longer than the graphics |
| [06 Tech and analytics](skills/wechat-minigame/references/06-tech-and-data.md) | • Subset the Chinese font to the few hundred characters used: about 800KB total (limit 4MB)<br>• WeAnalysis free tier keeps only 5,000 events a day, so clear rates were unusable<br>• Build a web version first: your own database has no quota |
| [07 Traffic, retention, paid ads](skills/wechat-minigame/references/07-growth.md) | • One week, 57% of revenue came from search<br>• New-game seeding happens once: users ×10, revenue only ×2, so time it well<br>• Why revenue fell back from ¥3,016 a day |
| [08 Pitfalls](skills/wechat-minigame/references/08-pitfalls-checklist.md) | • 22 pitfalls, each with how to avoid it<br>• Pre-launch checklist |
| [09 Projects](skills/wechat-minigame/references/09-projects.md) | • Crumb Colony's timeline from 100 to 380 levels<br>• The 8 folk board games in Folk Games Hall |

<details>
<summary>Files</summary>

```
skills/wechat-minigame/
├── SKILL.md                        # entry point: when to use, how to answer, how to cite
└── references/
    ├── 01-start-and-register.md    # eligibility, filing, verification, quotas, email, fast registration
    ├── 02-review-and-release.md    # review materials, two rejections, releases, AI form-filling
    ├── 03-monetization.md          # ad-revenue program, ad placement, real revenue, tax
    ├── 04-social-leaderboard.md    # leaderboards, open data context, grouped leagues, game club, sharing
    ├── 05-game-design-and-ai.md    # gameplay, difficulty, what AI does, AI opponents
    ├── 06-tech-and-data.md         # package size and fonts, web-to-WeChat port, analytics
    ├── 07-growth.md                # traffic, new-game seeding, retention, paid acquisition
    ├── 08-pitfalls-checklist.md    # pitfalls and pre-launch checklist
    ├── 09-projects.md              # project profiles and timeline
    └── sources.md                  # all source links
docs/sources.md                     # source inventory
tests/                              # self-test questions and results
```

</details>

## Sample answers

For the 2026-12-02 self-test, each question went to a fresh Claude Code agent that could read only this skill. Below are excerpts from three answers, translated from Chinese; "…" marks omissions. Full Chinese text: [tests/results/readme-demo-answers.md](tests/results/readme-demo-answers.md).

```text
> ICP filing takes about twenty days. Can I go live and start earning first?

Yes, if the game is purely single-player. The author went live first
and waited for the filing to finish.

- A single-player, offline game can be published before the filing is
  done, and it still shows up in search [A7][T24]. But the filing
  "must be done" [T24].
- Filing and version review run in parallel: submit the filing, then
  submit the version for review, and publish once it passes [T7][T44].
…
```

```text
> How do I place ads to earn more without annoying players?
> Should I give away more power-ups to keep them?

Short answer: the money comes from rewarded video. Use few
interstitials and don't give power-ups away.
…
- On 2026-11-16, rewarded video earned ¥2,818.59 and interstitials
  ¥21.84. The author: "basically treat it as useless."
…
- The more power-ups you give, the fewer rewarded videos get watched.
  The author's rule: one of each at the start, no automatic refill
  (rule as of 2026-11-14; in October it was three of each).
…
```

```text
> I can't really code. Can I build a mini game with Claude Code?
> What do I have to do myself?

Yes. All of Crumb Colony's code was written by Claude Code; the author
didn't study mini game internals. Porting the web version to WeChat
took about a week [A6].
…
What you have to do yourself:
1. Decide the gameplay, playtest on a phone, read the data, decide [A6].
2. Click "submit for review" and "publish" [A6].
3. Scan the QR code and do face verification as the admin [T27].
…
```

IDs like [A6] map to the source links in [references/sources.md](skills/wechat-minigame/references/sources.md); answers list them at the end.

## Notes

- Only things that actually happened; every point cites a source and every number is dated.
- Platform rules change. This reflects October–November 2026; check the WeChat admin console.
- One developer's experience, not official documentation or legal/tax advice. Revenue figures are from one game.
- Self-test results (10 questions): [tests/results.md](tests/results.md), in Chinese.

## The two games

<img src="assets/qr-card-ants.jpg" width="360" alt="蚂蚁搬画 (Crumb Colony) mini game card"> <img src="assets/qr-card-xiangtu.png" width="360" alt="乡土游戏馆 (Folk Games Hall) mini game card">

Search 「蚂蚁搬画」 or 「乡土游戏馆」 in WeChat. Web versions: https://ants.pomodiary.com, https://youxi.pomodiary.com

<img src="assets/hero.png" width="100%" alt="Day 1 ad revenue ¥3.65; days 20–26 ad revenue ¥16,090">

# A solo dev's WeChat mini game playbook, as an Agent Skill

[![skills.sh](https://img.shields.io/badge/skills.sh-npx%20skills%20add-black)](https://skills.sh)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757)](#install)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[中文](README.md)

One developer built the WeChat mini game "蚂蚁搬画" (Crumb Colony) with Claude Code. He registered as an individual, with no company and no paid user acquisition. Ad revenue was ¥3.65 on day one and ¥16,090 in the week starting on day 20 (2026-11-13 to 11-19).

He posted the whole journey on X. The how-to thread ("from registration to ad revenue") has over 700,000 views, the follow-up on the most-asked questions has 200,000, and the two together drew over 200 replies (as of 2026-12-02). This skill turns those posts into answers your AI assistant can give, with a link to the original post on every point.

## What an answer looks like

<img src="assets/demo-income.png" width="100%" alt="Q: Without a company, how much can one person make per month from a WeChat mini game? Answer from Claude Code with this skill loaded">

<sub>Recorded 2026-12-02: a fresh Claude Code agent that could read only this skill was asked the question above (in Chinese). The answer is laid out as an image without edits. Full text: [tests/results/readme-demo-answers.md](tests/results/readme-demo-answers.md). Ask in English and it answers in English; the sources are mostly in Chinese.</sub>

## Install

```bash
npx skills add pomodiary/wechat-minigame-skill
```

Works with Claude Code, Codex, Cursor, Gemini CLI and others via [skills.sh](https://skills.sh). Markdown only: no network access, no API key.

<details>
<summary>Other ways: Claude Code plugin, manual copy</summary>

**Claude Code plugin:**

```
/plugin marketplace add pomodiary/wechat-minigame-skill
/plugin install wechat-minigame@wechat-minigame
```

**Manual:** copy `skills/wechat-minigame/` into your agent's skills folder (`~/.claude/skills/`, `~/.agents/skills/`, `.cursor/skills/`, etc.).

</details>

## You ask, it answers

Excerpts from answers recorded the same day the same way, translated from Chinese.

**Q: ICP filing (备案) takes about twenty days. Can I go live and start earning before it's done?**

> **Yes, if the first version is purely single-player.** The author went live first and waited for the filing to finish. … Filing and version review don't block each other: submit the filing, then submit the version for review, and publish once it passes.
>
> Sources: [post, 2026-11-22](https://x.com/benshandebiao/status/2124500370563178687), [article, 2026-11-21](https://x.com/benshandebiao/status/2124087461316005899)

**Q: How do I place ads to earn more without annoying players? Should I give away more power-ups?**

> The more power-ups you give away, the fewer rewarded videos get watched. The author's rule: one of each power-up at the start, no automatic refill. … On 2026-11-16, rewarded video earned ¥2,818.59 and interstitials only ¥21.84. In the author's words, "basically treat it as useless."
>
> Sources: [article, 2026-11-14](https://x.com/benshandebiao/status/2121442979999297863), [article, 2026-11-21](https://x.com/benshandebiao/status/2124087461316005899)

**Q: No budget for paid acquisition. Where do players come from?**

> New-game seeding (新游种子): WeChat gives a new game one recommendation boost, usable once within 90 days of first release. After turning it on, users grew 10× but revenue only 2×. The author suggests turning on ads first, polishing retention, and using the boost last. … One week, 57% of revenue came from search.
>
> Sources: [article, 2026-11-14](https://x.com/benshandebiao/status/2121442979999297863), [article, 2026-11-21](https://x.com/benshandebiao/status/2124087461316005899)

**Q: I can't really code. Can I build one with Claude Code? What do I have to do myself?**

> **Yes.** All of Crumb Colony's code was written by Claude Code. … What you must do yourself: decide the gameplay, playtest on a phone, read the data and make the calls; click "submit for review" and "publish"; and scan the QR code and do face verification as the admin.
>
> Sources: [article, 2026-11-14](https://x.com/benshandebiao/status/2121442979999297863), [post, 2026-11-30](https://x.com/benshandebiao/status/2127323590572069043)

It also covers: company or not, game license (版号), software copyright (软著), verification (认证) vs. filing, how many mini games one person can register, running out of email addresses, review materials and rejections, the ad-revenue program (流量主), friend leaderboards and the open data context, grouped weekly leagues, analytics and the WeAnalysis free tier, and why revenue dropped.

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

## Notes

Platform rules change. Everything here reflects October–November 2026; check the WeChat admin console for current requirements. This is one developer's experience, not official documentation or legal/tax advice. Revenue figures are from one game and don't predict what another game will earn.

## The games

<img src="assets/qr-card-ants.jpg" width="49%" alt="蚂蚁搬画 (Crumb Colony) mini game card"> <img src="assets/qr-card-xiangtu.png" width="49%" alt="乡土游戏馆 (Folk Games Hall) mini game card">

Web versions: https://ants.pomodiary.com and https://youxi.pomodiary.com. Progress updates on X: [@benshandebiao](https://x.com/benshandebiao).

License: [CC BY 4.0](LICENSE).

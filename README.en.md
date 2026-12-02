# WeChat Mini Game Field Notes — an Agent Skill

[中文](README.md)

A solo developer's real experience shipping WeChat mini games ("蚂蚁搬画" / Crumb Colony and "乡土游戏馆" / Folk Games Hall), built with Claude Code under a personal (non-company) account. Ad revenue went from ¥3.65 on day one to about ¥16,000 a week a month later.

The skill collects what he wrote in articles and X posts, organized by topic, with a source link on every point:

- eligibility: company or not, game license (版号), software copyright (软著), ICP filing (备案), verification fee
- review: required materials, screenshots, the two rejections and how they were fixed
- monetization: ad-revenue program (流量主) requirements, rewarded video vs. interstitial vs. banner, real daily revenue and eCPM
- social: friend leaderboards via the open data context, the error-1026 pitfall, grouped weekly leagues, game club
- level design, using AI for coding and testing, analytics (and the WeAnalysis free-tier limit), growth and retention

Answers come in the language you ask in. The sources are mostly in Chinese.

## Install

```bash
npx skills add pomodiary/wechat-minigame-skill
```

Or copy `skills/wechat-minigame/` into your agent's skills folder. It is Markdown only: no network access, no API key.

## Notes

Platform rules change. Everything here reflects October–November 2026; check the WeChat admin console for current requirements. This is one developer's experience, not official documentation or legal/tax advice.

License: [CC BY 4.0](LICENSE).

# WeChat Mini Game Field Notes — an Agent Skill

[中文](README.md)

A solo developer's real experience shipping WeChat mini games ("蚂蚁搬画" / Crumb Colony and "乡土游戏馆" / Folk Games Hall), built with Claude Code under a personal (non-company) account. Ad revenue went from ¥3.65 on day one to about ¥16,000 a week a month later.

The author posted the whole journey on X. The how-to thread ("from registration to ad revenue") has over 700,000 views, the follow-up on the most-asked questions has 200,000, and the two together drew over 200 replies (as of 2026-12-02). Most of the questions were concrete, for example:

- How long does ICP filing (备案) take?
- Can the game go live before the filing is approved?
- I ran out of email addresses for registering mini programs. What now?
- How many mini games can one person register?
- Are WeChat verification (认证) and ICP filing the same thing?
- After signing the single-player declaration, does each update need a new filing?

This skill collects those answers by topic, with a source link on every point:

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

## The games

<table>
  <tr>
    <td align="center"><img src="assets/qr-ants.png" width="160" alt="蚂蚁搬画 小程序码"><br>蚂蚁搬画 (Crumb Colony)<br>Scan with WeChat to play</td>
    <td align="center"><img src="assets/qr-xiangtu.png" width="160" alt="乡土游戏馆 小程序码"><br>乡土游戏馆 (Folk Games Hall)<br>Scan with WeChat to play</td>
  </tr>
</table>

Web versions: https://ants.pomodiary.com and https://youxi.pomodiary.com. Progress updates on X: [@benshandebiao](https://x.com/benshandebiao).

## Notes

Platform rules change. Everything here reflects October–November 2026; check the WeChat admin console for current requirements. This is one developer's experience, not official documentation or legal/tax advice.

License: [CC BY 4.0](LICENSE).

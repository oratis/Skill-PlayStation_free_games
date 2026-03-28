---
name: ps-free-games
description: "PlayStation Plus monthly free games tracker. Use when the user mentions PS+, PlayStation Plus, PS免费游戏, PS会员游戏, 每月免费游戏, PlayStation free games, or wants to check which games are available for PS+ members this month. Triggers on: checking PS+ free games, monthly game reminders, PlayStation Plus game notifications, 'PS+本月游戏', 'PS会员可以领什么游戏'."
---

# PlayStation Plus Monthly Free Games Tracker

This skill helps PS+ Premium members stay on top of their monthly free game catalog by fetching and presenting the latest PS+ game lineup.

## How It Works

When triggered (manually or via scheduled task), this skill:

1. Searches the web for the current month's PS+ free games
2. Presents the game list with details
3. Provides direct links to claim the games

---

## Step 1: Fetch Current Month's PS+ Games

Use `WebSearch` to find the latest PS+ free games for the current month.

Search queries to try (in order of priority):
1. `PlayStation Plus free games {current month} {current year}`
2. `PS+ monthly games {current month} {current year}`
3. `PS Plus Essential Extra Premium games {current month} {current year}`

Extract the following information for each game:
- **Game title** (游戏名称)
- **Platform** (PS4 / PS5)
- **PS+ tier** (Essential / Extra / Premium)
- **Available date range** (可领取时间)
- **Genre** (游戏类型)
- **Brief description** (简介)

## Step 2: Present the Game List

Format the output as follows. Use both English and Chinese for bilingual users:

```
🎮 PlayStation Plus Free Games — {Month} {Year}
🎮 PlayStation Plus 本月免费游戏 — {Year}年{Month}月

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🆓 PS+ Essential (基础会员)

  🕹️ {Game 1}
     Platform: {PS4/PS5}  |  Genre: {genre}
     Available: {date range}
     {brief one-line description}

  🕹️ {Game 2}
     ...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⭐ PS+ Extra (升级会员) — New additions

  🕹️ {Game 1}
     ...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

👑 PS+ Premium (高级会员) — New additions

  🕹️ {Game 1}
     ...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⏰ Reminder: Don't forget to claim before {expiry date}!
⏰ 提醒：别忘了在 {expiry date} 前领取！

🔗 Claim your games: https://store.playstation.com/
```

## Step 3: Provide Actionable Tips

After presenting the list, include:

- A brief recommendation of which games are must-plays (based on web reviews/ratings if available)
- Any notable highlights (e.g., AAA titles, award winners, new releases)
- Reminder of the claim deadline

Example:
```
💡 Recommendations / 推荐:
   ⭐ {Game X} — Highly rated ({score}/10), don't miss it!
   ⭐ {Game Y} — Award-winning title, great for {genre} fans
```

## Important Rules

1. **Always search for the CURRENT month's games** — use today's date to determine the correct month and year.
2. **Verify information from multiple sources** if possible — cross-reference gaming news sites (pushsquare.com, blog.playstation.com, etc.).
3. **Clearly distinguish between PS+ tiers** (Essential / Extra / Premium) — different tiers have different game catalogs.
4. **Include the claim deadline** — PS+ Essential games are typically available from the first Tuesday of the month until the first Tuesday of the next month.
5. **Bilingual output** — present information in both English and Chinese for accessibility.
6. **If games haven't been announced yet** — let the user know when the announcement is expected (usually the last Wednesday of the prior month) and offer to check back later.
7. **Do NOT fabricate game lists** — if search results are inconclusive, say so honestly rather than guessing.

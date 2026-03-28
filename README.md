# 🎮 PS+ Free Games Tracker — Claude Code Skill

A [Claude Code](https://claude.com/claude-code) skill that automatically fetches and presents the monthly PlayStation Plus free game lineup, helping PS+ members never miss a free game.

一个 Claude Code 技能，自动获取并展示每月 PlayStation Plus 免费游戏列表，帮助 PS+ 会员不错过任何免费游戏。

## Features

- 🔍 Automatically searches for the current month's PS+ free games
- 🏷️ Categorizes games by PS+ tier (Essential / Extra / Premium)
- 🌐 Bilingual output (English & Chinese)
- ⏰ Supports monthly scheduled reminders
- 💡 Includes game recommendations and highlights
- 🔗 Provides direct links to claim games

## Installation

### 1. Copy Skill File

Copy `SKILL.md` to your Claude Code skills directory:

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/ps-free-games

# Copy the skill file
cp SKILL.md ~/.claude/skills/ps-free-games/SKILL.md
```

### 2. Set Up Monthly Reminder (Optional)

To receive automatic monthly notifications, set up a scheduled task in Claude Code:

```
You: Create a scheduled task that runs on the 1st of every month at 9am to check PS+ free games

Claude: (will create the task using the scheduled-tasks system)
```

Or manually create a scheduled task:

```bash
# Claude Code will create this under ~/.claude/scheduled-tasks/ps-free-games/
```

**Cron expression:** `0 9 1 * *` — Runs at 9:00 AM on the 1st of every month.

## Usage

### Manual Check

Just ask Claude Code in any conversation:

```
PS+本月有什么免费游戏？
```

```
What are the PS+ free games this month?
```

```
Check PlayStation Plus games for March 2026
```

### Scheduled Task

Once configured, the skill will automatically run on the 1st of each month and present:

1. A categorized list of all free games by PS+ tier
2. Platform info (PS4 / PS5)
3. Availability dates and claim deadlines
4. Game recommendations

## Example Output

```
🎮 PlayStation Plus Free Games — March 2026
🎮 PlayStation Plus 本月免费游戏 — 2026年3月

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🆓 PS+ Essential (基础会员)

  🕹️ God of War Ragnarök
     Platform: PS4/PS5  |  Genre: Action-Adventure
     Available: Mar 4 – Apr 1
     Epic Norse mythology action from Santa Monica Studio

  🕹️ Returnal
     Platform: PS5  |  Genre: Roguelike Shooter
     Available: Mar 4 – Apr 1
     Award-winning sci-fi roguelike with intense combat

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⏰ Reminder: Claim before April 1!
⏰ 提醒：别忘了在 4月1日 前领取！

🔗 Claim: https://store.playstation.com/
```

> **Note:** The games shown above are examples only. The skill fetches real data each time it runs.

## How It Works

1. The skill uses `WebSearch` to query the latest PS+ game announcements
2. It cross-references multiple sources (PlayStation Blog, PushSquare, etc.)
3. Results are formatted in a clear bilingual layout
4. If games haven't been announced yet, it tells you when to expect the announcement

## PS+ Tier Overview

| Tier | Includes |
|------|----------|
| **Essential** | ~3 monthly games to claim and keep |
| **Extra** | Everything in Essential + Game Catalog (~400 games) |
| **Premium** | Everything in Extra + Classics Catalog + Game Trials + Cloud Streaming |

## Customization

You can modify `SKILL.md` to:

- Change the output language
- Adjust the scheduled reminder time
- Add or remove information fields
- Customize the display format

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI installed
- Internet access (for web search)

## License

MIT

## Contributing

Contributions welcome! Feel free to open issues or submit pull requests.

---

Made with ❤️ for PlayStation gamers

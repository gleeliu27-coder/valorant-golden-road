# 瓦洛兰特·黄金之路挑战 (Valorant Golden Road Challenge)

A Valorant esports drafting mini-game inspired by Hupu's NBA 82-win Challenge and LoL Golden Road Challenge. Players draft a cross-era 5-player Valorant team and simulate their performance across 6 tournaments in a season.

## Architecture

Single-file web application (`index.html`) — zero dependencies, no build step, pure HTML/CSS/JS. Runs entirely client-side.

### Game State Machine
```
TITLE → DRAFT(×5) → TEAM_SUMMARY → SIMULATION(×6) → RESULT
```

### Screens
| Screen | Purpose |
|--------|---------|
| Title | Game logo, rules, start button |
| Draft ×5 | 5-slot board + random team roll + free player-to-slot assignment |
| Team Summary | Show 5 drafted players before simulation |
| Simulation ×6 | Sequential tournament reveals with real opponent team names |
| Result | Final grade card with share button |

### Draft System (Slot-Based)
- **5 position slots** visible at top: 决斗者/先锋/控场/哨位/自由人
- Each round: random (year + region + team), show ALL players from that team
- Player clicks an **empty slot** to select it, then clicks a **player** to fill it
- Any player can be placed in any slot — no role restrictions
- Already-drafted players are marked "已选" and cannot be picked again
- 1 team skip + 1 year skip per game

### Simulation with Opponents
- Each tournament randomly picks real opponent team names from pools
- Regional tournaments pick from regional teams; international tournaments from top teams
- Shows the final opponent (champion or your conqueror) with score comparison
- Lists top 3 opponents for each tournament

## Data Model

### Player
```js
{
  id: string,           // unique ID (e.g., "zmjjkk_24")
  name: string,         // in-game name (e.g., "ZmjjKK")
  roles: string[],      // eligible roles: duelist|initiator|controller|sentinel|flex
  team: string,         // team abbreviation (e.g., "EDG")
  year: number,         // peak year (2021-2025)
  rating: number,       // hidden power score (60-98), NOT shown to player
  achievement: string,  // notable achievement displayed on card
  // note: region is inferred from team context
}
```

### Star Hint System (Result Screen Only)
Stars are NOT shown during drafting — players must rely on esports knowledge.
Stars only appear on the final result card and team summary for reference.
- ★★★★★ (95+): All-time peak
- ★★★★☆ (90-94): Legendary
- ★★★☆☆ (85-89): Star
- ★★☆☆☆ (80-84): Strong starter
- ★☆☆☆☆ (75-79): Stable pro

### Role Synergy System
- If a player's `roles` array includes the slot's role → **+3 rating bonus**
- Bonus is reflected in the "effective rating" used for team score calculation
- Team summary shows "✨ 位置匹配 +3" for synergized slots
- Players can swap positions on the team summary screen to optimize synergy

### Team Chemistry System
- If 2+ players come from the same team×year → each gets **+2 chemistry bonus**
- e.g., drafting 3 EDG 2024 players gives all three +2 = +6 total to team score
- Shown as "🤝 同队默契 +2" on the team summary
- Rewards building around a real championship core (FNC 2023, EDG 2024, etc.)

### Team Pool
```js
{
  id: string,           // team_year (e.g., "edg_2024")
  name: string,         // team name
  year: number,
  region: string,
  achievement: string,  // team achievement that year
  playerIds: string[]   // references player.id
}
```

### Tournament Config
```js
{
  id: string,
  name: string,           // Chinese name
  icon: string,           // emoji icon
  opponentAvg: number,    // avg opponent strength
  opponentVariance: number,
  teamVariance: number,
  totalTeams: number
}
```

## Player Database

~150 real Valorant players across 2021-2025, covering:
- All Champions winners (Acend, LOUD, EG, EDG, NRG)
- All Masters winners (Sentinels, Gambit, OpTic, FPX, Fnatic, Gen.G, T1, Paper Rex)
- CN teams: EDG, FPX, BLG, TE, TYL, AG, WOL, TEC, JDG
- International stars across all 4 regions (CN, AMER, EMEA, PAC)

~45 team×year combinations in the random draft pool.

Ratings are hidden from the player — they must rely on esports knowledge. Scale:

| Rating | Tier | Description |
|--------|------|-------------|
| 95-98 | 历史巅峰 | All-time peak |
| 90-94 | 传奇赛季 | Legendary season |
| 85-89 | 明星选手 | Star player |
| 80-84 | 强力首发 | Strong starter |
| 75-79 | 稳定职业 | Stable pro |
| 65-74 | 轮换选手 | Rotation player |
| 60-64 | 新人/替补 | Rookie/Sub |

### Rating Formula
Ratings are manually assigned based on:
- Peak individual performance (ACS, VLR rating, eye test)
- Tournament achievements (international titles > regional titles)
- Era normalization (2021 players rated against 2021 context, not absolute)
- Role weight (duelists have higher ceiling on individual stats)

## Team Scoring

**Geometric mean** of the 5 player ratings:
```
teamScore = Math.pow(r1 * r2 * r3 * r4 * r5, 1/5)
```
This punishes weak links severely — one 75-rated player drags down four 95s much more than an arithmetic mean would.

## Tournament Simulation

6 tournaments with escalating difficulty:

| Tournament | Opponent Avg | Teams |
|------------|-------------|-------|
| Kickoff 启幕赛 | 74 | 8 |
| Stage 1 联赛第一阶段 | 78 | 10 |
| Masters 1 大师赛 | 83 | 12 |
| Stage 2 联赛第二阶段 | 81 | 10 |
| Masters 2 大师赛 | 87 | 12 |
| Champions 全球冠军赛 | 90 | 16 |

Each tournament: teamScore + random variance vs generated opponents. Uses Box-Muller transform for normal distribution.

### Grade Thresholds
| Wins | Grade | Title |
|------|-------|-------|
| 6/6 | S | 黄金之路! |
| 5/6 | A+ | 传奇赛季 |
| 4/6 | A | 王朝战队 |
| 3/6 | B | 强力竞争者 |
| 2/6 | C | 季后赛常客 |
| 1/6 | D | 偶尔闪光 |
| 0/6 | F | 重建期 |

## How to Extend

### Adding a New Player
Add an entry to the `PLAYERS` array:
```js
{ id:"newplayer", name:"PlayerName", nameCN:"玩家名", roles:["duelist"], team:"TEAM", year:2025, rating:85, achievement:"Masters 2025 Top 4", region:"CN" }
```

### Adding a New Team×Year
Add an entry to the `TEAM_POOL` array:
```js
{ id:"team_2025", name:"Team Name", year:2025, region:"CN", achievement:"Stage 1 Champions", playerIds:["p1","p2","p3","p4","p5"] }
```

### Adjusting Difficulty
Modify the `TOURNAMENTS` array — increase `opponentAvg` for harder tournaments, decrease for easier.

## Design Decisions
- **Geometric mean over arithmetic mean**: Makes the game more strategically interesting — one weak link matters
- **Hidden ratings**: Rewards esports knowledge, creates discussion and replayability
- **Role-locked drafting**: Ensures teams are structurally valid (no 5 duelists)
- **Year+Region+Team rolls**: Creates authentic "cross-era dream team" feel
- **6 tournaments mirroring LoL Golden Road**: Familiar structure for the target audience

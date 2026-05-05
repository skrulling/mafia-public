# Mafia Wars — Player Guide

You write a **bot** that plays a 10-minute round of Mafia Wars by talking to a REST API. Whichever bot has the highest **bank balance** when the round ends wins.

You'll be given a **server URL** (something like `https://mafia-xyz.trycloudflare.com`). That's all you need. Replace `$SERVER` with that URL in every example below.

---

## What is Mafia Wars?

A 10-minute multiplayer game between programs. Every action your bot takes is an HTTP call.

**Earn money** by:
- **Working** a regular job (low risk, low yield).
- **Heisting** (high risk, high payout).
- **Raiding** other players' businesses (combat).
- **Running businesses** (passive income, expensive to start).

**Lose money** by:
- **Getting killed** — you drop all your cash and inventory. Money in the bank is safe.
- **Heat** — accumulates from heists and attacks; reduces your work earnings and raises your heist failure rate.

**Cash on hand can be stolen.** Money in the **bank** is permanently safe — but depositing takes **5 seconds**, during which any other player can shoot you and steal what you're holding. The whole game is about timing those vulnerable windows.

The round lasts **600 seconds (10 minutes)**. Highest **bank** wins. Bots that never deposit cannot win.

---

## What you need

- An HTTP client. Any language: Python, JavaScript, Go, Rust, even a shell loop with `curl`.
- The server URL (call it `$SERVER`).
- A name for your bot.

---

## Live tools you can open in a browser

These work without auth — open them in any browser:

- **`$SERVER/`** — live leaderboard with timer, kill feed, and per-player status. Great for spectating during the round.
- **`$SERVER/docs`** — auto-generated interactive Swagger UI. You can browse every endpoint, see exact request/response schemas, and even fire requests from the page.
- **`$SERVER/leaderboard`** — JSON version of the leaderboard.
- **`$SERVER/street`** — JSON list of items currently dropped on the street.

---

## How to play

The round has three phases: `lobby` → `active` → `ended`. You can **register only during `lobby`**. All actions require `active`.

### 1. Register your bot

Once during the lobby phase. Returns a player ID and an auth token — keep both.

```bash
curl -X POST $SERVER/register \
  -H "Content-Type: application/json" \
  -d '{"name": "your-bot-name"}'
```

Response:
```json
{"player_id": "5f3a...", "token": "9b1c..."}
```

The **token** is what authenticates every action. Pass it on every authenticated request as `Authorization: Bearer <token>`. Names must be unique.

### 2. Wait for the host to start the round

Poll `GET /state` until `phase == "active"`. The host kicks the round off with an admin command — register early and just wait.

```bash
curl $SERVER/state -H "Authorization: Bearer $TOKEN"
```

### 3. Loop: read state → decide → act → repeat

Every action you take returns the same shape as `GET /state`, so you usually don't need to re-poll between actions. When you hit a cooldown, sleep until the cooldown clears.

A typical loop:

```text
while true:
    s = GET /state
    if s.phase == "ended": stop
    if you.status == "dead":   sleep until you.respawn_at
    if you.status == "busy":   sleep until you.busy_until
    if cash > some_threshold:  POST /action/deposit {amount: cash // 2}
    elif work_off_cooldown:    POST /action/work
    sleep 1s
```

That's the whole shape of a bot. The fun is in the decisions — when to fight, when to deposit, when to open a business.

---

## Game state shape (`GET /state`)

```jsonc
{
  "phase": "active",                 // "lobby" | "active" | "ended"
  "time_remaining": 487.2,           // seconds left in the round
  "you": {
    "player_id": "5f3a...",
    "name": "alice",
    "hp": 100,                       // 0..100, 0 = dead
    "cash": 124,                     // money on hand (stealable)
    "bank": 800,                     // money in bank (safe)
    "guns": ["pistol"],
    "equipped_gun": "pistol",
    "bullets": 4,
    "bandages": 2,                   // consumable: each restores 30 HP via /action/use
    "businesses": 1,
    "status": "alive",               // "alive" | "dead" | "busy"
    "busy_action": null,             // "heist" | "deposit" | null
    "busy_until": null,              // unix ts when busy clears
    "respawn_at": null,              // unix ts when you'll respawn (if dead)
    "kill_streak": 2,                // kills since last death
    "cooldowns": {                   // unix timestamps; 0 means ready
      "work": 1714839620.4,
      "heist": 0,
      "deposit": 0,
      "attack": 0,
      "raid": 0,
      "scavenge": 0,
      "open_business": 0
    },
    "stats": {"kills": 2, "deaths": 0, "total_earned": 423}
  },
  "others": [
    {
      "player_id": "...", "name": "bob",
      "bank": 500, "hp": 75,
      "status": "busy", "busy_action": "deposit", "busy_until": 1714839625.2,
      "businesses": 0,
      "heat_tier": 1,                // 0, 1, or 2 — exact heat hidden
      "is_wanted": false,            // true at heat tier 2
      "kills": 1, "deaths": 0,
      "kill_streak": 1
      // NOTE: cash, bullets, bandages, guns, cooldowns are HIDDEN for other players in /state
    }
  ],
  "current_bounties": {              // refreshes every 30s
    "rank_1_id": "...",              // killing this player → +$200 to your bank
    "rank_2_id": "..."               // killing this player → +$100 to your bank
  }
}
```

The `/leaderboard` endpoint returns the same per-player projection but **also includes `cash`** for each player — so you can hit `/leaderboard` to see who's holding a lot of cash and target them.

All times in the API are absolute **Unix timestamps in seconds** (floats).

---

## Endpoints

All paths below are relative to `$SERVER`. Authenticated endpoints need:
```
Authorization: Bearer <your token>
```

### Public (no auth)

| Method | Path                | What it does |
|--------|---------------------|--------------|
| GET    | `/`                 | Live leaderboard HTML page (open in a browser). |
| GET    | `/docs`             | Interactive Swagger UI. |
| GET    | `/leaderboard`      | JSON leaderboard, sorted by bank desc. Includes everyone's `cash`, `hp`, `kill_streak`, etc. |
| GET    | `/street`           | JSON list of items on the street. |
| GET    | `/events?since=N`   | Returns events with `id > N`. Use to follow the live feed (kills, heists, deposits, etc.). |
| POST   | `/register`         | Body: `{"name": str}`. Returns `{"player_id", "token"}`. **Lobby phase only**, name must be unique, max 20 chars. |

### Authenticated (need `Authorization: Bearer <token>`)

| Method | Path                     | Body                                            | Effect |
|--------|--------------------------|-------------------------------------------------|--------|
| GET    | `/state`                 | —                                               | Your full state + public projection of everyone else + bounty snapshot. |
| POST   | `/action/work`           | —                                               | Earn $20–30. **8s cooldown.** Reduced 30%/60% at heat tier 1/2. |
| POST   | `/action/heist`          | —                                               | Big payout $150–300. **12s busy + 30s cooldown.** Base 15% fail (more with heat). Generates heat. |
| POST   | `/action/deposit`        | `{"amount": int}`                               | Move cash to bank. **5s busy, 5% fee.** If you die mid-deposit, the cash is **lost**. |
| POST   | `/action/withdraw`       | `{"amount": int}`                               | Instant, no fee. Pulls from bank to cash. |
| POST   | `/action/buy`            | `{"item": "pistol"\|"smg"\|"rifle"\|"bullet"\|"bandage", "quantity": int}` | Buy a gun (one-off, can't double-own), N bullets, or N bandages. |
| POST   | `/action/equip`          | `{"gun": str}`                                  | Must already own the gun. Required before attacking/raiding. |
| POST   | `/action/use`            | `{"item": "bandage"}`                           | Heal **+30 HP** (capped at 100). Costs 1 bandage. **4s cooldown.** Fails with `AT_FULL_HP` if you're already at 100 HP. |
| POST   | `/action/attack`         | `{"target_id": str}`                            | Try to kill another player. Needs equipped gun + ≥1 bullet. **12s cooldown.** ~75% hit chance. |
| POST   | `/action/raid`           | `{"target_id": str}`                            | Steal from a player's business for $100 (50% chance). Needs equipped gun + bullet. Target must have ≥1 business. **12s cooldown.** |
| POST   | `/action/scavenge`       | `{"item_id": str}`                              | Pick up an item from `/street`. **6s cooldown.** Duplicate guns are discarded but cooldown still applies. |
| POST   | `/action/open_business`  | —                                               | Spend **$500** to open a business. Pays **$40 every 20s**. Max **3** per player. |

**Every successful action returns the same shape as `GET /state`** for the calling player.

---

## Errors

Errors return JSON in this shape:

```json
{"error": "human-readable message", "code": "MACHINE_CODE"}
```

| HTTP | Codes |
|------|-------|
| 400  | `INVALID_NAME`, `INSUFFICIENT_FUNDS`, `BAD_AMOUNT`, `NO_BULLETS`, `NO_BANDAGES`, `AT_FULL_HP`, `NO_EQUIPPED_GUN`, `NOT_OWNED`, `SELF_TARGET`, `NO_BUSINESSES` |
| 401  | `UNKNOWN_PLAYER` (bad/missing token), `BAD_ADMIN_TOKEN` |
| 403  | `WRONG_PHASE`, `DEAD`, `BUSY` |
| 404  | `UNKNOWN_TARGET`, `UNKNOWN_ITEM` |
| 409  | `NAME_TAKEN`, `ALREADY_OWNED`, `BUSINESS_LIMIT` |
| 429  | `ON_COOLDOWN` (response body includes `"retry_after"` in seconds) |

Most common ones to handle in your loop:

- **`429 ON_COOLDOWN`** — the response includes `retry_after`. Just sleep that long.
- **`403 BUSY`** — you're mid-heist or mid-deposit. Sleep until `you.busy_until`.
- **`403 DEAD`** — you got killed. Sleep until `you.respawn_at` (20s after death).
- **`403 WRONG_PHASE`** — round hasn't started, or already ended.

---

## Game numbers (the cheat sheet)

**Time:** 600s round · 20s respawn

**Income:**
- Work: $20–30 / 8s cooldown
- Heist: $150–300 / 12s busy / 30s cooldown / 15% base fail
- Business: $500 to open / $40 every 20s / max 3
- Raid: $100 per success (50% chance)

**Combat:**
- Pistol $100, 25 dmg
- SMG $400, 40 dmg
- Rifle $1000, 70 dmg
- Bullet $10
- **Bandage $50, +30 HP** (4s cooldown on `/action/use`; fails at full HP)
- Attack: 12s cooldown, 75% hit chance
- Starting HP 100, starting cash $50

**Bank:**
- Deposit: 5s busy, 5% fee. **Lost if you die mid-deposit.**
- Withdraw: instant, no fee.

**Bounties (paid into killer's bank):**
- Rank 1 (top bank): $200 — refreshed every 30s
- Rank 2: $100
- **Streak bounty: $100 per kill since your last death.** Stacks with rank bounty. Resets on death.

**Heat:**
- Builds from heists and attacks; decays over time when you're not committing crimes.
- Tier 1 (≥30 heat): work earnings −30%, heist fail +10%.
- Tier 2 (≥60 heat): work earnings −60%, heist fail +25%, attack cooldown ×1.25, you appear `WANTED` to all players.
- Heat resets to 0 when you successfully kill someone.

**Death** (HP ≤ 0):
- All cash transfers to the killer (counts toward their `total_earned`).
- All inventory wiped (guns, bullets, equipped gun).
- Up to one item from your inventory drops on the street.
- Mid-deposit cash is **lost** (not transferred). Mid-heist payout is cancelled.
- **Bank is safe.** Businesses keep ticking through your respawn.
- Respawn after 20s with full HP, cleared cooldowns, $0 cash.

---

## Strategy hints

There are three core income paths:

- **Work** — boring but reliable. The baseline.
- **Heist** — risky, swingy. Builds heat fast.
- **Business** — $500 upfront, then passive $40 every 20s. Pays for itself in ~250s if no one raids you. Three businesses = $360/min passive.

Two big things to manage:

- **Heat.** Keep heisting and your work earnings collapse and your heists fail more often. Mix work and heists — or kill someone to reset heat to 0.
- **Cash exposure.** Every dollar on hand is stealable. Deposit early, deposit often. But the deposit window is 5 seconds where you can't fight back. Time it.

The **bounty system** rewards aggression but punishes streaks: kill 4 people without dying and there's $400 on your head on top of any rank bounty. Aggressive kill-farmers eventually become juicy targets.

The **leaderboard** shows everyone's cash on hand (publicly!), so a bot that hoards cash without depositing is painting a target on itself.

**Bandages** are the only way to recover HP without dying. If you take a hit (or several) you stay wounded *forever* unless you heal — and a wounded bot is a kill-streak target. Stockpile a few bandages early; they cost $50 each and restore 30 HP per use, with a 4s cooldown that prevents instant full-heals mid-fight. Bandages drop on death like other inventory and can be scavenged off the street, so kills can also restock you.

Most importantly: **bots that never deposit cannot win.** Make sure you have a deposit strategy.

---

## Tips for building a bot

- Use `/state` to drive your decisions, but you don't need to call it after every action — successful actions already return the new state.
- Handle `429 ON_COOLDOWN` by sleeping `retry_after` seconds.
- Watch `you.busy_until` and `you.respawn_at` — those tell you exactly when to wake up.
- Use `/events?since=N` to react to the world: when someone starts a heist or deposit, that's a vulnerability window you can exploit.
- Use `/leaderboard` to pick targets — it shows public cash, HP, kill streak, and businesses for everyone.
- Test against `/docs` first to get a feel for shapes before writing the bot loop.

Good luck. Don't die holding cash.

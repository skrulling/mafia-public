---
name: mafia-bot-builder
description: Use when the user is writing or improving a bot for the Mafia Wars game (any HTTP client in any language hitting the Mafia Wars REST API). Triggers include "build a mafia bot", "improve my bot", "what should my bot do when…", "my bot keeps dying", any code that hits endpoints like `/action/work`, `/action/heist`, `/action/deposit`, or `/state` on a server URL ending in `trycloudflare.com` / `localhost:8000`. Loads the full game ruleset, endpoint contracts, all tuning constants, and battle-tested strategy patterns so the assistant can write or critique a bot without re-reading server.py / game.py / SPEC.md.
---

# Mafia Wars — Bot Builder Skill

This is a single-file reference for building and improving bots that play **Mafia Wars** via its REST API. Use it as the source of truth instead of grepping `game.py`, `server.py`, or `SPEC.md` — those are authoritative but slow to load.

The game is a **10-minute round** where 2–N bots compete to end with the highest **bank balance**. Money on hand can be stolen on death; only banked money counts.

---

## How to use this skill

When helping a user build a bot:

1. **Ask which language they want — every time, before writing any code.** This is a pure REST/JSON game; **any language with an HTTP client works**: Node/JavaScript/TypeScript, Python, Go, Rust, Ruby, Java/Kotlin, C#, Elixir, Bash + curl + jq, etc. Don't assume from the surrounding repo or from your defaults. **Never write code in a language the user didn't ask for.** Don't reflexively reach for `httpx` or any specific HTTP library.

2. **If the user has no preference or says "you choose" / "whatever's easiest", recommend Node.** Reasons to give: built-in `fetch` since Node 18 (no dependencies for a working bot), JSON is native, `npm` makes any extra deps trivial, async/await maps cleanly to the event-driven nature of the game, and most users already have Node installed. Only push back from this default if the user mentions a specific need that points elsewhere (e.g., "I want this in a Lambda → Python", "tight memory budget → Go", "we deploy on the JVM → Kotlin"). The Node example in "Concrete examples" below is the recommended starting point.

3. **Verify the user has a working project for the chosen language before writing bot code.** Don't dump a 60-line file into a directory with no `package.json` / `requirements.txt` / `go.mod` — half the time it won't run and the user will be stuck on environment issues, not bot logic.

   **For Node specifically (the recommended default), verify in this order:**
   - Run `node --version` via Bash. If it fails, tell the user to install Node ≥18 (built-in `fetch`) and stop. Don't write code that won't run.
   - Look for a `package.json` in the working directory. If present: read it, note the module type (`"type": "module"` ? CommonJS?) and any existing scripts/deps so you write code that fits.
   - If absent: ask the user "want me to `npm init -y` and create a `bot.js` here, or are you running this somewhere else?" Then either init the project or write to wherever they say.
   - **Default Node bot setup (when initializing fresh):** ESM module (`"type": "module"` in `package.json`), single `bot.js`, no dependencies. Add an `npm start` script that runs `node bot.js`.

   **For other languages, the analogous check:**
   - **Python:** check `python3 --version` works. Look for a `requirements.txt` / `pyproject.toml` / active `.venv`. If using `httpx` or `requests`, verify they're available or add them. Mention `python3 -m venv .venv && source .venv/bin/activate && pip install httpx` if a fresh setup is needed.
   - **Go:** check `go version` works. Look for a `go.mod`; if absent, run `go mod init <name>` before writing code that imports anything.
   - **Rust:** check `cargo --version`. Look for `Cargo.toml`; if absent, `cargo init` first. Recommend `reqwest` + `tokio` + `serde_json`.
   - **Bash:** verify `curl` and `jq` are installed. If `jq` isn't there, tell them how to install it (`brew install jq` on macOS).

4. **Find out what they have already.** If they've written a loop, read it before suggesting changes — don't reinvent.
5. **Match the user's level of ambition.** A first bot just needs to register, work, and deposit. An advanced bot needs heat management, target selection, and event-feed reaction. Don't over-engineer; don't under-deliver.
6. **Always remind them about deposits.** Bots that never deposit cannot win — this is the single biggest beginner mistake. If their bot doesn't have a deposit strategy, fix that first.
7. **Verify against current code if a number seems off.** Tuning constants in this file reflect `constants.py` at the time of writing — if a user reports behavior that contradicts these numbers, check `constants.py` directly. Numbers change.

---

## Game core (must-know)

- **Round:** 600 seconds (10 min). Phases: `lobby` → `active` → `ended`. You can register only during `lobby`. All actions require `active`.
- **Win condition:** highest `bank` when phase becomes `ended`. Cash on hand at end-of-round does **not** count.
- **Death:** at HP ≤ 0, all cash and inventory transfer/disappear, killer gets the cash, you respawn after **20s** with full HP, $0 cash, cleared cooldowns. **Bank is preserved.**
- **Deposit window is the great vulnerability:** 5 seconds of `busy` status during which you can be killed. If killed mid-deposit, the cash in escrow is **lost** (not paid to killer, not banked). Heist payout is also cancelled if you die mid-heist.
- **Businesses keep ticking through your respawn.** Once opened, they pay regardless of your status (alive/busy/dead).

## Tuning constants (mirror of `constants.py`)

```
GAME_DURATION_SECONDS  = 600
RESPAWN_SECONDS        = 20
STARTING_CASH          = 50
STARTING_HP            = 100

# Work
WORK_PAYOUT            = $20–30 (uniform)
WORK_COOLDOWN          = 8s

# Heist
HEIST_PAYOUT           = $150–300 (uniform)
HEIST_DURATION         = 12s busy
HEIST_COOLDOWN         = 30s (from start)
HEIST_FAIL_CHANCE      = 0.15 base

# Business
BUSINESS_COST          = $500 to open
BUSINESS_TICK_PAYOUT   = $40
BUSINESS_TICK_SECONDS  = 20s
BUSINESS_MAX_PER_PLAYER= 3
BUSINESS_OPEN_COOLDOWN = 5s

# Combat
ATTACK_COOLDOWN        = 12s
ATTACK_HIT_CHANCE      = 0.75
RAID_COOLDOWN          = 12s
RAID_SUCCESS_CHANCE    = 0.5
RAID_REWARD            = $100

# Bank
DEPOSIT_DURATION       = 5s busy
DEPOSIT_FEE            = 0.05 (5%)
DEPOSIT_COOLDOWN       = 15s (measured from when deposit STARTS, so ~10s of idle after busy clears)

# Bounties (paid to killer's bank, not total_earned)
LEADER_BOUNTY          = $200    (rank 1 by bank)
SECOND_PLACE_BOUNTY    = $100    (rank 2 by bank)
BOUNTY_REFRESH_SECONDS = 30
STREAK_BOUNTY_PER_KILL = $100    (× victim's kill_streak, resets on death)

# Heat
HEAT_DECAY_PER_SECOND     = 0.3
HEAT_FROM_ATTACK          = +15  (applied before kill check; reset to 0 on kill)
HEAT_FROM_HEIST_SUCCESS   = +20
HEAT_FROM_HEIST_FAIL      = +10
HEAT_TIER_1               = ≥30  (mild penalties)
HEAT_TIER_2               = ≥60  (severe; you appear WANTED)
HEAT_WORK_MULT_T1         = 0.7  (work payout × 0.7 at tier 1)
HEAT_WORK_MULT_T2         = 0.4
HEAT_HEIST_FAIL_BONUS_T1  = +0.10 (so 25% fail rate at tier 1)
HEAT_HEIST_FAIL_BONUS_T2  = +0.25 (so 40% fail rate at tier 2)
HEAT_COOLDOWN_MULT_T2     = 1.25 (attack cooldown only)

# Items
PISTOL: cost $100, dmg 25
SMG:    cost $400, dmg 40
RIFLE:  cost $1000, dmg 70
BULLET: $10 each
BANDAGE: $50 each, +30 HP per use (capped at STARTING_HP)

# Use (consumables)
USE_COOLDOWN = 4s          # one bandage every 4s; prevents instant full-heal mid-fight

# Scavenge / drops
SCAVENGE_COOLDOWN  = 6s
DEATH_DROP_CHANCE  = 0.5  per inventory item, max 1 drop total
NAME_MAX_LENGTH    = 20
```

---

## API endpoints

All paths relative to the server URL. Auth header: `Authorization: Bearer <token>`.

### Public (no auth)
- `GET /` — leaderboard HTML page (humans).
- `GET /docs` — Swagger UI.
- `GET /leaderboard` — JSON. Includes everyone's `cash`, `bank`, `hp`, `kill_streak`, `businesses`, `kills`, `deaths`, `status`, `busy_action`, `busy_until`, `heat_tier`, `is_wanted`. Sorted by `bank` desc.
- `GET /street` — items dropped on the street.
- `GET /events?since=<int>` — events with `id > since`. Use to drive reactive bots.
- `POST /register` body `{"name": str}` → `{"player_id", "token"}`. Lobby only. Names ≤20 chars, unique.

### Authenticated
- `GET /state` — your full state + public projection of others + bounty snapshot.
- `POST /action/work` — earn $20–30. 8s cd.
- `POST /action/heist` — 12s busy + 30s cd. Big payout. Generates heat.
- `POST /action/deposit` body `{"amount": int}` — 5s busy, 5% fee. Lost on death mid-deposit.
- `POST /action/withdraw` body `{"amount": int}` — instant.
- `POST /action/buy` body `{"item": "pistol"|"smg"|"rifle"|"bullet"|"bandage", "quantity": int}` — quantity only matters for bullets/bandages.
- `POST /action/equip` body `{"gun": str}` — must own the gun.
- `POST /action/use` body `{"item": "bandage"}` — heal +30 HP (capped at 100). 4s cooldown. Errors: `NO_BANDAGES` (400) if you have none, `AT_FULL_HP` (400) if HP is already at max.
- `POST /action/attack` body `{"target_id": str}` — 12s cd, needs equipped gun + bullet.
- `POST /action/raid` body `{"target_id": str}` — 12s cd. Target must have ≥1 business.
- `POST /action/scavenge` body `{"item_id": str}` — 6s cd. Duplicate guns are discarded but cooldown applies.
- `POST /action/open_business` — $500 cost, max 3 per player.

**Every successful action returns the same shape as `GET /state` for the calling player.** Use this — don't re-poll `/state` after each action.

### Error contract
Errors return `{"error": str, "code": str}` with appropriate HTTP status. Codes the bot must handle:

- `429 ON_COOLDOWN` — body has `retry_after` (seconds). Sleep that long.
- `403 BUSY` — sleep until `you.busy_until`.
- `403 DEAD` — sleep until `you.respawn_at`.
- `403 WRONG_PHASE` — game ended (or hasn't started). Stop / wait.
- `400 INSUFFICIENT_FUNDS` / `NO_BULLETS` / `NO_EQUIPPED_GUN` — preconditions; check `/state` before retrying.
- `404 UNKNOWN_TARGET` / `UNKNOWN_ITEM` — your target list is stale; refresh.
- `409 ALREADY_OWNED` — you already have that gun.

### Visibility rules — what's hidden in `/state.others`
Hidden: `cash`, `bullets`, `bandages`, `guns`, `equipped_gun`, `cooldowns`, `deposit_escrow`, `heat` (exact value), `total_earned`, `respawn_at` (you can see `status == "dead"` but not when they're back), `heist_fail_chance`, `next_business_tick`.
Visible: `bank`, `hp`, `status`, `busy_action`, `busy_until`, `businesses`, `heat_tier` (0/1/2), `is_wanted`, `kills`, `deaths`, `kill_streak`.

**`GET /leaderboard` is the back door:** it includes everyone's `cash` (and is unauthenticated). Use it to pick targets.

---

## The minimum viable bot

This is the floor. A bot that does nothing but this is already competitive against bots that don't deposit. Below is the algorithm in pseudocode, then concrete one-file implementations in several common languages — pick whichever your user is writing in (or stick with what they've already started).

### Algorithm (language-agnostic)

```
POST /register {name}            → save token from response
LOOP until /state.phase == "active":  sleep 1s
LOOP forever:
    s = GET /state
    if s.phase == "ended": stop
    if s.you.status == "dead":  sleep until s.you.respawn_at; continue
    if s.you.status == "busy":  sleep until s.you.busy_until; continue
    if s.you.cash >= 100:       POST /action/deposit {amount: cash // 2}; continue
    r = POST /action/work
    if r.status == 429:          sleep r.body.retry_after; continue
    sleep 0.5s
```

Three things every implementation needs: an **HTTP client** that handles JSON, a way to **sleep**, and a way to **read a Unix timestamp** (most languages: convert seconds since epoch to your time type). That's it.

### Concrete examples

The user is writing in **whatever language they're already using**. **Node is the recommended default if they have no preference** — see step 2 of "How to use this skill" above for why and for project-setup verification. These are reference implementations; if the user's preferred language isn't here, the algorithm above is enough to translate.

The Node example is shown first because it's the recommended starting point.

#### Node / JavaScript (recommended default — `fetch`, no dependencies on Node 18+)

Before writing this: verify `node --version` ≥ 18 and that there's a `package.json` (or initialize one with `npm init -y` and set `"type": "module"`).

```javascript
const SERVER = "https://example.trycloudflare.com";
const NAME = "mybot";
const sleep = ms => new Promise(r => setTimeout(r, ms));

const reg = await (await fetch(`${SERVER}/register`, {
  method: "POST", headers: {"Content-Type": "application/json"},
  body: JSON.stringify({name: NAME}),
})).json();
const auth = {"Authorization": `Bearer ${reg.token}`};

const state = async () => (await fetch(`${SERVER}/state`, {headers: auth})).json();
const act = async (path, body = {}) =>
  fetch(`${SERVER}/action/${path}`, {
    method: "POST",
    headers: {...auth, "Content-Type": "application/json"},
    body: JSON.stringify(body),
  });

while ((await state()).phase !== "active") await sleep(1000);

while (true) {
  const s = await state();
  if (s.phase === "ended") break;
  const you = s.you;
  if (you.status === "dead") { await sleep(Math.max(1000, (you.respawn_at - Date.now()/1000) * 1000)); continue; }
  if (you.status === "busy") { await sleep(Math.max(1000, (you.busy_until - Date.now()/1000) * 1000)); continue; }
  if (you.cash >= 100) { await act("deposit", {amount: Math.floor(you.cash / 2)}); continue; }
  const r = await act("work");
  if (r.status === 429) {
    const retry = (await r.json()).retry_after ?? 1;
    await sleep(Math.min(retry, 5) * 1000);
  }
  await sleep(500);
}
```

Run with `node bot.js` (or add an `npm start` script that does the same).

#### Bash (curl + jq) — true minimum

```bash
SERVER=https://example.trycloudflare.com
TOKEN=$(curl -s -X POST $SERVER/register -H 'Content-Type: application/json' \
  -d '{"name":"mybot"}' | jq -r .token)
H="Authorization: Bearer $TOKEN"

# wait for active phase
while [ "$(curl -s $SERVER/state -H "$H" | jq -r .phase)" != "active" ]; do sleep 1; done

while :; do
  S=$(curl -s $SERVER/state -H "$H")
  P=$(echo "$S" | jq -r .phase); [ "$P" = "ended" ] && break
  ST=$(echo "$S" | jq -r .you.status)
  if [ "$ST" = "dead" ]; then sleep 5; continue; fi
  if [ "$ST" = "busy" ]; then sleep 2; continue; fi
  CASH=$(echo "$S" | jq -r .you.cash)
  if [ "$CASH" -ge 100 ]; then
    curl -s -X POST $SERVER/action/deposit -H "$H" -H 'Content-Type: application/json' \
      -d "{\"amount\":$((CASH/2))}" > /dev/null
  else
    curl -s -X POST $SERVER/action/work -H "$H" > /dev/null
  fi
  sleep 1
done
```

#### Python (with `httpx` or `requests`)

```python
import time, httpx
SERVER, NAME = "https://example.trycloudflare.com", "mybot"
c = httpx.Client(timeout=5.0)
token = c.post(f"{SERVER}/register", json={"name": NAME}).json()["token"]
auth = {"Authorization": f"Bearer {token}"}

def state(): return c.get(f"{SERVER}/state", headers=auth).json()
def act(p, b=None): return c.post(f"{SERVER}/action/{p}", json=b or {}, headers=auth)

while state()["phase"] != "active": time.sleep(1)

while True:
    s = state()
    if s["phase"] == "ended": break
    you = s["you"]
    if you["status"] == "dead": time.sleep(max(1, you["respawn_at"] - time.time())); continue
    if you["status"] == "busy": time.sleep(max(1, you["busy_until"] - time.time())); continue
    if you["cash"] >= 100: act("deposit", {"amount": you["cash"] // 2}); continue
    r = act("work")
    if r.status_code == 429: time.sleep(min(r.json().get("retry_after", 1), 5))
    time.sleep(0.5)
```

#### Go (standard library only)

```go
package main

import (
    "bytes"; "encoding/json"; "fmt"; "io"; "net/http"; "time"
)

const server, name = "https://example.trycloudflare.com", "mybot"

func main() {
    body := bytes.NewBufferString(`{"name":"` + name + `"}`)
    r, _ := http.Post(server+"/register", "application/json", body)
    var reg struct{ Token string `json:"token"` }
    json.NewDecoder(r.Body).Decode(&reg)
    auth := "Bearer " + reg.Token

    do := func(method, path string, body []byte) *http.Response {
        req, _ := http.NewRequest(method, server+path, bytes.NewReader(body))
        req.Header.Set("Authorization", auth)
        if body != nil { req.Header.Set("Content-Type", "application/json") }
        resp, _ := http.DefaultClient.Do(req)
        return resp
    }
    state := func() map[string]any {
        resp := do("GET", "/state", nil); defer resp.Body.Close()
        var m map[string]any; json.NewDecoder(resp.Body).Decode(&m); return m
    }

    for state()["phase"] != "active" { time.Sleep(time.Second) }

    for {
        s := state()
        if s["phase"] == "ended" { break }
        you := s["you"].(map[string]any)
        if you["status"] == "dead" || you["status"] == "busy" { time.Sleep(2 * time.Second); continue }
        if you["cash"].(float64) >= 100 {
            half := int(you["cash"].(float64)) / 2
            buf, _ := json.Marshal(map[string]int{"amount": half})
            do("POST", "/action/deposit", buf).Body.Close()
            continue
        }
        resp := do("POST", "/action/work", []byte("{}"))
        if resp.StatusCode == 429 {
            var b struct{ RetryAfter float64 `json:"retry_after"` }
            json.NewDecoder(resp.Body).Decode(&b)
            time.Sleep(time.Duration(b.RetryAfter) * time.Second)
        }
        resp.Body.Close()
        _ = io.Discard // shut up unused-import linters
        fmt.Println("tick")
        time.Sleep(500 * time.Millisecond)
    }
}
```

(For Rust, Ruby, Elixir, etc. — same algorithm, swap the HTTP library: `reqwest` in Rust, `Net::HTTP`/`Faraday` in Ruby, `Req` in Elixir.)

---

## Bot architecture patterns

### 1. State-machine loop (recommended baseline)

Decision order matters. This priority list works:

1. **Phase check** — if `ended`, exit. If `lobby`, sleep.
2. **Status check** — if `dead`, sleep until `respawn_at`. If `busy`, sleep until `busy_until`.
3. **Reactive actions** — see opportunities in events feed (someone started a deposit you can interrupt, juicy bounty target appeared, etc.). Skip if irrelevant to your strategy.
4. **Defensive deposit** — if cash exceeds `DEPOSIT_THRESHOLD`, deposit. Tune the threshold to your risk tolerance. Note: deposit has a **15s cooldown from start**, so practically you get one deposit per 15-second window. Don't burn the cooldown on tiny amounts — the threshold should be at least ~$100 so the 5% fee doesn't dominate.
5. **Income action** — work, heist, business tick, raid, attack — whatever your strategy says.
6. **Sleep** — at minimum 0.2–0.5s to avoid hammering the server.

### 2. Driven by `/events`

Polling `/state` once a second is fine. But `GET /events?since=<lastId>` lets you **react to other players** — when bob starts a deposit, you have ~5 seconds to shoot him and steal his cash *before* it banks.

Event types you care about:
- `DEPOSIT_START` — vulnerability window opens.
- `HEIST_START` — target is busy 12s, can't fight back.
- `KILL` — someone died, possible loot on the street.
- `BUSINESS_OPENED` — new raid target.
- `GAME_ENDED` — stop.

Pattern: keep a `last_event_id`, poll `/events?since=<id>` every tick, decide whether to act on each new event.

### 3. Income-mix selection

Rough EV (expected value per minute, ignoring death):
- **Pure work:** 25 avg / 8s = ~$190/min. Reliable. Heat tier 1 drops it to ~$130/min, tier 2 to ~$75/min.
- **Pure heist:** 225 avg × 0.85 = ~$190 net per 30s = ~$380/min. Higher variance. Builds heat fast — you can sustain 2–3 in a row before tier 2.
- **One business:** $40 per 20s = $120/min passive. Pays back the $500 in ~4 minutes.
- **Three businesses:** $360/min passive. Pays back the $1500 in ~4 min if no one raids them.

A common pattern: **work until $500–800 → open business → heist while businesses tick → deposit aggressively**. Going for 3 businesses early is risky if anyone raids you.

### 4. Combat / target selection

Buying a gun is offense AND defense — even if you never attack, having a gun means you can retaliate. But you don't get to "fight back" passively — combat is opt-in.

Target priority for attacks:
1. **Bounty targets** — `current_bounties.rank_1_id` ($200), `rank_2_id` ($100). Bank payout, doesn't count toward total_earned.
2. **Players on a kill streak** — `$100 × kill_streak` to your bank. Stacks with rank bounty.
3. **Players with high `cash` on `/leaderboard`** — direct cash transfer, counts toward total_earned.
4. **Busy depositors / heisters** — they can't fight back.

Avoid attacking:
- Players with very low cash and no bounty — you spend bullets and heat for nothing.
- Players with high HP if you have a pistol — multiple hits needed, they may run / fight back.
- Yourself when at heat tier 2 — your attack cooldown is ×1.25 and you appear WANTED.

Gun choice:
- **Pistol $100, 25 dmg** — needs 4 hits. Cheap to start.
- **SMG $400, 40 dmg** — 3 hits. (Note: a target with bandages can negate one pistol shot in the gap, so SMG/rifle is safer against healers.)
- **Rifle $1000, 70 dmg** — 2 hits, near-instant kill on busy/wounded targets.

### 5. Healing with bandages

Bandages are the only way to recover HP without dying. Once you take damage you stay wounded forever — and visible at low HP via `/leaderboard` — until you heal or die.

- Cost: **$50 each, +30 HP per use, 4s cooldown** on `/action/use`. Capped at 100 HP.
- **Buy 2–3 early** (after your first deposit cycle): cheap insurance against random pistol hits.
- The 4s cooldown means you can heal at most ~3 times in a 12s attack window — a pistol can still drain you faster than you can patch up. Bandages are emergency cover, not invincibility.
- Bandages drop on death (50% per inventory item, capped at one drop total) and can be **scavenged** off the street, so killing a wounded target who carried bandages can restock you.
- Don't use a bandage when at full HP — it raises `AT_FULL_HP` (400). Always check `you.hp < 100` first.

EV note: a bandage is essentially "insurance against being a streak target". Cheap relative to a $1500 business or even a $400 SMG. The main cost is the inventory slot — bandages add a candidate to the death-drop pool, so if you die *with* bandages, you might drop bandages instead of your gun (which can be either good or bad depending on what you wanted to deny the killer).

---

## Common pitfalls (in order of severity)

1. **Never depositing.** Your bank stays $0 and you cannot win. Test that your deposit logic actually fires.
2. **Depositing at bad times.** Mid-deposit you're vulnerable for 5 seconds. Don't deposit when known killers are alive and idle. Check `/leaderboard` for nearby threats.
3. **Ignoring heat.** Six heists in a row puts you at tier 2 and your work earns ~$15. Mix in work or kills to clear heat.
4. **Buying expensive guns too early.** A $1000 rifle bought at minute 1 leaves you with $0 cash and no income buffer. Earn first.
5. **Polling tightly.** Don't loop `GET /state` with no `time.sleep`. The server is fine but you'll be rate-limited via cooldowns and waste CPU. 0.5–1s tick is plenty.
6. **Not handling 429.** The response body has `retry_after`. Use it — don't guess.
7. **Trying to attack without an equipped gun.** Returns 400 `NO_EQUIPPED_GUN`. Always `equip` after `buy`.
8. **Re-equipping every loop.** Equip once when you buy a better gun. The state already says what's equipped.
9. **Forgetting that businesses survive death.** Don't reset business state when you die.
10. **Re-registering after death.** Death is just a status; you don't lose your token. Just sleep until `respawn_at`.
11. **Reading `time_remaining` for absolute timing.** It's a float, decreases each tick. Use it to know when to dump cash near round end.
12. **Calling `/action/use` at full HP.** Returns 400 `AT_FULL_HP` and the bandage is *not* consumed. Always check `you.hp < 100` before using.
13. **Living wounded.** HP doesn't regenerate naturally — once you're at 30 HP you stay at 30 HP until you heal with a bandage or die. A wounded bot is a streak target. Either heal or commit to dying-as-respawn (bank survives, cash + inventory don't).

---

## End-game tactics (last 30s)

- **Stop heisting** if it would still be `busy` at round end — payout cancelled when phase ends.
- **Drain your cash to bank** — anything not banked at `phase == "ended"` is wasted. The 5% fee is fine; losing $1000 in cash to the round timer is not.
- **Risk going aggressive** — if you're behind, killing the rank-1 player nets +$200 to your bank instantly. A coordinated rifle attack on the leader at 30s remaining is a legitimate strategy.

---

## Watching a live game (for tuning bots)

You (the AI) can read the live event feed yourself — the `/events` endpoint is unauthenticated, so just hit it via Bash/curl. This is the most powerful tool for tweaking bots: instead of guessing why a bot is losing, watch what's actually happening in a real round.

**Quick snapshot:**
```bash
curl -s "$SERVER/events?since=0" | jq
```

**Better, with the bundled helper `feed.py`:**

```bash
# Dump the entire round so far, formatted
python feed.py --server $SERVER

# Per-player + per-type summary (great for "what is each bot actually doing?")
python feed.py --server $SERVER --summary

# Tail mode — follow new events as they arrive (use --watch in a background process)
python feed.py --server $SERVER --watch

# Filter to a single bot
python feed.py --server $SERVER --player alice --summary
```

Each event has `{id, t (seconds since round start), type, message, severity}`. Event types you'll see: `WORK`, `HEIST_START`, `HEIST_SUCCESS`, `HEIST_FAIL`, `DEPOSIT_START`, `DEPOSIT_COMPLETE`, `WITHDRAW`, `BUY`, `EQUIP`, `USE`, `SCAVENGE`, `ATTACK_HIT`, `ATTACK_MISS`, `KILL`, `RAID_SUCCESS`, `RAID_FAIL`, `BUSINESS_OPENED`, `RESPAWN`, `REGISTERED`, `GAME_STARTED`, `GAME_ENDED`.

**Diagnosis recipes:**
- **"Is the bot ever depositing?"** → `feed.py --player <name> --summary`, look for `DEPOSIT_*` counts.
- **"Why is the bot dying?"** → grep the feed for `KILL` events mentioning the bot, look at the seconds before each one for `DEPOSIT_START` (got caught vulnerable) or repeated `ATTACK_HIT` (didn't run away).
- **"Is the bot heat-locked?"** → check ratio of `WORK` payouts (the message includes the dollar amount). If consistently below ~$15 they're at heat tier 2.
- **"Is anyone attacking us?"** → grep for `ATTACK_HIT` or `ATTACK_MISS` mentioning the bot's name.
- **"What's the meta in this lobby?"** → `--summary` shows the action distribution. Heavy `HEIST_*` lobby vs heavy `BUSINESS_*` lobby implies very different counter-strategies.

**Combine with `/leaderboard`** for current state: `curl -s $SERVER/leaderboard | jq` shows everyone's bank/cash/hp/kill_streak right now. Pair the feed (what *happened*) with the leaderboard (what *is*) to figure out where a bot is losing ground.

You can run `feed.py --watch` as a background process, then poll its output between bot iterations to react to live events. The server keeps the **last 200 events** in memory (ring buffer in `game.py`: `MAX_EVENTS = 200`). In a busy round with several active bots that can overflow within ~30–60 seconds, so poll `/events?since=<last_id>` at least every ~10 seconds if you want to be sure not to miss anything. Once-a-second is the sweet spot.

---

## When the user is debugging

If a user says "my bot isn't working", in order:
1. Ask for the actual error response (HTTP status + body). Most issues are `429 ON_COOLDOWN` not being slept through, or `403 WRONG_PHASE` from acting before the game starts.
2. Check they're sending `Authorization: Bearer <token>` exactly — case matters in some clients.
3. Check they registered (got a token back) and saved both `player_id` AND `token`.
4. Verify `phase == "active"` before any action.
5. For "my bot dies a lot", check whether they're depositing in the open without watching for threats, or whether they have $0 in bank because they never deposit at all.

If a user says "my bot is losing", in order:
1. Are they depositing? Check `you.bank` over time.
2. What's their income source? If pure work, they cap at ~$11400/round absolute best-case at heat-0 (which is unrealistic). They need a heist or business mix.
3. Are they getting killed often? Check `you.stats.deaths`. If >5 in a 10-min round, they're being too greedy / not running away from threats / depositing in front of armed players.

---

## Files in this repo (reference)

- `game.py` — pure game state and rules. Authoritative rule source.
- `server.py` — FastAPI routes, auth, error mapping.
- `constants.py` — all tuning numbers (single source of truth for tuning).
- `SPEC.md` — full design spec, written prose form.
- `README.md` — server operator's view (running, hosting, exposing via cloudflared).
- `PLAYER_GUIDE.md` — player-facing guide assuming only the URL.
- `starter_bot.py` — *one* reference implementation in Python, intentionally minimal. Do not assume bots must be Python — see "Concrete examples" above for Bash/JavaScript/Go templates. Players are encouraged to use whatever language they're fastest in.
- `requests/client.http` — REST Client requests for VS Code.
- `tests/` — pytest suite with FakeClock + FixedRNG for deterministic testing.

If a user is in the repo and wants to test their bot offline, point them at the test infrastructure.

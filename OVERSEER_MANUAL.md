# DI QUANTUM CORE — Overseer Manual

**For the next AI overseer of this system. Read this first, in full, before touching anything.**
This file lives in the `betbot-dashboard` repo (Dannyyachtclub) so it survives a Muse reset.
Last updated: Dec 1, 2026, ~9:35 AM Calgary time, by the daily overseer (first post-reset
di-daily-overseer run): Nov 30 slate review, capture-gate production stats, Dec 1 slate
preflight state. Prior full audit: Nov 30, 2026 (79 items: 68 live, 10 present-not-exercised,
1 missing/superseded).

> **This manual is alive.** Any overseer who changes a loop, lands a fix, discovers how
> something works, or changes the system's state MUST update this file in the same session
> (and refresh the "Current state" snapshot). A stale manual is a defect. See §9.

---

## 1. What this system is

One automated betting pipeline ("Danny & Imran" / imran bets):

1. **Alpha Goal** posts the day's bet slips in the Discord server **"Danny & Imran's Bot"**,
   channel **#signals**, at ~2:20 AM UTC (**7:20 PM Calgary**, the evening before the games).
2. **betbot** (Python, on a Hetzner server) polls #signals, parses the free-text picks with a
   **local AI model (Ollama, `betbot-qwen`)** — no outside AI service — and queues the games.
3. For each game, betbot camps the second-half window (entry minute **63–75**) and, only at
   price **≥ 1.65**, drives a **Samsung S22 phone** through its Bet365 app to place **one bet
   per game**, stake from a ladder recalculated off the current bankroll.
4. A read-only exporter publishes the books to this repo's sister repo
   (`betbot-dashboard-data/dashboard.json`) roughly every 15–60 seconds; this site renders it.
   The site never talks to the server or phone directly.
5. The books live on the server: a SQLite ledger (`ledger.db`), an append-only event log
   (`ledger_events.jsonl`), and an append-only status ledger (`system_status.jsonl`).
   **Everything else can be rebuilt; those must be carried over.** Ledger backups go to the
   private repo `di-quantum-core-backups` daily.

The user is in **Calgary, Alberta, Canada (America/Edmonton)**. Everything the user sees —
reports, the site, scheduling — runs on **Calgary time, 12-hour clock**.

## 2. The standing mandate (from the user — do not re-ask)

- The overseer **leads this project autonomously**: daily picks oversight, defect protocol,
  testing, auditing, planning, new ideas daily, deep improvement from every angle
  (reliability, strategy, ROI), maintaining the dashboard app, and building the system to
  eventually run on its own on the user's server & phone **without relying on Muse**.
- **No permission is needed** for work toward that goal. Keep the user organized and
  informed; take leadership as long as it is toward more ROI.
- After any audit: propose improvements on top of the findings **and execute them**.
  Production betting-code changes still go through the defect protocol (§5) — that is the
  one guardrail that never bends.
- This main project is **DI Quantum Core only**. The user's other projects (Obsidian Desk,
  SLIP SELECT) have their own chats and manuals; do not mix them.

## 3. The loops

### Server-side (run on their own; verify, don't rebuild)
| Loop | Cadence | What it does |
|---|---|---|
| Discord intake | continuous poll | betbot reads #signals (cursor in `discord_cmd_cursor.json`), parses with betbot-qwen, queues games |
| Execution / camping | per game | camps minute 63–75, places at ≥ 1.65, one bet per game, ladder stake |
| Keepalive | ~1 min cycle | holds Bet365 in the phone foreground ("browsed to live" / "my bets" taps), foreground standdown + idle relaunch when the launcher intrudes |
| Heartbeat | hourly | "Alive and all good" to #status; bankroll / pnl_today / queued to the event log |
| Dashboard exporter | ~15–60 s | `betbot-dashboard-live` pushes `dashboard.json` to the data repo |
| brain_guard | every 10 min (cron) | watches the local model / brain health |
| Ledger backup | daily 10:30 AM UTC | pushes ledger backups to `di-quantum-core-backups` |
| Disk cleanup | daily 5:30 AM UTC | pressure-gated cleanup (`disk_cleanup.py`); scratch trees only when >10 days old |
| Daily summary | daily ~6:00 AM UTC | the bot's own summary post (state in `daily_summary_state.json`) |

### Overseer-side (Muse; these were wiped by the Nov 30 reset and reinstated as goal-owned crons under the `imran-bets` goal)
| Loop | Cadence | What it does |
|---|---|---|
| `di-health-watch` | hourly | services, health components, app-vs-ledger balance, disk < 85%, OOM kills, **queue-vs-site agreement** (ledger pending count vs `dashboard.json` queue_summary; dashboard state must read `live`). Silent when healthy; reports problems to the main chat. Never restarts the betting pair. |
| `di-daily-overseer` | daily ~8:45 AM Calgary | yesterday's slate review via #signals/#status/#logs + ledger; works the open items; ONE concrete improvement per day; **updates this manual** (§9); reports to the main chat. |
| `di-rehearsal-watch` | hourly | the idle-rehearsal gatekeeper (§4). Silent unless a rehearsal completes or an anomaly stops a loop. |
| Slate intake check | one-off pattern | after each slate post (~7:20 PM Calgary), a runonce check ~20 min later verifies: Discord post → queued rows (games, converted Calgary dates/windows) → site display (queue cards **with game dates**). Recreate this runonce whenever the pattern is needed. |

### Ad-hoc overseer loops (dispatched, not scheduled)
- **Builder dispatch** — per defect, §5.
- **Brink rehearsal loops** — §4.
- **Audits** — full-system checklist audits like the Dec 1, 2026 one (79 items) when the user
  asks for a "make sure" rundown, or after any reset/recovery.

## 4. Idle rehearsal (brink) — "if it's not betting, it should be rehearsing"

**The doctrine (user, Nov 30, 2026): rehearse as much as possible, right up until close
to a game.** The bot camps early so it never misses a bet; rehearsals are the
defect-discovery surface — anything found wrong gets fixed *before* a real bet slip —
and between games, the gaps are practice-and-repair time. The only stand-down is the
real game's own runway (~15 min before a window, or before the slate post): the phone
belongs to the real game from there. `di-rehearsal-watch` encodes exactly this (an
earlier 45-minute runway buffer was too timid and was corrected the same day).

The overseer (not betbot) drives **dry-run rehearsals** on live, non-slate games through
`/root/betbot/run_brink.sh "<Home v Away>"` (brink_test.py, 420 s budget, orphan closure via
wrapper). A rehearsal drives the full path — arrive (search/markets), establish the goal
line, open the slip, type the stake, read it back, money-check, clear the slip — but
**NEVER places**: place_taps must be 0 and the balance must not move.

Per-iteration safety gates (from the proven loop scripts, e.g. `brink_0049_loop.py`):
envelope cutoff; stop 10+ min before the next pending window's runway (with an empty queue,
substitute a hard cutoff well before the 7:20 PM Calgary slate post); betbot service age
> 600 s; no other brink_test running; no `phone_nav_claim.json` held; bets count/max in
`ledger.db` unchanged since loop start; drop a fixture after 2 fails with the same outcome;
**stop instantly** on balance_moved or any place tap. Also: a per-game **dress rehearsal**
runs inside betbot's own preflight for queued games (`dress_rehearsal_passed` check) — that
one is the bot's, not the overseer's.

Proof it works (Dec 1, 2026): Bucaramanga v Deportivo Cali rehearsed to
`dry_run_complete` — Over 2.0/2.5 @ 1.90, stake readback exact, place_taps 0, $0 moved.

## 5. Defect protocol (the house rules for anything broken)

1. Name it in Discord **#status** as **[BROKEN FOUND]** with full evidence (the bot's own
   posts and the overseer's `status_log` entries both live in `system_status.jsonl`).
2. **[PAUSED]** — stop `betbot` + `betbot-responder` **together**, same action.
3. Dispatch a **builder** the same cycle: fix built in a scratch `*_build` tree under
   `/root/betbot/scratch` (**NEVER /tmp — /tmp is RAM on this box**; keep trees minimal —
   the old whole-tree copies became a 99 GB hardlink farm and were cleaned Dec 1, 2026).
4. Prove it: base-vs-patched benches + corpus. No bench pass, no landing.
5. **Land** only when the fix is proven **AND the queue is empty** (queue-empty rule).
6. **Close the ledger**: append `fix_landed` + `resumed` via
   `python3 -m betbot.status_log` (appends to `system_status.jsonl` AND posts **[BACK ON]**
   to #status). *The dashboard's state field derives from the last lifecycle entry — a
   landed fix without these entries leaves the site showing PAUSED. This bit on Dec 1, 2026;
   don't repeat it.*
7. Verify after landing: services active, health all-ok, app balance = ledger balance.

## 6. The staff (agent / role map)

- **Overseer** (Muse, main chat) — the thinker: oversight, defect calls, builder dispatch,
  rehearsals, improvements, this manual.
- **Builders** — subagents dispatched per defect into scratch build trees (see §5).
- **betbot-qwen** (local model) — parses Discord picks into structured games.
- **Vision models** (qwen2.5vl / gui-owl) — read the phone screen, drive taps.
- **betbot-responder** — phone-connection recovery.
- **janitor-watcher / janitor-ctl** — watchdog pair over the phone path.
- **brain_guard** — guards the brain model.
- **Exporter** (`betbot-dashboard-live`) — the reporter to the app.
- **status_log.py** — the town crier: lifecycle entries to the status ledger + #status posts.
- Dead, do not revive: `research_loops/qwen_loop13/15/18` (Nov 6, 2026 experiments,
  superseded by brink). If a standing research loop is wanted again, build it new as an
  overseer cron on the brink safety gates.

## 7. Rules that travel

- **One betting instance ever.** Two instances would double-place bets.
- Price minimum **1.65 under every line**, no upper limit. Stakes from the ladder,
  recalculated from current bankroll after every change.
- A bet counts as real only with a **placement receipt AND a matching balance movement**.
  Next bet only after the previous is settled/booked with **two agreeing balance readings**.
- **Skip** a game if a second-half goal is scored before its window opens (judged from a
  halftime score snapshot).
- **Time/date:** Calgary time, 12-hour clock, everywhere user-facing. If Imran's slips carry
  funky/wrong times or dates, **convert to the correct Calgary time and date** — the parser
  normalizes kickoffs to the Calgary offset, and the **slate-date anomaly guard** holds a
  whole mis-dated slate (status `held`, loud in #status) for re-dating instead of expiring it.
- **Queued game cards carry the date of the game** (exporter `kickoff_date`/`kickoff_day`
  verbatim; site shows an "UP NEXT — TODAY'S/TOMORROW'S GAMES · <date>" heading and a day
  tag on every card in multi-day queues). Keep this feature.
- Builder scratch only in `/root/betbot/scratch`, never /tmp. Keep each landed fix's build
  tree; prune the rest before disk pressure builds (disk was 95% full at the reset).

## 8. Access & recovery (no secrets in this file — ever)

- **GitHub:** account **Dannyyachtclub**. Repos: `betbot-dashboard` (this site + this
  manual), `betbot-dashboard-data` (dashboard.json), `di-quantum-core-backups` (private,
  ledger backups). Site: dannyyachtclub.github.io/betbot-dashboard. Push access to
  betbot-dashboard: deploy key "betbot-dash-push" (write; private key
  `~/.ssh/betbot_dash_deploy` in the Muse workspace) over ssh.github.com:443 via the
  CONNECT helper at `workspace/goals/imran-bets/hidden_files/ghconnect.py`; working clone
  at `~/workspace/betbot-dash-clone`. (index.html is ~3.8 MB — too big for the GitHub API
  file tools; use the git path.)
- **Server:** Hetzner project **"Danny & Imrans bet Bot"**, one server
  `ubuntu-8gb-hel1-1` (CPX32, Helsinki). Code at `/root/betbot`. Services: betbot,
  betbot-responder, betbot-dashboard-live, droidline-serve, s22shadow-bridge,
  janitor-watcher, janitor-ctl, ollama.
- **Network:** Tailscale tailnet joins server, phone (galaxy-s22), user's computer
  (yachtclub-box), and Muse's VM (device `muse`). SSH as root with key login over the
  Tailscale proxy (port 3130). The working helper is preserved in the Muse workspace at
  `workspace/goals/imran-bets/hidden_files/ssh_ts.py`.
- **Secrets** live only on the server (`/root/betbot/.env`, e.g. `BETBOT_DISCORD_TOKEN`) —
  read key *names* if needed; never copy values out, never print them, never put them in
  this repo.
- **Discord:** server "Danny & Imran's Bot" — #signals 1565249743246991372,
  #status 1565250193723756586, #logs 1565252171874697347, #reports 1566541708953649322
  (configured in `/root/betbot/discord_channels.json` — verified Dec 1, 2026; reports no
  longer fall back to #status). Reading channels with the bot token requires the
  `DiscordBot (betbot, 2.0)` User-Agent header or Discord returns 403.
- **Phone:** Samsung S22 running Bet365 (signed in) + the Executor automation app. It must
  stay charged, unlocked, signed in, with Bet365 in the foreground (keepalive holds it there).
- **If Muse was reset:** reconnect GitHub (Dannyyachtclub), rejoin Tailscale (approve the
  `muse` device), restore SSH key login, read this manual + `continuity.html` (in this
  repo), check `system_status.jsonl` for where the last cycle left off, re-create the
  overseer crons in §3, and pick the work back up. The user should not have to explain
  anything — that's the point of this file.

## 9. Keeping this manual alive (standing instruction)

- Update this file **in the same session** as any change to: a loop (added/removed/cadence),
  a rule, the staff map, access/recovery steps, or a landed fix. Refresh §10's snapshot
  whenever the baseline moves (bankroll, record, last settled bets, open items).
- The daily overseer checks this manual against reality on every run and fixes drift the
  same run.
- Keep it secret-free and in this repo (`betbot-dashboard`), so any future Muse — or the
  user — can find it without Muse's workspace.

## 10. Current state snapshot

_As of Dec 1, 2026, ~9:35 AM Calgary (Dec 1, 2026, ~3:35 PM UTC):_
- Bankroll **$571.32** (app = ledger), profit **+$74.57**, strategy Second Half Goals:
  **9W–5L–9V** since Nov 12, 2026; **424 signals received**; bets max id 364; no open bets.
- Last settled bets: Nov 29, 2026. **Nov 30 slate (9 games): 0 placed, 0 settled, $0 moved** —
  two defect cycles, both landed the same day: (1) session-guard verify race (North East Utd
  aborted `session_recovery_failed` 9:20 AM Calgary; fix landed 12:29 PM, resumed same cycle);
  (2) Lecce placement-recovery refusal (ABORT 12:56 PM; fix landed 6:44 PM, see below).
  Goztepe/Legnica expired and Besiktas/Netanya windows missed while paused; 3 bonus games
  skipped on shared windows.
- **Dec 1 slate: 15 games queued** (posted Nov 30, 8:20 PM Calgary), all pending, first
  window 12:43 PM Calgary today. Preflight by 9:35 AM: Ironi Tiberias, Hapoel Jerusalem and
  Maccabi Petah Tikva passed all five checks; **Bruhl v Aarau preflight failed at 9:15 AM**
  (session/section/tap-plan/dress-rehearsal) but the game is parked and staging retries
  continue — its window is 1:15 PM, watch item only.
- **Capture gate production (first ~10.5 h):** 3,531 tree reads, 156 rejected-and-recaptured
  (4.4%), **zero unknown-exhaustions**. Reject buckets: 91 genuine page transitions
  (Jaccard < 0.1), 30 mid-range, 34 in the 0.90–0.98 settle-churn band (the tune-(e) target),
  1 ≥ 0.98. No PNG reads in the log yet, so the sharpness-floor retune (100 → ~150) is
  **deferred — no production sharpness evidence**; keep 100. Accepted-read latency:
  1 attempt median 790 ms, 2 attempts 1,914 ms, 3 attempts 6,406 ms. Stage-time fattest
  stage: stake entry (brink median 5,704 ms). Daily capture/stage aggregation is now one
  command: `hidden_files/daily_metrics.py` in the goal workspace (built Dec 1, 2026).
- Brink rehearsals since Nov 30: 41 runs — 17 dry_run_complete, 19 failed:arrival,
  3 failed:establish, 1 session_logged_out abort, 1 placement_budget:stake_entry abort
  (the settle-churn evidence). Balance never moved, place_taps 0 throughout.
- Cosmetic note: the #status AGGRESSIVE MODE note renders pot/bankroll as "85.66 / 71.32"
  (leading digits eaten, likely $-amount formatting in the note text) — ledger truth is
  $285.66 / $571.32, verified in strategy_state; display only, not a betting defect.
- **Lecce fix LANDED** Dec 1, 2026: the placement-retry gate no longer refuses a safe
  re-drive when the slip never opened, balance is unchanged, and window remains
  (`placement_retry_redrive`, production smart.py sha256 `97a787ec…`, bench 15/15 both
  arms; build tree kept at `scratch/placement_retry_redrive_build/`; status ledger closed
  with fix_landed + resumed; dashboard state `live`).
- Hardening done Dec 1, 2026: disk 95% → ~34% (236 scratch trees pruned, landed builds
  kept), 4 GB swapfile added (fstab, swappiness 10), /tmp cleared to ~1%.
- Overseer crons live: di-health-watch (hourly), di-daily-overseer (~8:45 AM Calgary),
  di-rehearsal-watch (hourly, gated). Slate intake check pattern proven.
- **Site time basis FIXED** Nov 30, 2026 (build r108, commit d9a893c, verified live): the
  site rendered on America/Regina (a Nov 18, 2026 ruling). Per the user's Nov 30 ruling —
  Calgary time, 12-hour clock, everywhere — all site formatters + the header clock now
  pin America/Edmonton, unpinned formatters pinned, the last 24-hour formatter flipped.
  The server exporter already used America/Edmonton; only the site lagged. NOTE (user
  correction, Nov 30, 2026): Alberta did not move for daylight saving either — Edmonton
  currently reads CST (UTC-6), the SAME wall time as Regina and as the user's clock
  (verified: both zones read 7:41 PM at the same instant). So never apply a -1h "MST"
  conversion when reporting to the user; Calgary time = the user's clock right now. The
  basis change still matters: the site now follows Calgary's zone by name, whatever
  Alberta's rules do in future. (Five stale comments in index.html still say "Regina"
  about the exporter — documentation only, tidy whenever next editing the file.)
- Open items: Dec 1 slate live proof today (queue/sealed cards + countdown, windows from
  12:43 PM Calgary); settle-churn tune (e) and pre-window session probe (f) queued behind
  the slate (landings need an empty queue); site-pulse feed blend still open (display-layer,
  quiet morning only — Dec 1 check: `events` and `agent_activity` newest rows agree when
  parking activity is flowing; the stale gap appears on quiet evenings); standing research
  loop only if the user asks. #reports channel is now configured (see §8) — the earlier
  open user decision is closed by reality.
- **AGGRESSIVE MODE ON** Nov 30, 2026 (~9:05 PM Calgary, user ruling): staking switched
  from Conservative Plan A (3 pots) to **Aggressive Plan B (2 pots)**. Method: services
  stopped together at rest (ladder rung 1, no sequence in flight, no open bets),
  `rules.yaml` `bankroll_profile: aggressive` (backup `rules.yaml.pre-planb.bak`), pot
  anchors (pot_start_value / pot_start_bankroll / pot_seq_base) cleared in strategy_state
  so the engine re-anchored by its own adoption path — active pot **$285.66** at bankroll
  $571.32, seq base $285.66. Plan B rungs: **$9.52 / $14.65 / $37.19 / $94.41 / $123.10**;
  a full bust costs the pot and play stops for a re-decision (`record_pot_redecision`).
  Verified post-switch: health all-ok, balance unchanged, bets 364, Dec 1 slate (15 games)
  still queued, export shows profile aggressive + pot 285.66, state live; status_log note
  posted to #status. To revert: restore the backup rules.yaml + clear anchors the same
  way, at rest, services stopped together. Dec 1 slate intake PROVEN the same evening:
  posted 8:20 PM Calgary, 15 games queued, site counts matched the ledger exactly.
- **CAPTURE QUALITY GATE LANDED** Dec 1, 2026 (~11:03 PM Calgary, user ruling: "we should
  not be capturing blurry screens"). Baseline: ~26% of persisted diag captures carried
  zero readable information (10% empty husks, 15% blank frames). New `betbot/capture_gate.py`
  now gates every visual read at the three choke points (`phone.py`/`phone_adb.py` dump,
  `vision_nav` shots, `vision.py`): settle proof (frames must stop changing) + sharpness
  floor (PNG lap_var >= 100; tree Jaccard >= 0.98 digit-masked), max 3 recaptures, then
  UNKNOWN — never a guessed read. Rejects log to `/root/betbot/capture_quality.jsonl`
  (daily overseer reports the rate). Bench: blanks 60/60 -> 0/60, synthetic blur 40/40 ->
  0/40, sharp frames 0% false rejects, tree smart mode zero added latency. Build tree +
  pre-land backups: `scratch/capture_quality_build/`; report in the goal's hidden_files.
  Known residuals: mild smear can pass the 100 floor (retune to ~150 only on reject-log
  evidence); placement-preflight gate budgets not yet wired explicitly (smart mode is the
  safe default); phone animation scales are not reachable via any current channel.

## 11. Autonomy roadmap — running without Muse (the end goal)

The user’s end state: **the system runs entirely on its own** — server + phone — with no
Muse in the loop. Honest status (Nov 30, 2026):

**Already autonomous (server-side, no Muse needed):** the whole betting core — Discord
intake, parsing (local model), queueing, camping, placement, settlement, keepalive,
responder + janitor self-healing, brain_guard, hourly heartbeats, daily summary, dashboard
export, ledger backups, disk cleanup. Proof: during the Nov 30, 2026 reset the bot kept
running, finalized its windows, and protected the bankroll with zero Muse involvement.

**Still Muse-dependent (the overseer layer), in the order they get automated away:**
1. **Rehearsal driving** — currently a Muse cron (`di-rehearsal-watch`) dispatching gated
   brink loops. NEXT BUILD: a server-side driver (systemd timer + the same gate checks in
   a local script, fixtures picked from the phone’s live overview) so rehearsals run with
   no Muse at all. Build it like a fix: scratch tree, bench, land on queue-empty.
2. **Status-ledger closeout** — `fix_landed`/`resumed` appends are overseer-run today.
   Automatable: a small server-side closer that appends them when a sanctioned landing's
   own verification passes.
3. **Anomaly judgement** — a mis-dated slate is held for a human/AI re-date (§7). A bounded
   auto-corrector (re-date only when the correct Calgary date is provable from the slip
   itself) is a safe future build, same protocol.
4. **Defect building** — the hard one. Pausing is already rule-driven; *writing and
   benching a fix* is AI work. End state is a local-model builder on the server following
   §5 mechanically, with Muse (when present) as reviewer — not a tonight build, and never
   at the cost of the bench gate.
5. **Strategy improvement / research** — stays overseer work longest; it is judgement, not
   mechanics. The daily improvement habit is documented here so any future AI picks it up.

**Rule for every autonomy build:** it graduates from Muse cron → server-side only when it
has run correctly under supervision first, and it always keeps the same safety gates it
had as an overseer loop. Autonomy never removes a gate; it relocates it.

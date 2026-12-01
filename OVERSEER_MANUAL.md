# DI QUANTUM CORE — Overseer Manual

**For the next AI overseer of this system. Read this first, in full, before touching anything.**
This file lives in the `betbot-dashboard` repo (Dannyyachtclub) so it survives a Muse reset.
Last updated: Dec 1, 2026, ~5:05 PM Calgary time, by the main chat: Dec 1 slate final
tally, four defect cycles, the Smoothness Programme (7 items) landed and proven, the
score-write fix, the soak false alarm + fixture-liveness protocol, and the resume
(fix_landed + resumed appended 5:01 PM; dashboard state `live`). Prior update: Dec 1,
~9:35 AM by the daily overseer. Prior full audit: Nov 30, 2026 (79 items: 68 live,
10 present-not-exercised, 1 missing/superseded).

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
  **Sequencing law (AMENDED by user directive, Dec 1, 2026):** the next bet may proceed
  once the previous outcome is **proven** — a proven loss, or a proven standing goal for
  a win (goal-stands confirmation: ≥2 subsequent reads at/above the goal score spanning
  ≥120s with play resumed). Win *money* still requires balance proof (two agreeing
  balance readings) before it is counted or spent. Entry and staking rules unchanged.
- **No bookkeeping stage may ever depend solely on Bet365's posting speed** (standing
  rule, user, Dec 1, 2026). Settlement proves outcomes from the bot's own score record
  first, then balance evidence; Bet365's Settled tab is an audit channel only, and a
  contradicting posting raises a loud audit mismatch — it never silently overwrites a
  booking.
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

_As of Dec 1, 2026, ~5:05 PM Calgary (Dec 1, 2026, ~11:05 PM UTC) — BETTING LIVE:_
- Bankroll **$561.80** (app = ledger), profit **+$65.05**, strategy Second Half Goals:
  **9W–6L–9V** since Nov 12, 2026; bets max id 365; no open bets; leg 1,
  consecutive_losses 1; dashboard state `live`.
- **Dec 1 slate (15 games) FINAL: 1 placed, 3 skipped, 11 expired.** The one placed bet —
  **bet 365, Ironi Tiberias v Hap. Ramat Gan, $9.52 @ 1.825 (receipt LA9584785841W) —
  LOST** (official FT 1-0, goal at 31', second half scoreless), booked LOST by the new
  settler itself at 3:34 PM Calgary (evidence arm, `chain_source=durable_rebuild`).
  Five windows were lost to defects #2–#4 below; nine games were stood down untouched
  under the user's smoothness stand-down and expired on the 3:33 PM restart.
- **Nov 30 slate (9 games): 0 placed, 0 settled, $0 moved** — two defect cycles, both
  landed the same day: (1) session-guard verify race (fix landed 12:29 PM Calgary);
  (2) Lecce placement-recovery refusal (fix landed 6:44 PM, see below).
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

- **DEC 1 AFTERNOON — FOUR DEFECT CYCLES + THE SMOOTHNESS PROGRAMME (all landed,
  hash-verified, and proven live; betting resumed 5:01 PM Calgary).**
  (1) *Retained-slip defect* (found by rehearsals ~12:00 PM): that morning's staging
  dress rehearsals left 5 pre-match selections on the slip; `_slip_bar_present` only
  recognised score-prefixed chips, so every clear missed them and selection taps only
  bumped the collapsed badge (5→6) — the sheet never opened. Fix in vision_tap.py
  (widened chip leg + Bet-Builder 'Remove all' clear path); corpus bench: base fires
  0/4,684, patched fires exactly the 23 dirty-window trees, zero false positives.
  Landed ~12:35 PM (production sha `fc03f80a…`).
  (2) *Verification starvation / Q102*: bet 365 placed but unbooked — the phone sat on
  the slip_open surface for the whole confirm window, every balance read showed the
  corroborating $561.80 and FIX A's surface-discard threw it away; the sequencing gate
  then starved Hapoel Jerusalem + Maccabi Petah Tikva (`window_starved`). Fix: receipt
  corroboration arm (flow.py), atomic promote (ledger.py), gate reconciler (runner.py);
  bench base 4/4 defect, patched 12/12. Landed ~1:50 PM.
  (3) *Settlement starvation / Q103*: bet 365 finished ~1:20 PM but both settlement
  judges depended on Bet365 having posted — it hadn't; the gate starved Albacete +
  Willem II (2,794 deferral events). User ordered a full stand-down at 2:37 PM
  ("100% smooth before any more bets"). Q103 evidence arm built (bench 19/19) and
  landed 2:35 PM — but its first live attempt REFUSED: **the 600s balance-agreement
  chain lived in process memory and the landing restart wiped it at 69s.** Lesson:
  any time-based proof chain must be rebuildable from durable records.
  (4) *THE SMOOTHNESS PROGRAMME* (user-approved scope, built in parallel, landed
  ~3:08–3:20 PM, report `smoothness_programme_report.md` in the goal hidden_files):
  Item 1 durable-chain rebuild for the evidence arm (books from logged attestations;
  a different-value attestation still breaks the chain); Item 2 starvation escalation
  alarm (defect_found → [BROKEN FOUND] in #status; triggers at kickoff+160m or ≥100
  deferrals/30 min); Item 3 capture/nav (settle-churn oscillation tolerance — defences
  unchanged; explicit gate budgets 4.0s/3.0s in place_bet_flow; render-wait via bridge
  wait_idle + content anchors in vision_nav); Item 4 session-check-early (runway
  session_gate with 300s freshness stamp; entry gate trusts the stamp — the 1:56 AM
  rehearsal logout shape now heals in the runway with minutes of slack); Item 5 display
  fixes (plain-language in-play balance note — "Bet in play: the $9.52 stake is out of
  the Bet365 balance. Books update when it settles." — plus a SYSTEM ACTIVITY freshness
  line; site commit `7201fa0`); Item 6 pre-slate checklist
  (`hidden_files/pre_slate_checklist/pre_slate_check.py` — settler/slip/session/capture/
  queue/services/disk; wired into di-daily-overseer item 2e as the standing resume
  gate); Item 7 live outcome + fastest settlement (new `live_outcome.py`: the bot
  proves win/loss from its own score record with goal-stands confirmation, frees the
  sequencing gate on proof, credits money only on balance proof; channels in order
  score → balance → Settled-tab audit; FT→booked lag now ~60s vs never on the old
  path). Production shas after landing: settle_fast `f95bf674…`, live_outcome
  `b129e7d3…`, runner `f17dcb62…`, flow `82314319…`, ledger `24fdefbc…`,
  capture_gate `6d1d542e…`, vision_nav `836304d6…`, smart `1afc78d8…`.
  (5) *Score-write fix* (user-spotted on the voice call: bet 365's history card showed
  no score): the new booking paths never wrote `bets.final_score`. Fix writes the
  proven score at booking in both paths + a tracker catch-up pass for any booked row
  missing one (only when the proven grade agrees with the booked status). Benches
  9/9 + 13/13, regressions 19/19 + 54/54. Landed 4:32 PM (settle_fast `3ef365d9…`,
  live_outcome `c6689a13…`); bet 365 backfilled `1-0` from its own live_outcome_final
  record and the site export verified `final_score "1-0"`.
  (6) *The soak false alarm + fixture-liveness protocol*: the first post-landing
  rehearsal soak scored 0/14 and looked like a navigation regression; the diagnosis
  (`soak_failure_diagnosis_report.md`) proved 13/14 runs were fed FINISHED fixtures at
  the tail of the European card (two "failures" were the establisher's correct
  FINISHED verdicts), every landed change was exonerated, and a control run on the
  landed code passed dry_run_complete. The rehearsal watch now verifies fixture
  liveness at loop start and before each run, and scores proven-finished fixtures as
  `fixture_invalid` (excluded, never retried). Re-soak on live fixtures: **3
  dry_run_complete**, balances agree, bets unchanged — gate passed; fix_landed +
  resumed appended 5:01 PM; dashboard verified `live`.
  Residuals for the overseer: (a) the runner's open-bet watch stamped zero
  `open_bet_read` rows for bet 365 — find out why once; (b) 2 stale Nov 27/28
  `placed_pending` rows (Macarthur FC, Sportivo Trinidense) — reconcile or write off
  with evidence; (c) Item 3 Stage A latency savings are log-projected, not live-benched;
  (d) one re-soak run hit a volatile minor-league market that repriced/vanished
  mid-relocate — the guards correctly refused an unconfirmed tap (no defect).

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

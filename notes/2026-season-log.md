# 2026 season log — every week, every move

The running history of **what changed and why**, one entry per week for the whole season.
`2026-draft-log.md` scores the *draft*; this file scores the *in-season management*, so at
season's end the same question can be asked of both: was the thinking right, or did it just
happen to work?

**How to keep it:** fill in the week's section after each capture. Keep each reason to 1–2
sentences, and record the argument *against* a move where one exists so a lucky call can't
later be mistaken for a good one.

> **Opponent labels are the Yahoo team id** (Team 01 = team 1 … Team 12 = team 12; ours is id 7),
> per the anonymisation policy in the README. ⚠️ `draft.json`'s `league_totals` uses a *different*
> scheme — draft-time projection rank — so `Team NN` there is **not** the same team as `Team NN`
> here. Never join the two on the label.

## Season scoreboard

Regular season is **weeks 1–14**; weeks 12–14 rematch weeks 1–3. Playoffs are weeks 15–17 (top 6).

| Wk | Date | Opponent | Proj | Actual | Opp | Result |
|---:|---|---|---:|---:|---:|---|
| 1 | 2026-09-13 | Team 02 | 109.52 | 95.16 | 106.02 | **L** |
| 2 | 2026-09-20 | Team 01 | 103.59 | 94.10 | 90.46 | **W** |
| 3 | 2026-09-27 | Team 04 | 117.18 | 106.74 | 109.08 | **L** |
| 4 | 2026-10-04 | Team 05 | 107.87 | 117.88 | 89.82 | **W** |
| 5 | 2026-10-11 | Team 09 | 97.69 | 98.24 | 120.24 | **L** |
| 6 | 2026-10-18 | Team 08 | 104.31 | — | — | pending |
| 7 | 2026-10-25 | Team 12 | — | — | — | — |
| 8 | 2026-11-01 | Team 06 | — | — | — | — |
| 9 | 2026-11-08 | Team 10 | — | — | — | — |
| 10 | 2026-11-15 | Team 03 | — | — | — | — |
| 11 | 2026-11-22 | Team 11 | — | — | — | — |
| 12 | 2026-11-29 | Team 02 *(rematch, wk 1)* | — | — | — | — |
| 13 | 2026-12-06 | Team 01 *(rematch, wk 2)* | — | — | — | — |
| 14 | 2026-12-13 | Team 04 *(rematch, wk 3)* | — | — | — | — |
| 15 | 2026-12-20 | TBD | — | — | — | 🏆 playoffs R1 |
| 16 | 2026-12-27 | TBD | — | — | — | 🏆 playoffs R2 |
| 17 | 2027-01-03 | TBD | — | — | — | 🏆 final |
| 18 | 2027-01-10 | — | — | — | — | off (league ends wk 17) |

**Record: 2–3.** Running lineup efficiency: 89.9% (5 complete weeks: 512.12 started of 569.50 optimal).

⚠️ `analyze.py`'s "left on bench" is cruder than these figures: best bench score minus worst starter
score, ignoring positions (week 2 reports 24.38 = Shough − Lions DEF, which is not a legal swap). The
slot-by-slot optimals in this log are the ones to trust until the script learns position rules.

⚠️ The `Proj` column is not one consistent measure, because Yahoo shows several. Week 1's 109.52
is the plain sum of the nine starters' projections. Week 2's 103.59 is the *blended* figure — eight
starters' projections plus the Lions' −2.00 actual — because their game was already final at
capture. Yahoo separately displayed 110.66 (the pure projection sum, ignoring the DEF result).
`analyze.py` never reads this column; it scores the per-player `proj` values.

**Every opponent appears exactly once before week 12.** Team 03 is a real opponent here (week 10) —
note that `draft.json` has *no* Team 03, because its labels are projection rank and rank 3 is ours.
That is the clearest illustration of why the two label schemes must never be joined.

## Season ledger — roster transactions

| Date | Wk | Type | In | Out | Cost |
|---|---|---|---|---|---|
| 2026-09-19 | 2 | Add / drop | Harrison Butker (KC, K) | Romeo Doubs (NE, WR) | Free agent — no waiver claim spent |
| 2026-09-24 | 3 | IR | Alec Pierce (IND, WR) → IR | — | Free — Yahoo already IR-eligible; opens a bench spot |
| 2026-10-01 | 4 | Add (FA) | Jakobi Meyers (JAX, WR, bye 7) | — (empty spot) | Free: no waiver priority used (still 3rd). Johnston, the planned claim, was never submitted and went to another team |
| 2026-10-10 | 5 | Waiver claim | Courtland Sutton (DEN, WR, bye 10) | Kaelon Black (SF, RB) | Waiver priority 3rd → 12th |
| 2026-10-15 | 6 | Add / drop (FA) | Chiefs (KC, DEF) | Eddy Pineiro (SF, K) | Free agent, no priority used. Streams the Lions' bye |

**Trades: none.** The draft log carries a standing recommendation to trade an RB for a WR (1st in
projected RB points, 10th in WR). Deadline **2026-11-28**, league vote.

## Bye-week planner

Current roster byes, and whether the position is covered.

| Wk | On bye | Covered? |
|---:|---|---|
| 5 | McMillan (WR), Butker (K) | ✅ Meyers covers WR2. Pineiro covers K |
| 6 | Jones (RB), **Lions (DEF)** | ✅ Chiefs streamed (Pineiro dropped). Lloyd at RB2 |
| 8 | McCaffrey (RB), Shough (QB) | ⚠️ QB depends on Lamar's ankle; RB is Jones/Lloyd (+ Hall if back). Black and Pineiro are gone |
| 10 | Goedert (TE) | ✅ Fannin covers (Goedert is out "a few weeks" with an MCL sprain anyway) |
| 11 | Fannin (TE), Lloyd (RB) | ✅ Goedert covers |
| 13 | Lamar (QB), Hall (RB), Pierce (WR) | ✅ Shough covers QB |
| 14 | Pickens (WR) | ✅ McMillan + Pierce |

**Two real holes: week 5 WR2 and week 6 DEF.** Everything else is covered by the draft's bye-spread rule
(H4). Dropping Doubs removed the only week-11 WR bye, which no longer matters now that no WR
is on bye that week.

---

## Week 1 — **L** 95.16 to 106.02 (vs Team 02)

Post-draft roster, untouched. No adds, no drops, no lineup changes.

### Lineup as played

| Slot | Player | Proj | Actual | Δ |
|---|---|---:|---:|---:|
| QB | Lamar Jackson | 19.34 | 24.96 | +5.62 |
| RB | Christian McCaffrey | 17.45 | 11.30 | −6.15 |
| RB | Breece Hall | 14.24 | 18.80 | +4.56 |
| WR | George Pickens | 13.25 | 4.30 | −8.95 |
| WR | Tetairoa McMillan | 12.46 | 8.00 | −4.46 |
| TE | Harold Fannin Jr. | 8.68 | 3.10 | −5.58 |
| W/R/T | MarShawn Lloyd | 9.96 | 3.70 | −6.26 |
| K | Eddy Pineiro | 7.04 | 11.00 | +3.96 |
| DEF | Lions | 7.10 | 10.00 | +2.90 |
| | **Started** | **109.52** | **95.16** | **−14.36** |

### Bench

| Player | Pos | Proj | Actual | Δ |
|---|---|---:|---:|---:|
| Tyler Shough | QB | 18.36 | 25.20 | +6.84 |
| Dallas Goedert | TE | 7.85 | **21.70** | **+13.85** |
| Aaron Jones Sr. | RB | 7.78 | 10.00 | +2.22 |
| Alec Pierce | WR | 7.57 | 8.10 | +0.53 |
| Kaelon Black | RB | 3.48 | 7.50 | +4.02 |
| Romeo Doubs | WR | 8.14 | 0.00 | −8.14 |

**Optimal 124.10 · started 95.16 · 28.94 left on the bench · 76.7% efficiency.**
Optimal was Shough · Hall + McCaffrey · Pierce + McMillan · Goedert · Jones · Pineiro · Lions.

One decision decided it: **Goedert over Fannin was +18.60 against a 10.86 margin of defeat** — that
swap alone wins the week. Jones over Lloyd (+6.30) was real but not enough on its own.

---

## Week 2 — **W** 94.10 to 90.46 (vs Team 01)

### Result (finalised 2026-09-24)

| Slot | Player | Proj | Actual | Δ | Line |
|---|---|---:|---:|---:|---|
| QB | Lamar Jackson | 19.43 | 15.80 | −3.63 | 235 yds, 1 TD, 1 INT |
| RB | Christian McCaffrey | 19.70 | 20.60 | +0.90 | 10-23-2 rush, 4-43 rec |
| RB | Breece Hall | 13.21 | 11.70 | −1.51 | 16-29 rush, 5 tgt 5-63 |
| WR | George Pickens | 13.90 | 7.00 | −6.90 | 8 tgt 6-40 |
| WR | Tetairoa McMillan | 11.37 | 12.60 | +1.23 | 10 tgt 5-101 |
| TE | Dallas Goedert | 8.35 | 0.90 | −7.45 | 3 tgt 1-4 — **MCL sprain in-game** |
| W/R/T | Aaron Jones Sr. | 12.02 | 10.50 | −1.52 | 23-105 rush, 0 tgt |
| K | Harrison Butker | 7.61 | 17.00 | +9.39 | 3 FG, 3 PAT |
| DEF | Lions | 5.07 | −2.00 | −7.07 | 41 allowed |
| | **Started** | | **94.10** | | |

Bench: Shough 22.38 · Fannin 7.90 (6 tgt 5-54) · Lloyd 7.60 (6-20-1, fumble lost) · Pineiro 5.00 · Black 2.50 · Pierce 1.60 (heel — headed to IR).

**Optimal 107.68 · started 94.10 · 13.58 left · 87.4% efficiency.** The two misses were Shough over
Lamar (+6.58) and Fannin over Goedert (+7.00).

**Scoring the calls.** The TE swap lost 7.00, but Goedert was hurt during the game, so this is an
injury, not a misread of usage. Fannin's 6 targets do confirm he's involved. The Butker add paid off
(+12.00 over Pineiro), though Pineiro turned out to be active, so the +0.61 swap-back would have cost
12. Kicker variance swamps a 0.61 gap. Jones over Lloyd was +2.90 and backed by volume (23 carries).
QB: Lamar over Shough was right on projection (+2.68) and lost 6.58. That's variance and not worth
chasing.

### Pre-game (2026-09-19)

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **+ Butker / − Doubs** | — | Pineiro missed all three practices with an illness and SF said it would sign a practice-squad kicker; with no backup K, that slot risked a zero in a two-point matchup. Doubs was the weakest asset — 0.00 on 3 targets in week 1, 10% started. |
| 2 | **Goedert in, Fannin out** (TE) | +0.26 | Projections were tied, so usage broke it: Goedert 5 tgt / 77 yds on a winning offence, Fannin 3 tgt / 21 yds in a 10–34 loss. Not because Goedert scored 21.70 — two TDs supplied 12 of that and it won't repeat. |
| 3 | **Jones in, Lloyd out** (W/R/T) | +1.21 | Lloyd ran 2.8 ypc with zero receiving work; Jones beat his projection, scored, and catches passes in half-PPR. |
| 4 | **Butker in, Pineiro out** (K) | −0.61 | Safe default so an inactive Pineiro can't leave a zero. Reversible until ~2:55pm Sunday — if Pineiro is active, swap back for +0.61. |

**Why Butker specifically:** top FA kicker (7.61) *and* he kicks at 8:20pm, after the 4:25 SF game,
so the call waits for the injury news instead of guessing.

**What the drop cost:** bench is now 3 WRs deep for 2 WR + flex. The house bye rule still holds
(WR byes 14/5/13).

### Opponent snapshot — Team 01 (as of 2026-09-19 09:35)

| | Us | Team 01 |
|---|---:|---:|
| Record | 0–1 (11th) | 1–0 (6th) |
| Orig proj | 110.72 | 100.76 |
| Current proj | **103.65** | 100.76 |
| Win probability | **53% favourite** | 47% |

**Why 110.72 became 103.65 — it is entirely the Lions, and nothing else.** The eight non-DEF
starters sum to 105.65, so:

```
105.65 + Lions projection  5.07  = 110.72   ("Orig Proj", frozen pre-kickoff)
105.65 + Lions actual     −2.00  = 103.65   (current)
                                   −7.07
```

No player was downgraded; Aaron Jones actually rose 12.02 → 12.08. "Orig Proj" is frozen at the
pre-game projection while the live figure swaps in real results as they land — the same mechanism
as the `capture.md` my_proj trap, just shown side by side.

Read the **matchup page** for these figures, never the standings page — standings interleaves both
teams' numbers into one flat text column and is easy to misattribute. The players-remaining count
identifies the sides: ours shows 8 (our DEF has played), theirs 9.

### Lineup verified optimal (2026-09-19 09:35)

Nothing on the bench beats a starter on projection:

| Slot | Starting | Best alternative | |
|---|---|---|---|
| QB | Lamar 19.43 | Shough 16.75 | ✓ |
| RB | McCaffrey 19.70 · Hall 13.21 | Lloyd 10.81 · Black 6.00 | ✓ |
| WR | Pickens 13.90 · McMillan 11.37 | Pierce 9.78 | ✓ |
| TE | Goedert 8.35 | Fannin 8.09 | ✓ deliberate — see below |
| W/R/T | Jones 12.08 | Lloyd 10.81 | ✓ |
| K | Butker 7.61 | Pineiro 8.22 (Q) | ✓ safe default |
| DEF | Lions −2.00 | — | locked |

The only outstanding lever is Pineiro's +0.61 if he is active at ~2:55pm. No news change as of
09:35: still questionable with the illness, no practice-squad kicker signed yet.

Their lineup is WR-strong (Chase, Samuel) against our weakest group — the draft log's standing
RB-for-WR trade is the structural answer, and the week 12 rematch is the reason to act before the
2026-11-28 deadline.

### 🚫 The slot lost before the weekend

Lions DEF finished **−2.00** Thursday night and locked, against the Bills — who give up the
**fewest** fantasy points to defences in the league. **The DEF decision has a Thursday deadline,
not a Sunday one**, and the Wednesday reminder's six-point checklist doesn't currently mention it.

### Did the opponent drive these decisions?

**The fantasy opponent (Team 01) changed the *threshold*, not the *picks*.** The matchup projected
102.73 vs 100.77 before any changes, and that 1.96-point margin is why marginal upgrades were worth
making at all. But no player was chosen *because of* Team 01.

**The NFL defences did *not* drive these calls, and at week 2 they shouldn't.** Two reasons.

**1. The projection already contains the matchup.** Rotowire's weekly numbers are opponent-adjusted
— that is what makes them weekly rather than seasonal. Goedert 8.35 and Fannin 8.09 are *post*-
matchup figures, so benching Goedert because TB is soft against TEs would count the matchup twice.

**2. The points-against table is one game per team, and is often circular.** Washington ranked
3rd-worst against TEs entering week 2 on a line of 4 rec / 77 yds / 2 TD / 21.70 — that is
*Goedert's own week 1 game*, and nothing else. Pittsburgh "allows the fewest to WRs" off a single
game in which one target went to a receiver. These are not defensive properties yet; they are a
list of who each defence happened to face.

| Player | Faces | Rank vs position | Worth |
|---|---|---|---|
| Aaron Jones (started) | @ CHI | 7th most to RBs | 1 game — directional only |
| MarShawn Lloyd (benched) | @ NYJ | 2nd fewest to RBs | 1 game — directional only |
| Romeo Doubs (dropped) | vs PIT | Fewest to WRs | 1 game, and PIT faced 1 WR target |
| Harrison Butker (started) | vs IND | 4th most to Ks | 1 game — directional only |
| Lions (locked, −2.00) | @ BUF | Fewest to DEFs | Confirmed the hard way |
| Goedert (started) | @ TEN | 12th most to TEs | Argues for Fannin — overruled |
| Fannin (benched) | @ TB | 4th most to TEs | Argues for Fannin — overruled |

Treat the column above as directional only. Minnesota ranks 32nd against RBs partly *because
Lloyd's own 3.70 is in their column* — so using it as evidence for benching Lloyd would be
circular. The move stands on usage.

**The TE swap went against the matchup table deliberately.** Fannin has the friendlier draw. He was
benched anyway because Rotowire projects Goedert higher *despite* that draw, and because Fannin's
3 targets came in a 10–34 loss — a script where Cleveland threw constantly. Not being involved when
your team is forced to pass is worse than a low target count in a normal game. **If Fannin outscores
Goedert, examine this first.**

---

## Week 3 — **L** 106.74 to 109.08 (vs Team 04)

### Result (finalised 2026-09-28)

| Slot | Player | Proj | Actual | Δ | Line |
|---|---|---:|---:|---:|---|
| QB | Lamar Jackson | 22.80 | 20.44 | −2.36 | 186 yds, 2 TD; 50 rush |
| RB | Christian McCaffrey | 18.81 | 19.60 | +0.79 | 75 rush, 1 TD; 41 rec |
| RB | Breece Hall | 14.26 | 7.00 | −7.26 | 32 rush; 3-23 — **thigh, left in 4th qtr** |
| WR | George Pickens | 13.31 | 11.70 | −1.61 | 7-82 |
| WR | Tetairoa McMillan | 11.63 | 2.70 | −8.93 | 2-17 |
| TE | Harold Fannin Jr. | 8.47 | **20.60** | +12.13 | 7-51, 2 TD |
| W/R/T | Aaron Jones Sr. | 11.46 | 11.70 | +0.24 | 58 rush; 5-34 |
| K | Harrison Butker | 8.99 | 6.00 | −2.99 | 1 FG, 3 PAT |
| DEF | Lions | 7.45 | 7.00 | −0.45 | 5 sacks, 1 FR, 24 allowed |
| | **Started** | **117.18** | **106.74** | **−10.44** | |

Bench: **Shough 24.80** (255 yds, 4 TD, 2 fum lost) · Pineiro 8.00 · Lloyd 2.80 · Black 1.70 · Goedert 0.00 (O) · Pierce IR.

**Optimal 113.10 · started 106.74 · 6.36 left · 94.4% efficiency**, the best week so far. The two misses
were Shough over Lamar (+4.36) and Pineiro over Butker (+2.00). **Shough alone would have won**
(111.10 vs 109.08). Pineiro alone would not (108.74).

### Why it felt like a disaster, and what it actually was

Yahoo had us at **117.49 vs 95.26** by kickoff: Team 04 started Baker Mayfield after he was ruled
**out** and played the whole week with a 0.00 at QB. We were ~22-point favourites and lost by 2.34.

The lineup didn't cause that. Every decision was right on projection, and the ones that failed failed
on variance:

| Call | Scoring | Verdict |
|---|---|---|
| Fannin at TE | +20.60 vs Goedert's 0.00 | ✅ Forced, and it was the best score on the team |
| Jones over Lloyd (Q knee) | 11.70 vs 2.80, **+8.90** | ✅ Right on usage. He played a full role, so the "limited snaps" argument against it didn't happen |
| Lamar over Shough | −4.36 | ❌ outcome, ✅ process — a 3.57 projection gap is not near-tied. See the pattern note below |
| Butker over Pineiro | −2.00 | Coin flip (0.11). Kickers are noise |
| Lions over Bills | 7.00 | Fine. The Hall correlation cut both ways: Lions 7.00, Hall 7.00 |

**What actually lost it: McMillan −8.93 and Hall −7.26**, two starters with intact roles who got 2 catches
and a thigh injury. There was no lever for either of them.

**The Shough pattern.** Shough has outscored Lamar three weeks running: +0.24, +6.58, +4.36, for
**+11.18 total**. Both are starting-calibre, so this is one trend over three games. Yahoo's
projection has not moved toward it (week 4: Lamar 21.86, Shough 20.07), which says either the market
knows something about Shough's volatility (two fumbles in week 3) or it's slow. **Rule stays: start
the higher projection unless within ~1 point.** Re-check after week 6. If it's still going, the
projection is systematically underrating Shough, and that's a finding about projections worth
recording, not a hunch.

**Structural note:** WR is still the weak unit, now −4.94 per WR-start against projection over three weeks
(n=6, small). That is the draft log's RB-for-WR trade argument again, with one more data point.

### Pre-game (2026-09-24)

*Byes: none. Reviewed Thursday 2026-09-24, before TNF (ATL @ GB). No starter plays Thursday.*
*Pre-game projection 117.18 vs 110.23, 56% favourite.*

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Fannin in, Goedert out** (TE) | +8.47 | Forced. Goedert has an MCL sprain, is out "a few weeks" (D, 0.00 proj), and PHI signed Zach Ertz. Fannin earned the slot on usage anyway (6 tgt in week 2). Goedert stays rostered because he's the only PHI player (favourite-team rule). |

Before the swap the projection was 108.71 vs 110.23 (49% underdog). After: 117.18, 56% favourite.

### Held deliberately

| Slot | Kept | Over | Gap | Why |
|---|---|---|---:|---|
| W/R/T | Jones (Q) | Lloyd | 3.41 | Jones is the workhorse (23 carries with Mason on IR). His knee kept him out Wednesday, but he **returned to practice Thursday**. Lloyd: 3.3 ypc and a fumble. **Lloyd plays Thursday and locks tonight, so the call is made now.** If Jones is inactive Sunday, the only fallback is Black (4.90, same 4:05 window). EV at ~85% chance he plays is ≈10.5, still above Lloyd's 8.05. |
| K | Butker | Pineiro | 0.11 | Coin flip. Left alone. |
| DEF | Lions | Bills (best FA, 6.98) | 0.47 | No free agent projects higher. Known cost: they face NYJ, so a big Lions day partly comes out of Breece Hall's. |
| QB | Lamar | Shough | 3.57 | Not close enough to override. |

**The argument against the Jones call:** a Q back with a knee on a short week can be limited to a
reduced share even when he's active. Lloyd's 8.05 is a guaranteed floor that Jones doesn't have. If
Jones is active but plays under ~50% of snaps, count that against this call.

### Roster problems this exposed
- **Pierce is going on NFL IR** (aggravated heel, no timeline). ✅ Moved to our IR slot 2026-09-24
  (Yahoo already accepted him). That opens a bench spot, so a WR add needs no drop.
- 🦅 **Favourite-team rule relaxed in season (2026-09-24).** It still shapes the draft, but a PHI
  player may now be dropped whenever keeping one costs value. Goedert stays for now as TE2.
- **WR depth is zero.** Pickens + McMillan only, and **week 5 (McMillan bye) has no WR2**. Add a WR
  before then, with a bye other than 5 or 14. The freed Pierce slot pays for it.
- **Two kickers and a hurt Goedert** tie up three bench spots for little weekly value. After week 5
  (Butker's bye) one kicker can go.

## Week 4 — **W** 117.88 to 89.82 (vs Team 05)

### Result (finalised 2026-10-08)

| Slot | Player | Proj | Actual | Δ | Line |
|---|---|---:|---:|---:|---|
| QB | Lamar Jackson | 20.90 | 18.88 | −2.02 | 222 yds, 2 TD — **left ankle, out after halftime** |
| RB | Christian McCaffrey | 17.57 | 14.50 | −3.07 | 52 rush, 1 TD; 18 rec |
| RB | Aaron Jones Sr. | 12.81 | 14.80 | +1.99 | 94 rush; 4-34 |
| WR | George Pickens | 12.44 | 8.50 | −3.94 | 2-75 |
| WR | Tetairoa McMillan | 12.33 | **38.20** | +25.87 | 14-192-2 |
| TE | Harold Fannin Jr. | 9.40 | 10.20 | +0.80 | 3-27-1 |
| W/R/T | Jakobi Meyers | 8.00 | 4.80 | −3.20 | 3-33 |
| K | Harrison Butker | 8.60 | 6.00 | −2.60 | 1 FG, 3 PAT |
| DEF | Lions | 5.82 | 2.00 | −3.82 | 32 allowed |
| | **Started** | **107.87** | **117.88** | **+10.01** | |

Bench: Shough 15.94 · Lloyd 7.40 (5-36 receiving) · Pineiro 6.00 · Black 1.30 · Hall, Goedert DNP.

**Optimal 120.48 · started 117.88 · 2.60 left · 97.8% efficiency**, the best week so far.

**Scoring the calls.**
- ✅ **Lloyd for Hall** (RB). Hall didn't play, so starting him would have meant a zero.
- ✅ **Holding Lamar over Shough.** Lamar scored 18.88 in one half against Shough's full-game 15.94.
- ❌ **Meyers over Lloyd at flex, −2.60.** The case was Lloyd's falling snap share, but he caught 5 passes, so
  his role turned into receiving work that snap counts didn't capture. This is a small miss, and the lesson is
  specific: **for a back, look at targets as well as snaps.**
- McMillan's 38.20 was a ceiling game, not a new baseline: 14 catches after 2 the week before.

## Week 4 — the pre-game plan (2026-10-01)

*Byes: none. First reviewed Monday 2026-09-28; lineup set Thursday 2026-10-01 before TNF (PIT @ CLE). Team 05 is 2–1 and 1st.*

Since Monday, Hall has been downgraded to **D** (thigh, week-to-week) and Lamar to **Q** (back), and
the matchup slid from 51% to a 49% underdog (104.32 vs 107.23). The planned Johnston claim was never
submitted (the agent was blocked; see the week 3 review), and another team claimed him.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **+ Jakobi Meyers** (FA, no drop) | — | Cleared waivers, so this cost no priority, and projects higher than Johnston did (8.00 vs 7.57). Led JAX with 8 targets (7-64-1) in week 3. Bye 7, which clashes with no other WR. Fixes week 5 |
| 2 | **Lloyd in, Hall out** (RB) | +2.75 | Hall didn't practice and is expected to be ruled out. No FA RB beat Lloyd (best: Chris Rodriguez Jr. 5.83) |
| 3 | **Meyers to flex, Jones to RB, Lloyd benched** | +0.80 | Near-tied, so usage decides it (rule 4). Lloyd is now **RB3** in Green Bay, with snaps falling 30 → 16 → 15 (22.7%). Meyers is his team's top target |

Result: 107.87 vs 107.23, which Yahoo calls 50/50. That's +3.55 on the Thursday-morning lineup.

| Slot | Starting | Proj | Note |
|---|---|---:|---|
| QB | Lamar (Q) | 20.90 | Shough 19.51 on bench, plays **MNF** — a free fallback |
| RB | McCaffrey · Jones | 17.57 · 12.81 | |
| WR | Pickens · McMillan | 12.44 · 12.33 | |
| TE | Fannin | 9.40 | 🔒 **Locks tonight** (TNF vs PIT) |
| W/R/T | Meyers (Q) | 8.00 | Thumb from camp, limited every week, has played every game |
| K | Butker | 8.60 | Pineiro 8.41, coin flip |
| DEF | Lions | 5.82 | Sun night @ CAR. Same game as McMillan |

### The plan for the rest of the week

| When | What |
|---|---|
| **Thu 8:15 pm** | Fannin locks. Nothing to do |
| **Sun ~11:30 am ET** (inactives) | **Lamar** inactive → Shough to QB. **Meyers** inactive → Lloyd to flex (Hall if, against the odds, he's active). Both are 1:00 kickoffs, so this is the last window |
| **Mon night** | Re-capture after ATL @ NO and set `complete: true` |
| **Before Thu Oct 8** (week 5) | McMillan + Butker are on bye: Meyers to WR, Pineiro to K. Check Hall's status for RB2 |
| **Before Thu Oct 15** (week 6) | Lions + Jones on bye: **stream a DEF**. The roster is full now, so drop **Pineiro** (Butker is back) |

**The argument against move 3:** Meyers carries a Q, and the 0.80 gain is inside projection noise.
The case for it rests on Lloyd's role shrinking three weeks running, which is repeatable usage
rather than one bad game. If Lloyd outscores Meyers, check whether Green Bay's backfield
shifted before calling it a mistake.

## Week 5 — **L** 98.24 to 120.24 (vs Team 09)

### Result (finalised 2026-10-15)

| Slot | Player | Proj | Actual | Line |
|---|---|---:|---:|---|
| QB | Tyler Shough | 17.51 | **1.84** | 96 yds, 0 TD, 2 INT |
| RB | Christian McCaffrey | 15.86 | 15.80 | 68 rush, 1 TD |
| RB | Aaron Jones Sr. | 12.98 | 17.20 | 113 rush, 1 TD, fumble lost |
| WR | George Pickens | 12.43 | 23.50 | 9-130-1 |
| WR | Courtland Sutton | 8.59 | 8.80 | 3 tgt 2-18-1 |
| TE | Harold Fannin Jr. | 8.83 | **0.90** | 4 tgt 1-4, in rain behind 8 sacks |
| W/R/T | MarShawn Lloyd | 8.94 | 16.20 | 2 rush TD |
| K | Eddy Pineiro | 7.59 | 7.00 | |
| DEF | Lions | 6.19 | 7.00 | 5 sacks, 1 INT |
| | **Started** | | **98.24** | |

Bench: Goedert 6.80 (9 tgt 6-38) · Meyers 4.70 · Lamar, Hall out · McMillan, Butker bye.

**Optimal 104.14 · started 98.24 · 5.90 left · 94.3% efficiency.** Lost by 22.00; no swap on the
roster would have flipped it.

**Scoring the calls.**
- ✅ **Sutton over Meyers** at WR, +4.10.
- ✅ **Lloyd at flex.** He scored 16.20, and the Saturday reversal of the plan to flex Sutton was right.
- ✅ **Shough for Lamar.** Lamar was ruled out, so this was forced. Shough's 1.84 is what lost the week.
- ❌ **Fannin over Goedert, −5.90.** The tiebreak said Fannin on route share. Goedert's target share turned
  out to be the better signal, because Philadelphia was missing Smith and Barkley.
- **Shough-pattern update:** the trend from week 3 (Shough beating Lamar three weeks running) is now
  muddied. Shough's two starts since are 15.94 and 1.84. Three good weeks were a small sample, and this
  is why the log flagged it as one.

## Week 5 — the pre-game plan (2026-10-08)

*Byes: McMillan (WR), Butker (K). Lineup set Thursday 2026-10-08 before TNF (TB @ DAL, where Pickens plays).*

As found, the lineup read **72.59 vs 111.22 (17%)**: both bye-week players were in starting slots, and
**Lamar had dropped to 8.34**. He hurt his left ankle in week 4, was seen in a boot, and is reported unlikely
to play Sunday night.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Shough in, Lamar out** (QB) | +9.66 | Lamar is unlikely to play and his game is Sunday night. Shough plays at 1:00, so waiting for the official status isn't an option. Revisit only if Lamar is cleared by Saturday |
| 2 | **Meyers to WR**, McMillan benched | +7.46 | McMillan bye |
| 3 | **Lloyd to flex** | +7.91 | Best rostered flex. He had 5 catches in week 4 |
| 4 | **Pineiro in, Butker out** (K) | +7.59 | Butker bye |
| 5 | **Waiver claim: + Sutton / − Black** | — | Sutton (DEN, bye 10) is the top FA flex at 8.60 and a real WR3 for the season. Black is a handcuff (7.50, 2.50, 1.70, 1.30) and is Q himself. Costs waiver priority (3rd) |

Result after the moves: 97.75 vs 111.22. Still an underdog, because Team 09 projects strongly at every
slot (Goff, Lamb, LaPorta).

**Held:** Fannin over Goedert. Goedert only returned to practice on Wednesday (limited), so his 3.33
reflects the doubt.

### Saturday update (2026-10-10)

The live projection is now **108.76 vs 97.97, a 62% favourite.** Pickens scored **23.50** on Thursday
(9-130-1), while their CeeDee Lamb managed 1.90. Lamar was officially ruled **Out**, which confirms the
Shough call.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 6 | ✅ Sutton claim succeeded (− Black) | — | Waiver priority fell 3rd → 12th |
| 7 | **Sutton in, Meyers out** (WR) | +1.23 | The gap is over a point, so projection decides it. Usage is level (Sutton 7 and 6 targets, Meyers 8 and 4). Sutton's efficiency is poor (1-4 on 6 targets in week 4), but the projection already prices that |
| — | **Lloyd kept at flex**, *not* Sutton | — | **Reverses Thursday's plan.** Lloyd's projection rose to 8.94, above Sutton's 8.59, and his usage backs it: he led Green Bay's backfield with 55% of snaps and caught 5 of 5 targets once Brooks (ankle) went out |
| — | **Fannin kept over Goedert** (TE) | 0.27 | Near-tied, so usage decides. Fannin runs a route on ~78% of dropbacks. Goedert is in his first game back from the MCL and may share snaps. *Against:* with DeVonta Smith out, Goedert could see more volume |

### The original plan (Thursday)

| When | What |
|---|---|
| **Thu 8:15 pm** | Pickens locks (vs TB) |
| **Sat Oct 10** | Sutton claim processes. **If it lands, start him at flex over Lloyd** (8.60 vs 7.91) before 1:00 Sunday. Lloyd plays at 1:00 and Sutton at 4:05, so this can't wait until Sunday afternoon |
| **Sun 9:30 am** | Meyers plays in London (vs PHI) and locks first |
| **Sun 1:00 pm** | Last window for Shough/Lamar, Lloyd/Sutton, Jones and Fannin |
| **Mon night** | Re-capture and finalise |

**The argument against the QB move:** if Lamar unexpectedly plays, we've benched a 21-point QB for an
18-point one. Since Shough's game is three hours earlier, the decision can't wait for Lamar's status. A
boot and an "unlikely" report make it clear-cut on expected value.

## Week 6 — **W** 114.56 to 86.90 (vs Team 08)

### Result (finalised 2026-10-22)

| Slot | Player | Proj | Actual | Line |
|---|---|---:|---:|---|
| QB | Tyler Shough | 17.78 | **26.96** | 144 pass, 3 TD; 32 rush, 1 TD |
| RB | Christian McCaffrey | 18.16 | 26.20 | 64 rush, 2 TD; 9-53; fumble lost |
| RB | MarShawn Lloyd | 11.20 | **1.00** | 8 rush, 10 yds |
| WR | George Pickens | 12.10 | 10.30 | 6-73 |
| WR | Tetairoa McMillan | 11.58 | 11.60 | 6-86 |
| TE | Dallas Goedert | 9.00 | 9.10 | 6-61 |
| W/R/T | Harold Fannin Jr. | 8.43 | **1.40** | 1-9 |
| K | Harrison Butker | 8.32 | 13.00 | 3 FG |
| DEF | Chiefs | 7.74 | 15.00 | 6 allowed, 4 sacks, 1 INT |
| BN | Jakobi Meyers | 7.49 | 10.80 | 5-83 |
| BN | Courtland Sutton | 7.10 | 2.90 | 2-19 |

**Optimal 123.96 · started 114.56 · 9.40 left on the bench · 92.4% efficiency.**

The one miss was the Saturday flex switch: Fannin (1.40) over Meyers (10.80) cost 9.40. The projection
(+0.94) and the target share both said Fannin, so this was a sound call that lost, not a process error.
But it is Fannin's second straight dud (0.90, then 1.40), so his week 7 usage is worth watching.
The Chiefs stream (15.00) and Goedert over Fannin at TE (9.10 vs 1.40) were right.

### Pre-game (2026-10-15 to 10-17) · projected 102.99 vs 96.19 · 57% favourite
*Byes: Jones (RB), Lions (DEF). Lineup set Thursday 2026-10-15 before TNF (SEA @ DEN, where Sutton plays and is benched).*

The lineup as found was **83.99 vs 96.19 (37%)**: Jones and the Lions sat in starting slots on their byes,
and McMillan (back from his bye) was still on the bench.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **+ Chiefs DEF / − Pineiro** (FA) | +7.74 | Top FA DEF vs LAC, ~1 point clear of the Panthers. Free to start, so no waiver priority was used (we're 12th). Dropped Pineiro rather than Butker: Pineiro still has a week-8 bye, Butker's is used, and 0.58 between kickers is noise |
| 2 | **Lloyd to RB** for Jones | +10.95 | Jones bye |
| 3 | **McMillan in, Sutton out** (WR) | +4.49 | McMillan back from bye at 11.59 |
| 4 | **Meyers to flex** over Sutton | +0.40 | Near-tied, so usage decides: Sutton's targets are down to 5.0/game (3 in week 5) despite an 81% snap share. Sutton plays Thursday, so it had to be decided now |
| 5 | **Goedert in, Fannin out** (TE) | −0.15 | Near-tied, so usage decides: Goedert had 9 targets (team-high) on a depleted Philadelphia, while Fannin had 4. The reason is the target count, not last week's 6.80 vs 0.90 |

Result: **102.99 vs 96.19, 57% favourite.**

### Saturday update (2026-10-17)

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 6 | **Fannin to flex, Meyers benched** | +0.94 | TE is flex-eligible, and Thursday's review missed that. Near-tied, so usage decides, and it agrees with the projection: Fannin has 27 targets in 5 games (5.4/game), a 93% snap share and red-zone work (3 TDs). Meyers has 18 targets (3.6/game), only 3 last week |

**Lamar was ruled Out** on Friday's final report, so the Sunday 11:30 contingency below no longer applies;
Shough starts. With both TEs starting, the risk is correlation, not volume: they play different teams.
Result: **104.31 vs 100.47, a 54% favourite.** The opponent upgraded since Thursday (from 96.19), so our
lead narrowed even though we improved.

**Lesson for the review checklist:** check the flex against *every* eligible bench player, TEs included,
not just WRs and RBs.

### QB: Shough by default; Lamar if he's active (Thursday plan, now moot)

Lamar (Q, ankle) missed Wednesday's and Thursday's practice. Schefter says he has a "realistic chance";
NBC says the chance is very small. The projections are tied (Lamar 17.70, Shough 17.64), but Lamar's
figure already includes the chance that he sits, so **if he's active, his real expectation is higher.**
Both games kick off at 1:00, so the fallback only works one way: **Shough starts now** because he can't
be inactive, and **Lamar goes in at ~11:30 Sunday if he's listed active.**

### The plan for the rest of the week

| When | What |
|---|---|
| **Thu 8:15 pm** | Sutton plays (bench). Nothing locks for us |
| **Sun 9:30 am** | Meyers (flex) plays in London and locks first |
| **Sun ~11:30 am** | **Inactives: if Lamar is active, swap him in for Shough** |
| **Mon night** | McCaffrey plays (vs WAS). Re-capture afterwards |

**The argument against the TE call:** Fannin keeps a 93% snap share, and his week 5 dud came in rain
behind 8 sacks, which won't repeat. If he outscores Goedert, the lesson is that route share beats a
one-week target spike on a team missing its starters.

## Week 7 — **L** 85.02 to 119.52 (vs Team 12)

### Result (finalised 2026-10-28)

| Slot | Player | Proj | Actual | Line |
|---|---|---:|---:|---|
| QB | Tyler Shough | 16.75 | 14.82 | 278 pass, 1 TD, 1 INT |
| RB | Christian McCaffrey | 19.05 | 19.00 | 39 rush, 1 TD; 61 rec yds |
| RB | Aaron Jones Sr. | 10.63 | **3.10** | 26 rush; 1 rec (aggravated knee) |
| WR | George Pickens | 11.45 | 13.70 | 4-57, 1 TD |
| WR | Tetairoa McMillan | 12.92 | **6.00** | 4-40 |
| TE | Dallas Goedert | 11.39 | 7.30 | 5-48 |
| W/R/T | Harold Fannin Jr. | 8.01 | 10.10 | 6-91; fumble lost |
| K | Harrison Butker | 7.49 | 5.00 | 1 FG (50+) |
| DEF | Lions | 5.82 | 6.00 | blocked kick, INT, sack |
| BN | MarShawn Lloyd | 4.08 | 4.50 | 20 rush; 2-15 |
| BN | Courtland Sutton | 8.02 | 6.00 | 3-45 |
| BN | Lamar Jackson | — | 0.00 | Out |
| BN | Breece Hall | — | 0.00 | Out |
| BN | Chiefs | 5.75 | 3.00 | INT, 14-20 allowed |

**Optimal 86.42 · started 85.02 · 1.40 left on the bench · 98.4% efficiency.**
(`analyze.py` prints 2.90. Its check compares best bench against worst starter and ignores positions;
the legal swap is Lloyd for Jones at RB.)

Both holds were right: Lamar and Hall were inactive, so the Shough and Fannin starts lost nothing, and
Fannin (10.10) beat Sutton (6.00) for the flex. The loss came from the opponent (119.52, 17.6 over
projection), not the lineup. Nearly every starter landed at or under projection, so this was a
low-scoring week rather than a single bad call.

### Pre-game · projected 99.79 vs 84.95 (vs Team 12) · 65% favourite
*Byes: Meyers (WR). Lineup reviewed Thursday 2026-10-22. None of our players are in TNF.*

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Jones in, Lloyd benched** (RB) | +6.71 | Jones back from bye at 10.71. Lloyd projects 4.00 because Josh Jacobs is expected back for Green Bay, and Lloyd had 8 carries for 10 yards in week 6 |
| 2 | **Lions in, Chiefs benched** (DEF) | +0.16 | Near-tied (5.78 vs 5.62). The Lions are the higher projection and the season-long DEF. Set before Thursday per rule 1 |

Held, with the reasons:

- **QB: Shough (17.20) over Lamar (Q, 20.43), for now.** Lamar was limited Wednesday, his first work since
  the ankle sprain. Shough plays in **London at 9:30**, before Lamar's 1:00 kickoff, so the safe fallback
  isn't available: once Shough's game starts he's locked, and a Lamar who is ruled out at 11:30 scores 0.
  **Decide after Friday's final injury report:** if Lamar has no game designation, start him; if he's still
  Q, stay with Shough.
- **Flex: Fannin (7.88) over Hall (Q, 12.40), for now.** Hall has missed three games with the quad injury
  and was only back on the practice field Thursday. Both play at 1:00, so this fallback does work:
  **at Sunday ~11:30 inactives, if Hall is active, swap him in for Fannin.**
- Sutton (7.83) vs Fannin (7.88) for the flex is a tie; Fannin keeps it on snap share (93%).

### The plan for the rest of the week

| When | What |
|---|---|
| **Fri pm** | Final injury report: decide Lamar vs Shough |
| **Sun 9:30 am** | Shough (if starting) plays in London and locks |
| **Sun ~11:30 am** | **Inactives: if Hall is active, Hall in for Fannin** |
| **Mon night** | Pickens and Goedert (DAL @ PHI). Re-capture afterwards |

## Week 8 — **L** 53.30 to 131.48 (vs Team 06)

### Result (finalised 2026-11-05)

| Slot | Player | Proj | Actual | Line |
|---|---|---:|---:|---|
| QB | Lamar Jackson | — | **0.00** | Out |
| RB | Breece Hall | — | **0.00** | Out |
| RB | MarShawn Lloyd | 5.19 | 2.10 | 7 rush yds; 1-9 |
| WR | George Pickens | 13.60 | 5.80 | 2-48 |
| WR | Tetairoa McMillan | 12.80 | 8.80 | 6-58 |
| TE | Dallas Goedert | 9.26 | 5.20 | 4-30 |
| W/R/T | Harold Fannin Jr. | 8.03 | **18.40** | 10-154; fumble lost |
| K | Harrison Butker | 7.90 | 7.00 | 1 FG, 3 PAT |
| DEF | Lions | 6.66 | 6.00 | 3 sacks, INT |
| BN | Aaron Jones Sr. | 8.44 | 5.00 | 22 rush; 2-18 |
| BN | Courtland Sutton | 7.72 | 7.30 | 4-53 |
| BN | Jakobi Meyers | 7.52 | 3.40 | 2-24 |
| BN | Chiefs | 5.58 | 0.00 | 28-34 allowed |

**Optimal (rostered players) 59.80 · started 53.30 · 6.50 left on the bench.** (Jones for Hall +5.00, Sutton for
Pickens +1.50.)

❌ **The Sunday fallbacks didn't happen.** Lamar was ruled out, but no free-agent QB was added, so the QB slot
scored 0. Hall was inactive and Jones wasn't swapped in. Together that cost roughly 20 points against a
replacement-level QB. The opponent's 131.48 would have won anyway, but the process failure is real: both
fallbacks needed someone at a keyboard on Sunday morning, and nobody was.

The Wednesday call to bench Jones for Lloyd turned out neutral: Jones scored 5.00, but he was meant as Hall's
fallback, not a starter. **Lesson → rule 10:** a fallback that depends on a Sunday swap is only worth what the
odds are that the swap happens.

### Pre-game · projected 94.21 vs 89.26 (vs Team 06) · 55% favourite
*Byes: Shough (QB), McCaffrey (RB). Lineup set Wednesday 2026-10-28. Lloyd and McMillan play TNF (CAR @ GB).*

As found: **65.74 vs 89.26 (26%)**, with Shough and McCaffrey starting on their byes.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Lamar in, Shough benched** (QB) | +19.69 | Shough bye. Lamar logged a **full** practice Wednesday, his first since the week-4 high-ankle sprain |
| 2 | **Hall in, McCaffrey benched** (RB) | +12.19 | McCaffrey bye. Hall limited Wednesday (quad), and the top RB projection |
| 3 | **Lloyd in, Jones benched** (RB) | −3.41 | Jones did not practise Wednesday (aggravated MCL; Jordan Mason likely gets work). Lloyd is healthy and plays Thursday, so he is a guaranteed floor. Benched, Jones is the 1:00 fallback for Hall. Starting both Hall and Jones would leave an RB slot at zero if both sit, because Lloyd locks Thursday |

Held:
- **Flex: Fannin (8.17) over Jones (Q, 8.49).** Near-tied, so usage decides (rule 4): Jones missed practice
  and may lose work to Mason, while Fannin went 6-91 last week.
- **DEF: Lions (6.66) over the top FA, Jaguars (7.38).** A 0.72 gap isn't worth a drop.

The argument against move 3: if Jones is cleared and plays his normal role, Lloyd's ~5 costs about 3.4.
It's a floor-over-ceiling call made because Hall and Jones are both genuinely uncertain.

Opponent: Error 404 Wins Not Found has an **empty RB slot and the Texans DEF on bye**, so their 89.26 will
probably rise by ~15 once they fill them. The 55% will likely drop below 50%.

### The plan for the rest of the week

| When | What |
|---|---|
| **Thu 8:15** | Lloyd and McMillan lock |
| **Fri pm** | Final injury report: Lamar, Hall, Jones, Pickens |
| **If Lamar is ruled out** | Add a free-agent QB playing 4:25 or later (drop the Chiefs). Shough is on bye, so there is no rostered backup |
| **Sun ~11:30** | Inactives: Hall out and Jones active → Jones in. Pickens out → Meyers (1:00) or Sutton (4:25) in |
| **Mon night** | Re-capture after CHI @ SEA |

## Week 9 — **W** 116.70 to 89.60 (vs Team 10, Mak and Jack) · won as a 39% underdog
*Byes: none. Lineup set Thursday 2026-11-05 before TNF (JAX @ BAL, where Lamar is out and Meyers benched).*

As found: Lamar (**Out**; [reported likely done for the season](https://www.nbcsports.com/fantasy/football/news/nfl-week-8-injury-report-jeremiyah-love-hits-ir-lamar-jackson-likely-done-for-season-and-more))
was starting at QB in a Thursday game, and McCaffrey was still benched from his bye.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Shough in, Lamar benched** (QB) | +17.62 | Lamar Out. His Thursday game would have locked a 0 in tonight |
| 2 | **McCaffrey in, Lloyd benched** (RB) | +14.53 | Back from bye. Q after a Wednesday DNP, but he says he feels great and expects to play |
| 3 | **Chiefs in, Lions benched** (DEF) | +0.35 | Higher projection (vs NYJ 7.68, Lions @ MIA 7.33). Both 1:00 Sunday |

| 4 | **Jones in, Hall benched** (RB) | −0.81 | Option B, applied Thursday after a follow-up review. Rule 10: make the lineup safe without a Sunday swap. Jones is healthy and plays Monday. Hall is Q in his first game since week 3, in a split backfield. McCaffrey (Q) stays, because Lloyd at 3.21 is too steep a drop |

| 5 | **Hall in, Jones benched** (RB) | +1.25 | Sunday 9:40 recheck. Hall is [off the injury report](https://www.espn.com/fantasy/football/story/_/page/FFSundayInactives-50357331/fantasy-football-injuries-nfl-week-9-inactive-active), so the swap risk behind move 4 is gone, and he out-projects Jones 9.68 to 8.43. Jones (Monday) is still the late fallback for McCaffrey, who is [cleared to play](https://www.nbcsports.com/fantasy/football/player-news/2026-11-06/christian-mccaffrey-hamstring-will-face-raiders) |
| 6 | **Lamar → IR** | — | Yahoo now tags him IR. That opens a bench spot |
| 7 | **Sutton in, Pickens benched** (WR) | +7.15 | [Pickens ruled inactive](https://www.nbcsports.com/fantasy/football/player-news/2026-11-08/george-pickens-inactive-for-week-9-against-colts) at 11:30 Sunday. The swap was made at 11:49, which is rule 10 working as planned |
| 8 | **+ KC Concepcion Jr. (FA), started over Sutton** (WR) | +1.79 | Added to the open bench spot, so no drop was needed. He's an every-down rookie on about 71% of snaps, with three games of 8+ targets. The downside: he's in the same Cleveland offence as Fannin, and Shedeur Sanders starts at QB |
| 9 | **+ Kaelon Black / − Lloyd** (FA) | — | Made at 3:58, before both 4:25 kickoffs. Black is McCaffrey's backup again: McCaffrey just came off a hamstring, and Black is active and expected to get 8–10 touches. Lloyd was ruled Out and has averaged 2.5 over the last three weeks behind Jacobs. Handcuffs are exempt from the shared-bye rule |

Pickens stays in. He's still **Q** (hamstring), limited all week, and played 57% of snaps last week, but the coach is "hopeful".
His 11.30 against Sutton's 7.14 is too big a gap to bench him pre-emptively. Both play at 1:00, so the Sutton swap works at inactives.
Meyers scored 8.50 Thursday on the bench (Fannin at flex projects 9.14).

Held (as first reviewed; the RB2 call was reversed by move 4, then restored by move 5):
- **RB2: Hall (Q, 9.11) over Jones (8.30).** Rapoport reports Hall is "good to go" for his first game since week 3,
  but Braelon Allen will share the work. The tiebreaker is structure: Jones plays **Monday night**, so on the bench
  he's the one fallback that covers both Hall (1:00) and McCaffrey (4:25).
- **Flex: Fannin (9.11).** He went 10-154 last week.
- **No free-agent add.** The best flex free agent (KC Concepcion Jr., 8.75) doesn't beat any starter.

Why the projection lags: the opponent (Mak and Jack) is 14.21 ahead, mostly on Jaxon Smith-Njigba (20.90) and Hubbard (15.27).
Even a perfect lineup from this roster doesn't close that gap.

### The plan for the rest of the week

| When | What |
|---|---|
| **Sun ~11:30** | ✅ Pickens inactive → Sutton in (done 11:49) |
| **Sun ~3:00** | ✅ McCaffrey active, with a full workload expected. No swap needed |
| **This week** | Fill the open bench spot. There's no QB behind Shough |
| **Tue night** | Re-capture after BUF @ MIN |

### Result
Won **116.70–89.60**, so the record is now **4-5**. The projection was 101.14 against 114.23, so we beat it by 15.56 and held the opponent 24.63 under theirs.

| Player | Proj | Actual |
|---|---:|---:|
| Shough (QB) | 18.02 | 19.70 |
| McCaffrey (RB) | 20.13 | 21.70 |
| Hall (RB) | 9.58 | 10.20 |
| McMillan (WR) | 11.49 | 13.60 |
| Concepcion (WR, FA add) | 8.96 | **16.80** |
| Goedert (TE) | 7.78 | 7.50 |
| Fannin (W/R/T) | 9.23 | 11.20 |
| Butker (K) | 8.61 | 5.00 |
| Chiefs (DEF) | 7.34 | **11.00** |

The bench scored 40.10. Sutton had 13.00, Lions 9.00, Meyers 8.50, Black 7.00 and Jones 2.60.
The best legal lineup was 122.20: Fannin at TE and Sutton at flex, in place of Goedert. That left 5.50 on the bench.

What the moves were worth:
- **Hall back over Jones (move 5): +7.60.** Hall scored 10.20 and Jones 2.60.
- **Concepcion over Sutton (move 8): +3.80.**
- **Chiefs over Lions (move 3): +2.00.**

Every Sunday move made this week paid off.

## Week 10 — **W** 116.88 to 107.84 (vs Team 03, Allen The Family) · won from 48%
*Byes: Goedert (TE) and Sutton (WR). No Thursday starters. The Lions play Sunday at 9:30 am.*

The lineup was set Tuesday 2026-11-10. As found, Goedert was in the TE slot on bye, so the projection was 91.73 against 100.15.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Fannin to TE, Goedert benched** | +8.48 | Goedert is on bye |
| 2 | **Jones to W/R/T** | −0.03 | Jones fills the flex Fannin left. Pickens (Q, hamstring) projects 10.28 but plays at 4:25, and if he's ruled out then, Black is the only fallback (rule 10). Decide on Friday's practice report |
| 3 | **Waiver claim: + Packers / − Lions** (DEF) | +2.22 | The Packers (7.77 vs MIN) are the top available DEF; the Chiefs project 5.55 and the Lions 5.77. The Lions are the drop because the Chiefs project higher in week 11 (6.95 vs 6.31). The Packers are on bye in week 11, so this is a one-week stream. The claim clears Wed Nov 11 |

### The plan for the rest of the week

| When | What |
|---|---|
| **Thu** | ✅ Claim cleared; Packers in at DEF for Chiefs (+1.97). Fannin Q (groin, limited Wed, expected to play) — no other TE active, so if he's ruled out Friday, add a FA TE |
| **Fri** | ✅ Fannin cleared off the injury report. Pickens limited Wed+Thu, a game-time decision leaning toward playing. Jones kept at flex (11.72 vs 7.87, but rule 10: Pickens' 4:25 kickoff leaves only Black as a fallback). Starting Pickens beats Jones if he plays with >67% odds and no swap, or >35% if the Black swap is made |
| **Sun ~11:30** | ❌ Missed. Pickens practised **fully on Friday** and came off the final report with no designation, but the Friday recheck ran its search before that update and kept Jones. The Sunday check came at 1:10, after Jones locked, so about 4.2 projected points (12.05 vs 7.87) stayed on the bench. Lesson: the Friday final report posts in the afternoon, so re-verify a Q player's designation *after* it lands, or check Sunday morning before 1:00 |
| **Sun ~3:00** | McCaffrey and Pickens inactives (4:25) |
| **Tue** | Re-capture after Monday night |

### Result
Won **116.88–107.84**, so the record is now **5-5, 8th**. McCaffrey scored **44.30** (161 receiving yards, 2 TDs), which carried the week.

| Player | Proj | Actual |
|---|---:|---:|
| Shough (QB) | 19.44 | 10.98 |
| McCaffrey (RB) | 18.92 | **44.30** |
| Hall (RB) | 11.93 | 12.80 |
| McMillan (WR) | 12.97 | 5.00 |
| Concepcion (WR) | 9.38 | 10.20 |
| Fannin (TE) | 8.82 | 12.60 |
| Jones (W/R/T) | 8.47 | 12.00 |
| Butker (K) | 7.80 | 5.00 |
| Packers (DEF, stream) | 7.46 | 4.00 |

The bench scored 67.50. ❌ **Pickens scored 38.00 (11 catches, 145 yards, 3 TDs) on the bench, against Jones's 12.00 at flex, a cost of 26.00.**
That's the Friday miss above: he practised fully and came off the report, but the recheck didn't see it.
The Packers stream (4.00) also lost to the benched Chiefs (11.00). Projected 7.46 against 5.57, so it was the right call that didn't come off.

Lessons:
- Re-verify a Q player's designation after the Friday afternoon report.
- When the decision hinges on a Q player, do the Sunday check before 1:00.

## Week 11 — **W** 116.48 to 81.20 (vs Team 11, Touchback Kelly)
*Byes: Fannin (TE), Concepcion (WR) and Packers (DEF). TNF is IND @ HOU, where only Pierce plays, and he's on IR.*

The lineup was set Thursday 2026-11-19. As found, it projected 75.26 with three bye players starting.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Pickens in, Concepcion benched** (WR) | +14.14 | Concepcion bye. Pickens is healthy, playing TEN, who give up the most points to WRs |
| 2 | **Goedert in, Fannin benched** (TE) | +7.97 | Fannin bye |
| 3 | **Chiefs in, Packers benched** (DEF) | +9.56 | Packers bye. The Chiefs host ARI |

Held: **flex Jones (7.74)** over Meyers (Q, 7.62) and Sutton (7.55). The three are near-tied.
Jones plays Sunday night, so Sutton (4:25) can still be swapped in if news breaks.

The opponent (4-6, 12th) is starting three bye-week players and one Out, which is why they project only 43.31.

| When | What |
|---|---|
| **Sun 12:16** | ✅ Checked: no Q/O starters, no change. The opponent filled their byes (Nix, Jeanty, Burden, Douglas), so 97% fell to 63%. Their flex Woody Marks is Out and already locked at 0 |
| **Tue** | ✅ Re-captured |

### Result
Won **116.48–81.20**, so the record is now **6-5, 4th**: three wins in a row (since 3-5), and back in a playoff spot. Pickens scored 20.30, Hall 17.50 and McMillan 16.10. Goedert had 4.30 at TE.
The flex held: Jones 10.80, against Meyers 10.50 and Sutton 0.00.

## Week 12 — **L** 83.72 to 133.64 (vs Team 02, Philly Special Mhegan)
*Thanksgiving week, no byes. Early locks:*
- *Wed 8:00 pm: Packers.*
- *Thu 4:30: PHI @ DAL, with Pickens and Goedert.*
- *Thu 8:20: KC @ BUF, with Butker and the Chiefs.*
- *Fri 3:00: Sutton.*

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Fannin to TE, Goedert benched** | +1.10 | 9.77 vs 8.67 |
| 2 | **Concepcion to W/R/T, Jones benched** | +0.74 | Rule 9: Concepcion 9.61 is the best eligible bench player, ahead of Meyers 9.10, Jones 8.87 and Goedert 8.67 |

Pending: the FA **Cowboys DEF projects 7.63** (Thu 4:30 vs PHI), about 2.3 above the Chiefs (5.31) and the Packers (5.23).
The plan was to add the Cowboys and drop the Packers, but the permission check blocked the drop, so it needs Matt's OK.
It has to happen before the Packers kick off at 8:00 pm Wednesday.

**Caveat:** the season numbers point the other way.
- The Cowboys DEF has scored **37 points in 11 games (3.4 a game, 31st of 32)** and allows 28.4 points a game.
- The Packers and the Chiefs have both scored 72 in 10 games (7.2 a game).
- So the Cowboys' 7.63 projection is driven by the matchup, not by the quality of the unit.
- Rule 2 still says trust the projection, but the edge is thinner than the 2.3 points suggest.

**Decision: no swap. The Chiefs stay at DEF** (Matt, 2026-11-25). Don't stream a DEF for one game when the projection is matchup-only.

**Season start/sit audit** (`scripts/startsit.py`):
- The projection beat the season average: 75% against 62% of pairs, and 62% against 38% on close calls.
- Following the season average would have broken 5 calls (−44.7 pts) and fixed none.
- Overrides of the projection netted −4.7. Week 10, Jones over Pickens, was the −26.0 miss.
- This led to rules 11 (players clause) and 12 in CLAUDE.md.


## Week 13 — **W** 119.00 to 99.06 (vs Team 01, Chase Me, 8-3)
*Byes: Hall (NYJ), plus Lamar and Pierce, who are both on IR. Thursday locks: Butker and the Chiefs.*

The lineup was set Monday 2026-11-30, during week 12's Monday night game.

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Jones in, Hall benched** (RB) | +9.00 | Hall is on bye |
| 2 | **Packers in, Chiefs benched** (DEF) | +2.04 | 7.32 vs 5.28. This isn't a matchup-only stream: both units score 7.2 a game on the season (rule 11) |

Open questions:
- **Shough (Q, right shoulder).** He returned in week 12 and threw a TD, but there's no backup QB on the roster. Re-check after the Friday report (rule 12).
- **Butker projects 3.89.** Free-agent kickers Stevens (8.90) and Myers (8.71) are on waivers until Dec 2, and a claim needs a drop.

**Week 12 result:** lost **83.72–133.64**, so the record is now **6-6, 8th**, out of the top six.
- Hall scored 2.30 while Jones scored 12.50 on the bench.
- The opponent's Swift, Coker and Rodriguez each scored 21+.
- Even the best legal lineup (about 94) loses by 40.
- The Chiefs, kept over the Cowboys stream, scored 10.00.

**Tuesday 12-01 update:**
- **Shough is Out.** He has a separated throwing shoulder, about six weeks, possibly the season. No QB is rostered.
- **Butker has been benched by KC** for Justin Tucker.
- **Done:** Meyers (10.29) into the flex over Concepcion (8.29). Projected 76.17 vs 99.96.
- **Pending Matt's OK** (drops are permission-gated):
  1. Drop Lamar, who is done for the season, to free an IR slot.
  2. Move Shough to IR.
  3. Claim a QB with no drop: Cam Ward 17.29, Milton 17.25 or Mayfield 16.59.
  4. Claim a kicker (Stevens 8.90 or Myers 8.71) and drop Butker.
- Waivers clear Wednesday.

**Wednesday 12-02 update (Matt approved):** waivers had cleared with no claims, so every move was an instant free-agent add.
1. Dropped **Lamar** (IR, season over). Yahoo refused an add-with-IR-drop as over the roster max, so the drop went first.
2. Moved **Shough to IR**.
3. Added **Michael Penix Jr.** (vs DET, 17.20) at QB. He had overtaken Milton (16.91) and Ward (16.79) since Monday.
4. Added **Jason Myers** (Mon vs DAL, 8.68) at K and dropped **Butker**.

Projected **102.68 vs 111.27**, up from 76.17.
- ⚠️ Fannin, Meyers and Concepcion are newly **Q**, and Goedert is **D**. Re-check after the Friday report (rule 12). Sutton (5.89) is the healthy flex fallback.

**Saturday 12-05 update (Matt approved):**
- **Penix is Q (back).** He missed Friday's practice, had an MRI, and his projection fell to 11.86.
- **Added Joe Milton** (PHI, @ ARI 4:05, 16.66), dropped Penix and started Milton.
  - Milton projects higher even if Penix plays (rule 12), and the lineup is safe without a Sunday swap (rule 10).
  - Milton also covers the favorite-team rule now that Goedert is **Out**.
- Fannin, Meyers and Concepcion came off the report, so the flex is unchanged.
- Projected **103.16 vs 105.55**. Chase Me already has 4.80 from Thursday.

**Result: won 119.00–99.06, now 7-6 and 4th.**
- Monday night: Myers scored 13.00, Pickens 3.80 and Javonte Williams 6.10.
- The Wednesday moves paid off. Myers (13.00) replaced Butker, who was benched, and Milton (11.80) replaced Penix, who was Q.
- The Packers DEF scored 11.00. The Chiefs had 7.00 on the bench.
- Optimal lineup: 131.10, a 90.8% efficiency. Concepcion scored 15.90 on the bench while Pickens scored 3.80 at WR. Their projections were 7.72 and 11.90, so following the projection was correct; this was variance, not an error.

## Week 14 — **W** 79.86 to 75.94 (vs Team 04, Tinobabino, 7-6)
*Byes: Pickens (WR). This is the last regular-season week, and the top 6 make the playoffs. Thursday: Jones (MIN @ NE).*

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Concepcion in, Pickens benched** (WR) | +9.10 | Pickens is on bye |
| 2 | **Hall in, Meyers benched** (W/R/T) | +2.52 | 11.38 vs 8.86 (rule 9) |

- Kept the Packers (5.86) over the Chiefs (5.67). It's near-tied, and there are no streams.
- Free-agent check: nobody beats a starter. The best W/R/T is Boston at 8.18 and the best TE is Higbee at 6.45.
- **Standings after week 13:** Chase Me is 9-4. Six teams are 7-6, ranked here by points for: Tinobabino 1554.1, Mak and Jack 1439.8, **us 1317.8**, Philly Special 1306.7, Error 404 1291.0, Deanie Beenies 1274.4. A win gets us to 8-6.

**Result: won 79.86–75.94. The regular season ends 8-6, 4th, and we're in the playoffs.**
- Milton scored 2.96 on a 17.55 projection. Fannin (13.50), McMillan (15.60) and Concepcion (12.40) carried the team.
- Optimal lineup: 100.36, a 79.6% efficiency. Three bench players outscored their starters:
  - Meyers 19.30 vs Hall 7.10 at flex (projections 9.48 vs 11.37)
  - Black 12.50 vs Jones 8.20 at RB (4.18 vs 9.04)
  - Chiefs 4.00 vs Packers 0.00 at DEF (5.67 vs 5.84)
- Each call followed the projection, so none broke a rule. This was variance.

## Week 15 — **W** 131.74 to 102.08 (vs Team 06, Error 404 Wins Not Found, 5th) · 🏆 Playoffs round 1
*No byes. Thursday: McCaffrey (SF @ LAC). Saturday: Milton and Myers (SEA @ PHI).*

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Pickens in, Concepcion benched** (WR) | +2.89 | Pickens is back from his bye, 12.25 vs 9.36 |

- **QB: Milton projects only 11.97**, against SEA on Saturday. Free agents on waivers until Dec 16:
  - Geno Smith 18.74
  - Anthony Richardson 18.23
  - Cam Ward 18.04
- ✅ **Claim placed Tue 12-15 (Matt approved):** Geno Smith, dropping Goedert. It clears Wed 12-16. If it succeeds, start Geno over Milton, who stays as the backup QB and the PHI player.
- ✅ **Wed 12-16: the claim was won.** Geno (18.12) is starting over Milton (12.02). Projected **110.46 vs 107.65**.
- ⚠️ **Fannin is newly Q** (9.21), and with Goedert gone there's no TE backup. Re-check after the Friday report (rule 12). The free-agent TE fallback is about 6.4 (Higbee).
- ✅ **Sat 12-19: Fannin cleared** after the Friday report and stays at TE (9.45). McCaffrey scored 24.70 on Thursday. Live projection **116.08 vs 105.48**. The lineup is optimal; no changes.
- Held:
  - Packers 8.46 over Chiefs 7.93.
  - Myers 8.56 over free-agent Tucker 8.76, which is near-tied.

**Result: won 131.74–102.08. We're through to the semifinal against Mak and Jack.**
- Optimal lineup: 144.9, a 90.9% efficiency.
  - Milton scored 22.80 on the bench against Geno's 13.34 (projections 12.21 vs 17.47).
  - Black scored 9.10 against Hall's 5.40 at flex (projections 5.00 vs 12.35).
- Both calls followed the projection.
- **Mon 12-21, before the last game:** leading **131.74 to 76.68**, with all our starters done. The opponent has Walker (19.97) and Downs (8.30) left tonight. McMillan scored 31.60. Milton scored 22.80 on the bench against Geno's 13.34, but the call followed the projection.

## Week 16 — projected 107.50 vs 106.77 (vs Team 10, Mak and Jack, 2nd) · 🏆 Playoffs round 2
*Pending the week 15 final. No byes. Friday: Packers 1:00 and Myers 8:15.*

| # | Move | Δ proj | Why |
|---|---|---:|---|
| 1 | **Concepcion in, Jones benched** (W/R/T; Hall moves to RB) | +1.17 | 10.07 vs 8.90 |

- The argument against: Jones had more week 15 usage (8 carries, 5 targets) than Concepcion (3 targets). The gap is just over the 1-point tie line, so the projection decides.
- ✅ **Claim placed Mon 12-21 (Matt approved):** Fernando Mendoza (20.75 vs Geno's 16.56, +4.19), dropping Sutton (4.88). It clears Wed 12-23; we're 10th in priority. If it succeeds, start Mendoza over Geno.
  - Points per game since week 11: Mendoza 18.79 (4 games), Milton 15.13 (5 games, from 2.96 to 31.74), Geno 14.94 (4 games). These are small samples.
  - Matchups: Mendoza gets TEN, which allows the most points to QBs. Milton gets HOU (12th fewest) and Geno gets NE (14th fewest).
  - Milton scored 22.80 in week 15 but left injured and is **Doubtful** for Thursday, so Geno stays in.
- ❌ **The opponent is Mak and Jack (2nd), not Chase Me.** I misread the bracket on Monday. The other semifinal is Chase Me (1) vs Tinobabino (6).
- ✅ **Thu 12-24: the claim was won.** Mendoza (20.49) is starting over Geno (16.73), +3.76.
- **Flex: Meyers in, Concepcion benched** (−0.48). It's near-tied: Concepcion is Q at 9.64, Jones is Q at 9.42, and Meyers is healthy at 9.16.
  - Rule 4: Meyers had 5 targets last week to Concepcion's 3.
  - Rule 10: Meyers doesn't need a Sunday swap.
  - Re-check Concepcion after the Friday report (rule 12).
- Projected **107.50 vs 106.77**. Before the swaps, Yahoo had us at 104.22, a 48% chance.
- Milton is now on IR, and both IR slots are full.
- Held:
  - Packers 5.50 over free-agent Ravens 7.63. No one-week streams.
  - Myers 8.37 over free-agent Smyth 8.53, which is near-tied.

## Week 17 — 2027-01-03 · 🏆 Final
*Not yet played.* ⚠️ **Capture this week at minimum**, even if the season's logging lapses.

## Week 18 — 2027-01-10
*League ends week 17. No fantasy games.*

---

## Template for a week entry

```
## Week N — <result / projected X vs Y> (vs Team NN)

| # | Move | Δ proj | Why (1–2 sentences) |

Matchup influence — fantasy opponent: threshold or selection?
                    NFL defences: driven, or merely confirmed?
Points left on the bench: optimal / started / efficiency
The argument against the call, where one exists.
```

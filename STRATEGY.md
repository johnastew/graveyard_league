# Graveyard League — Strategy

Working doctrine for League Tycoon "Graveyard". Derived week 1 of the 2026 season
from FantasyPros weekly + rest-of-season data, five published start/sit pieces, and
the league's own elimination table.

## The league is full PPR — every ranking pulled before week 4 used the wrong scoring

Decoded from week 3's final stat lines. Five of six reconcile to the cent:

| Player | Line | Computed | Actual |
| --- | --- | --- | --- |
| Winston | 118 pass, 14 rush | 6.12 | 6.12 |
| B. Robinson | 50 rush, 1 RuTD | 11.00 | 11.00 |
| Keenum | 247 pass, 2 PTD, 1 RuTD, 6 rush | 24.48 | 24.48 |
| **Doubs** | 49 rec yds, **3 rec** | **7.90** | **7.90** |
| **Pollard** | 74 rush, 22 rec yds, **4 rec** | **13.60** | **13.60** |
| Deebo | 80 rec yds, 1 ReTD, 14 rush, **0 rec** | 15.40 | 15.40 |

Scoring: **1 pt / 25 pass yds · 4 pt pass TD · 1 pt / 10 rush+rec yds · 6 pt rush/rec TD ·
1.0 pt per reception.** Doubs and Pollard settle it — at HALF they score 6.40 and 11.60,
and both miss by exactly 0.5 × receptions. All six lines reconcile to the cent.

*The line that nearly broke the decode:* Deebo's 80 receiving yards and a touchdown on
**zero receptions** looked impossible. It was a hook-and-ladder — another receiver caught
the forward pass and lateralled to him, so the reception credits to the catcher while the
yards and the score credit to Deebo.

**Receiving yards and receptions can decouple.** Rare, but it matters here: forcing that
row to fit would have produced a wrong scoring system from five correct observations and
one misunderstood one. When one data point contradicts five, find out why before averaging
it in or discarding it.

**What it changes.** `graveyard.py` defaulted to HALF all season, so every board in this
document undervalued high-reception players by 0.5/catch — pass-catching backs, slot
receivers and target-heavy tight ends against touchdown-dependent runners and deep threats.
Week 3 alone: Pollard was recommended on a 10.23 HALF projection and scored 13.60; Doubs on
6.4-equivalent and scored 7.90. **The default is now `PPR`.** Re-pull any board carried
over from an earlier week.

## Format

- Full NFL player pool available every week. No draft, no waivers, no roster.
- **Every player you start is locked out for the rest of the season.**
- Weekly elimination. Lowest scorers are cut. No consolation bracket.
- Superflex. Starting slots: QB / SFLX / RB / RB / WR / WR / FLEX / TE / DST. **No kicker.**
- **1,053 entrants** at the start of the 2026 season (confirmed by the owner; an earlier note said 752).

## The rule that applies to every slot: high delta, low residual

**Every position, every week, including DST.** Read this before the elimination curve,
because it is the filter every other decision passes through.

- **Delta** = ROS rank minus weekly rank. **Positive = ranked better this week than for
  the season = spend him now.** Negative = a later asset = bank him.
- **Residual** = what is left over after you burn him, measured against the *usable pool*
  at his position, not against a hoard band.

**The best burn at every slot is high delta AND low residual.** A big positive delta with
nothing left behind is a free slot. Chase that number at QB, RB, WR, TE **and DST** — there
is no position where you should be spending a negative-delta player in a week you can avoid it.

Week 3 2026, what this looks like in practice:

| Slot | Player | Weekly | ROS | Delta | Residual |
| --- | --- | --- | --- | --- | --- |
| WR | Deebo Samuel | WR24 | WR44 | **+20** | nil |
| DST | Carolina | DST9 | DST29 | **+20** | nil |
| RB | Rico Dowdle | RB26 | RB35 | +9 | nil |
| WR | Courtland Sutton | WR33 | WR42 | +9 | nil |
| QB | Tyson Bagent | QB36 | QB38 | +2 | nil |

Nine slots filled that way projected ~101 while burning nothing inside any usable pool.

**Do not spend a negative delta.** Jaylen Waddle at weekly WR21 / ROS WR14 (-7) is a player
the market says is worth *more* later than this week. Burning him is paying a premium to
lose an asset.


## The elimination curve — the single most important table

Final entrant numbers, 2026 season:

| Wk | Teams | Reaped | % cut | Wk | Teams | Reaped | % cut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1053 | 122 | **11.6%** | 10 | 232 | 53 | 22.8% |
| 2 | 931 | 114 | 12.2% | 11 | 179 | 46 | 25.7% |
| 3 | 817 | 107 | 13.1% | 12 | 133 | 39 | **29.3%** |
| 4 | 710 | 99 | 13.9% | 13 | 94 | 32 | **34.0%** |
| 5 | 611 | 91 | 14.9% | 14 | 62 | 25 | **40.3%** |
| 6 | 520 | 83 | 16.0% | 15 | 37 | 18 | **48.6%** |
| 7 | 437 | 76 | 17.4% | 16 | 19 | 12 | **63.2%** |
| 8 | 361 | 68 | 18.8% | 17 | 7 | — | FINALS |
| 9 | 293 | 61 | 20.8% | | | | |

**17 weeks, 7 teams in the finals. Cumulative odds: 7/1053 = 0.66%.**

The difficulty curve is not linear — it is exponential at the end. Weeks 1-8 cut
11-19%. Weeks 12-16 cut 29%, 34%, 40%, 49%, **63%**. Week 16 requires beating nearly
two-thirds of an already-elite survivor pool in a single week.

A point in week 16 is worth roughly **five times** a point in week 1. Bank accordingly.

## The punt mechanic — the most important tactic in the format

**You can fill a starting slot with a player who is not on any NFL roster.** He scores
zero and costs zero inventory. Discovered in week 1 (Kenny Golladay, Jamal Haynes).

**The principle underneath it: surplus points are worthless.** Weeks are independent and
nothing carries over. Finishing 200th and finishing 600th are identical outcomes — both
are "alive." Every point above the cut line is an asset spent for zero benefit.

This changes the shape of the game. The question is not "which nine players do I start"
— it is **"how few real players can I spend and still clear the cut?"

What it invalidates:

- There is no season-long budget of ~153 forced burns. You spend only what each week
  requires.
- QB scarcity math (34 starts vs ~28-30 usable) collapses. Punt superflex whenever the
  bar allows.
- The pool-tightness and residual-value tables below still describe real scarcity, but
  that scarcity almost never binds, because punting relieves it.

**A real player who scores 2 points is strictly worse than a punt.** He cost inventory
and delivered nothing. Only start a real player when you need his points to clear the bar.

Combined with the exponential curve above, the two facts resolve the central tension of
the format: early survival is nearly free, late survival demands everything, so **punt
maximally early, bank relentlessly, and arrive at weeks 13-17 fully loaded.**

## Game-time sequencing — late games are live options

NFL games stagger across four windows: Thursday, Sunday 1:00, Sunday 4:05/4:25, SNF,
MNF. Players lock individually at kickoff, so **a player in a late game is not a decision
already made — it is a decision still available**, after you know your score and roughly
where the line sits.

Every late-window slot is therefore worth its projection *plus* the option to convert it
into a punt and keep the asset.

**Structure: early core as insurance, late slots as savings.**

- **Early (Thu / Sun 1:00)** — your floor. High-confidence, high-floor players. Their job
  is to establish position, and deferring a decision you are confident about gains nothing.
- **Late (Sun 4:25 / SNF / MNF)** — your lever. Hold and decide live.

**The early core alone should project to roughly 1.4x the expected cut line.** That is the
insurance premium, and the answer to "how far can I take this." Everything above that
multiple can be held late.

Hold the **interchangeable** slots late — DST first (32 options, matchup-driven, you are
indifferent among many), then FLEX and the third receiver.

**Avoid Thursday players.** TNF is negative optionality: you commit before anyone else
does, with no information. Week 1's recommended lineup had Davante Adams in the Thursday
game — the worst possible slot for this.

Do not reserve more than ~4 late slots. Only 10-16 teams play in the late windows, so the
board thins fast, and an early core that busts leaves you betting the week on a short list.

### Two failure modes

1. **The live cut line is not the final cut line**, and with one week of data any
   projection of it is fiction. Do **not** forecast the line. Two substitutes: anchor on
   the *count of real starters* needed (below), and let Monday night — when ~95% of
   scoring is done — carry the decisions that need real information.
2. **The option expires worthless if you are not there.** The swap windows are roughly
   4:20pm and 8:15pm Sunday. A worse player taken for optionality you never exercise is
   strictly a loss.

### Cost of missing this in week 1

Scored 75.76 against a 40.02 line — 35.7 points of surplus across four assets that did not
need spending. Had Rodriguez, Shipley, Otton and Rodgers been late-window players, all four
could have been punted after the 1pm games and banked instead.

### Confirmed: you can swap late

Slots do **not** have to be committed at the start of the week. A player can be swapped
out any time before his game kicks off. This is the strong version of the mechanic, and
it means **you should not build a lineup — you should build a ladder.**

Setting nine players on Saturday throws away the entire advantage.

| When | Do |
| --- | --- |
| Early week | Identify the MNF-eligible pool. Reserve 1-2 slots for it. |
| Sun ~12:55 | Commit the core — 4-5 real players in the 1:00 games. This is the floor. |
| Sun ~4:15 | Score vs. live line. Clear -> punt the 4:25 slots. Short -> add real players. |
| Sun ~8:10 | Same call for the SNF slot. |
| Mon ~8:00 | Near-complete information. Decide the last 1-2 slots. |

The asymmetry that makes holding safe: **you can always punt a slot, but you can never
un-punt one.** Holding risks needing points with only weak options left. Committing risks
burning an asset you did not need. Week 1 says the second risk is much larger — four
assets spent for 35 points of surplus.

### Punt selection — punts are cheap, not free

**Any player placed in a slot is burned, whether he plays or not.** Confirmed week 1.

Punts therefore consume inventory. The pool of irrelevant players is large enough that
~75 punts a season is never a binding constraint, but selection is not arbitrary:

- **Choose players with no plausible path back.** Retired veterans, long-term unsigned
  players, season-ending IR. Kenny Golladay costs nothing in any scenario.
- **Avoid young unsigned players.** Undrafted rookies get signed. Jamal Haynes was used
  as a week 1 punt; if he lands somewhere in October and becomes usable, that was a real
  asset burned to score zero.
- Keep a vetted punt list rather than improvising at 4:15 on a Sunday.

Two consequences elsewhere:

1. **A real player who is a surprise scratch costs the asset *and* the zero.** This is the
   confirmed basis for never starting an unresolved status flag — it is a double loss, not
   a single one.
2. **The same applies to lottery tickets.** Confirm a ticket is active before locking, or
   it is a guaranteed loss rather than a free roll.

### Lottery tickets early, real players only if needed

The strongest version of the ladder: fill the 1:00 window mostly with **cheap high-variance
players** rather than reliable ones. If two hit, you are clear and can punt every later
slot. If they miss, reinforce from the late windows with real players — which you would
have spent anyway.

**Why this is cheaper than it looks.** The cost of burning a player is proportional to his
*future* value, and for a true scrub that is ~zero — you were never going to start the RB45
in week 12. A lottery ticket is not a gamble with inventory; it is close to a free roll.
So the binding constraint is not "how many scrubs can I afford to burn" (unlimited) but
**"how much reliable reinforcement capacity remains in the late windows"** (thin).

Week 1 validated it accidentally: Carson Wentz (19.22) and Devaughn Vele (19.9) were both
cheap tickets and produced 39 of the 75.76.

**Calibrate the hit rate to ~40%, not 55%.** Of week 1's five genuine tickets (Wentz,
Rodriguez, Shipley, Vele, Otton) two cleared 12 points. The difference compounds:

| Hit rate | P(0-1 hits from 5 tickets) |
| --- | --- |
| 55% | 13% |
| **40%** | **34%** |

At 40%, roughly a third of weeks produce almost nothing early. The fallback must be
genuinely robust.

**So keep 1-2 real floor players in the 1:00 window.** They are the difference between
"tickets missed, sitting on 28, need 15 more" and "tickets missed, sitting on 12, need 35
from a thin board."

| Window | Slots | Contents |
| --- | --- | --- |
| Sun 1:00 | 5-6 | 1-2 floor players + 3-4 lottery tickets |
| Sun 4:25 | 1-2 | held |
| SNF | 1 | held |
| MNF | 1 | held |

**Decorrelate the tickets by bet shape, not just by team.** Five touchdown-dependent
goal-line backs all miss together on a low-scoring slate. Mix a TD-dependent back, a
volume slot receiver, a deep threat, a TE streamer in a plus matchup, a DST.

Ticket profile: cheap inventory, real snap share (a 15-snap player cannot hit), and
touchdown or big-play equity — preferably in a high-total game.

### The 4:25 information gap

1:00 games end ~4:05-4:20; the 4:25 games lock at 4:25. **Final scores from every early
game will not be in before that decision.** Expect 6-8 of 9 final and the rest nearly
done — actionable, but the weakest of the three decision points, not the strongest.

The windows with complete information are **SNF (~8:20pm)** and **MNF (~8:15pm Mon)** —
1-2 games each, so 4-6 teams. That is the reliable reinforcement pool and it is thin.

**Check the SNF and MNF rosters at the start of the week.** If there are not 2-3 players
there you would actually be willing to burn, run fewer tickets that week.

### Monday night is the free-information window

By MNF kickoff roughly 95% of league-wide scoring is complete, so the cut line visible at
that moment is close to final. **No projection is required — you are reading it, not
forecasting it.** Option value concentrates almost entirely in MNF slots; the 4:25 and SNF
windows still involve guesswork.

The constraint is pool size: MNF is 1-2 games, 2-4 teams. Identify who is eligible at the
*start* of the week, not on Monday afternoon. (Week 1's DEN/KC gave Nix, Mahomes, K.
Walker, Kelce, Rice, Sutton, Harvey, Dobbins and two defenses — usually enough.)

## Cut-line log

Track this every week. It is the only way to calibrate how many slots can be punted.

| Week | post-1pm | post-4pm | post-SNF | Final | Our score | Margin |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | - | - | 40.02 | - | 75.76 | +35.74 (survived) |
| 2 | 22.16 | 50.24 | 62.60 | **72.20** | 101.32 | +29.12 (survived) |
| 3 | - | - | 67.44 | **79.64** | 105.20 | +25.56 (survived) |
| 4 | - | 52.02 | 70.12 | **88.04** | 105.74 | +17.70 (survived) |
| 5 | 36.04 | 68.48 | 78.82 | **101.16** | 120.62 | +19.46 (survived) |
| 6 | 30.9 | 56.58 | 74.44 | **93.30** | 113.88 | +20.58 (survived) |
| 7 | 37.1 | 71.24 | 78.2 | **100.80** | 120.62 | +19.82 (survived) |
| 8 | 48.96 | 77.40 | 95.20 | **109.14** | 118.58 | +9.44 (survived) |
| 9 | 44.6 (late) | 74.5 | 80.32 | **89.10** | 95.50 | +6.40 (survived) |
| 10 | 57.5 (late) | - | 106.92 | **114.54** | 118.28 | +3.74 (survived) |
| 11 | 63.36 (late) | 89.52 | - | **113.04** | 115.32 | +2.28 (survived) |
| 12 | 79.5 (late) | 103.36 | 116.96 | **125.74** | 124.04 | **-1.70 (eliminated)** |
| 9 | 44.6 (Q4) | 74.5 | 80.32 | **89.10** | 95.50 | +6.40 (survived) |
| 10 | 57.5 (late) | - | 106.92 | **114.54** | 118.28 | +3.74 (survived) |
| 11 | 63.36 (Q4) | 89.52 (4:25 Q4) | 93.6 (4:25 final) | **113.04** | 115.32 | +2.28 (survived) |
| 9 | 44.6 | 74.5 | 80.32 | **89.1** | 95.5 | +6.4 (survived) |
| 10 | 57.5 | - | 106.92 | **114.54** | 118.28 | +3.74 (survived) |

Week 4's 52.02 was read after the 4:25 games and before SNF; its 70.12 was the Monday
reading before MNF. Week 5's 36.04 was read with the 1:00 games at Q4 2:00. Final lines
have risen every week, and the rise is accelerating: 72.20, 79.64, 88.04, 101.16 (+7.44,
+8.40, +13.12).

### The pre-MNF ratio, now at n=4

| Week | pre-MNF line | Final | Move | Ratio |
| --- | --- | --- | --- | --- |
| 2 | 62.60 | 72.20 | +9.60 | **1.153x** |
| 3 | 67.44 | 79.64 | +12.20 | **1.181x** |
| 4 | 70.12 | 88.04 | +17.92 | **1.256x** |
| 5 | 78.82 | 101.16 | **+22.34** | **1.283x** |
| 6 | 74.44 | 93.30 | +18.86 | **1.253x** |
| 7 | 78.20 | 100.80 | +22.60 | **1.289x** |
| 8 | 95.20 | 109.14 | **+13.94** | **1.146x** |
| 9 | 80.32 | 89.1 | **+8.78** | **1.109x** |
| 10 | 106.92 | 114.54 | **+7.62** | **1.071x** |

**Week 8 broke the ratio, and the reason is the Monday pool, not the Sunday line.** The
Tuesday board called CHI@SEA "the thinnest MNF pool of the season" and predicted the field
would hold fewer live Monday slots. It did: the move was +13.94, the smallest since week 2,
against +19 to +23 from the absolute method and +24 to +31 from the ratio. **The Monday move
scales with what the Monday game offers the teams still live, so size it from the MNF
pool's reinforcement capacity at the start of the week**: thin pool → +12 to +16, normal →
+18 to +23. The ratio is now the worse of the two estimators; retire it for Monday.

**Week 9 confirms it and moves the thin end down.** The Monday pool lost Murray (Wentz
started instead), and the move was **+8.78**, below even the +13 to +19
called on Sunday night. Revised sizing: **thin pool with a starting QB out → +8 to +12;
thin → +12 to +16; normal → +18 to +23.** *Week 10 (LAC @ BAL, no QB out, BAL
scoring ≤13 four straight) came in at **+7.62**: a thin pool is +8 to +12 whether or not a
QB is out. Use +8 to +12 for any Monday game whose usable names fit on one hand.* Two weeks running the Monday estimate has
overshot, and both times the overshoot cost an asset (week 8 Daniels, week 9 Jefferson).

**At n=6 the ratio has settled at 1.25-1.29 for four weeks** (1.256, 1.283, 1.253,
1.289), and the Monday move at +19 to +23. Use **1.29 as the central estimate and 1.32 as
the worst case.** Week 7's other ratios: post-4pm 1.415x (the lowest of four: 1.44, 1.69,
1.48, 1.415), post-1pm 2.72x (read with the 1:00 games in Q4).

**The ratio has risen every week: 1.153, 1.181, 1.256, 1.283. Use ~1.30 for week 6, and do
not treat the largest past ratio as a ceiling.** In week 5 the "worst case" was taken as
the week-4 maximum (×1.256 = 99.0). The line finished at 101.16, beating that ceiling by
2.2. The Monday move grows by about 4 points a week (9.6, 12.2, 17.9, 22.3), so the right
worst case is the *next* point on the trend, not the last one.

Week 4 broke the
two-week agreement: the estimate made that morning (80.9-82.8) was off by 5-7 points. The
ratio is rising with the field's quality. A single Monday game moves the line 10-18 points
because the teams still live at that hour are disproportionately the ones holding late
slots.

The post-4pm ratio has three points: 1.44x (week 2), 1.69x (week 4) and 1.48x (week 5). So
a 4:25 reading still needs to be multiplied by 1.4-1.7. The week-5 post-1pm ratio was
2.81x (week 2: 3.26x).

Week 3 ended with **710 teams standing** — the elimination table predicted exactly 710.
Week 4 cuts 13.9% (99 reaped).

**Anchor on the count of real starters, not a point target.** With n=1 a score target is
guesswork; "how many real players do I need" is stabler and is the thing you control.
Week 1: five real starters produced 71.26 against a 40.02 line, and three of them
(Wentz + Vele + Jacksonville = 53.12) cleared it alone.

| Weeks | Cut % | Real starters | Punts |
| --- | --- | --- | --- |
| 1-5 | 11.6-14.9% | 4-5 | 4-5 |
| 6-9 | 16-20.8% | 5-6 | 3-4 |
| 10-13 | 22.8-34.0% | 7-8 | 1-2 |
| 14-16 | 40.3-63.2% | 9 | 0 |

**Week 2 broke this table.** It ran **nine real starters and zero punts** against a
12.2% cut and still only finished +38.72. The week-1 read ("punt 4-5 in weeks 1-5")
was calibrated on a single 40.02 line. Week 2's line was **62.60 before Monday even
started** — higher than week 1's final. One week does not set the punt budget. Treat
the table as a floor on real starters, not a target, until the log has 4-5 rows.

Log **cut line, your score, your rank, and teams remaining** at every checkpoint. The
number actually needed is the ratio *final line / 4pm line*. Two or three weeks of it and
the Sunday-afternoon windows become as safe to act on as Monday already is. Until then,
treat pre-Monday readings as directional only.

Corollary that still holds: teams cut early are teams that started someone **inactive**,
not teams that were eight points light. Optimize for *zero status risk* first.

## The core metric: weekly rank minus rest-of-season rank

    delta = (ROS positional rank) - (this week's positional rank)

- **Positive delta** = ranked better this week than for the season = a *now* asset. Spend.
- **Negative delta** = ranked worse this week than for the season = a *later* asset. Bank.

This single number encodes matchup quality, shelf-life/decay risk, and hoarding value
at once. A backup QB about to lose his job, an aging receiver, a committee back — all
surface as large positive deltas without needing to reason about them individually.

Pull both boards from the CLI:

    python3 graveyard.py rankings --week N --position WR            # weekly
    # (ROS via FantasyPros ranking_type=ROS)

## The residual-value filter

Delta tells you *when* to spend a player. It does not tell you what is left over
afterward. The best burn is **high delta AND low residual value**.

Derrick Henry in week 1 was +6 (RB7 weekly, RB13 ROS) — a big gap, but RB13 rest-of-season
is exactly what you will want in week 10 at the position where the pool barely covers the
need. Held. Davante Adams was +8 with WR29 residual — nothing left to bank. Burned.

**Weight residual value by how tight the pool is.**

## Pool tightness by position

| Pos | Starts needed | Usable pool | Consumption | Hoard? |
| --- | --- | --- | --- | --- |
| **QB** | 34 (2 slots x 17) | ~28-30 | **~115%** | **Hardest** |
| RB | ~34 | ~30-35 | ~100% | Hard |
| TE | 17 | ~18-20 | ~90% | Hard |
| WR | ~43 | ~60-70 | ~65% | Above WR15 only |
| DST | 17 | 32 | 53% | **Never** |

### QB is the tightest position (and this took three tries to get right)

Not because only 32 quarterbacks exist — 45+ players start a game at QB in a season, and
backups take over throughout. **The pool replenishes in count but not in quality.** A
backup taking over is almost always worse than the man he replaced; replacements enter at
the bottom of the board, not the middle.

The week-1 quality cliff:

    QB1  Hurts    20.10
    QB10 Lawrence 17.43     QB1 -> QB25 = 4.4 pts across 25 spots
    QB20 Shough   16.14
    QB25 Stroud   15.66     QB25 -> QB32 = 4.0 pts across 7 spots
    QB28 Cousins  14.28
    QB32 Watson   11.68

Startable set is roughly the top 25-28, and it ends abruptly. You need 34 startable
starts. **You cannot fill every superflex with a real QB.**

- Bank the top ~12 QBs hard. They are what separates you in weeks 9-11.
- Spend from the flat QB13-QB28 band early.
- Budget **4-7 punt weeks** where superflex gets a WR/RB instead of a QB.
- **Schedule those punts in weeks 1-5** (11.6-14.9% cut), never in weeks 9-11 (20.5-25.6%).
  Left to drift you would punt late, when you are out of arms and the cut is brutal.

### Backup QBs getting starts are the best superflex fill in the game

The QB pool is the tightest on the board (~115% consumption) and the quality cliff lands
around QB28. **A backup who has just inherited a starting job sits below that cliff on ROS
while carrying a real weekly projection.** That combination — startable now, worthless
later — is the ideal burn, and it is the cheapest way to cover two QB slots without
touching the bank.

Week 3 2026:

| Player | Weekly | ROS | Delta | Proj |
| --- | --- | --- | --- | --- |
| Marcus Mariota (Jayden Daniels, elbow) | QB33 | QB33 | 0 | 14.31 |
| Tyson Bagent (Caleb Williams, hamstring) | QB36 | QB38 | +2 | 12.91 |

Both project like a low-end starter and both are below the cliff, so the residual is nil.
Compare the alternatives at the same points: Kirk Cousins (12.68, ROS QB29) and Aaron
Rodgers (14.57, ROS QB28) sit right at the edge of the usable pool. Same output, worse
asset.

**This is strictly better than the punt-the-superflex plan.** The doctrine budgets 4-7
weeks where SFLX takes a WR/RB because a real QB cannot be spared. A backup on a starting
run fills that slot with ~13 points instead, at the same zero cost. Scan for these first,
every week, before planning a superflex punt.

**The catch is role risk, and it is the specific thing that kills you.** These players are
starting only because someone else is hurt, so the status question is not "is my guy
healthy" but "is the starter still out" — the role-by-absence rule. Grade the reporting:

- *Dislocated elbow, imaging done, consulting specialists, no timetable* (Daniels) — safe.
- *"Week-to-week," optimism "gave way to reality"* (Williams) — **not** safe. Week-to-week
  is not ruled out.

### Check the kickoff window before you worry about role risk

A cheap starter **in a late window resolves his own role risk for free.** Bagent's
week-3 job depended on a week-to-week hamstring — but Chicago played Monday night, so the
slot did not need committing until 8:15pm Monday, by which point the question was settled.

**So the order of operations is: window first, then status.** A provisional starter in the
1:00 window is a real risk that needs a Friday practice report and a fallback name. The
same player on SNF or MNF is simply a free look. Do not discount a name for role risk
until you have checked when he kicks off.


### DST — never hoard

17 starts from 32 teams, and DST scoring is driven by **matchup, not talent**. Matchups
regenerate every week; roughly half the league draws a bad offense any given week. There
is no future week where you need a *specific* defense.

**Rule: take the best matchup available, every week, ignore the team name, never preserve.**
Do not apply the residual-value filter here — that mistake nearly cost us Jacksonville
(week 1's best play at 8.06 projected) in order to protect a DST12 residual that was never
going to be scarce.

The delta metric still helps at DST, but as a **matchup detector**: a big positive gap means
"ranked well above its talent because of who it plays." Tennessee week 1 was +14 (DST12
weekly, DST26 ROS) — pure one-week rental.

**Chase the delta at DST exactly as hard as anywhere else.** Week 3 2026: Carolina
projected 7.70 at DST9 weekly / DST29 ROS (**+20**) while Kansas City projected 7.72 at
DST3 / DST13 (+10). Identical points, but Carolina is ranked ninth purely for its
opponent and has nothing behind it. Take the big delta when the projections tie.

### House rule (week 4): play the DST matchup, do not hold the slot

Earlier sections say to hold the DST for the late windows. The owner's call from week 4
on: **never wait on a defense — play the best matchup and commit it with the rest.** The
cost is one fewer late lever, and it is accepted. It is cheap here because DST carries no
residual to protect (53% pool consumption). Week 4: Green Bay at Tampa Bay, DST5 weekly
against DST15 rest-of-season (+10), the second-easiest DST schedule on the board, facing
a first-time starter. If Daniels is not the QB the Daniels hedge is gone, but the matchup
stands alone.

### The one DST exception: a delta-0 elite unit

"Never hoard" is right in spirit but slightly too absolute. Week 3 2026 has **Seattle at
DST1 weekly AND DST1 ROS — delta 0.** That is not a matchup, that is a unit that will be
the best available option in many future weeks, so it does carry residual even at 53% pool
consumption.

Refined rule:

> Take the best matchup available and never preserve a defense for its *talent* —
> **except** at the very top, where a delta-0 DST1 is the best option most weeks and is
> worth leaving on the shelf.

And never buy a **negative** delta at DST: Denver week 3 was DST12 weekly against DST3 ROS
(-9), which is paying for a good defense in its bad matchup.

## Positional point spreads (week 1, for calibration)

| Pos | Best | ~20th | Spread |
| --- | --- | --- | --- |
| RB | 18.92 | 11.36 | 7.6 |
| WR | 16.65 | 10.19 | 6.5 |
| TE | 11.71 | 6.06 | 5.7 |
| QB | 20.10 | 16.14 | 4.0 |
| DST | 8.06 | 4.65 | 3.4 |
| K | 8.45 | 7.11 | 1.3 |

Attention should follow spread. RB and WR decisions matter most; DST is the lowest-leverage
slot on the board.

Note the shape: every position is **flat through the middle and steep at the edges**. That
flatness is what makes the whole strategy cheap — dropping from rank 8 to rank 18 usually
costs 1-3 points while saving an asset worth 12-14 later.

## Correlation: decorrelate early, correlate late

Stacking a QB with his own receiver is **DFS tournament logic** — there you need to win, so
you want the fat right tail. Here you need to *not be in the bottom 11.6%*, which is a floor
problem. Positive correlation raises variance in both directions; the upside is worthless
(finishing 40th and 400th both just mean "alive") and the downside is fatal.

- **Weeks 1-6:** decorrelate. Nine players, nine teams where possible.
- **Weeks 9+:** as the cut approaches 25%, you need to beat closer to the median. Ceiling
  starts to matter and stacks become defensible.
- **Opposite-side pairs are fine at any time** — they are a hedge, and reduce variance.

### "Opposite sides" is not the same as negatively correlated

Two players in the same game can be on opposing teams and still rise together. Check the
*game script*, not the jersey.

| Pair | Same game | Actual correlation |
| --- | --- | --- |
| QB vs the opposing **DST** | yes | **strongly negative** — sacks, picks and points-allowed are the same events, scored twice |
| QB vs the opposing **RB** | yes | **mildly positive** — the RB's team leading means his opponent trails and throws more |

Week 3 had exactly this choice at QB. Watson paired against the Carolina DST already in the
lineup; Winston paired against Pollard. Only the first is a real hedge — a trailing Giants
team hands Winston volume, so Pollard's good game feeds Winston's rather than offsetting it.

**The QB-versus-opposing-DST pair is the cleanest hedge available in this format**, because
the two scoring lines are built from literally the same plays.

### Which way to break a tie depends on whether you are ahead of the line

Watson and Winston tied at **+8 delta with nil residual either way** — both below the QB28
cliff, both jobs secure. The two rules that normally decide a slot said nothing.

The tiebreaker is the format's own objective. **Surplus points are worthless, so when the
lineup already projects clear of the expected line, take the variance reduction; when it
projects short, take the ceiling.** Week 3 projected ~92 against a 72.20 line, so the hedge
was the asset and the correlated pair was the liability.

Secondary tiebreaker when that is also neutral: **read the direction of drift, not just the
level.** Watson moved QB27 -> QB25 -> QB24 across three pulls that week while Winston went
QB30 -> QB26 -> QB27. Same rank band, opposite trajectories, and the beat reporting
explained why — the market expected the Giants' passing game to get worse with Winston.

## Uncertainty is a cost, not just a risk

In redraft, starting a boom/bust player who busts costs you one week; you bench him next
week. Here it **permanently consumes the asset** — confirmed: any player placed in a slot
is burned whether he plays or not, so a surprise scratch is a double loss. Weight every "questionable", "workload
uncertainty", "wait a week to see" flag far more heavily than the analyst intends.

"I'd like to wait a week and see" is nearly free advice in this format — waiting is exactly
what the format lets you do.

Never start a player with an unresolved status flag unless you can verify active before lock.

## Prior-year data has a shelf life too

Every matchup input in this method — projections, strength-of-schedule stars, and the
defensive splits analysts cite — is built on **last season's** data. Offseason personnel
turnover can invalidate it outright, and week 1 is when that risk peaks, because there is
no current-season data yet to correct it.

Week 1 2026 example: Bucky Irving was chosen largely because Cincinnati had been 32nd in
rushing yards allowed, 31st in yards per carry, and 2nd-most fantasy points allowed to
backs in 2025. Derek Brown's Primer: *"we need to throw every Cincy defensive statistic in
the trash from 2025."* The Bengals had added Dexter Lawrence, Jonathan Allen, Boye Mafe,
Cashius Howell, Kyle Dugger and Bryan Cook. A projected elite matchup was actually neutral.

- Before leaning on any defensive split, check whether that unit turned over. A new
  coordinator, a rebuilt front seven, or a new secondary invalidates the number.
- **Weeks 1-4, discount matchup edges and weight volume and role certainty higher.** Who
  gets the touches is knowable in week 1; how good the opposing defense is, is not. Alvin
  Kamara being out — handing Travis Etienne the backfield — is a harder fact than any
  2025 defensive ranking.
- By roughly week 5 current-season defensive data becomes usable and this caveat relaxes.

## Matchups from current-season EPA (`./gy m N`)

Added week 8. `./gy m 8` joins two public, keyless feeds:

- **rbsdm.com** (Ben Baldwin, built on nflfastR): this season's offensive and defensive
  EPA per play, split by pass and rush, through the last completed week.
- **The nflverse schedule** (`nfldata/games.csv`): kickoff day and time, plus the Vegas
  spread and total. **Implied team total** = (total ± spread) / 2.

It prints, for every team on the slate: kickoff, opponent, implied total, its own pass and
run EPA, the opponent's pass and run defense (EPA allowed, ranked 1 = softest), and for
DSTs the opponent's offense (ranked 1 = weakest) and the opponent's implied total.
`--sort total|pass|rush|dst` re-orders it.

**How it enters the method: as a tiebreaker and a veto, never as an override.**

1. **The FantasyPros consensus stays primary.** Projections and ranks already price the
   matchup. The EPA table is team-level; it knows nothing about a player's role, snaps
   or targets (the Gadsden lesson). It never promotes a player the board does not like.
2. **Tiebreak.** When two candidates are within ~1.5 projected points and the delta and
   residual are similar, take the better matchup: implied team total first, then the
   opponent's split for the player's job (pass D for QB/WR/TE, run D for RB).
3. **Veto.** A pick facing a bottom-3 unit (rank 30-32 for his job) gets swapped if a
   clean alternative projects within ~1.5 points at equal or lower cost.
4. **DST.** Rank by the opponent's implied total first (lowest wins), then by the
   opponent's offensive EPA. This replaces "SOS stars", which are opaque.
5. **Lottery tickets and late levers** come from high implied totals. A cheap player on
   a team implied under ~19 needs a specific usage reason.
6. **Kickoff windows.** The same feed is the schedule source, replacing the search
   snippets used weeks 4-7 (schedule sites are blocked by the proxy).

**Sample size.** EPA per play settles slowly: weeks 1-4 are mostly noise, and the
prior-year caveat above is the reason this did not exist earlier. From week 5 on it is
usable; by week 8 each team has ~6-7 games. Team totals move during the week, so
re-run with `--refresh` on Saturday.

## Shelf-life caveat

Decay only matters for players you would *actually start*. A QB31 with benching risk is not
an asset worth "preserving" — you were never going to start him, and if he is benched his
replacement is just as good. Spending a start on him to avoid "wasting" him is sunk-cost
reasoning. The shelf-life principle earns its keep in the genuinely useful band.

## Weekly checklist

1. **Estimate this week's cut line** from the log above, then set a target of roughly
   1.5x it for margin.
2. **Decide how many slots to punt.** Fill the rest with the cheapest real players that
   reach the target. Punting is the default; starting a real player is the exception
   that has to earn itself.
3. Pull weekly + ROS ranks for the eligible (unburned) pool and compute delta.
4. Drop anyone with an unresolved status flag.
5. Sanity-check any matchup edge against offseason turnover (weeks 1-4 especially).
6. Take the highest remaining deltas that reach the target, cheapest inventory first.
7. Check team/game overlap — decorrelate early in the season.
7b. **Sort the slate by kickoff window.** Put high-floor players in early games;
    hold interchangeable slots (DST, FLEX, WR3) for the late windows. Avoid TNF.
    Early core should project ~1.4x the expected cut line on its own.
7c. **Do not set a full lineup up front — run the ladder.** Commit the 1:00 core,
    then decide each later window live. Be present ~4:15pm, ~8:10pm, ~8:00pm Mon.
7d. **Log the cut line, your score, your rank and teams remaining at every
    checkpoint.** This is how the guesswork gets retired.
8. Verify inactives before lock. **For any starter whose case rests on another player
   being absent, check that other player's injury line too** — your man's own status
   stays clean even as the role evaporates. **Confirm your punt players are genuinely rostered
   nowhere** — a punt who unexpectedly plays is a wasted burn, not a disaster, but a
   punt who is quietly on a roster and scores is a burned asset you did not intend.
9. Record the burn in `data/used_players.json` via `./gy u "Name"` **after** lineups lock.
10. **Log the actual cut line** in the table above once results are final.

## Season deployment plan

| Weeks | Cut % | Posture |
| --- | --- | --- |
| 1-4 | 11.6-13.9% | Punt 4-5 slots. Cheapest real players only. Spend decaying assets. |
| 5-9 | 14.9-20.8% | Punt 2-4. Mid-tier real starters. |
| 10-13 | 22.8-34.0% | Punt 0-2. Start deploying the bank. |
| 14-16 | 40.3-63.2% | **No punts. Max lineup every week.** Stacks become correct — you need ceiling, not floor. |
| 17 | FINALS | Whatever is left. |

The whole point of punting weeks 1-9 is to still own Gibbs, Chase, Lamar and Bowers when
week 16 asks you to beat 63% of the field.

## Week 1 lineup (2026)

| Slot | Player | Team | Rank | Delta |
| --- | --- | --- | --- | --- |
| QB | Kirk Cousins | LV | QB28 | +3 |
| SFLX | Bryce Young | CAR | QB24 | +2 |
| RB | Travis Etienne Jr. | NO | RB17 | +1 |
| RB | Bucky Irving | TB | RB18 | +2 |
| WR | Davante Adams | LAR | ~WR21 | +8 |
| WR | DK Metcalf | PIT | ~WR23 | +8 |
| FLEX | Ladd McConkey | LAC | WR16 | +6 |
| TE | Kyle Pitts Sr. | ATL | TE5 | +3 |
| DST | Jacksonville | JAC | DST1 | +11 |

Nine players, nine teams, no same-team pairs. Only shared game is Metcalf (PIT) vs
Pitts (ATL) — opposite sides, a hedge.

Nothing burned above QB24 / RB17 / WR16 / TE5. Banked: Gibbs, Bijan, McCaffrey, Chase,
Nacua, St. Brown, Smith-Njigba, Bowers, McBride, Lamar, Allen, Hurts, Burrow, Maye,
Lawrence, Nix, Cook, K. Walker, Jeanty, Chase Brown, Hampton, Flowers, Nabers, A.J. Brown,
Seattle and Houston DST — every negative-delta asset.

Late revisions from Derek Brown's Primer: Etienne upgraded (Alvin Kamara out, full
backfield); Adams confirmed (1st among 109 receivers in separation score and route win
rate — his +8 delta prices hamstring risk, not decline); Irving held but his matchup
downgraded from elite to neutral per the turnover caveat above.

Deliberate exception: Pitts at TE5 is the most expensive piece, taken on a specific read
about Tua's target volume. Validated independently — he rose TE6 -> TE5 during the week and
carries a +3 delta.

## Week 1 result (2026)

**Survived.** Scored 75.76 against a 40.02 cut line.

The lineup actually played diverged sharply from the one recommended below, and was
better: Carson Wentz 19.22, Chris Rodriguez Jr. 2.3, Will Shipley 2.2, Devaughn Vele
19.9, **Kenny Golladay (punt) 0**, Cade Otton 5.6, **Jamal Haynes (punt) 0**, Aaron
Rodgers 12.54, Jaguars DST 14.

Three players cleared the bar on their own — Wentz + Vele + Jacksonville = 53.12. The
other four real starters were 22.6 points of surplus spent on assets that did not need
spending. Rodriguez (2.3) and Shipley (2.2) were worse than punts.

**Nine players burned** (punts count): Wentz, Rodriguez, Shipley, Vele, Golladay,
Otton, Haynes, Rodgers, Jaguars. Recorded in `data/used_players.json`.

**Monday night decision:** held at 75.76 against a live line of 40.02 with only DEN/KC
left. Left both punts (Golladay, Haynes) in place rather than starting real MNF players.
For the line to reach 75.76 all 122 bottom teams would have needed +35.74 from a single
game — and bottom teams are bottom because their lineups already failed, so they have
*less* left to play, not more. Surplus points buy nothing, so any real player started
there would have been a pure waste.

Two picks from the recommended lineup survived into the played one: Jacksonville DST
(14, the most-confirmed call we made) and Aaron Rodgers (12.54). Devaughn Vele, the
19.9-point hit, was a deep flier flagged by the Athletic and Derek Brown's Primer that
the recommendation passed over as too thin.

**The recommendation over-spent by roughly 2.5x.** It projected 104-115 against a bar
of 40. The error was treating the cut line as unknowable and defaulting to caution,
rather than assuming it was low and testing it cheaply.

## Week 2 result (2026)

**Survived.** Scored 101.32 against a final cut line of **72.20**. 114 reaped, 817
standing — the elimination table called both numbers exactly.

| Slot | Player | Pts | Proj |
| --- | --- | --- | --- |
| QB | Cooper Rush (ATL) | -0.56 | 11.3 |
| RB | Chuba Hubbard (CAR) | 14.40 | 12.8 |
| RB | Chris Brooks (GB) | 3.60 | 7.2 |
| WR | Mack Hollins (NE) | 3.80 | 8.5 |
| WR | Rashod Bateman (BAL) | 21.80 | 8.9 |
| TE | Colby Parkinson (LAR) | 3.50 | 7.1 |
| FLEX | Kenneth Walker III (KC) | 23.80 | 17.3 |
| SFLX | Matthew Stafford (LAR) | 26.98 | 16.8 |
| DST | Tampa Bay | 4.00 | 9.6 |

Nine burned, **zero punts**. Recorded in `data/used_players.json` (18 season total).

### The line moved far more than week 1 suggested

| Checkpoint | Line | Move |
| --- | --- | --- |
| Mid-afternoon | 22.16 | - |
| Post-4:25, pre-SNF | 50.24 | **+28.08 (2.27x)** |
| Post-SNF, pre-MNF | 62.60 | +12.36 |
| **Final** | **72.20** | **+9.60** |

**The ratios — the numbers this log exists to produce:**

| Checkpoint | Final / checkpoint |
| --- | --- |
| post-1pm | **3.26x** |
| post-4pm | **1.44x** |
| post-SNF | **1.15x** |

One week of data, so treat these as a first anchor rather than a rule. But the shape is
clear: **a 1pm reading must be roughly tripled, a 4pm reading multiplied by ~1.45, and
even a post-SNF reading is still 15% light.**

Two lessons, and they pull in opposite directions:

1. **A pre-SNF reading carries almost no signal.** The afternoon jump is the mass of the
   field finishing at once. Anchoring on a 1pm or early-4pm number is worthless — at
   22.16 we looked 2x clear and were in fact *behind* four hours later.
2. **But SNF and MNF still move it meaningfully.** +12.36 across SNF alone. The reasoning
   that "most teams are done by SNF so the line barely moves" was wrong, because the
   teams still live at that hour are disproportionately the ones *holding late slots on
   purpose* — the same ladder we run. Survivors cluster at the back of the slate.

**Do not punt a late slot on a pre-SNF line.** The honest read only arrives at MNF
kickoff, exactly as the doctrine already said — week 2 is the proof.

### The ladder paid, twice

Both held slots beat their projections and both were cheap:

- **Stafford 26.98** against a 16.8 projection, taken at 38 years old with no residual.
  The single best points-per-asset burn of the season so far.
- **Parkinson 3.5** — weekly TE32 / ROS TE36, delta +4, residual nil. He underperformed
  and it did not matter. That is what a correct cheap burn looks like: the *asset* was
  right even though the *outcome* was poor.

Holding those two slots to Monday, rather than filling them Sunday at 1pm, was worth
roughly 20 points over the placeholders (Theo Johnson + OBJ, ~4.5 combined).

### What nearly went wrong — the punt that would have ended the season

At 12:55 the live line read 20 against our 43.14 and the instinct was to punt everything
remaining.

**Punting the two Monday slots would have finished 70.84 against a 72.20 final line.
Cut by 1.36 points, in week 2, with the entire bank still on the shelf.**

The whole season turned on two slots held past Sunday afternoon. Every margin in this
document that looked comfortable at the time — 2x the line at 1pm, +8.24 over the
pre-MNF reading — was an artefact of reading an unfinished line.

**The rule this buys: never punt a late slot against anything but a post-MNF-kickoff
line.** Not a 1pm line, not a 4pm line, not a pre-SNF line. There is no cheaper
version of this lesson available.

Correlation note: Stafford and Parkinson are QB and TE on the same team, the worst kind
of pairing (same drives, same script). We took it knowingly because the alternative cost
Isaiah Likely, a TE12-ROS asset. Stafford's 4 TDs meant it never got tested. **Do not
read this as a licence to stack — it was a priced risk that happened to win.**

## Field dynamics: the line drifts, and you still cannot predict it

The field you play in week N is not the field from week N-1. Two forces act on it, and
they point in opposite directions.

**Forces pushing the line up:**

- **Selection.** Managers who punt badly get cut. Every week the survivor pool is
  enriched in people who understand the ladder. You are always playing a better field
  than you played last week, and the filtering is relentless — 122, 114, 107, 99...
- **Learning.** Anyone who nearly died to a bad Monday punt learns the same lesson we
  learned in week 2. Assume the tactics in this document are being independently
  rediscovered across the surviving field.
- **The cut rate itself.** 11.6% -> 63.2%. Independent of scoring, the *percentile* you
  must beat rises every single week.

**Forces pushing the line down:**

- **Inventory depletion.** Every survivor burns 5-9 real players a week and never gets
  them back. By week 14 the field has spent 100+ names each against a startable pool of
  roughly 180. League-wide, late-season lineups are *worse* than early-season ones.
- **Depletion compounds with the line.** A high line forces fewer punts, which burns
  inventory faster, which degrades everyone's week-14 roster, which lowers scores. The
  two effects feed each other.

**Net shape:** early, the quality effect dominates — inventory is deep, so better play
converts straight into points. Late, depletion dominates. The absolute line likely climbs
then flattens or falls, and the turning point is not forecastable. Week 2 is the evidence:
our own best projection was 55-65 and the answer was 72.20.

### The reframe: optimise percentile, not points

The line **in points** is unpredictable. The line **in percentile** is known exactly, for
all 17 weeks, and was known before the season started. It is the `% cut` column of the
elimination table.

Week 3 does not ask for 72 points. It asks you to beat **13.1% of 817 teams.**

So the weekly question is not "what score do I need" — it is **"what percentile am I
buying, and what is the cheapest inventory that buys it?"** The percentile is knowable
and fixed. The points are a translation that only resolves at MNF kickoff.

This also explains why the checkpoint ratios are worth logging but will never be a
formula: they translate percentile into points for *one particular week's* field and
scoring environment. Log them, use them as a sanity check, never as a target.

### The uncomfortable corollary

If survivors are selected for discipline, then the field in week 14 is disproportionately
made of managers who **also banked well**. The relative edge from banking erodes exactly
when the cut is most brutal.

The response is not to bank less. It is to bank *harder* early, because:

1. The absolute requirement for late inventory is unchanged — you still need nine real
   starters in weeks 14-16.
2. The field you will face has been filtered for the same discipline, so the bar for
   "good enough inventory" in week 15 is set by people who also hoarded.
3. Early weeks remain the cheapest place to buy survival. That fact is structural and
   does not erode.

Banking early is not an edge over the field any more. **It is the entry fee for being in
the week-14 conversation at all.**

## The league app's projection is not the consensus rank

The app attaches a point projection to every player it suggests. Those numbers are
**not** the FantasyPros consensus this doctrine is built on, and in week 3 they
disagreed on three of nine slots:

| Player | App proj | Consensus weekly rank |
| --- | --- | --- |
| Courtland Sutton | 9.3 | WR45 |
| Kenyon Sadiq | 7.7 | TE24 |
| Tyson Bagent | 8.3 | QB34 (behind his own backup, Keenum at QB32) |

A projection sorts players by expected points. That is the wrong objective here —
it cannot see burn cost, residual value, or the delta. **Re-rank anything the app
suggests against the weekly and ROS boards before accepting it.** The app is a
lineup optimizer for a format we are not playing.

Corollary: an app projection that sits well above a player's consensus rank is
usually pricing in a role the consensus does not believe in. Check why.

## Status flags hide behind the app's own icons

The app showed Tyson Bagent with a plain "Q". The actual reporting was **concussion
protocol, may miss the game, Case Keenum expected to start.** Those are not the same
fact, and the format punishes the difference twice — the asset *and* the zero.

**Run `injury_status` on every starter, every week.** The app's badge is a summary of
a summary. It does not distinguish "ankle, good to go" from "in protocol, likely out",
and both render as one orange letter.

## Week 3 plan (2026)

Cut 13.1%. **Week 2 is now logged: final line 72.20, and the 18 burns are in
`data/used_players.json`.** The n=1 caveat below is superseded — use the checkpoint
ratios (final is 3.26x the 1pm line, 1.44x the 4pm line, 1.15x the post-SNF line) and
remember that punting the Monday slots in week 2 would have missed the cut by 1.36.

The app's suggested nine, with deltas:

| Slot | Player | Wk | ROS | Delta | Proj | Window | Call |
| --- | --- | --- | --- | --- | --- | --- | --- |
| QB | Drew Lock (SEA) | QB24 | >QB40 | **+16** | 11.3 | Sun 12:00 | Keep, conditional |
| RB | Brian Robinson (ATL) | >RB45 | >RB48 | ~0 | 4.1 | **Thu** | **Cut** |
| RB | Emanuel Wilson (SEA) | RB44 | >RB48 | +5 | 6.2 | Sun 12:00 | Keep |
| WR | Adonai Mitchell (NYJ) | WR30 | >WR50 | **+21** | 9.1 | Sun 12:00 | Keep |
| WR | Deebo Samuel (SF) | WR26 | WR38 | +12 | 12.1 | Sun 3:05 | Keep |
| TE | Kenyon Sadiq (NYJ) | TE24 | TE22 | **-2** | 7.7 | Sun 12:00 | Punt |
| FLEX | Courtland Sutton (DEN) | WR45 | WR40 | **-5** | 9.3 | SNF | Swap -> Adams |
| SFLX | Tyson Bagent (CHI) | QB34 | QB38 | +4 | 8.3 | MNF | Hold, flagged |
| DST | Carolina | DST9 | DST28 | **+19** | 8.8 | Sun 12:00 | **Keep** |
| SFLX | **Michael Penix Jr. (ATL)** | QB28 | QB31 | +3 | **13.49** | **Thu** | **Start** |

Four faults, in order of deadline:

1. **Brian Robinson is a Thursday lock projecting 4.1** — the lowest in the lineup,
   outside both boards, ATL's RB2 behind Bijan. Barely distinguishable from a punt
   while paying the full TNF optionality cost. His ankle cleared, which is beside
   the point.
2. **Drew Lock's role is Sam Darnold's** — Darnold questionable, limited Wednesday,
   **53.7% to play**. The Etienne/Kamara trap again: Lock's own line stays clean
   while the role evaporates. Biggest delta on the board and still a coin flip.
3. **Bagent is in concussion protocol** (see above).
4. **Sutton carries a negative delta** — a bank, not a burn. Davante Adams is in the
   same SNF game and the same FLEX slot at WR16/WR22 (+6), ~30 spots better this week
   and outside the hoard band.

Plus: five of the nine sit in two games (SEA@WAS, NYJ@DET), against the decorrelate rule.

**Correction, made the same day:** an earlier pass in this session called Carolina an
upgrade candidate "because it is only DST9," and floated Seattle instead. Both wrong,
and wrong in the way the top-level rule exists to prevent — it read the raw rank
instead of the delta. Carolina is DST9 weekly against **DST28 ROS (+19, nil residual)**
and is one of the best buys on the board. Seattle is DST1 weekly *and* DST1 ROS: delta
zero, and the single defense that does carry residual. **Keep Carolina.**

Revised ladder — **8-9 real, 0-1 punts** (see the sizing note below):

| When | Do |
| --- | --- |
| Thu, before 7:15 | **SFLX: Michael Penix Jr.** Drop Brian Robinson. |
| Sun ~11:55 | Lock (iff Darnold ruled out) · E. Wilson · Mitchell · Carolina DST. |
| Sun ~3:00 | Deebo. |
| Sun ~7:10 | FLEX: re-pull Sutton's delta first (see below), else Adams. |
| Mon ~7:00 | Last slot. Do not punt it on a pre-SNF line. |

### Final week 3 lineup

Nine real starters, no punts. Projected **85.55** (half-PPR).

| Slot | Player | Wk | ROS | Delta | Proj | Kickoff |
| --- | --- | --- | --- | --- | --- | --- |
| SFLX | Michael Penix Jr. (ATL) | QB28 | QB31 | +3 | 13.49 | **Thu 7:15** |
| QB | Deshaun Watson (CLE) | QB25 | QB32 | +7 | 15.42 | Sun 12:00 |
| WR | Adonai Mitchell (NYJ) | WR30 | WR52 | **+22** | 7.75 | Sun 12:00 |
| RB | Emanuel Wilson (SEA) | RB44 | >RB48 | +4 | 6.41 | Sun 12:00 |
| DST | Carolina | DST9 | DST28 | **+19** | 7.64 | Sun 12:00 |
| WR | Deebo Samuel (SF) | WR26 | WR38 | +12 | 10.05 | Sun 3:05 |
| FLEX | Davante Adams (LAR) | WR16 | WR22 | +6 | 10.84 | SNF |
| RB | Woody Marks (HOU) | RB34 | RB46 | **+12** | 6.92 | unconfirmed |
| TE | Oronde Gadsden II (LAC) | TE15 | TE21 | +6 | 6.99 | Sun 12:00 @ BUF |

**The ladder is thinner than planned.** Gadsden turned out to be an early game, and
taking Penix on Thursday removed the Monday slot, so five players lock at noon and only
**two** live levers remain: Deebo (3:05) and Adams (7:20). There is no MNF look this week
— the free-information window the doctrine leans on hardest is simply absent.

Consequence: **the 3:00 checkpoint carries the weight Monday usually carries**, on a
reading week 2 showed still needs multiplying by ~1.45. Taking a Thursday player costs
more than the Thursday slot; it can cost the Monday option too, if the superflex was the
only late slot left. Check what a Thursday pick does to the *back* of the ladder before
taking it, not just the front.

Nine teams, no same-team pairs. Only shared game is Watson (CLE) against the Carolina
DST — opposite sides, a hedge, which the correlation rule permits at any time.

Three late changes from the first pass, all forced by status checks:

- **Lock -> Watson.** Darnold came back 53.7% to play, making Lock a coin flip on 11.11.
  Watson carries no role dependency, projects 15.46, and is QB32 ROS — below the cliff,
  nil residual. Better on points *and* risk.
- **Sadiq -> Gadsden.** Sadiq was the last negative delta in the lineup (-2). Gadsden is
  +6 with a higher projection and TE21 ROS, outside the usable band.
- **Brian Robinson -> Woody Marks.** Pollard was the first replacement chosen, then came
  back questionable with an ankle and DNP Wednesday; Dowdle was in a boot. Marks was the
  clean +12.

### Position floors are not equal, and QB's is the highest on the board

Week 3 produced the demonstration in a single lineup:

| Player | Line | Pts |
| --- | --- | --- |
| Jameis Winston (QB) | 118 pass yds, 14 rush, **0 TD** | **6.12** |
| Oronde Gadsden II (TE) | **3 targets, 0 catches** | **0.00** |

Winston's was close to the worst a quarterback can post while playing a full game, and it
still cleared six. **QB scoring is volume-driven — passing yards accrue whether or not the
offense functions.** Every other position is usage-dependent, and usage can be zero.

| Position | Realistic floor | Why |
| --- | --- | --- |
| **Starting QB** | **5-8** | Yards accrue regardless of efficiency |
| Lead RB | 4-6 | Carries roughly assured |
| Committee RB | 0-2 | Touches are game-script dependent |
| WR / TE | 0-3 | Targets are never guaranteed |

**This format is a floor problem, so the floor ranking is the one that matters**, and
superflex hands you two of the highest-floor slots on the board. That is a separate and
more useful reason to fill both QB slots than the scarcity argument above — scarcity says
QBs are hard to *get*, this says they are the safest thing to *start* when you need a
number rather than a ceiling.

The caveat that does all the work: **the floor belongs to the quarterback who takes the
first snap, not to the one on the depth chart.** A backup in an unresolved competition has
a floor of zero, not five. When the job is contested and the game is late, hold the slot
and name him after the starter is reported — inactives post ~90 minutes out.

### Count live slots around the line, not ranks

At week 3's MNF checkpoint the read was rank 614 of 817 with the cut at 711, which looks
like 97 places of cushion. A hand check of ten teams sitting around the line found **ten of
ten still holding one or two unplayed slots.**

Rank cushion is worthless if the teams beneath you are all still scoring. Worse, the threat
is not only the teams between you and the cut: entries well below the line holding two live
slots can add 20-30 and vault past you from outside the band entirely.

**So at the Monday checkpoint, sample the teams around the line and count their unplayed
slots.** It takes a few minutes and it is the difference between "97 places clear" and a
coin flip. An assumed exposure rate is not a substitute — the estimate used here before the
check was 40%, and the truth was closer to 100%.

This is the sharp form of week 2's finding that survivors cluster at the back of the slate.
Teams near the cut are there *because* their played slots underperformed, and the ones who
run a ladder are holding late players on purpose. Both effects push exposure toward 100%
exactly where it hurts.

## Week 3 result (2026)

**Survived.** Scored **105.20** against a final cut line of **79.64**. Nine real starters,
zero punts. 27 players burned on the season.

| Slot | Player | Pts | Proj | Window |
| --- | --- | --- | --- | --- |
| QB | Jameis Winston (NYG) | 6.12 | 14.0 | Sun 1:00 |
| RB | Brian Robinson Jr. (ATL) | **11.00** | 4.3 | Thu |
| RB | Tony Pollard (TEN) | **13.60** | 10.4 | Sun 1:00 |
| WR | Romeo Doubs (NE) | 7.90 | 10.0 | Sun 1:00 |
| WR | Deebo Samuel Sr. (SF) | **15.40** | 11.9 | Sun 4:05 |
| TE | Oronde Gadsden II (LAC) | **0.00** | 8.3 | Sun 1:00 |
| FLEX | Davante Adams (LAR) | **20.70** | 15.1 | SNF |
| SFLX | Case Keenum (CHI) | **24.48** | 11.5 | **MNF** |
| DST | Carolina | 6.00 | 8.9 | Sun 1:00 |

### The margin was one point, and two calls made it twenty-five

At Monday kickoff the score was 80.72 against a live line of 67.44. **Had the superflex
been punted, the week would have finished 80.72 against 79.64 — alive by 1.08 points.**

Two decisions turned a coin flip into a 25-point cushion, and both were the user's:

1. **Counting live slots instead of assuming an exposure rate.** A hand check of ten teams
   around the line found ten still holding unplayed slots. The estimate in play before that
   check was 40%; the truth was ~100%, and the recommendation built on it ("very likely
   safe, punting is defensible") would have survived by a single point.
2. **Choosing a QB for its floor.** The argument — a starting quarterback floors around 5-8
   because yards accrue regardless of efficiency, where a committee back floors at zero —
   was right, and Keenum returned **24.48**, the highest score in the lineup.

The suggestion those two calls replaced was Kyle Monangai, projected 7.56.

### Held late, paid late

The three slots decided last produced **60.58 of 105.20** — Deebo (4:05), Adams (SNF) and
Keenum (MNF). Adams was WR16 on Thursday and WR8 by Sunday because Nacua deteriorated
through the week; Keenum did not become startable until Monday afternoon.

Neither was knowable on Saturday. **The ladder is not a hedge against being wrong, it is
the mechanism that collects information other entrants have already committed against.**

Against that, the two slots committed earliest were the two worst: Winston (6.12, locked
Sunday morning on a coin-flip read) and Gadsden (0.00, a 1:00 kickoff).

### "A bigger role" from a coach is not a target share

Gadsden scored **zero on three targets**. The buy signal was Njoku and Kolar both out plus
Harbaugh saying he was "ready to step up," and the market moved him to TE15 on it.

The thing that signal could not see: **he had seen three targets or fewer in every game of
the season.** Vacated snaps in front of him did not change how often the offense actually
looked his way.

**Separate opportunity from usage.** An injury ahead of a player creates opportunity, which
is a claim about snaps. Fantasy points come from usage, which is a claim about targets or
carries. For a pass-catcher the two decouple badly — a tight end can play every snap and
run routes nobody throws to. Before buying a role-vacancy story, check the player's own
target count in the weeks *before* the vacancy. If it was three a game, promoting him to
the top of the depth chart makes it four.

This is the mirror image of the role-by-absence rule. That one asks whether the vacancy
still exists; this one asks whether the vacancy was ever worth anything.

### Sunday-morning status check: grade the practice log, not the badge

The app showed Adonai Mitchell and Tyson Bagent with the same orange **Q**. The underlying
reports were not close:

| Player | Injury | Practice | P(play) |
| --- | --- | --- | --- |
| Adonai Mitchell | finger | Limit, Limit | **90.5%** |
| Tyson Bagent | concussion | DNP, DNP, Full | **37.8%** |

**The practice log is the signal; the badge is noise.** Two limited sessions and no DNP is
a player who plays. Two DNPs and a late full practice, with protocol still not cleared, is
a coin flip at best. `injury_status` returns `probability_of_playing` — read it every time
rather than the app's letter.

### A status flag is only a dilemma when the flagged player is better

The rule says never start an unresolved flag unless you can verify active before lock, and
a noon kickoff *is* verifiable — inactives post ~90 minutes out. So the default move is to
wait.

Week 3 showed the case where waiting is pointless. Mitchell projected **7.86** and had
**fallen off the weekly WR45 board** (he was WR30 on Thursday). Every clean fallback
projected higher:

| Player | Wk | ROS | Delta | Proj |
| --- | --- | --- | --- | --- |
| Romeo Doubs (NE) | WR31 | WR45 | **+14** | 9.06 |
| Xavier Worthy (KC) | WR35 | >WR50 | **+15** | 8.97 |
| Michael Wilson (ARI) | WR29 | WR43 | +14 | 9.05 |
| Adonai Mitchell (NYJ) | off board | off board | — | 7.86 |

**Check the fallback before deciding whether to wait.** When the replacement is better on
points *and* delta *and* carries no risk, there is no decision to make and no reason to
hold the slot open. Waiting on inactives is only worth it when you are holding the flagged
player because he is the better play.

Second-order point: **a questionable player gets marked down whether or not he suits up.**
Mitchell losing 15+ ranking spots is the market pricing a finger injury on a pass-catcher.
"He'll probably play" and "he'll probably be himself" are different claims.

### Role-by-absence cuts both ways, and it decided three of nine slots in one week

The rule as written asks whether the *absent* player is still absent. Week 3 showed it is
really a two-sided test, and that it is the highest-yield check in the whole method.

| Slot | Thesis when picked | What happened | Outcome |
| --- | --- | --- | --- |
| QB | Lock starts while Darnold is hurt | Darnold cleared, **off the report** | Lock QB24 -> QB31. Swapped. |
| RB | Wilson leads while Price is hurt | Price cleared, **no designation** | Wilson RB44 -> off board. Swapped. |
| FLEX | Adams is WR1 while Nacua is out | Nacua **doubtful, 1.4%** | Adams WR16 -> **WR8**. Held. |

Three of nine slots, none of which showed anything on their own injury line all week.
Lock, Wilson and Adams were each perfectly healthy throughout.

**The generalisation: a cheap player whose value comes from someone else's absence is a
position in that absence, not in the player.** When the absence resolves, he does not drift
— he falls off the board, because the market never rated him and only rated the vacancy.
Wilson went from RB44 to unranked on news about a *different player's* chest.

The reverse holds too, and is worth harvesting: **when the absence deepens, your man
repriced upward for free.** Nacua going from questionable to doubtful moved Adams fourteen
ranking spots without costing anything.

So on every Sunday check, list each starter's dependency and grade the *other* player's
report. Do not read your own starter's clean injury line as reassurance — for this class
of pick it carries no information at all.

### Weighting the projection mean and ignoring the shape

Brian Robinson was kept over the recommendation to cut him, and **scored 11.0 against a 4.3
projection** — one rushing touchdown. The case against him leaned on the gap to Penix
(13.49 vs 4.3) and treated it as a ~9-point loss.

That misread the distribution. As Atlanta's short-yardage back he carried touchdown equity
that a mean projection compresses — precisely the **cheap player with TD equity** profile
the lottery-ticket rule already endorses. The doctrine had the right principle and the
week-3 analysis ignored it in favour of comparing means.

One game is one game, and the point is not that Robinson was underrated. It is that
**a 4-point projection with a goal-line role and a 12-point projection with a 4-catch role
are not comparable numbers**, and ranking candidates by projected mean alone silently
assumes they are.

It also preserved the Monday slot that taking Penix would have spent — which, with Bagent
at 37.8%, turned out to be worth holding.

### Delta-chasing caps the ceiling, and that matters once the line is high

85.55 against a line that was 72.20 last week, in a week cutting 13.1% from a field that
has already shed its worst teams. A ~1.18x cushion, where week 2 ran 1.40x on actuals.

**The mechanism: every high-delta player is by definition one the market ranks low.**
Nine of them sum to less than a lineup carrying two real studs. Week 2 cleared partly on
Kenneth Walker (23.80) and Stafford (26.98) — both negative-delta spends from the bank.

So the delta rule optimises *cost per point*, not *points*. That is the right objective
while the line leaves slack, and the wrong one when it does not. The resolution is not to
abandon delta up front but to **let the ladder decide**: lock the cheap core early, read
the 4pm line, and spend into the bank at SNF/MNF only if the reading demands it. Deciding
to overspend on Thursday is guessing; deciding at 8pm Sunday is reading.

Week 3 locks ~51 by Sunday afternoon (Penix, Watson, Mitchell, Wilson, Carolina) and
holds ~35 live.

### The 5-6 starter sizing in this section's first draft was wrong

It was built on week 1's 40.02 line before week 2 was logged, and recommended 5-6 real
players projecting ~50. **Week 2's line was 72.20 and week 3 cuts harder than week 2.**
Fifty points would have been a comfortable elimination. The error was reaching for the
"weeks 1-5: 4-5 real starters" row of the deployment table, which week 2 had already
demoted to a floor rather than a target. When the log and the table disagree, the log
wins — that is what it is for.

Emanuel Wilson improved during the week rather than decaying: he out-touched Jadarian
Price 21-13 in week 2, and Price is questionable with a chest injury. Positive
role-by-absence, which is the rare direction that check points.

### A returning franchise starter is the backup-QB tactic without the catch

Week 3's superflex was taken for a non-fantasy reason — attending ATL @ GB — so the
question was which Falcon costs least. The answer turned out to beat the planned play
outright.

**Michael Penix Jr.: QB28 weekly, QB31 ROS, 13.49 projected.** Below the quality cliff,
so nil residual; a real starter's projection, so a real slot filled. That is exactly the
backup-QB profile recorded above — but **without the role risk that the rule warns
about.** Mariota and Bagent start only until someone heals. Penix *is* the franchise
starter, returning from last season's knee injury and named by Rapoport. Nobody takes
the job back.

**Grade the direction of the role, not just its certainty.** The archetype splits in two:

| | Role comes from | Risk |
| --- | --- | --- |
| Fill-in backup | Starter's absence | Evaporates when he returns |
| **Returning starter** | **His own job** | **None — it only consolidates** |

The second is strictly the better buy at the same price, and the doctrine had collapsed
both into one category.

It also beat the slot it replaced: Bagent projected 7.58 in concussion protocol with
Case Keenum (11.04) ranked ahead of him. Penix is ~6 points better and already confirmed.
**Taking the Thursday game cost nothing here** — the usual TNF objection is committing
without information, and Penix's status was settled before kickoff while Bagent's was not.

Placed in **SFLX rather than QB**, to leave the QB slot open for Sunday while Lock's job
still depends on Darnold (Lock 11.11 projected, Darnold 12.85 — consensus is hedging).

### "Cheapest" stops being the question once the line is known

Jahan Dotson (ATL) was considered as the Falcon instead of Penix. He is **unranked
weekly and unranked ROS** — off both boards past WR85 — with 3 receptions on 8 targets
for 30 yards in two games, 4.5 half-PPR points on the season. That makes him genuinely
cheaper inventory than Penix (QB31 ROS).

He is still wrong, and the reason generalises:

**Divide the cut line by nine.** Week 2: 72.20 / 9 = **8.0 points per slot to survive**;
we cleared at 11.3 per slot. A slot projecting 2-3 is a five-point hole that has to be
refilled from somewhere, and by the time the line is this high there is nowhere cheap
left to refill from.

Weeks 1-2 made inventory the binding constraint, because a 40-point line left slack
everywhere. At 72 the binding constraint is **points per slot**, and the cheapest
available player stops being the right answer. Run the division before reaching for the
cheapest body.

He is also a worse *punt* than a punt: the punt-selection rule wants no plausible path
back (retired, unsigned, season-ending IR), and Dotson is a rostered receiver in his
mid-twenties. Burning him for 2.5 points is the Jamal Haynes error.

**Name-resolution note:** `injury_status` returned nothing for Dotson and he was absent
from an 80-deep weekly board. Neither fact means anything on its own — the tool says so
explicitly. `get_player_stats` resolved him to ATL with a real stat line. **Never infer
a player's team or status from absence in a ranked board.** (The same lapse put Darnell
Mooney on Atlanta in an earlier draft of this session; he is a Giant.)

### Weekly boards move during the week; re-pull before each checkpoint

Sutton was **WR33/WR42 (+9)** when pulled Tuesday and **WR45/WR40 (-5)** when pulled
Thursday — a swing that flips him from buy to bank. Deebo moved WR24/WR44 to WR26/WR38
over the same two days.

Saturday added the sharpest example yet. **Drew Lock fell QB24 -> QB31 in 48 hours** once
Darnold was back, and Watson rose QB27 -> QB25. The delta that made Lock the pick on
Thursday (+16) was gone by the weekend.

Note what the board did *not* say: Darnold returned at **QB33, below Lock at QB31.**
The market's view was not "Darnold is better" but "this QB room is unusable either way."
A role-by-absence risk landing does not necessarily promote the man who returns — it can
simply delete the slot's value. Do not plan a fallback that assumes the returning starter
inherits the projection.

Early-week weekly boards are thin because most experts have not submitted yet. **A delta
computed on Tuesday is not valid on Sunday.** Re-pull at each ladder checkpoint, and
treat any Tuesday delta as provisional — especially for a slot that is not committed
until SNF or MNF, where there is no reason to be using stale numbers at all.

### The 1.4x core rule and the 4-5 starter rule conflict

Week 3 surfaced a contradiction between two rules in this document. "Early core should
project ~1.4x the cut line" wants ~63 points against a 45-point line. "Weeks 1-5: 4-5
real starters" buys cheap players projecting 6-12, which reaches ~50 at most.

Both cannot hold. **The starter count is the rule that survives** — week 1 reached
75.76 not because the projections were high but because two ~10-point projections
returned 19.22 and 19.9. The core clears 1.4x on *hits*, not on projections.

So do not treat a core projecting 36 as failing. Treat the projected total as close to
meaningless and **read the live line at the 4:00 checkpoint instead**. The 1.4x figure
is a description of a good outcome, not a construction target.

## Week 4 board (2026) — Tuesday pull, provisional

Cut 13.9% of 710 (99 reaped, 611 survive). Week 3 final line was 79.64 and the field only
gets stronger, so **size it as nine real starters, zero punts**, and punt a late slot only
against a post-MNF-kickoff line. All boards re-pulled in **PPR**. Every delta below is a
Tuesday delta — **re-pull at each checkpoint**. No practice reports exist yet, so no status
below is graded, only flagged.

`./gy` needs `FANTASYPROS_API_KEY` (no `.env` in the cloud container); this pull used the
FantasyPros MCP tools instead. Burned list unchanged at 27.

### Windows confirmed vs not

Confirmed: **TNF** PIT@CLE · **London 9:30** IND@WAS · **1:00** DAL@HOU, LAR@PHI ·
**4:25** KC@LV, DEN@SF · **SNF** DET@CAR · **MNF** ATL@NO. The other games' windows were
not confirmable (schedule sites blocked by the egress proxy) — GB@TB, NYJ@CHI and ARI@NYG
are the three that matter here. Verify in the app before committing anyone from them.

### Working nine

| Slot | Player | Wk | ROS | Delta | PPR proj | Window |
| --- | --- | --- | --- | --- | --- | --- |
| QB | Jalon Daniels (TB) | QB32 | >QB50 | **+18** | 13.87 | ? (GB@TB) |
| SFLX | Kirk Cousins (LV) | QB24 | QB30 | +6 | 13.22 | **4:25** |
| RB | RJ Harvey (DEN) | RB27 | RB32 | +5 | 10.11 | **4:25** |
| RB | Alvin Kamara (NO) | RB36 | RB49 | +13 | 8.91 | **MNF** |
| WR | Garrett Wilson (NYJ) | WR4 | WR17 | **+13** | 16.91 | ? (NYJ@CHI) |
| WR | Michael Wilson (ARI) | WR22 | WR39 | **+17** | 12.75 | ? (ARI@NYG) |
| FLEX | Rashee Rice (KC) | WR17 | WR22 | +5 | 15.26 | **4:25** |
| TE | Darren Waller (CAR) | TE19 | TE27 | +8 | 8.20 | **SNF** |
| DST | Green Bay | DST4 | DST15 | +11 | not pulled | ? (GB@TB) |

Eight players project ~99 in PPR before the DST. Nine teams, nine distinct. The only shared
games are Daniels (TB) vs the Green Bay DST — the cleanest hedge in the format, taken on
purpose — and Cousins vs Rice in KC@LV, opposite sides.

Five late levers (Cousins, Harvey, Rice, Waller, Kamara) is one over the ~4 guideline. To
trim, move Harvey to an early RB (Aaron Jones is the points play, see below).

### Why these, and the flags that decide them

- **Daniels** is the backup-QB tactic with the role risk removed: Mayfield (thumb) is out
  ~3 weeks and the team named Daniels the starter for at least three. Undrafted rookie, so
  the floor is the first-snap floor, not a veteran's. Paired with GB DST on purpose.
- **Kamara** is a role-by-absence pick: Etienne "will miss time," no timetable. MNF resolves
  it for free. Kendre Miller also gains work, so the ceiling is capped.
- **G. Wilson** left the last drive of week 3 hurt. He is the biggest points-per-asset play
  on the board (WR4, +13) and the one that most needs a Wednesday/Friday practice grade.
- **Rice** is 4:25 at LV, 88 yards and 9 targets last week; ROS WR22 is below the WR15
  band, so residual is close to nil.
- **Waller** led CAR in targets last week (8) and has a nil residual (TE27 ROS),
  but he shares a team with McMillan, so McMillan was left out of the FLEX on purpose.

### Not taking, and why

- **Thursday: Warren, Freiermuth, Metcalf, PIT/CLE DST.** Warren (+10) is the best RB value
  on the board and is on TNF. Avoid.
- **Mariota (+11).** Left last game with an undisclosed injury and plays the London 9:30
  window — the earliest kickoff, so nothing can be held.
- **Jefferson / Addison.** Jefferson "could play." Addison's +16 is a position in his absence.
- **Braelon Allen (+20).** Real, but Hall is week-to-week and G. Wilson is already the NYJ
  slot. Take him only if Wilson is scratched and Hall is confirmed out.
- **Aaron Jones (+13, 14.38).** Best points play at RB, but RB28 ROS is inside the usable
  pool. The upgrade if the line reads high.
- **Negative deltas kept on the shelf:** Waddle, Sutton, Flowers, Egbuka, Godwin, Odunze,
  Herbert, Willis, Loveland, all top-10 QBs and RBs, Seattle, Houston, LAR and DEN DSTs.

### Checks before committing anyone

1. G. Wilson practice log (Wed–Fri). If he is not a full participant by Friday, RB/WR swap.
2. Etienne's report and whether Kamara's snap share actually rose in week 3.
3. Confirm the GB@TB, NYJ@CHI and ARI@NYG windows and where the 1:00 core sits.
4. Cousins: confirm still QB1 at LV (Bowers is back, which helps).
5. Re-pull all boards Saturday; Tuesday deltas are not valid on Sunday.

### Wednesday morning update

Boards re-pulled. The working nine holds, with these moves. No practice reports are in
yet for anyone but Etienne and Coleman, so **G. Wilson is still ungraded**.

| Player | Tue wk/delta | Wed wk/delta | Read |
| --- | --- | --- | --- |
| Etienne (NO) | flagged | **OUT** (hamstring) | Kamara's case is now firmer |
| Kamara (NO) | RB36 / +13 | RB34 / **+15** | Stays, MNF |
| Braelon Allen (NYJ) | RB28 / +20 | RB23 / **+25** | Now the better RB2 than Harvey *if Hall is ruled out* |
| RJ Harvey (DEN) | RB27 / +5 | RB29 / **+3** | Weakest piece; Coleman on IR did not lift him |
| Waller (CAR) | TE19 / +8 | TE16 / **+11** | Stays |
| Rice (KC) | WR17 / +5 | WR15 / +7 | Stays; now at the edge of the hoard band |
| G. Wilson (NYJ) | WR4 / +13 | WR5 / +12 | Holds; still ungraded |
| M. Wilson (ARI) | WR22 / +17 | WR23 / +16 | Holds |
| Daniels (TB) / Cousins (LV) | QB32 / QB24 | QB31 / QB24 | Unchanged |
| GB DST | DST4 / +11 | DST5 / +10 | Holds as the Daniels hedge |

**One reversal.** Tuesday's note took Allen only if Wilson was scratched. With Allen at +25
and Harvey at +3, the better move is **Allen for Harvey once Hall is ruled out**, accepting
the NYJ pairing with G. Wilson. Hall is still only week-to-week, so this waits on Friday's
report. Etienne's `probability_of_playing` reads 0.32 against an OUT designation — treat
OUT as the status.

## Week 4 result (2026)

**Survived.** Scored **105.74** against a final cut line of **88.04**, a margin of +17.70.
Nine burned, 36 on the season, recorded in `data/used_players.json`.

| Slot | Player | Pts | Proj | Window |
| --- | --- | --- | --- | --- |
| QB | Marcus Mariota (WAS) | 5.34 | 16.2 | Sun 9:30 |
| RB | Braelon Allen (NYJ) | 8.70 | 11.5 | Sun 1:00 |
| RB | CJ Donaldson (NO) | 4.30 | 2.6 | MNF (punt) |
| WR | Jordan Addison (MIN) | 9.10 | 13.6 | Sun 1:00 |
| WR | Michael Wilson (ARI) | 16.50 | 12.9 | Sun 1:00 |
| TE | Darren Waller (CAR) | 6.60 | 9.4 | SNF |
| FLEX | Tetairoa McMillan (CAR) | **45.20** | 15.7 | SNF |
| SFLX | Chris Blair (ATL) | 0.00 | 0.6 | MNF (punt) |
| DST | Green Bay | 10.00 | 7.7 | Sun 1:00 |

### What decided the week

- **McMillan scored 45.2** (14 catches, 192 yards, 2 touchdowns) against a 15.7
  projection. Without him the lineup finishes at 60.54, which is cut. The call was
  right, but the outcome was an outlier. The FLEX decision was made on Sunday afternoon,
  when Coker went inactive and McMillan became Carolina's clear WR1 (15.4 projected
  against Jameson Williams's 11.2). That is the ladder paying: information that did not
  exist at 1:00 changed the pick.
- **Mariota scored 5.34.** He left in the first quarter with a knee injury on a sack, so
  the 16.2 projection was missed by about 11 points. He was active and Daniels was out,
  so he passed every pre-game check. A backup QB in the 9:30 slot has no later option if
  he is hurt mid-game; the ladder cannot protect the earliest window.
- **Garrett Wilson was avoided on purpose** and replaced by Michael Wilson at WR
  (WR22 weekly, WR36 ROS). He returned 16.5 against 12.9 projected.

### Jameson Williams fell after the Panthers news

Both Carolina starting CBs went to injured reserve on Wednesday, and Williams moved the
wrong way (WR29 -> WR33, delta -2) instead of up. News about a matchup does not mean the
market will reprice the player upward; it can price down his target share. It also
showed that the matchup rating the app used (DET WR 1.1 stars, rank 29) was pre-news.

### The Monday punt

At 101.44 with two Monday slots open, the live line was 70.12. It finished at **88.04**,
a ratio of 1.256, against 1.15-1.18 the two previous weeks (see the cut-line log).
Punting was still safe by a wide margin, and the reasoning is the durable part:

> You are cut only if (teams standing - cut) teams finish above you. At rank R of 710
> with a 99-team cut, the field must pass you **612 - R times** from below. Compare that
> to the number of teams below you that could add enough with live slots.

At rank 288, 324 of the 422 teams below would have had to pass, more than the entire
band between the line and the score. The rank test is stronger than the line-ratio test
because it does not depend on n=3.

**Punts were rostered deep backups from the Monday game, not unsigned names.** CJ
Donaldson (NO RB3, ranked 71) and Chris Blair (ATL WR5, ranked 141). Method: pull the
depth charts for the two Monday teams (`get_nfl_depth_charts`), take players ranked
beyond the usable pool (RB 35, WR 65, TE 20) with no role, and skip anyone whose role is
growing (Kendre Miller, Kamara) or who is young with a plausible path (Branch, Lance,
Brown, Delp). Rostered backups remove the risk that a "punt" turns out to be signed, and
they can still return a few points; they carry a small injury-driven path back instead.
Donaldson returned 4.3 and Blair 0.

### Corrections made in-session

- **Kamara is not free.** He was called free on the strength of ROS RB51, but while
  Etienne is out he is the Saints' starter (RB28 weekly). A role-by-absence player is a
  cheap fill-in with a **shelf life equal to the other player's absence**; spend him in a
  week the points are needed. He was left unburned.
- **Dotson is a fine punt.** He is WR81 weekly and WR105 ROS, outside the usable pool by
  about 40 spots. Week 3's "Haynes error" note was about spending him in a slot that
  needed points, not about using him in a slot that does not.
- **Kendre Miller was saved:** he has a live role while Etienne is out.
- **The doctrine's inventory math still holds.** After week 4: 36 burned (QB 7, RB 10,
  WR 11, TE 4, DST 4). The top tier at every position is untouched; McMillan (WR18 ROS)
  was the most expensive spend of the week.

### Unburned and still available

Penix, Kamara, Rice, Harvey, Downs, Jameson Williams, Geno Smith, Brissett and Cousins
were all placed at some point and swapped out before their games, so none were burned.

### Week 5

Week 5 cuts 14.9% of 611 (91 reaped, 520 survive). The final line has risen about 8
points a week (72.20, 79.64, 88.04); that is a trend to plan against, not a forecast.
Start from nine real starters and a 1.25x pre-MNF ratio.

## Week 5 board (2026) — Thursday pull, provisional

Cut 14.9% of 611 (91 reaped, 520 survive). Plan against a line in the mid-90s (the trend
is +8/week from 88.04), so **nine real starters**, with the MNF slot as the lever. All
boards PPR, pulled Thursday morning before TNF. Burned list unchanged at 36.

**Windows (ET).** Byes: CAR, KC. **TNF** TB@DAL · **London 9:30** PHI@JAC · **1:00**
CIN@MIA, MIN@NO, NYG@WAS, HOU@TEN, LV@NE, CLE@NYJ, IND@PIT, **CHI@GB (flexed from 4:25)** ·
**4:05** DEN@LAC · **4:25** DET@ARI, SF@SEA · **SNF** BAL@ATL · **MNF** BUF@LAR.

### Working nine

| Slot | Player | Wk | ROS | Delta | PPR proj | Window |
| --- | --- | --- | --- | --- | --- | --- |
| SFLX | Tyson Bagent (CHI) | QB22 | QB38 | **+16** | 15.27 | 1:00 @ GB |
| WR | DK Metcalf (PIT) | WR18 | WR38 | **+20** | 12.73 | 1:00 vs IND |
| WR | Carnell Tate (TEN) | WR21 | WR39 | **+18** | 11.95 | 1:00 vs HOU |
| RB | Ollie Gordon II (MIA) | RB29 | RB44 | +15 | 10.39 | 1:00 vs CIN |
| TE | Mike Gesicki (CIN) | TE12 | TE25 | +13 | 7.92 | 1:00 @ MIA |
| DST | NY Jets | DST14 | DST26 | +12 | 7.25 | 1:00 vs CLE |
| QB | Jacoby Brissett (ARI) | QB7 | QB25 | **+18** | 18.13 | 4:25 vs DET |
| RB | Emanuel Wilson (SEA) | RB17 | RB53 | **+36** | 12.13 | 4:25 vs SF |
| FLEX | held: Shakir / Higbee / Kyren Williams / punt | | | | 7-18 | **MNF** |

Eight project 95.77 before the FLEX. Nine teams, and the only shared game is Gordon vs
Gesicki, which puts them on opposite sides. Brissett is the only spend with any residual
(QB25 ROS, at the edge of the cliff). He is in the QB13-28 band the doctrine says to spend
early, and his +18 is the largest QB delta on the board.

### Why these, and the dependencies to re-grade

- **Bagent**: Caleb Williams is OUT (hamstring, 4.2%). Ben Johnson named Bagent the
  starter. The role is settled, but the game now locks at 1:00, not 4:25.
- **E. Wilson**: Price is on IR and Charbonnet is OUT (limited Wednesday, "not expected
  to return this week"). Wilson had 21 carries plus 3 catches in week 4 as the clear
  workhorse. This is role-by-absence, and Charbonnet is the one to re-grade.
- **Gordon**: Achane is on IR (weeks 3-5) and Gordon is splitting with Jaylen Wright.
  The fallback that beat Kamara.
- **Gesicki**: Chase is in concussion protocol (DNP, 20.9%) and Higgins has a groin
  injury (DNP, 68.6%). Gesicki is a position in their absence, so read both
  inactives at 11:30. He has 15 targets in 4 games (the Gadsden check). That is light,
  and the bet is that it rises with Chase out.
- **MNF FLEX**: decide off the live line × 1.25. Shakir (WR36/WR47, 10.02) by default.
  Higbee (TE18/TE34, Ferguson on IR) is the cheap alternative. Kyren Williams (18.15,
  RB10 ROS, a bank piece) only if the line demands it. Punt a rostered deep BUF/LAR
  backup if the line is far clear.

### Not taking, and why

- **Kamara**: back, DNP Wednesday, 51.5% to play, at 1:00. Gordon is better on points
  and delta and carries no flag, so there is nothing to wait for.
- **Dallas DST (+21)**: the biggest DST delta, but it locks on TNF and projects 6.12,
  below the Jets' 7.25. Cincinnati (+12, 7.30) was skipped because it plays against
  Gordon.
- **Huntley (QB28/QB40, +12, SNF)**: Lamar is at 5%. He is the SFLX alternative if an
  SNF lever matters more than the 1.8 points.
- **Jalon Daniels**: TNF, an unranked-ROS rookie (see "Things we got wrong").
- **Aaron Jones (+14, 15.28) / Warren (+11, 15.81)**: the best RB points, but RB26 and
  RB19 ROS sit inside the usable pool. Swap one in for Gordon only if the plan needs more
  margin up front.
- **Negative deltas on the shelf**: Egbuka, Pickens, Bucky Irving, Montgomery, Pitts,
  Willis, Penix, plus all the delta-0 elite units (MIN, DEN DST).

### Late-heavy variant (owner unavailable Sunday afternoon)

If the 4:15 swap window can't be staffed, 4:05/4:25 players are morning commits too. So
move the open decisions to SNF and MNF, where the information is better anyway:

| Slot | Swap | Wk / ROS | Proj | Window |
| --- | --- | --- | --- | --- |
| SFLX | Bagent → **Tyler Huntley (BAL)** | QB28 / QB40 | 13.47 | SNF @ ATL |
| TE | Gesicki → **Tyler Higbee (LAR)** | TE18 / TE34 | 7.05 | MNF vs BUF |

The cost is 2.7 projected points (103.1 against 105.8, with Shakir at FLEX). In exchange,
three slots are decided with near-complete information, and Gesicki's dependency on Chase
is gone. Huntley's role rests on Lamar (ankle, DNP, 5%), and SNF inactives settle that.
If Lamar is somehow active, the fallback is Penix (QB24 / QB23) in the same game.

The SNF pool is thin. The only cheap burns are Huntley, Penix, Andrews (TE14 / TE15, a
real residual, and a QB-TE stack with Huntley) and ATL DST (DST18 / DST27, but it is
strongly negatively correlated with Huntley). Henry (17.17, RB9 ROS) and London (17.61,
WR8 ROS) are bank pieces, so treat them as reinforcement only if the line demands it.

### Friday update

The owner set the original nine (Bagent SFLX at 1:00, Shakir at the MNF FLEX). The app
projects them at 103.4. Boards re-pulled:

| Player | Thu wk | Fri wk | Read |
| --- | --- | --- | --- |
| Brissett | QB7 | QB6 | Up |
| Bagent | QB22 | QB20 | Up; Caleb Williams at 0% |
| Gordon | RB29 | RB27 | **Jaylen Wright (foot) Q, limited**: positive role-by-absence |
| E. Wilson | RB17 | RB19 | Charbonnet limited twice, 25.5%, still listed OUT |
| Shakir | WR36 | WR31 | Up |
| Gesicki | TE12 | TE12 | **Chase 21% → 80%** (limited Thu, in uniform Fri) |
| Metcalf / Tate | WR18 / WR21 | same | Tate: feed shows Q (back), 84.6%; Wyatt reports him cleared |

Lamar is officially OUT, so Huntley is confirmed for SNF.

**Gesicki is the one weak link.** His thesis was Chase's absence, and that is now likely
to reverse while his own line stays clean. The market has not moved him, and he still
sits eight spots above Higbee, so he holds for now. If Chase clears protocol Saturday and
Gesicki slides to ~TE15 or below, swap him for Higbee at MNF.

### Saturday update: the Bagent dependency reopened

**Caleb Williams went from OUT (0%) to Questionable on the final report.** He practiced
DNP, DNP, then Limited, and is now at 17.8%. The coach had named Bagent the starter on
Tuesday, and the injury feed showed Williams OUT through Friday. Bagent's own line never
moved, and the market still has him at QB19. This is the role-by-absence trap again, and
it arrived *after* the role looked settled.

**Lesson: an early-week OUT is not a final designation.** Only the final Friday report
(and Sunday inactives) closes a dependency. Treat a teammate listed OUT on Tuesday as
provisional until the final report posts.

The fallback is Huntley: Lamar is officially OUT and Huntley is confirmed as the starter.
He is QB27, 13.5 projected, nil residual, and plays SNF. Bagent's expected value is
roughly 0.82 × 15.3 ≈ 12.5, before even counting the double loss of a scratch. So the
call is **SFLX: Bagent → Huntley**. The only reason to keep Bagent is if the owner can read
the Bears inactives at ~11:30 and swap before 1:00, since Huntley stays available all day.

Other moves:

- **Tate**: Questionable (back), Limited Thu and Fri, 90.9%. The earlier "off the report"
  item was wrong. The fallbacks are as good and unflagged: **Jameson Williams** (WR22,
  4:25, no report) or **Mike Evans** (WR23, 4:25, off the report). So keep Tate only if
  the inactives can be read; otherwise swap to Jameson Williams.
- **Gesicki**: Chase was Full Friday (83%, still in protocol) and Higgins was Full Friday
  (96.8%). The thesis is mostly gone, but the market still holds him at TE12, with Higbee
  at TE21, so he stays.
- **E. Wilson**: Charbonnet is formally OUT (0%), with Week 7 more likely. Clean.
- **Gordon**: Wright Questionable, Limited Thu and Fri, 63%. Small upside for Gordon.

### Sunday morning

- **Caleb Williams: OUT** (final). Bagent's dependency is closed again, so Bagent (QB19)
  is back ahead of Huntley (QB27). Either is clean.
- **Tate: active.** Keep him.
- **Chase cleared protocol; Higgins will play (Schefter).** Gesicki slid TE12 → TE15. That
  met the swap trigger set on Friday, but **Higbee slid too, TE21 → TE24** (no practice
  Saturday, then off the report). The gap is unchanged, so the trigger was the wrong
  test. The Friday note compared Gesicki to a fixed rank instead of to the live
  fallback. Every cheap TE between them carries residual or rates worse: Schultz TE16
  (TE19 ROS), Henry TE17 (TE20 ROS). **Gesicki stays** (TE15 / TE25 ROS, +10, still the
  best nil-residual TE on the board).

**Lesson: a swap trigger has to be relative.** "Swap if X falls below rank N" silently
assumes the fallback holds still. Re-rank both ends before acting.

### Checks before committing anyone

1. Friday practice: Metcalf, Tate, Gesicki, Gordon. Then Chase/Higgins (Gesicki) and
   Charbonnet (Wilson).
2. Re-pull the boards Saturday. Thursday deltas are not valid on Sunday.
3. Inactives at ~11:30 Sunday for the 1:00 core.

## Week 5 result (2026)

**Survived.** Scored **120.62** against a final cut line of **101.16**, a margin of
+19.46. Finished the Sunday-night checkpoint at rank 277 of 611, with the cut at 520.
Nine burned, 45 on the season (QB 9, RB 12, WR 14, TE 5, DST 5), all recorded in
`data/used_players.json`.

| Slot | Player | Pts | Proj (FP PPR, Thu) | Window |
| --- | --- | --- | --- | --- |
| QB | Jacoby Brissett (ARI) | **25.28** | 18.13 | 4:25 |
| SFLX | Tyler Huntley (BAL) | **24.04** | 13.47 | SNF |
| DST | NY Jets | **18.00** | 7.25 | 1:00 |
| RB | Ollie Gordon II (MIA) | 14.80 | 10.39 | 1:00 |
| RB | Emanuel Wilson (SEA) | 13.20 | 12.13 | 4:25 |
| FLEX | Khalil Shakir (BUF) | 11.00 | 10.02 | MNF |
| TE | Mike Gesicki (CIN) | 7.40 | 7.92 | 1:00 |
| WR | DK Metcalf (PIT) | 5.30 | 12.73 | 1:00 |
| WR | Carnell Tate (TEN) | 1.60 | 11.95 | 1:00 |

### What decided the week

- **The two QB slots scored 49.32, 41% of the total.** Both were cheap burns: Brissett
  at QB25 ROS and Huntley at QB40. The QB-floor argument from week 3 keeps paying, and
  here it also produced the ceiling.
- **The late windows outscored the early core.** The 1:00 slots produced 47.10; Brissett,
  Wilson, Huntley and Shakir produced 73.52. That is the third straight week the back of
  the ladder carried the lineup.
- **The Bagent → Huntley swap was a role-by-absence call** (Caleb Williams moved OUT →
  Questionable on Saturday). Williams was ruled out Sunday, so Bagent would have started.
  The swap still produced 24.04 from the SNF slot and gave a later checkpoint.
- **The Jets DST scored 18** (8 sacks, 2 fumble recoveries) as a +12-delta matchup buy, the
  biggest overperformance in the lineup.
- **Both WRs busted.** Tate (1.60) was questionable with a back injury, limited in practice,
  in a 3-26 blowout. Metcalf scored 5.30. The newsletter's usage case for Tate (25%+ target
  share three weeks running) was real and still returned nothing. One game is one game.

### The Monday punt that wasn't needed, and the bound that was wrong

At 109.62 with only the FLEX left, the pre-MNF line was 78.82 and the rank was 277 of 611
(cut at 520). The FLEX was filled with Shakir anyway, for comfort; he scored 11.0.

- **The rank test was right.** Without Shakir the week finishes 109.62 against 101.16:
  alive by 8.46.
- **The ratio-based worst case was wrong.** It used the largest past ratio (1.256 → 99.0),
  and the line beat it by 2.2. The ratio is trending, not bounded, so take the next point
  on the trend as the worst case (see the cut-line log).
- So the honest pre-Monday read was "safe by ~5-10," not "safe by 10+." Still a correct
  call to punt, but by less than it looked.

### Unburned and still available

Bagent, Penix, Kamara, Rice, Harvey, Downs, Jameson Williams, Geno Smith and Cousins
were placed at some point and never burned. Ty Johnson (BUF RB2, Cook's backup) and
Kyren Williams (held for a Monday emergency) were also left on the shelf.

### Week 6

Week 6 cuts 16.0% of 520 (83 reaped, 437 survive). The final line rose 13.12 this week
against +7-8 in the two weeks before. Plan against a line above 105 and a pre-MNF ratio
of ~1.30. Nine real starters, Monday slot held.

## Week 6 board (2026) — Thursday pull, provisional

Cut 16.0% of 520 (83 reaped, 437 survive). Weekly increases in the final line were +7.44,
+8.40 and +13.12. The next step on that trend puts the line around **114-118**. Plan
against 115, and use a pre-MNF ratio of 1.30 or more. That means **nine real starters**,
with the late slots used to reinforce rather than to punt. All boards are PPR, pulled
Thursday morning before TNF. The burned list is unchanged at 45.

**Windows (ET).** Byes: CIN, DET, MIA, MIN. **TNF** SEA@DEN · **London 9:30** HOU@JAC ·
**1:00** BAL@CLE, CHI@ATL, NYJ@NE, CAR@PHI, NO@NYG, PIT@TB, IND@TEN · **4:05** ARI@LAR ·
**4:25** LAC/KC, BUF@LV · **SNF** DAL@GB · **MNF** WAS@SF. Schedule sites are blocked
by the proxy, so these were pieced together from search snippets and the FantasyPros SOS
matchups. IND@TEN's window and the LAC/KC home side are unconfirmed. Check them in the
app.

### Working nine

| Slot | Player | Wk | ROS | Delta | PPR proj | Window |
| --- | --- | --- | --- | --- | --- | --- |
| QB | Daniel Jones (IND) | QB20 | QB29 | +9 | 16.26 | 1:00 @ TEN |
| RB | Rhamondre Stevenson (NE) | RB11 | RB22 | +11 | 16.66 | 1:00 vs NYJ |
| WR | Jalen Coker (CAR) | WR17 | WR26 | +9 | 12.65 | 1:00 @ PHI |
| TE | Pat Freiermuth (PIT) | TE13 | TE25 | +12 | 9.96 | 1:00 @ TB |
| DST | Baltimore | DST4 | DST11 | +7 | 7.92 | 1:00 @ CLE |
| SFLX | Kirk Cousins (LV) | QB14 | QB27 | **+13** | 17.16 | **4:25** vs BUF |
| RB | MarShawn Lloyd (GB) | RB21 | RB41 | **+20** | 11.38 | **SNF** vs DAL |
| WR | Mike Evans (SF) | WR10 | WR20 | +10 | 16.94 | **MNF** vs WAS |
| FLEX | **held** — default Matthew Golden (GB) | WR15 | WR22 | +7 | 14.60 | **SNF** vs DAL |

Projected total: **129.47**, about 1.13x a 115 line. The 1:00 core is five slots at 63.5,
and there are four late levers (the doctrine's ceiling). Golden and Lloyd are both Packers, a
mild same-team correlation. Swap Pickens in from the other side of the game at SNF to
break it. Stevenson (RB22 ROS) is the only spend that leaves real
residual. He gets the slot because he is the only RB on the board that clears 14 points
without being a bank piece, and Henderson's injury makes him the workhorse (see below).

### Owner revision: hold the FLEX

The first draft committed Burden (CHI, 12.07) to the FLEX at 1:00. That left only two
real pivots, since a 4:25 reading is the weakest checkpoint. Holding the FLEX costs
nothing: Golden projects 2.5 points higher. FLEX also takes any position, so the slot
stays live through every window:

| Window | Options |
| --- | --- |
| 4:05 | Kyren Williams (20.0, bank), Higbee (7.4) |
| 4:25 | Worthy (10.1) |
| SNF | **Golden (14.6)**, Pickens (14.4, WR16 ROS), Javonte (15.5, bank), C. Watson (18.0) |
| MNF | McLaurin (11.9), Kittle (15.3, bank), CMC (20.2, bank) |

Considered and skipped: moving TE from Freiermuth to Okonkwo (MNF, 7.24, with Kittle as
the upgrade). It costs 2.7 projected points, puts three slots in one game, and Kittle
would stack with Evans.

### Saturday update

All nine picks hold. Two of them now have flags, and both get settled before their
kickoffs:

| Player | Thu | Sat | Read |
| --- | --- | --- | --- |
| Evans | WR10, clean | WR9, **Q (ribs + new Achilles), DNP Thu/Fri, 64%** | MNF, so the status settles before his kickoff. If he is out, play McLaurin (WR23) in the MNF slot. |
| Stevenson | RB11 | RB10 | **Henderson: Q, limited all three days, 48%.** Read NE inactives at 11:30. If Henderson is active, swap to Swift (RB11). |
| Cousins / Jones | QB14 / QB20 | QB13 / QB18 | Both moved up |
| Coker / Golden / Lloyd | WR17 / WR15 / RB21 | WR16 / WR15 / RB19 | Coker and Lloyd moved up, Golden held |
| Freiermuth, BAL DST | TE13, DST4 | same | |

Josh Jacobs comes off the Commissioner Exempt list Monday and is eligible in week 7.
That gives Lloyd a shelf life of one week, which makes this the week to spend him.

### Sunday checkpoint: 1:00 games at halftime

Stevenson played the RB slot. Swift was not used and stays unburned.

**48.52 against a live line of 22.56 (2.15x).** No reading has been taken this early
before. Every earlier "post-1pm" reading was taken at the end of the 1:00 games, and those
still multiplied 2.8-3.3x to reach the final line. A halftime reading needs an even bigger
multiplier than that, so 22.56 says nothing beyond "the line is still forming." Keep
planning against 115. Week 2 looked 2x clear at this point and was behind by 4pm.
No late slot gets punted on this reading. The next decision is Cousins at ~4:20.

**Post-1pm: 62.9 against 30.9 (2.04x).** The week-5 post-1pm reading was 36.04, so this
line is running *lower* than last week's at the same point. Past final / post-1pm ratios
were 3.26x (week 2) and 2.81x (week 5), which put the final line around **87-101**, or
~105-108 at 3.4-3.5x if the ratio keeps rising. The five-man core produced 62.9 against
63.5 projected. The remaining slots project about 58 (Cousins 17.2, Lloyd 11.5, Golden
14.6, Evans/McLaurin 12-17), for **~120**. **Cousins plays.** Punting him leaves ~103
against a possible ~105, and no late slot is punted before MNF kickoff in any case.

**Post-4pm, pre-SNF: 76.42 against 56.58.** Cousins scored 13.52. Past post-4pm ratios
were 1.44, 1.69 and 1.48. Those put the final line at **81-96**, or ~100 at 1.75x. Lloyd
(11.5), Golden (14.6) and Evans/McLaurin (12-17) project about 40 more, for **~116**.
Punting both SNF slots would leave ~90 against a line that could reach 100, so **both
SNF slots play the defaults**. A ~16-point projected cushion does not justify spending
bank pieces (Javonte, C. Watson). Golden is kept over Pickens despite the GB pairing:
the projections are equal, and Golden's WR22 ROS is cheaper than Pickens's WR16. Evans
is up to 71% (game-time decision Monday).

**Correction from the app at 7:55pm:** Burden was committed at WR at 1:00 (17.5), and
Evans sits in the FLEX. The held-FLEX revision was not used, so Golden is not in the
lineup and only **two slots remain**: Lloyd (RB, SNF) and the FLEX (MNF). Final scores
so far: Jones 13.76, Stevenson 3.6, Coker 15.7, Burden 17.5, Freiermuth 3.1, Cousins
18.52, BAL 10. That totals **82.18**. Lloyd (10.4) and Evans (15.4) project ~108,
against a final line of ~81-99. **Lloyd plays**: his role expires when Jacobs returns,
and Javonte (+5 projected) is a bank piece. The **MNF FLEX is the reinforcement lever**:
Evans if active, McLaurin if not, and CMC (20.2) only if the MNF-kickoff line × 1.30
demands it.

**Pre-MNF: 83.18 against 74.44.** Lloyd scored 1.0. The pre-MNF ratio has run 1.153,
1.181, 1.256 and 1.283, so the next point on the trend is ~1.31-1.35. That puts the
final line at **~97-100**, which leaves ~14-17 needed from one MNF slot. Evans (Q,
ribs + Achilles, DNP all week, 15.4) lands right on the line and carries mid-game
aggravation risk. McLaurin (11.9) falls short. **Call: CMC (RB3 weekly / RB5 ROS, +2,
20.2).** He has the highest floor in the game as an 18-touch workhorse who scores most
weeks, he is a positive delta, and this is the Monday slot the bank exists for. Week 2
was decided on exactly this kind of slot.

**Rank test: 391 of 520, cut at 438.** That is 47 places of cushion and 8.74 points over
the live line. The 129 teams below have historically held MNF slots at close to 100%
(week 3 hand check). The Monday move has grown 9.6 → 12.2 → 17.9 → 22.3, so expect
~25. Both tests say the same thing: **CMC**, the highest-floor option available.

**Live-slot hand check (owner, pre-MNF):** teams just above and just below the cut mostly
hold **two** unplayed MNF slots, and some hold **three**. TE is the most common open slot,
almost certainly Kittle. That is more MNF exposure than any earlier week. Two slots at
~13 each lift a 74-point team to ~100; three slots lift it past 110. We hold one slot.
CMC is the highest-projected non-QB in the game and the only lever left, so the call
stands. The finish will be close.

**Lesson for week 7+: the field has learned the ladder, so match its late depth.** By
week 6, survivors near the cut keep 2-3 slots open for MNF. A lineup that reaches Monday
with one slot can reinforce at most one player's worth, while the teams around it
reinforce two or three. Keep at least two slots open for MNF (or SNF + MNF) unless the
pre-MNF rank cushion is large, and decide early-week who those players would be.

### Why these, and the dependencies to re-grade

- **Cousins**: +13, and QB27 ROS is right at the cliff. He has been placed and swapped out
  twice without being burned. He threw 365 yards in week 4 and 243 in week 5.
- **Jones vs Watson**: Watson is QB18 / QB31 (+13, 15.17), which is cheaper on ROS. He
  took 8 sacks and fumbled 4 times last week, and he faces the BAL DST this lineup uses.
  Jones gets the slot on 1.1 more projected points and a TEN defense ranked DST22. If
  BAL DST is dropped, Watson becomes the better QB.
- **Stevenson is a position in TreVeyon Henderson's absence.** Henderson has a high-ankle
  sprain that was reported as "multiple weeks", but he **practiced limited on
  Wednesday** (46.8%). This is the week-5 Caleb Williams pattern. Re-grade on Friday's
  final report. If Henderson is active, the fallback is Swift (RB10 / RB14, 13.90) or
  Kamara (Q back, 75%).
- **Lloyd** is the nominal RB1 but sits in a three-way committee with Kaleb Johnson.
  He has had fewer than 40 rushing yards in every game, so his value is touchdown
  equity. He is SNF, so his slot is a free look. If the line reads high on Sunday night,
  the RB slot can go to Javonte Williams (15.51, RB9 ROS, a bank piece) in the same game.
- **Evans** caught 7 of 10 targets for 113 yards in week 5 and is off the injury report.
  He is the MNF default. The reinforcement option there is CMC (20.24, a bank piece),
  used only if the live line × 1.30 demands it.
- **Coker** is back from a quad injury and practiced full Wednesday. Burden (WR20 / WR28,
  12.07) is the 1:00 fallback if the owner can't be present Sunday evening.

### Not taking, and why

- **Christian Watson (WR4 / WR15, +11, 18.01, SNF)**: the best points on the WR board,
  but WR15 ROS is the edge of the hoard band, and he would pair with Lloyd in the same
  GB offense. He is the SNF upgrade if the line demands it. Golden
  (WR15 / WR22) has the same pairing problem.
- **Denzel Boston (+16)**: Q (foot), limited, 90.7%. Coker projects higher and is
  clean, so there is nothing to wait for.
- **Higbee (TE15 / TE31, +16)**: the best TE delta, but he projects 7.42 against
  Freiermuth's 9.96. He is the 4:05 fallback if Freiermuth draws a flag.
- **NYG DST (+15)**: the biggest DST delta, but it projects 5.93 against BAL's 7.92. KC
  (+7, 7.50, 4:25) is the alternative.
- **Jalon Daniels (QB22 / QB40, +18)**: Mayfield is out again, but Daniels is a UDFA
  rookie (QB40 ROS) facing the PIT DST (DST2). See "Things we got wrong".
- **Dameon Pierce**: Saquon is at 11%, but Pierce ran 11 times for 14 yards last week and
  projects 8.26.
- **Jeanty (RB12 / RB14, -2, 16.15, 4:25)**: there were rumors the Raiders would sit him
  to heal his foot. Kubiak answered "he's playing," and Jeanty practiced full Wednesday
  (news of Oct 14-15). ROS RB14 has not moved, so the market is not pricing a shutdown.
  He is a negative delta inside the usable RB pool, and he plays for the same team as
  Cousins. Bank him. The only case for spending him is the Stevenson fallback if
  Henderson is active, and Swift does that job for 1.7 fewer points with no stack.
- **Huntley**: already burned, and Lamar is Q (DNP, 16.5%).
- **TNF (SEA@DEN)**: avoid. JSN, Waddle, Nix, Darnold and the DEN DST are all negative
  deltas or bank pieces anyway.
- **Bank pieces on the shelf**: Kyren, CMC, Javonte, Nacua, Kittle, Jayden Daniels (QB15
  ROS), Love (QB13 ROS), Likely, the top-10 QBs and RBs, and the SEA and HOU DSTs.

### Checks before committing anyone

1. Friday final report: **Henderson** (Stevenson), plus Coker, Freiermuth and Jones's own
   lines.
2. Confirm IND@TEN is a 1:00 kickoff and which side is home in LAC/KC.
3. Re-pull all boards on Saturday. Thursday deltas are not valid on Sunday.
4. Read inactives at ~11:30 Sunday for the five-man 1:00 core.
5. Read the 4:25 / SNF / MNF decisions against the live line × the checkpoint ratios
   (post-4pm ~1.5x, pre-MNF ~1.30x). Punt nothing on a pre-MNF line.

## Week 6 result (2026)

**Survived.** Scored **113.88** against a final cut line of **93.30**, a margin of +20.58.
Pre-MNF rank was 391 of 520, with the cut at 438. Nine burned, 54 on the season (QB 11,
RB 15, WR 16, TE 6, DST 6), all recorded in `data/used_players.json`.

| Slot | Player | Pts | Proj (FP PPR) | Window |
| --- | --- | --- | --- | --- |
| FLEX | Christian McCaffrey (SF) | **30.70** | 20.2 | MNF |
| SFLX | Kirk Cousins (LV) | 18.52 | 17.2 | 4:25 |
| WR | Luther Burden III (CHI) | 17.50 | 12.1 | 1:00 |
| WR | Jalen Coker (CAR) | 15.70 | 12.7 | 1:00 |
| QB | Daniel Jones (IND) | 13.76 | 16.3 | 1:00 |
| DST | Baltimore | 10.00 | 7.9 | 1:00 |
| RB | Rhamondre Stevenson (NE) | 3.60 | 16.7 | 1:00 |
| TE | Pat Freiermuth (PIT) | 3.10 | 10.0 | 1:00 |
| RB | MarShawn Lloyd (GB) | 1.00 | 11.4 | SNF |

### What decided the week

- **The Monday slot was the week.** Without CMC the lineup finishes 83.18 against 93.30:
  **cut by 10.12.** Evans (Q, DNP all week) was the default for that slot. CMC was
  chosen on three readings taken at MNF kickoff: the ratio trend, a thin rank cushion
  (47 places), and the owner's hand check showing teams around the cut holding 2-3 MNF
  slots. He scored 30.70 (64 rush yards, 9 catches for 53, 2 TDs). This was the week 2
  lesson again, with a bank piece spent at the moment it mattered.
- **The two role-by-absence RBs combined for 4.6 points against 28 projected.** Stevenson
  managed 14 carries for 36 yards with Henderson's status unresolved. Lloyd managed 8
  carries for 10 yards in a three-way committee. Both were cheap burns with weak floors,
  as the board warned. Committee backs floor at 0-2, and the format punishes that.
- **The cheap WRs carried the early window.** Burden (8/8, 95) and Coker (6/13, 97) beat
  their projections by 8.4 combined.
- **The pre-MNF ratio broke trend: 1.253x** after 1.283x, on a +18.86 move. The line came
  in lower than every estimate (97-100), and the whole week ran ~17% below week 5 at
  every checkpoint. Lesson: the ratio is noisy at n=5. Plan against ~1.30 and expect
  ±0.03.

### What went wrong in the process

- **The held-FLEX revision was not executed.** Burden went in at 1:00, which left two
  late slots instead of four. The pivot available on Sunday night was a single RB slot.
  Make the plan executable from the app: name the exact player per slot and the window
  in which to fill it.
- **One MNF slot against a field holding 2-3** (see the hand check above). It worked
  only because the one slot could take a bank RB.

### Unburned and still available

Swift, Golden, Pickens, Javonte, Kittle, Evans, McLaurin, Jeanty and Watson were all
considered and left on the shelf.

### Week 7

Week 7 cuts 17.4% of 437 (76 reaped, 361 survive). Final lines: 101.16 then 93.30, so
the climb has stalled for now. Plan against ~100-105, nine real starters, and **at least
two slots held for SNF/MNF**.

## Week 7 board (2026) — Wednesday pull, provisional

Cut 17.4% of 437 (76 reaped, 361 survive). Plan against ~100-105 with a pre-MNF ratio of
~1.30 (±0.03). Nine real starters, **two slots held for MNF** per the week 6 lesson. All
boards PPR, pulled Wednesday before any practice reports. Burned list unchanged at 54.

**Windows (ET).** Byes: BUF, JAC, LAC, WAS. **TNF** NE@CHI · **Paris 9:30** PIT@NO ·
**1:00** SF@ATL, TB@CAR, CIN@BAL, NYG@HOU, IND@MIN, CLE@TEN, MIA@NYJ · **4:05** DEN@ARI ·
**4:25** LAR@LV, GB@DET · **SNF** KC@SEA · **MNF** DAL@PHI. (FantasyPros schedule page,
confirmed against ESPN/CBS listings via search.)

### Working nine — exact player per slot, and when to set it

| Slot | Player | Wk | ROS | Delta | PPR proj | Window | Set it |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WR | Germie Bernard (PIT) | WR23 | WR35 | +12 | 12.07 | Paris 9:30 @ NO | Sat night |
| QB | Deshaun Watson (CLE) | QB17 | QB29 | **+12** | 15.01 | 1:00 @ TEN | Sun 12:55 |
| RB | Woody Marks (HOU) | RB20 | RB27 | +7 | 10.87 | 1:00 vs NYG | Sun 12:55 |
| WR | Emeka Egbuka (TB) | WR27 | WR31 | +4 | 12.30 | 1:00 @ CAR | Sun 12:55 |
| DST | Tennessee | DST11 | DST29 | **+18** | 7.63 | 1:00 vs CLE | Sun 12:55 |
| RB | J.K. Dobbins (DEN) | RB24 | RB37 | **+13** | 11.68 | 4:05 @ ARI | Sun 4:00 |
| TE | Tyler Higbee (LAR) | TE11 | TE33 | **+22** | 8.83 | 4:25 @ LV | Sun 4:20 |
| SFLX | Tanner McKee (PHI) | QB19 | QB30 | +11 | 14.54 | **MNF** vs DAL | Mon 8:10 |
| FLEX | **held** — see MNF menu | | | | 13-16 | **MNF** | Mon 8:10 |

Projected ~107.6 with Pickens at FLEX (~109 with DeVonta Smith). The early core (Paris +
1:00) is five slots at 57.9. Nine teams. The only shared game is Watson against the TEN
DST, which is the QB-vs-opposing-DST hedge the correlation section endorses. Every spend is
outside its usable pool (WR35, QB29, RB27, WR31, DST29, RB37, TE33, QB30). Nothing from
the bank.

**MNF FLEX menu (decide off the MNF-kickoff line × ~1.30 and the rank test):**

| Option | Wk / ROS | Proj | Note |
| --- | --- | --- | --- |
| George Pickens (DAL) | WR16 / WR17 | 13.3 | Default. Opposite side from McKee, so no same-team stack. |
| DeVonta Smith (PHI) | WR15 / WR18 | 14.7 | 35 targets in his last three games, but stacks with McKee. |
| Dameon Pierce (PHI) | RB19 / unranked | 6.3* | Only if Saquon (hamstring) is out again. *Projection is blended with Saquon playing; he had 16 touches as the lead back in week 6. Free look: MNF. |
| Dallas Goedert (PHI) | TE8 / TE12 | 10.7 | 17 targets in two games. Real TE residual. |
| Javonte Williams (DAL) | RB9 / RB9 | 15.8 | Bank piece. The CMC slot: only if the line demands it. |

### Why these, and the dependencies to re-grade

- **McKee is the Penix archetype, not the Bagent one.** Hurts is out for the season (blood
  clots in the lungs, Oct 19). McKee starts with nobody coming back for the job, sits at
  QB30 ROS, and plays MNF. Cole Payton is the only threat, and only "towards the end of the
  year". Role risk ~nil.
- **Watson**: QB29 ROS, the biggest QB delta on the board. Low ceiling (164 scoreless yards
  in week 6), but the QB floor is the point of the slot. Swap for Geno Smith (QB21 / QB25,
  16.22, 1:00 vs MIA) if dropping the TEN DST hedge.
- **Marks is role-by-absence on Montgomery** (groin, week-to-week, reported as likely back
  after the week 8 bye). Re-grade on Friday's report. Jawhar Jordan stole the TD last week.
  Fallback: Bucky Irving (RB12 / RB15, 14.97), which costs real RB residual.
- **Dobbins** is DEN's workhorse (17 and 18 carries the last two weeks) in the best QB/RB
  matchup tier (DEN qb_stars rank 1). He is inefficient, so TD-dependent. Harvey is the
  same backfield; do not pair them.
- **Bernard is role-by-absence** on Pittman and Roman Wilson, both on IR. 11 of 12 targets
  last week. Paris is the earliest kickoff, so he cannot be held; set him Saturday night.
- **Egbuka**: 16 targets last week. Mayfield (thumb) threw well Wednesday, and a decision
  comes Friday. Either answer is fine for Egbuka, and Mayfield back is an upgrade.
- **Higbee is role-by-absence** on Terrance Ferguson (IR, not expected to be activated
  next week). TE33 ROS, and the LAR TE matchup rates top-3. He went 4-22 last week, but
  he has 18-212-1 over the three weeks before.
- **TEN DST**: +18, nil residual, facing a CLE offense the matchup tool rates near the
  bottom. Judkins (ankle) is expected back, which slightly raises CLE's floor.

### Not taking, and why

- **TNF (NE@CHI)**: Swift (RB10 / RB13) and the rest. Avoid.
- **Aaron Jones (RB16 / RB23, +7)**: left week 5 with a knee injury, then had the bye.
  Jordan Mason comes off IR this week, which makes it a committee. Check Friday's report;
  Marks has no flag.
- **Shough (QB13 / QB16)**: Paris. A QB16 ROS residual, and it can't be held.
- **Stroud / Murray / Young (+6 / +6 / +3)**: better points, but ROS QB13-17, at the edge
  of what is left of the QB pool. Burned so far: 11 QBs. About 20 QB starts remain in weeks
  8-17 against ~26 usable QBs.
- **Christian Watson / Golden (4:25 vs DET)**: WR12 / WR16 ROS, at the hoard edge, and the
  window is the weak 4:25 read. Golden is the 4:25 reinforcement if Sunday reads high.
- **Keenan Allen (+21) / Tre Tucker (+19)**: real deltas, but 9-10 projected. Below the
  ~11/slot the line requires.
- **Kelce (SNF, TE7 / TE9)**: the SNF reinforcement for TE if Higbee's slot is still
  open; it costs a bank-ish TE.
- **Rice** (hamstring, DNP Wednesday) and **Evans** (Achilles soreness, left MNF): flagged.
- **Bank pieces on the shelf**: Kyren, Henry, Javonte, JT, Gibbs, Bijan, Nacua, JSN,
  Kittle, Likely, Kraft, Prescott, Mahomes, Love, and the SEA, MIN and HOU DSTs.

### Checks before committing anyone

1. Friday final report: **Montgomery** (Marks), **Saquon** (Pierce), Aaron Jones,
   Mayfield, and Bernard/Egbuka/Higbee/Dobbins's own lines.
2. Re-pull all boards Saturday. Wednesday deltas are not valid on Sunday.
3. Bernard locks at 9:30 Paris: read PIT inactives ~8:00 or set him Saturday.
4. Inactives at ~11:30 for the 1:00 core.
5. At MNF kickoff: the rank test plus a hand count of live MNF slots around the line, then
   fill the FLEX. Two MNF slots match the field's depth this time.

### Thursday revision: push chips where the bank is long, not where it is short

The owner's challenge: the Wednesday nine is too weak for week 7. It is right, on two
counts:

1. **This was the thinnest projected cushion of the season.** 108 against ~100-105 is
   1.03-1.08x. Earlier weeks went in at 1.13-1.25x. A 5-point cushion is smaller than one
   bust (week 6's two RBs missed by 23 combined). Four of the nine sat below the ~11.7
   points per slot that a 105 line needs.
2. **The MNF lever is small this week.** DAL@PHI's best reinforcements are Lamb (17.9) and
   Javonte (15.8), against defaults of 13-15. Prescott over McKee and Lamb over the FLEX
   default add only **~6 projected points between them**. Week 6 had CMC at 20.2. So
   "hold and reinforce late" cannot fix a weak early core this week.

But "push the chips in" is a position-by-position question, because the bank is not
evenly deep. **Inventory after week 6, against what weeks 10-17 need:**

| Pos | Elite left (ROS) | Next tier left | Starts needed wk 7-17 | Read |
| --- | --- | --- | --- | --- |
| QB | 12 of top 12 | 11 in QB13-28, +3 below | 22 (16 at quality for wk 10-17) | **Short.** Elite 12 + Young/Stroud/Shough/Murray is exactly 16. |
| RB | 12 of top 15 | 13 in RB16-30 | 22 + FLEX | **Short.** About 25 usable for 22 starts. |
| WR | 19 of top 20 | ~20 in WR21-45, and it refills | ~24 at quality for wk 10-17 | **Long.** The middle is flat and breakouts (Bernard, Golden) keep arriving. |
| TE | 10 of top 10 | — | 8 for wk 10-17 | **Long by 2.** Kelce (37) is also a decaying asset. |

So: **spend top-20 WRs and a surplus TE now, and keep QB and RB cheap.** Murray or
Stroud over Watson is worth +2.6 / +3.8 this week, but it takes one of exactly 16
quality QBs away from weeks 10-13.

**Revised nine (proposed):**

| Slot | Player | Wk / ROS | Delta | Proj | Window | Change |
| --- | --- | --- | --- | --- | --- | --- |
| QB | Deshaun Watson (CLE) | QB17 / QB29 | +12 | 15.01 | 1:00 | — |
| RB | Woody Marks (HOU) | RB20 / RB27 | +7 | 10.87 | 1:00 | — |
| WR | **Garrett Wilson (NYJ)** | WR14 / WR15 | +1 | 15.81 | 1:00 vs MIA | for Egbuka (+3.5) |
| DST | Tennessee | DST11 / DST29 | +18 | 7.63 | 1:00 | — |
| RB | J.K. Dobbins (DEN) | RB24 / RB37 | +13 | 11.68 | 4:05 | — |
| WR | **Christian Watson (GB)** | WR6 / WR12 | +6 | 16.84 | 4:25 @ DET | for Bernard (+4.8) |
| TE | **Travis Kelce (KC)** | TE7 / TE9 | +2 | 11.24 | **SNF** | for Higbee (+2.4); becomes an SNF lever |
| SFLX | Tanner McKee (PHI) | QB19 / QB30 | +11 | 14.54 | MNF | — (Prescott is the reinforcement) |
| FLEX | held: DeVonta Smith default | WR15 / WR18 | +3 | 14.71 | MNF | Lamb / Javonte if the read demands |

**~118 projected (~1.15x)**, up about 10, all of it from WR and TE. Three held levers (SNF
TE, two MNF). Flags, all in late windows, so each settles before its kickoff:
- **C. Watson** (ankle, limited Wednesday, 93%). Fallback: Golden, same game.
- **Kelce** (ankle, limited, 95%; "being managed"). Fallback: Goedert at MNF.

**McKee is not the weak link he looks like.** Week 6 was 26/45, 215 yards, 1 TD, 0 INT =
**12.6**. That is a normal QB-floor game (Watson scored 9.5 the same week). This week PHI
has the third-easiest QB matchup on the slate, and the slot is MNF, so it costs nothing
to hold. If the MNF read is short, it converts to Prescott.

**Owner call: keep Bernard, in the FLEX.** Pittman and Roman Wilson are both on IR, and he
has 17 catches on 21 targets over the last two games. That PPR volume is a floor his
12.07 projection may lag. Putting him in the FLEX keeps both WR upgrades and gives up the
held MNF FLEX. This week that FLEX was worth only ~3 points of reinforcement (Lamb over the
default). Two late levers remain, which meets the week 6 rule: Kelce at SNF and McKee at MNF
(Prescott if short).

| Window | Slots | Proj |
| --- | --- | --- |
| Paris 9:30 | FLEX **Bernard** (set Sat night, or read PIT inactives ~8:00) | 12.07 |
| 1:00 | QB Watson · RB Marks · WR G. Wilson · DST Tennessee | 49.32 |
| 4:05 / 4:25 | RB Dobbins · WR C. Watson (Golden if he sits) | 28.52 |
| SNF | TE Kelce (Goedert at MNF if he sits) | 11.24 |
| MNF | SFLX McKee (Prescott if the read is short) | 14.54 |

**~115.7 projected.** The early core is five slots at 61.4. Alternative if a second MNF
slot is wanted: put Bernard at WR in place of C. Watson and hold the FLEX for MNF (~113.6).

### Thursday cross-check: Ciely (The Athletic) week 7 rankings + projections

His projections file is half-PPR, so add 0.5 × REC to convert:

| Player | FP PPR | Ciely PPR | Ciely's note |
| --- | --- | --- | --- |
| Germie Bernard | 12.07 | 11.55 | Rodgers' top two got 53% and 61% of targets the last two weeks; NO "shouldn't slow his roll". **Endorsed.** |
| Deshaun Watson | 15.01 | 13.90 | CLE may get Judkins and Sampson back. |
| Woody Marks | 10.87 | **14.70** | NYG has allowed a 10+ RB every week. He likes Jawhar Jordan as a boom/bust RB3 too, so there's vulture risk. |
| Garrett Wilson | 15.81 | **16.90** | MIA and NYJ are both bottom-7 in plays per game, which is "some floor risk". He still projects him higher than FP. |
| Tennessee DST | 7.63 | 7.30 | (CLE DST 7.6, HOU 8.5) |
| J.K. Dobbins | 11.68 | 10.50 | — |
| Christian Watson | 16.84 | **17.80** | — |
| Travis Kelce | 11.24 | 11.55 | Tough SEA matchup. If Rice returns, he's a mid-low WR2. (Goedert 11.1, Hockenson 9.6) |
| Tanner McKee | 14.54 | 14.10 | Saquon not ranked: "can't wait without a backup plan for MNF". |

**Total ~118 on Ciely against ~116 on FP.** Two independent sources agree within 2 points,
and no pick drops on either. No changes. The weakest piece on Ciely's numbers is Dobbins
(10.5). The upgrade is Bucky Irving (16.95 Ciely / 14.97 FP), but RB is the short
position, so it stays unspent unless Friday's reports move something.

Considered and rejected: moving the G. Wilson slot to MNF (DeVonta Smith or Pickens) to
dodge the low-volume game. Ciely projects both 3-5 points below Wilson.

### Friday update: nothing moves, one fallback changes

All nine hold. The boards were re-pulled (PPR weekly) and nobody has a designation:

| Player | Wed | Fri | Read |
| --- | --- | --- | --- |
| Bernard | WR23 | **WR21** | Up |
| Marks | RB20 | **RB16** | **Montgomery OUT** (DNP all week). Role confirmed. |
| Dobbins | RB24 | RB22 | Up |
| G. Wilson | WR14 | WR15 | Flat |
| C. Watson | WR6 | WR8 | **Cleared, off the report.** Golden also cleared. |
| Kelce | TE7 | TE8 | No longer on the injury feed. **Rice OUT** (DNP x3), so more targets for Kelce. |
| Watson | QB17 | QB17 | Judkins off the report. Small boost for Watson, small cost to TEN DST. |
| TEN DST | DST11 | **DST9** | Up |
| McKee | QB19 | QB21 | Goedert Q (knee, DNP x2, 28%). Saquon Q but practicing (limited x2, 63%). Roughly a wash. |

**Kelce's fallback is no longer Goedert** (28% to play). New order:
- If Kelce draws a Saturday designation: **Higbee** (TE10, 4:25). He locks before KC's
  inactives, so decide on the final report.
- If he is a surprise Sunday-evening inactive: **AJ Barner** (SEA, TE20, same SNF game).

### Saturday app check

The app has Higbee at TE instead of Kelce, and Bernard and C. Watson in each other's slots
(WR and FLEX). The slot swap is better as entered: the latest-locking player sits in
FLEX, so that slot can still change position until 4:25. App total: 111.3.

**Higbee vs Kelce is a ladder question, not a points question.** With Higbee, nothing is
left after 4:25 except McKee: one late slot, the exact week 6 failure. With Kelce in the
TE slot, the decision moves to 8:15pm Sunday:
- If Sunday reads short, play Kelce (11.2-11.6 projected, and Rice is OUT).
- If Sunday reads well clear, bank Kelce and defer the TE slot to MNF with Jake Ferguson
  (DAL), or take Barner at SNF.

The downgrade costs only ~1.5 points against Higbee, and it creates a second MNF slot.
**Swap Higbee → Kelce before 4:25 Sunday**, or Higbee locks and burns.

New flag for McKee: **DeVonta Smith** is Q (hamstring, DNP x2, 24%), on top of Goedert
(28%). Philadelphia may be down both top targets. Dallas is still the worst EPA pass
defense, and McKee is still the MNF slot. Read PHI's Saturday report; if both are out,
Prescott is the MNF upgrade if the line demands it.

### Sunday morning

- All nine are clean on the final reports. Pittman and Roman Wilson are still on IR, so
  Bernard's role holds.
- **DeVonta Smith OUT.** Goedert is not in the final feed, and the last news (Friday) had
  him missing practice. Saquon is Q but trending in (Limit / Limit / Full, 75%). McKee
  slid QB19 → **QB23**, but he stays in the slot as the MNF placeholder. At MNF kickoff the
  call is McKee vs **Prescott** (QB8), off the live line × ~1.30 and the rank test.
  Do not move SFLX to an earlier QB: with Higbee at TE, that would leave zero slots after
  4:25.
- TE is still Higbee in the app. The Kelce recommendation stands, and the deadline is
  4:25.

### Sunday ~3:55: behind at the 1:00 checkpoint, the ladder reinforces

**33.52 against a live line of 37.1**, with the 1:00 games in Q4. Watson 16.22, Bernard
5.7, Marks 5, G. Wilson 4.6, TEN 2. The Watson/TEN hedge did its job; the WR/RB busts were
the problem. Post-1pm ratios (2.81 in week 5, 3.02 in week 6) put the final line at
**~104-112**. The default path (Dobbins, C. Watson, Kelce, McKee) projected ~85, and even
with every MNF upgrade only ~95.

Moves:
- **Dobbins → Javonte Williams** before 4:05, as an MNF placeholder. This keeps the RB slot
  alive to Monday: Javonte if short, Pierce or Saquon if clear.
- **FLEX C. Watson → Puka Nacua** (4:25, 23.9). +7.5, spent from the long position (WR).
  Nacua was Q (calf, DNP Friday) but officially active per Rapoport at 3:01pm, so the
  status was resolved. The aggravation risk is accepted.
- Considered and declined: Gibbs (the owner's call to keep the RB1), and Kyren at RB (+3
  for a top-8 RB and the loss of the MNF lever).
- Offered: Kelce → Bowers (+5.7, same game as Nacua). Nacua + Bowers was the only path to
  ~108.

**Post-4pm, pre-SNF: 59.42 against 71.24.** Past post-4pm ratios (1.44, 1.69, 1.48,
1.65) put the final line at **~103-120, midpoint ~111**. Remaining: Kelce (SNF), plus
SFLX and RB at MNF. Paths (FP / Ciely averaged):
- Kelce + McKee + Javonte: ~101
- Prescott at SFLX: ~102.5
- Lamb at SFLX (MNF): ~105
- **JSN at SFLX (SNF, 21.2 FP / 23.6 Ciely): ~109.5**

Call: **SFLX → Jaxon Smith-Njigba before 8:20.** He is the bank's top WR, but the deficit
means the MNF information would not change the answer; we would need max either way.
Javonte stays in the RB slot as the last MNF decision.

**Pre-MNF: 99.12 against 78.2.** JSN scored **31.3** (9/12, 150 yards, 1 TD) against
the defense that allows the fewest WR points. Nacua 21.8, Kelce 8.4 (Bowers was not
used), Watson 18.22, TEN DST 0. Pre-MNF ratios (1.153, 1.181, 1.256, 1.283, 1.253) put the
final line at **~98-104** at 1.25-1.33. That is essentially **on our score**, so the last
slot must be a real player. Call: **Javonte** (15.8 FP / 17.55 Ciely), the highest-floor
RB in the game (8 TDs in 6 games, DAL's lead back). Saquon (Q hamstring, limited, limited,
full) is the cheaper RB18, but carries workload and aggravation risk; take him only if
the MNF-kickoff rank test shows a large cushion. Pierce does not clear the bar.

**Rank test at MNF kickoff: 212 of 437, cut at 361.** That is 149 places, between week 6
(47 places, +8.7 over the line; would have been cut by 10 without CMC) and week 5 (243
places, +30.8; survived the punt by 8.5). The line has moved +17.9 / +22.3 / +18.9 on
Monday nights, so +20.9 over the line is roughly break-even with no player. Both tests say
the same thing: **Javonte plays.** Saquon would probably suffice on his mean (~13.8), but
his hamstring risk lands exactly on the floor the slot exists to buy. The RB9 → RB18
inventory saving is not worth a few points of survival probability in a week that
would end the season.

**Lesson: this week the MNF lever could not cover a bad 1:00 window.** DAL@PHI's best
reinforcement was worth ~+10 over the defaults, so the big upside left was all at 4:25.
At the early-week board, size the late pool's *reinforcement capacity*, not just its
slot count. If it is thin, the 4:25 window carries the comeback.

**Evans (The Athletic) week 7 sleepers.** Only one of his five names touches the
lineup: **McKee is his QB sleeper.** He cites Dallas as rock bottom in EPA pass defense
(8.02 yards per attempt, 239 passing yards a game, 12 total TDs allowed, seventh-most
fantasy points to QBs). In McKee's three career starts: 241.7 passing yards a game and a
4:1 TD:INT ratio. Evans forecasts 221 yards, 2 TD, 1 INT, which is ~16-17 here before the
INT. That makes three sources at 14.1 / 14.5 / ~16, and it answers the "awful last week"
worry. His Houston-shootout case for Marvin Harrison Jr. (three of six HOU games went over
60 total points) is mild support for Marks. The rest (Dowdle on the light side of a
platoon, Kupp, Engram at TE39) are ceiling flyers, the wrong profile for this format per
the source notes. Ignored.

**Doctrine note.** "Bank relentlessly" was written when the bank was untouched at every
position. By week 7 the question is not *whether* to spend the bank. It is **which
position's bank exceeds the endgame's demand**. Recount by position each week; the
long position changes as injuries and breakouts land.

## Week 7 result (2026)

**Survived.** Scored **120.62** against a final cut line of **100.80**, a margin of +19.82.
Pre-MNF the line was 78.2 and the rank was 212 of 437, with the cut at 361. Nine burned, 63 on the season (QB 12, RB 16, WR 21,
TE 7, DST 7), all recorded in `data/used_players.json`.

| Slot | Player | Pts | Window |
| --- | --- | --- | --- |
| SFLX | Jaxon Smith-Njigba (SEA) | **31.30** | SNF |
| FLEX | Puka Nacua (LAR) | **21.80** | 4:25 |
| RB | Javonte Williams (DAL) | **21.50** | MNF |
| QB | Deshaun Watson (CLE) | 18.22 | 1:00 |
| RB | Woody Marks (HOU) | 9.10 | 1:00 |
| TE | Travis Kelce (KC) | 8.40 | SNF |
| WR | Germie Bernard (PIT) | 5.70 | Paris 9:30 |
| WR | Garrett Wilson (NYJ) | 4.60 | 1:00 |
| DST | Tennessee | 0.00 | 1:00 |

### What decided the week

- **The early window busted and the late window rebuilt it.** The 1:00 + Paris slots
  scored 37.62 against ~61 projected. Three slots reinforced after 3:55 (Nacua, JSN,
  Javonte) scored 74.60. That is the week 7 lesson in numbers: when the MNF pool is thin,
  the 4:25 window carries the comeback, and the reinforcements must come from the long
  position (WR) plus one bank RB.
- **Three bank pieces spent in one week**: JSN (WR1 ROS), Nacua (WR2 ROS), Javonte (RB9
  ROS). The first two came from the long position. Javonte was the Monday-slot spend that
  the RB bank exists for.
- **Watson (18.22) was the best early pick**, again the QB-floor argument. The TEN DST
  hedge against him cost 0 points.
- **Javonte was the margin. Without him the week finishes 99.12 against 100.80: cut by
  1.68.** At MNF kickoff that position read as 149 places of rank cushion and +20.9 over
  the live line, and the in-session call ("+20.9 over the line is roughly break-even")
  was exactly right. The line moved +22.6 on Monday.

### The rank cushion does not mean what it looks like

149 places sounded safe. It was not. Weeks 6 and 7 now give the same answer from opposite
ends: **at MNF kickoff, points over the live line are the test, and the bar is the
expected Monday move (~+20 to +23).** Rank places translate into points only through the
spread of scores near the cut, and that spread is tight: 149 places covered about 21
points in week 7. Rule from week 8 on: **punt the last slot only if the score clears the
live line × 1.32.** Below that, play the highest-floor player available.

## Week 8 board (2026) — Tuesday pull, provisional

Cut 18.8% of 361 (68 reaped, 293 survive). Final lines: 101.16, 93.30, 100.80. The line has been
flat at ~93-101 for three weeks while the cut % rises. **Plan against ~105**, nine real starters, two
slots held past 4:25. All boards PPR, pulled Tuesday morning, before any practice reports.
Burned list: 63.

**Windows (ET).** Byes: **HOU, NO, NYG, SF**. **TNF** CAR@GB · **1:00** BAL@BUF,
TEN@CIN, CLE@PIT, IND@JAC, ARI@DAL, MIN@DET, LV@NYJ, ATL@TB · **4:05** LAC@LAR ·
**4:25** KC@DEN, NE@MIA · **SNF** PHI@WAS · **MNF** CHI@SEA. Matchups from the FantasyPros
schedule grid; kickoff times from nflplayoffpass.com. Clocks fall back Sunday Nov 1.
Confirm the windows in the app.

### Inventory recount (week 7 doctrine: spend where the bank is long)

| Pos | Burned | Usable left | Starts needed wk 8-17 | Read |
| --- | --- | --- | --- | --- |
| QB | 12 | 12 of top 12, 12 in QB13-27, + McKee, Ward | ~20 | **Long by ~6.** Spend the QB24-32 band. |
| RB | 16 | ~22 in the top 30 (Walker, CMC, Javonte, Hubbard gone) | ~20-22 | **Even to short.** Keep it cheap. |
| WR | 21 | 15 of top 20, and WR21-45 keeps refilling | ~20-25 | **Long.** Spend top-20 WRs with a positive delta. |
| TE | 7 | 13 of top 14 (Kelce gone) | ~10 | **Long by ~3.** One mid TE is fine. |

### Late-pool reinforcement capacity (size it before Sunday)

| Window | Cheap default | Reinforcement | Gain |
| --- | --- | --- | --- |
| 4:05 LAC@LAR | (FLEX held for 4:25) | Kyren Williams (17.7, RB7 ROS) | +7.8 over the placeholder |
| 4:25 KC@DEN, NE@MIA | FLEX M. Washington (9.9), TE H. Henry (10.5) | **A.J. Brown** (15.95, WR19 ROS); Walker (19.4, RB3) emergency only | +6.1 |
| SNF PHI@WAS | McKee (13.0), R. White (10.6) | **Jayden Daniels** (20.1, QB11 ROS) | +7.2 |
| MNF CHI@SEA | (no slot held) | Caleb Williams (15.9), Swift (12.6, **-6 delta**) | ~0 |

**MNF is the thinnest pool of the season.** JSN and Burden are burned, Swift is a negative
delta, and Odunze (9.4) and Charbonnet (9.9) don't clear the ~11.7 points per slot that a
105 line requires. A Monday slot could only be a **savings lever** this week, and at a
1.03x projection the 1.32x punt bar will not be met, so no slot is held for MNF (see the
Thursday EPA check). The real reinforcement is the FLEX (A.J.
Brown at 4:25, or Kyren at 4:05) and Daniels at SNF. The field faces the same thin Monday, so expect fewer live MNF slots
around the cut than in weeks 6-7. Confirm with the hand check.

### Working nine — exact player per slot, and when to set it

| Slot | Player | Wk | ROS | Delta | PPR proj | Window | Set it |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WR | Tre Tucker (LV) | WR24 | WR44 | **+20** | 10.72 | 1:00 @ NYJ | Sun 12:55 |
| WR | George Pickens (DAL) | WR13 | WR18 | +5 | 15.42 | 1:00 vs ARI | Sun 12:55 |
| RB | Bhayshul Tuten (JAC) | RB13 | RB16 | +3 | 14.19 | 1:00 vs IND | Sun 12:55 |
| DST | Pittsburgh | DST3 | DST7 | +4 | 8.56 | 1:00 vs CLE | Sun 12:55 |
| FLEX | **held** — Malik Washington (MIA) placeholder | WR34 | WR46 | +12 | 9.88 | **4:25** vs NE | Sun 4:00 / 4:20 (see decision points) |
| TE | Hunter Henry (NE) | TE13 | TE19 | +6 | 10.54 | 4:25 @ MIA | Sun 4:20 |
| RB | Rachaad White (WAS) | RB24 | RB30 | +6 | 10.60 | **SNF** vs PHI | Sun 8:15 |
| SFLX | Tanner McKee (PHI) | QB22 | QB30 | **+8** | 12.98 | **SNF** @ WAS | Sun 8:15 |
| QB | Geno Smith (NYJ) | QB21 | QB24 | +3 | 16.53 | 1:00 vs LV | Sun 12:55 |

**Projected ~108.6 (~1.03x a 105 line); ~116 with one late reinforcement, ~123 with
two.** The 1:00 core is five slots at 65.4. Nine teams, all distinct. Two shared games,
both opposite sides and mildly positive: Geno against Tucker (LV @ NYJ), and McKee
against White (PHI @ WAS). Spends: one WR18, one RB16, and nothing else inside a usable
pool (WR44, WR46, TE19, RB30, QB30, QB24).
*(The earlier ~114.3 figure was an arithmetic slip: the Jefferson version actually totals
115.6.)*

### Owner check (Tuesday): are we spending the WR bank too fast?

**Yes, by one player.** The first draft had Jefferson (WR13 ROS), Higgins (WR15) and
Pickens (WR18). "WR is long" is true of the position, not of its top tier:

| | Top-20 ROS WRs left |
| --- | --- |
| Start of week 7 (McMillan, Coker gone) | 18 |
| After week 7 (JSN, Nacua, G. Wilson) | **15** |
| After the first week 8 draft | **12** (only 11 in the top 15) |

Weeks 14-17 cut 40-63% and need max lineups: 2 WR + FLEX for four weeks is ~10-12
top-tier WR starts. Weeks 9-13 cut 21-34% and need quality too. Spending three top-20 WRs
a week (week 7, then week 8) empties the tier by week 12. **The WR21-45 band refills; the
top 15 does not.** So "spend where long" applies to the band below WR20, and top-15 WRs
are spent only with a big delta or in a week that needs them.

Fix: **Higgins out** (smallest delta, +3, at the WR15 hoard edge). The FLEX becomes the
4:05 lever, which also gives the Kyren option its own slot so White stays at SNF.

### Owner check (Wednesday): Jefferson too

**Jefferson is out as well, for Tre Tucker.** He is WR7 this week but **WR13 ROS, inside
the doctrine's own WR15 hoard band** (pool-tightness table). Pickens stays: he is WR13
*this week* but **WR18 ROS**, outside the band, with a +5 delta and the softest pass
matchup on the slate. The weekly rank is what the matchup makes him; the ROS rank is what
we are spending.

Tucker (LV @ NYJ, WR24 / WR44, **+20**, 10.72) has nil residual and is hot: a team-high
12 targets for 103 yards and a TD in week 7, and 97 yards and 2 TDs the week before.

The cost is ~6 projected points (115.6 → 109.5, 1.10x → 1.04x), and the doctrine's answer
to that is the ladder: **buy the cushion conditionally, late, only if the live line asks
for it**, instead of committing a hoard-band WR at 1:00 on a Tuesday projection. Week 3:
"Deciding to overspend on Thursday is guessing; deciding at 8pm Sunday is reading."

The catch, stated plainly: the late reinforcements are **Kyren (RB7 ROS, the short
position)** and **Jayden Daniels (QB11)**. If the four-man 1:00 core busts like week 7's
did, we spend one of those instead of Jefferson, which is worse. So the FLEX now holds to
**4:25 with a WR reinforcement as the first option** (A.J. Brown, WR19 ROS), and Kyren is
the second.

**If the owner can't be present Sunday afternoon and evening, use the Jefferson version**
(Jefferson at WR, Hampton or Tucker at FLEX): without someone to pull the levers, the
committed points are worth more than the saved asset.

| | Top-20 ROS WRs left after week 8 |
| --- | --- |
| First draft (Jefferson, Higgins, Pickens) | 12 |
| Tuesday revision (Jefferson, Pickens) | 13 |
| **Now (Pickens only)** | **14, with all 13 of the remaining top 15** |

### Thursday EPA cross-check (`./gy m 8`)

First run of the matchup tool (see "Matchups from current-season EPA"). Ranks are 1-32,
1 = friendliest. Implied totals are from the Vegas lines.

| Pick | Team implied | Opponent's defense vs this player | Read |
| --- | --- | --- | --- |
| Pickens (DAL) | **30.8, highest on the slate** | ARI pass D **#2 softest** | Confirmed |
| Tuten (JAC) | 28.2 | IND run D #6 softest | Confirmed |
| Tucker (LV) | 22.0 | NYJ pass D #9; LV pass offense +0.168 | Fine |
| PIT DST | CLE implied **18.0**, 2nd-lowest | CLE offense #13 weakest | Confirmed |
| H. Henry (NE) | 25.2 | MIA pass D **#1 softest** | Confirmed, and A.J. Brown is the right 4:25 lever |
| R. White (WAS) | 23.2, 6-pt favorite | PHI run D #13 | Fine (WAS run offense is poor) |
| McKee (PHI) | **17.2, lowest on the slate** | WAS pass D #6 softest | Weak placeholder, as planned. Daniels (WAS 23.2, PHI pass D #7) is the right lever |
| **Darnold (SEA)** | 24.8 | **CHI pass D #30, third-toughest** | **Flagged** |

**One change: QB Darnold → Geno Smith** (NYJ vs LV, 1:00, QB21 / QB24, 16.53). FantasyPros
has them level (16.43 vs 16.53) and both are QB24-26 ROS, so the tiebreaker decides it:
Geno draws the #9 pass defense, Darnold the #30. The cost is the Monday slot, and this
week it is worth almost nothing: the Monday pool has no reinforcement (see above), and
punting would need a score above the live line × 1.32 from a lineup projecting 1.03x. In
exchange the 1:00 core gains a QB floor (48.9 → 65.4), the week 7 weak point.

Geno and Tucker are opposite sides of LV @ NYJ (total 45.5): mildly positive, since a
shootout lifts both. Acceptable.

### Thursday app check (week 8)

The app matches the board exactly (app total 106.1). Two orange Qs, graded off the
Wednesday report:

| Player | Report | P(play) | Read |
| --- | --- | --- | --- |
| **Pickens** (1:00) | Q, shoulder on the report; the news says a **hamstring** from MNF. Limited in a walkthrough | 96.5% | **The one to watch.** A hamstring is the aggravation risk the flag rules exist for. Keep him if he is Full (or Limited, no designation) on Friday's final report. If he carries a Q into Sunday off a DNP or a second Limited, swap Saturday to **Keenan Allen** (IND @ JAC, WR47 ROS, +16, 9.5) or **Omar Cooper** (NYJ, WR37 ROS, +14, 9.4; stacks with Geno). |
| M. Washington (4:25 FLEX placeholder) | Q, knee, Limited | 91.8% | Low stakes: MIA inactives post ~2:55, before the 4:20 decision. If he is ruled out Friday, the placeholder becomes **Xavier Worthy** (KC, no flag, 8.96; DEN pass D is #29, so placeholder only). |

Waddle (DNP, 67.6%) is off the placeholder list. Diggs (DNP, hand, 36%) is not a SNF
option. Every other starter is clean.

### Friday check (week 8)

| Player | Report | Read |
| --- | --- | --- |
| Pickens | Q (shoulder; news says hamstring), Limited Wed, Limited Thu, Friday not yet posted, 94% | **Keep, subject to Friday's report and the 11:30 inactives.** Thursday's trigger ("swap off a second Limited") was stricter than the doctrine, which only requires verifying active before lock, and a 1:00 kickoff allows that. He projects ~6 more than Keenan Allen, worth ~4 after pricing the aggravation risk. Swap to Allen only on a Friday DNP, a Doubtful, or an inactive. |
| **A.J. Brown** | Q, knee + ankle, **DNP Thu and Fri** | **The 4:25 FLEX reinforcement is gone.** Do not use him even if he is active: a new knee injury and no practice all week. |
| H. Henry | clean | **Positive role-by-absence**: Brown out takes ~6-7 targets off the NE board. |
| M. Washington | Q, knee, Limited x2, 90% | Placeholder only; MIA inactives at ~2:55 settle it. |
| Croskey-Merritt | IR (weeks 6-8) | White's role holds. |

**Revised FLEX reinforcement order:** Kyren Williams at 4:05 (17.7, RB7 ROS) becomes the
first option, then Walker at 4:25 (19.4, RB3 ROS) in an emergency only. The 4:25 window
has no other reinforcement: Rice is Q (hamstring), Worthy/Sutton/Harvey are placeholders.
Because the only FLEX levers are now RB bank pieces, the 4:00 read decides more than
planned. Daniels at SNF is unchanged. The Vegas lines did not move (re-run with
`--refresh`).

### Decision points

1. **~4:00 Sunday (before 4:05):** score vs. live line × the post-1pm ratio (2.72-3.26).
   Only if the 1:00 core is **badly** short (week 7: 33.5 vs 37.1), **FLEX → Kyren
   Williams** (17.7) before 4:05. Otherwise leave the placeholder and wait.
2. **~4:20 (before 4:25):** A.J. Brown is out of the plan (Friday check). If still short
   and Kyren was not used, Walker (19.4, RB3 ROS) is the only 4:25 option: emergency only.
   Clear: the placeholder plays.
3. **~4:20:** Henry plays unless flagged. Fallback: Goedert at SNF (knee, check).
4. **~8:15 Sunday:** live line × the post-4pm ratio (1.44-1.69). Short: **SFLX McKee →
   Jayden Daniels**. Clear: McKee.
5. **Monday:** nothing to decide. Log the pre-MNF line and rank.

### Sunday checkpoint (week 8)

**1:00 games in Q3: 48.52 against a live line of 40.04** (Geno 15.72, Tuten 15.7, PIT
15, Pickens 2.1, Tucker 0). The line is already above week 7's Q4 reading (37.1) at an
earlier point in the games: a high-scoring 1:00 slate.

**A better estimator than the ratio: the absolute rise after the 1:00 games.** From a
late-1:00 reading to the final line, the field has added almost the same number of
points three weeks running, with the same late slate shape (one 4:05, two 4:25, SNF, MNF):

| Week | Late-1:00 line | Final | Rise | Post-4pm → final |
| --- | --- | --- | --- | --- |
| 5 | 36.04 (Q4 2:00) | 101.16 | +65.1 | +32.7 |
| 6 | 30.9 (end) | 93.30 | +62.4 | +36.7 |
| 7 | 37.1 (Q4) | 100.80 | +63.7 | +29.6 |

The ratio (2.72-3.26) swings with how early the field committed; the rise depends on the
late slate, which is the same shape every week. This week's late games have low totals
(40.5-46.5), so use **+60, worst case +65**, and **+30 to +37 after the 4:25 games**.

Our defaults after 1:00 are Henry 11.1, M. Washington 8.7, White 10.8 and McKee 12.6
(app projections): 43.2. So the **gap G = our score − live line at ~4:00** decides it:

| G at ~4:00 | Do |
| --- | --- |
| ≥ 22 | No levers. |
| 13-22 | **Kyren into the FLEX before 4:05** (+9). Re-read at 8:15. |
| 5-13 | Kyren at 4:05, **and plan Daniels at SNF** (+7.5). |
| < 5 | Both, and **RB White → Walker before 4:25** (+8.6). |

At 8:15: skip Daniels only if our score − the live line is ≥ ~15 (we have White + McKee,
23.4, against a +30 to +37 rise).

**Late Q4 (~3:55): 72.10 against 48.96, G = +23.1.** Tuten 29.9, Geno 19.4, PIT 16,
Pickens 6.8, Tucker 0. Projected finish 72 + ~3 + 43 = ~118 against 49 + 60-65 = ~109-114.
**No Kyren.** The gap clears the 22 threshold, and the remaining lever (Daniels at SNF,
+7.5) is the cheaper asset (QB is long, RB is short) and is decided later, on better
information. Walker at 4:25 stays an emergency only.

**Then the line jumped to 53.6 before 4:05** (the gap fell to ~20, the Kyren band), so
**Kyren went in**, at RB, with White moved to the FLEX and M. Washington out (unburned).

**Mid-afternoon (4:05 game in Q3, 4:25 games at the half): 84.20 against 68.26, G =
+15.9.** Geno 18 (final), Tuten 29.9, PIT 16, Pickens 6.8, Tucker 0, Kyren 7.5 (live),
Henry 6 (live, an in-game **Q** in the app; no news yet). Estimates: line ≈ 53.6 + 60-65
= **114-119**; post-4pm line ≈ 53.6 + 26-34 = 80-88. Ours ≈ 84 + ~9 more from Kyren and
Henry + White/McKee 23.5 = **~116**: a coin flip on the defaults. **Daniels at SNF is
very likely** (+7.5 → ~124). Confirm at 8:15 with the ≥15 rule.

**Owner question: who has the best matchups among the remaining options?** Two open
slots (SFLX McKee, FLEX White), two games left (PHI @ WAS SNF, CHI @ SEA MNF):

| Option | Slot | Proj | Implied | Opp D for his job | ROS | Read |
| --- | --- | --- | --- | --- | --- | --- |
| **Jayden Daniels** (WAS) | SFLX | 20.1 | 23.2 | PHI pass D #7 softest | QB11 | Best matchup and best points. The lever. |
| **Sam Darnold** (SEA, MNF) | SFLX | 16.4 | 24.8 | CHI pass D #30 | QB26 | **Strictly better than McKee**: +3.7 projected at the same nil cost, and a later lock. |
| Caleb Williams (CHI, MNF) | SFLX | 15.9 | 21.8 | SEA pass D #22 | QB7 | Bank. No. |
| Tanner McKee (PHI) | SFLX | 12.7 | **17.2, lowest** | WAS pass D #6 | QB30 | Worst of the four. |
| Rachaad White (WAS) | FLEX | 10.8 | 23.2, 6-pt fav | PHI run D #13 | RB30 | Keep. |
| Saquon Barkley (PHI) | FLEX | 12.5 | 17.2 | **WAS run D #2 softest** | RB20 | Best run matchup on paper; off the report (Pelissero), but re-tweaked hamstring/back last week and on the lowest-implied team. +1.7 is not worth RB20. |
| Goedert (PHI) | FLEX | 10.2 | 17.2 | WAS pass D #6 | TE13 | DeVonta Smith OUT lifts him; level with White. |
| Swift (CHI, MNF) | FLEX | 12.6 | 21.8 | SEA run D #18 | RB10 (-6) | Bank. No. |

**Change: SFLX McKee → Darnold now.** The Daniels decision stays live, because Darnold's
game is later. Defaults are now White + Darnold = 27.2, so the 8:15 rule becomes:
**Daniels only if our score − the live line is under ~10** (post-4pm rise +30 to +37).
Daniels is now worth +3.7 over the default, not +7.4.

**Post-4pm (NE @ MIA at Q4 1:51): 89.60 against 77.40, G = +12.2.** Kyren 12.9 (final),
**Henry 6, ruled OUT in-game** (no second half), Darnold now in SFLX (app 15.3).
Estimate: line ≈ 77.4 + ~1 + 30-37 = **108-115**; ours = 89.6 + White 10.8 + Darnold
15.3 = **115.7**. Margin +1 to +8 on the defaults.

**Correction to the 8:15 rule.** "Daniels if G < 10" only reached worst-case break-even;
it priced no variance for our own two remaining players (~±8 between them). Add a ~5-point
buffer: **keep the cheap default only if G ≥ ~16.** At 12.2: **Daniels for Darnold**,
unless a hand check of 5-10 teams around the cut shows them holding ≤ 1 unplayed slot
(the thin late pool may have kept the field early this week, which would shrink the
+30-37 rise).

**Daniels went in.** **Pre-MNF: 118.58, final, against a live line of 95.20.** White 14,
Daniels 14.98. SNF added +17.8 to the line (weeks 5-7: +10.3, +17.9, +7.0). Nothing left
to play; all nine burned (72 on the season).

The two estimators disagree, which is worth recording:

| Method | Monday move | Final line | Margin |
| --- | --- | --- | --- |
| Absolute (weeks 5-7: +22.3, +18.9, +22.6) | +19 to +23 | 114-118 | **+0.8 to +4.6** |
| Ratio (1.25-1.29, worst 1.32) | +24 to +31 | 119-126 | **-0.4 to -7** |

The Monday move should scale with what the MNF game produces for the teams still live,
not with how high the Sunday line is, so the absolute method is the better model: a
slight favorite to survive, not a safe one. CHI @ SEA has a 46.5 total, and teams still
holding JSN or Swift are the threat.

**Rank test at MNF kickoff: 183 of 361, cut at 294.** 111 places and +23.4 over the live
line. The line needs a Monday move of more than +23.4 to reach us; recent moves were
+17.9, +22.3, +18.9 and +22.6, and none cleared it. 111 places covering 23.4 points
(0.21 per place) is a wider spread than week 7 (149 places for 20.9, 0.14 per place), so
the cushion is more real than week 7's. Read: **favored, not safe.**

### Why these, and the dependencies to re-grade

- **Tucker**: LV's target leader two weeks running. Cousins-to-Mendoza is not a factor
  (Mendoza projects 2.7). No flag. Check Friday.
- **FLEX placeholder: Malik Washington** (MIA vs NE, 4:25). Its job is to keep the FLEX
  open past 4:05 so both levers (Kyren at 4:05, A.J. Brown at 4:25) stay live, and to be
  a nil-residual play (WR46 ROS) if neither is needed. **Pick the placeholder from the
  latest window that still has a usable player, not from the reinforcement's own game**:
  a 4:05 placeholder would kill the 4:25 option. Waddle (10.79) was the first choice but
  aggravated a chest injury in week 7 (news Oct 28); switch back to him only if he has no
  designation on Friday. Washington's targets fell to 3 last week with Caleb Douglas
  back, so this is a placeholder, not a pick. Alternatives at 4:25: Worthy (KC, WR43 ROS,
  8.96), Harvey (DEN, 8.36, committee).
- **Pickens**: 4-6-57-1 Monday night. ARI is the softest QB/pass matchup on the slate
  (DAL qb_stars 5.0, rank 1). Lamb (WR4 / WR6) is the bank piece in the same game.
- **Tuten**: JAC's lead back, 5-7-48-2 receiving in week 6 before the bye. The cheaper RB
  options (Judkins @ PIT, Mason/A. Jones in the MIN committee) project ~10, and week 6
  showed what committee backs floor at.
- **Rachaad White is role-by-absence** on Croskey-Merritt (IR, groin; listed for weeks
  6-8, "four weeks" from Oct 19). He shares the backfield with Ekeler. SNF is the free
  look, and the dependency resolves itself.
- **McKee**: Hurts is out for the season, so there is no role risk. 23-35-211-1-1 Monday
  (~11.4 here). DeVonta Smith (hamstring) and Goedert (knee) are both banged up, which
  caps the ceiling. He is the placeholder for the Daniels lever.
- **Geno Smith**: NYJ's starter, no role dependency. LV's pass defense is #9 softest by
  EPA. Darnold (SEA, MNF) is the swap if Geno draws a flag. Same points, worse matchup.
- **PIT DST** over CIN DST (+9, 7.30): PIT projects 1.26 more. CIN is the swap if PIT's matchup changes (CLE's QB situation).

### Not taking, and why

- **TNF (CAR@GB)**: Golden (+4), C. Watson, Jacobs (+7), Kraft (+4), Love, Young. Avoid.
- **Higgins (WR12 / WR15, +3, 16.3)** and **Jefferson (WR7 / WR13, +6, 16.9)**: pulled
  on the owner's checks above. Both are inside the WR15 hoard band.
- **Henry (+3, 17.0, RB8 ROS)**: the best RB points, but RB is the short position. He is
  33 and decaying, so he is a candidate the next time a week needs a bank RB.
- **Hockenson (TE8 / TE15, +7, 10.6, 1:00)**: equal to Hunter Henry, but TE15 is inside
  the usable pool, and the 4:25 slot keeps one more decision live.
- **Goedert (TE4 / TE13, +9, SNF)**: knee, DNP all of last week, then played. The TE
  fallback.
- **Keenan Allen (+16), Omar Cooper (+14)**: real deltas, but they project 9-9.5. (Tucker
  and Malik Washington came onto the board later, as the Jefferson swap and the FLEX
  placeholder.)
- **Washington DST (+21, 6.15, SNF)**: the biggest DST delta, and PHI's implied 17.2 is
  the lowest on the slate. But it plays McKee, and PIT projects 2.4 more against the
  second-lowest implied total.
- **Swift (RB16 / RB10, -6)**, **Hall (-3)**, **Willis (-7)**, **Egbuka (-5)**, **Warren
  TE (-7)**: negative deltas. Bank.
- **Bank pieces on the shelf**: Gibbs, Bijan, Cook, JT, Kyren, Henry, Chase, ARSB,
  Flowers, Lamb, London, Bowers, McBride, LaPorta, Loveland, all top-12 QBs, and the SEA,
  MIN, DEN and HOU DSTs.

### Checks before committing anyone

1. Friday final report: Tucker, Geno and Henry's own lines; Croskey-Merritt stays on IR
   (White); Waddle (FLEX placeholder); DeVonta Smith and Goedert (McKee's targets).
2. Re-pull all boards Saturday. Tuesday deltas are not valid on Sunday.
3. Inactives at ~11:30 for the five-man 1:00 core.
4. Re-run `./gy m 8 --refresh` Saturday: the lines move during the week.

## Week 8 result (2026)

**Survived.** Scored **118.58** against a final cut line of **109.14**, a margin of +9.44,
the thinnest of the season. Pre-MNF the line was 95.20 and the rank 183 of 361, with the
cut at 294. Nine burned, 72 on the season (QB 14, RB 20, WR 22, TE 8, DST 8), all recorded
in `data/used_players.json`. 293 teams remain.

| Slot | Player | Pts | Window |
| --- | --- | --- | --- |
| RB | Bhayshul Tuten (JAC) | **29.90** | 1:00 |
| QB | Geno Smith (NYJ) | 18.00 | 1:00 |
| DST | Pittsburgh | 16.00 | 1:00 |
| SFLX | Jayden Daniels (WAS) | 14.98 | SNF |
| FLEX | Rachaad White (WAS) | 14.00 | SNF |
| RB | Kyren Williams (LAR) | 12.90 | 4:05 |
| WR | George Pickens (DAL) | 6.80 | 1:00 |
| TE | Hunter Henry (NE) | 6.00 | 4:25 (left in-game) |
| WR | Tre Tucker (LV) | 0.00 | 1:00 |

### What decided the week

- **Kyren was needed; Daniels was not.** Kyren (12.90) replaced an ~8.7 placeholder.
  Daniels scored 14.98, while the Darnold default he replaced went 17-34-188-2-1 on Monday,
  about 15.5 here before any interception penalty. **The swap gained nothing and spent a QB11 ROS asset** (QB10 this week).
  The G ≥ 16 buffer was priced on a +30 to +37 rise plus a +19 to +23 Monday move. The
  Monday move came in at +13.9, so the buffer bought insurance against a move that the
  thin Monday pool had already ruled out. The fix is in the ratio log: size the Monday
  move from the MNF pool. The line rose +55.5 from the 4:05 reading and +31.7 from the
  post-4pm reading, both inside the ranges set on Sunday.
- **The two WRs scored 6.80.** Pickens (Q, hamstring) and Tucker (0 on a +20 delta) were
  the cheap WR spends. Second week running the 1:00 WR pair has busted (week 7: 10.3).
- **Henry was ruled out mid-game** (6.0 at the half). A 4:25 player who leaves early
  cannot be replaced; only the SNF/MNF slots absorb it.
- **The Monday move was +13.94**, the smallest since week 2 (see the ratio log). The thin
  Monday pool called on Tuesday showed up in the line.

### Process error found in week 9 prep

The week 8 board listed **Kenneth Walker III as the 4:25 emergency lever twice. He was
burned in week 2.** Nobody reached for him, so it cost nothing. Rule: **every name on a
lever list gets checked against `./gy l` before it is written down**, not just the starters.

## Week 9 board (2026) — Tuesday pull, provisional

Cut 20.8% of 293 (61 reaped, 232 survive). Final lines: 101.16, 93.30, 100.80, 109.14. The
cut % keeps rising, so **plan against ~112-115** (≈12.6 points per slot). Nine real
starters, **two slots past 4:25**. All boards PPR, pulled Tuesday morning, before any
practice report. Burned list: 72.

**Windows (ET, from `./gy m 9`).** Byes: **PIT, TEN**. **TNF** JAC@BAL · **Sun 9:30**
CIN@ATL · **1:00** DAL@IND, DET@MIA, NYJ@KC, LAR@WAS, DEN@CAR, CLE@NO, NYG@PHI · **4:05**
LV@SF, HOU@LAC · **4:25** ARI@SEA, GB@NE · **SNF** TB@CHI · **MNF** BUF@MIN.

### Inventory recount

| Pos | Burned | Usable left | Starts needed wk 9-17 | Read |
| --- | --- | --- | --- | --- |
| QB | 14 | 11 of top 12 (Daniels gone), 10 in QB13-27, + Ward, McKee | 18 | **Long by ~5.** Spend QB20-28 again. |
| RB | 20 | 20 in the top 30 ROS, + Etienne, Hampton, A. Jones, M. Washington Jr. | 18 + FLEX | **Short.** Spend only RB20-30, never the top 15. |
| WR | 22 | **14 of top 20 ROS** (JSN, Nacua, G. Wilson, Burden, McMillan, Pickens gone) | ~20 | **Long below WR20 only.** Spend WR21-45. |
| TE | 8 | 13 of top 14 | ~9 | **Long by ~4.** A mid TE is fine. |

### Late-pool reinforcement capacity

| Window | Cheap default | Reinforcement (unburned, checked) | Gain |
| --- | --- | --- | --- |
| 4:05 LV@SF, HOU@LAC | HOU DST, (Evans) | Nico Collins (15.5, WR14 ROS), Kittle (14.9, bank) | ~+3 |
| 4:25 ARI@SEA, GB@NE | Darnold, Jacobs | Maye (20.5) / Love (16.7) at QB; C. Watson (14.9, WR9); McBride (15.4, bank) | ~+3 |
| SNF TB@CHI | (FLEX held) | **Bucky Irving** (15.9, RB13 ROS) | +5.6 over the MNF placeholder |
| MNF BUF@MIN | Murray (SFLX), Hockenson (FLEX) | **Josh Allen** (21.0, QB1), Jefferson (16.7, WR13), Cook (15.8, RB4) | +4 / +6.4 |

The MNF pool is **normal, not thin**: Allen, Cook, Jefferson, Murray and Hockenson are all
live for the field. Expect a Monday move of **+18 to +23**, not week 8's +13.9.

### Working nine — exact player per slot, and when to set it

| Slot | Player | Wk | ROS | Delta | PPR proj | Window | Set it |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RB | Jonah Coleman (DEN) — owner call, Judkins banked (see owner check) | RB15 | RB22 | +7 | 11.54 | 1:00 @ CAR | Sun 12:55 |
| WR | Rashee Rice (KC) | WR18 | WR24 | +6 | 14.11 | 1:00 vs NYJ | Sun 12:55 |
| WR | Jameson Williams (DET) | WR22 | WR21 | -1 | 12.82 | 1:00 @ MIA | Sun 12:55 |
| TE | Tyler Warren (IND) | TE8 | TE11 | +3 | 13.33 | 1:00 vs DAL | Sun 12:55 |
| DST | Houston | DST3 | DST5 | +2 | 7.98 | 4:05 @ LAC | Sun 4:00 |
| QB | ~~Sam Darnold~~ **Drew Lock (SEA)** (Thursday update) | QB29 | unranked | — | 17.21 | 4:25 vs ARI | Sun 4:20 |
| RB | Josh Jacobs (GB) | RB10 | RB20 | **+10** | 15.11 | 4:25 @ NE | Sun 4:20 |
| FLEX | **held** — T.J. Hockenson (MIN) placeholder | TE9 | TE14 | +5 | 10.34 | **MNF** vs BUF | Sun 8:15 / Mon 8:10 |
| SFLX | **Dak Prescott (DAL)** — the week's anchor (owner call; Murray out, Nix the fallback) | QB5 | QB11 | +6 | 20.11 | 1:00 @ IND | Sun 12:55 |

**Projected ~120.5 (~1.06x a 113 line); ~126 with Irving at SNF, ~127 with Allen at MNF.**
The 1:00 core is four slots at 52.6, but six slots stay open after it, and the 4:00 read
reaches the 4:05 and 4:25 slots too. Spends: QB24, QB25 (long), RB23, RB20 (short, the
cheapest two that clear 12), WR24, WR21, TE11, DST5. Nothing from the top 15 at RB or WR.

Correlation: nine teams except the MIN pair. **Murray + Hockenson is a QB-TE stack**; it is
accepted only as a placeholder. If both are still in at MNF kickoff and the read is
comfortable, it is fine; if the read is short, the FLEX goes to Jefferson or Cook, which
is also a stack (Jefferson) or a hedge-free RB (Cook). Darnold vs ARI and HOU DST vs LAC
are the matchup cores: ARI implied **15.5** (lowest on the slate), LAC **18.0** with the
weakest offense by EPA.

### Thursday update (Wednesday practice, refreshed lines)

| Player | Report | Read |
| --- | --- | --- |
| **Darnold** | **OUT** (quad, hurt on MNF), ruled out by SEA Wednesday | **QB → Drew Lock**, same slot, same 4:25 game. Backup-QB tactic: QB29 weekly, not ROS-ranked, 17.21 projected (Darnold was 17.43), against the #2 softest pass D. A veteran with starts behind him, not a UDFA. The role is settled by an official ruling, not a "week-to-week". |
| Evans | Q, Achilles, **DNP**, 33% | Off the list. Jameson Williams stays. |
| Rice | Q, hamstring, **Limited**, 90% | Keep, subject to Friday's report and the 11:30 inactives (1:00 kickoff, verifiable). Swap on a Friday DNP or Doubtful to **Diggs** (WAS vs LAR, 1:00, WR26 ROS, 12.4). |
| Coleman | clean | **Positive role-by-absence**: RJ Harvey is on IR (knee, at least four games). That leaves Dobbins as the only other back, and Dobbins went 7-13 last week. |
| Murray | no MIN report yet (MNF teams start Thursday) | Still day-to-day (hamstring). Re-grade Friday. |
| Jacobs, Warren, J. Williams, Hockenson | clean, no new news | Hold. |

**Thursday afternoon: Murray is out. Carson Wentz will start Monday** (FantasyPros, Nov 5,
citing Schefter's "trending toward Wentz"). Wentz is burned (week 1). **SFLX → Bo Nix**
(DEN @ CAR, 1:00, QB17 weekly / QB23 ROS, +6, 16.11, DEN implied 23.5, CAR pass D #14).

| Option | Window | Proj | ROS | Why not |
| --- | --- | --- | --- | --- |
| **Nix** | 1:00 | **16.11** | QB23 | — the pick: clean, a real starter, in the QB band we spend |
| Mayfield (TB) | SNF | 14.53 | QB22 | Would keep a second late slot, but he threw **3 passes** last week and 11 the week before. TB is running the offense; the QB floor assumes volume. |
| Shedeur Sanders (CLE) | 1:00 | 14.07 | QB36 | Backup-QB tactic, but Watson's concussion is unresolved ("could start"). Revisit only if Watson is ruled out Friday and Nix draws a flag. |
| Joe Milton III (PHI) | 1:00 | 13.93 | — | Named starter (McKee benched), but PHI is implied 17.5, lowest on the slate. |
| Allen (BUF) | MNF | 20.5 | QB1 | Bank. |

**What it costs the ladder:** MNF drops from two slots to one (FLEX, Hockenson placeholder),
and Allen is no longer a reachable lever (he can only go in SFLX). That trade is accepted
because the alternative late QB (Mayfield) has no floor, and Nix gives the 1:00 core a QB,
which weeks 7 and 8 both asked for. The remaining late levers are FLEX (Irving at SNF;
Jefferson or Cook at MNF), plus Lock and Jacobs at 4:25.

**The field loses Murray too.** Teams that had him penciled in for MNF lose that slot, and
Wentz is a lesser lever. Expect the Monday move toward the thin end: **+14 to +18**.

Board: Lock 17.2 · Nix 16.1 · Jacobs 15.1 · Rice 14.1 · Warren 13.3 · J. Williams 12.8 ·
Coleman 11.5 · Hockenson 10.3 · HOU 8.0 = **~118.5**. 1:00 core: five slots, 67.9.
Nix and Coleman share a team; a QB-RB pair is mildly positive, accepted.

Lines moved slightly: SEA implied 26.0 → **24.0** (Darnold out, priced in), KC 28.0 → 28.8,
DEN 23.0 → 23.5, CLE 20.5 → 19.8 (further support for Coleman over Judkins). LAC is still
18.0 for HOU DST.

Board total ~119.5 with Lock. Two QB slots are now backup/streamer QBs (Lock, Murray), and
both are late. If Murray is Doubtful Friday, **Nix (QB17 weekly, 16.11, 1:00 @ CAR)** is
the SFLX move. Do not double down on a second flagged QB.

### Owner question (Thursday): one "anchor" every week from here on?

**What the last three weeks show:** each of them needed at least one bank-tier player to
survive. Week 6 needed CMC (cut by 10.12 without him). Week 7 needed JSN, Nacua and
Javonte (cut by 1.68 without Javonte). Week 8 needed Kyren (RB7 ROS) and won by 9.44.
Margins are shrinking (+20.6, +19.8, +9.4), and the line per slot is now ~12.6. That is
above what a lineup of cheap positive-delta players projects (~11-13 each). We are
*already* spending about one anchor a week; we just buy it late.

**Can the bank afford one a week?** Elite stock (top-12 QB, top-15 RB/WR, top-8 TE ROS,
unburned) against what weeks 14-17 need (4 weeks of max lineups):

| Pos | Elite left | Wk 14-17 need | Spare for wk 9-13 |
| --- | --- | --- | --- |
| QB | 11 | 8 (2/wk) | **+3** |
| RB | 9 | ~10 (2 + some FLEX) | **-1** (already short) |
| WR | 12 | ~10 | +2 |
| TE | 8 | 4 | **+4** |
| **Total** | 40 | ~32 | **~+8 → ~1.5 per week for weeks 9-13** |

**Rule from week 9 on: budget one anchor per week, and take it from QB or TE, never RB.**
WR's spare 2 are a reserve for a week that needs two. Make it a non-negative delta from the
bottom of the elite tier (QB8-12, TE5-8), not the top: Allen, Burrow, Bowers and McBride
are the endgame. QB is the best anchor position because it has the highest floor in the
format. Place the anchor in the latest window that has one, so it can still be withheld
if Sunday reads clear. Commit it early only when no late version exists.

**Owner call: Prescott.** Nix is the 1:00 fallback if Prescott draws a flag.

**This week:** the late QB path is gone (Darnold and Murray both out, and Allen is the
only MNF QB), so the anchor has to be committed. **Proposed: SFLX Nix → Dak Prescott**
(DAL @ IND, 1:00, QB5 weekly / QB11 ROS, **+6**, 20.11, DAL implied **28.5**, IND pass D
**#3 softest**). That adds +4.0 projected, takes the board to **~122.5 (~1.08x)**, and
spends a bottom-of-tier QB from the long position. The alternative is Mahomes (QB9 / QB9,
0 delta, 20.12, KC 28.8 vs NYJ #5), which is a zero delta. Prescott and Rice are not
correlated. **Prescott and Warren (IND) are opposite sides of DAL @ IND**, which is mildly
positive: a shootout lifts both, and DAL implied 28.5 makes IND chase. That is acceptable at
a 1.08x projection.

### Sunday morning (week 9)

- **Pickens inactive** (hamstring, announced 11:31 ET). **Flournoy (DAL) was considered and
  passed on.** The board has not repriced yet (Flournoy WR42, Pickens still WR18). His own
  usage is 4 targets in each of the last two games (the Gadsden check). The ~6-7 targets
  Pickens leaves are split three ways with Lamb and Jake Ferguson. Best case is ~11-12 PPR,
  below J. Williams (13.6, MIA pass D #1) and Rice (14.1). He would also make three of
  our players in DAL @ IND (Prescott, Flournoy, Warren), a stack at a 1.08x projection.
  **Small Prescott downgrade:** he loses his WR2, but Lamb's volume holds the floor.
- **Rice has dropped off the injury feed** and moved up to WR15. Read KC's inactives in the
  app before 1:00 to confirm. If he is inactive, the fallback is Diggs (1:00).
- Lock: elbow, "good to go" (Nov 6). Everyone else is clean.
- Lines at kickoff: DAL 28.0, KC 28.5, DET 28.5, DEN 23.5, LAC 17.5 (HOU DST), SEA 24.0.

### Sunday checkpoint (week 9): 1:00 games in Q3

**27.66 against a live line of 28.4** (Prescott 11.76, Coleman 6.3, J. Williams 5.0, Rice
4.6, Warren 0). The app has Prescott at QB and Lock at SFLX. The line is running far below
week 8's at the same point (40.04 in Q3), so this is a low-scoring 1:00 slate.

Rough read: week 8 rose +69 from its Q3 reading to the final. With Monday thinned by
Murray's absence, call it +65-72 → **final line ~93-100**. Ours: 27.7 + ~18 more from the
1:00 games + HOU 9.4 + Jacobs 14.3 + Lock 16.7 + Hockenson 9.9 = **~96**. A coin flip on
the defaults, not a collapse. We hold four of nine slots for later windows, and most of
the field holds fewer.

Lever order, cheapest first, priced against the week 9 anchor budget (Prescott is
already the anchor; WR has 2 spare elites, QB 3, RB none):
1. **FLEX Hockenson → Jefferson at MNF** (+6.4, WR13 ROS). Best value, decided with the
   most information.
2. **SFLX Lock → Maye** (4:25, +3.8, QB6) or **→ Purdy** (4:05, +5.6, QB3, SF implied
   30.5). Endgame QBs; only if the ~3:55 gap is badly negative (G < -10).
3. Irving at SNF (+6, RB13): last resort, since it spends the short position and kills
   the Jefferson option.

**3:58 (1:00 games mid-to-late Q4): 52.36 against 44.6, G = +7.8.** Prescott 16.16,
Coleman 17.1 (13-40-1, 4-4-31), Rice 9.9, Warren 4.2, J. Williams 5.0 (final). Our defaults
after the 1:00 games are now **50.7** (HOU 9.4, Jacobs 14.7, Lock 16.7, Hockenson 9.9),
against week 8's 43.2. So the week 8 gap table reads ~7.5 points richer: an effective G of
~15, the one-lever band. Estimate: line 44.6 + 56-64 (weeks 5-8 rise from a late-1:00
reading, trimmed for the thinner Monday) = **~100-108**. Ours ≈ 52.4 + ~4 more from the 1:00
games + 50.7 = **~107**: favored by a few points on the defaults.

**Call: no moves at 4:05 or 4:25.** Purdy and Maye were priced only for G < -10. The one
lever this needs is the FLEX, and it is cheapest **at MNF**: Jefferson (+6.4) with
near-perfect information. Irving at SNF is the same size of lever, and taking him would
kill the Jefferson option, so **skip the 8:15 decision** unless Jefferson becomes
unavailable. The MNF rule stands (G vs the live line: ≥ 25 punt, 13-25 Hockenson,
< 13 Jefferson).

**Post-4pm (8:31, SNF just kicked off): 86.70 against 74.5, G = +12.2.** Prescott 19.5,
Coleman 18.8, HOU DST 12, Lock 12.6 (Q tag in-game), Rice 9.9, Warren 8.4, J. Williams 5.0,
**Jacobs 0.5** (4-5, Q tag in-game: the 4:25 bust). The owner has Jefferson in the FLEX
already. Past post-4pm → final rises: +32.7, +36.7, +29.6, +31.7. SNF (TB @ CHI: Irving,
Swift, C. Williams, Loveland) is a rich pool and Monday is thin, so **+27 to +35 → final
~101.5-109.5**. Ours: 86.7 + FLEX.

The FLEX is the only slot left, and only MNF players can still go in it. Jefferson (16.1)
→ **~102.8**, at the low edge of the range. Hockenson (9.9) → ~96.6, short. Cook (15.8,
RB4 ROS) is the same size, but from the short position and more touchdown-dependent. We
project short, so the tiebreak is ceiling, and that is **Jefferson. Keep him.** This is
the maximum available. Honest read: **a coin flip, slightly worse than even.**

**Pre-MNF: 86.70 against 80.32, G = +6.4.** SNF added only +5.8 (week 8: +17.8). Monday
move expected **+13 to +19** (thin pool, Murray out) → final ~93-99. We need about 7-13 from
the FLEX. Jefferson (16.1) → ~102.8, +4 to +10. Hockenson (9.9) → ~96.6, -3 to +3. **G < 13
→ Jefferson stays**, as the rule set on Friday said.

### EPA cross-check (`./gy m 9`, Tuesday lines)

| Pick | Team implied | Opponent's defense vs this player | Read |
| --- | --- | --- | --- |
| Darnold (SEA) | 26.0 | ARI pass D **#2 softest** | Confirmed. Risk is a blowout that ends with SEA running. |
| Jameson Williams (DET) | **28.8** | MIA pass D **#1 softest** | Confirmed; TD in three straight. |
| Rice (KC) | 28.0 | NYJ pass D #5 | Confirmed |
| Warren (IND) | 22.8 | DAL pass D #3 | Confirmed; IND trails → volume |
| Judkins (CLE) | 20.5 | NO run D **#1 softest** | Fine; low team total |
| Jacobs (GB) | 22.0 | NE run D #19 | Neutral; GB rush offense is the worst by EPA. Volume (27 touches) is the case. |
| Murray (MIN) | 21.0 | BUF pass D #7 | Fine |
| HOU DST | LAC implied **18.0** | LAC offense **#1 weakest** | Best non-bank DST matchup (SEA vs ARI 15.5 is the delta-0 elite unit; leave it). |

### Why these, and the dependencies to re-grade

- **Darnold / Murray**: the two best nil-residual QBs on the board, both in late windows.
  QB is the long position, and QB24-25 ROS is what to spend. Darnold went 17-34-188-2-1
  on MNF; the floor is the point.
- **Murray: sore hamstring (evaluated Monday, day-to-day).** MNF resolves it for free.
  **Wentz is MIN's backup and he is burned**, so if Murray sits the SFLX goes to Allen
  (if the read is short) or to Jefferson/Cook/A. Jones. If Friday's report says Doubtful,
  move SFLX earlier instead: Nix (DEN @ CAR, 16.06, QB23 ROS) at 1:00.
- **Jacobs**: 27 touches Thursday, the GB workhorse. **Off-field flag**: Schefter (Oct 31)
  reports additional accusers. That is a shelf-life risk, which argues for spending him
  now, but a return to the Exempt list would be a scratch. Re-check Saturday; fallback
  Charbonnet (SEA, 4:25, RB38 ROS, 11.2) or Coleman at 1:00.
- **Jameson Williams vs Evans**: Evans (SF, 4:05, WR15 / WR22, +7, 13.74, SF implied
  **30.8**, highest on the slate) is the better buy on paper, but he sat week 7 with the
  Achilles before the bye. **Default Williams.** Swap to Evans only if he is Full by
  Friday's report, since Williams locks before SF's inactives post.
- **Warren**: back from the groin, 10 targets for 18 yards in a 42-7 loss. The targets are
  the point (the Gadsden check passes). IND sold veterans at the deadline, so the target
  share should rise.
- **Judkins**: 11-25 against PIT, but 17-96-2 the week before and NO is the softest run
  defense on the slate. Fallbacks at 1:00: Coleman (DEN, out-touched Dobbins 15-7, 11.54),
  Saquon (split with E. Mitchell, 13.43, lowest implied team).

### Owner check (Tuesday): was the matchup rule applied, or only quoted?

Applied as a veto: **no pick faces a bottom-3 unit for his job** (worst is Jacobs, NE run
D #19). But the **tiebreak was skipped at RB1**, and run strictly it flips the slot:

| | Proj | Wk / ROS | Delta | Team implied | Opp run D |
| --- | --- | --- | --- | --- | --- |
| Judkins (CLE @ NO) | 12.36 | RB20 / RB23 | +3 | 20.5 | **#1 softest** |
| **Jonah Coleman (DEN @ CAR)** | 11.54 | **RB15** / RB22 | **+7** | **23.0** | #8 |

The two are within 0.8 points at the same residual. The rule's order is implied total first,
then the opponent split, and Coleman wins on implied total. He also wins on the consensus
rank (RB15 against RB20) and on delta. Judkins's only edge is the opponent's run defense,
which is the second key. Coleman's risk is the committee (Dobbins, Harvey). His role is
consolidating, though: 24 carries to Dobbins's 13 over two games, and 15-7 in touches last
week. **Lean: RB1 → Coleman, Judkins the fallback.** Both lock at 1:00, so confirm on the
Saturday re-pull with refreshed lines.

**Owner call: Judkins stays.** The owner's reason was that Coleman is the more useful
back later. On the numbers, the residuals are a wash: RB22 against RB23 ROS. The FantasyPros
RB schedule for weeks 10-17 actually favors **Judkins** (CLE 5.0 stars, #4 easiest, against
DEN 3.6, #10). So the later-value argument holds only on Coleman's role trajectory: a
rookie whose share is still growing, whose ROS rank lags it. The stronger case for Judkins
is the one the doctrine already ranks above a tiebreak, **role certainty**. He is CLE's lead
back, and Coleman is in a three-way committee where the floor is 0-2. The gap is 0.8
points, so this is a coin flip, and the floor argument breaks it toward Judkins. Coleman
is the 1:00 fallback.

**Owner revision: Coleman now, bank Judkins.** Turn the same facts around and they say
*spend* Coleman. Judkins's value is stable: a settled lead role and the #4 easiest RB
schedule for weeks 10-17. That makes him exactly what to keep for the weeks that need a
floor. Coleman's value is uncertain in both directions. A committee can swing back to
Dobbins or Harvey, and the market already rates him as a now-asset (+7 delta, against +3).
The doctrine's shelf-life rule says to spend the asset whose future is the shakier one.
The cost is this week's floor (0.8 projected points plus committee risk) in a 1:00 slot
with six slots behind it to absorb a miss. **Coleman starts; Judkins is the 1:00 fallback
only if Coleman draws a flag.**

General form: **when two cheap players tie this week, spend the one with the less certain
future role and bank the one with the settled role and the easier schedule.**

Every other slot passes the tiebreak as is. Williams vs Evans is the only other pair
within 1.5. Evans has the better total (SF 30.8) and Williams has the better opponent (MIA
#1), so that one is still settled by Evans's Achilles report.
- **Hockenson** (FLEX placeholder): TDs in two straight. The slot is a lever, not a pick.

### Decision points

1. **~4:00 (before 4:05):** gap G = our score − the live line. Defaults left after 1:00 are
   HOU 8 + Darnold 17.4 + Jacobs 15.1 + Hockenson 10.3 + Murray 17.1 = **~68**. Use week 8's
   absolute rise (+55 to +65 from late-1:00). If G is badly negative, FLEX → Nico Collins
   (4:05) and keep reading.
2. **~4:20 (before 4:25):** Darnold and Jacobs play unless flagged. Reinforcing here means
   a bank QB (Maye/Love), so only on a week 7-style collapse.
3. **~8:15 Sunday:** live line + 30-37 (post-4pm rise). If our score − live line is under
   ~16 with FLEX and SFLX left: **FLEX → Irving** (SNF).
4. **MNF kickoff (revised Friday; SFLX is now Prescott at 1:00, so only the FLEX is live):**
   G = our score − the live line. Expected Monday move **+14 to +18** (Murray out, see
   above), plus a ~5-point buffer for our own slot's variance.
   - **G ≥ ~25:** punt the FLEX (a rostered deep MIN/BUF backup), keeping Hockenson.
   - **G 13-25:** Hockenson (10.3) plays.
   - **G < ~13:** **FLEX → Justin Jefferson** (MIN, WR10 weekly / WR13 ROS, +3, 16.3 with
     Wentz). Cook (15.8, RB4 ROS) is not better and costs the short position.

   **Owner question (Friday): why not commit Jefferson now?** He can only go in the FLEX,
   which is already the MNF slot, so committing early gains nothing and gives up the
   free look. He would also be a second anchor in a week that already has Prescott, and
   he comes from WR's spare-of-2 reserve. His recent floor is soft: under 45 yards in
   three of his last four, and Wentz now replaces Murray. Holding WR2 to MNF for him
   instead (dropping J. Williams) was considered and rejected. The only cheap MNF WRs
   project ~8, so the default would lose ~5 points to buy a second lever.

### Not taking, and why

- **TNF (JAC@BAL)** and **9:30 CIN@ATL**: Chase Brown (+3, 16.1, RB15), Higgins (+3, 16.4,
  WR11 ROS, hoard band), Penix. Too early to hold, and the RB/WR are inside the bank.
- **Willis (QB13 / QB16, 17.65)**: QB16 ROS is in the band we need for weeks 10-13;
  Darnold/Murray are the same points for less.
- **Irving (RB8 / RB13, +5, 15.9)**: RB13 is inside the short position's top tier. The SNF
  lever only.
- **Saquon (+7) / Skattebo (+6)**: Saquon split work and is on the lowest-implied team;
  Skattebo has a hamstring (side-field work Monday).
- **Caleb Douglas (+19), DeMario Douglas (+23), Keenan Allen (+12), M. Washington (+12)**:
  real deltas, 8.5-10.5 projected, below the ~12.6 per slot the line needs.
- **NYG DST (+15, 6.27) / NO DST (+4, 7.76)**: NO is the 1:00 swap if HOU's matchup moves;
  it plays against Judkins, which is a hedge, not a problem.
- **Negative deltas**: JT (-9), Cook (-7), Hall (-6), DJ Moore (-6), Young (-6), Kincaid
  (-7), Egbuka (-16), Boston (-5). Bank.
- **Bank pieces on the shelf**: Gibbs, Bijan, Cook, JT, Swift, Henry, Chase, ARSB, Lamb,
  Nabers, London, Olave, C. Watson, Golden, Jefferson, Collins, Bowers, McBride, Kittle,
  Loveland, Likely, LaPorta, all top-12 QBs, and the SEA, MIN, DEN DSTs.

### Checks before committing anyone

1. Wednesday-Friday reports: **Murray** (hamstring), **Evans** (Achilles), Warren (groin),
   Rice (hamstring/knee history), Judkins, Hockenson. **Jacobs's** off-field status.
2. Re-pull all boards Saturday, and re-run `./gy m 9 --refresh`.
3. Inactives ~11:30 for the four-man 1:00 core.
4. Every lever name against `./gy l` before it goes on a list (the Walker error).

## Week 9 result (2026)

**Survived.** Scored **95.5** against a final cut line of **89.1**, a margin of +6.4, the
thinnest of the season (+20.6, +19.8, +9.4, +6.4). Nine burned, **81 on the season (QB 16,
RB 22, WR 25, TE 9, DST 9)**, all recorded in `data/used_players.json`. 232 teams remain.

| Slot | Player | Pts | Window |
| --- | --- | --- | --- |
| QB/SFLX | Dak Prescott (DAL) | **19.5** | 1:00 |
| RB | Jonah Coleman (DEN) | **18.8** | 1:00 |
| QB/SFLX | Drew Lock (SEA) | 12.6 | 4:25 |
| DST | Houston | 12.0 | 4:05 |
| WR | Rashee Rice (KC) | 9.9 | 1:00 |
| FLEX | Justin Jefferson (MIN) | 8.8 | MNF |
| TE | Tyler Warren (IND) | 8.4 | 1:00 |
| WR | Jameson Williams (DET) | 5.0 | 1:00 |
| RB | Josh Jacobs (GB) | 0.5 | 4:25 (hurt in-game) |

The final line **fell 20 points** from week 8 (109.14 → 89.1), the first big drop of the
season. A low-scoring slate (byes PIT and TEN, Darnold and Murray out) dragged the whole
field down. Same-checkpoint readings showed it from the 1:00 games on (Q3: 28.4 against
week 8's 40.04).

### What decided the week

- **The owner's Coleman revision was the week.** Coleman 18.8; Judkins, the original pick,
  went 15-43, 1-2 for **5.5**. With Judkins we score 82.2 and are cut by 6.9. Settling the
  tie by spending the shakier future role and banking the settled one also paid on the scoreboard.
- **Jefferson was not needed.** Hockenson, the placeholder he replaced, caught 4-33 for
  **7.3** → 94.0, which still survives by 4.9. The swap gained 1.5 points and spent a WR13
  ROS asset from WR's spare-of-2 reserve. The call was consistent with the rule (G = 6.4
  against a +13 to +19 Monday estimate), but the estimate was high again: the move was
  +8.78. Even on the revised thin-pool sizing (+8 to +12), G = 6.4 sits on the edge where
  Hockenson is a coin flip, so the swap was defensible. The fix is the estimate, not the
  rule. A punt would have lost (86.70 < 89.1).
- **The 1:00 WR pair busted for the third straight week**: Rice + J. Williams 14.9 on
  ~26.9 projected (week 7: 10.3, week 8: 6.8). Over three weeks the cheap WR21-45 spends
  have returned about half their projection. That is now a pattern, not noise. When the
  line per slot is ~12, a WR projected 12-14 in this band is a ~7-point expected player.
- **A 4:25 player left mid-game for the second week running** (Jacobs 4-5, after Henry in
  week 8). Nothing in those windows can be replaced once it locks, so only SNF and MNF slots
  absorb an in-game injury.
- **Irving went 28.5 at SNF** and was correctly skipped: he would have killed the MNF
  option, and the read at 8:15 did not need him. He stays banked (RB13 ROS, short position).
- Cook has no week 9 stat row in the FantasyPros feed. Check before he goes on any list.

### Anchor budget after week 9

Week 9 spent **two** elite pieces (Prescott QB11, Jefferson WR13) against a budget of ~1.5.

| Pos | Spare for wk 10-13 (was) | Now |
| --- | --- | --- |
| QB | +3 | **+2** |
| RB | -1 | -1 |
| WR | +2 | **+1** |
| TE | +4 | +4 |

About seven spare elite pieces cover four weeks, so **one anchor a week, from QB or TE**,
still holds, and the TE stock is now the deepest spare. Jefferson's cost comes out of the
WR reserve. If a week needs two anchors, take the second from TE (TE5-8), not WR.

## Week 10 board (2026) — Tuesday pull, provisional

Cut 22.8% of 232 (53 reaped, 179 survive). Final lines: 101.16, 93.30, 100.80, 109.14,
89.1 (mean 98.7). Week 9 was depressed by injuries. This week four byes (CHI, DEN, PHI, TB)
shrink everyone's pool, and the cut % keeps rising. **Plan against ~102, worst case ~108**
(≈11.3-12 per slot). Nine real starters, **two slots held to MNF**. All boards PPR, pulled
Tuesday morning, before any practice report. Burned list: 81.

**Windows (ET, from `./gy m 10`).** Byes: **CHI, DEN, PHI, TB**. **TNF** NYG@WAS ·
**Sun 9:30** NE@DET · **1:00** BUF@NYJ, JAC@TEN, CAR@NO, KC@ATL, MIN@GB, HOU@CLE, MIA@IND ·
**4:05** LAR@ARI, SEA@LV · **4:25** SF@DAL · **SNF** PIT@CIN · **MNF** LAC@BAL.

### Inventory recount

| Pos | Burned | Usable left | Starts needed wk 10-17 | Read |
| --- | --- | --- | --- | --- |
| QB | 16 | **10 of top 12 ROS**; 10 in QB13-28 (Shough, Young, Willis, Nix, Penix, McCarthy, Mayfield, Darnold, Murray, Herbert) + Ward, Beck, Mendoza | 16 (8 elite for wk 14-17) | **Long by ~2 elite.** Spend QB13-28. |
| RB | 22 | **8 of top 15 ROS** (Gibbs, Bijan, Cook, Swift, Irving, Warren, JT, C. Brown); 10 in RB16-30 | 16 + FLEX | **Short.** Spend RB16-35 only. |
| WR | 25 | **12 of top 15 ROS** (Chase, ARSB, Lamb, Nabers, Golden, C. Watson, Higgins, Olave, London, Flowers, P. Washington, Collins) | ~10 elite for wk 14-17 | **Long below WR20; ~2 spare elite.** |
| TE | 9 | **8 of top 8 ROS** (Bowers, McBride, Kittle, Loveland, Likely, LaPorta, Kraft, Fannin) | 4 elite for wk 14-17 | **Long by ~4.** |

### Late-pool reinforcement capacity

| Window | Cheap default | Reinforcement (unburned, checked against `./gy l`) | Gain |
| --- | --- | --- | --- |
| 4:05 LAR@ARI, SEA@LV | Charbonnet, LAR DST | Jeanty (13.2, same game); Bowers / McBride (bank TEs) | ~+2 |
| 4:25 SF@DAL | (FLEX held) | **Kittle** (16.1, TE3), Lamb (20.5, WR4): bank, emergency only | +6.6 / +11 |
| SNF PIT@CIN | (FLEX held) | **Higgins** (17.2, WR9 ROS, **+4**), Warren (15.9, RB10), C. Brown (14.5, RB14) | **+7.7** over the placeholder |
| MNF LAC@BAL | Henry (RB), Hampton (FLEX) | Flowers (14.7, WR12) | +5.2 |

**MNF is thin.** BAL has scored 13 or fewer in four straight games, and LAC is implied
16.5. The usable names are Henry, Flowers, Herbert and Hampton. By the week 9 sizing, expect
a Monday move of **+12 to +16**. The real reinforcement is Higgins at SNF. The Monday slots
are mainly **savings levers**: Henry can be withheld if Sunday reads clear.

### Working nine — exact player per slot, and when to set it

| Slot | Player | Wk | ROS | Delta | PPR proj | Window | Set it |
| --- | --- | --- | --- | --- | --- | --- | --- |
| QB | Bryce Young (CAR) | QB13 | QB15 | +2 | 18.99 | 1:00 @ NO | Sun 12:55 |
| SFLX | Tyler Shough (NO) | QB11 | QB14 | +3 | 18.19 | 1:00 vs CAR | Sun 12:55 |
| WR | DJ Moore (BUF) | WR22 | WR20 | -2 | 12.73 | 1:00 @ NYJ | Sun 12:55 |
| WR | Keenan Allen (IND) | WR34 | WR46 | **+12** | 10.45 | 1:00 vs MIA | Sun 12:55 |
| TE | Dalton Kincaid (BUF) | TE8 | TE9 | +1 | 10.53 | 1:00 @ NYJ | Sun 12:55 |
| RB | Zach Charbonnet (SEA) | RB22 | RB34 | **+12** | 11.47 | 4:05 @ LV | Sun 4:00 |
| DST | LA Rams | DST5 | DST8 | +3 | 7.60 | 4:05 @ ARI | Sun 4:00 |
| FLEX | **held** — Omarion Hampton (LAC) placeholder | RB33 | RB33 | 0 | 9.50 | **MNF** @ BAL | Sun 8:15 / Mon 8:10 |
| RB | Derrick Henry (BAL) | RB12 | RB18 | +6 | 16.21 | **MNF** vs LAC | Mon 8:10 |

**Projected ~115.7 (~1.13x a 102 line); ~123.4 with Higgins at SNF.** The 1:00 core is five
slots at 70.9, built on two QB floors. **No anchor is committed by default.** The dearest
spends are Henry (RB18, 33 years old, the decaying piece week 8 flagged for "the next time a
week needs a bank RB"), Moore (WR20) and Kincaid (TE9). Everything else sits outside its
usable pool. The anchor budget goes to the SNF lever (Higgins) if Sunday asks for it.

**Correlation.** Young and Shough are **opposite QBs in CAR @ NO** (total 48.5). That is
mildly positive, since a shootout lifts both. Accepted: Shough is the same points as
Mahomes (18.19 vs 18.46) at QB14 ROS instead of QB11, with a +3 delta against +3. Moore +
Kincaid is a **BUF WR-TE pair** in the highest implied total on the slate (29.5, NYJ pass D
#3 softest). Henry and Hampton are opposite sides of LAC @ BAL. Decorrelated swaps if
wanted: SFLX → Stroud (HOU, 17.02, QB12) or Willis (MIA, 16.43, QB17, -2); TE → Fannin (CLE,
10.35, TE8, but CLE implied 17.5).

**The WR pair is the known weak point.** Cheap 1:00 WRs have returned about half their
projection three weeks running (see the week 9 result). Moore + Allen project 23.2;
discount to ~15 and the defaults land at ~107, at the worst-case line. That is why the FLEX
stays open to SNF and MNF and Higgins is pre-named, rather than buying Olave (WR10, 16.62)
at 1:00. **Owner option:** Olave for Allen (+6.2) commits the WR spare now, and he would be a
third player in CAR @ NO.

### Why these, and the dependencies to re-grade

- **Young**: 28-39-276-3-1 last week against DEN. NO pass D is #11 softest, CAR is implied
  23.5. No role dependency.
- **Shough**: 265 yards plus 10-51 rushing against CLE. The rushing raises the floor. No
  role dependency.
- **Moore**: healthy after shoulder and knee scares (news Nov 1, Nov 10). BUF implied
  **29.5**, the highest on the slate. A -2 delta is a mild premium, accepted for the context:
  the next cheap WR (Boston, +6) projects 10.37 on a 17.5 team total.
- **Keenan Allen**: led IND with 8 targets in week 9 and 7-7-67 the week before. He has
  trade rumors (Nov 2). Confirm he is still a Colt before Sunday.
- **Kincaid**: "feast or famine" (3 targets Monday, 6+ the two games before). The BUF
  total is the case.
- **Charbonnet over Jeanty** (same game, 4:05): Charbonnet went 16-77 in his second game
  back from the knee, with the role growing. SEA is implied 23.5 against the #9 softest run
  D. He is RB34 ROS, nil residual. Jeanty projects 1.7 more but had **2 and 6 carries the
  last two games**, with Mike Washington Jr. taking the work "as the plan". That is a 0-2
  committee floor. Charbonnet's risk is the Price split (re-grade Friday).
- **LAR DST**: highest projection among unburned DSTs (7.60) against the lowest implied
  total on the slate (ARI 15.5).
- **Henry**: BAL is turning to Brissett (Lamar on IR, Huntley toe). Henry has 17-57 and
  11-53-1 in his last two games. LAC run D is #12. MNF, so it is a free look.
- **Hampton** (FLEX placeholder): LAC's carries leader, 13-60 last week, on a weak offense.
  He is a placeholder only, keeping the FLEX open past SNF.

### Not taking, and why

- **TNF (NYG@WAS)**: McCarthy (+4, 15.98), Nabers, Likely, Skattebo, Diggs. Avoid.
- **9:30 (NE@DET)**: Maye, Goff, Gibbs, ARSB, LaPorta, DeMario Douglas (+24, 9.85). Can't
  be held.
- **Mahomes (QB11 ROS, 18.46)**: the anchor if Young or Shough draws a flag. Lawrence (QB6,
  21.11) is endgame.
- **Olave (WR10, +3, 16.62)**: see owner option above. **Parker Washington (WR13, +3, 15.13)**:
  vetoed, since TEN's pass D is #30.
- **Kamara (RB20 / RB42, +22)**: projects 8.93. Estime is taking carries while Etienne is on IR.
- **Hall (+6, 12.12, RB20)**: the 1:00 alternative to Charbonnet, but he splits with
  Braelon Allen.
- **JT, Cook, Warren, C. Brown**: bank RBs. Warren and Brown are SNF reinforcement only.
- **Herbert (MNF, 13.42)**: LAC is implied 16.5, and taking him gives up a QB floor at 1:00.
  No MNF QB upgrade exists to make holding SFLX worthwhile.
- **Bank on the shelf**: Allen, Burrow, Purdy, Maye, Lawrence, Love, Goff, Gibbs, Bijan,
  Cook, Swift, Irving, Chase, ARSB, Lamb, Nabers, Golden, C. Watson, London, Collins,
  Bowers, McBride, Kittle, Loveland, Likely, LaPorta, Kraft, and the SEA and MIN DSTs.

### Decision points

1. **11:30 Sunday**: inactives for the five-man 1:00 core.
2. **~4:00 (before 4:05)**: Charbonnet and LAR DST lock. Defaults left after the 1:00 games:
   Charbonnet 11.5 + LAR 7.6 + Hampton 9.5 + Henry 16.2 = **44.8**. The rise from a late-1:00
   reading to the final line has been +62 to +65 (weeks 5-8), but +44.5 in week 9; call it
   **+50 to +60** with a thin Monday. No 4:05 reinforcement exists for the RB slot.
3. **~4:20 (before 4:25)**: emergency only. If badly short (G < -10), FLEX → Kittle (+6.6)
   or Lamb (+11).
4. **~8:15 Sunday**: post-4pm → final rises were +32.7, +36.7, +29.6, +31.7 and +14.6. Use
   **+25 to +33**. Defaults left are Hampton + Henry (25.7), plus a 5-point buffer. **If our
   score − the live line is under ~10, FLEX → Higgins.** Otherwise hold the FLEX to Monday.
5. **MNF kickoff**: G = our score − the live line, with a Monday move of +12 to +16 plus a
   5-point buffer.
   - **G ≥ ~21**: punt both MNF slots (rostered deep LAC/BAL backups) and bank Henry.
   - **G 10-21**: Henry plays; punt the FLEX.
   - **G < 10**: Henry, and FLEX → Flowers (14.7) over Hampton.

### Thursday update (Wednesday practice, refreshed lines)

| Player | Report | Read |
| --- | --- | --- |
| **Keenan Allen** | **Traded to SF** (Nov 10) for a 2027 6th. Now WR38, 6.18, behind Evans/Deebo | **Out. WR2 → KC Concepcion Jr.** (see below). Josh Downs was also traded (to KC), so IND's passing game is thin. |
| **Kincaid** | Q, ankle, **Limited** Wed, 94.5% | Keep, subject to Friday's report and the 11:30 inactives (1:00 kickoff, verifiable). **Swap on a Friday DNP or Doubtful to Brenton Strange** (JAC @ TEN, 10.83, clean). Strange also breaks the BUF pair. Fannin (groin, Limited) and Hockenson (wrist, DNP) are flagged too, so they are not fallbacks. |
| Charbonnet | clean; 12.97 (up from 11.47) | Price is a pass-down complement (4-4-54 last week); Charbonnet had the 16 carries. Holds. |
| Henry | clean; 16.71 | Holds. |
| Young, Shough, Moore | clean | Hold. |
| Mahomes (anchor fallback) | Full Wednesday (elbow) | Still the SFLX fallback. |

**WR2 replacement.** The cheap band is thin and flagged:

| Option | Wk / ROS | Delta | Proj | Team implied | Status | Read |
| --- | --- | --- | --- | --- | --- | --- |
| **KC Concepcion Jr. (CLE)** | WR25 / WR28 | +3 | 10.22 | 18.5 | **clean** (hobbled off Sunday, returned, scored 64 yds) | **The pick.** Positive role-by-absence if Boston (toe) sits. |
| Denzel Boston (CLE) | WR22 / WR29 | +7 | 10.72 | 18.5 | **Q, toe, DNP, 65%** | Better on paper; flagged at 1:00. Take him over Concepcion only if Friday is Full. |
| Jakobi Meyers (JAC) | WR29 / WR38 | +9 | 10.75 | 28.5 | **Q, ankle, DNP, 57%** | Flagged; TEN pass D #30. |
| Adonai Mitchell (NYJ) | WR34 / WR48 | +14 | 9.60 | 21.0 | clean | 0-for-7 then 7-142-1; too volatile. |
| **Chris Olave (NO)** | **WR6** / WR10 | +4 | 16.88 | 25.5 | clean | Owner option, +6.7. It would be the week's anchor (from WR's spare), a QB-WR stack with Shough, and a third player in CAR @ NO. |

Concepcion matches Allen's projection (10.22 vs 10.45) at nil residual, so the structure
is unchanged and **Higgins stays the conditional SNF lever** rather than a commitment. The
case for Olave is the bust pattern: a 10-point WR is a ~6-point WR on recent form. But the
ladder already prices that in, through Higgins (17.56) at 8:15 with the 1:00 results known. CLE's QB is unsettled
(Watson in protocol, Sanders threw 297-2 last week), and that is Concepcion's main risk.
Both CLE QBs are known quantities.

**Board ~115.9** (Young 18.99, Shough 18.19, Moore 12.41, Concepcion 10.22, Kincaid 10.03,
Charbonnet 12.97, LAR 7.60, Hampton 8.79, Henry 16.71); **~124.7 with Higgins.**

**Lines moved slightly:** ARI 15.5 → **15.0** (LAR DST better), NO 25.0 → 25.5, CAR 23.5 →
23.0, CIN 26.5, BAL 21.5 / LAC 17.0 (MNF still thin). No pick changes on the EPA table.

### Owner call (Friday): TE Kincaid → George Kittle

Kittle is SF @ DAL at 4:25, TE3 weekly and ROS (delta 0), 16.06 projected, with SF implied 29.5. He is the week's
committed anchor, taken from TE's +4 spare. This bends the "bottom of the elite tier" rule:
every TE5-8 option was unusable (Likely TNF, LaPorta 9:30 with -3, Kraft -4, Fannin Q).
Bowers and McBride, the endgame TEs, stay banked. Kincaid's ankle and the BUF pairing both drop out. The TE
slot moves to 4:25, which adds a savings lever: if the 3:20 CT Sunday read is far clear, Kittle →
Darnell Washington (SNF) or Andrews (MNF). Higgins stays the conditional second anchor.

### Saturday check (week 10)

*(Dated wrong the first time. This was Saturday, Nov 14, not Sunday: the session clock was a
day ahead. Trust the owner's clock over the environment's.)*

- **All nine are clean on the final reports** (no designations): Young, Shough, Moore,
  Concepcion, Kittle, Charbonnet, LAR, Hampton, Henry. Higgins, Warren and Flowers (levers)
  are clean too.
- **Boston: Q (toe), DNP / DNP / Limited, 89%.** Expected to play, so Concepcion loses the
  role-by-absence bump. The Thursday trigger (swap to Boston only on a Full Friday) was not met.
  **Concepcion stays.**
- Lines Saturday: BUF 29.0, NO 25.5, CAR 23.0, CLE 18.0, SEA 23.5, ARI 15.0 (LAR DST),
  SF 29.5, CIN 26.5, BAL 21.5 / LAC 17.0.
- **Board: ~121.9** (Young 18.99, Shough 18.19, Moore 12.41, Concepcion 10.22, Kittle 16.06,
  Charbonnet 12.97, LAR 7.60, Hampton 8.79, Henry 16.71), about 1.20x a 102 line. **~130.7
  with Higgins.** App total: 118.1.

### Sunday morning (week 10, 10:45 CT)

- **Boston officially active** (news 10:36 CT). Concepcion stays; Boston playing takes
  away the role-by-absence bump.
- **Watson is back at QB for CLE** (same item): a known quantity, no change.
- No inactive news on any of the four 12:00 CT players (Young, Shough, Moore, Concepcion)
  and no new designations. Absence of news is not confirmation, so read the app's inactive
  flags before 12:00 CT.
- **Higgins is in the FLEX** (owner confirmed), so the travel default is set. Untouched
  lineup: ~130.7 projected.

### Sunday Q2 (12:00 CT games): ~20 behind the live line

Young 2.96, Shough -2.02 (INT, fumble), Moore 0.4, Concepcion 1.6: **2.94**, about 20 under a
live line of ~23. This is the expected shape: **~71 projected is still to come after noon**
(Charbonnet 13.0, LAR 7.6, Kittle 16.1, Higgins 17.6, Henry 16.7). Weeks 8 and 9 had 43 and
51 left at the same point. The line usually rises +50 to +60 from late-noon to final.

**Charbonnet swap plan (decide ~2:55 CT, before the 3:05 CT lock):**
- G better than about -10 → keep Charbonnet.
- G worse than about -10 → **Charbonnet → Jaylen Warren** (SNF, 16.3, +3.3). If a 7:15 CT
  look shows G ≥ ~12, Warren → Dowdle to save him.
- No check possible → keep Charbonnet. +3.3 does not justify RB10 from the short position
  without the noon result in hand.

Upgrade capacity is nearly exhausted: Warren (+3.3) is the only meaningful lever left.

### Sunday 1:56 CT (noon games in Q3): 12 against 40, G = -28

Worse than the -10 trigger, and too far for the last quarter of the noon games to close.
**Call: Charbonnet → Warren now** (SNF, 16.3), without waiting for 2:55.

Rough finish: ours ≈ 12 + ~8 more at noon + ~74 late = **~94**. Line ≈ 40 + ~9 to the end of
the noon games + 50-60 = **~99-109**. Slightly behind, not a collapse.

**Lever left: FLEX Higgins → Ja'Marr Chase (SNF, 20.75, +3.2).** That swaps WR9 for WR2 ROS,
so it costs a better asset for 3 points: last resort only. Decide at 7:15 CT. Remaining is
then Warren + Higgins + Henry = 50.6, against a post-4pm rise of +25-33 plus a 5-point buffer:
- G ≥ ~-12 → leave it.
- G < ~-12 → Higgins → Chase.
Lamb (3:25 CT, 20.74) is the same trade decided on worse information, so skip him.
Bowers (15.2) and McBride (15.2) are not upgrades on Kittle (16.1).

### Sunday 2:35 CT (noon games ending): 38 against 57.5, G = -19.5

The gap closed from -28 to -19.5: we gained +26 and the line +17.5. Still to come (with
Warren in): LAR 7.6, Kittle 16.1, Warren 16.3, Higgins 17.6, Henry 16.7 = **74.3 → ours
~112**. Line from a late-noon reading: +44.5 (week 9) to +60-65 (weeks 5-8), and this week's
Monday is thin, so **+45-60 → ~102-117, midpoint ~110**. **A coin flip, slightly favored.**
Charbonnet → Warren stands (G < -10). Chase at 7:15 CT stays the last resort (G < ~-12).
**Warren confirmed in the RB slot; Charbonnet unburned.** Noon players at 38.78 with ~9-13
minutes left (Young 5.58, Shough 3.8, Moore 19.4, Concepcion 10.0).

### Pre-MNF (week 10): 99.28 against 106.92, G = -7.64

Played: Young 8.1, Shough 11.0, Moore 19.4, Concepcion 11.7, Kittle 13.4, LAR ~15.0, Warren
9.1, Higgins 11.6. **Warren and Higgins combined for 20.7 on 34.2 projected**, and SNF is where the gap
stayed open. Only Henry (16.7 projected) is left, and he is already the best RB-eligible
player in LAC @ BAL (Hampton 8.8 is the alternative). **No decision remains: Henry plays.**

The Monday move is sized thin: +12-16, or +8-12 by the week 9 reading. Henry has to outscore
the move by 7.64, i.e. roughly 16-24 points. **An underdog, ~35-45%.** Henry's points are
partly in the move too, since teams near the cut hold him, so a Henry boom lifts the line
as well.

### Owner travelling Sunday: default committed, presence only saves

The ladder needs someone at 3:20 and 7:15 CT. Without that, the levers expire. Week 8's rule
applies: **without someone to pull the levers, committed points are worth more than the
saved asset.** So flip the default:

- **Saturday night: FLEX Hampton → Higgins (SNF).** The untouched lineup is then ~130.7
  (1.28x a 102 line) and needs nothing on Sunday. Kittle and Henry play by default.
- **Any check Sunday can only save an asset, never rescue a short read:**
  - ~7:15 CT, if our score is ≥ ~12 over the live line: Higgins → Hampton (bank Higgins).
  - After SNF (~10:45 CT), or Monday if free: Henry → a deep LAC/BAL backup only if G ≥ ~25.
    Otherwise leave it.
- 1:00 inactives can't be read on the move. All five 1:00 players are clean on the final
  report, so the residual risk is a surprise inactive, which is low.

General form: **when the owner will be absent for a window, set the default to the
committed (higher-points) choice and let presence be the thing that saves assets.** The
error to avoid is the reverse: a cheap default that needs a live intervention to reach the
line.

The MNF line does not move between the end of SNF and MNF kickoff, so the Monday call can
be made Sunday night after SNF if Monday is busy too.

### Checks before committing anyone

1. Wednesday-Friday reports: all nine, plus **Price** (Charbonnet's split), **Keenan
   Allen's** team (trade), Lamar/Huntley (Henry's game script), Higgins and Warren (the SNF
   levers).
2. Re-pull all boards Saturday, and re-run `./gy m 10 --refresh`.
3. Every lever name against `./gy l` before it goes on a list. Higgins, Warren, C. Brown,
   Flowers, Kittle, Lamb and Jeanty were all checked Tuesday.

## Week 10 result (2026)

**Survived.** Scored **118.28** against a final cut line of **114.54**, a margin of **+3.74**,
the thinnest of the season for the fifth week running (+20.6, +19.8, +9.4, +6.4, +3.7). Nine
burned, **90 on the season (QB 18, RB 24, WR 28, TE 10, DST 10)**, all recorded in
`data/used_players.json`. 179 teams remain; week 11 cuts 25.7%.

| Slot | Player | Pts | Proj | Window |
| --- | --- | --- | --- | --- |
| WR | DJ Moore (BUF) | **19.4** | 12.4 | 12:00 CT |
| RB | Derrick Henry (BAL) | **19.0** | 16.7 | MNF |
| DST | LA Rams | **16.0** | 7.6 | 3:05 CT |
| TE | George Kittle (SF) | 13.4 | 16.1 | 3:25 CT |
| WR | KC Concepcion Jr. (CLE) | 11.7 | 10.2 | 12:00 CT |
| FLEX | Tee Higgins (CIN) | 11.6 | 17.6 | SNF |
| SFLX | Tyler Shough (NO) | 9.98 | 18.2 | 12:00 CT |
| RB | Jaylen Warren (PIT) | 9.1 | 16.3 | SNF |
| QB | Bryce Young (CAR) | 8.1 | 19.0 | 12:00 CT |

The line jumped **25.4 points** from week 9 (89.1 → 114.54), the highest of the season. The
Tuesday plan (~102, worst ~108) was low by 6.5 even at the worst case. Final lines now run
89-115 with no trend. **Plan against the season high, not the mean.**

### What decided the week

- **Henry was the margin.** Pre-MNF the score was 99.28 against 106.92. He scored 19.0 (two
  TDs) against a Monday move of +7.62, and survived by 3.74. That is the week 6/7 lesson again:
  the last slot is a real player, not a punt.
- **Kittle over Kincaid was also the margin.** Kittle 13.4 against Kincaid 7.8: without the
  Friday owner call the week finishes 112.68 and is **cut by 1.86**. Spending the TE spare
  on the one usable elite TE was right.
- **The same-game QB pair busted together.** CAR @ NO finished **20-17**. Young 8.1 + Shough
  9.98 = **18.1 on 37.2 projected**. Tuesday's estimate (correlation adds only ~2-3% to the
  spread of the total) was right on average, but this is the downside landing: both slots
  missed by ~9 for one shared reason. Mahomes, the decorrelated alternative, scored **35.4**.
  Outcome bias is real here (Mahomes cost an elite QB), but the lesson stands: **in weeks
  that already project near the line, do not let two QB slots share one game script.** The
  doctrine's tie-break ("projecting clear → take the variance reduction") pointed this way,
  and it was overridden for cost.
- **The cheap 1:00 WR pattern broke.** Moore + Concepcion scored 31.1 on 22.6 projected.
  Weeks 7-9 had returned half. Treat the pattern as noise around a real risk, not a rule.
- **Charbonnet → Warren gained nothing.** Charbonnet 9.4 (20-94, no catches), Warren 9.1.
  The swap was +3.3 projected on paper and spent RB10 ROS from the short position instead of
  RB34. **A late swap that upgrades a cheap player to an expensive one for under ~5 points
  is not worth the asset.** The trigger (G < -10) was set before checking how small the
  upgrade was. Size the gain before writing the trigger.
- **SNF was weak:** Warren + Higgins 20.7 on 33.9 projected. Ja'Marr Chase (the last-resort
  lever) scored 34.1. The SNF lever existed, but the 7:15 CT read was not sent (owner
  travelling), so the default played. That is what the travel default was for.
- **Rams DST 16** (5 sacks, 2 INT, 6 allowed) against the lowest implied total on the slate.
  The DST rule (lowest opponent implied total first) keeps paying.

### Inventory and anchor budget after week 10

Week 10 spent **three** elite-tier pieces: Kittle (TE3), Higgins (WR9) and Warren (RB10).
Henry (RB18) was the planned decaying spend.

| Pos | Top tier left | Wk 14-17 need | Spare for wk 11-13 |
| --- | --- | --- | --- |
| QB | 10 of top 12 (Allen, Burrow, Purdy, Maye, Caleb Williams, Lawrence, Love, Goff, Mahomes, Stroud) | 8 | **+2** |
| RB | 7 of top 15 (Gibbs, Bijan, Cook, Swift, Irving, JT, C. Brown) | ~10 | **-3** |
| WR | 11 of top 15 (Chase, ARSB, Lamb, Nabers, Golden, C. Watson, Olave, London, Flowers, P. Washington, Collins) | ~10 | **+1** |
| TE | 7 of top 8 (Bowers, McBride, Loveland, Likely, LaPorta, Kraft, Fannin) | 4 | **+3** |

About three spares remain across three weeks, so **one anchor a week, from QB or TE only.**
RB is now 3 short of the endgame. **No RB from the top 15 goes in before week 14** unless
a week cannot be survived otherwise.

## Week 11 board (2026) — early-week pull, provisional

Cut 25.7% of 179 (46 reaped, 133 survive). Final lines: 101.16, 93.30, 100.80, 109.14,
89.1, 114.54. Week 10's lesson is to plan against the season high, so **plan against ~115,
worst case ~122** (≈12.8-13.5 per slot). Nine real starters. All boards PPR, pulled Nov 18
(UTC) before any practice report. Burned list: 90. Every name below was checked against it.

**All times ET from week 11 on**: the owner is back on Eastern (week 10's checkpoints were
in CT while travelling).

**Windows (ET, from `./gy m 11`).** Byes: **ATL, CLE, GB, LAR, NE, SEA**. **TNF** IND@HOU ·
**1:00** TEN@DAL, MIA@BUF, NO@CHI, ARI@KC, JAC@NYG, TB@DET, BAL@CAR · **4:05** NYJ@LAC ·
**4:25** LV@DEN, PIT@PHI · **SNF** MIN@SF · **MNF** CIN@WAS.

### Inventory recount: Maye is gone

**Drake Maye fractured his ankle** (Nov 15-16, "feared out for the season"), so he drops out
of the QB elite pool. That leaves 9 of the top 12 ROS (Allen, Burrow, Purdy, Lawrence, Caleb
Williams, Love, Goff, Mahomes, Stroud) against 8 needed for weeks 14-17.

| Pos | Spare elites for wk 11-13 | Read |
| --- | --- | --- |
| QB | **+1** (was +2) | No QB anchor this week. Spend the QB14-27 band: Nix, Ward, McCarthy, Penix, Mayfield, Darnold, Mendoza, Herbert. |
| RB | -3 | No top-15 RB. Spend RB16-35. |
| WR | +1 | 11 of the top 15 ROS left: Chase, Lamb, ARSB, Golden, Nabers, C. Watson, Olave, P. Washington, Collins, London, Flowers. |
| TE | +3 | Bowers, McBride, Likely, Loveland, Fannin, LaPorta, Kraft. The deepest spare. |

### Late-pool reinforcement capacity

| Window | Cheap default | Reinforcement (unburned) | Gain |
| --- | --- | --- | --- |
| 4:05 NYJ@LAC | Hampton (RB) | Hall (13.0, RB20 ROS) | ~+1 |
| 4:25 LV@DEN, PIT@PHI | Nix (SFLX) | Saquon (12.5), Jeanty (12.4), Bowers if healthy (bank) | ~0 |
| SNF MIN@SF | (nothing held) | Purdy (bank), A. Jones (9.1), Hockenson (8.9, TE10 ROS) | ~0 |
| MNF CIN@WAS | Diggs (FLEX), Okonkwo (TE) | **Ja'Marr Chase** (21.8, WR2 ROS) | **+8** |

**MNF is a rich pool this week**: CIN is implied 30.0 (total 53.5), with Burrow, Chase, Chase
Brown, Diggs and Okonkwo all live for the field. **Expect a Monday move of +18 to +23**, not
the thin +8 to +14 of weeks 8-10. The field will hold MNF slots, so we hold two.

The only real late reinforcement is Chase, and he is the endgame (WR2 ROS), not the bottom
of the elite tier. So unlike week 8, **buying the cushion late is the expensive path this
week**. The bottom-of-tier anchor gets committed at 1:00 instead.

### Working nine — exact player per slot, and when to set it

| Slot | Player | Wk | ROS | Delta | PPR proj | Window | Set it |
| --- | --- | --- | --- | --- | --- | --- | --- |
| QB | Cam Ward (TEN) | QB15 | QB21 | **+6** | 17.16 | 1:00 @ DAL | Sun 12:55 |
| RB | Emmett Johnson (KC) | RB16 | RB31 | **+15** | 12.64* | 1:00 vs ARI | Sun 12:55, **iff Walker OUT** |
| WR | Parker Washington (JAC) — the anchor | WR6 | WR11 | +5 | 15.40 | 1:00 @ NYG | Sun 12:55 |
| WR | Jordyn Tyson (NO) | WR18 | WR28 | **+10** | 9.79* | 1:00 @ CHI | Sun 12:55 |
| DST | Kansas City | DST1 | DST7 | +6 | 8.08 | 1:00 vs ARI | Sun 12:55 |
| RB | Omarion Hampton (LAC) | RB22 | RB28 | +6 | 12.29 | 4:05 vs NYJ | Sun 4:00 |
| SFLX | Bo Nix (DEN) | QB14 | QB16 | +2 | 18.51 | 4:25 vs LV | Sun 4:20 |
| FLEX | **held** — Stefon Diggs (WAS) default | WR17 | WR23 | +6 | 13.80 | **MNF** vs CIN | Mon 8:10 |
| TE | Chig Okonkwo (WAS) | TE11 | TE14 | +3 | 9.68 | **MNF** vs CIN | Mon 8:10 |

\*FantasyPros projections lag both ranks. Emmett Johnson went 22-101 plus 6-70-2 as the
workhorse last week; Tyson saw 13 targets (39% share). At rank-implied values (~14 and ~13)
the board is **~122**; on the raw projections it is **117.4**. **~130 with Chase at MNF.**
That is 1.02-1.06x on the defaults, the same thin range as weeks 8-10.

The 1:00 core is five slots, ~63-69, built on Ward's QB floor. Spends: one WR11 (the anchor,
from WR's +1), and nothing else inside a top tier (QB21, RB31, WR28, RB28, QB16, WR23, TE14).

**Correlation.** Emmett Johnson and the KC DST are the same team: a KC rout helps both. It is
accepted because the board projects near the line, where the doctrine takes ceiling. The
decorrelated swap is BUF DST (DST6 / DST16, +10, 7.96, MIA implied 14.5). Diggs and Okonkwo
are a WAS pair in MNF: mild. Ward and Nix are in different games (week 10's lesson).

### Why these, and the dependencies to re-grade

- **Ward**: DAL's pass D is #2 softest by EPA, TEN is implied 23.0 in the highest total on
  the slate (54.5). TEN has gone no-huddle (43% in one-score games since week 8, plays 54 →
  63.5), and Ward rushed for 41 and 39 yards in those two games. 28-39-231-2-1 last week.
- **Emmett Johnson is role-by-absence on Kenneth Walker** (groin). Walker sat week 10, and
  Rapoport "wouldn't be surprised" if he sits again (Nov 18). KC is a 16.5-point favorite
  implied 29.0, which favors a run-heavy script. **If Walker is active, Johnson is out.** The
  fallback is **Saquon** (4:25, RB22 ROS, PIT run D #4 softest; PHI implied only 17.0) or
  Jeanty (4:25, RB23 ROS, but 9 carries for 18 yards last week).
- **Parker Washington** is the week's anchor, taken from WR's spare. He is the only
  positive-delta WR at the bottom of the elite tier: WR6 this week, WR11 ROS (+5), 7-9-152-1
  last week, JAC implied 26.2 against NYG (#18 pass D). It beats the alternatives: Loveland
  spends the TE spare for 12.0, Mahomes spends the now-thin QB spare, and Chase spends the
  endgame.
- **Tyson**: 13 targets on 31 routes in week 10, with Olave at 12%. The usage is real (the
  Gadsden check passes). The risk is NO's implied 18.5 against CHI's #26 pass D, and a rookie
  who is "so-good-it's-unsustainable" by target rate.
- **KC DST**: ARI is implied **12.5**, the lowest on the slate, with Carson Beck at QB and the
  worst offense by EPA. DST1 weekly.
- **Hampton**: 22-105-1 on MNF; the Chargers finally gave him the backfield. NYJ run D #8
  softest. **NYJ's QB is unsettled** (Geno Smith ankle, tests clean; Klubnik if not), which
  helps the LAC script.
- **Nix**: LV pass D #5 softest, DEN implied 25.2, 20.4 points a game over his last three.
- **Diggs**: 27% target share since McLaurin went down; 6-10-86-1 last week. CIN is the
  #3 composite slot matchup and Diggs runs 55% of his routes from the slot.
- **Okonkwo**: 8 targets last week (left briefly with a back issue, returned), 20% share,
  64% of routes from the slot. Same slot matchup. Re-grade the back on Wednesday's report.

### Not taking, and why

- **TNF (IND@HOU)**: Stroud, Collins, JT, Montgomery (+15, Marks out), Tank Dell. Avoid.
- **Mahomes (QB3 / QB9, +6, 21.6)**: the QB spare is down to +1 after Maye. KC are 16.5-point
  favorites, and Mahomes has averaged 14.3 in games where KC was a touchdown favorite.
- **Loveland (TE5 / TE5, 0, 12.0)**: the owner option for TE (+2.4 over Okonkwo), from TE's
  +3 spare. Taking him gives up the second MNF slot.
- **Kincaid (TE7 / TE12, +5, 10.2)**: BUF implied 31.0 and MIA allows 83% completions to TEs,
  but he has seen **3 targets in each of his last three games** on a 50% route share. That
  fails the Gadsden check.
- **Likely (TE2 / TE4)**: elite TE in a tough matchup (JAC pass D #28).
- **Herbert (QB20 / QB27, +7, 16.6, 4:05)**: cheaper on ROS, but 12-18-129 last week and LAC's
  pass offense is the second-worst by EPA. The QB fallback if Ward or Nix draws a flag.
- **Flournoy (+16, 8.6)**: 13% target share; Pickens (37%) and Lamb are back. **Caleb Douglas
  (+26, 8.6)**: MIA implied 14.5 in a bottom-5 WR matchup.
- **Flowers (WR11 / WR15, +4, 15.2)**: the alternative anchor; same price tier as Washington
  on a worse team total (BAL 21.0).
- **Chase Brown (RB10 / RB12)**: inside RB's top 15, and RB is 3 short.
- **Bank on the shelf**: Allen, Burrow, Purdy, Lawrence, Caleb Williams, Goff, Gibbs, Cook,
  Swift (Monangai is back), Irving, Chase, Lamb, ARSB, Nabers, Olave, Bowers, McBride.

### Decision points

1. **Friday report**: **Walker** (decides Emmett Johnson), Okonkwo's back, Bowers (only
   matters if he would be considered), Geno Smith (LAC script). Re-pull boards Saturday and
   re-run `./gy m 11 --refresh`.
2. **11:30 Sunday**: inactives for the five-man 1:00 core. If Walker is active, RB1 →
   Saquon at 4:25.
3. **~4:00 and ~4:20**: Hampton and Nix play unless flagged. There is no 4:05/4:25 upgrade
   worth its cost, so these are not decision points unless someone is inactive.
4. **SNF**: nothing held.
5. **MNF kickoff**: G = our score − the live line. Defaults left are Diggs + Okonkwo (~23.5)
   against a Monday move of **+18 to +23** plus a 5-point buffer.
   - **G ≥ ~30**: punt Okonkwo (a rostered deep CIN/WAS backup), keep Diggs.
   - **G ~5-30**: both defaults play.
   - **G < ~5**: **FLEX Diggs → Ja'Marr Chase** (+8). It spends the endgame WR, so only here.
   Hand-check the teams around the cut for live MNF slots first. Expect two or more.

### Friday update (week 11)

Boards re-pulled and lines refreshed. **Nothing moves**: every pick held or rose.

| Player | Early week | Fri | Read |
| --- | --- | --- | --- |
| **Emmett Johnson** | RB16 | **RB5** | **Walker: DNP / DNP, 10% to play**, "trending towards missing a second straight game". The dependency is close to settled. Confirm at 11:30. |
| Cam Ward | QB15 | QB13 | Up |
| Bo Nix | QB14 | QB11 | Up |
| Okonkwo | TE11 | **TE8** | Not on the injury feed (last week's back issue did not carry over). Bowers has dropped off the weekly TE board. |
| Hampton | RB22 | RB21 | Geno Smith full Friday, so the Jets have their starter. Small cost to the LAC script. |
| P. Washington | WR6 | WR6 | Clean |
| Diggs | WR17 | WR18 | Thursday was a scheduled rest day, not an injury |
| **Tyson** | WR18 | WR19 | **New flag: Q, chest, Limit / Limit, 94%.** The market barely moved him. 1:00 kickoff, so read the NO inactives at 11:30. |
| KC DST | DST1 | — | ARI implied 12.5 → **12.0**. |

**Tyson's flag is not a reason to swap now.** The rule is to check the fallback first: the
clean 1:00 WRs are Flournoy (WR29) and Meyers (WR30), ten spots below him and ~9 projected. He
is the better play, so hold him and verify active. If he is **inactive at 11:30**, WR →
**Ryan Flournoy** (DAL vs TEN, implied 31.5). If he is active but listed limited in-game, keep
him.

### Sunday checkpoint (week 11): 1:00 games in Q3/Q4

**49.0 against a live line of 58.28, G = -9.3.** Ward 16.1 (Q3), Emmett Johnson 21.9 (20-81-1,
4-4-38, start of Q4), KC DST 9 (27-7, start of Q4), Tyson 2 (1-2-6, Q3). Walker sat and Tyson
was active, as planned.

**Kickoff correction: JAX @ NYG is a 4:25 game in the app**, not 1:00 as the nflverse feed
had it. Parker Washington is therefore still unlocked. Trust the app's kickoff over the feed.

This is the highest line seen at this point of a Sunday (weeks 8-10 read 40.04, 28.4 and ~40
at Q3). Rise from a Q3 reading to the final: +69 (week 8), +61 (week 9), +74.5 (week 10).
Four afternoon games, SNF and a rich MNF, so use **+61 to +75 → final ~119-133, midpoint
~126**. Ours: 49 + ~8 to finish the 1:00 games + Hampton 11 + Washington 15 + Nix 18.7 +
Diggs 12.7 + Okonkwo 9.6 (app) = **~124**. **A coin flip, slightly behind**, with the Monday
lever still to come.

**Call: no moves at 4:05 or 4:25.** Every afternoon upgrade costs more than it buys:
- Hampton → Chase Brown (MNF, +4.8): RB12 from the short position, under the 5-point bar.
- Nix → Burrow (+5): QB1, the endgame, decided on a 4:20 read.
- Washington is already the best 4:25 WR.

The lever is **Ja'Marr Chase for Diggs at MNF** (+9), decided with ~95% of the field's
scoring known. The MNF rule stands: **G < ~5 at kickoff → Chase.** Burrow (illness Thursday,
practiced Friday) is trending to play, which keeps Chase's ceiling intact.

**3:38 (1:00 games mid-to-late Q4): 51.12 against 63.36, G = -12.2.** Ward 16.82, Emmett
Johnson 24.3 (23-105-1, 4-4-38), KC DST 8, Tyson 2. Rise from a late-1:00 reading to the final:
+62 to +65 (weeks 5-8), +44.5 (week 9), +57 (week 10). Four afternoon games plus a rich MNF,
so **+55 to +65 → ~118-128, midpoint ~123**. Ours: 51 + ~3 + 67.1 (Hampton 11, Washington 15,
Nix 18.8, Diggs 12.7, Okonkwo 9.6) = **~121**. Still a coin flip, ~2 behind on the means.
**No moves**: the only pre-4:05 upgrade is Hampton → Chase Brown (+4.8, RB12 from the short
position), under the 5-point bar. Chase at MNF (+9) covers a ~2-point gap with room.

**Post-4pm (4:25 games in Q4): 96.92 against 89.52, G = +7.4.** Ward 22.22, Johnson 24.3,
Washington 18.4 (8-16-104, Q4 4:50), Hampton 10.3, Nix 11.7 (Q4 1:20), KC 8, Tyson 2.
**The app screenshot showed TE and FLEX empty**: Diggs and Okonkwo must be in those slots
before Monday 8:15, or they score zero. Post-4pm → final rises: +32.7, +36.7, +29.6, +31.7,
+14.6. SNF is MIN@SF (totals 21/24) and MNF is rich, so **+25 to +35 → ~115-125**. Ours:
~98 + Diggs 12.7 + Okonkwo 9.6 = **~120**. Coin flip. Nothing at SNF is worth a slot (A. Jones
9.1, Hockenson 8.9, Keenan Allen), so both open slots stay for MNF. Re-read before MNF kickoff.

**Owner question: Diggs + Okonkwo are both WAS. Worried?** Mildly, and it is priced:
- It is a WR-TE pair, not a QB pair, so the shared risk is WAS's pass volume, not one player's
  whole line. At a ~0.25 correlation the two-slot spread widens ~10% (≈9 → ≈10 points SD).
- The script favors both: CIN is a 6-point favorite (29.8 vs 23.8), so WAS should be throwing
  from behind, and both run most of their routes from the slot against a slot-soft defense.
- There is no clean TE swap. CIN's TEs project ~5, and Hockenson (SNF, 8.9) is TE10 ROS with
  a -11 delta. Spending a bank TE to remove a mild correlation is the wrong trade.
- **The pair breaks itself when it matters.** If the MNF read is short, Diggs → Chase, which
  leaves Okonkwo with an opposite-side receiver. If the read is comfortable, both play, and a
  slightly wider spread costs little with a cushion.

**4:25 games final: 96.62 against 93.6, G = +3.0.** Ward 22.22, Johnson 24.3, Washington 18.3
(8-17-103), Nix 11.5, Hampton 10.3, KC 8, Tyson 2. TE and FLEX are back in the app (Okonkwo,
Diggs). **Call: FLEX Diggs → Ja'Marr Chase**, whether or not SNF has been played yet:
- If this is the pre-MNF line: G = 3.0 < 5. Defaults (Diggs 12.6 + Okonkwo 9.6 = 22.2) against
  a Monday move of +18 to +23 land at **-2 to +7**. Chase (21.8) makes it **+6 to +16**.
- If SNF is still to come: it has added +5.8 to +17.8 to the line, so G at MNF kickoff would be
  about -15 to -3, and Chase is needed even more.

It spends the endgame WR (WR2 ROS), taking WR's spare to -1 after Parker Washington. Accepted:
this is the week-6/7/10 shape (last slot decides survival), and Chase is the only reinforcement
in the Monday game. Set it in the app now so it cannot be missed. Check CIN's inactives
(~6:45pm Monday): if Chase is inactive, put Diggs back.

## Week 11 result (2026)

**Survived.** Scored **115.32** against a final cut line of **113.04**, a margin of **+2.28**,
the thinnest of the season for the sixth week running (+20.6, +19.8, +9.4, +6.4, +3.7, +2.3).
Nine burned, **99 on the season (QB 20, RB 26, WR 31, TE 11, DST 11)**, all recorded in
`data/used_players.json`. 133 teams remain; week 12 cuts 29.3% (39 reaped, 94 survive).

| Slot | Player | Pts | Proj (app) | Window |
| --- | --- | --- | --- | --- |
| RB | Emmett Johnson (KC) | **24.3** | 20.3 | 1:00 |
| QB | Cam Ward (TEN) | **22.22** | 16.7 | 1:00 |
| WR | Parker Washington (JAC) | **18.3** | 15.1 | 4:25 |
| SFLX | Bo Nix (DEN) | 11.5 | 18.7 | 4:25 |
| TE | Chig Okonkwo (WAS) | 10.6 | 9.6 | MNF |
| RB | Omarion Hampton (LAC) | 10.3 | 10.9 | 4:05 |
| FLEX | Ja'Marr Chase (CIN) | 8.1 | 22.2 | MNF |
| DST | Kansas City | 8.0 | 10.2 | 1:00 |
| WR | Jordyn Tyson (NO) | 2.0 | 10.1 | 1:00 |

Final lines now: 101.16, 93.30, 100.80, 109.14, 89.1, 114.54, 113.04. Two weeks running at
~113-115, which is where the "plan against the season high" rule put it.

### What decided the week

- **The role-by-absence RB was the week.** Walker sat (DNP all week, 10%), and Emmett Johnson
  went 23-105-1 plus 4-4-38. Johnson + the KC DST (the same-team pair, taken for ceiling)
  scored 32.3 on 30.5 projected.
- **Ward was the 1:00 QB floor again**: 22.22 on 16.7, in the highest-total game on the slate.
- **Parker Washington paid as the anchor** (8-17-103). Seventeen targets is the usage the
  bottom-of-tier pick was buying.
- **The cheap 1:00 WR busted for the fourth time in five weeks.** Tyson 1-2-6 on 10.1
  projected, playing through a chest injury (Limit / Limit, 94%). His 13 targets the week
  before did not carry over, and a flagged rookie on a team implied 18.5 was the riskiest
  piece on the board. Weeks 7-11 in the WR21-45 band: 10.3, 6.8, 14.9, 31.1, 2.0. **Treat a
  cheap 1:00 WR as a ~half-projection player until a week says otherwise**, and do not add a
  status flag on top of it.
- **Chase did not gain anything.** Chase 5-9-31 for **8.1**; Diggs, the default he replaced,
  went 4-6-45 for **8.5**. With Diggs the week finishes 115.72, alive by 2.68. The swap cost
  0.4 points and the season's WR2.

### The Chase call, ex ante

The outcome does not make the call wrong. At the 4:25-final read (G = +3.0), with a Monday
move of +18 to +23 and ~10 points of spread on the last two slots plus the line:

| MNF choice | Mean margin | P(survive) |
| --- | --- | --- |
| Diggs + Okonkwo | ~+4.7 | ~68% |
| Chase + Okonkwo | ~+13.9 | ~92% |

About 24 points of survival probability for an endgame WR in a week cutting 26% is a trade the
doctrine takes. **But record the pattern:** four straight late swaps into bank pieces have
returned roughly nothing (week 8 Daniels over Darnold, week 9 Jefferson +1.5, week 10 Warren
-0.3, week 11 Chase -0.4), at a cost of QB11, WR13, RB10 and WR2 ROS. Each was right on its
own numbers. Four is a small sample, and single-game outcomes dwarf a +4 to +9 projected gap,
so the rule stands. What changes is the bar: from week 12, **price every late swap in
survival probability, not projected points**, and only spend a top-10 ROS piece when it moves
survival by ~15+ points. On this week's numbers that test still says Chase.

The Monday move (SNF + MNF combined, from the 4:25-final read) was **+19.44**, inside the
+18 to +23 range set on Tuesday from the size of the MNF pool. The pool-sizing method has now
called three Mondays correctly.

### Process notes

- **The nflverse schedule had JAX @ NYG at 1:00; the app had it at 4:25.** The error was in our
  favor (Washington stayed unlocked), but trust the app's kickoff for every slot, and check it
  when the board is built.
- **TE and FLEX showed blank in one Sunday-evening screenshot** and were back in the next. Check
  the lineup in the app before every lock, not only the players.

### Inventory and anchor budget after week 11

| Pos | Top tier left | Wk 14-17 need | Spare for wk 12-13 |
| --- | --- | --- | --- |
| QB | 9 of top 12 (Allen, Burrow, Purdy, Lawrence, Caleb Williams, Love, Goff, Mahomes, Stroud) | 8 | **+1** |
| RB | 7 of top 15 (Gibbs, Bijan, Cook, Swift, Irving, JT, C. Brown) | ~10 | **-3** |
| WR | **9 of top 15** (Lamb, ARSB, Golden, Nabers, C. Watson, Olave, Collins, London, Flowers) | ~10 | **-1** |
| TE | 7 of top 8 (Bowers, McBride, Loveland, Likely, LaPorta, Kraft, Fannin) | 4 | **+3** |

**WR is now short too.** The only spare left is TE (+3) and one QB. Weeks 12-13 anchors come
from TE first. Re-pull the ROS boards before trusting this table: ranks have moved every week.

## Week 12 board (2026) — Tuesday pull, provisional

Cut 29.3% of 133 (39 reaped, 94 survive). Final lines: 101.16, 93.30, 100.80, 109.14, 89.1,
114.54, 113.04. Two weeks at the season high and the cut % is up again, so **plan against
~118, worst case ~125** (≈13.1-13.9 per slot). Nine real starters. All boards PPR, pulled
Tuesday Nov 24 before any practice report except the Monday estimates. Burned list: 99. Every
name below, levers and fallbacks included, was checked against it.

**Windows (ET, from `./gy m 12`; confirm in the app — week 11's feed had one game wrong).**
No byes. **Wed 8:00** GB@LAR · **Thu 1:00** CHI@DET · **Thu 4:30** PHI@DAL · **Thu 8:20**
KC@BUF · **Fri 3:00** DEN@PIT · **Sun 1:00** TEN@JAC, NO@CIN, BAL@HOU, ATL@MIN, NYG@IND,
NYJ@MIA · **4:05** NE@LAC · **4:25** SEA@SF, WAS@ARI · **SNF** LV@CLE · **MNF** CAR@TB.

### The Thanksgiving shape: the reinforcement is at 1:00, not at night

Ten teams play Wednesday-Friday. That changes the ladder in two ways:

1. **Sunday 1:00 is now an informed decision point.** By 12:55 Sunday our own early slots and
   a good share of the field's early scoring are final. It is the first week the 1:00 window
   is decided with information rather than before it.
2. **The late pool is the thinnest of the season.** Every reinforcement after 1:00 is a bank
   piece or under the 5-point bar:

| Window | Cheap default | Reinforcement (unburned) | Gain |
| --- | --- | --- | --- |
| 4:05 NE@LAC | NE DST | nothing (Herbert concussion, DJ Uiagalelei likely starts) | 0 |
| 4:25 SEA@SF, WAS@ARI | Evans, Diggs | Purdy (17.8, QB3), McBride (15.9, TE2): endgame | ~+3 |
| SNF LV@CLE | Judkins | Jeanty (13.8, RB16); Bowers (14.7, TE1) only via FLEX | +0.3 |
| MNF CAR@TB | (nothing held) | Irving (19.0, RB9), Mayfield (15.2) | +3.8 |

**Expect a small Monday move (+8 to +12)**: CAR@TB offers the field only Irving and Mayfield.
So the cushion has to be bought by 1:00 Sunday, which is where the board is deepest.

### Inventory recount

| Pos | Top tier left (ROS) | Wk 14-17 need | Spare | Read |
| --- | --- | --- | --- | --- |
| QB | 9: Allen, Burrow, Purdy, Mahomes, Lawrence, C. Williams, Goff, Love, Stroud | 8 | **+1** | Spend it this week (see Lawrence). |
| RB | **6** of top 15: Gibbs, Bijan, Cook, Irving, C. Brown, Swift (JT fell to RB23) | ~10 | **-4** | The RB16-20 tier (Jeanty, Hall, Skattebo, Corum) is the endgame backfill. Prefer RB21+. |
| WR | 9 of top 15: Lamb, ARSB, Golden, C. Watson, Nabers, Olave, Collins, Flowers, London | ~10 | **-1** | No top-15 WR. Spend WR16+. |
| TE | 7 of top 9: Bowers, McBride, Likely, Loveland, Fannin, LaPorta, Kraft | 4 | **+3** | The anchor position. |

### Working nine — exact player per slot, and when to set it

| Slot | Player | Wk | ROS | Delta | PPR proj | Window | Set it |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WR | DeVonta Smith (PHI) | WR18 | WR28 | **+10** | 14.54 | **Thu 4:30** @ DAL | Thu by 4:25 |
| QB | **Trevor Lawrence (JAC)** — anchor, the QB spare | QB3 | QB6 | +3 | 22.27 | Sun 1:00 vs TEN | Sun 12:55 |
| SFLX | J.J. McCarthy (NYG) | QB19 | QB18 | -1 | 17.25 | Sun 1:00 @ IND | Sun 12:55 |
| RB | Cam Skattebo (NYG) | RB16 | RB18 | +2 | 16.61 | Sun 1:00 @ IND | Sun 12:55 |
| DST | New England (vs Uiagalelei) | DST15 | DST14 | -1 | 7.03 | 4:05 @ LAC | Sun 4:00 |
| WR | Stefon Diggs (WAS) | WR21 | WR23 | +2 | 13.66 | 4:25 @ ARI | Sun 4:20 |
| FLEX | ~~Evans~~ **Denzel Boston (CLE)** (owner check: Evans's WR matchup) | WR29 | WR27 | -2 | 11.58 | **SNF** vs LV | Sun 8:15 |
| RB | Quinshon Judkins (CLE) | RB21 | RB28 | **+7** | 13.49 | **SNF** vs LV | Sun 8:15 |
| TE | ~~Fannin~~ **Colston Loveland (CHI)** — anchor, from TE's +3 (owner check below) | TE4 | TE5 | +1 | 12.27 | **Thu 1:00** @ DET | Thu by 12:55 |

**Projected ~128.7 (~1.09x a 118 line)**, the widest projected cushion since week 6. Committed
before Sunday afternoon: D. Smith, Loveland and the 1:00 trio, ~83. Two slots at SNF (Judkins,
Boston). **Two anchors** (Lawrence,
Loveland), which the budget allows: QB's +1 goes to 0, TE's +3 goes to +2, leaving one TE
anchor for week 13 and one TE as insurance. Nothing from the top 15 at RB or WR.

**Correlation.** Two mild same-team pairs: McCarthy + Skattebo (NYG, QB-RB) and Judkins + Boston
(CLE, RB-WR). The two QBs are in
different games (week 10's lesson). The decorrelated
swap for the NYG pair is SFLX → **Baker Mayfield** (MNF, 15.19, plantar fasciitis, CAR pass D
#13): -2.1 projected, and it buys back a Monday slot that this week can only save, not
reinforce.

### Why these, and the dependencies to re-grade

- **Lawrence is the week's QB spot**: JAC implied **31.0**, the highest on the slate, against
  TEN's #2-softest pass D. 352-3 against the same Titans in week 10. The week 13 schedule has
  no comparable elite-QB matchup (Allen @ NE #8, Goff @ ATL #15, Love @ NO #12), so the spare
  is worth more now than next week. Decided at 12:55 Sunday with the Thursday result known,
  so it can still be withheld (McCarthy to QB, Mayfield to SFLX).
- **McCarthy**: NYG's starter, IND pass D #14 (corrected Wed: #21 was NYG's own D), NYG implied 24.0. 18-38-173 last week is a
  floor game; the slot is a QB floor at 1:00. No role dependency.
- **Skattebo**: NYG's workhorse (18 carries, 2 TDs in week 10; 14-34 plus a lost fumble against
  JAC's front last week). IND run D **#4 softest** (corrected Wed: #22 was NYG's own D). Hamstring is behind him (full practices).
- **D. Smith**: full on Monday's estimate (hamstring cleared). DAL pass D is #3 softest.
  The risk is **Joe Milton** (11-22-141 last week) and PHI's 19.5 implied total. He is the only
  pre-Sunday commit, chosen because no Sunday WR outside the top 15 comes within 3 points.
- **Diggs**: ARI is the **#1 softest pass D** by EPA; WAS implied 24.0. 6 TDs in 9 games. But
  the WR-specific grade is only **2.2 stars (rank 21)**: ARI's EPA softness is not all against
  receivers. He stays (the next cheap WR is 2.6 points lower), but he is not the lock he looked.
- **Boston (FLEX), replacing Evans.** See the owner check below.

### Owner check (Tuesday): Evans into Seattle

The owner's worry was that Seattle is the best defense against WRs and the data had not caught
up. **The data had caught up; the board was reading the wrong number.** FantasyPros' WR
strength of schedule rates SF's WRs **1.0 star, 31st of 32** this week. The EPA table had SEA
as the #17 pass D, which is team-level: it mixes coverage of WRs, TEs and backs. A bottom-3
matchup for a player's job is the veto in "Matchups from current-season EPA" (rule 3), and
Evans also played only 43% of snaps in his first game back from the Achilles.

| Option | Proj | Wk / ROS | WR matchup | Targets/game, recent | Window |
| --- | --- | --- | --- | --- | --- |
| Mike Evans (SF) | 12.62 | WR13 / WR21 | **1.0★, #31** | 7 (one game back) | 4:25 |
| **Denzel Boston (CLE)** | 11.58 | WR29 / WR27 | **5.0★, #4** | 7.0 (3 games) | **SNF** |
| Jakobi Meyers (JAC) | 11.02 | WR32 / WR41 | 5.0★, #1 | 6.25 (4 games) | 1:00 |

**Boston gets the FLEX.** He is within 1.1 projected points, cheaper on ROS, has the most
targets of the three, has a top-4 WR matchup, and moves the slot to SNF. The toe that cost him
two practices in week 10 is off the report. Meyers grades best on matchup and JAC's 31.0
implied total, but he would stack with Lawrence and his usage is "every other week". He is the
fallback if Boston draws a flag.

**Lesson: for WR and TE matchups, read the position-specific strength of schedule, not the
team pass-D EPA.** `./gy m` is team-level. Check `get_schedule_and_strength` by position for
any pass-catcher whose matchup is part of the case.
- **Judkins over Hall** (equal projections, 13.49 / 13.52): Judkins is RB28 ROS, Hall RB17,
  and the RB16-20 tier is the endgame backfill. Spend the less settled role (Sampson takes
  passing work) and bank the workhorse. Hall is the fallback.
- **Loveland**: 50+ yards in four of his last five; 9 targets in his last two games (Fannin: 11).
  CHI @ DET is the highest total on the slate (55.5, CHI implied 29.0) and DET is the #7-softest
  pass D. Not on the injury report.
- **NE DST**: Herbert is in concussion protocol and "unlikely to play" (Nov 23); Uiagalelei
  has 7 career attempts and LAC is already the weakest offense by EPA. **WAS DST** (DST8 /
  DST27, +19, ARI implied 16.5, Beck back injury) is the alternative. Re-run the lines
  Saturday and take whichever opponent's implied total is lower.

### Not taking, and why

- **Saquon (Thu, +11)**: Q, neck, limited, and he left last week with an arm injury. A flag on
  the earliest lock of the week.
- **Milton (Thu, QB29, 16.04)**: would stack with D. Smith on a team implied 19.5.
- **Darnold (4:25, 14.83)**: SF pass D #30, a veto.
- **Mendoza (SNF, 14.75)**: rookie, sacked 11 times in two starts.
- **Herbert**: concussion. **Richardson (14.11)**: same game as McCarthy.
- **Likely (TE3 / TE4)**: the third NYG piece and a better TE than the anchor needs to be.
- **Fannin (SNF, TE6, 12.28)**: lost the tiebreak to Loveland (owner check below).
  **LaPorta (Thu, Q ankle) / Kraft (Wed, 10.0)**: flagged, or two points lower.
- **Hockenson (TE7 / TE12, +5)**: ATL pass D is #32, a veto.
- **Strange (TE15, 10.1)**: the cheap TE if the anchor is declined; three quiet weeks running.
- **Jeanty (RB16), Hall (RB17)**: endgame backfill. **JT (RB23, 15.2)**: IND benched Jones for
  Richardson and JT had 27 yards on 15 touches last week.
- **Meyers (1:00, JAC vs TEN, 11.0)**: the WR fallback; "every other week" usage behind P. Washington.
- **MIN DST (DST1 / DST1)**: the delta-0 elite unit. **DEN DST**: negative delta, and Friday.
- **Bank on the shelf**: Allen, Burrow, Purdy, Mahomes, C. Williams, Goff, Love, Stroud, Gibbs,
  Bijan, Cook, Irving, C. Brown, Swift, Lamb, ARSB, Golden, C. Watson, Nabers, Olave, Collins,
  Flowers, London, Bowers, McBride, Likely, Loveland.

### Decision points

1. **Thursday ~11:30**: CHI inactives (Loveland locks at 1:00). If he is out, TE → Fannin (SNF).
   **Thursday ~3:00**: PHI inactives (D. Smith locks at 4:30). If he is out, WR → Meyers (1:00)
   or Boston (SNF). If the owner is away Thursday, set both Wednesday night.
2. **Sunday 11:30**: inactives for Lawrence, McCarthy, Skattebo.
3. **Sunday 12:55 — the week's real decision.** Log the live line and our score (D. Smith
   only). There is no ratio for a post-Friday line yet, so this is directional. Lawrence plays
   by default. Withhold him only if the owner wants the QB spare for week 13; then McCarthy
   moves to QB and SFLX → Mayfield (MNF).
4. **~4:00 / ~4:20**: NE DST and Diggs play unless flagged. No upgrade here clears the
   bar (Purdy and McBride are endgame).
5. **~8:15 Sunday**: Judkins and Boston play. Nothing at SNF reinforces them (Jeanty +0.3). If Boston is a late scratch, FLEX → Fannin or Jeanty (same game).
6. **MNF**: nothing held. Log the pre-MNF line and rank.

### Owner check (Tuesday): were the Wednesday-Friday games actually weighed?

The owner's challenge: the board looked Sunday-heavy. The first write-up showed only the
winners. Here is every early-window player who could start for us, against the Sunday pick he
would replace. A Thursday player lacks only the late look, and this week that look is worth
little: no late reinforcement clears the bar, and the one savings lever at stake (withhold the
TE at SNF if G ≥ 25) has not been triggered since week 5.

| Slot | Best Wed-Fri option | Proj | Wk / ROS | Sunday pick | Proj | Wk / ROS | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| QB spare | Allen (Thu) 20.8 · C. Williams (Thu) 19.0 · Goff (Thu) 18.5 · Mahomes (Thu) 18.5 · Love (Wed) 15.9 | — | elite | Lawrence | 22.27 | QB3 / QB6 | **Sunday**: +1.5 over the best, and the best matchup |
| SFLX | Joe Milton (Thu) | 16.04 | QB26 / QB29 | McCarthy | 17.25 | QB19 / QB18 | **Sunday**: Milton has 9.75 a game in two starts with **10 sacks**, PHI implied 19.5, and he would stack with D. Smith |
| RB | Saquon (Thu) | 13.31 | RB14 / RB25 | Judkins | 13.49 | RB21 / RB28 | **Sunday**: equal points, but Saquon is Q (neck, plus an arm injury last week) and pairs with D. Smith |
| RB | Corum (Wed) | 11.67 | RB17 / RB20 | Judkins | 13.49 | RB21 / RB28 | **Sunday**: Corum is hot (28-158-2 in two games) but RB20 is endgame backfill, and he projects 1.8 lower |
| WR | **D. Smith (Thu)** | 14.54 | WR18 / WR28 | Meyers | 11.02 | WR32 / WR41 | **Thursday**, already in |
| WR/FLEX | Odunze (Thu, CHI 29.0) 10.85 · Waddle (Fri) 10.74 · Flournoy (Thu) 9.13 | — | WR30 / WR31 / WR37 | Evans | 12.62 | WR13 / WR21 | **Sunday**: Evans is +1.8 and a +8 delta; Odunze and Waddle are negative deltas |
| **TE** | **Loveland (Thu)** | 12.27 | TE4 / TE5 | Fannin | 12.28 | TE8 / TE6 | **Thursday**, see below |
| DST | Denver (Fri, PIT 17.2) | 7.50 | DST5 / DST3 | New England | 7.03 | DST15 / DST14 | **Sunday**: Denver is a -2 delta on a unit that ranks DST3 ROS. Never buy a negative delta at DST |

Banked and not considered at any price: Gibbs, Cook, Swift, Lamb, ARSB, Golden, C. Watson, and
the four elite QBs above.

**The one flip: TE Fannin → Loveland.** The two are a dead heat on points (12.27 / 12.28) and
the same price (TE5 / TE6 ROS), so the matchup tiebreak decides it. It goes to Loveland on
every key: implied total (CHI **29.0** against CLE 23.0), opponent pass D (DET #7 against LV
#22), and delta (+1 against -2). Target volume is a wash (4.5 against 5.5 a game over the last
two). Fannin's only edge was the SNF window, and this week that window's lever is worth almost
nothing. The swap also breaks the Judkins-Fannin CLE pair. Cost: one fewer late slot (Judkins
alone at SNF), accepted because the late pool cannot reinforce anyway. Benefit: more points are
already final when the 12:55 Lawrence decision comes.

**General form: in a week whose late windows cannot reinforce, the kickoff window stops being
a tiebreaker.** Compare early-week players on points, price and matchup like anyone else.

### Tuesday evening update

- **Boston: DNP Tuesday (toe)** (news 18:18 UTC Nov 24). The same toe cost him two practices in
  week 10, and he then caught 1 of 2 targets. CLE plays SNF, so there is time. **Swap rule:** if
  Boston has not practised by Friday's report, or carries a Q into the weekend, FLEX → **Meyers
  before 1:00 Sunday**. Meyers locks at 1:00 and Boston's status settles only at SNF, so this is
  decided on the report, not on inactives. If Boston is a surprise SNF inactive, FLEX → Fannin or
  Jeanty (same game).
- Rankings barely moved (same-day pull): Evans WR13 → WR15, Diggs WR21 → WR23, Boston WR29 →
  WR28, Meyers WR32 → WR31, D. Smith WR18 and Loveland TE4 unchanged. No other practice reports
  yet; Herbert still expected out.

### Wednesday update

- **No new practice reports** for any of the nine (Wednesday's posts come in the afternoon).
  Loveland and D. Smith are not on the Thursday teams' injury feeds. Boston's Tuesday DNP stands;
  the Friday rule (Meyers before 1:00 if he hasn't practised or carries a Q) is unchanged.
- **Projections refreshed** (FP PPR): Lawrence 23.02 (+0.75), D. Smith 15.05 (+0.51), McCarthy
  16.81, Skattebo 16.65, Judkins 13.67, Diggs 13.48, Loveland 11.86 (Fannin 11.67, still behind),
  Boston 11.20, NE DST **7.82** (up from 7.03, now the top DST projection: Uiagalelei priced in).
  **Board ~129.6**, unchanged.
- **DST is now a coin flip.** NE 7.82 against WAS 7.75. The nflverse lines have ARI at 17.2 and
  LAC still at 18.5, which looks like it has not priced Herbert out yet. Keep NE; re-check
  Saturday and take WAS only if ARI's total is clearly the lower one.
- **Matchup misread corrected.** The Tuesday board quoted NYG's own defense ranks for the IND
  matchup. IND is the #14 pass D (not #21) and the **#4-softest run D** (not #22). Both NYG
  picks are better spots than written, Skattebo especially.

### Friday update: Loveland carted off, Boston out, Diggs flagged

- **Loveland: -0.5.** One catch for 5 yards and a fumble, then carted to the locker room with a
  knee injury in the first half (Schefter, Nov 26). Burned (100 on the season). The anchor cost
  ~12 projected points on the earliest lock of the week. TE elite stock left: Bowers, McBride,
  Likely, Fannin, LaPorta, Kraft (6 for 4 endgame starts, spare +2).
- **D. Smith**: no week 12 stat row in the feed yet (it is dated Nov 26). Confirm his score in
  the app.
- **Boston: Q, DNP / DNP, 36%**, and the report now lists a hamstring/quad as well as the toe.
  The Friday swap rule is met early. **FLEX → Fannin (SNF), held as a lever.** The FLEX can take
  any position, so it stays open through MNF: at ~8:15 Sunday choose Fannin (11.7), Jeanty
  (13.6, RB16), or Bowers (14.7, TE1, emergency only), or move it to an MNF player (Irving
  19.0, RB9, emergency only).
- **Diggs: Q, personal (not an injury), DNP Wednesday, no practice Thursday** (holiday). 4:25
  kickoff, so his inactive call (~2:55) comes after the 1:00 lock. **Rule:** if Friday's or
  Saturday's report still has him away, WR → **Meyers before 1:00** (Q ankle, limited x2, 98%,
  playing through it all season). If he is a surprise inactive at 2:55, WR → Evans (4:25).
- **Herbert: DNP / DNP, 9.5%.** NE DST holds.

**Board now ~117.6** (with D. Smith at his 15.05 projection) against a ~118 plan line. The
cushion is gone, so the doctrine's tiebreak flips to ceiling, and the 12:55 decision gets a real
lever:

**12:55 Sunday: SFLX McCarthy → Joe Burrow** (CIN vs NO, 1:00, 24.8 projected, CIN implied 30.2,
**+8**) if our score − the live line is **under ~-10**. It costs an endgame QB (8 elite left for
8 endgame starts after Lawrence, so 7), which in one of weeks 14-17 means a ~16-point QB in
place of a ~20-24 one. Only worth it if this week is actually at risk. Stroud (+3.6, QB10) is
the cheaper version, but +3.6 is under the 5-point bar.

### Post-Thursday reading: 39.1 against 39.1, G = 0

**D. Smith 39.6** (9-12-186-2, read with PHI @ DAL in Q4 3:23; 30-38 at the time). Loveland
-0.5. **Our score 39.1, live line 39.1.** We are sitting exactly on the cut, which reads worse
than it is:

- **Rank after Thursday measures slots spent, not position.** We have used 2 slots; we hold 7,
  projecting **~101** on the app's numbers (Lawrence 22.5, Skattebo 17.3, McCarthy 16.2, Diggs
  12.7, Judkins 12.5, Fannin ~11.5, NE 8.4). Finish **~140**.
- The cut team reached 39.1 in a high-scoring early slate (CHI @ DET 39-35, PHI @ DAL 30-38),
  which is ~2.5 slots at ~15. Its other ~6.5 slots at ~12.5 put the final line near **~120**,
  a touch above the ~118 plan because the Thanksgiving games ran hot. Margin on the means:
  **~+20**. D. Smith's +25 over projection more than repaid Loveland's -12.
- **So no Burrow.** The 12:55 rule (G < -10) is nowhere near met. Re-read at 12:55 anyway.
- First Thanksgiving reading for the log: post-Thursday line 39.1. Log the post-Friday line
  (DEN @ PIT) and the final, to size this shape next year.

### Saturday: final reports in; WR Meyers, FLEX Diggs, Fannin back on the shelf

Final reports and refreshed lines (Nov 28):

- **Parker Washington OUT** (JAC). **Meyers is off the injury report** and becomes JAC's WR1
  against TEN, the #1 WR matchup, JAC implied 31.2. Projection 10.65 → **13.31**. This is
  positive role-by-absence on a settled absence (ruled out on the final report).
- **Boston: Q, DNP all week, 22%, "not expected to play"** (Nov 27). Out of the plan.
- **Diggs**: off the final report (the "personal" Q is gone), 12.68. No news confirming his
  return to practice, so read WAS's inactives at ~2:55.
- **Herbert OUT; LAC implied 15.8**, the lowest on the slate. **NE DST locked** (7.69 against
  WAS 6.78).
- Lawrence 21.89 (down 1.1 without P. Washington). Fannin 11.84, Jeanty 13.87.

**New arrangement: WR Meyers (1:00), FLEX Diggs (4:25).**

| Option | WR | FLEX | Proj | Cost |
| --- | --- | --- | --- | --- |
| Before | Diggs | Fannin | 24.52 | TE spare (TE6) |
| **Now** | **Meyers** | **Diggs** | **25.99** | WR41 + WR23, nothing scarce |

+1.5 projected, and **Fannin goes back on the shelf** (TE spare stays at +2 for week 13). Diggs
in the FLEX keeps his personal-absence risk covered: FLEX takes any position, so if he is a
surprise inactive at ~2:55, FLEX → Jeanty (13.9) or Fannin (11.8) at SNF. Meyers stacks with
Lawrence (QB-WR2); accepted because the cushion is ~+20 and it is the cheaper arrangement.

**Board: 39.1 banked + ~102.2 to play = ~141.3.** No Burrow unless 12:55 reads G < -10.

### Sunday morning: 42.5 against 43.0, G = -0.5; no changes

- Post-Friday line **43.0** (post-Thursday 39.1; DEN @ PIT added +3.9). Our 42.5 = D. Smith
  43.0 final, Loveland -0.5.
- No Sunday-morning news on any of the seven; Meyers, Likely and Diggs all off the final
  report. Diggs still has no item confirming his return, so read WAS's inactives at ~2:55.
- Remaining: Lawrence 21.9, McCarthy 16.7, Skattebo 16.4, Judkins 13.5, Meyers 13.3, Diggs
  12.7, NE DST 7.7 = **~102 → ~144**. The cut team at 43 has ~6 slots left at ~12.5 → **~118-123**.
  **Margin ~+20.** G = -0.5 is far from the -10 Burrow trigger: **no 12:55 move**.

**Confirmed in the app before 1:00 (owner):** WR Meyers, FLEX Diggs, Boston out. The app had
still shown the Friday lineup (Diggs at WR, Boston at FLEX) on Sunday morning; the week 11 lesson
(check the lineup in the app, not only the players) caught it again.

### Sunday late 1:00 (Q4 ~8:00): 88.9 against 79.5, G = +9.4

Lawrence 15.28 (Q4 7:28, JAX 34-20), McCarthy 12.34, Meyers 12.0 (6-7-60), Skattebo 6.8
(12-48, Q4 8:29), plus D. Smith 43.0 and Loveland -0.5. **Diggs shows no inactive tag in the app**
after WAS's inactives posted: active, FLEX stays.

Left: NE DST 8.7, Diggs 12.6, Judkins 12.8 (app) + ~3 to finish the 1:00 games = **~38 → ~127**.

The usual late-1:00 → final rise (+44.5 to +65) does not apply this week: the field spent ~3 slots
Wednesday-Friday, so a team on the line now has only ~2-3 slots left after 1:00. At ~12 each,
**+25 to +40 → final ~105-120.** Margin on the means **~+7 to +22**. No reinforcement needed, and
the only late swap (Judkins → Jeanty, +1) is not worth an RB16. **No moves.**

### Post-4pm, pre-SNF: 115.44 against 103.36, G = +12.1

Finals: Lawrence 16.42 (25-31-258-1, JAX 37-20), McCarthy 12.62, Skattebo 7.3, Meyers 12.0,
Diggs 13.6 (7-7-66), NE DST 11 (35-10 at LAC), D. Smith 43.0, Loveland -0.5. Judkins (SNF, 12.9)
is the only slot left.

Remaining field scoring is SNF (LV @ CLE: Jeanty, Bowers, Fannin, Judkins, Mendoza) and a thin
MNF (Irving, Mayfield). Expected move **+8 to +15 → final ~111-118.** Ours with Judkins: **~128**,
margin ~+10 to +17. Punting Judkins would leave 115.44 against ~111-118: a coin flip, and far
under the 1.32 punt bar (103.36 × 1.32 = 136). **Judkins plays; no other move.**

Thanksgiving-week checkpoint series for the log: post-Thu 39.1, post-Fri 43.0, late-1:00 79.5,
post-4pm 103.36.

### Post-SNF: 124.04 against 116.96, G = +7.08, all nine played

Judkins 8.6 (12-42, 2-2-24) in a 16-13 game. **SNF moved the line +13.6** (103.36 → 116.96),
the top of the +8 to +15 range set for SNF *and* MNF combined. **The Sunday-evening estimate
was wrong**: it assumed the field had ~2-3 slots left after the 1:00 games because it spent ~3
on Thanksgiving. The field held late slots anyway.

Nothing is left to decide: every slot has played. Survival now rests on the MNF move (CAR @ TB)
staying under **+7.08**. Every logged Monday move has been larger: 9.6, 12.2, 17.9, 22.3, 18.9,
22.6, 13.9, 8.8, 7.6 (smallest, week 10). And the MNF pool is thin only by *our* burn list: for
the field, CAR @ TB still offers Hubbard, McMillan, Young, Irving, Mayfield, Egbuka and both DSTs.
**Read: an underdog on the line alone.** The real test is the hand count: how many teams between
the line and us still hold a Monday player.

**Rank test with the hand count (owner, pre-MNF): rank 82 of 133, cut after 94.** To be cut,
13 teams below us must finish above 124.04. Owner's sample: ~4 of 10 teams between us and the line
still hold a Monday player; ~5 of 10 just below the line do.

| Group | Teams | Holding MNF | Need | P(pass us) | Expected passers |
| --- | --- | --- | --- | --- | --- |
| Between us and the line (83-94) | 12 | ~5 | 0-7 | ~0.75 | ~3.7 |
| Just below (95-104) | 10 | ~5 | ~7-13 | ~0.5 | ~2.5 |
| Middle (105-115) | 11 | ~5.5 | ~13-20 | ~0.25 | ~1.4 |
| Deep (116-133) | 18 | ~9 | 20+ | ~0.08 | ~0.7 |
| **Total** | | | | | **~8.3 of the 13 needed** |

Independent outcomes would make that ~95% safe. They are not independent: every Monday player
comes from one game. In a CAR @ TB shootout the pass rates rise to ~0.9 / 0.8 / 0.5 / 0.2 and the
expected count reaches ~12-13, a coin flip. **Read: ~80-85% to survive**, and almost all the risk
is a high-scoring Monday night. The rank test with a hand count reads very differently from the
line alone (an underdog). Week 3's lesson again: count live slots around the line.

### Checks before committing anyone

1. Wednesday-Friday reports: **Loveland** (Thursday 1:00 lock), **Evans** (Achilles, snap
   share), **D. Smith** (hamstring), **Herbert** (decides NE DST), **Beck** (WAS DST),
   Skattebo, Judkins.
2. Re-pull all boards Wednesday night (D. Smith locks Thursday) and Saturday; re-run
   `./gy m 12 --refresh` Saturday.
3. Every lever name against `./gy l` before it goes on a list.

## Week 12 result (2026) — eliminated

**Cut by 1.70.** Scored **124.04** against a final line of **125.74**, the season high. 108 burned.
Thanksgiving week, 29.3% cut (39 of 133).

| Slot | Player | Pts | Proj (FP, Sat) | Window |
| --- | --- | --- | --- | --- |
| WR | DeVonta Smith (PHI) | **43.0** | 15.1 | Thu 4:30 |
| QB | Trevor Lawrence (JAC) | 16.42 | 21.9 | 1:00 |
| FLEX | Stefon Diggs (WAS) | 13.6 | 12.7 | 4:25 |
| SFLX | J.J. McCarthy (NYG) | 12.62 | 16.7 | 1:00 |
| WR | Jakobi Meyers (JAC) | 12.0 | 13.3 | 1:00 |
| DST | New England | 11.0 | 7.7 | 4:05 |
| RB | Quinshon Judkins (CLE) | 8.6 | 13.5 | SNF |
| RB | Cam Skattebo (NYG) | 7.3 | 16.4 | 1:00 |
| TE | Colston Loveland (CHI) | **-0.5** | 11.9 | Thu 1:00 (carted off, knee) |

Line by checkpoint: post-Thu 39.1, post-Fri 43.0, late-1:00 79.5, post-4pm 103.36, post-SNF
116.96, **final 125.74**. Rise from post-4pm: **+22.38** (SNF +13.6, MNF +8.78).

### Every path that would have survived (needed +1.71)

| Alternative | Actual | Ours | Gain | When it was decided |
| --- | --- | --- | --- | --- |
| TE Fannin, not Loveland | 10.9 | -0.5 | **+11.4** | Tuesday (my flip, on the matchup tiebreak) |
| RB Irving for Judkins at MNF | 29.7 | 8.6 | **+21.1** | Sunday ~8:15 (I advised against) |
| RB Jeanty for Judkins at SNF | 13.8 | 8.6 | +5.2 | Sunday ~8:15 (dismissed: +1 projected, RB16) |
| SFLX Burrow for McCarthy | 19.1 | 12.62 | +6.5 | Sunday 12:55 (rule G < -10 not met) |
| SFLX Mayfield for McCarthy | 16.9 | 12.62 | +4.3 | Tuesday (rejected for -2.1 projected) |

Decisions that were right: Evans → Boston → Diggs/Meyers (Evans scored 5.9), Judkins over Hall
(2.3), NE DST (11), Lawrence over McCarthy-plus-Mayfield.

### What actually decided it

1. **The Sunday-evening line estimate was wrong, and it was the error that cost the season.** At
   the pre-SNF read (115.44 against 103.36, G = +12.1) the estimate for SNF + MNF was **+8 to +15**,
   on a new theory: the field spent ~3 slots on Thanksgiving, so it had few left at night. The
   logged history said otherwise: post-4pm → final had run +29.6 to +36.7 (weeks 5-8), +14.6 (week
   9), +19.4 (week 11). It came in at **+22.38**. On the logged range, Judkins (12.9) left a
   margin of about -10 to +12: a coin flip, not "favored". At that read, **Irving for Judkins**
   (+6 projected, and +21 actual) clears the week 11 bar (a top-10 ROS piece when it moves
   survival by ~15 points). The doctrine's oldest rule was "do not forecast the line, read it";
   the substitute (the logged rises) existed, and an untested argument overrode it.
2. **Loveland over Fannin cost 11.4 points.** The Tuesday flip was a dead heat on projection
   (12.27 / 12.28) decided by the matchup tiebreak, and it gave up the SNF window on the argument
   that the window was worth little that week. Loveland's knee injury was bad luck, but the earliest
   lock of the week was also the one slot with no recovery (week 4's Mariota lesson: the ladder
   cannot protect the earliest window). **In a dead heat, the later window should have been the
   tiebreaker.** It is free insurance against injuries, scratches and in-week news.
3. **The rank test read ~80-85% and lost.** The hand count was sound; the MNF game was the high
   case (Irving 29.7, Mayfield 323 yards). Correlated Monday outcomes are the tail the model named.

### Things to carry forward (for a future season)

- **Size the remaining rise from the log, never from a story about this week's field.** If a week
  looks structurally different (holidays, byes), widen the range; do not shift it down.
- **Dead heats go to the later window.** A matchup tiebreak only decides between players in the
  same window.
- **On holiday weeks the final line runs high.** Hot Thursday games raise the whole field: 125.74
  was the season high, against a plan of ~118.
- Final inventory and the burned list are in `data/used_players.json` (108).
- **Final placing: 97th of 1,053 (top 9.2%).** Reward tier "3rd - Top 10%": **+2,350 Ranked Rating
  and 2 tokens.**

## Source notes

- **Start/sit columns are worth more than sleeper columns here.** Start/sit pieces
  carry projections, opponent context and role notes — the inputs the residual filter
  and the role-certainty rule actually need. Sleeper columns explicitly hunt ceiling
  ("some of these guys are going to absolutely faceplant"), which is the wrong tail
  for a survival format. Week 1's sleeper column produced zero usable names: most of
  its picks collided with a slot already filled, sat on a team whose game had already
  kicked off, or were openly conditional on a role nobody had confirmed.
- Prefer sources that state *why* a player is ranked where he is. A rank alone cannot
  be cross-checked against the turnover caveat or the role-certainty rule.

## Role-by-absence: a second-order status risk

The status filter asks whether *your* player is healthy. It cannot ask whether the
player whose absence created your player's role is still absent. Those are different
questions and the second one is not on your player's injury line at all.

Week 1 2026 produced one of each:

- **Tua Tagovailoa** was taken as a punt carrying benching risk, since Michael Penix Jr.
  sat one ECR spot behind him. The injury report then showed Penix out for the week with
  a torn ACL — the risk priced into the pick had already evaporated.
- **Travis Etienne** was taken because Alvin Kamara was out. By Wednesday Kamara was a
  limited participant and questionable. Etienne's own line stayed clean the whole time,
  so nothing in the tooling flagged it.

**Rule: for every starter whose case rests on someone else being absent, check that
other player on the injury report too.** `./gy s` cannot do this — it reads the ranked
board, which carries no dependency between players. It is a manual step in the
checklist, alongside verifying actives.

## Residual is measured against the usable pool, not the hoard band

The hoard band says *do not spend this player*. It is not the same line as *this player
still has value later*, and conflating them under-counts residual for the tight
positions. A TE12 sits outside the band (8) but well inside a usable pool of ~18-20, so
burning him does cost something. A WR29 sits outside the band (15) and inside a usable
pool of ~60-70 — but WR runs only ~65% consumption, so the surplus refills faster than
you burn it and the residual really is nil.

Before asking "can I go cheaper here?", check the slot against the pool it draws from:

| Pos | Consumption | Going deeper buys you |
| --- | --- | --- |
| QB | ~115% | a lot, until you fall past ~QB28 — below that there is nothing left |
| RB | ~100% | a lot, anywhere inside ~RB30 |
| TE | ~90% | real value inside ~TE18 |
| WR | ~65% | **almost nothing below ~WR15** — the pool outruns the burn |
| DST | 53% | nothing, ever |

The practical test: **going deeper only pays when the player you drop is someone you
would actually start again.** Week 1 2026 ran into this three times — the lineup had
already been taken down to two QBs, three WRs and a DST with no residual between them,
so further "cheaper" moves at WR were selling points for nothing, while the RB and TE
slots still held assets worth preserving.

## Bank watch

- **Brock Bowers (knee)** is out for week 1 after a meniscus trim. Reporting split on
  severity: Eisenberg said "could miss multiple weeks," Schefter said "a game or two."
  Take the specific report over the vague one — the ROS TE1 is frozen for a week or
  two, not the month. He is still bankable for the endgame; do not panic-spend the
  TE board around his absence. Tre Tucker becomes Las Vegas's lead pass-catcher while
  he is out, which is a burn candidate in any week Kirk Cousins is not started.
- **Isaiah Likely** (NYG) — week 2 board has him weekly **TE7 / ROS TE12**, a +5 delta,
  so the week-1 "negative delta, pure hoard" read is out of date. He is now a *good*
  burn on delta alone, but ROS TE12 sits well inside a usable pool of ~18-20, so the
  residual is real. Hold him for weeks 9-13 unless a week genuinely needs the points;
  spend a TE30+ body first.

## Things we got wrong (so we don't re-derive them)

- **"WR and RB are both ~60 deep."** No. RB is ~30-35 usable against ~34 starts. RB is
  scarce; WR is not, below WR15.
- **"QB is flat, so don't hoard it."** True in 1-QB. False in superflex, where quality
  runs out.
- **"Only 32 QBs exist, so superflex is impossible to fill."** Wrong count — 45+ start a
  game. Right conclusion for the wrong reason; the real constraint is quality, not bodies.
- **"Backups replenish the QB pool."** They replenish *count*, not *quality*. Replacements
  arrive as QB29s.
- **"K and DST are both near-noise."** K yes (1.3 spread). DST no (3.4) — comparable to QB.
- **"QB-WR stacks are the good kind of correlation."** DFS logic. Wrong for a floor format.
- **Ignored kickoff times entirely.** Late-window players are live options; we put
  Davante Adams in the Thursday game, the worst slot for information.
- **Missed the punt mechanic entirely.** Assumed every slot had to be filled with a
  real player, which inflated every scarcity calculation in this document.
- **Treated the week 1 cut line as unknowable** and defaulted to caution. It was 40.02;
  we projected 104-115. Assume the bar is low and test it.
- **Stopped the elimination curve at week 11.** The real peak is 63.2% in week 16.
- **"Cincinnati is the softest RB matchup on the board."** Built on 2025 splits. They
  rebuilt the defensive line over the offseason. Prior-year data needs a turnover check.
- **"The final line will land 55-65."** It landed 72.20. Forecasting the line remains
  fiction even with a checkpoint series in hand — the doctrine's "read it, do not
  project it" rule survives week 2 intact, and the one time we projected anyway we
  were 10+ points light in the direction that gets you eliminated.
- **"Most teams are done by SNF, so the line barely moves after it."** Wrong, week 2:
  +12.36 across SNF, then +9.60 more across MNF. The teams still live late are the ones deliberately holding
  late slots, so the tail of the slate is *enriched* in movement, not drained of it.
- **Asserted TE scarcity without pulling the ROS board.** Argued David Njoku was an
  expensive burn on "TE pool is tight" grounds. He is ROS TE30 — residual near nil.
  Pool tightness is an argument about a *position*; residual is a fact about a *player*.
  Check the ROS rank before claiming an individual is worth protecting.
- **"Protect Jacksonville's DST12 residual."** Applied the RB scarcity rule to a loose,
  matchup-driven pool. Residual value must be weighted by pool tightness.
- **Trusted the league app's point projections.** They are not the FantasyPros
  consensus and they optimize for total points, which is the wrong objective in a
  survival format. Week 3 had them disagreeing with the consensus rank on three of
  nine slots.
- **Read the app's "Q" badge as the injury report.** It collapsed "ankle, cleared to
  play" and "in concussion protocol, backup expected to start" into the same icon.
- **Sized week 3 off week 1's line after week 2 was already logged.** Recommended 5-6
  real starters projecting ~50 against a line that had just come in at 72.20. Always
  re-read the cut-line log before quoting the deployment table.
- **Called Carolina DST an upgrade candidate for being "only DST9."** Raw rank, not
  delta — at DST28 ROS it was a +19 buy. The top-level rule exists precisely to stop
  this, and it still got applied per-position out of habit.
- **Computed deltas once, early in the week, and reused them.** Weekly boards fill in
  as experts submit; Sutton swung +9 to -5 in two days.
- **Sold Jalon Daniels (week 4) on a +19 delta.** He is an undrafted rookie with no
  rest-of-season rank at all, so the delta was measuring a blank, not an edge. A delta
  is only informative when the market has rated the player at *both* ends. For an
  unranked-ROS player it is mechanical — all that survives is "costs nothing later,"
  which makes him free, not good. Judge such a player on projection and floor.
- **"The field spent its slots on Thanksgiving, so the night games barely move the line."**
  (Week 12.) Estimated +8 to +15 for SNF + MNF against a logged range of +15 to +37; it was
  +22.38, and the season ended by 1.70. A new theory about the field is not a substitute for the
  checkpoint log.
- **Broke a projection dead heat with the matchup tiebreak across windows.** (Week 12, Loveland
  Thursday over Fannin SNF.) The later window is the better tiebreaker; it is free insurance.
- **Applied the QB floor argument to a rookie.** The 5-8 floor came from veterans
  (Winston 6.12) whose *role* was certain. It says nothing about quality. The backup-QB
  tactic worked with Mariota, Bagent and Keenum because each was a known quantity; a
  UDFA making his first start is not. Require a track record before using it.

## Open questions

- ~~Confirm exact starting slots~~ — **answered: QB/RB/RB/WR/WR/TE/FLEX/SFLX/DST.**
- ~~Does an inactive starter count as burned?~~ — **answered: yes. Any player placed in
  a slot is burned, played or not.** See "Punt selection" below.
- ~~Contest end week~~ — **answered: 17 weeks, finals with 7 teams.**

## Tooling backlog

`graveyard.py` should grow a `--strategy` mode that joins weekly and ROS ranks into a single
delta column, applies the residual filter per position, excludes burned players, and prints
the recommended slate. That turns the weekly checklist above into one command.

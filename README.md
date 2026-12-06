# Undervisited Radar — Rank the Next Roblox Breakout

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/tukiyatlampu/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/tukiyatlampu/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A program that reads one snapshot of Roblox game records and writes a
ranked shortlist (at most 10 ids) of the games under 25,000 visits most
likely to pass 100,000 visits within the following 30 days.

## Run

```sh
python3 main.py            # reads MAKEFUN_INPUT_DIR/<id>.in,
                            # writes MAKEFUN_OUTPUT_DIR/<id>.out
python3 main.py in.json out.json   # local run with explicit paths
```

Pure Python 3 standard library, no network, no randomness,
deterministic (two runs write byte-identical output). Runs in
~0.1 s per snapshot, far inside the 2 s cap.

## Method

A logistic model for P(game breaks out), fitted on the 12 public
practice snapshots (2,325 eligible games, 68 breakouts; L2 = 0.3).
Games are ranked by predicted probability; the list length (0..10)
is the prefix maximising the expected score under the fitted
probabilities — for each length, the expected nDCG is computed
exactly (the picks' hit patterns enumerated, the rest-of-field
breakout count via a capped Poisson-binomial), so viral weeks fill
all ten slots (extra picks cannot hurt once 10+ breakouts are
expected) while quiet weeks stay short and a week with no plausible
breakout yields an empty list. If the best prefix is empty but the
single best candidate still clears P ≥ 0.25, it is listed alone
(the expected-score rule under-rates a lone candidate on short
7-day histories, where the fitted probabilities run low).

Per-game features:

- **Coverage** — `log(30 × level / need)`: how much of the gap to
  100k visits the current daily level would cover in 30 flat days.
- **Forward coverage** — same, with the level projected 7 days ahead
  at the estimated growth rate.
- **Growth** — Theil–Sen log-linear slope over the last 7 and all
  14 days (median pairwise slope: a one-day spike barely moves it),
  capped to [-0.10, 0.35]/day.
- **Acceleration** — `log(mean(last 3 days) / mean(last 7 days))`.
- **Despiking** — a day above 3× the median of the previous 3 days
  (median ≥ 20) is replaced by that median before any of the above
  is computed. A spike that fades within days is not growth.
- **Staying power** — favorites share (capped at 0.12) and average
  session length (capped at 30 min), plus their interactions with
  growth: fast growth only persists when players favorite and stay.
- **Launches** — games with ≤ 4 nonzero days use the mean of their
  nonzero recent days as level, with their own coverage term; a
  1–2-day-old game with a big launch day and good favorites/session
  is a genuine candidate.
- **Age, history length, peak-drop** (last day vs the week's max),
  and **platform drift** — the established games' (≥ 25k visits)
  total daily visits, last day vs first day. Viral weeks drift up
  (~1.4–1.7), quiet weeks are flat (~0.93–1.04), nothing-broke-out
  weeks drift down (~0.81).

Weights were fitted by logistic regression on the public practice
outcomes and are hard-coded in `main.py` (see `WEIGHTS`).

## Results (kit's official checker, dev phase)

| case | kind | score | bar | result |
|------|------|-------|-----|--------|
| ex1  | brief example | 1.000 | 1.0 | pass |
| p01  | quiet (2 breakouts) | 0.613 | 0.4 | pass |
| p02  | quiet (2) | 0.469 | 0.4 | pass |
| p03  | quiet (3) | 0.704 | 0.4 | pass |
| p04  | normal (5) | 0.509 | 0.4 | pass |
| p05  | normal (4) | 0.586 | 0.4 | pass |
| p06  | normal (7) | 0.567 | 0.4 | pass |
| p07  | viral (15) | 0.548 | 0.4 | pass |
| p08  | viral (14) | 0.934 | 0.4 | pass |
| p09  | viral (16) | 0.646 | 0.4 | pass |
| p10  | nothing (0) | 1.000 | 0.4 | pass (empty list) |
| p11  | nothing (0) | 1.000 | 0.4 | pass (empty list) |
| p12  | nothing (0) | 1.000 | 0.4 | pass (empty list) |

**100/100 dev points, 13/13 cases pass.** Leave-one-snapshot-out
cross-validation (refit on 11, test on the held-out week): 12/12
pass, 96/96 points. Scores at the hidden bars on practice weeks:
12/12 pass at 0.2, 12/12 at 0.4, 7/12 at 0.6 (nothing-weeks
score 1.0). Noise stress test (±20% jitter on every daily
count, 3 seeds): 64, 84, 88 / 100 points — the jitter also breaks
the snapshots' internal visits/daily consistency, so this is a
pessimistic stress test, not the hidden distribution.

Known limits: one breakout per week on average is a flat game that
starts rising only after the snapshot, which nothing in the data
shows. Quiet weeks with 2 breakouts sit near the decision boundary
and are the most noise-sensitive (p01 fails all 3 jitter seeds).

Alternatives tested and rejected on out-of-sample evidence
(leave-one-snapshot-out): confirmed-transient despiking (76/100
dev, 64/96 LOOCV), sustained-step-aware despiking (92/100 dev,
64/96 LOOCV), median-based platform drift (84/100 dev, 80/96
LOOCV), fixed P ≥ 0.25 cutoff (92/100 dev, 88/96 LOOCV) — all
worse than the shipped expected-score prefix selector.

## Files

- `main.py` — the whole entry (stdlib only)
- `TEST_RESULTS.md` — test log
- `GATE-EVIDENCE.md` — gate checklist and evidence
- `LICENSE` — MIT

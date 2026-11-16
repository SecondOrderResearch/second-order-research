# Favoured Sides Away Fatigue Interaction

**Published:** 2026-11-01

*Favoured sides playing away after a big win (3+ goal margin) in their previous match are more likely to underperform in midweek due to squad rotation and complacency.*

## Bottom Line Up Front

- Favoured away sides after a big previous win: **1.62 points/match** vs favoured away sides without one: **1.37** (+18.6%) — the raw comparison runs the *opposite* way to the hypothesis.
- The midweek-specific test (treatment midweek vs same cohort weekend): 1.62 vs 1.61, p=0.93 — **no evidence of any midweek effect**.
- Hypothesis rejected.

**Direction:** Negative: big win + midweek away → underperformance.  
**Status:** Rejected

## The Read

The dedicated test module (`src/analysis/favoured_sides_away_fatigue.py`) ran against the football_data warehouse (n=26,365 parsed fixtures). Building a team-match panel so previous-match margins span home and away fixtures, we identified 305 favoured-away midweek fixtures following a 3+ goal win and contrasted them against 2,770 favoured-away midweek fixtures without such a prior win.

The treatment group did not underperform — it took more points (1.62 vs 1.37, d=0.197, p=0.001). But the decisive contrast is C4: midweek vs weekend for the identical treatment cohort (1.62 vs 1.61, p=0.93, d=0.006). That is a clear null: there is no midweek-specific underperformance at all. The C1 gap likely reflects team-strength selection (teams winning by 3+ are strong teams carrying form), not a fatigue effect.

## Key Numbers

| Contrast | n_treatment | n_control | mean_treatment | mean_control | cohens_d | p_value | significant |
|---|---|---|---|---|---|---|---|
| Fav away midweek after big win vs fav away midweek without | 305 | 2,770 | 1.6197 | 1.3653 | 0.1972 | 0.0012 | Yes (but wrong direction) |
| Same cohort midweek vs weekend | 305 | 1,299 | 1.6197 | 1.6120 | 0.0059 | 0.9257 | No |

## Market Inefficiency

Rejected. No evidence of a midweek-after-big-win fatigue effect; result and handicap markets should not be treated as mispriced on this signal.

## Betting Actions

| Market | Trigger | Action |
|---|---|---|
| Match result | Condition not met | No action |
| Asian handicap | Condition not met | No action |
| Total goals | Condition not met | No action |

## Confidence

**Medium** — null finding with adequate cell sizes (n=305 treatment); the hypothesis-specific module ran against the full warehouse.

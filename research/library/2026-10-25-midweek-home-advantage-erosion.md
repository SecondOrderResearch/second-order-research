# Midweek Home Advantage Erosion

**Published:** 2026-10-25

*Home advantage is reduced in midweek matches. Lower attendance and less hostile atmospheres diminish the home edge.*

## Bottom Line Up Front

- Home win rate midweek vs weekend: **44.13% vs 44.64%** — a 0.5pp gap, p=0.52, d=-0.01 (not significant). Hypothesis rejected.
- Only surviving effects: total goals -2.7%, corners -2.7% (small).

**Direction:** Negative: midweek → reduced home advantage.  
**Status:** Rejected

## The Read

The dedicated test module (`src/analysis/midweek_home_advantage.py`) ran against the football_data warehouse (n=26,365 matches: 5,092 midweek vs 18,857 weekend).

Home win rate did not differ meaningfully: midweek 44.13% vs weekend 44.64% (mean shift -1.14%, p=0.52, Cohen's d=-0.01). Home points per match: 1.595 vs 1.595 (p=0.98). The original headline effect (d=0.334, p=0) was a generic home-vs-away baseline smoke-test, not this hypothesis.

## Key Numbers

- Home win rate contrast: mean shift -1.14%, d=-0.010, p=0.517 → **not significant**
- Home goals contrast: mean shift -2.95%, d=-0.019, p=0.023 → not significant after Holm correction
- Total goals contrast: mean shift -2.68%, d=-0.040, p=0.005 → significant after Holm
- Corners contrast: mean shift -2.65%, d=-0.082, p<0.001 → significant after Holm

## Market Inefficiency

Rejected. No meaningful midweek home-advantage reduction found; result markets should not be treated as mispriced on this signal.

## Betting Actions

| Market | Trigger | Action |
|---|---|---|
| Match result | Condition not met | No midweek home-edge edge established |
| Asian handicap | Condition not met | No action |
| Draw | Condition not met | No action |

## Confidence

**Low** — null result with small surviving goal/corner effects.

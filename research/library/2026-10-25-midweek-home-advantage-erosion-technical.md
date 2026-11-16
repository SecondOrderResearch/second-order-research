# Research Library Entry

**Published:** 2026-11-16

**ID:** midweek-home-advantage-erosion  
**Title:** Midweek Home Advantage Erosion  
**Status:** Rejected  
**Pre-registered:** Yes  
**Hypothesis:** Home advantage is reduced in midweek matches. Lower attendance and less hostile atmospheres diminish the home edge.  
**Null hypothesis:** Home advantage is consistent regardless of day of week.  
**Direction:** Negative: midweek → reduced home advantage.  
**Data source:** football-data.co.uk (football_data table, n=26,365 matches with parseable dates)  
**Sample:** 26,365 matches (5,092 midweek vs 18,857 weekend)  
**Features:** day_of_week (Tue/Wed vs Sat/Sun), home_win_rate, home_points, home_goals, total_goals, total_corners, total_shots  
**Method:** Welch t-test on six home-side contrasts (home win rate, home points, home goals, total goals, total corners, total shots), with Cohen's d and 95% CI; Holm-Bonferroni correction across the six contrasts at familywise α=0.05.

**Effect size:** Cohen's d = -0.010 (home win rate, midweek vs weekend)  
**P-value:** 0.517 (home win rate contrast; non-significant)  
**Sample size:** 26,365 (5,092 midweek / 18,857 weekend)

## Results

| Contrast | n_treatment (midweek) | n_control (weekend) | mean_treatment | mean_control | mean_shift_pct | cohens_d | p_value | ci_95_low | ci_95_high | significant_holm |
|---|---|---|---|---|---|---|---|---|---|---|
| C1_home_win_rate | 5092 | 18857 | 0.4413 | 0.4464 | -1.14 | -0.0102 | 0.517220 | -0.0205 | 0.0103 | False |
| C2_home_points | 5092 | 18857 | 1.5947 | 1.5951 | -0.03 | -0.0003 | 0.982507 | -0.0409 | 0.0547 | False |
| C3_home_goals | 5092 | 18857 | 1.4523 | 1.4965 | -2.95 | -0.0352 | 0.023125 | -0.0823 | -0.0061 | False |
| C4_total_goals | 5092 | 18857 | 2.5886 | 2.6598 | -2.68 | -0.0436 | 0.005251 | -0.1212 | -0.0222 | True |
| C5_total_shots | 5092 | 18857 | 23.5137 | 23.6768 | -0.69 | -0.0272 | 0.085195 | -0.3487 | 0.0226 | False |
| C6_total_corners | 5092 | 18857 | 10.5159 | 10.8018 | -2.65 | -0.0802 | 0.000000 | -0.1170 | -0.0476 | True |

Home win rate gap midweek vs weekend: **-0.5 percentage points** (44.13% vs 44.64%).

## Interpretation

The home win rate is effectively unchanged midweek — 44.1% vs 44.6%, a 0.5 percentage point gap (p=0.52, d=-0.01). Home points per match are identical (1.595 vs 1.595, p=0.98). There is therefore **no evidence that home advantage is eroded midweek** as measured by the outcome that matters most for result markets.

Two small effects survive Holm correction: total goals are 2.7% lower midweek (2.59 vs 2.66, p=0.005, d=-0.04) and total corners are 2.7% lower (10.52 vs 10.80, p<0.001, d=-0.08). These are statistically real but economically tiny — consistent with slightly calmer midweek matches, not with a collapse in home advantage. Home goals themselves show a 3.0% dip (p=0.023) that does NOT survive multiple-testing correction.

The original report claimed Supported on the strength of a generic home-vs-away goal gap (36% shift, d=0.334). That baseline was a pipeline smoke-test, not a test of this hypothesis. Re-tested with the dedicated module, the hypothesis fails.

## Conclusion

**REJECTED.** Midweek matches do not measurably reduce home advantage in home win rate or home points. The only robust midweek differences are marginally lower total goals and corners (~-2.7%), which do not shift the home edge. For result markets this is a null finding; a micro-edge on under/corners may exist but is small (d≈-0.04 to -0.08) and should be treated with caution given effect sizes.

## Lessons

- Any claim of "midweek home advantage erosion" must be judged on home win rate / home points, not on a home-vs-away goal gap — the two tell different stories.
- Multiple-testing correction matters: home goals looked significant at p=0.023 but fails Holm at α=0.05/6.
- Re-tests on the same warehouse sample (n=26,365) are reproducible: the module reads directly from football_data and recomputes from scratch.
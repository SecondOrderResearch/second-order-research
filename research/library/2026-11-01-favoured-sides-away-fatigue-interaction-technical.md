# Research Library Entry

**Published:** 2026-11-16

**ID:** favoured-sides-away-fatigue-interaction  
**Title:** Favoured Sides Away Fatigue Interaction  
**Status:** Rejected  
**Pre-registered:** Yes  
**Hypothesis:** Favoured sides playing away after a big win (3+ goal margin) in their previous match are more likely to underperform in midweek due to squad rotation and complacency.  
**Null hypothesis:** Previous big win has no effect on next-match midweek performance.  
**Direction:** Negative: big win + midweek away → underperformance.  
**Data source:** football-data.co.uk (football_data table)  
**Sample:** 305 favoured-away midweek fixtures after a 3+ goal win (treatment) vs 2,770 favoured-away midweek fixtures without a big previous win (control)  
**Features:** big_win_previous, is_midweek, is_away, points_won, goals_scored  
**Method:** Welch's t-test + Cohen's d + 95% CI; Holm-Bonferroni across four contrasts (treatment midweek vs control midweek, treatment goals, placebo, treatment midweek vs weekend). Familywise α=0.05.

**Effect size:** Cohen's d = 0.197 (treatment vs control on away points)  
**P-value:** 0.00116 (away points contrast; significant)  
**Sample size:** 3,075 (treatment n=305, control n=2,770)

## Results

| Contrast | n_treatment | n_control | mean_treatment | mean_control | mean_shift_pct | cohens_d | p_value | ci_95_low | ci_95_high | significant_holm |
|---|---|---|---|---|---|---|---|---|---|---|
| C1_bigprev_fav_away_midweek_vs_nobig_away_points | 305 | 2770 | 1.6197 | 1.3653 | 18.63 | 0.1972 | 0.001160 | 0.1020 | 0.4066 | True |
| C2_bigprev_fav_away_midweek_vs_nobig_away_goals | 305 | 2770 | 1.5311 | 1.2877 | 18.90 | 0.2116 | 0.001051 | 0.0989 | 0.3879 | True |
| C3_placebo_bigprev_fav_HOME_midweek_vs_fav_away_points | 249 | 2770 | 2.3333 | 1.3653 | 70.90 | 0.7622 | 0.000000 | 0.8321 | 1.1038 | True |
| C4_bigprev_fav_away_midweek_vs_weekend_points | 305 | 1299 | 1.6197 | 1.6120 | 0.48 | 0.0059 | 0.925744 | -0.1535 | 0.1688 | False |

## Interpretation

The primary contrast (C1) suggests that favoured sides playing away after a 3+ goal win in their previous match **outperform** rather than underperform compared to favoured sides without a big previous win — points 1.62 vs 1.37 (d=0.20, p=0.001). However, the critical test of midweek-specific fatigue is C4: treatment midweek (1.62) vs same treatment cohort on the weekend (1.61) is a null effect (p=0.93, d=0.006). This indicates there is no evidence that midweek matches exacerbate any performance dip (or boost) after a big win.

The placebo contrast (C3) shows a large gap for the home version, but that is not directly informative about the away midweek hypothesis. The gap in C1 is not midweek-specific; the weekend comparison C4 demonstrates that big-win sides do not underperform midweek. The overperformance in C1 is likely a selection effect: teams winning by 3+ goals are typically strong and on form, and they carry that momentum into the next match regardless of timing.

## Conclusion

**REJECTED.** Favoured sides playing away after a big win do not underperform in midweek. The treatment vs control contrast shows higher, not lower, points — likely reflecting team strength selection — but the midweek-specific comparison (C4) shows no difference from weekend performance. The hypothesis of a “rainy Tuesday in Stoke” fatigue effect is not supported.

## Lessons

- Midweek fatigue effects must be demonstrated with a within-treatment contrast (midweek vs weekend for the same trigger), not just treatment vs a heterogeneous control.
- Big-win cohorts may appear stronger in raw comparisons due to selection bias, not a true treatment effect.
- Replicates on the warehouse sample (n=26,365) are reproducible; the module recomputes directly from the source table and generates the CSV summary.
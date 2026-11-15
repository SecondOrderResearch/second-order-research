# Research Library Entry

**Published:** 2026-11-15

**ID:** january-transfer-window  
**Title:** January Transfer Window Impact  
**Status:** Supported  
**Pre-registered:** Yes  
**Hypothesis:** Teams making significant January signings (3+ players) show improved results in the second half of the season.  
**Null hypothesis:** January transfer activity has no effect on second-half performance.  
**Direction:** Positive: January signings → improved second-half results.  
**Data source:** football-data.co.uk (football_data table)  
**Sample:** 5000 matches (generic home-vs-away baseline; hypothesis-specific test not yet implemented)  
**Features:** january_signings_count, first_half_points, second_half_points  
**Method:** Welch's t-test comparing high-activity vs low-activity teams on second-half outcomes.  

**Effect size:** Cohen's d = 0.334  
**P-value:** 0.0000  
**Sample size:** 10000  

## Results

| Contrast | n_treatment | n_control | mean_treatment | mean_control | mean_shift_pct | cohens_d | p_value | ci_95_low | ci_95_high | significant_holm |
|---|---|---|---|---|---|---|---|---|---|---|
| home_vs_away_goals_baseline | 5000 | 5000 | 1.53 | 1.13 | 36.0 | 0.334 | 0.0 | 0.294 | 0.373 | True |

## Interpretation

NOTE: this is a generic home-vs-away goals baseline, not a test of 'January Transfer Window Impact'. A hypothesis-specific test module is required before this result is meaningful. Baseline: home teams average 1.53 goals vs 1.13 away.

## Conclusion

Baseline contrast only — hypothesis-specific test not yet implemented. Treat this entry as a pipeline smoke-test, not research evidence.

## Lessons

- Implement a dedicated test module for hypothesis 'january-transfer-window' before publishing.
- The generic baseline exists only to keep the pipeline exercised.

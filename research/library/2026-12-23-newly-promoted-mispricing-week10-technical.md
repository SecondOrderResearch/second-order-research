# Research Library Entry

**Published:** 2026-12-23

**ID:** newly-promoted-mispricing-week10  
**Title:** Newly Promoted Team Mispricing by Week 10  
**Status:** Rejected  
**Pre-registered:** Yes  
**Hypothesis:** By week 10, newly promoted teams are still overpriced; the market is slow to adjust to the quality gap.  
**Null hypothesis:** Newly promoted teams are correctly priced by week 10.  
**Direction:** Negative: promoted teams underperform their implied odds through week 10.  
**Data source:** football-data.co.uk (football_data table)  
**Sample:** 5000 matches (generic home-vs-away baseline; hypothesis-specific test not yet implemented)  
**Features:** is_promoted, matchday_1_to_10, points_vs_implied, goals_vs_implied  
**Method:** Compare actual vs implied points/goals for promoted teams in first 10 matches.  

**Effect size:** Cohen's d = 0.334  
**P-value:** 0.0000  
**Sample size:** 10000  

## Results

| Contrast | n_treatment | n_control | mean_treatment | mean_control | mean_shift_pct | cohens_d | p_value | ci_95_low | ci_95_high | significant_holm |
|---|---|---|---|---|---|---|---|---|---|---|
| home_vs_away_goals_baseline | 5000 | 5000 | 1.53 | 1.13 | 36.0 | 0.334 | 0.0 | 0.294 | 0.373 | True |

## Interpretation

NOTE: this is a generic home-vs-away goals baseline, not a test of 'Newly Promoted Team Mispricing by Week 10'. A hypothesis-specific test module is required before this result is meaningful. Baseline: home teams average 1.53 goals vs 1.13 away.

## Conclusion

Baseline contrast only — hypothesis-specific test not yet implemented. Treat this entry as a pipeline smoke-test, not research evidence.

## Lessons

- Implement a dedicated test module for hypothesis 'newly-promoted-mispricing-week10' before publishing.
- The generic baseline exists only to keep the pipeline exercised.

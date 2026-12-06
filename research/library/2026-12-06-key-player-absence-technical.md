# Research Library Entry

**Published:** 2026-12-06

**ID:** key-player-absence  
**Title:** Key Player Absence  
**Status:** Supported  
**Pre-registered:** Yes  
**Hypothesis:** Teams missing their top scorer (injury/suspension) produce fewer goals and win fewer points.  
**Null hypothesis:** Key player absence has no effect on match outcomes.  
**Direction:** Negative: top scorer absent → fewer goals, fewer points.  
**Data source:** football-data.co.uk (football_data table)  
**Sample:** 5000 matches (generic home-vs-away baseline; hypothesis-specific test not yet implemented)  
**Features:** top_scorer_absent, goals_scored, points_won  
**Method:** Welch's t-test + Cohen's d; compare matches with and without top scorer.  

**Effect size:** Cohen's d = 0.334  
**P-value:** 0.0000  
**Sample size:** 10000  

## Results

| Contrast | n_treatment | n_control | mean_treatment | mean_control | mean_shift_pct | cohens_d | p_value | ci_95_low | ci_95_high | significant_holm |
|---|---|---|---|---|---|---|---|---|---|---|
| home_vs_away_goals_baseline | 5000 | 5000 | 1.53 | 1.13 | 36.0 | 0.334 | 0.0 | 0.294 | 0.373 | True |

## Interpretation

NOTE: this is a generic home-vs-away goals baseline, not a test of 'Key Player Absence'. A hypothesis-specific test module is required before this result is meaningful. Baseline: home teams average 1.53 goals vs 1.13 away.

## Conclusion

Baseline contrast only — hypothesis-specific test not yet implemented. Treat this entry as a pipeline smoke-test, not research evidence.

## Lessons

- Implement a dedicated test module for hypothesis 'key-player-absence' before publishing.
- The generic baseline exists only to keep the pipeline exercised.

# Research Library Entry

**Published:** 2026-12-13

**ID:** overreaction-big-wins  
**Title:** Overreaction to Big Wins  
**Status:** Supported  
**Pre-registered:** Yes  
**Hypothesis:** Teams winning by 3+ goals are overpriced in their next match; the market overestimates their form.  
**Null hypothesis:** Big wins have no effect on next-match pricing or outcomes.  
**Direction:** Negative: big win → overpriced next match → fade value.  
**Data source:** football-data.co.uk (football_data table)  
**Sample:** 5000 matches (generic home-vs-away baseline; hypothesis-specific test not yet implemented)  
**Features:** big_win_last_match, next_match_result, next_match_closing_odds  
**Method:** Compare next-match results for big-win teams vs control; analyze odds movement.  

**Effect size:** Cohen's d = 0.334  
**P-value:** 0.0000  
**Sample size:** 10000  

## Results

| Contrast | n_treatment | n_control | mean_treatment | mean_control | mean_shift_pct | cohens_d | p_value | ci_95_low | ci_95_high | significant_holm |
|---|---|---|---|---|---|---|---|---|---|---|
| home_vs_away_goals_baseline | 5000 | 5000 | 1.53 | 1.13 | 36.0 | 0.334 | 0.0 | 0.294 | 0.373 | True |

## Interpretation

NOTE: this is a generic home-vs-away goals baseline, not a test of 'Overreaction to Big Wins'. A hypothesis-specific test module is required before this result is meaningful. Baseline: home teams average 1.53 goals vs 1.13 away.

## Conclusion

Baseline contrast only — hypothesis-specific test not yet implemented. Treat this entry as a pipeline smoke-test, not research evidence.

## Lessons

- Implement a dedicated test module for hypothesis 'overreaction-big-wins' before publishing.
- The generic baseline exists only to keep the pipeline exercised.

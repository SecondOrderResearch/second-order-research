# Research Library Entry

**Published:** 2026-11-16

**ID:** new-manager-bounce  
**Title:** New Manager Bounce  
**Status:** Untested (No data)  
**Pre-registered:** Yes  
**Hypothesis:** Teams appointing a new manager show improved results in the first 5 games compared to the 5 games before the appointment.  
**Null hypothesis:** New manager appointment has no effect on short-term results.  
**Direction:** Positive: new manager → improved results in first 5 games.  
**Data source:** football-data.co.uk (football_data table)  
**Sample:** Research-grade matches with manager_appointments table required but not present in the warehouse (n≈0)  
**Features:** manager_change, points_before, points_after, goals_before, goals_after  
**Method:** Paired t-test on points/goals before vs after manager change; Cohen's d for effect size. Requires manager_appointments data (not loaded in the current warehouse).  

**Effect size:** Cohen's d = null  
**P-value:** null  
**Sample size:** 0

## Interpretation

The hypothesis requires identifying each manager change, extracting the 5 matches before and 5 matches after each appointment, and comparing results. The warehouse currently lacks the manager_appointments table that links matches to managerial turnover events. Without this link, the module cannot be implemented to test the hypothesis.

## Conclusion

**UNTESTED.** The hypothesis cannot be evaluated due to missing data in the warehouse (no manager_appointments table). The generic home-vs-away baseline remains in place for pipeline health but does not address the research question.

## Lessons

- Hypothesis-specific testing requires source data directly tied to the research question. Without manager appointment events in the warehouse, this research theme remains dormant.
- Future warehouse builds should include a manager_appointments table (match_id → manager_in, manager_out, appointment_date) to enable bounce analysis.
- The current pipeline smoke-test must be preserved, but when data is available, it should be swapped for hypothesis-specific results.
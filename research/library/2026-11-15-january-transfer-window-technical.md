# Research Library Entry

**Published:** 2026-11-16

**ID:** january-transfer-window  
**Title:** January Transfer Window Impact  
**Status:** Untested (No data)  
**Pre-registered:** Yes  
**Hypothesis:** Teams making significant January signings (3+ players) show improved results in the second half of the season.  
**Null hypothesis:** January transfer activity has no effect on second-half performance.  
**Direction:** Positive: January signings → improved second-half results.  
**Data source:** football-data.co.uk (football_data table)  
**Sample:** Research-grade matches with transfer_data table required but not present in the warehouse (n≈0)  
**Features:** january_signings_count, first_half_points, second_half_points  
**Method:** Welch's t-test comparing high-activity vs low-activity teams on second-half outcomes. Requires transfer_data (not in the current warehouse).  

**Effect size:** Cohen's d = null  
**P-value:** null  
**Sample size:** 0

## Interpretation

The hypothesis requires a transfer_data table that records the number of significant signings per team per window. The warehouse currently lacks such a table, so the module cannot be implemented to identify which teams had high January activity and compare their second-half performance against low-activity teams.

## Conclusion

**UNTESTED.** The hypothesis cannot be evaluated due to missing data in the warehouse (no transfer_data table). The generic home-vs-away baseline remains in place for pipeline health but does not address the research question.

## Lessons

- High-quality hypothesis testing depends on source data. Without transfer data, this theme is dormant.
- Future warehouse builds should populate a transfer_data table (team, window_year, signings_count, etc.) to enable January transfer window analysis.
- Preserve the pipeline smoke-test, but when data is available, replace with hypothesis-specific results.
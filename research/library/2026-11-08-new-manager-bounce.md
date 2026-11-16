# New Manager Bounce

**Published:** 2026-11-08

*Teams appointing a new manager show improved results in the first 5 games compared to the 5 games before the appointment.*

## Bottom Line Up Front

- **Untested.** The hypothesis cannot be evaluated with current warehouse data — there is no manager_appointments table linking matches to managerial turnover events.
- A dedicated test module cannot be implemented until manager appointment data is loaded.

**Direction:** Positive: new manager → improved results in first 5 games.  
**Status:** Untested — no data

## The Read

The warehouse's football_data table (n=26,365 matches) contains match results but no record of which matches preceded or followed a manager change. Testing the hypothesis requires pairing each appointment with the 5 matches before and 5 matches after it — impossible without a manager_appointments table.

## Key Numbers

None available — no manager appointment data in the warehouse; sample size 0.

## Market Inefficiency

Cannot be assessed until the research question can be tested.

## Betting Actions

| Market | Trigger | Action |
|---|---|---|
| Match result | Condition not met | No action |
| Total goals | Condition not met | No action |
| Asian handicap | Condition not met | No action |

## Confidence

**N/A** — untested due to missing source data. This research theme is dormant pending a manager_appointments table in the warehouse.

# January Transfer Window Impact

**Published:** 2026-11-15

*Teams making significant January signings (3+ players) show improved results in the second half of the season.*

## Bottom Line Up Front

- **Untested.** The hypothesis cannot be evaluated with current warehouse data — there is no transfer_data table recording January signing activity per team.
- A dedicated test module cannot be implemented until transfer data is loaded.

**Direction:** Positive: January signings → improved second-half results.  
**Status:** Untested — no data

## The Read

The warehouse's football_data table (n=26,365 matches) contains match results but no record of how many players each team signed in January. Testing the hypothesis requires classifying teams as high/low January activity and comparing second-half points — impossible without a transfer_data table.

## Key Numbers

None available — no transfer data in the warehouse; sample size 0.

## Market Inefficiency

Cannot be assessed until the research question can be tested.

## Betting Actions

| Market | Trigger | Action |
|---|---|---|
| Match result | Condition not met | No action |
| Total goals | Condition not met | No action |
| Clean sheets | Condition not met | No action |

## Confidence

**N/A** — untested due to missing source data. This research theme is dormant pending a transfer_data table in the warehouse.

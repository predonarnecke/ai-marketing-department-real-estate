---
name: weekly-report
description: Use when building the weekly marketing report of {{AGENCY_NAME}} (organic Instagram, entry ads, leads and tests) or any analysis that uses the fixed definitions of lead, shares and organic vs boosted.
---
# Weekly report

## Fixed definitions (do not reopen without the owner)
- **Ad lead** = the Contact event (whichever of the pixel contact, onsite contact or total contact actions the platform returns). Cost per lead = cost per Contact. Chat conversations are information only.
- **Comparison base for ads:** ads from the last 90 days with Contact > 0; show weighted average and median.
- **Sample:** under 7 days, spend under {{CURRENCY}} {{MIN_SPEND}} or fewer than 5 contacts = "inconclusive"; do not force a winner.
- **Organic vs boosted** always separate; shares alert above 5, with an organic list and a boosted list.
- **Leads** from Direct and comments: the leads file, crossed by listing code.

## Monday round
1. One grouped collection for the previous week (Mon–Sun): Insights through Business Suite (dedicated marketing profile, outside the publishing windows) and ads through the Meta Ads connector (read-only).
2. Files named by the week's START date: `report-YYYY-MM-DD.md` + `.csv`, `collection-YYYY-MM-DD.csv`, `ads-YYYY-MM-DD.md`.
3. Report order: "What worked" (3 best and 3 worst posts, with cover type and hook; short, because the Studio reads only this) → "Listings above 5 shares" → entry ads vs base → leads by code → verdict of tests with 7 days in the tests log.
4. Summary of up to 10 lines to the Head only, by about 06:45.
5. Do not reprocess old weeks; extra analysis only on request.

# CHANGELOG

All notable changes to PavingProphet are documented here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-30

- Hotfix for the PCI ingestion pipeline choking on null traffic load entries from INRIX feeds — was silently dropping road segments instead of falling back to the last known value (#1337)
- Fixed a regression in the resurfacing scheduler that was occasionally ranking collector roads above arterials regardless of failure score; no idea when this crept in
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Rewrote the hyperlocal weather correlation layer to pull from NOAA's hourly LCD dataset instead of the daily summaries — freeze-thaw cycle detection is noticeably better now, especially for northern climates (#892)
- RFP generator now factors in lane-mile scope when selecting spec templates, so you're not getting a full-depth reclamation boilerplate for a simple mill-and-fill job
- Added a failure urgency decay curve so roads that have been sitting at "critical" for months without intervention don't just keep floating to the top and burying newer deterioration signals (#441)
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched the dashboard's segment map rendering — clicking a road feature was pulling the wrong pavement record when multiple overlapping geometries shared a node; drove me insane to track down
- Tightened up the 18-month forecast confidence intervals, was way too aggressive on roads with sparse historical PCI samples

---

## [2.2.0] - 2025-08-19

- First pass at the procurement RFP auto-generation module — pulls ranked failure list, matches treatment type to condition band, and outputs a scope-of-work draft that's at least in the right ballpark; still rough around the edges but usable
- Switched the traffic load telemetry normalization from AADT raw counts to ESALs so the failure model actually has something meaningful to work with (#719)
- Added CSV export for the resurfacing schedule so public works folks can dump it into whatever ancient system their city is still running
- Performance improvements and some dependency updates I should have done months ago
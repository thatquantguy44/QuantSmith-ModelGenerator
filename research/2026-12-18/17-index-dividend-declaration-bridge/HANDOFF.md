# Handoff — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of and construct a minimal synthetic fixture for trailing seasonal dividend growth.

**BLOCKED:** licensed index constituents/divisors and futures quotes access unverified; approved dividend exposure and limits requires permission. membership and executable history licensing; declared dividends can change. Novelty screen: Options parity used dividend inputs for borrow, not dividend risk. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m equivalent hypothetical exposure × 5bp net annual value, depth cap. ROI=(B*(24-d)/12−C)/C=-7.2%; 50% benefit=-53.6%; zero benefit=−100%; break-even annual benefit $102.4k. No double counting; actual capacity/adoption/costs unverified.

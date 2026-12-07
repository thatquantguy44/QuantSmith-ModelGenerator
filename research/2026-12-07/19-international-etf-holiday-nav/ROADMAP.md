# ROADMAP — B19 — International ETF Holiday Fair-Value Hedge Error
Weeks 1–2: source/rights audit and decision definition (US-listed funds holding Asia/Europe equities); Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature.. Stop if unavailable data prevents a meaningful comparator.
Weeks 3–4: implement Local-close NAV and simple regional beta and synthetic fixture (US holiday/local market open, daylight saving, already fair-valued official NAV); sign off AC-01/02.
Weeks 5–8: candidate Market-clock conditional fair-value interval, frozen holdout and stress ETF portfolio may change and fair valuation vendor methodology is unknown.; advance only if ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim.
Weeks 9–12 or later: evaluate next-open hedge RMSE, interval coverage, net spread cost and capacity (Shadow only for liquid ETFs; include FX and hedge bid/ask, no AP assumption.); independent reviewer checks feasibility and cost.
Launch scenario 6 months, illustrative not delivery commitment. Shadow-only until approvals; no live deployment promised.

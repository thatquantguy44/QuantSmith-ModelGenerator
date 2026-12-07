# ROADMAP — A02 — Treasury Futures Margin Shock to Repo Demand
Weeks 1–2: source/rights audit and decision definition (US Treasury futures and repo); Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions.. Stop if unavailable data prevents a meaningful comparator.
Weeks 3–4: implement Historical repo volume and rate lags and synthetic fixture (Tuesday position observed only Friday; futures roll must not create cash loss); sign off AC-01/02.
Weeks 5–8: candidate Quantile regression using signed margin shock proxies, frozen holdout and stress COT categories do not identify basis trades; reverse causality and double counting.; advance only if ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020.
Weeks 9–12 or later: evaluate pinball loss, exceedance calibration, alert precision and capacity (Weekly risk alerts first; no inferred actionable CUSIP quote; licensed settlement history for sizing.); independent reviewer checks feasibility and cost.
Launch scenario 6 months, illustrative not delivery commitment. Shadow-only until approvals; no live deployment promised.

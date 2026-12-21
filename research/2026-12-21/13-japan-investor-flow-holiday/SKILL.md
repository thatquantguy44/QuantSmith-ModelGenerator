---
name: japan-investor-flow-holiday
description: Research japan investor flow holiday with point-in-time evidence and falsification.
---

# 13 — Japan Foreign Securities Flow Holiday and Sign Harmonization

**B — Domestic/global quant | Japan FX and global rates | Priority 95/100 | Proposal only**

Trigger when analyst requests Japan Foreign Securities Flow Holiday and Sign Harmonization. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate report_date, period_start/end, transaction category, flow JPY, sign regime, holiday count, FX observations against schema and clock: Weekly release after official publication, Dec 17 report available; never use later revisions or full current-week prices. (2) Compute Normalize f_t=s_t F_t/n_t where s is published sign convention, n actual eligible business days; z_t=(f_t-rolling median)/MAD with training-only seasonal groups. Fit log RV_t+1=alpha+beta z_t+gamma log RV_t. Reject n=0 or incompatible coverage. (3) compare Raw weekly net flow plus lagged RV and Calendar-normalized robust regression, challenger Hierarchical mixed-frequency investor-type model where available. (4) Run Pre-2014 sign inversion, holiday shortened week, revision, investor coverage changes; assess RMSE, calibration, holiday holdout and cost sensitivity. (5) Report evidence, constraints, scenario economics and go/no-go: Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

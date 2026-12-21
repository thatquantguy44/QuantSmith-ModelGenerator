---
name: treasury-reopening-specialness
description: Research treasury reopening specialness with point-in-time evidence and falsification.
---

# 09 — Treasury Reopening Settlement Supply Shock to Specialness

**A — Securities finance | US Treasury repo | Priority 89/100 | Proposal only**

Trigger when analyst requests Treasury Reopening Settlement Supply Shock to Specialness. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate CUSIP, announcement/result/issue timestamps, offered/accepted par, outstanding float, GC and specific repo quote against schema and clock: Future settlement calendar known at announcement; accepted amount only after result; settlement completion not assumed before issue. (2) Compute Define x_it=Q_reopen_i/F_i,t-1, known at announcement or auction result as appropriate. Panel local projection y_i,t+h-y_i,t-1=alpha_i+delta_t+beta_h x_it+gamma_h Z_it+epsilon, separate announce, auction, settlement windows; y=GC-specific rate bp. Matched controls exclude overlapping auctions; no causal claim absent pretrends. (3) compare Age/tenor fixed effects and trailing specialness and Matched event panel with local projections, challenger Staggered event study and partial pooling. (4) Run Anticipation, unscheduled reopening, simultaneous buybacks, no quote; assess MAE, pretrend/placebo, net spread after bid/ask and fees. (5) Report evidence, constraints, scenario economics and go/no-go: A settlement-phase reopening model reduces five-day specialness MAE by 10% over age, tenor and lagged specialness alone. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

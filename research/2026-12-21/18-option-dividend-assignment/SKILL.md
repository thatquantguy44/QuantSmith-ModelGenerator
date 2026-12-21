---
name: option-dividend-assignment
description: Research option dividend assignment with point-in-time evidence and falsification.
---

# 18 — American Option Dividend Assignment Liquidity Risk

**B — Domestic/global quant | US equity options | Priority 90/100 | Proposal only**

Trigger when analyst requests American Option Dividend Assignment Liquidity Risk. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate contract_id, style, strike, expiry, multiplier, spot, dividend announcement/version, executable quote, exercise/assignment outcome against schema and clock: Dividend only after announced; option quotes before cutoff; actual assignment delivered later used only as outcome. (2) Compute For call, exercise advantage A=(S-K)^+-C_cont where C_cont from dividend-aware tree; estimate p=logit^{-1}(beta0+beta1 A+beta2 days_to_ex). For short n contracts multiplier m, assigned Q=m Binomial(n,p) is initial approximation; cash/stock obligations by side; optimize liquidity buffer under ES constraint, allow clustered assignment. (3) compare ITM and days-to-expiry threshold and Dividend-adjusted tree plus calibrated hazard, challenger Hierarchical clustered assignment distribution and robust liquidity buffer. (4) Run European exercise style, special dividend adjustment, early exercise despite OTM, correlated assignment; assess Brier, cash-flow RMSE, ES breach, carry. (5) Report evidence, constraints, scenario economics and go/no-go: Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

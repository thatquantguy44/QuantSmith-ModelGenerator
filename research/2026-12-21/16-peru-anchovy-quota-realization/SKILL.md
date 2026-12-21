---
name: peru-anchovy-quota-realization
description: Research peru anchovy quota realization with point-in-time evidence and falsification.
---

# 16 — Peru Anchovy Quota Realization and Fishmeal Feed-Cost Risk

**B — Domestic/global quant | Peru fisheries / global aquaculture equities | Priority 92/100 | Proposal only**

Trigger when analyst requests Peru Anchovy Quota Realization and Fishmeal Feed-Cost Risk. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate season, region, quota_version, closure notice time, catch tonnes, yield, fishmeal price, importer exposure against schema and clock: Use original quota/closure announcements and released catches; no subsequent closure or final catch in features. (2) Compute Q_real=min(Q_quota,sum_d open_d c_d), F=eta Q_real with eta in physically verified yield range. Forecast landed catch rates c_d, open indicator known at cutoff; future closures scenario draws. Feed cost C_i=Fmeal_price × exposure_i; prices not assumed linear in supply. (3) compare Announced quota × historical average yield and Constrained cumulative catch state model, challenger Stochastic seasonal closure and yield model. (4) Run Quota change, juvenile closure, unit mismatch, missing catch not zero; assess Supply MAE, import-cost MAE, mass-balance violations. (5) Report evidence, constraints, scenario economics and go/no-go: Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

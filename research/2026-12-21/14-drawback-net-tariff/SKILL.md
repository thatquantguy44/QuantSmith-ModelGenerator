---
name: drawback-net-tariff
description: Research drawback net tariff with point-in-time evidence and falsification.
---

# 14 — US Duty Drawback Lag and Net Tariff Exposure

**B — Domestic/global quant | US import/export industrial equities | Priority 94/100 | Proposal only**

Trigger when analyst requests US Duty Drawback Lag and Net Tariff Exposure. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate HTS code, tariff rate, import/export aggregates, issuer disclosure, eligible program, refund filing/payment evidence against schema and clock: Use tariff rules effective and published by decision, original trade releases and filing acceptance; later refunds labels. (2) Compute Net cash burden C_t=D_t-R_t, R_t=sum_k q_k d_k e_k a_k where d eligible duty per unit, e verified eligible fraction, a observed paid indicator; unknown e/a produce [0, eligible upper bound]. Forecast refund lag separately; never infer entitlement from exports alone. (3) compare Gross import duty proxy and Partial-identification net cash burden model, challenger Hierarchical refund timing model with evidence spans. (4) Run Ineligible tariff, duplicate claims, retroactive tariff revisions, export not qualifying; assess Margin MAE, bound coverage, extraction precision. (5) Report evidence, constraints, scenario economics and go/no-go: Evidence-backed refund bounds improve next-quarter cash-flow margin MAE by 10% over gross tariff proxy, with 98% extraction precision. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

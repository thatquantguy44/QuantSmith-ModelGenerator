---
name: soma-extension-persistence
description: Research soma extension persistence with point-in-time evidence and falsification.
---

# 03 — SOMA Loan Extension Persistence and Scarcity Duration

**A — Securities finance | US Treasury securities lending | Priority 95/100 | Proposal only**

Trigger when analyst requests SOMA Loan Extension Persistence and Scarcity Duration. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate against schema and clock: Only after operation results disseminate; exclude exercises and use licensed quotes timestamped before prediction; later labels withheld. (2) Compute Let E_it be observed extension amount, A_it ordinary auction accepted amount and q_it=E_it/(E_it+A_it+epsilon). Quantile regression Q_tau(y_i,t+5)=alpha_i+beta q_it+gamma log(1+A_it)+theta X_it; y is issue-level GC minus special repo rate, bp. No inference of individual borrower identity. (3) compare Lagged specialness and ordinary auction demand and Panel quantile regression with extension share, challenger Hierarchical duration-state model with interval-censored episodes. (4) Run Exercise mixed into extensions, zero amounts, missing quotes not zero; assess Pinball loss at 0.9, calibration, stable issue holdout. (5) Report evidence, constraints, scenario economics and go/no-go: Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

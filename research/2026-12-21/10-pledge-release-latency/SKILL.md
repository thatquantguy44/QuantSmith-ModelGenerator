---
name: pledge-release-latency
description: Research pledge release latency with point-in-time evidence and falsification.
---

# 10 — Post-Maturity Pledge Release Latency and Reuse Readiness

**A — Securities finance | US collateral financing | Priority 88/100 | Proposal only**

Trigger when analyst requests Post-Maturity Pledge Release Latency and Reuse Readiness. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance against schema and clock: Decision at maturity/request; only final confirmations unlock inventory; late amendments update state prospectively. (2) Compute For lot i, T_i=confirmed release time minus eligible maturity/request time. Estimate P(T_i<=h|X). Define available A_i(t)=q_i 1{confirmed legal release by t}; recommendations may forecast readiness but execution requires A_i. Optimize planning cost of idle value-hours plus contingent replacement fees. (3) compare Assume maturity releases collateral and Survival model plus hard availability state machine, challenger Semi-Markov release process with constrained preplanning. (4) Run Maturity without release, rejected withdrawal, collateral reuse rights unclear; assess Brier, false-ready rate, idle USD-hours, zero illegal allocations. (5) Report evidence, constraints, scenario economics and go/no-go: Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

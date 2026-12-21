---
name: collateral-denominator-cliff
description: Research collateral denominator cliff with point-in-time evidence and falsification.
---

# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

Trigger when analyst requests Collateral Concentration Denominator-Cliff Stress. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status against schema and clock: Recompute after confirmed valuations or approved withdrawals; scenario shocks frozen before validation. (2) Compute For scenario s, w_js=V_js/(sum_i V_is), V_is=q_i P_is (1-h_is) if contract uses haircut-adjusted value; otherwise use contract basis. Choose buffer b_j to minimize carry subject to w_js<=L_j in approved stress set, coverage>=R, no unauthorized assets. Reject zero denominator. (3) compare Static percentage cap check and Scenario ratio stress and buffer optimizer, challenger Distributionally robust fractional constraints with joint withdrawals. (4) Run Unrelated asset shock, zero denominator, haircut basis mismatch; assess Stress breaches, buffer cost, coverage violations. (5) Report evidence, constraints, scenario economics and go/no-go: Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

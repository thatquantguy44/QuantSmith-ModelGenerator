---
name: daylight-credit-attribution
description: "Research procedure for Daylight Overdraft Cost Attribution for SFT Settlement"
---
# SKILL — Daylight Overdraft Cost Attribution for SFT Settlement
A — Securities finance | US Fedwire-linked settlement | ID 05
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Assign scarce intraday credit costs to financing settlement obligations.
1. Confirm hypothesis and authorized clock/fields: timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff..
2. Register sources and units; build fixture offsetting credits arrive before versus after debit.
3. Calculate C=∫ r(t)[-B(t)-H(t)]^+dt; B=USD cash balance, H=eligible collateralized/free credit amount, r=USD per USD-time; apply approved cap and fee function; ΔC_i=C(all)-C(without i) as diagnostic not additive.
4. Reproduce pro rata gross payment amount; implement time-ordered path reconstruction and marginal counterfactual; ablate sampled Shapley allocation with event feasible scenarios.
5. Evaluate reconcile total cost within 1%; ≥5% reduction in simulated controllable fee; stress actual intraday pricing policy and legal eligibility not established by historical page; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.

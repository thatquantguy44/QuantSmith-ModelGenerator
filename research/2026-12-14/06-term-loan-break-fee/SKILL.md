---
name: term-loan-break-fee
description: "Research procedure for Fixed-Term Securities Loan Break-Fee Pricing"
---
# SKILL — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Quote term fee and authorized break premium versus open lending.
1. Confirm hypothesis and authorized clock/fields: signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote..
2. Register sources and units; build fixture nonbreakable term and zero-break-fee contract.
3. Calculate V=E[∫_0^τ qf(t)dt + K(τ)1{τ<T}−C(τ)]; q=shares or dollar notional consistent with f, τ=return time, K=USD break fee, C=cost; τ limited by contract and T.
4. Reproduce fixed-term premium using historical mean life; implement competing-risk survival with contract payoff; ablate joint fee and termination hazard with real-option valuation.
5. Evaluate ≥10% lower net contribution MAE; calibrated termination Brier; stress termination right, recall and borrower behavior endogenous; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.

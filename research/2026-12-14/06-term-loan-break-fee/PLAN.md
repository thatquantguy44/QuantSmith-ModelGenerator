# PLAN — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed term_loan_break_fee features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline fixed-term premium using historical mean life; candidate competing-risk survival with contract payoff; advanced joint fee and termination hazard with real-option valuation. Compare same decision universe, costs and constraints. V=E[∫_0^τ qf(t)dt + K(τ)1{τ<T}−C(τ)]; q=shares or dollar notional consistent with f, τ=return time, K=USD break fee, C=cost; τ limited by contract and T.
## Controls
Stress termination right, recall and borrower behavior endogenous. Fixture: nonbreakable term and zero-break-fee contract. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. high/medium.

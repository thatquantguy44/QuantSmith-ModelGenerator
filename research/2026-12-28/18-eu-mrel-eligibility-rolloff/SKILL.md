---
name: eu-mrel-eligibility-rolloff
description: Evaluate eu bank mrel eligibility roll-off and non-call spread with point-in-time inputs and explicit falsification.
---

# EU bank MREL eligibility roll-off and non-call spread

Q27-18 | B — Domestic & Global Markets | European bank senior nonpreferred credit

1. Resolve decision and units: H_t=E_t-R_t; E_t=sum_i N_i I(eligible_i(t))+approved capital; R requirement in same currency/basis; for issuer decision model P(noncall_i)=logit(a+b*H_t+c*refinancing_cost+X); N nominal; eligibility and legal permission separately verified.
2. Load public references; document EBA Dec 2 dashboard is aggregate and reports roll-over needs; not issuer-specific permission or holdings. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At issuer disclosure or resolution authority publication; call announcement only once released.
4. Build Lagged spreads and years to call, then Eligibility timeline plus hierarchical logistic hazard; optional Competing-risk call/refinance model with uncertainty in institution-level requirements.
5. Replay A bond eligible today falls below residual-maturity requirement before maturity; do not assume automatic redemption. and check Conditioning only on called bonds, assuming call date equals eligibility roll-off, lookahead on approval.
6. Apply gate 10% lower Brier score for non-call at scheduled date, retain all eligible called/noncalled bonds. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.

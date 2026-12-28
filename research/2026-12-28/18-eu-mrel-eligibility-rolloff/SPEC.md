# EU bank MREL eligibility roll-off and non-call spread

Q27-18 | B — Domestic & Global Markets | European bank senior nonpreferred credit

## Hypothesis
10% lower Brier score for non-call at scheduled date, retain all eligible called/noncalled bonds.

## Formulation
H_t=E_t-R_t; E_t=sum_i N_i I(eligible_i(t))+approved capital; R requirement in same currency/basis; for issuer decision model P(noncall_i)=logit(a+b*H_t+c*refinancing_cost+X); N nominal; eligibility and legal permission separately verified.

REQ-Q27-18-01: implement Eligibility timeline plus hierarchical logistic hazard against Lagged spreads and years to call.
REQ-Q27-18-02: enforce At issuer disclosure or resolution authority publication; call announcement only once released.
REQ-Q27-18-03: reproduce A bond eligible today falls below residual-maturity requirement before maturity; do not assume automatic redemption.
NFR-Q27-18-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-18-01: 10% lower Brier score for non-call at scheduled date, retain all eligible called/noncalled bonds.
AC-Q27-18-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: EBA Dec 2 dashboard is aggregate and reports roll-over needs; not issuer-specific permission or holdings. Licensed: Bond prospectuses, historical executable spreads, call notices. Permissioned: Optional approved credit portfolio and scenario limits.
Risks: Conditioning only on called bonds, assuming call date equals eligibility roll-off, lookahead on approval.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 135; annual benefit 90 net of incremental execution frictions, launch delay 7 months; driver $180m monitored credit exposure x 5 bp decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = -5.6%; at 50% benefit -52.8%; zero benefit -100%; break-even annual benefit 95.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

# Split-rating collateral eligibility transition

Q27-07 | A — Securities Finance | US/EU corporate bond collateral

## Hypothesis
10% lower stressed forced-substitution cost at comparable carry; zero seeded eligibility breaches.

## Formulation
min_x c*x+E[p*(R-V_s(x))_+]; V_s=sum_i q_i v_i h_i^adj I(approved_rule(ratings_i,s)); x replacements; q quantity, v price, h^adj haircut multiplier, R required value; eligible substitutes, issuer limits and coverage mandatory.

REQ-Q27-07-01: implement Ordered rating transition model with disagreement features against Current approved composite rating only.
REQ-Q27-07-02: enforce At rating notification or daily review after actual release; withdrawn ratings retain explicit unknown status.
REQ-Q27-07-03: reproduce Two agencies disagree and mandate uses lower rating; engine must obey mandate not average.
NFR-Q27-07-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-07-01: 10% lower stressed forced-substitution cost at comparable carry; zero seeded eligibility breaches.
AC-Q27-07-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Public filings and aggregate repo context; no validated multi-agency historical rating series. Licensed: Timestamped rating announcements, bond prices, eligibility feeds. Permissioned: Approved agency mapping rule, collateral holdings and substitution costs.
Risks: Restated rating histories and hindsight-selected agencies; ratings not equivalent to eligibility.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 140; annual benefit 90 net of incremental execution frictions, launch delay 7 months; driver $450m average affected eligible collateral x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -8.9%; at 50% benefit -54.5%; zero benefit -100%; break-even annual benefit 98.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

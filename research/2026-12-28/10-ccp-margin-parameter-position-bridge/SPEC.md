# Cleared SFT margin parameter-versus-position change attribution

Q27-10 | A — Securities Finance | US/EU cleared securities financing

## Hypothesis
Exact attribution on supported synthetic cases, 10% lower margin-change MAE and 20% fewer unexplained review dollars.

## Formulation
M(P,theta); phi_P=0.5*[M(P1,t0)-M(P0,t0)+M(P1,t1)-M(P0,t1)]; phi_theta=DeltaM-phi_P; P portfolio, theta approved parameter/model version. If counterfactual valuations unavailable return unidentified residual; same units and model scope.

REQ-Q27-10-01: implement Two-factor symmetric attribution and versioned margin adapter against Explain change using notional change only.
REQ-Q27-10-02: enforce At margin publication using both archived parameter versions; no future parameter release in forecast.
REQ-Q27-10-03: reproduce If old model executable unavailable, label residual rather than invent old valuation.
NFR-Q27-10-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-10-01: Exact attribution on supported synthetic cases, 10% lower margin-change MAE and 20% fewer unexplained review dollars.
AC-Q27-10-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: BIS transparency policy and public repo aggregates; not access to CCP calculator parameters. Licensed: Authorized margin calculator access and market data. Permissioned: Portfolio snapshots, model parameter vintages, realized margin and approved scenario valuations.
Risks: Current calculator overwrites historical parameters; nonlinear interaction ignored.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 135; annual benefit 80 net of incremental execution frictions, launch delay 7 months; driver 800 avoided reviews x $100 net cost. Undiscounted ROI = (B*(24-d)/12-C)/C = -16.0%; at 50% benefit -58.0%; zero benefit -100%; break-even annual benefit 95.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

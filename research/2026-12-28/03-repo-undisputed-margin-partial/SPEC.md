# Repo margin dispute undisputed-portion payment policy

Q27-03 | A — Securities Finance | US and European bilateral repo

## Hypothesis
15% lower overdue undisputed dollar-hours; zero seeded duplicate/unauthorized payments; no missed hard deadlines.

## Formulation
min sum_t (k_t y_t + p_t U_t + c_t z_t); U_t=max(0,M_t-sum_{u<=t} y_u); 0<=sum y<=authorized cumulative obligation; y cash transfers, M independently confirmed amount due, U uncovered due, z transfer count, k funding cost, p exposure penalty. Disputed incremental amount only after authorized resolution; mandatory deadlines hard.

REQ-Q27-03-01: implement Event-sourced constrained payment scheduler against All-or-nothing dispute workflow.
REQ-Q27-03-02: enforce At receipt of each authorized call or resolution event; payment initiation is not confirmation.
REQ-Q27-03-03: reproduce A revised call arrives after a partial payment; only residual authorized payment is permitted.
NFR-Q27-03-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-03-01: 15% lower overdue undisputed dollar-hours; zero seeded duplicate/unauthorized payments; no missed hard deadlines.
AC-Q27-03-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Policy report is general margin background, not a repo contractual rule; public aggregates omit disputes. Licensed: Reference valuations and payment charges. Permissioned: Call versions, approved undisputed amounts, settlement confirmations and agreement-specific deadlines.
Risks: Post-resolution amounts contaminating original decisions; repeated messages.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 110; annual benefit 100 net of incremental execution frictions, launch delay 5 months; driver 1,000 avoided escalations x $100 net cost. Undiscounted ROI = (B*(24-d)/12-C)/C = +43.9%; at 50% benefit -28.0%; zero benefit -100%; break-even annual benefit 69.5k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

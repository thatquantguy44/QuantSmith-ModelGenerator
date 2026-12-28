# Agent-versus-principal stock-loan capacity route

Q27-04 | A — Securities Finance | US securities lending

## Hypothesis
5% higher net contribution at equal approved risk budget; all seeded capacity/role breaches rejected.

## Formulation
max sum_j x_j(f_j-c_j-k_j)-lambda*ES(L(x)); sum x_j<=Q; x_j<=eligible_j*cap_j; approved principal-level credit and inventory constraints. x shares, f/c annualized net cash per share, k capital/indemnity cost per share, Q demand, L scenario loss. Use consistent horizon and role-specific exposure.

REQ-Q27-04-01: implement Role-aware constrained contribution frontier against Highest approved fee.
REQ-Q27-04-02: enforce Pre-trade after role authorization and quote receipt, before expiry.
REQ-Q27-04-03: reproduce Agent intermediary and two disclosed principals have different approved capacity; cannot pool absent authorization.
NFR-Q27-04-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-04-01: 5% higher net contribution at equal approved risk budget; all seeded capacity/role breaches rejected.
AC-Q27-04-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: FINRA role disclosure guidance and public filings provide context, not permission or actual role economics. Licensed: Executable loan quotes and market financing marks. Permissioned: Approved role and principal mapping, capacity, indemnity terms, risk limits.
Risks: Treating agent as principal, later route classification and unobserved rejected quotes.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 150; annual benefit 110 net of incremental execution frictions, launch delay 7 months; driver $550m average eligible routed exposure x 2 bp net annual contribution. Undiscounted ROI = (B*(24-d)/12-C)/C = +3.9%; at 50% benefit -48.1%; zero benefit -100%; break-even annual benefit 105.9k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

# Agent-versus-principal stock-loan capacity route

Q27-04 | A — Securities Finance | US securities lending

## Architecture and contract
Adapter agency_principal_capacity_route.ingest maps FINRA role disclosure guidance and public filings provide context, not permission or actual role economics. into timestamped records; separate licensed adapter for Executable loan quotes and market financing marks; permissioned Approved role and principal mapping, capacity, indemnity terms, risk limits stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: max sum_j x_j(f_j-c_j-k_j)-lambda*ES(L(x)); sum x_j<=Q; x_j<=eligible_j*cap_j; approved principal-level credit and inventory constraints. x shares, f/c annualized net cash per share, k capital/indemnity cost per share, Q demand, L scenario loss. Use consistent horizon and role-specific exposure.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: Pre-trade after role authorization and quote receipt, before expiry.
Implement baseline Highest approved fee first, then Role-aware constrained contribution frontier. Challenger Distributionally robust routing with role-specific legal exposure scenarios only after simple model survives holdout; otherwise stop. Domain-specific failure: Agent intermediary and two disclosed principals have different approved capacity; cannot pool absent authorization.
Data acquisition, schema validation and real runtime remain BLOCKED.

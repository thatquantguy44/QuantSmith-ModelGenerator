# Loaned-share rights subscription funding optimizer

Q27-02 | A — Securities Finance | US equities / transferable and nontransferable rights

## Hypothesis
10% lower weighted missed authorized election value; zero unauthorized actions; cash and rights reconcile exactly.

## Formulation
max sum_s p_s [x(P_s-K)+z R_s]-costs; b*x+z<=Q; K*x<=C; x,z integer nonnegative, x shares subscribed, b rights/share, z rights sold, Q confirmed rights, K subscription price, C approved funding, R_s right sale value, P_s resulting share value. Only owner-authorized actions; uncertain oversubscription not available.

REQ-Q27-02-01: implement Integer allocation with rights and cash conservation against Manual exercise/sale workflow using announced deadline.
REQ-Q27-02-02: enforce After announcement version and owner instruction are received, before applicable rights cutoff; later allotment excluded.
REQ-Q27-02-03: reproduce Nontransferable rights and oversubscription rejected when not explicitly approved.
NFR-Q27-02-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-02-01: 10% lower weighted missed authorized election value; zero unauthorized actions; cash and rights reconcile exactly.
AC-Q27-02-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Public terms and DTC workflow do not establish borrower obligations or owner elections. Licensed: Corporate action feed, rights quotes and settlement fees. Permissioned: Approved elections, contract rights, actual rights and cash balances.
Risks: Lookahead via final subscription allotment; invalid transferable-right assumption.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 105; annual benefit 100 net of incremental execution frictions, launch delay 4 months; driver 800 avoided events x $125 net cost. Undiscounted ROI = (B*(24-d)/12-C)/C = +58.7%; at 50% benefit -20.6%; zero benefit -100%; break-even annual benefit 63.0k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

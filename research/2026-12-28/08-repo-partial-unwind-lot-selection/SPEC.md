# Repo partial unwind lot selection and remaining economics

Q27-08 | A — Securities Finance | US and European bilateral repo

## Hypothesis
5% lower modeled unwind economic cost; zero lot over-closure or unauthorized matching.

## Formulation
min sum_j x_j (k_j + PV_j); sum x_j=Q; 0<=x_j<=q_j; x_j lot quantity closed, q_j open quantity, k_j authorized unwind fee, PV_j signed difference in remaining financing cost versus replacement on common horizon. Fixed allocation if agreement requires it; no unauthorized netting.

REQ-Q27-08-01: implement Lot-level linear or integer cost allocation against FIFO within approved eligible lots.
REQ-Q27-08-02: enforce Before authorized unwind acceptance with then-open balances; confirm actual closure after execution.
REQ-Q27-08-03: reproduce Two same-CUSIP lots have different rate/maturity; mandatory FIFO overrides apparent cheaper close.
NFR-Q27-08-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-08-01: 5% lower modeled unwind economic cost; zero lot over-closure or unauthorized matching.
AC-Q27-08-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Public repo and security metadata only; no partial-close confirmations. Licensed: Executable replacement rates and security marks. Permissioned: Original lot IDs, authorized unwind rules, accrued fees and settlement evidence.
Risks: Latest balance overwrite, comparing unequal maturities, or treating booked closure as settled.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 110; annual benefit 80 net of incremental execution frictions, launch delay 5 months; driver $400m annual eligible unwinds x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = +15.2%; at 50% benefit -42.4%; zero benefit -100%; break-even annual benefit 69.5k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

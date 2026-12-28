# Repo firm-quote validity and execution timing

Q27-06 | A — Securities Finance | US Treasury repo RFQ

## Hypothesis
5% lower all-in execution cost at fill noninferiority within 2 percentage points; no invalid quote selections.

## Formulation
min_j E[C_j*I(fill)+(C_alt+penalty)*I(no fill)]; P(fill|age,size,tenor,market) via survival; C dollars for same notional/horizon, age measured from actual quote receipt; size <= firm quote size, current validity required.

REQ-Q27-06-01: implement Competing-risk quote expiration/rejection survival against Lowest displayed eligible rate at decision.
REQ-Q27-06-02: enforce At RFQ decision before quote expires; do not use eventual execution status as feature.
REQ-Q27-06-03: reproduce Quote canceled before decision must be excluded even if price remains in screen cache.
NFR-Q27-06-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-06-01: 5% lower all-in execution cost at fill noninferiority within 2 percentage points; no invalid quote selections.
AC-Q27-06-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Aggregate repo rates are context only, not RFQ histories or executable offers. Licensed: Timestamped executable quotes where licensed. Permissioned: Firm/indicative flags, quote lifecycle, accept/reject and approved workflow logs.
Risks: Selection of accepted quotes only, unobserved dealer responses and stale indicative quotes.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 100 net of incremental execution frictions, launch delay 7 months; driver $500m annual eligible executed notional x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -2.3%; at 50% benefit -51.1%; zero benefit -100%; break-even annual benefit 102.4k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.

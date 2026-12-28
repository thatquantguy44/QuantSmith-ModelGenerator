---
name: repo-quote-validity-hazard
description: Evaluate repo firm-quote validity and execution timing with point-in-time inputs and explicit falsification.
---

# Repo firm-quote validity and execution timing

Q27-06 | A — Securities Finance | US Treasury repo RFQ

1. Resolve decision and units: min_j E[C_j*I(fill)+(C_alt+penalty)*I(no fill)]; P(fill|age,size,tenor,market) via survival; C dollars for same notional/horizon, age measured from actual quote receipt; size <= firm quote size, current validity required.
2. Load public references; document Aggregate repo rates are context only, not RFQ histories or executable offers. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At RFQ decision before quote expires; do not use eventual execution status as feature.
4. Build Lowest displayed eligible rate at decision, then Competing-risk quote expiration/rejection survival; optional Conservative policy evaluation with logged propensities and market regimes.
5. Replay Quote canceled before decision must be excluded even if price remains in screen cache. and check Selection of accepted quotes only, unobserved dealer responses and stale indicative quotes.
6. Apply gate 5% lower all-in execution cost at fill noninferiority within 2 percentage points; no invalid quote selections. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.

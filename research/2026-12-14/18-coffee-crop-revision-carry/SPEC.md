# SPEC — Coffee Crop-Year Revision and Calendar Carry
B — Domestic/global quant | Brazil/Vietnam/global coffee | ID 18
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Crop estimates are revised at irregular intervals and marketed supply may differ from calendar-year totals. Test whether first-release crop revisions improve spread risk forecasts. Vintage crop balance innovations reduce next-month calendar-spread forecast MAE 10%.
H0: no material improvement against seasonal spread and lagged inventories at equal feasible cost/risk.
## Formulation
`Z=(Q_rev−Q_prev)/Use_prev; Q=tonnes crop-year production, Use=tonnes prior known usage; S=F_near−F_far USD/unit; constrain contract grade/currency and no roll leakage.`
## Data contract
USDA report prior and current released vintages, crop year, export and inventory, futures quotes; December 16 release unavailable today; use actual release clock. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement seasonal spread and lagged inventories with feasible costs.
- REQ-03 implement release-event local projections and compare state-space marketed supply with crop-year scenarios only after baseline.
- REQ-04 evaluate ≥10% lower holdout MAE; positive after-cost paper economics required for trading.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture unreleased report and revised crop-year mapping rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower holdout MAE; positive after-cost paper economics required for trading; AC-04 complete evidence and no rights breach. Threat: Brazil/Vietnam grades differ, two reports/year limits effective n. Hypothetical 24-month total project expenditure $135k (engineering, data, maintenance); annual incremental benefit $75k net of direct implementation/execution frictions; launch delay 7 months. Driver: $25m hypothetical hedge × 30 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-21.3%; at half benefit -60.6%; at zero benefit −100%; annual break-even $95.3k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

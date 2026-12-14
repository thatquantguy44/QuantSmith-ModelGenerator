# SPEC — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
B — Domestic/global quant | US taxable fund allocation | ID 15
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Investors may underestimate taxable fund distributions ahead of portfolio selection. Estimate distribution risk before taxable allocations; no personalized tax advice. Preannounced distribution and realized-gain features improve distribution-size MAE 10% over historical yield.
H0: no material improvement against prior-year distribution yield at equal feasible cost/risk.
## Formulation
`D_i=G_i/N_i; G=USD distributable realized gains after applicable offsets, N=shares; estimated tax drag τD/P with assumed tax rate τ and NAV P; uncertainty if tax basis unknown.`
## Data contract
fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement prior-year distribution yield with feasible costs.
- REQ-03 implement hierarchical two-part distribution-size model and compare interval forecast with flows and embedded gains uncertainty only after baseline.
- REQ-04 evaluate ≥10% lower MAE and calibrated 80% interval coverage; no leakage.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture announcement after decision; zero distribution fund rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower MAE and calibrated 80% interval coverage; no leakage; AC-04 complete evidence and no rights breach. Threat: holdings market value not tax basis; tax treatment varies. Hypothetical 24-month total project expenditure $110k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 5 months. Driver: $60m hypothetical eligible assets × 15 bp annual avoidable tax drag. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+29.5%; at half benefit -35.2%; at zero benefit −100%; annual break-even $69.5k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

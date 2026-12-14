# SPEC — Supplier-Finance Adjusted Working-Capital Quality
B — Domestic/global quant | US equities and credit | ID 11
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Reported payable days can rise because suppliers are financed through intermediaries, not operating efficiency. Flag cash conversion improvement that depends on supplier finance. Obligation-adjusted payable measures improve next-year cash-flow downside Brier score 10%.
H0: no material improvement against reported DPO and cash flow trend at equal feasible cost/risk.
## Formulation
`AP*=AP−S where S=disclosed supplier-finance obligations included in AP; DPO*=365 AP*/COGS; classify unknown overlap as interval; USD units; COGS>0.`
## Data contract
filings/accession, AP, COGS, disclosed obligations and classification, cash flows; first dissemination then next session. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement reported DPO and cash flow trend with feasible costs.
- REQ-03 implement evidence-backed adjustment with logistic panel and compare partial identification and survival model for financing unwind only after baseline.
- REQ-04 evaluate ≥10% lower Brier; ≥98% extraction precision on adjudicated spans.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture obligation outside AP; amended filing arrives later rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower Brier; ≥98% extraction precision on adjudicated spans; AC-04 complete evidence and no rights breach. Threat: disclosure classification and accounting overlap; do not subtract unknown balances. Hypothetical 24-month total project expenditure $115k (engineering, data, maintenance); annual incremental benefit $126k net of direct implementation/execution frictions; launch delay 4 months. Driver: 700 analyst reviews × $180 net saved/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+82.6%; at half benefit -8.7%; at zero benefit −100%; annual break-even $69.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

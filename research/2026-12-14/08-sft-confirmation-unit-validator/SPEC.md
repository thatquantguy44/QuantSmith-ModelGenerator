# SPEC — SFT Confirmation Unit and Quotation Semantics Validator
A — Securities finance | US and international SFT | ID 08
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Equivalent confirmations encode rates, price units, haircut conventions and day basis differently. Reject ambiguous units before downstream valuation or matching. Typed financial semantics catch every seeded unit mismatch and cut false breaks 25%.
H0: no material improvement against string/field equality at equal feasible cost/risk.
## Formulation
`N_cash=N_face·p/u·(1−h); p=quoted price in units u per par; h=approved fractional haircut; r_bps=r_decimal×10^4; reject incompatible currencies/conventions; use Decimal.`
## Data contract
paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement string/field equality with feasible costs.
- REQ-03 implement typed units and dimensional normalization and compare SMT equivalence plus evidence-assisted schema mapping only after baseline.
- REQ-04 evaluate 100% seeded unit error detection; ≥25% lower false breaks.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture 100 bp vs 1%; price per 100 vs per 1; haircut vs initial margin rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate 100% seeded unit error detection; ≥25% lower false breaks; AC-04 complete evidence and no rights breach. Threat: normalization cannot override ambiguous legal terms. Hypothetical 24-month total project expenditure $85k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 3 months. Driver: 900 manual breaks × $100 net each/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+85.3%; at half benefit -7.4%; at zero benefit −100%; annual break-even $48.6k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

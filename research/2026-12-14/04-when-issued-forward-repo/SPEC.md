# SPEC — When-Issued Treasury Forward-Start Repo Allocation Risk
A — Securities finance | US Treasury primary market | ID 04
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Pre-auction financing commitments may exceed the security quantity ultimately obtained. Set feasible forward-start repo quantity before auction allocation is known. Chance-constrained forward commitments reduce expected replacement loss 10% without reducing filled volume more than 2%.
H0: no material improvement against fixed fraction of requested auction size at equal feasible cost/risk.
## Formulation
`min_q E[c_s(q-A)^+ + c_o(A-q)^+]; q/A=committed and awarded USD face; c=USD cost per face dollar; q≤approved limit; P(q>A+available substitute)≤ε.`
## Data contract
auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement fixed fraction of requested auction size with feasible costs.
- REQ-03 implement empirical quantile allocation with asymmetric losses and compare distributionally robust stochastic programming only after baseline.
- REQ-04 evaluate ≥10% cost reduction; fill rate noninferiority within 2pp.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture zero award and failed replacement quote rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% cost reduction; fill rate noninferiority within 2pp; AC-04 complete evidence and no rights breach. Threat: public auction results do not reveal own awards; endogenous bids. Hypothetical 24-month total project expenditure $140k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 7 months. Driver: $500m annual eligible commitments × 2 bp net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+1.2%; at half benefit -49.4%; at zero benefit −100%; annual break-even $98.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

# SPEC — US Earnings Guidance Interval Calibration
ID QMG-20261211-11; B — Domestic/global quant; US listed equities; status draft.
## Decision and falsification
Management guidance ranges are not necessarily calibrated probabilistic intervals; comparing midpoints loses information.
H1: Issuer/sector-specific calibrated intervals improve next-quarter earnings interval score 10% over unadjusted guidance, at ≥70% coverage of eligible issuers.
H0: Unadjusted guidance endpoints with stated nominal calibration assumption is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
S_α(l,u;y)=(u−l)+(2/α)(l−y)_++(2/α)(y−u)_+; l,u calibrated bounds, y comparable reported metric, α nominal miscoverage; require l≤u.
## Inputs and clocks
issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome. After first verified public guidance; corrections become new events; outcome never input. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Unadjusted guidance endpoints with stated nominal calibration assumption; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Hierarchical conformal calibration stratified by metric and horizon; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings.
## Economics
Illustrative only: total 24-month project cost $120k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $140k after 5 months. Lever: 800 research hours × $125 plus $40k assumed avoided forecast errors = $140k/year. Base ROI 84.7%, 50% benefit ROI -7.6%, zero benefit −100%; break-even annual benefit $75.8k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.

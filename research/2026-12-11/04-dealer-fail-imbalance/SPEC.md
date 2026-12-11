# SPEC — Primary-Dealer Receive/Deliver Fail Imbalance Monitor
ID QMG-20261211-04; A — Securities finance; US Treasury and agency funding; status draft.
## Decision and falsification
Gross fails alone obscure whether reported receiving and delivering failures are asymmetric across security groups.
H1: Lagged signed asymmetry improves next-report-week gross-fail tail warning pinball loss 10% over gross fails alone.
H0: Trailing gross fails quantile is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
S_t=(R_t−D_t)/(R_t+D_t+ε); R,D weekly reported dollar fails; ε>0; Q_.9(log(1+R_next+D_next)) estimated with lagged S and volume.
## Inputs and clocks
week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions. First public release after reporting week; forecast next not-yet-published week. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Trailing gross fails quantile; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Quantile regression with lagged normalized imbalance; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Pinball loss, alert precision; ≥10% improvement at same false alert rate.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals.
## Economics
Illustrative only: total 24-month project cost $100k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 4 months. Lever: 400 analyst hours/year × $150 plus $30k assumed net incident prevention = $90k/year. Base ROI 50.0%, 50% benefit ROI -25.0%, zero benefit −100%; break-even annual benefit $60.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.

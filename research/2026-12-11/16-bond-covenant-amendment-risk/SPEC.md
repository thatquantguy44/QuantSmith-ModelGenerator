# SPEC — US Corporate Bond Covenant Amendment Risk
ID QMG-20261211-16; B — Domestic/global quant; US corporate credit; status draft.
## Decision and falsification
Bond indenture amendments can change creditor protections without changes in headline leverage ratios.
H1: Evidence-coded amendments improve twelve-month adverse credit-event Brier score 10% over rating/leverage baseline.
H0: Rating/leverage logistic is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
logit p=α+βΔC+γZ; ΔC vector of approved clause-state changes, Z pre-event credit covariates; no inferred legal effect from extraction alone.
## Inputs and clocks
issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events. At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Rating/leverage logistic; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Clause-difference extraction + hierarchical hazard; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim.
## Economics
Illustrative only: total 24-month project cost $145k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: 500 analyst hours × $150 + $25k assumed review savings = $100k/year. Base ROI -2.3%, 50% benefit ROI -51.1%, zero benefit −100%; break-even annual benefit $102.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.

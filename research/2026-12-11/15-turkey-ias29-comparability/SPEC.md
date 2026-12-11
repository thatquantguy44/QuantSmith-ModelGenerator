# SPEC — Turkey IAS 29 Monetary Gain/Loss Comparability
ID QMG-20261211-15; B — Domestic/global quant; Turkey and international IFRS equity investors; status draft.
## Decision and falsification
Inflation restatement and monetary gains/losses complicate comparing profitability across periods and firms.
H1: Evidence-grounded comparable operating profit improves next-quarter real operating cash flow forecast MAE 10% over nominal reported margin.
H0: Reported nominal/raw margin ranking is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
P_real=Σ_j P_j I_T/I_j for eligible historical amounts; I price index; net monetary gain/loss G retained separately; no double restatement; use issuer reported policy.
## Inputs and clocks
issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency. After official filing and index release; prior vintages remain unchanged. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Reported nominal/raw margin ranking; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Accounting normalization with reconciliation and abstention; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block.
## Economics
Illustrative only: total 24-month project cost $130k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 6 months. Lever: 700 analyst hours × $120 + $16k research rework = $100k/year. Base ROI 15.4%, 50% benefit ROI -42.3%, zero benefit −100%; break-even annual benefit $86.7k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.

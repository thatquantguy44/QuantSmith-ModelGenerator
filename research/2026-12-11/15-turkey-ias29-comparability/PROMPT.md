# PROMPT — Turkey IAS 29 Monetary Gain/Loss Comparability
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for Turkey and international IFRS equity investors.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Evidence-grounded comparable operating profit improves next-quarter real operating cash flow forecast MAE 10% over nominal reported margin.
DATA: issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency
CLOCK: After official filing and index release; prior vintages remain unchanged.
MATH: P_real=Σ_j P_j I_T/I_j for eligible historical amounts; I price index; net monetary gain/loss G retained separately; no double restatement; use issuer reported policy.
BASELINE: Reported nominal/raw margin ranking
CANDIDATE: Accounting normalization with reconciliation and abstention
RISK: Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block.
GATE: Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```

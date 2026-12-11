---
name: turkey-ias29-comparability
description: "Research workflow for Turkey IAS 29 Monetary Gain/Loss Comparability; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Inflation restatement and monetary gains/losses complicate comparing profitability across periods and firms.
1. Read SPEC and SOURCES; verify issuer × fiscal period × filing version: inflation indices, restated line items, monetary result, cash flow, functional currency. 2. Apply clock: After official filing and index release; prior vintages remain unchanged. 3. Build deterministic fixture and Reported nominal/raw margin ranking. 4. Run proposed Accounting normalization with reconciliation and abstention only after baseline parity. 5. Challenge Applying restatement twice, functional currency mismatch, IFRS changes; missing disclosed index or policy means block. 6. Evaluate Reconciliation residual and cash-flow MAE; ≥98% extraction precision, ≥10% MAE improvement at ≥60% coverage. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Measurement-error panel with uncertain exposure to monetary assets. Never invent outcomes or publish private inputs. Skill is documentation, not executable.

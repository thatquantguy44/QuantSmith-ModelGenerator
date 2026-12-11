---
name: rule201-borrow-elasticity
description: "Research workflow for Rule 201 Trigger and Stock-Loan Demand Elasticity; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Price-test activation can change immediate short-selling demand; borrow requests may shift differently than trading volume.
1. Read SPEC and SOURCES; verify security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings. 2. Apply clock: At verified trigger timestamp or next open; never use final intraday low to decide earlier. 3. Build deterministic fixture and Return/volume Poisson count model. 4. Run proposed Threshold-local event panel with matching only after baseline parity. 5. Challenge Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification. 6. Evaluate Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Local randomization RD sensitivity, competing risk and heterogeneous demand. Never invent outcomes or publish private inputs. Skill is documentation, not executable.

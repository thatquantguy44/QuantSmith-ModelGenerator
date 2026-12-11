---
name: loan-minimum-fee-invoice
description: "Research workflow for Loan Minimum-Fee and Invoice Aggregation Assurance; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Per-line versus per-invoice minima and currency rounding can cause systematic billing errors even with correct rates and quantities.
1. Read SPEC and SOURCES; verify invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments. 2. Apply clock: At invoice generation using effective approved schedule known by cutoff. 3. Build deterministic fixture and Round each line and sum. 4. Run proposed Decimal contractual grouping evaluator only after baseline parity. 5. Challenge Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain. 6. Evaluate Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Symbolic equivalence tests across tiers, minima and credit notes. Never invent outcomes or publish private inputs. Skill is documentation, not executable.

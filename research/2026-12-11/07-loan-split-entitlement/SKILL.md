---
name: loan-split-entitlement
description: "Research workflow for Stock Split Loan Entitlement Quantity Reconciliation; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Split ratios and fractional settlement can produce inconsistent post-event loan quantities and claims.
1. Read SPEC and SOURCES; verify loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections. 2. Apply clock: At event notice for provisional check; final reconciliation only when confirmed allocation available. 3. Build deterministic fixture and Rounded post-split quantity check. 4. Run proposed Rational-number entitlement ledger only after baseline parity. 5. Challenge Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding. 6. Evaluate 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Property-based multi-event graph with reverse-split and symbol transition replay. Never invent outcomes or publish private inputs. Skill is documentation, not executable.

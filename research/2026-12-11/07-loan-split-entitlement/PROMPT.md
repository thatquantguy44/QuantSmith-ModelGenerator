# PROMPT — Stock Split Loan Entitlement Quantity Reconciliation
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US equity lending.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Rational-arithmetic event replay catches all seeded quantity mismatches and reduces false exceptions 25% against rounded balance checks.
DATA: loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections
CLOCK: At event notice for provisional check; final reconciliation only when confirmed allocation available.
MATH: q*=q_old a/b; q_int=approved_round(q*); f=q*−q_int; q_int+f=q*, with cash-in-lieu valued only if separately authorized.
BASELINE: Rounded post-split quantity check
CANDIDATE: Rational-number entitlement ledger
RISK: Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding.
GATE: 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```

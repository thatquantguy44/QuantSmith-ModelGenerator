# SPEC — Stock Split Loan Entitlement Quantity Reconciliation
ID QMG-20261211-07; A — Securities finance; US equity lending; status draft.
## Decision and falsification
Split ratios and fractional settlement can produce inconsistent post-event loan quantities and claims.
H1: Rational-arithmetic event replay catches all seeded quantity mismatches and reduces false exceptions 25% against rounded balance checks.
H0: Rounded post-split quantity check is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
q*=q_old a/b; q_int=approved_round(q*); f=q*−q_int; q_int+f=q*, with cash-in-lieu valued only if separately authorized.
## Inputs and clocks
loan × event × allocation: official ratio numerator/denominator, effective date, receipt, entitlement, fractional disposition, corrections. At event notice for provisional check; final reconciliation only when confirmed allocation available. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Rounded post-split quantity check; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Rational-number entitlement ledger; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 100% seeded mismatches, ≥25% fewer false escalations, zero duplicate claims.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Reverse split, fractional rules differ, late correction, special distributions; do not assume universal rounding.
## Economics
Illustrative only: total 24-month project cost $95k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $110k after 4 months. Lever: 1,000 exceptions/year × $110 net effort/error avoidance = $110k. Base ROI 93.0%, 50% benefit ROI -3.5%, zero benefit −100%; break-even annual benefit $57.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.

---
name: loan-volume-tier-marginal
description: "Tiered Securities-Loan Fee Schedule Marginal Economics research workflow for US/EU lending"
---
# Reusable research skill
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

Trigger: Optimize eligible volume subject to marginal versus all-volume rate schedules.

1. Read SPEC and source rights; reconstruct schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome at decision time.
2. Build synthetic positive and negative fixtures, including marginal contribution and exact reconciliation; boundary, all-volume drop, overlap.
3. Run/verify baseline flat mean fee before candidate piecewise fee ledger and allocation; compare advanced stochastic-demand MILP with tier cliffs only if warranted.
4. Freeze splits and costs, test hypothesis: Improve modeled net contribution 5%, detect all seeded boundary errors.
5. Stress hypothetical structures; scope and legal approval critical; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.

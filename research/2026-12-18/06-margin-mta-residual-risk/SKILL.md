---
name: margin-mta-residual-risk
description: "Margin Minimum Transfer Amount Residual Risk research workflow for US/EU bilateral SFT"
---
# Reusable research skill
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

Trigger: Manage approved call timing under thresholds and rounding.

1. Read SPEC and source rights; reconstruct agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled at decision time.
2. Build synthetic positive and negative fixtures, including cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero.
3. Run/verify baseline call whenever eligible threshold reached before candidate discrete-event residual ledger; compare advanced constrained MDP with settlement lag only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce margin processing expense 10% without increased tail uncovered exposure.
5. Stress contract rules differ; no discretionary delay of required calls; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.

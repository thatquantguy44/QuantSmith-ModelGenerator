---
name: cross-margin-offset-decay
description: "Research Treasury Cash–Futures Cross-Margin Offset Decay with point-in-time evidence and falsifiable evaluation."
---
# Skill — A06 — Treasury Cash–Futures Cross-Margin Offset Decay
Trigger: Margin offsets can change as futures roll, basis widens or hedge DV01 drifts; today's margin saving can vanish under stress.
Prerequisites: source rights, decision clock, approved constraints and schema (positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers).
1. Verify Only published method and authorized calculator snapshots available at decision; stress before roll, not hindsight parameters. and archive source/vintage.
2. Generate roll into new contract with different duration and offset revoked; record expected negative outcome.
3. Build Static offset haircut and DV01 hedge with matched costs; implement Scenario offset decay surface and constrained hedge only after baseline gate.
4. Evaluate peak shortfall ES, margin prediction error, residual DV01; stress Actual CCP algorithms/account approvals are not public; estimates cannot certify margin.; compare Robust multi-period roll/hedge optimization only if justified.
5. Stop if ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.

---
name: dvp-gridlock-cycle
description: "Research DvP Settlement Gridlock Cycle Feasibility with point-in-time evidence and falsifiable evaluation."
---
# Skill — A09 — DvP Settlement Gridlock Cycle Feasibility
Trigger: Cash and securities dependencies may form cycles that cannot settle individually despite feasible atomic multilateral execution where supported.
Prerequisites: source rights, decision clock, approved constraints and schema (obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission).
1. Verify At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them. and archive source/vintage.
2. Generate three-node cash cycle but one leg lacks securities; reject non-atomic platform; record expected negative outcome.
3. Build FIFO with cash prefunding with matched costs; implement MILP cycle selection with cash and security conservation only after baseline gate.
4. Evaluate peak prefund, weighted lateness, throughput, invariant violations; stress Payment-system research cannot establish legal DvP batch support; no unilateral netting.; compare Rolling horizon decomposition plus adversarial arrival stress only if justified.
5. Stop if ≥10% lower peak cash with zero additional missed deadlines or conservation violations is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.

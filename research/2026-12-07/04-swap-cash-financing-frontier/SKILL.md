---
name: swap-cash-financing-frontier
description: "Research Cash Equity versus Total-Return Swap Financing Frontier with point-in-time evidence and falsifiable evaluation."
---
# Skill — A04 — Cash Equity versus Total-Return Swap Financing Frontier
Trigger: Physical and synthetic long exposures differ in financing spread, margin, dividends and counterparty limits.
Prerequisites: source rights, decision clock, approved constraints and schema (spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment).
1. Verify Use executable quotes before decision; terms effective and received at t; never use realized dividends as expectations. and archive source/vintage.
2. Generate swap quote indicative only; dividend adjustment differs; fail closed; record expected negative outcome.
3. Build Physical cash financing benchmark under same exposure with matched costs; implement Constrained scenario cost frontier only after baseline gate.
4. Evaluate net annualized cost bps, hedge error, margin ES, feasible capacity; stress Public swap prints omit negotiated economics; tax/legal equivalence not assumed.; compare Distributionally robust allocation including basis, tax and closeout scenarios only if justified.
5. Stop if ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.

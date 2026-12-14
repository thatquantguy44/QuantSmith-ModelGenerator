---
name: repo-novation-leg-exposure
description: "Research procedure for Repo Novation Leg-Level Exposure Transition"
---
# SKILL — Repo Novation Leg-Level Exposure Transition
A — Securities finance | US Treasury repo | ID 01
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Recognize exposure only after the applicable leg-level guarantee event.
1. Confirm hypothesis and authorized clock/fields: leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks..
2. Register sources and units; build fixture end leg accepted while start leg is not; late reversal.
3. Calculate E(t)=Σ_l max(V_l(t)-C_l(t),0)·1{g_l(t)=0}; l=leg, V/C=USD replacement value/collateral, g=approved guarantee effective flag. Cleared exposure reported separately; no double counting.
4. Reproduce trade-level cleared flag; implement event-sourced leg guarantee state machine; ablate SMT verification of permissible transitions.
5. Evaluate zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall; stress novation terms differ by product; unmatched acceptance cannot imply guarantee; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.

---
name: substitution-overlap-cost
description: Research substitution overlap cost with point-in-time evidence and falsification.
---

# 07 — Repo Substitution In-Flight Collateral Overlap Cost

**A — Securities finance | US DVP and bilateral repo | Priority 91/100 | Proposal only**

Trigger when analyst requests Repo Substitution In-Flight Collateral Overlap Cost. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs against schema and clock: Only confirmed release/settlement states and available cutoff rules; no assumed instant swap. (2) Compute For substitution k, O_k=int max(0,V_old_enc(t)+V_new_enc(t)-R_k(t))dt in USD-hours relative to required encumbrance R; minimize sum_k c_k O_k/(365*24)+transfer fees, c annual opportunity rate. Coverage and authorized release remain hard constraints. (3) compare First-available replacement and immediate reservation and Event replay plus feasible start-time optimization, challenger Scenario scheduling with tail completion times. (4) Run Late original release, replacement fail, duplicate events, missing finality; assess Overlap USD-hours, carry cost, completion rate, coverage. (5) Report evidence, constraints, scenario economics and go/no-go: Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).

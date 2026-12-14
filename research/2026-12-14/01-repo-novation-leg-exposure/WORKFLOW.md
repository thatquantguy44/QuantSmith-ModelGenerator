# WORKFLOW — Repo Novation Leg-Level Exposure Transition
A — Securities finance | US Treasury repo | ID 01
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Leg-aware recognition eliminates seeded premature offsets and reduces adjudicated false exposure alerts 20%.
2. Source gate: leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks.; block unknown rights and missing time.
3. Freeze as-of input and run fixture end leg accepted while start leg is not; late reversal.
4. Independent baseline trade-level cleared flag; candidate event-sourced leg guarantee state machine and optional SMT verification of permissible transitions.
5. Paired holdout and full net costs; evaluate zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall; challenge novation terms differ by product; unmatched acceptance cannot imply guarantee.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```

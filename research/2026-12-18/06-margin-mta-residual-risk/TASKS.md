# Engineering work — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

| Task | Scope | Evidence required |
|---|---|---|
| T1 BLOCKED | Confirm source rights and US/EU bilateral SFT scope | source/time/authority approval; REQ-001 |
| T2 pending | Freeze schema and synthetic fixtures | AC-001; reject unavailable fields |
| T3 pending | Implement call whenever eligible threshold reached | AC-002; deterministic replay and cost checks |
| T4 pending | Implement discrete-event residual ledger | AC-003; same eligible opportunities |
| T5 pending | Compare constrained MDP with settlement lag | complexity/cost ablation |
| T6 pending | Evaluate cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero | AC-004; gate + uncertainty |
| T7 pending | Stress contract rules differ; no discretionary delay of required calls | AC-005; negative cases |
| T8 BLOCKED | Shadow and independent review | rights and evidence signoff |

Definition of done: reproducible runs, explicit null result, no constraint violations and human approval. No tests executed.

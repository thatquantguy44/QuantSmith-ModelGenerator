# Engineering work — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

| Task | Scope | Evidence required |
|---|---|---|
| T1 BLOCKED | Confirm source rights and US Treasury collateral scope | source/time/authority approval; REQ-001 |
| T2 pending | Freeze schema and synthetic fixtures | AC-001; reject unavailable fields |
| T3 pending | Implement replace on maturity day | AC-002; deterministic replay and cost checks |
| T4 pending | Implement time-expanded LP ladder | AC-003; same eligible opportunities |
| T5 pending | Compare robust settlement lag and redemption cash scenarios | complexity/cost ablation |
| T6 pending | Evaluate shortfall ES, cost; holiday maturity and pending proceeds | AC-004; gate + uncertainty |
| T7 pending | Stress public Treasury stock not pledged inventory; contract rights differ | AC-005; negative cases |
| T8 BLOCKED | Shadow and independent review | rights and evidence signoff |

Definition of done: reproducible runs, explicit null result, no constraint violations and human approval. No tests executed.

# PROMPT — A03 — Borrower-Initiated Return Batch Timing and Relending
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US and European equity lending.
HYPOTHESIS: Return-event hazard with cutoff-aware relending lowers realized inventory idle hours by 10% without treating unsettled returns as free stock.
MODEL: min_a E[Σ_t (c_i I_idle,t Δt + c_f F_t)] with I_idle,t settled free shares, c_i USD/share/hour, F_t failed relending shares, a approved reservations; a≤settled free shares, eligibility and cutoff constraints.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs
TIME RULE: Predict on received return notice; only settlement confirmation permits new delivery; retain censored outstanding loans.
BASELINE: Fixed expected return lag plus settled-only FIFO
CANDIDATE: Competing-risk return completion survival and time-window assignment
METRICS: idle-share-hours, settlement SLA, net fee, failed deliveries
NEGATIVE CASE: late partial return and cancellation after notice; censored loan still open
GATE: ≥10% fewer idle-share-hours and no incremental failed delivery on matched replay
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

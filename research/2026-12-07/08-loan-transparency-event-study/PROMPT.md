# PROMPT — A08 — Prospective Loan Transparency and Fee Dispersion Study
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US equity securities lending.
HYPOTHESIS: After verified dissemination, matched-security fee dispersion falls at least 10% relative to unaffected controls without lower eligible participation.
MODEL: log(IQRfee_i,t+ε)=α_i+δ_t+β Treat_i×Post_t+γX_i,t; β ≤ log(0.9), IQR fee bps for comparable terms; participation secondary. Require stable pre-trends and common support.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: rule scope, actual dissemination timestamp, fee observations, term, security, volume and eligible participants
TIME RULE: Freeze eligibility and outcome definition before actual event; public dissemination deferred beyond 24-month horizon under verified order; no pre-event results claimed.
BASELINE: Matched pre-event fee-dispersion panel
CANDIDATE: Prospective difference-in-differences with event-time effects
METRICS: dispersion ratio, pre-trend test, coverage, participation
NEGATIVE CASE: placebo date, rule scope revision, no public feed, delayed publication
GATE: BLOCKED empirical until actual release and ≥6 months comparable pre/post history; then ≥10% decline and noninferior participation
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

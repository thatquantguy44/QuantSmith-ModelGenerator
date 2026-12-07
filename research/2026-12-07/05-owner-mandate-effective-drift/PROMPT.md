# PROMPT — A05 — Beneficial-Owner Lending Mandate Effective-Date Drift
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for Global agent securities lending.
HYPOTHESIS: Event-sourced authorization replay catches all seeded grandfathering/expiry violations and reduces manual false flags by 25%.
MODEL: A(l,t)=AND_k r_k(l,version(t),status_l); r_k Boolean signed mandate rule, A authorization; unknown→review, not permit. Existing loans distinguish grandfathered vs immediate prohibition; no automatic recalls.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status
TIME RULE: Evaluate at origination and every effective rule transition using only received signed versions; future effective amendments are not retroactive.
BASELINE: Latest mandate snapshot applied to all loans
CANDIDATE: Bitemporal rules and transition replay
METRICS: seeded violation recall, false flags, rule provenance completeness
NEGATIVE CASE: future-dated restriction with grandfathered legacy loan; ambiguous exception
GATE: 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

# PROMPT — A07 — Standing Settlement Instruction Version-Change Risk Gate
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US / Europe cross-border financing.
HYPOTHESIS: Version comparison and verified-source gating catches 100% of seeded unauthorized instruction changes with 25% fewer benign escalations.
MODEL: risk(x)=Σ_j w_j 1[field_j differs]+w_s 1[signature/version invalid]; approve only if trusted source, effective version, four-eyes approval and independent confirmation; risk is triage only.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status
TIME RULE: Compare authenticated records at release time; no backdating verification; retain old and new versions.
BASELINE: Latest SSI lookup plus manual comparison
CANDIDATE: Bitemporal field diff and approval state machine
METRICS: seeded recall, benign false escalations, review latency
NEGATIVE CASE: stale authenticated instruction, duplicate change, missing second approval
GATE: 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

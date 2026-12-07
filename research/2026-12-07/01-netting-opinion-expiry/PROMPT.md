# PROMPT — A01 — SFT Netting-Opinion Expiry and Exposure Bounds
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US / Canada / cross-border.
HYPOTHESIS: A versioned legal-scope engine detects all seeded unsupported offsets and cuts adjudicated false escalations by 20% versus static netting flags.
MODEL: For scenario s, E_s=Σ_g max(Σ_{i∈g(s)} v_i,0); v_i is signed collateral-adjusted replacement value in USD, g(s) is a counsel-approved netting partition. Report [min_s E_s,max_s E_s]; unknown opinions force singleton treatment; no netting across entities without approval.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id
TIME RULE: Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion.
BASELINE: Static counterparty netting flag
CANDIDATE: Bitemporal scope evaluator with conservative scenario partitions
METRICS: unsupported-offset recall, false escalation rate, exposure bound width
NEGATIVE CASE: expired opinion with future-dated renewal; two affiliates under separate agreements
GATE: 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

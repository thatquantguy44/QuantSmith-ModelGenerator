# PROMPT — A06 — Treasury Cash–Futures Cross-Margin Offset Decay
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US eligible CME–FICC accounts.
HYPOTHESIS: Stress-aware offset monitoring reduces projected peak collateral shortfall by 10% versus fixed offset percentages at equal hedge exposure.
MODEL: ΔIM_s=IMcash_s+IMfut_s−IMjoint_s in USD; choose hedge h to min E[funding(IMjoint)]+λ ES95(shortfall); |DV01cash+h DV01fut|≤ε, approved accounts/limits only.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers
TIME RULE: Only published method and authorized calculator snapshots available at decision; stress before roll, not hindsight parameters.
BASELINE: Static offset haircut and DV01 hedge
CANDIDATE: Scenario offset decay surface and constrained hedge
METRICS: peak shortfall ES, margin prediction error, residual DV01
NEGATIVE CASE: roll into new contract with different duration and offset revoked
GATE: ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

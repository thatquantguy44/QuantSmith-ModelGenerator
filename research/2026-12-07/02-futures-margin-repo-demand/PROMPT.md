# PROMPT — A02 — Treasury Futures Margin Shock to Repo Demand
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US Treasury futures and repo.
HYPOTHESIS: Lag-safe futures-margin proxies improve five-day funding-volume tail forecasts by 10% over repo-only history.
MODEL: Qτ(V_{t+5}|X_t)=aτ+bτ M_t+cτ Z_t; M_t=Σ_k max(0,-q_k ΔF_k m_k), q_k signed futures positions, m_k dollar multiplier, V future repo volume USD. q from last released aggregate; proxy not trader-level VM.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls
TIME RULE: Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions.
BASELINE: Historical repo volume and rate lags
CANDIDATE: Quantile regression using signed margin shock proxies
METRICS: pinball loss, exceedance calibration, alert precision
NEGATIVE CASE: Tuesday position observed only Friday; futures roll must not create cash loss
GATE: ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

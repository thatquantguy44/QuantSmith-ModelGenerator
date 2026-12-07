# PROMPT — B16 — India Small-Cap Mutual Fund Flow Pressure and Exit Costs
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for India domestic equities.
HYPOTHESIS: Flow-to-lagged-holdings pressure improves next-month liquidity-tail pinball loss by 10% vs ADV and volatility.
MODEL: P_i,t=Σ_f Flow_f,t w_i,f,t−1 / max(ADV_i,t−1,ε), in trading days; Flow INR, w lagged portfolio share, ADV INR/day. Estimate Q90(spread/impact|P,X); cap proposed trade ≤5% trailing ADV and actual mandate.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees
TIME RULE: Only published monthly reports and previously available holdings; fund-level missingness not imputed from aggregate as fact.
BASELINE: ADV/volatility-only liquidity risk
CANDIDATE: Flow-weighted pressure quantile panel
METRICS: pinball loss, tail alert recall, realized slippage
NEGATIVE CASE: flow release after month end; dissolved fund; stale holdings
GATE: ≥10% lower pinball loss with matched alert rate; stable across excluded fund families
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

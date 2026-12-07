# PROMPT — B19 — International ETF Holiday Fair-Value Hedge Error
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US-listed funds holding Asia/Europe equities.
HYPOTHESIS: Market-clock-adjusted proxy fair value reduces next-open basket hedge error by 10% versus unadjusted local-close NAV and simple regional beta.
MODEL: FV_t=Σ_i w_i P_i,last FX_i,t exp(β_i r_proxy,t); weights known at t, P local close and FX USD conversion; hedge z minimizes expected squared reopening error plus costs; cap participation and no claim of creation access.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures
TIME RULE: Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature.
BASELINE: Local-close NAV and simple regional beta
CANDIDATE: Market-clock conditional fair-value interval
METRICS: next-open hedge RMSE, interval coverage, net spread cost
NEGATIVE CASE: US holiday/local market open, daylight saving, already fair-valued official NAV
GATE: ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.

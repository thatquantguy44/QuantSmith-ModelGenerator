# WORKFLOW — South African Fiscal Surprise and Inflation-Linked Bond Breakevens
**QMG-20261130-19 | B — Domestic/global quant markets | South Africa nominal and inflation-linked sovereign bonds and ZAR | priority 88/100 | proposed design**

1. **Data:** Check sabudget provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Do first-public budget borrowing and debt-service revisions explain 5-day real-versus-nominal yield changes beyond global rates and inflation releases? Outcome and decision are measured after Budget document posting time is event; do not use Excel revisions uploaded after initial speech as contemporaneous.
3. **Baseline:** Replay Global-rate beta and prior inflation breakeven using only as-of fields and constraints: Match duration and tax treatment; nominal/linker price quotes must both be executable; FX hedge if foreign investor.
4. **Candidate:** Try matched-duration budget event study with liquidity controls; use joint curve and ZAR latent fiscal/inflation decomposition only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (No-go if fiscal coefficient not robust to matched global shocks or net hedge value <=0.) and negative test (Swap budget final annex for initial release; exclude late appendix fields from as-of features.).
6. **Review:** Independent finance and data-rights review examines Subtract thin linker bid/ask, duration hedge cost, tax difference and FX hedge where relevant. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

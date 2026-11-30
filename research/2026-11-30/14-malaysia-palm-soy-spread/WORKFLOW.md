# WORKFLOW — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

1. **Data:** Check palm provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does first-public Malaysian closing-stock surprise forecast 10-day palm minus soybean-oil spread better than production-only surprise? Outcome and decision are measured after MPOB month-end observation released later; capture actual posting time; trade after both markets reopen.
3. **Baseline:** Replay Production-only release surprise using only as-of fields and constraints: Tradable contracts, currency and unit conversions, price-limit and margin constraints.
4. **Candidate:** Try inventory surprise with season and India-import controls; use sparse regime-switching substitution elasticity and constrained hedge only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if incremental OOS spread R2 <=0 or realized benefit after spread/FX cost <=0.) and negative test (Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap.).
6. **Review:** Independent finance and data-rights review examines Normalize palm and soy contracts, then subtract cross-exchange spread, FX, margin and limit moves. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

# WORKFLOW — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

1. **Data:** Check wages provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does contractual-earnings surprise improve 2- to 10-year JGB curve move forecasting beyond Tankan and inflation consensus? Outcome and decision are measured after Japan release timestamp (JST) followed by first available JGB quote; first reported wage vintage only.
3. **Baseline:** Replay Tankan-only JGB duration neutral using only as-of fields and constraints: All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed.
4. **Candidate:** Try local projections by wage surprise and inflation regime; use Bayesian yield-curve decomposition with cross-asset controls only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if out-of-sample beta intervals include zero across most maturities or post-fee gain <=0.) and negative test (Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day.).
6. **Review:** Independent finance and data-rights review examines Subtract JGB futures spread, DV01 slippage, FX hedge carry and release-time fill latency. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

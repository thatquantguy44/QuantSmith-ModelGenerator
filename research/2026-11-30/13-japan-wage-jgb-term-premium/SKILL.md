# Research skill — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

1. State the market decision (adjust Japanese duration risk on dated wage releases) and freeze hypothesis: Does contractual-earnings surprise improve 2- to 10-year JGB curve move forecasting beyond Tankan and inflation consensus?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic Japan wages, nominal JGBs and yen cases including Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day. Validate constraints: All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed.
4. Fit Tankan-only JGB duration neutral on training vintages. Hold out later events and compare local projections by wage surprise and inflation regime; consider Bayesian yield-curve decomposition with cross-asset controls only on demonstrable need.
5. Deduct Subtract JGB futures spread, DV01 slippage, FX hedge carry and release-time fill latency. Apply falsification: Stop if out-of-sample beta intervals include zero across most maturities or post-fee gain <=0.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other Japan wages, nominal JGBs and yen events only after revalidation of clocks and rights.

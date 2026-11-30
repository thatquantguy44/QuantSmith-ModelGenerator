# Research skill — South African Fiscal Surprise and Inflation-Linked Bond Breakevens
**QMG-20261130-19 | B — Domestic/global quant markets | South Africa nominal and inflation-linked sovereign bonds and ZAR | priority 88/100 | proposed design**

1. State the market decision (separate inflation compensation from credit/fiscal premium at budget release) and freeze hypothesis: Do first-public budget borrowing and debt-service revisions explain 5-day real-versus-nominal yield changes beyond global rates and inflation releases?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic South Africa nominal and inflation-linked sovereign bonds and ZAR cases including Swap budget final annex for initial release; exclude late appendix fields from as-of features. Validate constraints: Match duration and tax treatment; nominal/linker price quotes must both be executable; FX hedge if foreign investor.
4. Fit Global-rate beta and prior inflation breakeven on training vintages. Hold out later events and compare matched-duration budget event study with liquidity controls; consider joint curve and ZAR latent fiscal/inflation decomposition only on demonstrable need.
5. Deduct Subtract thin linker bid/ask, duration hedge cost, tax difference and FX hedge where relevant. Apply falsification: No-go if fiscal coefficient not robust to matched global shocks or net hedge value <=0.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other South Africa nominal and inflation-linked sovereign bonds and ZAR events only after revalidation of clocks and rights.

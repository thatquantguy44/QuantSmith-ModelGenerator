# Research skill — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

1. State the market decision (calibrate monthly cross-commodity hedge after official palm-stock release) and freeze hypothesis: Does first-public Malaysian closing-stock surprise forecast 10-day palm minus soybean-oil spread better than production-only surprise?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic Malaysia palm oil, global soybean oil and edible-oil markets cases including Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap. Validate constraints: Tradable contracts, currency and unit conversions, price-limit and margin constraints.
4. Fit Production-only release surprise on training vintages. Hold out later events and compare inventory surprise with season and India-import controls; consider sparse regime-switching substitution elasticity and constrained hedge only on demonstrable need.
5. Deduct Normalize palm and soy contracts, then subtract cross-exchange spread, FX, margin and limit moves. Apply falsification: Stop if incremental OOS spread R2 <=0 or realized benefit after spread/FX cost <=0.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other Malaysia palm oil, global soybean oil and edible-oil markets events only after revalidation of clocks and rights.

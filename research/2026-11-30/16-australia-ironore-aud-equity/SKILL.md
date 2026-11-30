# Research skill — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

1. State the market decision (shift cross-asset hedge when physical exports revise) and freeze hypothesis: Do quantity-based first-release export surprises improve 20-day AUD and mining-equity relative returns beyond global iron-ore price changes?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic Australia iron ore, AUD/USD and Australian listed miners cases including Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit. Validate constraints: Unit and export-revision controls, FX and equity trading hours, market/sector neutrality for equity leg.
4. Fit Iron-ore price-only hedge on training vintages. Hold out later events and compare price/quantity decomposition in matched release windows; consider Bayesian multi-output cross-asset exposure model only on demonstrable need.
5. Deduct Use post-release ASX/AUD quotes; subtract broker spread, FX hedge and stock turnover. Apply falsification: Stop if quantity coefficient CI spans zero or no hedging improvement across three release-year splits.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other Australia iron ore, AUD/USD and Australian listed miners events only after revalidation of clocks and rights.

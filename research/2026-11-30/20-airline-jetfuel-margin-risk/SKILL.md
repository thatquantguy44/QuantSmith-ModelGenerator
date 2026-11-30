# Research skill — Airline Jet-Fuel Exposure and Refinery-Supply Margin Risk
**QMG-20261130-20 | B — Domestic/global quant markets | US airlines, Gulf Coast jet fuel and energy equities | priority 87/100 | proposed design**

1. State the market decision (size airline-versus-refinery equity risk around jet fuel spread shocks) and freeze hypothesis: Do jet-fuel minus crude shocks and pre-filed airline hedge ratios predict next-quarter airline relative earnings revisions better than oil-price beta alone?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US airlines, Gulf Coast jet fuel and energy equities cases including Use updated 10-Q hedge schedule before its filing as sentinel; candidate must abstain when ratio absent. Validate constraints: Avoid invented current hedge book; if disclosure lacks numeric hedge ratio, abstain from security-specific signal.
4. Fit Crude oil beta only on training vintages. Hold out later events and compare hand-audited disclosure plus jet-crude margin sensitivity; consider hierarchical earnings bridge and scenario-constrained pairs risk budget only on demonstrable need.
5. Deduct Deduct issuer equity spread, pair hedge cost, borrow, and holiday/earnings gap risk. Apply falsification: Stop if earnings error fails to beat crude-beta baseline by 5% or net strategy return <=0.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US airlines, Gulf Coast jet fuel and energy equities events only after revalidation of clocks and rights.

# Research skill — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

1. State the market decision (size an intraday cash buffer and sequence funding actions for margin calls) and freeze hypothesis: Can a cash-flow/clearing-call scenario buffer cut buffer cost >=8% versus a fixed peak buffer while preserving 99.5% on-time simulated payments?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US cleared Treasury and agency repo cases including Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer. Validate constraints: Funding lead time, CCP notice rules, authorized credit lines and no negative available cash.
4. Fit Fixed historical-peak buffer on training vintages. Hold out later events and compare scenario linear program using public methodology proxies; consider distributionally robust chance-constrained receding-horizon control only on demonstrable need.
5. Deduct Official risk documents describe mechanism, not anyone's member-specific margin history. Apply falsification: No-go if >0.5% simulated payment lateness or cost saving <8% after stresses.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US cleared Treasury and agency repo events only after revalidation of clocks and rights.

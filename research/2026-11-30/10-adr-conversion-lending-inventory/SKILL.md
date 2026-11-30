# Research skill — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

1. State the market decision (decide whether ADR cancellation/deposit can release useful borrow inventory) and freeze hypothesis: Can a time-safe conversion decision raise executable borrow fill by >=4 pp while keeping settlement fails <= baseline?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US ADRs and home-market underlying shares (Japan, UK examples) cases including Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion. Validate constraints: Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion.
4. Fit Zero conversion; serve ADR borrows from existing ADR inventory on training vintages. Hold out later events and compare cost-and-time threshold with hard calendar filter; consider stochastic network flow with FX and custody failure scenarios only on demonstrable need.
5. Deduct Filed ADR agreements show possible terms, not currently executable conversion capacity. Apply falsification: Stop if fill improvement <4 pp or fails exceed existing ADR lending baseline.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US ADRs and home-market underlying shares (Japan, UK examples) events only after revalidation of clocks and rights.

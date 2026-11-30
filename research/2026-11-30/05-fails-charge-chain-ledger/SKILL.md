# Research skill — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

1. State the market decision (reconcile assessed and recoverable fails charges across settlement legs) and freeze hypothesis: Does a bitemporal leg ledger identify >=10% more valid recoverable charges than a weekly net-fails spreadsheet at <=1% false claim rate?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US Treasury delivery chains cases including Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries. Validate constraints: No double-counting of charges; contract/legal reviewer determines charge applicability and waiver.
4. Fit Weekly net fails by issue and counterparty on training vintages. Hold out later events and compare deterministic event-sourced leg matching with tolerance windows; consider graph-based chain diagnosis and calibrated claim-review queue only on demonstrable need.
5. Deduct TMPG recommendation is not a universal contract obligation; legal terms control. Apply falsification: Stop if incremental valid recovery <10% or unsupported claim rate >1% in blind sample.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US Treasury delivery chains events only after revalidation of clocks and rights.

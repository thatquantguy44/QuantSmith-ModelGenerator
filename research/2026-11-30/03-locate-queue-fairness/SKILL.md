# Research skill — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

1. State the market decision (allocate finite lendable shares among simultaneous eligible locate requests) and freeze hypothesis: Does expiration-aware allocation cut expired capacity by >=15% without worsening the minimum borrower fill ratio by >2 pp versus timestamp FIFO?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US equity stock-loan locates cases including Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation. Validate constraints: One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective.
4. Fit Timestamp FIFO with hard capacity check on training vintages. Hold out later events and compare min-cost flow with calibrated conversion probabilities; consider online constrained bandit with conservative off-policy evaluation only on demonstrable need.
5. Deduct No private lending quotes or client identities in public; all worked examples synthetic. Apply falsification: Stop if expired capacity reduction <15%, a protected group loses >2 pp fill, or duplicate commitment >0.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US equity stock-loan locates events only after revalidation of clocks and rights.

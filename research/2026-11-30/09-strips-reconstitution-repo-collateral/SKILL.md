# Research skill — STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

1. State the market decision (evaluate reconstitution as a collateral availability option) and freeze hypothesis: Does cost-aware strip reconstitution improve collateral-covered funding value >=3 bp versus holding the strip basket, after all fees and settlement latency?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US Treasury stripped principal/coupon securities cases including Remove one coupon leg; candidate must abstain rather than invent a reconstitution. Validate constraints: All required legs and legal eligibility present; transformation and financing both settle before liability deadline.
4. Fit Do nothing; finance each strip independently on training vintages. Hold out later events and compare deterministic conversion cost and eligibility screen; consider integer matching with time-window and stressed execution constraints only on demonstrable need.
5. Deduct Public monthly STRIPS totals do not identify who holds legs or prove transformation capacity. Apply falsification: Stop if verified executable improvement <3 bp or coverage breach occurs in stress.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US Treasury stripped principal/coupon securities events only after revalidation of clocks and rights.

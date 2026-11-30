# Research skill — European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

1. State the market decision (hedge TTF front/next-month spread exposure to observable terminal flow congestion) and freeze hypothesis: Do first-public terminal flow shortfalls predict next-week TTF calendar-spread changes beyond storage and weather baselines?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic EU LNG import terminals and European natural gas cases including Move flow release times one day earlier; leakage sentinel should raise estimated performance then fail audit. Validate constraints: No physical shipment inferred from delayed aggregate dashboard; trade only exchange-open tradable lots with margin limits.
4. Fit Storage-only calendar spread regression on training vintages. Hold out later events and compare regional pipeline/LNG flow residual with storage controls; consider graph state-space supply routing plus robust hedge sizing only on demonstrable need.
5. Deduct Deduct TTF futures bid/ask, margin, roll and cross-border gas transmission limits. Apply falsification: Reject if holdout CVaR not improved or net hedge costs exceed avoided loss.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other EU LNG import terminals and European natural gas events only after revalidation of clocks and rights.

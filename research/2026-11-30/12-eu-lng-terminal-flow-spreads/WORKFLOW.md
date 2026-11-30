# WORKFLOW — European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

1. **Data:** Check gas provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Do first-public terminal flow shortfalls predict next-week TTF calendar-spread changes beyond storage and weather baselines? Outcome and decision are measured after Capture ENTSOG/IEA feed update and corrections; decision after publication, not flow observation timestamp.
3. **Baseline:** Replay Storage-only calendar spread regression using only as-of fields and constraints: No physical shipment inferred from delayed aggregate dashboard; trade only exchange-open tradable lots with margin limits.
4. **Candidate:** Try regional pipeline/LNG flow residual with storage controls; use graph state-space supply routing plus robust hedge sizing only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Reject if holdout CVaR not improved or net hedge costs exceed avoided loss.) and negative test (Move flow release times one day earlier; leakage sentinel should raise estimated performance then fail audit.).
6. **Review:** Independent finance and data-rights review examines Deduct TTF futures bid/ask, margin, roll and cross-border gas transmission limits. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

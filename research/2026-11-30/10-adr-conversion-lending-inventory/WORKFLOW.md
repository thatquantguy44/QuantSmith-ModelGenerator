# WORKFLOW — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

1. **Data:** Check adr provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Can a time-safe conversion decision raise executable borrow fill by >=4 pp while keeping settlement fails <= baseline? Outcome and decision are measured after Read effective dated ADR ratio and agreement before order; decision before local-market/depositary cutoff.
3. **Baseline:** Replay Zero conversion; serve ADR borrows from existing ADR inventory using only as-of fields and constraints: Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion.
4. **Candidate:** Try cost-and-time threshold with hard calendar filter; use stochastic network flow with FX and custody failure scenarios only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if fill improvement <4 pp or fails exceed existing ADR lending baseline.) and negative test (Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion.).
6. **Review:** Independent finance and data-rights review examines Filed ADR agreements show possible terms, not currently executable conversion capacity. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

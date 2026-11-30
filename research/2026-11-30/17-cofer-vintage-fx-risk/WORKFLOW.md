# WORKFLOW — COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

1. **Data:** Check cofer provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does a release-vintage and valuation-adjusted COFER signal improve quarterly currency risk budgeting over latest-vintage momentum, and does the latter fail a strict first-public replay? Outcome and decision are measured after Decision after IMF quarter release, not quarter end; store pre/post-methodology series separately and explicit available_at.
3. **Baseline:** Replay Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator) using only as-of fields and constraints: Aggregate holdings only; country-specific transactions cannot be inferred; max allocation and turnover caps.
4. **Candidate:** Try reconstructed first-release COFER valuation-adjusted flow with abstention; use hierarchical macro regime model, monitored for methodological break only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if no historical first-release archive or after-cost risk reduction <=0; release-vintage integrity itself remains useful.) and negative test (Train on post-2025 backcast and test pre-methodology period; reject false foresight by construction.).
6. **Review:** Independent finance and data-rights review examines Deduct forward carry, rebalance spread and portfolio allocation turnover on quarterly decisions. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

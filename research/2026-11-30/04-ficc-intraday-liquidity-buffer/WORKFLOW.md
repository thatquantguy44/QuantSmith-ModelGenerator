# WORKFLOW — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

1. **Data:** Check ficc provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Can a cash-flow/clearing-call scenario buffer cut buffer cost >=8% versus a fixed peak buffer while preserving 99.5% on-time simulated payments? Outcome and decision are measured after Only notices and price snapshots timestamped before funding decision; test 15-minute horizons by FICC calendar.
3. **Baseline:** Replay Fixed historical-peak buffer using only as-of fields and constraints: Funding lead time, CCP notice rules, authorized credit lines and no negative available cash.
4. **Candidate:** Try scenario linear program using public methodology proxies; use distributionally robust chance-constrained receding-horizon control only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (No-go if >0.5% simulated payment lateness or cost saving <8% after stresses.) and negative test (Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer.).
6. **Review:** Independent finance and data-rights review examines Official risk documents describe mechanism, not anyone's member-specific margin history. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

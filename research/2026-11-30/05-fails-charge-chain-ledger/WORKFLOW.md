# WORKFLOW — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

1. **Data:** Check tmpg provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does a bitemporal leg ledger identify >=10% more valid recoverable charges than a weekly net-fails spreadsheet at <=1% false claim rate? Outcome and decision are measured after Capture fail identification, correction and charge statement timestamps separately; decisions after both ledger evidence and eligibility.
3. **Baseline:** Replay Weekly net fails by issue and counterparty using only as-of fields and constraints: No double-counting of charges; contract/legal reviewer determines charge applicability and waiver.
4. **Candidate:** Try deterministic event-sourced leg matching with tolerance windows; use graph-based chain diagnosis and calibrated claim-review queue only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if incremental valid recovery <10% or unsupported claim rate >1% in blind sample.) and negative test (Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries.).
6. **Review:** Independent finance and data-rights review examines TMPG recommendation is not a universal contract obligation; legal terms control. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.

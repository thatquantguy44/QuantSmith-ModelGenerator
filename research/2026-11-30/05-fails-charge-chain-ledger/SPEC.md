# SPEC — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

## Hypothesis and outcome
Does a bitemporal leg ledger identify >=10% more valid recoverable charges than a weekly net-fails spreadsheet at <=1% false claim rate? The unit of study and decision is US Treasury delivery chains; the proposed action is to reconcile assessed and recoverable fails charges across settlement legs. The null is no improvement over Weekly net fails by issue and counterparty.

## Mathematics (proposed, units must be checked)
$R=\sum_{e\in E}a_e F_e-\sum_{e\in E}p_e F_e-c_{ops};\quad 0\le a_e,p_e\le1$

Variables: E=contractual fail legs; F=contract-specific assessed charge in USD; a=lawfully recoverable fraction; p=payable fraction; c_ops=processing cost. Hard constraints: No double-counting of charges; contract/legal reviewer determines charge applicability and waiver. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-05-1:** Freeze first-public snapshots of TMPG Treasury fails charge trading practice, New York Fed primary dealer financing and fails statistics with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-05-2:** Evaluate the decision using Weekly net fails by issue and counterparty and then deterministic event-sourced leg matching with tolerance windows, with TMPG recommendation is not a universal contract obligation; legal terms control.
- **NFR-05-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: No double-counting of charges; contract/legal reviewer determines charge applicability and waiver.
- **AC-05-1:** Stop if incremental valid recovery <10% or unsupported claim rate >1% in blind sample.
- **AC-05-2:** Pre-register negative test: Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries.

**Required data / decision clock:** Capture fail identification, correction and charge statement timestamps separately; decisions after both ledger evidence and eligibility. Commercial gap: licensed settlement status confirmations. Permissioned gap: approved settlements, contract terms, dispute and charge ledger. **Main risk:** TMPG recommendation is not a universal contract obligation; legal terms control.

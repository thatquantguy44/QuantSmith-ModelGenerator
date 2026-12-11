# SOURCES — Settlement-Aware SFT Principal Accrual Reconstruction
Public source pages checked Dec 11, 2026; exact datasets/rights remain unverified.
## 1. Public/free starting points
- [OFR non-centrally cleared bilateral repo collection](https://www.financialresearch.gov/data/collections/non-centrally-cleared-bilateral-repo-data/) — Reporting documentation and context; transaction-level regulatory collection is not an open microdataset.
- [NY Fed SOFR data](https://www.newyorkfed.org/markets/reference-rates/sofr) — Published aggregate benchmark; not executable individual repo quotes.
## 2. Licensed
Approved historical reference-rate data where required. Verify coverage, historical vintage and redistribution restrictions before use.
## 3. Permissioned private (never publish)
Sanitized settlement and invoice histories; contract accrual basis.
## Required panel
trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice. At daily close use confirmed events and approved terms recorded before close; later correction produces a new version.
Synthetic fixtures are permissible, not evidence of actual results. Document publication/availability and license; if unavailable mark BLOCKED. No independent paper-level literature review; source links are background, not proof of H1.

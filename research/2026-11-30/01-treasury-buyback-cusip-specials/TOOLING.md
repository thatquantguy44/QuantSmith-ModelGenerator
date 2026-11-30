# TOOLING — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US off-the-run Treasury notes and bonds event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for matched difference-in-differences with announcement-time controls; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_treasury_buyback_cusip_specials(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Maturity-matched prior-day GC-minus-special spread can be a spreadsheet/manual rule for few observations; hierarchical event response plus constrained CVaR reservation requires separate proof of value. licensed issue-level repo quotes and issue float and approved CUSIP positions, available borrow and funding limits are unavailable in this public design.

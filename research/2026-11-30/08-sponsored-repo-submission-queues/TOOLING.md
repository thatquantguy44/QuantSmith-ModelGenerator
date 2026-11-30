# TOOLING — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US FICC sponsored Treasury repo event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for deadline-aware earliest-due-date with rejection priority; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_sponsored_repo_submission_queues(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** FIFO submission with fixed buffer can be a spreadsheet/manual rule for few observations; stochastic queue control calibrated to actual replay requires separate proof of value. licensed market execution and clearing times and approved sponsor RTTM submission, reject and settlement logs are unavailable in this public design.

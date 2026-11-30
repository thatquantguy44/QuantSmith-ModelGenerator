# TOOLING — Cyber Incident 8-K Amendments and Equity/Credit Liquidity
**QMG-20261130-11 | B — Domestic/global quant markets | US listed equities and corporate credit | priority 96/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US listed equities and corporate credit event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for structured filing-delta event study with issuer clustering; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_cyber_8k_credit_liquidity(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Sector-matched average five-day reaction from original 8-K can be a spreadsheet/manual rule for few observations; hierarchical text measurement plus constrained credit/equity allocation requires separate proof of value. licensed bond and equity quotes, TRACE historical package and approved risk limits and execution records only if moving beyond public event research are unavailable in this public design.

# TOOLING — COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for Global reserve currencies USD, EUR, JPY, GBP event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for reconstructed first-release COFER valuation-adjusted flow with abstention; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_cofer_vintage_fx_risk(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator) can be a spreadsheet/manual rule for few observations; hierarchical macro regime model, monitored for methodological break requires separate proof of value. licensed FX returns and forward points for implementable hedges and approved strategic portfolio weights, limits and rebalance costs are unavailable in this public design.

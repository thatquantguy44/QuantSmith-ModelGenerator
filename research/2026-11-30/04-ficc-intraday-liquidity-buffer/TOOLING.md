# TOOLING — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US cleared Treasury and agency repo event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for scenario linear program using public methodology proxies; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_ficc_intraday_liquidity_buffer(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Fixed historical-peak buffer can be a spreadsheet/manual rule for few observations; distributionally robust chance-constrained receding-horizon control requires separate proof of value. licensed intraday rate/price and clearing methodology parameters and approved clearing notices, positions, account cash and credit line terms are unavailable in this public design.

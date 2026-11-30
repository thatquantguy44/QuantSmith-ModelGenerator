# TOOLING — Airline Jet-Fuel Exposure and Refinery-Supply Margin Risk
**QMG-20261130-20 | B — Domestic/global quant markets | US airlines, Gulf Coast jet fuel and energy equities | priority 87/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US airlines, Gulf Coast jet fuel and energy equities event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for hand-audited disclosure plus jet-crude margin sensitivity; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_airline_jetfuel_margin_risk(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Crude oil beta only can be a spreadsheet/manual rule for few observations; hierarchical earnings bridge and scenario-constrained pairs risk budget requires separate proof of value. licensed airline pricing/earnings forecasts and energy-equity quotes and approved portfolio risk budgets and execution cost evidence are unavailable in this public design.

# TOOLING — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for Japan wages, nominal JGBs and yen event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for local projections by wage surprise and inflation regime; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_japan_wage_jgb_term_premium(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Tankan-only JGB duration neutral can be a spreadsheet/manual rule for few observations; Bayesian yield-curve decomposition with cross-asset controls requires separate proof of value. licensed JGB futures/yield ticks and pre-release economist forecasts and approved duration limits and execution history if implemented are unavailable in this public design.

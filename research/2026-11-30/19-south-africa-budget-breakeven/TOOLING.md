# TOOLING — South African Fiscal Surprise and Inflation-Linked Bond Breakevens
**QMG-20261130-19 | B — Domestic/global quant markets | South Africa nominal and inflation-linked sovereign bonds and ZAR | priority 88/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for South Africa nominal and inflation-linked sovereign bonds and ZAR event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for matched-duration budget event study with liquidity controls; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_south_africa_budget_breakeven(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Global-rate beta and prior inflation breakeven can be a spreadsheet/manual rule for few observations; joint curve and ZAR latent fiscal/inflation decomposition requires separate proof of value. licensed nominal/linker bid-ask and FX hedge rates and approved duration/FX risk limits and executed quotes are unavailable in this public design.

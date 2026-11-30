# TOOLING — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US Fannie Mae agency MBS pools event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for pool-level factor surprise model plus deterministic coverage calculator; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_mbs_factor_margin_shock(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Prior-month factor with fixed prepayment rate can be a spreadsheet/manual rule for few observations; hierarchical prepayment state model and robust liquidity buffer requires separate proof of value. licensed pool price/quotes and prepayment factors and approved repo outstanding balances, margins and top-up procedures are unavailable in this public design.

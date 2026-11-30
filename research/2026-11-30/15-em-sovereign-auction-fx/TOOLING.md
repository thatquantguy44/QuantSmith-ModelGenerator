# TOOLING — Emerging-Market Sovereign Auction Tail and Currency Forward Stress
**QMG-20261130-15 | B — Domestic/global quant markets | South Africa and Indonesia local sovereign bonds and FX forwards | priority 92/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for South Africa and Indonesia local sovereign bonds and FX forwards event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for country-hierarchical auction-tail local projection; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_em_sovereign_auction_fx(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Global USD plus local-rate beta can be a spreadsheet/manual rule for few observations; cross-country causal shock decomposition and risk-limited FX hedge requires separate proof of value. licensed local auction histories, pre-auction yields, FX forwards and issuance calendar and approved country risk limits and hedge trades are unavailable in this public design.

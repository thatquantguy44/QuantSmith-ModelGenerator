# TOOLING — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

**Proposed Python packages:** Python 3.11 target; `pandas`/`polars` for US listed equities and institutional beneficial owners event tables, `pyarrow` for versioned Parquet (local protected store only), `numpy` for unit-checked arrays, `scipy`/`statsmodels` for Bayesian uncertainty bands with an abstain/escalate state; `cvxpy` only if the stated constraints require optimization. All package versions and solver licenses: **BLOCKED; no lockfile or package audit created**.

**Adapters and contracts:** `fetch_proxy_agenda_recall_uncertainty(as_of, license_context) -> RawRecord[]` with IDs, unit, `observed_at`, `published_at`, `available_at`, checksum and terms; `build_snapshot(raw, decision_time) -> AsOfTable` must exclude future fields; `score(asof, mode=baseline|candidate) -> Proposal`; `evaluate(proposals, realized, costs) -> EvidenceLedger`. No adapter, CLI or API exists yet.

**Alternatives:** Always recall for owner-designated agenda categories can be a spreadsheet/manual rule for few observations; robust partially observed stopping problem requires separate proof of value. licensed proxy calendar and loan-fee histories and permissioned owner voting instructions, actual loan/recall histories are unavailable in this public design.

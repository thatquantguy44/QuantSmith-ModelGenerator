# 07 — Repo benchmark same-day revision reconciliation

Category: A — Securities finance | Geography: US floating repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for initial/revised benchmark timestamps, contract fixing policy, principal and accrual days normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, stdlib decimal for exact financial arithmetic; Hypothesis for property testing. pytest for revision after cutoff; contract first-fixing-only; duplicate revision event. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.

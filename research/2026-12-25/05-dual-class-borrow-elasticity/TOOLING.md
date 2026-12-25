# 05 — Dual-class equity relative borrow scarcity

Category: A — Securities finance | Geography: US equity lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for historical share classes, rights, prices, lending fees and short interest vintages normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, statsmodels/scikit-learn for baseline and candidate; Hypothesis for negative fixtures. pytest for nonfungible classes; issuer conversion announced after decision. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.

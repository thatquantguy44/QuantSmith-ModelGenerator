# RUNTIME — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.mbs_factor_margin_shock` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.mbs_factor_margin_shock` for pool-level factor surprise model plus deterministic coverage calculator; `qmg.eval.market` for Top-up forecast MAE USD, simulated shortfalls and excess cash, false alarms; `qmg.review.gates` for abstention. Shared CLI contract would read `config/mbs-factor-margin-shock.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 06 --config config/mbs-factor-margin-shock.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible fannie history, `available_at` violation, Factor revision vintage and publication time; no price or agreement term after next-day decision. and Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.

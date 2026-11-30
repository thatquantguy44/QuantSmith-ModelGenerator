# RUNTIME — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.proxy_agenda_recall_uncertainty` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.proxy_agenda_recall_uncertainty` for Bayesian uncertainty bands with an abstain/escalate state; `qmg.eval.market` for Material-vote coverage, foregone fee bp, late recall rate, mandate violations; `qmg.review.gates` for abstention. Shared CLI contract would read `config/proxy-agenda-recall-uncertainty.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 02 --config config/proxy-agenda-recall-uncertainty.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible proxy history, `available_at` violation, Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints. and Withhold late-filed agendas in replay; synthetic record-date shift must remove apparent predictive power. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.

# SPEC — A10 — Counterparty Credit-Line Capacity Allocation under Loan Demand
Status: proposed; Global institutional securities lending.
## Decision and falsification
High-fee transactions can consume scarce approved credit capacity and crowd out better risk-adjusted opportunities. H1: A credit-line shadow-price allocation increases realized net fee contribution by 5% at fixed approved exposure limits. H0: candidate fails the preregistered gate against credible baseline. ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate
## Model
max_x Σ_i (f_i−c_i)x_i; x_i eligible USD notional, f_i,c_i annualized margin/cost; Σ_i a_ci x_i≤L_c for approved stressed credit consumption a_ci; inventory caps and contractual minimums; no limit relaxation.
## Contract
loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome. At request arrival only approved current limits and observed quote; include rejects, cancellations and future-demand uncertainty. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including line reduced before quote expiry, concurrent requests, no eligible capacity.
REQ-02 implement baseline Highest net fee per security then hard credit cap; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Constrained LP/MILP with dual credit shadow prices; AC-03 evaluate net contribution USD, credit usage, fill rate, opportunity regret against gate ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document One approved counterparty cohort; capacity bounded by limits/stock; include capital, lost fills and relationship costs. and sensitivity to Marginal exposure not always additive; conservative approved approximation then exact check..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $150k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $125k, assumed from $250m eligible annualized equivalent notional × 5 bps net contribution. Gross 24-month benefit $187.5k; net ROI +25.0% = (benefit−cost)/cost. At 50% benefit realization ROI -37.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $100.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Marginal exposure not always additive; conservative approved approximation then exact check.

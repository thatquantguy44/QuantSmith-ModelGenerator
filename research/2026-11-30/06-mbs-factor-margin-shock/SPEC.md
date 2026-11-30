# SPEC — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

## Hypothesis and outcome
Does a first-release factor model lower next-day coverage shortfalls >=10% versus prior-month roll-forward with no larger cash buffer? The unit of study and decision is US Fannie Mae agency MBS pools; the proposed action is to precompute expected margin and principal-cash needs when factor files publish. The null is no improvement over Prior-month factor with fixed prepayment rate.

## Mathematics (proposed, units must be checked)
$V_{it}=P_{it}F_{it}N_i;\quad B_t=\sum_i\max\{0,L_i-(1-h_i)V_{it}\}$

Variables: P=clean price; F=as-known pool factor; N=original face; L=repo loan principal; h=approved haircut; B=top-up need in USD. Hard constraints: Factor revision vintage and publication time; no price or agreement term after next-day decision. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-06-1:** Freeze first-public snapshots of Fannie Mae MBS disclosures, Fannie Mae single-family MBS disclosure glossary with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-06-2:** Evaluate the decision using Prior-month factor with fixed prepayment rate and then pool-level factor surprise model plus deterministic coverage calculator, with Published factor is public; repo balances and eligible pool agreements are private.
- **NFR-06-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Factor revision vintage and publication time; no price or agreement term after next-day decision.
- **AC-06-1:** Stop if fewer than 10% simulated shortfalls prevented or buffer rises relative to baseline.
- **AC-06-2:** Pre-register negative test: Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions.

**Required data / decision clock:** Receive MBS factor file, record file-level time; decide only after release and before repo margin call cutoff. Commercial gap: licensed pool price/quotes and prepayment factors. Permissioned gap: approved repo outstanding balances, margins and top-up procedures. **Main risk:** Published factor is public; repo balances and eligible pool agreements are private.

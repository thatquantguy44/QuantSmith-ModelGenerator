# SOURCES — A09 — DvP Settlement Gridlock Cycle Feasibility
## 1. Public/free starting points
- [Garratt et al., Auction-based liquidity saving mechanisms (2025)](https://www.bis.org/publications/working-paper-1318-auction-based-liquidity-saving-mechanisms) — Payment-system liquidity-saving mechanism research; DvP securities experiment here is separate. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Garratt, Lu and Tian, How Banks Create Gridlock to Save Liquidity (2023)](https://www.bankofcanada.ca/2023/05/staff-working-paper-2023-26/) — Payment-gridlock empirical work; no implication that arbitrary securities settlement cycles can be netted. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Required data: obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission. Public context is not proof of complete granular data. At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them.
## 2. Licensed
Licensed settlement platform rule/reference data; verify cost, history, entitlement and redistribution before access.
## 3. Permissioned
Approved obligation and liquidity event replay; only approved private environment, never publish raw records.
## Evidence
Claim ledger includes link, release date, as-of timestamp, available_at, version, source class and limitations. Paper links where present are background/comparators, not confirmation of proposed H1. No dataset ingested. Payment-system research cannot establish legal DvP batch support; no unilateral netting.

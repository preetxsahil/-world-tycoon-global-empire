# World Tycoon: Global Empire — Improvement Tracker

Repo connected Dec 12, 2026. Game builds live in the Muse Space; this repo is the record book.

## Standing rules
- 65 industries preserved exactly; no duplicates, no decorative systems.
- Design/theme frozen unless Sahil says otherwise.
- No in-game test panels; features ship working.
- One-time Build, no levels. Setup Checklist only while SETTING UP.
- Every payment through Proper Pay. Payroll notifications suppressed (reports/Pay Centre only).
- Public link serves old version; re-share only on Sahil word.

## Built (through Dec 11, 2026)
- Master Plan queue complete: Compliance, Bank Engine, Proper Pay, HQ 3.0, departments, supplier/warehouse chain, Phases 2-14.
- India Documentation and Stamp Paper with company identity.
- Real Estate Owned/Buy/Build, Put All on Rent, owner-pays utilities, documents on customer profiles.
- Building limits 5-1,500 and employee limits 25-15,000 by stage (grandfathered).
- Weekly pay and weekly receive; monthly P&L totals unchanged.
- 2D office building Phase 1 (5 stages). All-industry extension awaits Sahil approval.

## Phase 1 audit — Dec 12, 2026 (issues #4-#8 fixed in game, phone check pending)
- Hidden cash drain fixed: director/audit fees no longer charge a company with no open business/HQ/IPO; converted to home currency (Canada $937/mo, was $57,000); now in ledger, monthly report and news.
- Location defaults to home country: Canada Ontario/Toronto; India Maharashtra/Mumbai or chosen home state. No Ludhiana default.
- Starting capital rebalanced: Canada Normal $198,902 opens 32/65 industries in cash; Easy 37/65; Hard 17/65 (was 0). Empire-scale refinery/seaport/railway/power labelled later-game.
- Test-funds button/handler/grant removed.
- Starting capital, setup ranges and required-funds shown only in home currency at contract scale.
- Root causes: raw reference-unit fees charged ungated after settlement; Punjab/Ludhiana location globals; range displays understated 4.4x-68x; rupee presentation for non-India games.
- Verification: local headless checks passed; platform capture failed, so phone verification still pending.

## Roadmap (one approved phase at a time)
1. Phase 2: financial reconciliation of remaining post-settlement monthly systems
2. Phase 10: save integrity
3. Phase 4: supply chain
4. Phase 3: per-industry operations
5. Phase 5: employees
6. Phase 7: global economy
7. Phase 8: AI competitors
8. Phase 6: HQ
9. Phase 9: UI
10. Phase 11: full test pass

## Open / verify on phone
- Dec 11 builds locally checked; live phone verification pending.
- 2D buildings for other industries: decision pending.
- Known gaps: supplier toggle desync, restaurant roles template, valuation bases not unified.

## Log
- 2026-12-12: Repo connected and verified; tracker created; profile bio/pin/topics done; Phase 1 audit fixes built and logged.

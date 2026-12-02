# Design notes: Cash application 0.2.0

Source for 0.2.0: the cash application automation's own documentation and code (CLAUDE.md, BUILD_TRACKER.md, the security audit, the migrations and script headers in `colonylabs/scribe-accounting/cash-application-automation`, read Dec 2, 2026). We copied structure and rules only. We copied no customer data.

Stage 3 has no Scribe Optimize recordings behind it yet. Each assumption below needs a check before the pilot.

| # | Assumption | Where it came from | How to check | Status |
|---|---|---|---|---|
| 1 | `apply_results` has 14 columns in the order in `references/automation.md` | `sheets_sync.py` and the apply script | Read the tab's header row | To check |
| 2 | `review_queue` has 12 columns in that order | `sheets_sync.py` | Read the tab's header row | To check |
| 3 | `Normalized Payments` and `Raw Chase` are out of date | CLAUDE.md (decision of Jul 1, 2026) | Ask the Controller | From docs |
| 4 | `no_remit_tolerance` takes a gap of $50 or less | `PHASE3_WIRE_FEE_MAX` and the prose. The method table says $0.50 | Ask the Controller | Conflict in docs |
| 5 | The automation pays Stripe only. It does not match deposits in Rillet | CLAUDE.md purpose section | Ask the Controller | From docs |
| 6 | Map Payer refuses resellers and parent payers (SHI, Liquid PC, Compugen, LiveNation) | `NEVER_MAP_PAYERS` in `slack_bot.py` | Ask the Controller. The list changes | From code |
| 7 | Apply blocks an unmapped payer and a gap over $50 | `slack_bot.py` with `--enforce-amount-cap` | Ask the Controller | From code |
| 8 | Skip is blocked on a lockbox total | CLAUDE.md | Ask the Controller | From docs |
| 9 | Lockbox OCR reads about half of the checks cleanly | CLAUDE.md | Count dispositions for 2 weeks | From docs |
| 10 | Short-pays that are not tax become action items: chase in 2 business days, then escalate to the CSM | Controller's rule of Nov 17, 2026 in CLAUDE.md | Ask the Controller | From docs |
| 11 | Users can read the Sheet and `#ar_cash_app` with their own login | Not known | Check access in setup | To check |
| 12 | `row_uid` lookups by date and amount find one deposit, except splits (`-2`) | CLAUDE.md | Check 10 recent deposits | To check |

## What the skill does not use
- The SQLite database. It lives only on the Controller's computer. Opening it through the automation's own code can change it.
- Any script. Even `--dry-run` modes write local files, the Sheet or Slack.
- `payer_map.csv`, `processed/` and lockbox CSVs. They hold customer data.

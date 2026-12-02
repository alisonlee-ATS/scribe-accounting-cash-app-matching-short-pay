# Handoff: Cash application 0.2.0

## The outcome
Match every customer deposit to the right invoice, fast and without errors. Zero unresolved credits at the end of each day.

## What changed in 0.2.0
The skill now reads the cash application automation (owner: Joe Sum, Controller). The automation pays safe matches in Stripe each morning. It posts the rest to `#ar_cash_app`. The skill reads the automation's Google Sheet and its Slack tiles. It never runs the automation and never clicks its buttons.

- **Stage 1, match the deposit:** finds the deposit in `apply_results` or `review_queue`. It sorts the deposit by status and method. A deposit that the automation paid in Stripe still needs a person to click Match in Rillet.
- **Stage 2, tax short-pay:** also starts from a lockbox check that reads `tax_mismatch`.
- **Stage 3, review lane (new, live):** drafts Map Payer values for unknown payers. Checks suggested matches. Checks lockbox checks by disposition. A person clicks every button in `#ar_cash_app`.
- **Stage 4, overpayments:** coming.
- **Playbook:** adds the automation's controls. They are an identity score of 85, never amount only, never map a reseller or parent payer, a 60-day stale warning and no Skip on a lockbox total. The $50 fee cap agrees with the automation.
- **New reference:** `references/automation.md`. It lists the Sheet tabs and columns, the match methods, the statuses, the review lane and the lockbox dispositions.

## Who uses it
| Person | Starts at |
|---|---|
| The person who works `#ar_cash_app` each morning | Stage 3 |
| The Accounting team in Rillet | Stage 1 |
| The Controller | Any stage, for exceptions and month-end |

## Install
- **Claude Cowork:** add the plugin zip from `dist/`. Type `/start`.
- **Claude in the browser:** upload `dist/cash-application.zip` in Settings → Capabilities → Skills. Say "get started".
- In setup, give the link to the automation's Google Sheet. The Controller shares it with view access.

## First run (5 minutes)
Type `/start`. Then say "practice". Deposit D in the practice case shows stage 3.

## Before the pilot
1. The Controller and the sponsor sign off on stage 3. It was built from the automation's documentation, not from recordings (`design-notes.md`).
2. Give each user view access to the automation's Sheet and read access to `#ar_cash_app`.
3. Test the confirmed send with the real Slack connector. This item comes from 0.1.0.
4. Read the header rows of the Sheet's tabs once, to confirm the column names in `references/automation.md`.

## Open items
| Item | Owner |
|---|---|
| Skill owner | `[CUSTOMER TO PROVIDE]` |
| A credit memo example from Finance | Finance |
| The review channel for the draft memo | Accounting lead |
| The Stripe to Rillet credit note sync rate | Accounting lead |
| Plan A: the automation writes to Rillet (the dual-ledger router) | Controller |
| Reseller and parent payer list: confirm it may stay in the playbook by name | Controller |

## Note to the automation's owner (Joe Sum)
The skill reads your Sheet and your `#ar_cash_app` tiles. It changes nothing in your repo, your Sheet or your bot. We found these gaps in the documentation. None blocks the pilot.
1. **No per-deposit view.** No tab or script gives one deposit's whole story in one row. A read-only `deposit_status` tab (bank credit, status, method, confidence, invoice, reason) would make stage 1 faster. Type: non-AI automation, medium effort, your call.
2. **Tolerance wording.** The match-method table in CLAUDE.md says `no_remit_tolerance` takes a gap of $0.50 or less. The prose and `PHASE3_WIRE_FEE_MAX` say $50. The skill uses $50. Please confirm.
3. **Run time.** CLAUDE.md says 7 AM. `run_daily.sh` and BUILD_TRACKER #9 say 9 AM CT.
4. **Sheet variable.** The docs say `GOOGLE_SHEET_ID`. The code reads `SPREADSHEET_ID`.
5. **Plan A trigger.** The skill switches to Plan A when the dual-ledger router (#11) writes to Rillet. Tell the skill owner when that happens.
6. **Access.** The daily operator needs view access to the Sheet for the skill to read it.

## KPIs the run log tracks
Runs by stage, override rate (target 15% or less), and inputs that were often missing.

## First reflect pass
Dec 23, 2026 (3 weeks after this version).

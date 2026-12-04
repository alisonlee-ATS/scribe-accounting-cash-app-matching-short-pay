# The cash application automation (how the skill reads it)

Owner: Joe Sum, Controller. Only the owner changes the automation. This file describes its structure. It holds no customer data. Source: the automation's own documentation, read Dec 2, 2026, and its run scripts, read Dec 3, 2026.

## What it does
Every business day at 9:00 AM the automation runs on the owner's computer (`run_daily.sh` says CT; not confirmed). A deposit is in the Sheet only after the run that covers its bank date. The steps are:
1. Read the Chase bank file (BAI2) for the prior business day.
2. Read remittance emails and check deposits.
3. Match each customer credit to an open Stripe invoice.
4. Pay the Stripe invoice out of band for safe matches only (Tier 1).
5. Write the results to the automation's Google Sheet.
6. Post a summary and review tiles to `#ar_cash_app` in Slack.

It pays invoices in **Stripe**. It does not match deposits in **Rillet**. A deposit that the automation applied in Stripe still needs a person to click Match in Rillet. Adding Rillet to the automation is on the owner's backlog (the dual-ledger router). When it goes live, the playbook can switch to Plan A.

The skill runs one thing of the automation: its daily run, in stage 0, at the automation's home, after the user says yes (see "The daily run" below). It runs no other script. The skill itself never writes to Stripe, Rillet, the Sheet or the Slack bot. It reads the Sheet, the Slack tiles and the run logs, and it drafts. A person clicks every button.

## The Sheet: tabs to read
Ask the user for the Sheet link in setup. Never guess it.

| Tab | Use it for | Columns |
|---|---|---|
| `Reconciliation` | One row per applied bank deposit: the customer and the invoice or invoices. Read it first. Row 1 holds the title and, in F1, `Updated YYYY-MM-DD HH:MM`. Row 2 holds the headers. The last row holds the totals. | `Bank Date`, `Amount`, `Stripe Customer`, `Invoice(s)`, `Invoice Amounts`, `Applied Date` |
| `apply_results` | The method and the amount check for a deposit | `row_uid`, `invoice_id`, `status`, `reason`, `match_amount`, `match_method`, `applied_date`, `bank_date`, `invoice_ref`, `skip_amount_check`, `applied_timestamp`, `stripe_invoice_number`, `customer_name`, `customer_id` |
| `review_queue` | Why a deposit waits for a person | `run_date`, `display_payer`, `invoice_refs`, `chase_date`, `chase_amount`, `chase_payer`, `remittance_amounts`, `stripe_total`, `match_method`, `match_confidence`, `notes`, `row_uid` |
| `Run Report` | One block per daily run: APPLIED, SUGGESTED, NO MATCH | `Status`, `Date`, `Amount`, `Chase Payer`, `Stripe Customer`, `Invoice Refs`, `Method`, `Notes`, `approve_flag` |
| `payer_map` | Which bank payer name belongs to which Stripe customer | `chase_payer_name`, `stripe_customer_name`, `stripe_customer_id` |

Do not use `Normalized Payments` or `Raw Chase`. They are out of date. Do not type in `approve_flag`. The person types APPROVE or REJECT there.

## Find a deposit in the Sheet
- First read how far the automation has got: the Updated stamp in F1 of `Reconciliation` and the newest Bank Date on the tab. A deposit dated after that has not been processed yet. It is not "no match".
- Look it up on `Reconciliation` by Bank Date and Amount. A deposit for several invoices is one row: `Stripe Customer` reads "N invoices", `Invoice(s)` reads `REF (Customer) | REF (Customer)`, and `Invoice Amounts` reads `$X | $Y` in the same order. Add the amounts and compare the total with the deposit. The tab lists applied deposits only.
- Then read `apply_results` for the method, the reason and `skip_amount_check`. Some rows were written in a 7-column layout by a backfill: column E reads `paid` and column F starts with `chase_`. Those rows hold no amount or method; use `Reconciliation`.
- `skip_amount_check` is TRUE on every leg of a lockbox or split deposit, because each leg is less than the deposit. On its own it does not mean a gap. A gap shows in the reason ("Amount check skipped: invoice=…, paid=…") or when `match_amount` differs from the invoice amount.
- `row_uid` reads `YYYY-MM-DD|amount|bank description`. Find the deposit by its bank date and its amount as a number. `1250.0` and `1250.00` are the same amount.
- A split deposit has more than one row. The second row's `row_uid` ends in `-2`. Add the `match_amount` of every row and compare the total with the deposit.
- A lockbox deposit is one total for many checks. Its `row_uid` holds the lockbox description, not a payer.
- No row on `Reconciliation` for a date the run has covered: read `review_queue` and `Run Report` to explain it. If neither does, say so and stop (Plan B).
- Two or more rows that could be the deposit, and they are not one split: this is a conflict. Show the rows and stop. The person chooses.

## Status values (`apply_results.status`)
| Status | What it means | What the skill does |
|---|---|---|
| `SUCCESS` | The automation paid the Stripe invoice. | Use `invoice_id` and `stripe_invoice_number` to propose the Rillet invoice. The person still clicks Match in Rillet. If the reason reads "Amount check skipped", the owner applied it by hand over a difference (SKILL.md, stage 1, step 2). |
| `already_applied` | The Stripe invoice was paid before this run. | Same as SUCCESS. Say it was paid earlier. |
| `SKIP` with a person's reason ("Skipped via Slack by ...") | A person decided it is not a customer payment, a duplicate, or handled elsewhere. | Show the reason. Do not propose an invoice. |
| `SKIP` with a guard reason ("Amount mismatch", "Invoice status...", "Invoice ref mismatch") | A safety check stopped the apply. The deposit is still unresolved. | Leave it for a person. Show the guard reason word for word. |
| `ERROR` | The apply failed. | Leave it for a person. Show the reason. Suggest they tell the owner. |
| `BLOCKED` | A person tried Apply in Slack before the payer was mapped. | Go to stage 3a (unknown payer). |

## Match methods
Tier 1 methods apply by themselves. Tier 2 methods wait for a person in `#ar_cash_app`.

| Method | Tier | What it means | What the person does |
|---|---|---|---|
| `stripe_amount` | 1 | The remittance named the invoice and the payer passed the identity check. | Nothing in Stripe. Match in Rillet. |
| `no_remit_exact` | 1 | Known payer, one open invoice at the exact amount, or the invoice number was in the wire. The owner's manual apply files also use this method, with a reason "Amount check skipped", for gaps he approved by hand (for example a Paymode deduction). | Nothing in Stripe. Match in Rillet. For an owner-approved gap, see the playbook. |
| `no_remit_tolerance` | 1 | Known payer, one open invoice, a wire fee gap of $50 or less. | Nothing in Stripe. Match in Rillet with the fee values. |
| `stripe_amount_unverified` | 2 | The invoice number was found, but the payer failed the identity check. | Check the payer. Map the payer first if it is new. |
| `remittance_amount` | 2 | Amount only. No invoice number. | Find proof of the payer. Amount alone is never enough. |
| `ambiguous_amount` | 2 | Several bank credits compete for one remittance. | Pick the credit with evidence, or leave it. |
| `no_remit_ambiguous` | 2 | Two or more open invoices at the exact amount. | Find the invoice with evidence. Never guess. |
| `no_remit_ambiguous_tolerance` | 2 | Two or more open invoices within the fee gap. | Same as above. |
| `unmatched` | none | No match. Shows as a No Match tile. | Stage 3a. |
| `manual_lockbox`, `manual_slack_apply`, `manual_out_of_band`, `slack_skip` | manual | A person did it by hand. | Read only. |

## The review lane in `#ar_cash_app`
Slack shows the channel as `#cash_application`. `[CUSTOMER TO PROVIDE: the channel's real name]`. The skill reads this channel. It never posts there and never clicks a button.
- **No Match tile:** buttons Map Payer and Skip.
- **Suggested for Review tile:** buttons Apply and Skip. Only the top 10 by amount show as tiles. The rest are in `review_queue`.
- **Map Payer** opens a form: the bank payer name and the Stripe customer. The bot refuses resellers and parent payers. It refuses a customer ID that does not exist.
- **Apply** pays the suggested Stripe invoice. The bot blocks Apply when the payer has no mapping. It also blocks a gap over $50.
- **Skip reasons:** vendor refund, handled outside the system, duplicate or test, internal transfer, other. A vendor refund needs an invoice or PO reference.
- **Lockbox:** one parent message per lockbox deposit, one thread reply per check, each with an Apply button and a form for the invoice ID. The bot blocks Skip on a lockbox total.

## Lockbox dispositions
| Disposition | What it means | Skill |
|---|---|---|
| `clean` | OCR read the check and the invoice number. The form is filled in. | Check the filled-in values against the check. |
| `split` | One check pays several invoices. | Check each invoice amount. The total must equal the check. |
| `tax_mismatch` | The check equals the invoice before tax. | Hand to stage 2. |
| `ambiguous` | More than one invoice fits. | Show the candidates. A person picks. |
| `ocr_suspect` | OCR may be wrong. | Ask the person to read the check image. |
| `no_ref` | No invoice number on the check. | Look for the payer and an open invoice at the exact amount. Mark it amount only. |
| `unresolved` | No candidate. | Leave it for a person. |

## The daily run (stage 0)
Source: `run_daily.sh`, `run_daily.py`, `slack_bot.py` and CLAUDE.md in the automation's repository, read Dec 3, 2026. No recording shows a run being started. The owner checks this section before the pilot.

### The home
The automation runs in one place: its own folder on the owner's computer. The owner's setup on that computer names the folder (`~/skill-memory/daily-run.md`; see `references/daily-run-setup.md`). The folder holds the code, the keys (`.env`), the database (`db/ar.sqlite`), the bank files (`drop/`) and the run logs (`logs/`). The database is the only record of which credits are already applied. It exists only at the home. A second copy of the code has no such record. A run from a copy would see every credit since the start date as new.

### Read-only commands (the only ones stage 0 uses to look)
Run them from the automation's folder. When your shell is open in another folder and the user has said you may look, run each one as `cd "<folder>" && <command>`.

| Command | What it tells you |
|---|---|
| `cat ~/skill-memory/daily-run.md` | The owner's setup: the automation's folder, the scheduled time, whether the skill may start runs, and who may start one. "No such file" means no setup on this computer. It is the only file outside the automation's folder that stage 0 reads. |
| `pwd`, `uname -s`, `date` | Where you are and what time it is at the home |
| `ls -la` | Whether `run_daily.sh`, `run_daily.py`, `.env`, `db`, `drop` and `logs` are there. Look at the names only. |
| `ls -la db` | Whether `ar.sqlite` is there |
| `ls -lt logs` | The run logs, newest first. One file per run: `run_daily_YYYYMMDD_HHMMSS.log` |
| `ls -lt drop` | The bank files, newest first, with the time each was saved |
| `ls -l payer_map.csv` | When the payer map last changed |
| `pgrep -fl "[r]un_daily[.]"` | A line of output means a run is going now. Type it exactly like this. The brackets keep the check from finding itself or a wait you started. |
| `until ! pgrep -f "[r]un_daily[.]" >/dev/null; do sleep 20; done` | Waits until no run is going. It reads only. Use it in the background after you start a run, then read the log. |
| `tail -n 60 logs/<log>`, `grep -n "<words>" logs/<log>` | What a run did |
| `grep -l "<bank file name>" logs/*.log` | Which runs read a bank file |

Nothing else. No command that opens `.env`, the database, a bank file or `lockbox_pii/`. No command that writes. No command that searches the disk for the automation (`find`, `mdfind`, `locate`). The owner's setup saves one record outside the automation's folder; that is its own step, not a look (`references/daily-run-setup.md`).

### Starting a run
One command: `./run_daily.sh`, from the automation's folder, with no arguments. From another folder: `cd "<folder>" && ./run_daily.sh`. It is the command the schedule runs. It keeps the computer awake, writes a new log in `logs/`, and ends a run that goes on for more than 2 hours. Start it in the background. Then follow the log to its end, with `tail` about once a minute or with the wait above. Nothing in it stops two runs from overlapping, so stage 0 checks first.

### What a run does, and what the log shows
| Log line starts with | Plain words | Changes |
|---|---|---|
| `=== AR Daily Run` | The run started | A new log file |
| `=== Step 0: validate_np.py --strict` | Checks the network and the Sheet's guard columns | Nothing |
| `=== Step 1: Locate Chase file` and `Step 1b` | Reads the bank file | The database |
| `=== Step 2a`, `2b` | Reads remittance emails and check notices | Local files |
| `=== Step 2c`, `2d` | Maps new payers it is sure of (score 85 or more) | `payer_map.csv`, the Sheet's `payer_map` tab |
| `=== Step 3`, `3b` | Matches credits to open Stripe invoices | Local files |
| `=== Step 4a`, `4b` | **Pays the safe matches in Stripe** (Tier 1 only; a wire fee gap of $50 at most) | Stripe, the database, `apply_results` |
| `=== Step 5`, `Step 6` | Updates the Sheet and the Run Report | The Sheet |
| `=== Step 7`, `7b` | Rebuilds the reports and checks that every credit is accounted for | Local files |
| `Slack notification sent.` | Posts the summary and the tiles | `#ar_cash_app` |
| `Run completed successfully.` or `Run completed WITH ERRORS: [...]` | The end | |

Lines to read in a finished log:
- The apply step's block `--- Summary ---`: one line per status (`SUCCESS: n`, `SKIP: n`, `already_applied: n`) and `Total amount applied: $...`. This is what the run paid.
- The block `AR CASH APPLICATION RUN`: `APPLIED`, `SUGGESTED` and `NO MATCH` with a count and an amount. These count every open credit since the start date, not only today's.
- `No to_apply.csv produced — nothing to auto-apply.`: the run paid nothing.
- `is not newer than last ingested ... already processed, nothing new to match.`: the bank file brought nothing new. Not a failure.
- Any line with `WARN`, `ERROR`, `STALE BAI2` or `AR NOT reconciled`. Show each word for word.
- `Step 2d: Sync payer_map CSV → Sheets failed (exit 1)` is in every log today. The owner knows about it and it does not stop the run. Mention it once as known.

### Stops, and who clears them
| The log or the channel says | What happened | Who clears it | Does another run help? |
|---|---|---|---|
| `Step 0 aborted: network unreachable` or `could not reach Google Sheets` | The computer was offline, often just after waking. Nothing was applied. | Nobody, once it is online | Yes. You cannot see whether it is online now, so say that. If it is still offline, the run stops at the same step and pays nothing. |
| `Step 0 aborted: NP invariant violations detected` | The Sheet's guard columns hold typed values. | The owner (`validate_np.py`, then `--fix`) | No, not until the owner fixes it |
| `Step 0 aborted: validate_np.py failed to run` or a `Traceback` | The check itself broke. | The owner | No |
| `No Chase file found in drop/ folder` | No bank file. The run read emails and matched nothing. | The user downloads the file from JPMorgan Access into `drop/` | Yes, after the file is there |
| `STALE BAI2: newest day-group ... is older than the expected prior business day` | The download missed a day (or a bank holiday). | The user downloads it again | Yes, after a fresh file |
| `Gmail remittance parse failed` | The email sign-in expired. The run went on without new emails. | The owner signs in again | No |
| `Stripe apply failed`, or a key error | The apply step broke. | The owner | No |
| `Matching failed`, `Step 3 produced no fresh matches` | Matching broke. Nothing was applied. | The owner | No |
| The log stops with no `Run completed` line and no run is going | The computer slept or the run was ended. | Nobody | Yes |
| A run has been going for more than 2 hours | It is stuck. The wrapper ends it by itself. | The owner | Not while it is going |

### Why there is no preview
`run_daily.py --dry-run` makes no fresh matches, so it cannot show what a run would pay. It still writes a Run Report block to the Sheet. The owner uses it after a key change. Stage 0 never runs it.

### Re-run Matching (the button, for everyone who is not at the home)
Each daily summary in `#ar_cash_app` has a Re-run Matching button. A click starts the automation's run on the home computer, without the email step. The bot posts "Re-run matching started by" and the person's name. Then it posts "Re-run complete" with the result, "Re-run finished with warnings", "Re-run failed", or "Re-run timed out (>15 min)". The button works only while the bot is running on the home computer. If nothing is posted within a minute of the click, it is not; tell the person who starts runs. The skill never clicks it.

### Commands stage 0 never runs
| Command | Why |
|---|---|
| `python3 run_daily.py` with any flag | `--dry-run` writes to the Sheet and shows no preview. `--notify-only` posts to Slack again. `--skip-apply`, `--skip-gmail` and `--skip-sheets` are the owner's tools. |
| `apply_out_of_band_v4.py`, `apply_oob.py` | The owner's manual apply. Run by hand it pays an invoice over any gap. Only the daily run and the Slack buttons carry the $50 limit. |
| `approve.py` | Approves Suggested matches. It pays without the $50 limit. `--all` asks a person to type yes, and has no way around that on purpose. |
| `validate_np.py --fix` | Rewrites the Sheet's guard columns. The owner's. |
| `suggest_payer_map.py --approve-medium`, `mark_applied.py`, `post_wire_fee_je.py`, `lockbox_slack.py`, every `fix_`, `backfill_` and `writeback_` script | Each writes to the payer map, the database, Rillet, Slack or the Sheet. |
| `cleanup.sh`, `setup_wake_schedule.sh`, `kill`, `git`, `sudo` | They move files, change the schedule or the computer, or change the code. |

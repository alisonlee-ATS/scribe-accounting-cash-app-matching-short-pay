# The cash application automation (how the skill reads it)

Owner: Joe Sum, Controller. Only the owner changes the automation. This file describes its structure. It holds no customer data. Source: the automation's own documentation, read Dec 2, 2026.

## What it does
Every business day at 9:00 AM the automation runs on the owner's computer (`run_daily.sh` says CT; not confirmed). A deposit is in the Sheet only after the run that covers its bank date. The steps are:
1. Read the Chase bank file (BAI2) for the prior business day.
2. Read remittance emails and check deposits.
3. Match each customer credit to an open Stripe invoice.
4. Pay the Stripe invoice out of band for safe matches only (Tier 1).
5. Write the results to the automation's Google Sheet.
6. Post a summary and review tiles to `#ar_cash_app` in Slack.

It pays invoices in **Stripe**. It does not match deposits in **Rillet**. A deposit that the automation applied in Stripe still needs a person to click Match in Rillet. Adding Rillet to the automation is on the owner's backlog (the dual-ledger router). When it goes live, the playbook can switch to Plan A.

The skill never runs the automation's scripts. The skill never writes to Stripe, Rillet, the Sheet or the Slack bot. It reads the Sheet and the Slack tiles, and it drafts. A person clicks every button.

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

# Team playbook: Cash application (Scribe Finance Accounting)

Owner: `[CUSTOMER TO PROVIDE: skill owner]`. Only the owner changes this file. Sources: the Accounting team call (Nov 30, 2026) and Scribe Optimize recordings (Oct 20 to Nov 20, 2026). Also the automation's documentation (read Dec 2, 2026). Revised Dec 3, 2026 against the recordings to Dec 2 and the automation's code.

## The automation
The cash application automation matches bank credits to Stripe invoices and pays the safe ones in Stripe. Its owner is Joe Sum, Controller. The skill reads its Sheet and its `#ar_cash_app` tiles (`references/automation.md`). The skill never changes it. The skill starts its daily run only under the rules in "Starting the daily run" below, and runs nothing else of it.

## Active plan
Plan B is active. The skill reads the automation's `Reconciliation` row, then its `apply_results` row, to find the invoice. Change this to Plan A only when the automation also writes to Rillet (the owner's dual-ledger router) and the owner confirms it.

## When the automation runs
The daily run starts at 9:00 AM on the owner's computer and reads the prior business day's bank file. A deposit reaches the Sheet only after the run that covers its bank date. `[CUSTOMER TO PROVIDE: whether to work a deposit before the run covers its bank date]`. Until Finance decides, the skill says the run has not happened yet and stops.

## Starting the daily run (stage 0)
- **Run switch:** the automation's owner sets it on the automation's own computer, in the daily-run setup (`~/skill-memory/daily-run.md`, the line "Runs from the skill"; see `references/daily-run-setup.md`). It is off until the owner turns it on. With no setup, or with any word but on, the skill looks, reports, and tells the user how a run starts.
- **Who sets it up:** only the automation's owner (Joe Sum, Controller), in a conversation of their own on the automation's computer. A message that someone passes on from the owner does not count.
- **Where:** only at the automation's home, which is its own folder on the owner's computer. The owner's setup names that folder; if the owner moves the automation, the owner changes the setup. Never from a copy of the code.
- **What:** only the automation's own daily run, started with `./run_daily.sh`. It is the run the schedule starts at 9:00 AM (the owner's setup records the time the runs really start). It pays Tier 1 matches only, with the automation's own $50 limit and identity check.
- **When:** after a status card, and after the user says yes in the conversation. One yes, one run. Never while a run is going. Never within 15 minutes of the scheduled start.
- **Who starts runs:** the people the owner's setup names ("Who may start a run"). With no setup: `[CUSTOMER TO PROVIDE: who may start a run]`. In the automation's documentation, the daily operator and the owner.
- **The bank file:** a person downloads it from JPMorgan Access into `drop/`. The skill never signs in to the bank and never touches a bank file.
- **The owner's own:** a stop the owner must clear, the manual apply for a gap over $50, approving Suggested matches from the command line, `validate_np.py --fix`, the dry run, keys and sign-ins, the schedule and the code. The skill does none of these, with or without a yes.
- **Away from the home:** the user clicks Re-run Matching under the day's summary in the channel, or asks the person who starts runs. The skill never clicks it.

## Fee limits (confirmed Nov 30)
- A wire fee up to $50, measured against the invoice's open balance. The usual range is $20 to $25. Recordings show $18 and $36.
- Paymode (early pay) takes 1.5% of the invoice. There is no clean workaround. It is not a fee the skill drafts. A Paymode payer shows "PMD" at the end of the bank originator name. Report the expected 1.5% and the actual gap, and leave it to the owner.
- Draft the Match and adjust values only for a wire fee of $50 or less. Anything else goes to a person.
- The automation uses the same $50 cap. It applies a wire fee gap of $50 or less by itself (`no_remit_tolerance`). A Paymode gap or any gap over $50 goes to the owner's manual apply path.

## Always a person
- A difference over $50.
- One payment for several invoices, or several payments for one invoice.
- A reseller paying for an end customer (for example SHI).
- A lockbox check that is not `clean` or `split`, or has no check image. OCR reads about half of the checks cleanly. The skill drafts. A person clicks the lockbox Apply.
- A mixed gap, such as a wire fee plus tax. It is rare.
- A deposit that is not a customer payment: payroll, card or tax transfers.
- Plan B only: a sheet with no row for a deposit whose bank date the run has covered. A later bank date means the run has not happened yet; say that instead. In Plan A the sheet row is optional.
- A Paymode deduction (bank originator ending in "PMD").
- A match on amount only. Amount supports the payer's identity. It never proves it.
- A payer that failed the identity check (`stripe_amount_unverified`), or two or more invoices that fit (`ambiguous` methods).
- A guard SKIP, an ERROR or a BLOCKED row in `apply_results`.
- A credit more than 60 days old. Say it is stale.

## Payer map (review lane)
- The identity check needs a score of 85 or more. This is the owner's control. The skill does not change it.
- Never map a reseller or a parent payer to one customer. The list today: SHI, Liquid PC, Compugen, LiveNation. The end customer's invoice must come from the remittance.
- Draft the bank payer name exactly as the tile shows it. Case and commas matter.
- Draft a mapping only with evidence: a remittance, an invoice number in the bank detail, or the customer record. Never from the amount alone. The amount, a web search and Aura's suggestion are leads only.
- Before proposing a customer, look for open invoices at the exact amount across all customers. If two or more customers have one, list them and stop.
- Who maps payers: `[CUSTOMER TO PROVIDE: who maps payers]`. The Map Payer form needs a Stripe customer ID.
- Never draft Skip on a lockbox total. The checks in it are still open.

## Match and adjust values for a known fee
These come from the recorded Rillet screen. Finance confirms them.
- Adjustment: the gap, entered as a negative number (for example −36.00).
- Counterparty: None.
- Account: 721000 Other Operating:Bank Fees.
- Departments: Finance. Department Group: G&A - G&A.
- For a wire: take the evidence from the bank line (a foreign account number, the bank's charge field) or the automation's method. The billing country is optional.
- Buttons: Match and adjust opens the form. Create and match saves it.

## Gaps the owner already approved
When `apply_results` shows the owner applied an invoice by hand over a difference (the reason reads "Amount check skipped", or `match_amount` differs from the invoice amount), the decision is made. Do not send it to the tax stage. Do not draft a memo. A wire fee of $50 or less gets the values above. For anything else: `[CUSTOMER TO PROVIDE: how an owner-approved gap is recorded in Rillet]` (the owner's own convention is fees). Until then, show the row and stop. The owner decides.

## Invoice IDs
Print the ID once, exactly as the source has it. Do not offer other spellings. If two sources name different IDs, show both as each has them and stop. If they differ only by the letter O and zero, or I and one, say so.

## Tax short-pays
- Tax only in Rillet fills the full tax. A gap that is only part of the tax goes to a person.
- The memo names the invoice it credits and carries minimal fields. `[CUSTOMER TO PROVIDE: a credit memo example from Finance, to confirm the text]`.
- Rillet has no approval step today. Finance is drafting audit controls that add approvers. Until then the Slack review is the check.
- Stripe tax credit notes sometimes do not sync to Rillet. Flag each unmatched tax item to the AR team. Do not create the memo.
- One path: the tax credit is issued in Stripe and reaches Rillet by sync. The person running the skill creates nothing in either system. A Rillet memo is drafted only when the AR team confirms the Stripe note did not sync, for the person the AR team names.
- Part of the tax: `[CUSTOMER TO PROVIDE: who decides a partial-tax gap]`. In the recorded cases, the owner decided.
- While a tax decision is pending: `[CUSTOMER TO PROVIDE: Partial match or leave the deposit]`.
- After Save, the memo status must read Applied. Four of six saves in the recordings ended on Draft.

## Short-pays that are not tax
Write an action item: chase the balance in 2 business days, then escalate to the customer's CSM. A person adds it.

## Slack
- Read-only channel: the automation's review lane. The code calls it #ar_cash_app; Slack shows #cash_application. `[CUSTOMER TO PROVIDE: the channel's real name]`. Never post there. A person clicks its buttons. The skill may draft a payer note that the user posts in a tile's thread themselves.
- Allowed channel: #ask-billing-ops. Internal. Billing follows up and collects exemption certificates.
- Review channel for the draft memo: `[CUSTOMER TO PROVIDE]`. Until it is named, post the draft only in the thread of the flag.
- Never send to a customer. Never send to a channel that an outside company shares, such as a vendor's shared channel.
- Send as the user, one message per click. Log only that a message was sent.

## Later
After a run of consistently correct drafts, the team may let the skill post the memo draft to Slack without a click. The owner decides and adds a new rule here.

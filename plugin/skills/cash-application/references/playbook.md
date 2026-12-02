# Team playbook: Cash application (Scribe Finance Accounting)

Owner: `[CUSTOMER TO PROVIDE: skill owner]`. Only the owner changes this file. Sources: the Accounting team call (Nov 30, 2026) and Scribe Optimize recordings (Oct 20 to Nov 20, 2026). Also the automation's documentation (read Dec 2, 2026).

## The automation
The cash application automation matches bank credits to Stripe invoices and pays the safe ones in Stripe. Its owner is Joe Sum, Controller. The skill reads its Sheet and its `#ar_cash_app` tiles (`references/automation.md`). The skill never runs it and never changes it.

## Active plan
Plan B is active. The skill reads the automation's `apply_results` and `review_queue` rows to find the invoice. Change this to Plan A only when the automation also writes to Rillet (the owner's dual-ledger router) and the owner confirms it.

## Fee limits (confirmed Nov 30)
- A wire or bank fee up to $50. The usual range is $20 to $25. Recordings show $18 and $36.
- Paymode (early pay) takes 1.5% of the invoice. There is no clean workaround.
- Draft the Match and adjust values only for these. Anything else goes to a person.
- The automation uses the same $50 cap. It applies a wire fee gap of $50 or less by itself (`no_remit_tolerance`). A Paymode gap or any gap over $50 goes to the owner's manual apply path.

## Always a person
- A difference over $50.
- One payment for several invoices, or several payments for one invoice.
- A reseller paying for an end customer (for example SHI).
- A lockbox check that is not `clean` or `split`, or has no check image. OCR reads about half of the checks cleanly. The skill drafts. A person clicks the lockbox Apply.
- A mixed gap, such as a wire fee plus tax. It is rare.
- A deposit that is not a customer payment: payroll, card or tax transfers.
- Plan B only: a sheet with no row for the deposit. In Plan A the sheet row is optional.
- A match on amount only. Amount supports the payer's identity. It never proves it.
- A payer that failed the identity check (`stripe_amount_unverified`), or two or more invoices that fit (`ambiguous` methods).
- A guard SKIP, an ERROR or a BLOCKED row in `apply_results`.
- A credit more than 60 days old. Say it is stale.

## Payer map (review lane)
- The identity check needs a score of 85 or more. This is the owner's control. The skill does not change it.
- Never map a reseller or a parent payer to one customer. The list today: SHI, Liquid PC, Compugen, LiveNation. The end customer's invoice must come from the remittance.
- Draft the bank payer name exactly as the tile shows it. Case and commas matter.
- Draft a mapping only with evidence: a remittance, an invoice number in the bank detail, or the customer record. Never from the amount alone.
- Never draft Skip on a lockbox total. The checks in it are still open.

## Match and adjust values for a known fee
These come from the recorded Rillet screen. Finance confirms them.
- Amount: the gap.
- Bank-fee account: 721000 Other Operating.
- Department: Finance. Group: G&A.
- For a wire: check the customer's billing country and show it.

## Invoice IDs
Stripe and Rillet spell some IDs differently. Check the letter O and zero, and I and one. Show both spellings.

## Tax short-pays
- Tax only in Rillet fills the full tax. A gap that is only part of the tax goes to a person.
- The memo names the invoice it credits and carries minimal fields. `[CUSTOMER TO PROVIDE: a credit memo example from Finance, to confirm the text]`.
- Rillet has no approval step today. Finance is drafting audit controls that add approvers. Until then the Slack review is the check.
- Stripe tax credit notes sometimes do not sync to Rillet. Flag each unmatched tax item to the AR team. Do not create the memo.
- After Save, the memo status must read Applied. Four of six saves in the recordings ended on Draft.

## Short-pays that are not tax
Write an action item: chase the balance in 2 business days, then escalate to the customer's CSM. A person adds it.

## Slack
- Read-only channel: #ar_cash_app (the automation's review lane). Never post there. A person clicks its buttons.
- Allowed channel: #ask-billing-ops. Internal. Billing follows up and collects exemption certificates.
- Review channel for the draft memo: `[CUSTOMER TO PROVIDE]`. Until it is named, post the draft only in the thread of the flag.
- Never send to a customer. Never send to a channel that an outside company shares, such as a vendor's shared channel.
- Send as the user, one message per click. Log only that a message was sent.

## Later
After a run of consistently correct drafts, the team may let the skill post the memo draft to Slack without a click. The owner decides and adds a new rule here.

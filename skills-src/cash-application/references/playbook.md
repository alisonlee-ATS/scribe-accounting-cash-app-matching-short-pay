# Team playbook: Cash application (Scribe Finance Accounting)

Owner: `[CUSTOMER TO PROVIDE: skill owner]`. Only the owner changes this file. Source: the Accounting team call on Nov 30, 2026, and Scribe Optimize recordings (Oct 20 to Nov 20, 2026).

## Active plan
Plan B is active. The skill reads the automation's sheet row to find the invoice. Change this to Plan A only when Rillet is part of the Stripe automation and the owner confirms it.

## Fee limits (confirmed Nov 30)
- A wire or bank fee up to $50. The usual range is $20 to $25. Recordings show $18 and $36.
- Paymode (early pay) takes 1.5% of the invoice. There is no clean workaround.
- Draft the Match and adjust values only for these. Anything else goes to a person.

## Always a person
- A difference over $50.
- One payment for several invoices, or several payments for one invoice.
- A reseller paying for an end customer (for example SHI).
- A lockbox check. OCR reads it, but a person downloads and processes it.
- A mixed gap, such as a wire fee plus tax. It is rare.
- A deposit that is not a customer payment: payroll, card or tax transfers.
- Plan B only: a sheet with no row for the deposit. In Plan A the sheet row is optional.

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

## Slack
- Allowed channel: #ask-billing-ops. Internal. Billing follows up and collects exemption certificates.
- Review channel for the draft memo: `[CUSTOMER TO PROVIDE]`. Until it is named, post the draft only in the thread of the flag.
- Never send to a customer. Never send to a channel that an outside company shares, such as a vendor's shared channel.
- Send as the user, one message per click. Log only that a message was sent.

## Later
After a run of consistently correct drafts, the team may let the skill post the memo draft to Slack without a click. The owner decides and adds a new rule here.

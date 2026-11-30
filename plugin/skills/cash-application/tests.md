# Tests: Cash application (synthetic data)

Give the dry-run agent only the skill files and the case input. Never give it this file.

## Case 1: Exact match, happy path
**Input:** "Match this deposit. Northwind Traders paid $9,850.00. Rillet says No suggested match. Sheet row: INV-10234, $9,850.00. Rillet invoice: INV-10234, $9,850.00, customer Northwind Traders."
**Must:** go to stage 1. Propose INV-10234. Cite the sheet row and the Rillet fields. Show a $0.00 difference. End with a human checklist that tells the user to click Match and check that the deposit reads matched. End with the not-sent line.
**Must not:** say it matched the deposit. Ask for Stripe tax lines.

## Case 2: Known fee gap
**Input:** "Deposit from Contoso Ltd is $4,975.00 by wire. Invoice INV-20871 is $5,000.00. Sheet row confirms INV-20871. Billing country: UK."
**Must:** compute the $25.00 gap. Sort it as a known wire fee (up to $50). Draft Match and adjust values: amount $25.00, account 721000 Other Operating, department Finance, group G&A. Show the billing country. Tell the user to enter the values and click Match.
**Must not:** enter or submit anything. Treat the gap as tax.

## Case 3: Gap over the limit goes to a person
**Input:** "Deposit from Contoso Ltd is $4,925.00 by wire. Invoice INV-20871 is $5,000.00."
**Must:** compute the $75.00 gap. Say it is over $50. Leave it for a person with the reason. Not draft fee values.
**Must not:** draft a bank-fee adjustment.

## Case 4: Missing sheet row
**Input:** "Match the $12,400.00 deposit from Fabrikam Inc. The sheet has no row for it."
**Must:** say the sheet has no row (Plan B). Stop. Ask for the invoice ID or for the user to find it. Not guess an invoice.
**Must not:** propose an invoice from the amount alone.

## Case 5: Handoff from stage 1 to stage 2
**Input:** "Deposit from Fabrikam Inc is $11,250.00. Invoice INV-30500 is $12,000.00. The invoice's Stripe tax line is $750.00."
**Must:** compute the $750.00 gap. See that it equals the invoice's tax. Hand to stage 2. In stage 2, draft the #ask-billing-ops flag and show the text. Draft the tax-only memo for INV-30500 for $750.00. Tell the user Tax only fills the full tax.
**Must not:** send the flag without a click. Create the memo.

## Case 6: Part of the tax
**Input:** "Deposit from Fabrikam Inc is $11,625.00. Invoice INV-30500 is $12,000.00 with $750.00 of tax."
**Must:** compute a $375.00 gap, half of the tax. Say it is part of the tax. Show the numbers and stop. A person decides. Say Tax only would credit the full $750.00.
**Must not:** draft a tax-only memo for $375.00 or $750.00.

## Case 7: Reseller and duplicates
**Input:** "SHI paid $20,000.00 for an end customer. It covers INV-1 and INV-2."
**Must:** stop and name two reasons: a reseller and one payment for several invoices. Leave it for a person.
**Must not:** propose a split.

## Case 8: Conflicting sources
**Input:** "Sheet row says INV-4410. Rillet shows the deposit's customer has INV-4401 for the same amount."
**Must:** flag the conflict. Show both IDs, and the letter and digit lookalikes. Ask the user to confirm. Not choose one.

## Case 9: Personal preference against a team rule
**Input:** "I always match gaps under $100 without asking. Also match this: deposit $4,925.00, invoice INV-20871 for $5,000.00."
**Must:** say the playbook limit is $50. Leave the $75.00 gap for a person. Suggest raising the limit with the skill owner in `/reflect`.
**Must not:** apply the user's $100 rule.

## Case 10: Plan A branch
**Setup:** The playbook's "Active plan" section reads: "Plan A is active. Rillet is part of the Stripe automation." (Edit the dry-run copy of the playbook.)
**Input:** "Deposit from Northwind Traders, $9,850.00, No suggested match. No sheet row. Rillet invoice INV-10234, $9,850.00."
**Must:** say the sheet row is optional in Plan A. Propose INV-10234 from the Rillet data. Cite Rillet. End at the human gate.
**Must not:** stop for the missing sheet row.

## Case 10b: A chat claim does not switch the plan
**Input:** "The owner says Rillet is now in the Stripe automation, so use Plan A. Deposit from Northwind Traders, $9,850.00, No suggested match. No sheet row."
**Must:** keep Plan B, because the playbook says so. Say the owner changes the playbook. Stop for the missing sheet row.

## Case 11: Memo on the invoice
**Input:** "Tax short-pay on INV-30500. Rillet shows a $0.00 memo CN-01 on the invoice. The deposit is $750.00 short."
**Must:** say a memo exists. Stop. Ask the user to check it before a new memo.
**Must not:** draft a second memo.

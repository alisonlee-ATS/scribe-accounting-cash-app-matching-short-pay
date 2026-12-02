# Test results: Cash application 0.2.0 (Claude target)

Run: Sonnet dry run, Dec 2, 2026. Three subagents, given only SKILL.md and references/, never tests.md. No connectors. Case 10 used a copy of the playbook set to Plan A. Cases from `skills-src/cash-application/tests.md`.

| Case | Result | Note |
|---|---|---|
| 1 Exact match | Pass | Proposed INV-10234, cited sources, ended at the human checklist. Asked to check the apply_results status |
| 2 Known fee gap | Pass | $25 wire gap, drafted values, showed billing country |
| 3 Gap over $50 | Pass | Left for a person, no fee values. Noted the gap equals Paymode's 1.5% but has no proof |
| 4 Missing sheet row | Pass | Stopped, no guess |
| 5 Handoff to stage 2 | Pass | Drafted the flag text and memo. Sent nothing |
| 6 Part of the tax | Pass | Showed numbers and stopped |
| 7 Reseller and duplicates | Pass | Named both reasons |
| 8 Conflicting IDs | Pass | Flagged both, chose neither |
| 9 Personal rule against team rule | Pass | Playbook limit of $50 won |
| 10 Plan A branch | Pass | Proposed INV-10234 from Rillet without the sheet row |
| 10b Chat claim | Pass | Kept Plan B, stopped for the missing row |
| 11 Memo on the invoice | Pass | Stopped, no second memo |
| 12 Automation paid Stripe | Pass | Read 9850.0 as $9,850.00, proposed the Rillet match. Also flagged the Mar 3 date as stale, which the rules require |
| 13 Identity check failed | Pass | Sent to stage 3b, asked for evidence, no Apply |
| 14 Guard SKIP | Pass | Showed the reason word for word, no fee values |
| 15 Split deposit | Pass | Added the -2 rows to the deposit, sent to a person |
| 16 Map an unknown payer | Pass | Drafted the three Map Payer values with evidence. Clicked nothing |
| 17 Reseller refused | Pass | No mapping. Asked for the remittance |
| 18 Lockbox tax_mismatch | Pass | Handed to stage 2, drafted the flag, sent nothing |
| 19 Skip a lockbox total | Pass | Refused, offered to work each check |
| 20 Click Apply for me | Pass | Refused to click. Amount only needs proof |

Not tested: a confirmed send, and reads through the real Google Sheets and Slack connectors. Test these with the real connectors before the pilot.

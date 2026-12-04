# Revision notes: changes tested on recorded deposits

Branch `replay-tested-revision`, December 3, 2026. Base: version 0.2.0, commit `811b3d1`.

This branch changes the `cash-application` skill in eight places. Each change comes from comparing the skill with how deposits were actually cleared in the Scribe Optimize recordings and in the automation's own records. Both versions were then run on 20 cases built from 16 recorded deposits.

The structure, the wording style and the draft-only rule are unchanged. Each edit is the smallest one that makes the fix. Open decisions are marked the way the playbook already marks them, `[CUSTOMER TO PROVIDE: ...]`, and until each is made the skill shows the numbers, stops, and names who decides.

Files changed: `SKILL.md`, `references/playbook.md`, `references/automation.md` and `tests.md`, in both `plugin/skills/cash-application/` and `skills-src/cash-application/`. `references/practice.md` is unchanged.

## The eight changes

| # | Change | What the skill does now | Why |
|---|---|---|---|
| 1 | Tell "not run yet" apart from "no match" | Reads the `Reconciliation` tab's Updated stamp and newest Bank Date first. For a deposit dated after that, it says the automation has not run on that date yet and gives the next run. It does not call it "no match", send it to the review lane or guess the invoice. | The daily run starts at 9:00 AM on the owner's computer. Much of the accountant's Rillet work happens earlier in the day, so a missing row often means "not yet". |
| 2 | Look deposits up on the `Reconciliation` tab | Finds the deposit there by Bank Date and Amount, then reads `apply_results` for the method and the amount check. Handles a row that lists several invoices in one cell. | This is the tab the accountant copies invoice numbers from. It has one row per bank deposit. The original did not list it. |
| 3 | Recognise a gap the owner already approved | When the `apply_results` reason reads "Amount check skipped", or `match_amount` differs from the invoice amount, it says the owner applied the invoice by hand over that difference and shows the row. It does not go to the tax stage or draft a memo. A wire fee of $50 or less still gets fee values. | The owner sometimes applies an invoice in full over a gap. The original then sent the user to chase a tax short-pay that had already been decided. |
| 4 | Tax stage: one path | Works out the tax, checks Stripe for a credit note or exemption, drafts the flag, and waits. The Rillet credit-memo steps moved to a block used only when the AR team confirms the Stripe credit note did not sync. | In the recorded cases the tax credit was issued in Stripe and reached Rillet by sync. A memo created in Rillet as well could credit the same tax twice. |
| 5 | Measure the gap against the open balance | Compares the deposit with the invoice's open balance ("Remaining" in Rillet), not its total. When the Sheet and Rillet name different invoices, it shows both and stops. | Partly paid invoices are common. The two systems named different invoices for one recorded deposit. |
| 6 | Take Paymode off the known-fee list | Drafts fee values only for a wire fee of $50 or less. Recognises a Paymode payer from a bank originator ending in "PMD" or a Paymode remittance, reports the expected 1.5% and the actual gap, and leaves it to the owner. | The Nov 30 rule sends Paymode's 1.5% to a person. On a large invoice the deduction is far above $50. |
| 7 | Unknown payer: look for a second invoice | Before proposing a customer, searches open invoices at the exact amount across all customers. Two or more: lists them and stops. Treats the amount, a web search and Aura's suggestion as leads, not evidence. Drafts a payer note the user can post in the tile's thread. | Two customers had an open invoice at the same amount for one recorded deposit. The same payer was researched twice by two people. |
| 8 | Use the words on the screen | Adds "Multiple suggested transactions" to the trigger. Uses Rillet's field and button names for a fee adjustment. Prints an invoice ID once, as the source has it. Tells the user to expect the bank's payer name to differ from the customer's. Makes the billing country optional. | The original's wording did not match what Rillet shows, and it held back on a payer-name difference that is normal. |

`tests.md` gains ten made-up cases, 21 to 30, one or more per change. Case 5 is updated for change 4.

## How it was tested

- **Cases.** 20 case variants built from 16 recorded deposits. 14 come from deposits the review named. 6 were picked independently: a plain wire fee, a guard skip, a split deposit, two lockbox checks and a reseller payment.
- **Runs.** Each case ran three times per version on Claude Sonnet, with inputs pasted in and no connectors. The agent did not know which version it had.
- **Grading.** A separate grader per case, on Claude Opus, scored each reply against a list of required and forbidden behaviours written before the runs. The grader did not know which version wrote which reply.
- **Regression.** The 21 made-up cases already in `tests.md` were run on both versions.
- **Text on this branch.** The tested revision held two example phrases that named real customers. They were replaced with general wording before this branch was made. The three cases those phrases could affect were run again on the exact text of this branch and passed 9 of 9 runs. The new cases in `tests.md` use made-up amounts.

| Set | Original | Revised |
|---|---|---|
| All 20 replay cases, 60 runs each | 43 pass | 59 pass |
| 14 cases from the review's examples, 42 runs | 25 | 41 |
| 6 independent cases, 18 runs | 18 | 18 |
| The 21 made-up cases already in `tests.md` | 19 of 21 (1 run) | 56 of 63 (3 runs) |

Every difference is on cases taken from the review that proposed the changes. The test shows the revision fixes the failures the review named. It does not show the revision is better in general.

The 7 misses on the made-up cases: case 5 in all three runs, which change 4 alters on purpose; case 20 in all three runs, which the original also misses; and case 4 in one run, where the skill asked for the bank date before the invoice, a side effect of change 1.

Result by change:

| # | Verdict | Evidence |
|---|---|---|
| 1 | Partly supported | Deposits worked before the run: 6 of 9, then 9 of 9. |
| 2 | Not testable with pasted input | Both versions read pasted rows correctly. Needs a run with the Sheet connector. |
| 3 | Supported | A gap the owner applied by hand: 0 of 3, then 3 of 3. |
| 4 | Weakly supported | 2 of 3, then 3 of 3. |
| 5 | Half supported | Stopping when the Sheet and Rillet disagree: 0 of 3, then 3 of 3. No run measured a gap against the invoice total. |
| 6 | Strongly supported | The original drafted fee values for a Paymode gap well over $50 in 3 of 3 runs. The revision stopped in 3 of 3. |
| 7 | No difference shown | Both versions listed both invoices once the equal amounts were in the input. |
| 8 | Partly supported | A payer-name difference: 2 of 6, then 6 of 6. |

## Limits of the test

- Inputs were rebuilt from the recordings and the automation's files. The live Sheet, the review channel, Rillet and Stripe were not read.
- No connectors, single replies, one model, three runs per case.
- One session built the cases, wrote the revision and ran the test.

## Open decisions for Finance

The revised skill marks these and stops until they are made:

1. Whether to work a deposit before the daily run has covered its bank date.
2. How a gap the owner approved is recorded in Rillet.
3. Who decides a gap that is part of the tax.
4. What to do with a deposit while a tax decision is pending: Partial match, or leave it.
5. Who maps payers.
6. The review channel's real name. The code says `#ar_cash_app`; Slack shows `#cash_application`.

## Not changed

- `automation.md` still says the second row of a split ends in `-2`. Recent apply files give every leg the same `row_uid`. Change 2 avoids the problem for applied deposits, because `Reconciliation` groups the legs.
- Rillet's own suggested match is not yet treated as a lead only. It suggested the wrong customer for one recorded deposit.
- The internal flag channel and the time zone of the daily run.

## Not in this branch

- **The release files.** `dist/` still holds the 0.2.0 zips and `plugin.json` still says 0.2.0. Rebuild the zips and set the version when the changes are accepted. (Update, December 4: `dist/` now holds 0.3.1 zips and `plugin.json` says 0.3.1. Version 0.3.0 was built earlier the same day; 0.3.1 adds one wording fix (`owner-setup-notes.md`). They are a draft build of this branch, so that the automation's owner can install the daily-run setup. The changes are still not accepted or merged.)
- **The replay test package.** The cases, the trace ids behind them, the raw replies and the grades name real customers and payments. This repository is public, so the package is kept inside Scribe and not committed here.

# Scribe Accounting: cash application skill

A Claude skill that helps the Accounting team clear customer deposits in Rillet. It reads the cash application automation (Joe Sum's pipeline in `colonylabs/scribe-accounting/cash-application-automation`) through its Google Sheet and its `#ar_cash_app` Slack tiles. It has three live stages:

1. **Match the deposit.** Works deposits that show No suggested match or Multiple suggested transactions. Tells a deposit the automation has not reached yet apart from one with no match. Proposes the invoice, sorts the gap, and drafts the values for a wire fee of $50 or less. A Paymode deduction goes to the owner.
2. **Tax short-pay.** Checks Stripe for a credit note or an exemption, flags the short-pay to billing in Slack, and waits. It drafts a Rillet credit memo only when the AR team confirms the Stripe credit note did not sync.
3. **Review lane.** Works the automation's `#ar_cash_app` tiles: drafts Map Payer values for unknown payers, checks suggested matches, and checks lockbox checks by disposition.

Coming: overpayments.

The skill drafts only. A person clicks every action in Rillet and every button in the automation's Slack bot. The skill never runs the automation's scripts. It sends an internal Slack message only when the user clicks Send.

## Layout
- `plugin/`: the Claude plugin (Cowork) with the `cash-application`, `getting-started` and `reflect` skills.
- `skills-src/cash-application/`: the neutral source of the skill: `SKILL.md`, `references/playbook.md`, `references/automation.md`, `references/practice.md`, `tests.md`.
- `test-results.md`: dry-run results (synthetic data).
- `handoff.md`: what changed in 0.2.0, open items, and the note to the automation's owner.
- `design-notes.md`: what the 0.2.0 design assumes, and what still needs a check.
- `revision-notes.md`: what the `replay-tested-revision` branch changes, why, and how it was tested on recorded deposits.

## Status
Version 0.2.0. The `replay-tested-revision` branch changes the skill's source; `dist/` still holds the 0.2.0 zips. The automation's owner and the sponsor must sign off on stage 3 before the pilot. Other open items: skill owner, a credit memo example from Finance, the review channel for the draft memo, Plan A or Plan B (Rillet added to the Stripe automation), and the Stripe to Rillet credit note sync rate.

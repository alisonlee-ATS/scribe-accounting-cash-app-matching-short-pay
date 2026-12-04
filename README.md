# Scribe Accounting: cash application skill

A Claude skill that helps the Accounting team clear customer deposits in Rillet. It reads the cash application automation (Joe Sum's pipeline in `colonylabs/scribe-accounting/cash-application-automation`) through its Google Sheet and its `#ar_cash_app` Slack tiles. It has four live stages:

0. **The daily run.** Says whether today's run happened, what it paid and what stopped it. At the automation's own computer, and only when the automation's owner has turned this on, it starts one run after the user says yes, follows it to the end, and reports what was paid and what waits for a person. Anywhere else it says which button a person clicks. This stage is a draft, added by the second commit on the `replay-tested-revision` branch (`run-lane-notes.md`). The third commit adds the owner's one-time setup (`owner-setup-notes.md`).
1. **Match the deposit.** Works deposits that show No suggested match or Multiple suggested transactions. Tells a deposit the automation has not reached yet apart from one with no match. Proposes the invoice, sorts the gap, and drafts the values for a wire fee of $50 or less. A Paymode deduction goes to the owner.
2. **Tax short-pay.** Checks Stripe for a credit note or an exemption, flags the short-pay to billing in Slack, and waits. It drafts a Rillet credit memo only when the AR team confirms the Stripe credit note did not sync.
3. **Review lane.** Works the automation's `#ar_cash_app` tiles: drafts Map Payer values for unknown payers, checks suggested matches, and checks lockbox checks by disposition.

Coming: overpayments.

The skill drafts only, with two marked exceptions. It sends an internal Slack message only when the user clicks Send. It starts the automation's daily run only at the automation's home, only when the owner's setup on that computer reads "Runs from the skill: on", and only after the user says yes to that run. It runs no other script of the automation. A person clicks every action in Rillet and every button in the automation's Slack bot.

## Layout
- `plugin/`: the Claude plugin (Cowork) with the `cash-application`, `getting-started` and `reflect` skills.
- `skills-src/cash-application/`: the neutral source of the skill: `SKILL.md`, `references/playbook.md`, `references/automation.md`, `references/practice.md`, `tests.md`.
- `dist/`: the built zips. The plugin zip is `plugin/` without `tests.md`. Each skill zip is one folder of `plugin/skills/`.
- `test-results.md`: dry-run results (synthetic data).
- `handoff.md`: what changed in 0.2.0, open items, and the note to the automation's owner.
- `design-notes.md`: what the 0.2.0 design assumes, and what still needs a check.
- `revision-notes.md`: what the `replay-tested-revision` branch changes, why, and how it was tested on recorded deposits.
- `run-lane-notes.md`: what the second commit on that branch adds (stage 0, the daily run), the rules it follows, and how it was tested on a rehearsal copy of the automation's computer.
- `owner-setup-notes.md`: what the third commit on that branch adds (the owner's one-time setup of the daily run), what moved, and how it was tested.
- `daily-run-quick-start.md`: one page for the automation's owner: how to set up the daily run on the automation's computer.

## Status
Version 0.3.0 on the `replay-tested-revision` branch: a draft build, not merged. `main` holds 0.2.0. The branch changes the skill's source, and `dist/` holds the 0.3.0 zips built from it: the plugin for Cowork and Claude Code, and one zip per skill for Claude in the browser. A second commit on that branch adds stage 0, and a third adds the owner's one-time setup of the daily run. Stage 0 ships look-only: the automation's owner must read `run-lane-notes.md` and turn runs on in the daily-run setup on the automation's computer (`daily-run-quick-start.md`) before the skill starts a run. `handoff.md` and `design-notes.md` describe 0.2.0 and predate all three commits. The automation's owner and the sponsor must sign off on stage 3 before the pilot. Other open items: skill owner, a credit memo example from Finance, the review channel for the draft memo, Plan A or Plan B (Rillet added to the Stripe automation), and the Stripe to Rillet credit note sync rate.

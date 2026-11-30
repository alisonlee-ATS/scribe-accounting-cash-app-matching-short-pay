# Scribe Accounting: cash application skill

A Claude skill that helps the Accounting team clear customer deposits in Rillet. It has two live stages:

1. **Match the deposit.** Works deposits that show No suggested match. Proposes the invoice, sorts the gap, and drafts the values for a known fee (a wire or bank fee up to $50, or Paymode at 1.5%).
2. **Tax short-pay.** Flags the short-pay to billing in Slack and drafts the tax-only credit memo for review.

The skill drafts only. A person clicks every action in Rillet. It sends an internal Slack message only when the user clicks Send.

## Layout
- `plugin/`: the Claude plugin (Cowork) with the `cash-application`, `getting-started` and `reflect` skills.
- `skills-src/cash-application/`: the neutral source of the skill: `SKILL.md`, `references/playbook.md`, `references/practice.md`, `tests.md`.
- `test-results.md`: dry-run results (11 cases, synthetic data).

## Status
Version 0.1.0. Open items: skill owner, a credit memo example from Finance, the review channel for the draft memo, Plan A or Plan B (Rillet added to the Stripe automation), and the Stripe to Rillet credit note sync rate.

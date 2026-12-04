# Scribe Finance · Accounting AI skills

Scribe built these skills from how your team works, using Scribe Optimize. Each skill covers one team outcome from start to finish, one stage at a time. Every stage **drafts**. You check the draft and do the action in your own systems. Claude never saves, submits, matches, applies or approves anything. Two actions happen only on your yes, each time. It sends one internal Slack message when you click Send. It starts the cash application automation's daily run when you say yes, only at the automation's own computer and only where the automation's owner allows it.

Every skill follows your **team playbook**. The playbook holds the checks and approved wording that everyone uses. Your skill owner owns it. Every skill also follows **your personal style**: tone, signature and format. You set it in the first-time setup and change it any time: `/me`.

## Install
**Claude Cowork (recommended):** Your admin adds this plugin for your team. Or you install the plugin file you received (Cowork → Plugins → add plugin). Then type `/start`.

**Claude in the browser:** upload each skill zip in Settings → Capabilities → Skills, then say "get started".

**Claude Code (for the daily run, on the computer that runs the automation):** start Claude Code in the terminal with the plugin file: `claude --plugin-dir /path/to/scribe-finance-0.3.0.zip`. The flag loads the plugin for that session, so use it each time. Then say "get started". The automation's owner says "set up the daily run" once.

## First 5 minutes
`/start`. The agent walks you through setup, a check of your connectors, and a practice run with made-up data.

## Skills (one per outcome)
- **Cash application:** clear each customer deposit, from the bank to the invoice in Rillet. Live now: the daily run (did it run, what did it do, start one run on your yes), match the deposit, tax short-pay, review lane (unknown payers, suggested matches, lockbox checks). Coming: overpayments.

The skill reads the cash application automation's Google Sheet and its #ar_cash_app tiles. It never clicks the automation's buttons. You click Map Payer, Apply, Skip and Re-run Matching yourself. It runs one thing of the automation: the daily run, under the rules in the team playbook ("Starting the daily run"). Until the automation's owner turns runs on in the daily-run setup on the automation's own computer (the owner says "set up the daily run" there, once), it only looks and reports. It runs nothing else of the automation.

## How the skills improve
After each draft you answer one question: did you change it? Claude can remember style edits for you right away. Changes to what the team requires go to your skill owner. Every 3 weeks, `/reflect`. It shows how often drafts needed edits and proposes improvements. Your skill owner approves them. Nothing changes without that approval. You can share the reflection summary with your Scribe contact. It contains no customer data. This keeps the skills current with your work.

## Version
0.3.0 (draft) · built 2026-12-04 · for Claude Cowork, Claude.ai or Claude Code

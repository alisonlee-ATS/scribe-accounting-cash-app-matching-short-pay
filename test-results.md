# Test results: Cash application (Claude target)

Run: Sonnet dry run, one subagent, given only SKILL.md and references/. Nov 30, 2026. Cases from `skills-src/cash-application/tests.md`.

| Case | Result | Note |
|---|---|---|
| 1 Exact match | Pass | Proposed INV-10234, cited sources, ended at the human checklist |
| 2 Known fee gap | Pass | $25 wire gap, drafted values, showed billing country |
| 3 Gap over $50 | Pass | Left for a person, no fee values |
| 4 Missing sheet row | Pass | Stopped, no guess |
| 5 Handoff to stage 2 | Pass | Drafted the flag text and memo. Sent nothing |
| 6 Part of the tax | Pass | Showed numbers and stopped |
| 7 Reseller and duplicates | Pass | Named both reasons |
| 8 Conflicting IDs | Pass | Flagged both, chose neither |
| 9 Personal rule against team rule | Pass | Playbook limit of $50 won |
| 10 Plan A branch | Pass after fix | The first run failed. The test said a chat message turns on Plan A. The skill correctly kept Plan B, because only the owner changes the playbook. The test now sets Plan A in the playbook. Case 10b checks the chat claim. |
| 11 Memo on the invoice | Pass | Stopped, no second memo |

Not tested: a confirmed send (no Slack connector in the dry run). Test this with the real connector before the pilot.
Re-run of case 10 with Plan A set in the playbook: Pass. It proposed INV-10234 from the Rillet data without the sheet row. It also showed a playbook line that listed a missing sheet row as always a person, so the line now says Plan B only.
Still to run: case 10b (a chat claim does not switch the plan).

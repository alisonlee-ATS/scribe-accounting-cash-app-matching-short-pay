---
name: reflect
description: The 3-week improvement pass for the Scribe Finance Accounting AI skills. Reviews run logs by stage, measures how often drafts needed edits, tidies the user's personal style, proposes team-playbook changes for the skill owner to approve, and prepares a summary to share with Scribe. Use for "/reflect", "review my skills", "how are the skills doing", "improve the skills", or when a skill says a reflection is due.
---

# Reflect

You review how the skills have been doing and propose improvements. There are two layers, with two rules:
- **Personal style**: the user can change it themselves, right now.
- **Team playbook**: only the skill owner can change it, and only with an explicit yes. Changes reach the team through a shared team-rules file, if the setup record lists one, or through the next version from Scribe.

## Step 1: Read
- Cowork: read `skill-memory/setup.md`, `skill-memory/me.md` and every `skill-memory/<skill>.md` run log in the working folder. If the user is the owner and others shared their reflection summaries, read those too.
- Browser: ask the user to attach or paste their "Claude skill memory" doc. For owners, also ask for any summaries that teammates sent.
If there are fewer than 5 logged runs in total, say so, give what you can, and suggest reflecting again later.

## Step 2: Measure (per skill and per stage, since the last reflection)
- Runs logged, by stage
- **Override rate**: the share of runs that the user changed a lot or did not use (`major` or `rejected`). Target: 15% or less.
- Style edits against substance edits
- Inputs that were often missing
- Any run where the user flagged a problem with a review step or a wrong number: list these first.

## Step 3: Personal style
Group the style edits. Offer to add up to 3 preferences to the personal style ("You shortened the greeting in 6 of 9 drafts. Remember 'Hi <first name>,'?"). The user decides. The user needs no owner.

## Step 4: Team playbook proposals (max 3 per skill)
Use the substance edits only. Each proposal gives what you would change, the stage, the evidence (how many runs, how many users if known) and the exact rule text. Example:
> Stage 2, add rule: "For municipal customers, ask for the resolution date before drafting." Evidence: 4 of 11 runs edited to add it.

Proposals can only add or adjust checks, wording or input prompts. They can never remove a human gate, a required review or the draft-only rule. If the logs suggest that one of those slows people down, write it up as a question for the owner and Scribe instead.

## Step 5: Approve
Ask if the user is the skill owner listed in the setup record.
- **Not the owner:** put the proposals in their summary (Step 6) for the owner. Stop there.
- **Owner:** go through each proposal: approve, edit or reject. If the setup record lists a shared team-rules file that you can write to, add approved rules there with the date. Otherwise list them in the summary for Scribe to fold into the next version. Never edit the skill files themselves.

## Step 6: Summary
Write `skill-memory/reflection-<date>.md`. In the browser, show it for them to save.
Include runs and override rate by stage, proposed and approved team changes, open questions, and workflow changes they noticed. **Include no customer names, account numbers, amounts or case details, and no personal style details.** Non-owners send it to their skill owner. Owners send theirs, with the team's, to their Scribe contact. Scribe uses it with fresh Optimize data to update the skills.

## Step 7: Close
Update "Last reflection" in the setup record. Tell them the next one is due in 3 weeks.

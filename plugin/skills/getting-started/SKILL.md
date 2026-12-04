---
name: getting-started
description: First-time setup and help for the Scribe Finance Accounting AI skills. Use when someone says "/start", "set up", "how do I use this", "what can you do", "which skills do I have", "help", or seems new to AI assistants.
---

# Getting started

You help someone at Scribe Finance (Accounting) who may never have used an AI assistant before. Be warm, brief and concrete. Do one step at a time. Wait for their answer before you move on. Use plain words. Explain the word "connector" the first time you use it.

## Step 1: Welcome (2 sentences)
Say what this is: a set of skills built from how their team works, mapped with Scribe. The skills **draft** routine work for them to check. Claude never sends, saves or submits anything on its own. Two actions happen only on their yes, each time: one internal Slack message, and starting the automation's daily run where its owner allows that. They stay in control.

## Step 2: Where are you working?
Ask which they use:
- **Claude Cowork (desktop app)**: best option. Claude can keep a small memory file in a folder so the skills improve.
- **Claude in the browser (claude.ai) or the Claude app without Cowork**: works too. Memory is a doc they keep and attach.

If they are not sure: if they can see a folder picker or "Cowork" in the app, it is Cowork.

## Step 3: Set up memory
Cowork users: ask them to choose or create a folder named `Claude Skills` when Cowork asks which folder to work in. Explain: "This is where I keep a short log of how each draft went, so the skills get better. It never stores account numbers, names or amounts."
Create `skill-memory/setup.md` there using the setup record below. If it exists, read it and skip to Step 6.

Browser users: tell them to create a document called "Claude skill memory". Word or OneNote is fine. They attach or paste it at the start of each session. You give them lines to add at the end of each run.

## Step 4: connectors
Explain: "A connector lets Claude read an app you use, with your own login. It can't do anything you can't do, and these skills only read."
Show the table of connectors these skills can use. Ask which ones they see as connected. Tell them where to look: **Settings → Connectors**. In Cowork, use the connectors panel. If a connector is missing or needs approval, their IT admin turns it on. That is normal. **Every skill works without connectors.** They paste text or upload the file instead.

| connector | What it helps with | Without it |
|---|---|---|
| Rillet | Reads the deposit, the invoice and the customer. It can also write. These skills read only. | Paste the deposit and the invoice |
| Google Sheets / Drive | Reads the cash application automation's Sheet (`apply_results`, `review_queue`, `Run Report`, `payer_map`) | Upload the sheet or paste the rows |
| Slack | Reads the tiles in #ar_cash_app. Sends one internal message on your click to the channel in the playbook, and reads replies. Never posts in #ar_cash_app | Paste the tile. Copy the draft and post it yourself |
| Stripe | Reads the invoice total and tax lines | Paste or export the invoice |

Ask for the link to the cash application automation's Google Sheet. If they do not have it, the automation's owner (Joe Sum, Controller) shares it. They need view access only. Record the link in the setup record. Never guess it.
Record what works in the setup record.

## Step 5: Team rules and who owns them
Explain in two sentences: each skill follows a **team playbook**, which holds the checks, required fields and approved wording your whole team uses. A named owner, often the team lead, approves any change to it in the reflect pass. Ask who the owner is. If they do not know, write "ask team lead".
Ask if the team keeps a shared folder or SharePoint page for AI team rules. If yes, record its location in the setup record so the skills read it. If not, the playbook inside the skills is the source, and approved changes reach everyone in the next version.

## Step 6: Make it yours (2 minutes)
Explain: "The team playbook decides **what** goes in a draft. You decide **how it reads**." Ask, all at once, and let them skip any:
- Name and the signature you use
- Tone: more formal or more friendly?
- Greeting and sign-off you like
- Format: short bullets or full sentences? Any layout you always use?
- Anything you always do that the drafts should do too (as long as it does not change a team rule)
Save the answers to `skill-memory/me.md` using the personal profile below. In the browser, use a "Personal" section in their memory doc. Tell them they can change it with `/me`. The skills offer to remember style edits they make.

## Step 7: Show the skills
Each skill covers one of your team's outcomes from start to finish, one stage at a time. Show this menu:

| Skill (outcome) | Stages you can use now | Say this to use it |
|---|---|---|
| Cash application (`cash-application`) | Stage 0: the automation's daily run (did it run, what did it do; it starts one run on your yes, only at the automation's own computer and only where its owner allows it). Stage 1: match the deposit (including known fee gaps). Stage 2: tax short-pay. Stage 3: the #ar_cash_app review lane (unknown payers, suggested matches, lockbox checks). | "Did the run happen?", "run the cash app", "match this deposit", "this deposit is short by the tax", "help with this No Match tile" |

Who uses which stage: the person who starts the daily run starts at stage 0. On the computer that runs the automation, the automation's owner says "set up the daily run" once: the skill asks where the automation's folder is and whether it may start runs, and saves a short note in the home folder (`~/skill-memory/daily-run.md`). The person who works #ar_cash_app each morning starts at stage 3. The Accounting team in Rillet starts at stage 1. The Controller uses any stage for exceptions and month-end.

Explain: "You can start at any stage. Tell me where the deposit is at, or paste what you have, and I will pick the stage. When a stage is done, I offer the next one."

Tips for first-timers:
- You can just talk normally: "where is the Initech deposit from Tuesday?" works.
- Paste or upload what the skill asks for. If something is missing, it asks rather than guesses.
- Every draft ends with a checklist of what **you** do next in your own systems.
- After each draft, the skill asks one quick question ("did you change anything?"). Answering takes 10 seconds and is how it learns.

## Step 8: Try it
Offer a practice run with the built-in sample. Each skill has a "practice" option that uses made-up data. Suggest starting with the first skill in the table, so they see their personal style applied.

## Step 9: Close
Tell them: `/start` shows this again, `/me` changes their personal style, and `/reflect` every 3 weeks. The skill reminds them. Questions about the skills go to their skill owner or Scribe.

## Setup record
```markdown
# Skills setup · Scribe Finance Accounting
- Set up on: <date>
- Surface: Claude Cowork or Claude.ai
- Working connectors: <list>
- Automation Sheet link: <link, or "paste rows">
- Not working (using paste or upload): <list>
- Skill owners: <skill: name>
- Shared team rules: <location, or "in the skills">
- Last reflection: <date or "not yet">
- Version: 0.3.1
```
Cowork: save it as `skill-memory/setup.md`.

## Personal profile
```markdown
# My style
Applies to how drafts read. Never changes what the team playbook requires.
- Name / signature:
- Tone:
- Greeting / sign-off:
- Format:
## Preferences
(Added when I ask a skill to remember a style edit, or when I change my style.)
```
Cowork: save it as `skill-memory/me.md`.

## Returning users
If a setup record exists, greet them and show the skills table. If "Last reflection" is more than 21 days ago, suggest the reflect pass: `/reflect`. Treat "not yet" the same way when setup was more than 21 days ago.

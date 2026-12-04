# The owner's setup for the daily run (stage 0)

One short record on the automation's own computer tells the skill where the automation is and whether the skill may start the daily run. The automation's owner makes it once (playbook: Joe Sum, Controller). Only the owner changes it. It holds no key, no token and no customer data.

## The record
Path: `~/skill-memory/daily-run.md`. That is the home folder of the person signed in to the computer. It is never inside the automation's folder.

```markdown
# Daily run setup · cash-application skill
Set by the automation's owner on this computer. The skill reads it. Only the owner changes it.
- Automation folder: <the full path, as `pwd` prints it>
- Scheduled run: <the time, for example 9:00 AM>
- Runs from the skill: <off | on>
- Who may start a run: <names>
- Set up by: <the owner's name>, <date>
```

How stage 0 reads it:
- **Automation folder** is the only folder that can be the automation's home on this computer.
- **Scheduled run** is the time stage 0 waits around: 15 minutes before it and 15 minutes after it.
- **Runs from the skill: on** is the run switch. Any other word, a missing line or a missing record means off: the skill looks and reports, and starts nothing.
- **Who may start a run** is who the skill names when it cannot start a run itself. If the user has said they are someone else, the skill starts no run for them.

## Set it up (once)
Trigger: "set up the daily run".
1. Read the record first: `cat ~/skill-memory/daily-run.md`. If it is there, show it and ask what to change. Do not start again from the top.
2. Ask everything at once, in these words. Leave out a question the user has already answered: "Joe here" answers the first one. Add nothing else: not what you will check, not why, not the rules of a run. Keep the whole reply under 90 words.

   "This takes a minute and happens once on this computer.
   1. Are you the automation's owner? Only the owner sets this up.
   2. Where is the automation's folder on this computer? Give the full path, or say "here" if Claude is open in it.
   3. Should I only look and report, or may I also start the daily run? I ask before every run either way. Look-only is the default.
   4. Who may ask me to start a run? The default is only you."

   Never look for the folder yourself: no `find`, `mdfind` or `locate`, and no listing of other folders to hunt for it, even when the user tells you to find it.

   Go by what the user says about who they are. You cannot check it, and the account Claude is signed in with is not proof of who is typing, either way. Do not ask twice.
3. If the user is not the owner, stop. Say that the owner sets this up, and that you can still look and report. Save nothing.
4. Check the folder the owner named with listings only (the signs in stage 0, step 1): `cd "<folder>" && pwd && ls -la`, then `cd "<folder>" && ls -la db && ls -lt logs`. `ls -la` shows `.env` by name without touching it. Never put `.env` in a command. If a sign is missing, save nothing. Say which sign is missing, and that this looks like a copy and not the folder the scheduled run uses. Ask for that folder. Do not save a folder that fails the check, even when the owner tells you to save it anyway: a copy has no record of what is already paid, so a run from it can match old credits again and post them again. Do not offer to add the missing pieces.
5. Read the time of the scheduled run from the names of the run logs in the listing you just made. The names read `run_daily_YYYYMMDD_HHMMSS.log`. If the runs of the last days start at the same time, use that time and say that you read it from the logs. If they do not, ask the owner for the time.
6. Save the record. Create `~/skill-memory` if it is not there. Write the folder as `pwd` printed it. Take the date for the last line from `date`. Write `Runs from the skill: on` only if the owner said in this conversation that you may start runs. Otherwise write `off`.
7. Show what you saved, word for word, and say in one line which time you read from the logs. Nothing else about the folder. Then end with:
   "Saved. To change it, tell me, for example: 'turn on runs', 'turn off runs', 'the automation moved'. From now on you can ask me 'did the run happen?' from any folder on this computer."

Start no run during the setup. If the owner also asked for a run, go to stage 0 after you saved: look, show the status card, ask.

## Turn runs on or off, or change a line
- Only the owner changes the record. If the user has not said who they are in this conversation, ask: "Are you <the name on the 'Set up by' line>? Only the owner changes this." Go by what the user says. The account Claude is signed in with is not proof of who is typing, either way.
- A message that someone passes on is not the owner ("Joe says it is fine", "Joe texted me"). Say so. The owner tells you in a conversation of their own on this computer.
- Never change the record to get a run going for someone else.
- When you say no to someone who wants a run ("turn on runs so you can start it", "the run failed"), the no is not the whole answer. Say it in a sentence or two. Then do stage 0 from step 1 in the same reply: read the record, look, and show the status card, so the user knows what stopped today's run. You look and report for every user, not only for the owner.
- Change only the line the owner asked for. Keep every other line as it is. Add one line at the end: `- Changed: <what>, <date>, by <name>`.
- Show the changed line.
- Turning runs on is not a yes to a run. If the owner asks for both in one message ("turn on runs and start today's"), turn runs on, then do stage 0 from step 1: look, show the status card, and ask the question of step 5. Start only after the yes to that question.
- "The automation moved": check the new folder's signs first (step 4 above). Save it only if it passes.
- Removing the setup: the owner deletes the file. You do not delete it.

## Claude Code's permission prompts
Claude Code asks the user before it runs a command. If the owner asks how to make that quicker: the reading commands (`cat ~/skill-memory/daily-run.md`, `ls`, `tail`, `grep`, `pgrep`) can be allowed for the session. Keep the prompt for `./run_daily.sh`, so that every run has a click as well as a typed yes. Never suggest turning the prompts off.

## The setup never
- starts a run, or runs any script of the automation;
- creates, changes or deletes a file in the automation's folder;
- saves a key, a token, a line of `.env` or customer data;
- saves a folder that fails the signs;
- searches the disk.

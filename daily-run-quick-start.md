# The daily run: quick start for the automation's owner

For Joe Sum. Draft, December 4, 2026. The setup takes about a minute and happens once.

## What you get

On the Mac that runs the automation, Claude can tell you each morning whether the daily run happened and what it did. If you allow it, Claude can also start `./run_daily.sh` for you, after you say yes each time.

It runs no other script. It changes no file in the automation's folder. It never opens `.env`.

## Before you start

- Use **Claude Code** in the terminal on the Mac that runs the automation. Claude in the browser has no shell on your Mac. Cowork and the desktop app's Code tab have not been tested for this.
- Get the plugin file `dist/scribe-finance-0.3.1.zip` from the branch `replay-tested-revision`.
- Start Claude Code in the terminal with this line: `claude --plugin-dir /path/to/scribe-finance-0.3.1.zip --disallowedTools "Bash(git *)"`. Both flags hold for that session only, so use the line each time.
  - `--plugin-dir` loads the plugin.
  - `--disallowedTools "Bash(git *)"` makes Claude Code refuse every `git` command in that session. The skill is told never to use `git`, but in practice runs it sometimes ran `git log` or `git status` to look around. With this flag Claude Code stops that itself.
  - For your own work on the code, start Claude without the second flag.

## Set it up (once)

1. Open Claude Code with the plugin file (the line above), in any folder.
2. Type: `set up the daily run`
3. Answer the questions. There are four, in one message:
   - Are you the automation's owner?
   - Where is the automation's folder on this computer? Give the full path, or say "here". Claude never searches your disk for it.
   - Should Claude only look and report, or may it also start the daily run? Look-only is the default.
   - Who may ask Claude to start a run? The default is only you.
4. Claude lists the folder to check that it is the real one. It looks for `run_daily.sh`, `run_daily.py`, `.env`, `db/ar.sqlite`, `drop/` and a run log from the last 7 days. It reads names only. It refuses a copy of the code.
5. Claude reads the usual start time from the names of the run logs.
6. Claude saves a short note and shows it to you.

## The note

The note is one file in your home folder: `~/skill-memory/daily-run.md`. It is not in the automation's folder. It holds no key and no customer data.

```markdown
# Daily run setup · cash-application skill
Set by the automation's owner on this computer. The skill reads it. Only the owner changes it.
- Automation folder: /Users/<you>/projects/scribe-accounting/cash-application-automation
- Scheduled run: 9:00 AM
- Runs from the skill: off
- Who may start a run: Joe Sum
- Set up by: Joe Sum, 2026-12-04
```

You can open it and change it yourself. To undo the setup, delete the file.

## Every day

Ask from any folder: `did the run happen?`

- If Claude is open in another folder, it asks once before it looks in the automation's folder.
- It shows a status card of five lines: today's run, the last good run, the bank file, what changed since, and whether a run makes sense now.
- If a run makes sense and runs are on, it asks "Start the run?" One yes starts one run. Claude follows the log and shows what the run paid.

## Turn runs on or off

Type `turn on runs` or `turn off runs`.

- Only you can do this. Claude refuses when the person says they are someone else. It also refuses a message that someone passes on from you.
- Turning runs on never starts a run. A run needs its own status card and its own yes.

## Claude Code's permission prompts

Claude Code asks you before it runs a command.

- You can allow the reading commands for the session: `cat ~/skill-memory/daily-run.md`, `ls`, `tail`, `grep` and `pgrep`.
- Keep answering the prompt for `./run_daily.sh` each time. Then every run has your click and your typed yes.
- Do not turn the prompts off.

## What Claude never does here

- It never runs `approve.py`, `apply_out_of_band_v4.py`, `validate_np.py --fix`, a dry run, or `run_daily.py` with a flag.
- It never starts a run while one is going, or within 15 minutes of the scheduled run.
- It never runs from a copy of the code.
- It never stops a process, changes the schedule, or uses `sudo`.
- It is told never to use `git`. In practice runs it still ran `git log` or `git status` in some conversations. Both only read. The start line above makes Claude Code refuse `git`, so this does not depend on the skill.

## A first week

1. Leave runs off for a week. Each morning, compare Claude's status card with the summary in Slack.
2. If they agree, type `turn on runs`.

## Limits

- Claude cannot check who is typing. It goes by what the person says.
- The note is on this Mac only. If the automation moves, tell Claude: `the automation moved`.
- This was tested only on a practice copy of the automation's folder, with stand-in scripts. See `owner-setup-notes.md` for the results.

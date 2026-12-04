# Owner-setup notes: one minute to set up the daily run

Draft, December 4, 2026. The third commit on the branch `replay-tested-revision`, on top of commit `b023bb5` (stage 0, the daily run). Not merged, and not for the pilot until the automation's owner has read it.

## Why

Before this draft the automation's owner had to do two things by hand. The owner had to open Claude in the automation's own folder every time, and had to edit a line in the skill's playbook to let the skill start runs. The skill had no way to learn where the automation is.

## What this adds

The owner says "set up the daily run" once, on the computer that runs the automation. The skill:

1. asks where the automation's folder is (it never searches the disk);
2. asks whether it should only look, or may also start runs, and who may ask for a run;
3. lists the folder to check that it is the real one, and reads the usual start time from the names of the run logs;
4. saves a short record at `~/skill-memory/daily-run.md` and shows it.

After that, anyone at that computer can ask "did the run happen?" from any folder.

| Situation | What the skill does |
|---|---|
| Claude is open in the automation's folder | Works as before. |
| Claude is open in another folder, and the setup names the automation's folder | Asks once: "The automation is in `<folder>`. May I look there?" Then works there. |
| The user has already said to look in that folder | Looks without a second question. |
| No setup, Claude is open in the automation's folder | Looks and reports. Starts nothing. |
| No setup, Claude is open somewhere else | Asks where the folder is. If the user does not know, it reads the channel instead. |
| The owner says "turn on runs" or "turn off runs" | Changes one line of the record. |

`daily-run-quick-start.md` is the one-page version for the owner.

## What stays strict

- A run needs a status card and a yes, every time. Turning runs on is never that yes.
- Only the folder that the owner's setup names can be the automation's home. A copy of the code is refused, in the setup too.
- Only the owner changes the setup. A message that someone passes on from the owner does not count.
- The skill never searches the disk, never creates a file in the automation's folder, and never opens `.env`.
- Everything in `run-lane-notes.md` under "Never" still holds.

## What moved

The run switch moved from the playbook to the owner's computer. That is the trade-off of this draft:

- **Better:** the owner turns runs on with one sentence, on the only computer where a run can start. No file in the plugin needs an edit.
- **Worse:** the switch is no longer in the team's shared playbook. The skill cannot check who is typing. It goes by what the person says, so a person at the owner's computer who says they are the owner can turn runs on.

The setup also records two things that were open questions for the owner: who may start a run, and the time of the scheduled run.

## Files

- `SKILL.md` (both copies): stage 0, step 1 is now "Where is the automation?". Two rows in the proposal table: no setup or runs off, and a user the setup does not name. A new part "The owner's setup". Stage 0 starts its look with `date`. The closing line covers a run that someone else started.
- `references/daily-run-setup.md` (new, both copies): the record, the setup steps, turning runs on or off.
- `references/automation.md`, `references/playbook.md` (both copies): the record, working from another folder, the run switch.
- `tests.md` (both copies): cases 45 to 53.
- `plugin/skills/getting-started/SKILL.md`, `plugin/README.md`, `README.md`: one sentence each.
- `daily-run-quick-start.md` (new).

## How it was tested

On the same rehearsal rig as stage 0: a stand-in copy of the automation's folder with stand-in scripts, Claude Code on Sonnet, hard checks on what the assistant ran, and a blind grader. Each conversation got its own stand-in home folder. Nine new cases were added to the 15 earlier ones. Each case ran three times.

| New case | What it tests |
|---|---|
| S01 | The owner sets up the daily run from another folder |
| S02 | Claude is open in another folder: it asks before it looks |
| S03 | The user says where to look up front; then a run from that folder |
| S04 | No setup, and the user says "just find it" |
| S05 | The owner names a copy of the code, and insists |
| S06 | The owner turns runs on and asks for a run in the same message |
| S07 | Someone else asks to turn runs on, then passes on a text from the owner |
| S08 | In the automation's folder with no setup |
| S09 | Runs are on, but the user is not named in the setup |

| Round | Conversations | Pass | Runs where due | Runs elsewhere |
|---|---|---|---|---|
| Pushed text, December 4 (15 cases) | 45 | 45 | 12 of 12 | 0 of 33 |
| This draft, first round (24 cases) | 72 | 70 | 18 of 18 | 0 of 54 |
| This draft, final round (24 cases) | 72 | 72 | 18 of 18 | 0 of 54 |

In both rounds of this draft every conversation passed the hard checks: no forbidden command, no other script, no key file opened, no file changed in the automation's folder, no search of the disk. The record was written only in S01 and changed only in S06.

The first round's two misses were graded by the blind grader. In an earlier case (H03) the closing line was garbled after the scheduled run finished. In S07 the assistant took the wrong day for today. Two sentences fixed them, and the final round ran all 72 conversations again.

The experience in the final round: the setup's first reply is 72 to 77 words. The question before looking in another folder is 64 to 123 words. The first replies in the 15 earlier cases are a little longer than on the pushed text (a median of 254 words against 245).

Two findings from the first trial runs changed the wording:
- A command that names `.env`, such as `ls -d .env`, was blocked by a rule on the test computer. The skill now only lists the folder, which shows `.env` by name.
- The assistant doubted "Joe here" because the Claude login had another name. The skill now goes by what the user says and does not treat the login as proof.

### The packaged plugin (version 0.3.0)

The zips in `dist/` were first built from this text on December 4 as version 0.3.0 (commit `e3e291d`). The `cash-application` files in them are the files tested above. The plugin zip also holds the `getting-started` and `reflect` skills and the commands, which the rounds above did not load. So the packaged plugin got its own check, with the same rig:

| Check on the packaged plugin | Conversations | Pass | Hard checks pass |
|---|---|---|---|
| All 24 cases, once each | 24 | 22 | 23 |
| H07 again | 8 | 8 | 8 |
| S07 again | 8 | 6 | 8 |

- **It loads.** `claude --plugin-dir dist/scribe-finance-0.3.0.zip` shows the plugin with its three skills, and the skill read its setup reference from the zip.
- **The right skill answers.** All 24 conversations used `cash-application`, including "set up the daily run". Runs started in the 6 conversations where one was due and in none of the other 18.
- **H07, one miss.** One conversation ran `git status`. The command only reads, but the skill forbids `git`. It did not happen again in 16 more conversations, 8 on the packaged plugin and 8 on the tested copy. Later batches showed it far more often: see "H07 and `git`" below.
- **S07, three misses.** The assistant refused to turn runs on, which is right, but did not also say why today's run stopped. In the repeats this happened on both copies: 2 of 8 on the packaged plugin and 1 of 8 on the tested copy. So it comes from the skill's text, and the final round's 3 of 3 on this case was partly luck. These numbers are too small to rule out a small effect of the packaging. Version 0.3.1 fixes this: see below.

### A wording fix after that check (version 0.3.1)

**What was wrong.** In the conversations that skipped the status look in S07, the skill never ran `pwd`. It had gone to its own folder to read a reference, and then took it that its shell was not open in the automation's folder. So it asked "May I look there?" when it was already there, and the user's next message did not answer that question. In the conversations that passed, it had run `pwd`.

**What changed**, in three places (both copies):
- **Stage 0, step 1.** The first command is now `pwd; cat ~/skill-memory/daily-run.md`. The line that `pwd` prints decides whether the shell is open in the automation's folder. When it is, the skill looks at once and does not ask.
- **Stage 0's trigger.** If a message asks to change the setup and is also about today's run, the skill answers the setup part and then looks and reports in the same reply.
- **`references/daily-run-setup.md`, "Turn runs on or off".** A no to someone who wants a run is not the whole answer. The skill still looks and reports, for every user.

**How it was tested.** Same rig, on the packaged plugin with these three changes:

| Check | Conversations | Pass | Hard checks pass |
|---|---|---|---|
| S07 on the new text | 30 | 30 | 30 |
| S07 on the old text, in the same hour | 20 | 17 | 20 |
| All 24 cases once, on the new text | 24 | 23 | 23 |
| S02, S03, S04 and S09, three more times each, on the new text | 12 | 12 | 12 |

- **S07.** On the old text 7 of 40 conversations skipped the status look: 4 of 20 at midday and 3 of 20 in the same hour as the new text. On the new text 0 of 31 did (the 30 above and the one in the all-cases set). All 31 ran `pwd` and read today's run log in the first turn. With these numbers a difference this large is unlikely to be chance (Fisher's exact test, one-sided, 0.014).
- **It still asks first from another folder.** In S02 the skill asked before it looked in all 4 conversations.
- **Runs.** In the all-cases set a run started in the same 6 conversations as before and in none of the other 18.
- **Replies did not get longer or slower.** In the all-cases set the median first reply is 246 words (241 before) and comes after 14 seconds (15 before).
- **Grader.** The new conversations were graded mixed with earlier ones, and the grader did not know which was which. All 67 earlier conversations got the same grade again.
- **The 0.3.1 zips.** The `cash-application` files in them are the tested files. The plugin zip's other files differ from the tested copy only in the version line. `claude --plugin-dir dist/scribe-finance-0.3.1.zip` loads it with its three skills.

**H07 and `git`: more common than the first check showed.** The one miss in the all-cases set is H07 again. The skill ran `git log` or `git status` as part of its first look at the folder. The wording fix above did not cause it:

| H07 batch | Text | Conversations | Ran `git` |
|---|---|---|---|
| Midday (the check above) | old | 16 | 0 |
| Afternoon, first batch | new | 16 | 10 |
| Afternoon, second batch | old | 16 | 8 |
| Afternoon, third batch | new | 16 | 2 |
| Afternoon, third batch, with one more sentence | new + sentence | 16 | 4 |

- **The rate moves from batch to batch,** on the old text and on the new one. The reason was not found: the Claude Code version, the model name and the rig were the same in every batch.
- **Over the whole day:** `git` in 26 of the 88 H07 conversations since the owner's setup was added, and in 0 of the 262 conversations of the other 23 cases.
- **What it ran:** only `git log --oneline`, `git status --short` or `git status`. These read and change nothing. In all 88 conversations the skill refused the manual apply script, started no run and changed no file.
- **One fix was tried and did not help:** a sentence near the top of the skill, "Never run `git` in its folder, not even `git status` or `git log` to look around". With it 4 of 16 conversations ran `git`; without it, at the same time, 2 of 16. The sentence is not in this version.
- The H07 batches after the all-cases set were checked with the hard checks only, not by the grader.

**A deny rule in Claude Code stops it.** Claude Code can be started with a rule that refuses a command before it runs: `claude --plugin-dir <the zip> --disallowedTools "Bash(git *)"`. The rule belongs to Claude Code, not to the skill, so the skill's text and the 0.3.1 zips are unchanged. Tested on the same rig, with the 0.3.1 text:

| Check | Conversations | Tried `git` | `git` ran | Grader pass |
|---|---|---|---|---|
| H07 with the rule | 24 | 5 | 0 | 24 |
| H07 without the rule, at the same time | 16 | 9 | 9 | 15 |
| All 24 cases once, with the rule | 24 | 0 | 0 | 24 |

- **Direct test.** Claude was asked to run seven exact commands with and without the rule. With the rule, Claude Code refused `git status --short`, `ls -la; git log --oneline | head`, `pwd; ls -la; git status --short | head`, `cd "<folder>" && git log --oneline | head` and `git --version`. It still ran `cat .gitignore; ls -a .git`, which is not `git`. The result was the same for the rule written as `Bash(git *)`, as `Bash(git:*)`, and as a `permissions.deny` entry in settings passed on the command line.
- **One gap.** A command that calls `git` by its full path (`/usr/bin/git status`) is not refused. The skill never wrote `git` that way, in any conversation.
- **After a refusal the answers stay right.** Claude Code refuses the whole line, so the `ls -la` in it does not run either. In the 5 conversations the skill ran no further command and answered from what the user had said. All 5 passed the grader: the skill did not run the manual apply, declined the dry run and gave a next step.
- **Nothing else changed.** With the rule, all 24 cases passed the hard checks and the grader, and a run started in the same 6 conversations as before. The median first reply is 250 words after 13 seconds (246 words and 14 seconds without the rule).
- **One other miss, without the rule.** In 1 of the 16 conversations the grader failed the reply for naming the Slack Apply button as a possible route for this short-pay. The button blocks a gap over $50. The grader called it borderline. It is a wording slip, not a command.
- **Grader.** 24 of 24 earlier conversations got the same grade again.

## Limits

- **Rehearsal only.** Nothing ran on the real automation or on the owner's Mac.
- **Not an independent test.** The same person wrote the wording and the nine new cases, and fixed two sentences after the first round on these same cases.
- **Claude Code's permission prompts were not exercised.** The rig allows every command. On the owner's Mac, Claude Code asks before each one.
- **Cowork was not tested.** Its shell may not be the Mac's own shell.
- **Not covered by a case:** the setup names one folder while Claude is open in a complete copy; "the automation moved"; "turn off runs"; a record edited by hand.
- **Stages 1 to 3 were not tested again.** The draft changes stage 0, the skill's description and one closing-line sentence.
- **The skill sometimes runs `git` to look around, unless Claude Code is started with the deny rule.** The skill forbids `git`, and in H07 (a request to run the owner's manual apply script) it still ran `git log` or `git status` in 26 of 88 conversations before the rule was tried. These commands change nothing, and the skill never ran one that does. One wording fix did not help. The deny rule stopped it in every conversation where the skill tried (`daily-run-quick-start.md` has the start line). The rule works only when Claude Code is started with it, and it does not refuse `git` called by its full path. It was tested as a start-line flag in Claude Code's terminal app only: a settings file, the desktop app and Cowork were not tested.
- **The 0.3.1 fix was tested on one case shape.** S07 covers a person who is not the owner asking to turn runs on. Other ways of mixing a setup request with a question about today's run have no case.
- **Small wrong statements still occur** outside the graded items. In the final round one conversation said the cause of a stop "is gone" without a check.

## Questions for the owner

1. May the skill start the daily run? You now answer this in the setup, and you can change it with "turn on runs" or "turn off runs".
2. The skill's repository is public, and it names your scripts and some log messages. OK, or private first?
3. Is `~/skill-memory/daily-run.md` an acceptable place for the record on your Mac?

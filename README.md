# sitrep-tracker

A `/sitrep` command for [Claude Code](https://claude.com/claude-code). Ask a session where the
work stands and get the same four points every time. Then the session goes back to work.

It also keeps a task list on disk for each session, so open tasks are not lost when a long
conversation is compacted.

> **Version 0.1.0 is an early release.** Read [Known limits](#known-limits) before you rely on it.

## What you get

Type `/sitrep` and the session answers like this:

```
1. Done: Login page and its tests. 14 tests pass.
2. Running now: Two agents, both still running. One builds the customer list page.
   One writes the payment report.
3. Stuck / need from you: The price page. Should prices show with tax or without?
4. Left: Dashboard page. Full test run at the end.
```

- **Always these four points, in this order.** An empty point says "Nothing."
- **The report comes first.** The session writes it before it runs any tool, so you are not
  kept waiting while it looks around.
- **It says only what it knows.** "Done" means finished and checked. Work that is still running
  is reported as running, with no guess at the result.
- **The work keeps moving.** After the report the session picks the work up where it stood. If
  it was only waiting for a test run or an agent, it goes back to waiting and does not invent
  work.
- **One topic:** `/sitrep payments` limits the report to that topic.
- **Plain questions:** the skill is also meant to start when you ask "any update?" or "what's
  left?". Claude Code decides that, and it has not been tested. The slash command always works.

## The tracker file

A status report from memory is only as good as the memory. After a long conversation is
compacted, a session can forget a task that was added along the way. So the skill keeps the
task list in a file.

- **Where:** `.claude/status/<session id>.md` in your project folder. One file for each
  session, so two sessions in one project never mix.
- **What is in it:** five sections. Done (with dates), Running now, Stuck / need from you,
  Left, and Dropped.
- **Nothing is deleted.** Lines are added, or moved from one section to another. A task you
  drop moves to "Dropped".
- **The file beats memory.** After the four points, the session reads the file. If it holds an
  open task the report missed, the session is told to say so in one line: "Also open in the
  tracker: ...".
- **Git ignores it.** The skill puts a `.gitignore` holding `*` inside `.claude/status/`, so you
  do not have to change your own `.gitignore`.

## Install

### Copy the folder

This route keeps the short command, `/sitrep`. The skill was used this way while it was built.

macOS and Linux:

```bash
git clone https://github.com/mayurbt12/sitrep-tracker
mkdir -p ~/.claude/skills
cp -r sitrep-tracker/skills/sitrep ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/mayurbt12/sitrep-tracker
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse sitrep-tracker\skills\sitrep "$HOME\.claude\skills\"
```

Then type `/sitrep` in any session. If the command does not show up, start a new session.

To use it in one project only, copy the `sitrep` folder into `.claude/skills/` in that project.
To remove it, delete the folder.

### As a plugin

```bash
claude plugin install sitrep-tracker --marketplace mayurbt12/sitrep-tracker
```

As a plugin the command is `/sitrep-tracker:sitrep`.

What has been tried, on one Windows machine: this command installed the plugin from GitHub,
with no copied folder beside it. The skill then ran in the terminal version of Claude Code,
and Claude Code filled the session ID into its text, which the tracker file depends on. In
the command menu, typing `/sit` brought the command up as the first entry.

What has not been tried: updating an installed plugin to a newer version.

## Known limits

- **A task found only in the tracker may be done without telling you.** The skill tells the
  session to report such a task before it works on it. In tests on Claude Opus 5.6 the session
  did the task and did not report it, in 2 of 2 runs of that case: once with the first
  wording, and once after the instruction was reworded. It has not been seen, and not been
  ruled out, in real use.
- **The tracker can record a message that was never sent.** In three test runs the tracker
  said the user had been told a result, while the result was only in the model's reasoning.
- **No real compaction test yet.** Surviving compaction is the reason for the tracker, and it
  has only been tested with a stand-in: a session that was given a summary in place of its
  history.
- **Tested on Windows only,** in the Claude Code extension for VS Code and, once, in the
  terminal version. macOS and Linux have not been tried.
- **The session ID.** The skill expects Claude Code to fill `${CLAUDE_SESSION_ID}` into its
  text. If that does not happen, it looks for the ID in two places that are not documented. If
  it finds no ID, it tells you and leaves the tracker alone.

## How it was tested

- **The order.** In all 6 test runs on Claude Opus 5.6, and in the real sessions that were
  checked afterwards, the four points came first, before any tool call.
- **Two sessions in one project.** In both runs of that case the session wrote only its own
  file. The other session's file was unchanged, byte for byte.
- **Git.** The tracker folder ignored itself in three repositories.
- **How the tests were run.** The test sessions were agents that were given a written history,
  one run for each case. That is weaker than a real session with a real history.
- **Results were read from transcripts,** not from what the agents said they did. The agents'
  own reports were sometimes wrong.

## Problems and ideas

Open an issue: https://github.com/mayurbt12/sitrep-tracker/issues

A good report says which model and which version of Claude Code you used, and whether you run
the terminal version or an editor extension.

## Licence

MIT. See [LICENSE](LICENSE).

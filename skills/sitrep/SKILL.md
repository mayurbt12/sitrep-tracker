---
name: sitrep
description: >-
  Give a short status report on this session's own work in a fixed four-point
  shape (done, running now, stuck and what is needed from the user, left), then
  go on with the work without waiting for a reply. Also keeps one task tracker
  file for the session, so open tasks are not lost when the conversation is
  compacted. Use whenever the user asks how the work is going, such as "any
  update", "status", "status update", "sitrep", "progress?", "where are we",
  "how far along", "what's done", "what's left", "is it done yet", or types
  /sitrep, with or without a topic ("any update on the admin panel"), in the
  middle of a task or after it, even while agents or commands are still
  running. Not for rewriting a message that happens to say "any update", a
  summary of past days, a report on other sessions, or the state of something
  outside this session's work such as a server, a deploy or a git repo.
argument-hint: "[topic, optional]"
---

# Sitrep

The user wants to see where the work stands in a few seconds, and wants the work to keep moving.

## Do it in this order

1. **Write the update first.** The next thing you produce, right after reading this, is the four points below, written as a normal message to the user. Do not run a tool before it. Do not save it for the end of the turn. Use what you already know from this session.
2. **Then bring the tracker up to date.** See "The tracker". The tracker is never a reason to delay the four points: open it only after they are written.
3. **Then go on with the work**, if there is work you can do now. See "After the update".
4. **Check before the turn ends.** If the four points are not on the screen as a message you wrote, your last message starts with them.

The user sees your messages. They do not see your reasoning. A status that you worked out in your head and never wrote as a message is a status nobody got. The same holds for everything after the four points: a result, a finding, an "Also open in the tracker" line. This order is here to prevent exactly that: looking at the work first, thinking the status through, and then going straight back to the work.

## The four points

Write these four numbered points and nothing around them: no greeting, no intro line, no closing line.

1. **Done:** what is finished.
2. **Running now:** what is in progress at this moment.
3. **Stuck / need from you:** what is blocked, and what you need from the user.
4. **Left:** what is not started yet.

- Keep all four, in this order, every time. When a point is empty, write "Nothing." The shape never changes, so the user can read it at a glance.
- Write all four even if you gave a report a minute ago. The user asked because they want it in this shape.
- Put each item under one point only. A step that waits for the user belongs in point 3, not in point 4 as well.
- One to three short lines for each point. Short sentences and plain words. When there are many small items, group them: "4 of 6 pages built".
- Name the real thing: the file, the page, the test, the agent, the step. "Customer list page" tells the user something. "Some pages" does not.
- Give numbers when you have them: "3 of 5 agents finished", "41 tests pass, 2 fail".
- Cover the work in hand. Closed tasks from earlier in the session stay out, unless the user asks about them.
- If the user named a topic, in the arguments or in the message, report only on that topic.
- If no work has started in this session, say so in one line and leave out the four points.

## Say only what you know

The user acts on this update without checking it, so every line has to be true.

- "Done" means finished and checked. If something is written but not tested, say "written, not tested yet".
- Report what happened in this session: the commands you ran, the files you changed, the results you saw.
- For an agent or command that is still running, say it is running and what you last saw of it. Do not guess its result.
- If you do not know whether something has finished, say "I don't know yet". Do not stop to find out before the update: the user wants the answer now.
- After the update you may look. If the look changes the picture (something failed, something finished), tell the user in one line straight away.
- A test that was skipped or not run counts as not run. Say so.
- Say bad news plainly: a failed test, an agent that died, work that had to be redone. If you are already fixing it, it goes under "Running now". If you cannot fix it alone, it goes under "Stuck / need from you".
- Give the real count. "3 of 4 steps" is honest. "Almost done" hides the gap.

## The tracker

This session's task list is kept in a file, so a task is not lost when the conversation is compacted.

- **File:** `.claude/status/${CLAUDE_SESSION_ID}.md` in the project's main folder. The name is the session ID and nothing else, because one session can hold many tasks.
- **Older name.** If that file does not exist, but the folder has a file whose name ends with a dash and your session ID, that is this session's tracker under its older name. Rename it to the name above, change its first line to `# Tracker`, and keep every other line. If two such files exist, tell the user and change neither.
- If the name above still shows a `${...}` placeholder and not an ID, take the ID from the folder name in your scratchpad path, or run `echo $CLAUDE_CODE_SESSION_ID`. If you cannot get an ID, tell the user and leave the tracker alone. Do not guess.
- **After the four points, read the file and compare it with what you wrote.**
  - An open task in the file that your update missed: write one line to the user, "Also open in the tracker: ...". Write it as a message, as the next thing you produce after reading the file, before any other tool call.
  - Do not start a task you found only in the file until that line is on the screen. The user must hear about the task before you work on it.
  - Something you reported that the file does not have: add it.
- **The file is the truth, your memory is not.** Add lines, and move lines from one section to another. Never delete a line. A task the user dropped moves to "Dropped".
- **Write only what happened.** A line may say the user was told something only after you wrote that message. If you only thought it, it did not happen.
- Only this session's file. A file with another session's ID belongs to another session: do not read it for your update and do not change it.
- If you are a subagent, skip the tracker. Only the main session writes it.

If there is no file yet, create it from what you know. If the `.claude/status/` folder is new, also put a `.gitignore` file in it that holds the single line `*`, so git ignores the folder.

```
# Tracker

Session: <session ID>
Started: <date>

## Done
- <date> <task>

## Running now
- <task>

## Stuck / need from you
- <task>: <what is needed>

## Left
- <task>

## Dropped
- <date> <task>: <who dropped it and why>
```

## After the update

The update should not cost the user any progress, and it should not create work either.

- If there is work you can do now, pick it up where it stood, in the same turn. Do not wait for a reply.
- If one part is blocked, go on with the parts that are not.
- If you were only waiting for something that is running, such as a test run or an agent, go back to waiting: end the turn after the update and the tracker. Do not make up work to fill the time.
- Wait for the user when everything is finished, when the user told you to stop or pause, or when every remaining step needs something only the user can give. In that last case, point 3 says exactly what you need, as one clear question or request.
- Do not stop or restart running agents or commands because of the update.
- Do not start new work that nobody asked for.
- Messages you write later in the turn are normal progress notes. They do not replace the four points.

## Examples

**Stopped in the middle of work**

1. **Done:** Login page and its tests. 14 tests pass.
2. **Running now:** Two agents, both still running. One builds the customer list page. One writes the payment report.
3. **Stuck / need from you:** The price page. Should prices show with tax or without?
4. **Left:** Dashboard page. Full test run at the end.

The work then goes on with the dashboard page.

**Only waiting for a run**

1. **Done:** All four pages are built and committed.
2. **Running now:** The full test run, started 5 minutes ago. No result yet.
3. **Stuck / need from you:** Nothing.
4. **Left:** Merge the branch once the run is green.

Then end the turn: nothing can move until the run finishes.

**Everything finished**

1. **Done:** All four pages. 41 tests pass, 0 fail. Lint is clean.
2. **Running now:** Nothing.
3. **Stuck / need from you:** The commit. I need your OK first.
4. **Left:** Nothing.

Then wait: nothing can move without the user.

**No work yet**

No work has started in this session yet, so there is nothing to report.

## What this skill is not

- Not a report on other sessions or other people's work. It covers this session and the agents it started.
- Not a stand-up summary of past days.
- Not a full report. If the user wants more on one point, they will ask.

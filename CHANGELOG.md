# Changelog

Every release is listed here, newest first. Version numbers follow semantic versioning.

## 0.1.0 (not released yet)

First public version. An early release: read "Known limits" in the README.

- `/sitrep`: a status report on the session's own work, always as the same four points
  (Done, Running now, Stuck / need from you, Left), written before any tool is run.
- `/sitrep <topic>`: the same report for one topic.
- After the report the session goes back to the work, or back to waiting if it was only
  waiting for a run or an agent.
- A tracker file for each session, `.claude/status/<session id>.md`, that keeps the task
  list on disk. Lines are added or moved, never deleted.
- The tracker folder ignores itself in git.

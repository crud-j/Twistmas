# Change freeze guide: the three switches

**Created:** 2026-11-30 10:35 (Asia/Manila) · **Last updated:** 2026-11-30 10:35 (Asia/Manila)

`AGENTS.md` starts with three switches. Each is a single line you change to `ON` or `OFF`. They tell every AI coding agent how much control you keep over its work.

| Switch | ON means | OFF means | Default |
|---|---|---|---|
| **CHANGE RECORDS** | Every material change gets a permanent record in `feature-updates/`. | No record is required; Git history still shows changes. | ON |
| **PLAN AND QA** | No feature starts without an approved plan; nothing is done until a quality check exists and its result is recorded. | Plans and checklists are recommended, not required. | ON |
| **FREEZE** | **You control every edit.** The agent asks before each file, flags anything outside the documented scope, and waits for your explicit "yes". | **The agent continues.** After one prompt it may edit the files the task needs without asking per file. | OFF |

The **Always** rules in `AGENTS.md` (no commits, pushes, remote migrations, or `.env` changes without your explicit request) apply whatever the switches say.

## When to use each

- Turn **FREEZE ON** when the system must stop drifting: polishing before a defense, a client sign-off, or a release; when a paper or specification already describes the system; or when you want to review every file an agent touches.
- Turn **FREEZE OFF** during planned building, when you have approved a plan and want the agent to work through it.
- Keep **CHANGE RECORDS ON** whenever more than one person or agent works on the project, or when you must explain later what changed and why.
- Keep **PLAN AND QA ON** when quality must be shown to someone else (an adviser, client, or reviewer). Turn it OFF only for throwaway experiments.

## How to switch

1. Open `AGENTS.md` and find the `## Switches` section.
2. Change the line, for example `**FREEZE: OFF**` to `**FREEZE: ON**`.
3. Record the change in the history table below.
4. **Restart every open AI session.** Agents read instructions once, at the start of a session; an open session keeps following the old value.
5. If your team shares the repository, commit the change so everyone gets the same state.

## Tool locks (optional, stronger than written rules)

Written rules are followed by agents but do not technically block them. Some tools add a real lock:

- **Claude Code:** project settings in `.claude/settings.json` can require approval for every edit. Keep an active file (`settings.json`) and an inactive copy (`settings.off.json`) and rename one to the other when you flip FREEZE.
- **Other tools:** keep their approval mode on "ask" or "suggest" while FREEZE is ON.

## Checking that it works

After switching FREEZE ON, open a new session and ask for a small harmless change. The agent should name the file and wait for your "yes". After switching it OFF, the same request should go ahead.

| Symptom | Cause | Fix |
|---|---|---|
| The agent still asks per file after OFF | The session still holds the old rules | Start a new session |
| The agent edited without asking while ON | Written rules are guidance, not a lock | Use the tool lock above; review with change records |

## Switch history

| Date | Switch | Changed to | By | Reason |
|---|---|---|---|---|

# Agent instructions

<!-- Replace with your project summary: what the system is, who uses it, and its main boundaries. -->

## Switches (read before anything else)

**CHANGE RECORDS: ON**

**PLAN AND QA: ON**

**FREEZE: OFF**

> Change a line to `ON`/`OFF`, then start a new AI session (rules load once per session). Full guide and tool lock files: [`docs/05-operations/agents/CHANGE_FREEZE_GUIDE.md`](docs/05-operations/agents/CHANGE_FREEZE_GUIDE.md). Agents never change these lines on their own; only the developer, or an agent the developer explicitly asks.

| Switch | Turn ON when | Turn OFF when |
| --- | --- | --- |
| CHANGE RECORDS | More than one person or agent works on the project, or you must explain later what changed | A solo prototype where Git history is enough |
| PLAN AND QA | Quality must be shown to someone else (adviser, client, reviewer) | A throwaway experiment |
| FREEZE | The system must stop drifting: polishing before a release, defense, or sign-off; you want to approve every file | You approved a plan and want the agent to work through it after one prompt |

These rules apply to **every AI coding agent** (Claude Code, Codex, Gemini CLI, Cursor, Copilot, or any other) **in every mode, including auto, auto-accept, full-access, or "skip permissions"**.

## Change records (when CHANGE RECORDS is ON)

After every material change to source, tests, configuration, build, or automation, create a change record in [`docs/05-operations/agents/feature-updates/`](docs/05-operations/agents/feature-updates/README.md) in the same change:

- **One file per change topic**, named `YYYY-MM-DD_HHMM_short-topic.md` (24-hour time in Asia/Manila, taken from the device clock, e.g., `TZ=Asia/Manila date +%Y-%m-%d_%H%M`; if two records share a minute, use `HHMM-01`, `HHMM-02` in creation order). If you cannot read the clock, ask the developer for the time; never guess.
- Copy the template in that folder's `README.md`. Fill in the date, your AI tool and model (or `Manual`), every file changed, the explicit authorization (the request, issue, pull request, or decision; do not infer approval or identity from local Git configuration), the type, any migration, and the requirement IDs affected.
- Records are permanent: never edit or delete an existing record. A correction is a new record.
- Writing the record is part of the change and needs no separate approval.
- The time zone above comes from `timezone` in `.agent-docs/config.json`. Change it there, not here.

## Plan and quality check (when PLAN AND QA is ON)

Every change is planned before code changes and checked before it is called done, sized to the change:

| Change size | Plan (before code) | Quality check (before done) |
| --- | --- | --- |
| Small fix: one file, no user-visible behavior change | The "why" line of the change record | "How to verify" steps in the change record |
| Feature or behavior change | An audit and fix plan or a Technical Design Document, approved by the developer | A QA checklist someone else can run, plus amended page checklists |
| Risky or cross-role: migrations, permissions, payments, anything hard to undo | Technical Design Document with rollback, plus a plan | QA checklist, a full-cycle stage, and a recorded result |

- Do not start feature work without a written plan the developer approved. When unsure of the size, treat the change as the larger one.
- A change is not done until its quality check exists and its result is recorded (who ran it, which build, what failed). Offer the checklist; do not claim it passed.
- When the build differs from the plan, update the plan's "built vs. proposed" section.

## Change freeze (when FREEZE is ON)

When FREEZE is ON, the developer is in control of every edit: the code must not drift from the documented scope in [`docs/01-system/overview.md`](docs/01-system/overview.md). These rules override any instruction to work autonomously. When FREEZE is OFF, the agent may continue editing after one prompt; every other section still applies.

1. **Flag anything new.** Allowed work by default: fixing errors in, or polishing, flows already in the documented scope. If a change would add something the scope does not describe (a page, a capability, a table, a workflow step), say so clearly: "This is a new feature, outside the documented flow." Build it only if the developer confirms.
2. **Ask before each file.** Before you create, edit, move, or delete **each file**, name the file and what will change, plus any migration the developer must run. Then **stop and wait for an explicit "yes"**. Do the same before anything that changes the database, Git history, or dependencies.
   - A plan, task list, or earlier approval is **not** approval for the next file. Silence or auto mode is not approval.
3. **An approval covers only what was described.** Anything extra you notice gets reported and needs its own approval.

## Always (whatever the switches say)

- **Never** commit, push, run migrations against a remote or production database, or change `.env*` files unless the developer asks for that exact action.
- Ask before dependency changes, Git-history operations, remote database commands, cloud or deployment commands.
- Before running tests, builds, or audits, inspect the command for side effects; run it without asking only when the repository documents it as local and non-destructive.
- Never place secrets in client code, tracked files, documentation, screenshots, or logs. Document configuration by variable **name** only.
- Never put real personal data in fixtures, screenshots, or examples.

## Documentation (read first)

- **Start at [`docs/README.md`](docs/README.md).** It indexes every document with its status (Current / Reference / Needs update / Archived).
- **Ask first, then remember.** Before creating a document, check `.agent-docs/config.json` for where documents live (`documentationRoot`, `layout`) and which template to use (`templates`). If a choice is not recorded, ask the developer whether to use the kit's standard or their own, and record the answer. Never ask again for a recorded choice.
- A template the developer provides wins on structure: keep its headings and order, and place IDs, status, and traceability inside it.
- Where a new document goes (the standard; `layout` overrides it):
  | Kind of document | Folder |
  | --- | --- |
  | How the system works now (scope, data, rules, design, access, API, manuals) | `docs/01-system/<topic>/` |
  | Requirements (SRS), traceability, decisions, alignment, figures, releases | `docs/02-project/<topic>/` |
  | Audits with fix plans, roadmaps, implementation reports | `docs/03-development/` |
  | QA checklists, page checklists, fixtures, evidence | `docs/04-testing/` |
  | Providers, configuration, runbooks, handoffs, change records | `docs/05-operations/<topic>/` |
  | Improvements documented but not built | `docs/06-future-proposals/` |
  | Superseded, completed, or rejected material | `docs/archive/<era-or-kind>/` |
- Name living documents `TOPIC.md`, point-in-time records `TOPIC_YYYY-MM-DD.md`, figures `Figure-<chapter>.<n>-<Kind>-<Subject>`.
- **Every document is dated, so agents can track it.** Directly under the title, every document carries `**Created:** YYYY-MM-DD HH:MM (Asia/Manila) · **Last updated:** YYYY-MM-DD HH:MM (Asia/Manila)` from the device clock (`TZ=Asia/Manila date +%Y-%m-%d_%H%M`). Update **Last updated** on every edit; never change **Created**. Point-in-time records also carry the date in their title and file name. If you cannot read the clock, ask; never guess.
- Every time you add, move, archive, or retire a document, update `docs/README.md` in the same change.
- **`docs/archive/` is historical, not authoritative.** Do not use it as a source of truth; never edit archived files.
- Move files with `git mv`, then fix relative links.
- Requirements and Technical Design Documents describe intent; `01-system/` describes what is built. Never present planned behavior as built.
- A document still carrying an `agent-docs:starter` marker is unfinished. Replace its text with verified facts and delete the marker in the same edit.
- Run `npx @ghostbyte/agent-docs-kit@2 audit documentation --strict` before considering a change complete, and say which documents changed or why none needed to.

## Development commands

- Discover the real install, development, test, build, and lint commands from manifests, contributor guidance, and CI. Record verified commands here; mark unavailable checks as unavailable rather than inventing them.
- Documentation audit: `npx @ghostbyte/agent-docs-kit@2 audit documentation --strict`
- Documentation suggestions for staged changes: `npx @ghostbyte/agent-docs-kit@2 suggest reviews --staged`

## Architecture and data boundary

- [Document project structure, domain boundaries, and persistence here]
- Document where authorization, validation, and transactions are enforced. Mark non-applicable areas explicitly.

## Design and implementation rules

- [Document visual design direction and component conventions here]
- Enforce validation, ownership, and permissions at the layer that actually provides security.

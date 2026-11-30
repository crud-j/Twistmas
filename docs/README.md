# Project documentation

**Created:** 2026-11-30 10:35 (Asia/Manila) · **Last updated:** 2026-11-30 10:38 (Asia/Manila)

This folder is the maintained project record. Start here: every document is listed below with its status. **Agents and contributors: update this index in the same change whenever a document is added, moved, archived, or retired.**

## Status legend

- **Current**: matches the system as of the date shown and is authoritative.
- **Reference**: accurate in principle and still useful, but not the primary source.
- **Needs update**: still the right place for the topic, but parts are out of date; trust the code until it is fixed.
- **Archived**: historical only (see `archive/README.md`).

Mark the one document a reader should open first in a busy area as **Current: start here**.

## Where a new document goes

| Kind of document | Folder | Naming |
|---|---|---|
| How the system works now | `01-system/<topic>/` | `TOPIC.md` |
| Requirements (SRS) and traceability | `02-project/requirements/` | `SRS.md`, `TRACEABILITY_MATRIX.md` |
| Decisions, alignment audits, presentation, figures, releases | `02-project/<topic>/` | `TOPIC_YYYY-MM-DD.md` |
| Audits with fix plans, roadmaps, implementation reports | `03-development/` | `TOPIC_YYYY-MM-DD.md` |
| QA checklists, page checklists, fixtures, evidence | `04-testing/` | `TOPIC_YYYY-MM-DD.md` |
| Providers, configuration, runbooks, handoffs, change records | `05-operations/<topic>/` | `TOPIC.md` |
| Improvements documented but not built | `06-future-proposals/` | `TOPIC_YYYY-MM-DD.md` |
| Superseded, completed, or rejected | `archive/<era-or-kind>/` | keep the original name |

This layout is the kit's standard, not a requirement. To keep any document type elsewhere, record it under `layout` in `.agent-docs/config.json`; to use your own template, record it under `templates`.

## Getting started

1. Replace the starter text in `01-system/overview.md`, `02-project/README.md`, and `05-operations/README.md` with verified facts, then delete each `agent-docs:starter` marker. The strict audit fails until you do.
2. Ask your AI agent to use the manage-project-docs skill, or create documents yourself: `npx @ghostbyte/agent-docs-kit@2 template list`.
3. Check: `npx @ghostbyte/agent-docs-kit@2 audit documentation --strict`
4. Any time: `npx @ghostbyte/agent-docs-kit@2 next` shows the next step. `npx @ghostbyte/agent-docs-kit@2 prompts` lists ready-made agent prompts.

## Maintain documentation with every change

1. Inspect the changed behavior, configuration, tests, and dependencies.
2. Update only the affected documents, from evidence. Label planned behavior as planned.
3. Run the strict documentation audit.
4. In the change summary, list the documents updated or say why none needed to change.

`AGENTS.md` carries the same rules for AI agents. It does not run by itself: an agent must be active and loaded in this repository.

## Index

### 01 · System

| Document | Status | Notes |
|---|---|---|
| [Master Architecture](01-system/design/twistmas-master-architecture.md) | Current: start here | Planned architecture (intent; nothing built yet). |
| [overview.md](01-system/overview.md) | Current | System boundary, roles, dependencies and scope; all planned. |

### 02 · Project

| Document | Status | Notes |
|---|---|---|
| [README.md](02-project/README.md) | Current | Status, Phase 0 to 7 milestones, open items. |

### 03 · Development

| Document | Status | Notes |
|---|---|---|
| [README.md](03-development/README.md) | Current | What belongs in this area. |

### 04 · Testing

| Document | Status | Notes |
|---|---|---|
| [README.md](04-testing/README.md) | Current | What belongs in this area. |
| [page-checklists/](04-testing/page-checklists/README.md) | Current | Rules for per-page checklists. |

### 05 · Operations

| Document | Status | Notes |
|---|---|---|
| [README.md](05-operations/README.md) | Current | Planned environments, pipeline, scheduled jobs, secret rules. |
| [Change freeze guide](05-operations/agents/CHANGE_FREEZE_GUIDE.md) | Current | The three switches in AGENTS.md. |
| [Change records](05-operations/agents/feature-updates/README.md) | Current | One permanent record per change. |

### 06 · Future proposals

| Document | Status | Notes |
|---|---|---|
| [README.md](06-future-proposals/README.md) | Current | Priority scale and status legend. |

### Archive

See [archive/README.md](archive/README.md).

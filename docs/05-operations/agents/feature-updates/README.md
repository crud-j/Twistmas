# Feature updates and change records

**Created:** 2026-11-30 10:35 (Asia/Manila) · **Last updated:** 2026-11-30 10:35 (Asia/Manila)

Permanent change records, written while **CHANGE RECORDS** is ON in `AGENTS.md`.

## Naming

`YYYY-MM-DD_HHMM_short-topic.md`

- 24-hour time in Asia/Manila, read from the device clock with `TZ=Asia/Manila date +%Y-%m-%d_%H%M`.
- The time zone comes from `timezone` in `.agent-docs/config.json`. Change it there; this file is regenerated from it.
- Two records in the same minute: `HHMM-01`, `HHMM-02`, in creation order.
- Never edit or delete a record. A correction is a new record that links the earlier one.

Create one with `npx @ghostbyte/agent-docs-kit@2 template create change --name short-topic`, or copy the template below.

## Template

```markdown
# Short title

- **Date:** YYYY-MM-DD HH:MM (Asia/Manila)
- **AI tool:** [tool and model, or Manual]
- **Files changed:** `path/to/file`
- **Authorization:** [explicit request, issue, pull request, or decision]
- **Type:** [Fix | Polish | Feature | New feature (approved outside the documented flow)]
- **Migration:** [file and whether applied, or None]
- **Requirements:** [FR/NFR IDs, or None]

## What changed and why

## How to verify

## Validation evidence
```

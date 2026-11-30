# Project

**Created:** 2026-11-30 10:35 (Asia/Manila) · **Last updated:** 2026-11-30 10:38 (Asia/Manila)

Requirements, decisions, milestones and delivery status for Twistmas.

## Current status (2026-11-30)

Pre-code. Phase 0 (Foundation) has not started. The plan is in the [Master Architecture](../01-system/design/twistmas-master-architecture.md).

"Start today" checklist from the architecture doc, checked against the repository:

| Task | Architecture doc says | Repository shows |
| --- | --- | --- |
| Create the GitHub repo and pnpm workspace (`apps/mobile`, `packages/shared`, `supabase/`) | Done | Repo exists; workspace and folders not created yet |
| Create Supabase projects for staging and production; enable Apple, Google and email sign-in | Not done | No evidence |
| Create the Expo app and EAS project; set bundle IDs and the `twistmas://` scheme | Not done | No evidence |
| Add the fonts, `tokens.ts` and the first traced SVGs | Not done | Font files present in `fonts/`; no `tokens.ts` or SVGs |
| Write the first migration (profiles, groups, memberships) with RLS and a pgTAP test | Not done | No evidence |

## Milestones (planned)

Phases 0 to 5 are the MVP. Each ends at a check that can be demoed on a real phone.

| Phase | Scope | Done when | Status |
| --- | --- | --- | --- |
| 0 · Foundation | Monorepo, Expo app with Expo Router, tokens and fonts, UI kit, Supabase auth and profiles, CI, Sentry and PostHog with scrubbing | Sign in with Apple, Google or email, set a name and avatar, land on the empty Home on both platforms | Not started |
| 1 · Exchange core | Groups, memberships, invitations, deep links and QR, lobby with Realtime roster, rules, wishlist with photos | 3 test accounts can create, join by code and link, and fill wishlists; RLS tests pass | Not started |
| 2 · Fair draw | Pairing rules, `run-draw` with the matcher, `get-my-assignment`, sealed-envelope reveal, recipient wishlist, draw push | 10,000-run draw test passes; impossible rules show the paused screen; pgTAP proves no one can read the assignment table | Not started |
| 3 · Mystery | Scheduled clues, clue trail, daily guesses, Elf chat over broadcast channels, reports and blocks, rate limits | A full week of clues and guesses runs on staging with time zones tested; no payload contains a giver id | Not started |
| 4 · Celebration | Countdown, notification settings and quiet hours, unlock job, shake or tap to open, scratch or tap Santa reveal, time capsule | A staged group unlocks on server time; every motion step has a working tap fallback | Not started |
| 5 · Memories | Recap generation, Wrapped stories, share images with consent, archive, duplicate for next year, account deletion and export | MVP release candidate goes to TestFlight and Play internal testing | Not started |
| 6 · Party mode (post-MVP) | Steal or Swap turn engine, chaos cards, live game channel | Not defined | Not started |
| 7 · Challenges (post-MVP) | Photo and trivia challenges, moderation, opt-in leaderboard | Not defined | Not started |

## Requirements

No Software Requirements Specification yet. The architecture doc refers to a separate "blueprint" (screens, error screens, wording, privacy section 20) that is not in this repository.

## Decisions

No decision records yet. The architecture doc makes one major decision, Supabase instead of Firebase (reason: the core data is relational and secret), which is a candidate for the first record in `decisions/`.

## Open items

| Item | Owner |
| --- | --- |
| Add the blueprint to the repository, or link to where it lives | @Jom |
| Record the Supabase-over-Firebase choice as a decision record | @Jom |
| Correct the architecture doc's checklist, or create the pnpm workspace | @Jom |

## Standard locations

`requirements/SRS.md` and `requirements/TRACEABILITY_MATRIX.md`, `decisions/`, `alignment/`, `presentation/`, `figures/`, `releases/`.

# System overview

**Created:** 2026-11-30 10:35 (Asia/Manila) · **Last updated:** 2026-11-30 10:38 (Asia/Manila)

Status: Current (pre-code: everything below is **planned**, nothing is built yet)

Twistmas is a mobile gift-exchange app. A group runs a secret draw, members give each other anonymous clues and make a daily guess about who their Santa is, chat through a masked "Elf" thread, and on exchange day unwrap their gift and see who their Santa was. Afterwards the group gets a "Wrapped" recap.

## Build status

| Item | State | Evidence |
| --- | --- | --- |
| App code (`apps/mobile`) | Not started | Not present in the repository on 2026-11-30 |
| Shared package (`packages/shared`) | Not started | Not present |
| Backend (`supabase/` migrations and functions) | Not started | Not present |
| Workspace (`package.json`, `pnpm-workspace.yaml`) | Not started | Not present |
| Fonts | Files present | `fonts/` (Bricolage Grotesque, Plus Jakarta Sans and others) |
| Architecture | Written | [Master Architecture](design/twistmas-master-architecture.md) |

Until code exists, this page describes intent. Update each section to "built" only when code, configuration or tests support it.

## Users and roles (planned)

| Role | What they do |
| --- | --- |
| Organizer | Creates the group, sets budget and pairing rules, invites members, starts the draw. Cannot see who drew whom. |
| Participant | Joins by code or link, keeps a wishlist, sees only their own recipient, sends clues, guesses their Santa once a day, chats through Elf threads, unwraps on exchange day. |
| Outsider | Anyone not in the group. Can only preview an invite. |
| Support staff | No routine access to secrets. Reading the `private` schema needs a logged, two-person break-glass procedure. |

## Planned architecture

- **One app:** Expo (React Native, TypeScript), Expo Router, TanStack Query and Zustand.
- **One backend:** Supabase. Postgres with row-level security, Edge Functions (Deno), Realtime, Storage (private buckets) and pg_cron scheduled jobs.
- **Push:** Expo Push Service, delivering through APNs and FCM.
- **Modular monolith** split into modules: Identity, Groups, Exchange, Wishlist, Mystery, Messaging, Event, Media, Notifications, Recap, Safety, and Game (later). No microservices.
- **Writes that matter** (join, draw, clue, guess, unlock, game moves) go through Edge Functions with server-side checks and idempotency keys. Simple reads and edits to your own rows go straight to Postgres under row-level security.
- **Time lives on the server:** unlocks, clue delivery and reminders run on server time in the group's time zone.

## Trust boundaries (planned)

- Postgres has two schemas. `public` is readable by the app under row-level security. `private` (assignments, clues, guesses, Elf threads, messages, reveals, time capsules, reports, audit log) has no grants for client roles; only Edge Functions using the service role can reach it.
- The service-role key lives only in Edge Function secrets. The app ships only the anon key.
- A recipient never receives a giver id. Clues and messages carry a per-thread alias instead.
- No secret (assignments, clue text, message text) goes into logs, Sentry, PostHog or lock-screen push text.

## External dependencies (planned)

| Dependency | Role |
| --- | --- |
| Supabase | Auth, database, functions, realtime, storage, scheduling |
| Expo and EAS | App framework; Build, Submit and Update for releases |
| Apple, Google, email magic link | Sign-in methods through Supabase Auth |
| APNs and FCM (through Expo Push) | Push notifications |
| Sentry | Crash reporting, with scrubbing |
| PostHog | Product analytics, with property filters |
| GitHub Actions | CI and deployment pipeline |

## Scope

- **MVP (in scope):** Phases 0 to 5, from foundation through exchange core, fair draw, mystery, celebration and memories. See [Project](../02-project/README.md) for milestones.
- **After the MVP:** Phase 6 Party mode (Steal or Swap turn engine) and Phase 7 Challenges.
- **Out of scope:** microservices. Firebase is recorded only as a fallback option, not the plan.

## Authoritative sources

| Topic | Source |
| --- | --- |
| Architecture, data model, functions, security, build order | [design/twistmas-master-architecture.md](design/twistmas-master-architecture.md) |
| Built behavior | None yet; code does not exist |

## Open items

| Item | Owner |
| --- | --- |
| Set up the pnpm workspace (`apps/mobile`, `packages/shared`, `supabase/`). The architecture doc ticks this as done, but the repository does not contain it yet. | @Jom |
| Replace "planned" with "built" in this page as each phase lands | @Jom |

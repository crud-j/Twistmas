# Twistmas — Master Architecture

Nov 30, 2026 · @Jom

## Overview

Twistmas ships as one Expo (React Native + TypeScript) app on a Supabase backend: Postgres with row-level security, Edge Functions, Realtime, Storage and scheduled jobs. Push goes through Expo Push to APNs and FCM. This doc picks Supabase over the blueprint's Firebase option because the core of the product is relational and secret: who drew whom, guess limits per day, and later turn-based game state. Postgres can lock the assignment table away from every client, enforce rules in SQL, and keep an audit trail without extra services.

Five principles drive every decision below:

1. **The server owns every secret.** Assignments, clue senders and Elf identities never reach a client that isn't entitled to them. No client query can read the assignment table, not even the organizer's.
2. **One app, one database, a handful of functions.** A modular monolith split by the blueprint's modules (Identity, Groups, Exchange, Wishlist, Mystery, Messaging, Event, Media, Notifications, Recap, Safety, Game later). No microservices.
3. **Writes that matter go through functions.** Joining, drawing, sending clues, guessing, unlocking and game moves are Edge Functions with server-side checks and idempotency keys. Simple reads and own-row edits use the database directly under row-level security.
4. **Time lives on the server.** Unlocks, clue delivery and reminders run on server time in the group's time zone, never the phone's clock.
5. **Nothing secret in logs, analytics or push text.** Lock-screen notifications never name a recipient or a Santa.

**Stack at a glance:** Expo SDK + Expo Router · TanStack Query + Zustand · Reanimated, Lottie and react-native-svg · Supabase Auth, Postgres, Edge Functions (Deno), Realtime, Storage, pg\_cron · Expo Push (APNs/FCM) · EAS Build, Submit and Update · Sentry and PostHog with privacy filters.

## System diagram

&#91;embedded content: Twistmas system architecture · app, Supabase services, push\]

The app reads ordinary data directly under row-level security, but every secret (who drew whom, who sent a clue, who is behind an Elf) sits in the private schema, which only Edge Functions and scheduled jobs can reach.

## Tech stack

Every layer uses one well-supported tool, chosen to keep the MVP to one codebase and one backend.

| Layer | Choice | Why |
| --- | --- | --- |
| App framework | Expo (managed workflow) + React Native + TypeScript (strict) | One codebase for iOS and Android; the blueprint's recommendation |
| Navigation | Expo Router | File-based routes; deep links for invites (`/join/[code]`) come free |
| Server state | TanStack Query | Caching, retries, offline queue, optimistic updates |
| Client state | Zustand | Small UI-only state: wizard drafts, hide-name toggle, reduced motion |
| Forms and validation | React Hook Form + Zod | One Zod schema per payload, shared by the app and Edge Functions |
| Animation | Reanimated + Lottie | Lid pop, shake, scratch and confetti; a tap fallback everywhere |
| Graphics | react-native-svg + react-native-svg-transformer | Traced SVG assets imported as components |
| Icons | phosphor-react-native | Line icons from the asset doc; Regular weight, fill when active |
| Device APIs | expo-sensors, expo-haptics, expo-audio, expo-image-picker, expo-secure-store, expo-notifications | Shake, haptics, voice notes, photos, tokens, push |
| Auth | Supabase Auth: Sign in with Apple, Google, email magic link | Matches the sign-in screen |
| Database | Supabase Postgres + row-level security | Relational rules, constraints and a locked private schema |
| Server logic | Supabase Edge Functions (Deno, TypeScript) | Draw, clues, guesses, messages, unlock, recap |
| Realtime | Supabase Realtime (Postgres changes + broadcast) | Lobby roster, chat, live game turns |
| Scheduling | pg\_cron + pg\_net calling Edge Functions | Clue delivery, reminders, event unlock, invite expiry |
| Files | Supabase Storage, private buckets, signed URLs | Wishlist photos, voice notes, challenge photos |
| Push | Expo Push Service (APNs and FCM underneath) | One API for both platforms |
| Builds and releases | EAS Build, EAS Submit, EAS Update | Store builds and over-the-air JS updates |
| Monitoring | Sentry (crashes) + PostHog (product analytics) | Both with scrubbing so no secrets leave the device |
| Testing | Jest + React Native Testing Library, Maestro for end-to-end, pgTAP for database rules | Covers UI, flows and the privacy rules |
| Repo | pnpm workspaces monorepo | Shares types and schemas between app and functions |

Firebase stays a valid fallback if your team already knows it. The module boundaries, function list and privacy rules below carry over unchanged; only the storage layer differs.

## Data model

Tables live in two Postgres schemas. `public` is readable by the app under row-level security (RLS). `private` has no grants for client roles at all; only Edge Functions using the service role can touch it. Anything that could reveal who drew whom lives in `private`.

| Table | Schema | Key fields | Who can read |
| --- | --- | --- | --- |
| profiles | public | id (= auth user), display\_name, avatar\_key, favorite\_treat, prefs jsonb | Self; members of a shared group see name and avatar |
| groups | public | id, name, cover\_key, organizer\_id, type, exchange\_at, time\_zone, status, budget\_min, budget\_max, currency, rules jsonb | Members |
| memberships | public | group\_id, user\_id, role (organizer, participant), status, wishlist\_ready, joined\_at | Members of that group |
| invitations | public | id, group\_id, code, expires\_at, status, created\_by | Organizer; joiners only through `join-group` |
| join\_requests | public | group\_id, user\_id, status | Organizer and the requester |
| pairing\_rules | public | group\_id, user\_a, user\_b, kind (skip, skip-both) | Organizer |
| wishlist\_items | public | id, group\_id, owner\_id, title, url, note, media\_key, position | Owner always; the owner's giver only through `get-recipient-wishlist` |
| draws | public | id, group\_id, version, status, constraint\_snapshot, created\_at | Members see status only |
| assignments | private | draw\_id, giver\_id, recipient\_id | Edge Functions only |
| clues | private | id, group\_id, giver\_id, recipient\_id, type, content, media\_key, deliver\_at, status | Recipient reads delivered clues through `get-clues`; giver reads own sent clues |
| guesses | private | group\_id, user\_id, target\_id, guessed\_on, result | Guesser through `get-my-guesses` |
| elf\_threads | private | id, group\_id, giver\_id, recipient\_id | Each side through `get-elf-threads`, with the Santa side masked |
| messages | private | id, thread\_id, sender\_id, body, status, created\_at | Thread participants through functions; Realtime sends masked copies |
| events | public | group\_id, unlock\_at, status, reveal\_mode | Members |
| reveals | private | group\_id, user\_id, gift\_opened\_at, santa\_revealed\_at | Self |
| time\_capsules | private | id, group\_id, from\_id, to\_id, media\_key, status | Sender; recipient after unlock |
| notifications | public | id, user\_id, kind, group\_id, payload jsonb (no secrets), read\_at | Self |
| push\_tokens | public | user\_id, token, platform, updated\_at | Self (write only) |
| reports | private | id, reporter\_id, target\_type, target\_id, reason, status | Safety staff only |
| blocks | public | blocker\_id, blocked\_ref, group\_id | Self |
| recaps | public | group\_id, generated\_at, cards jsonb, share\_state | Members after the event |
| game\_sessions, game\_moves (later) | public | group\_id, mode, state, turn\_order, current\_turn; session\_id, actor\_id, move, created\_at | Members in the session |
| challenges, submissions (later) | public | group\_id, type, prompt, points; challenge\_id, user\_id, media\_key, consent, status | Members; media through signed URLs |
| audit\_log | private | id, actor\_id, action, group\_id, created\_at, meta (no secrets) | Admins only |

Three rules hold across the model:

- **Identity is masked at the edge.** A recipient never receives a `giver_id`; clue and message payloads carry a per-thread alias instead.
- **Rules freeze at the draw.** A trigger blocks changes to members, budget and pairing rules once a draw is `complete`.
- **Deletes cascade from the user.** Account deletion removes profiles, items, media and messages, and replaces names in archives with "Former member".

## Secure draw and anonymity

The draw runs once, inside one database transaction, in an Edge Function the organizer can start but never see into. Each giver can then fetch exactly one row: their own.

`run-draw` (organizer only):

1. Check the caller is the group's organizer and the group status is `ready_to_draw`.
2. Lock the group row, then load active members and pairing rules.
3. Reject with `DRAW_TOO_FEW` below 3 members.
4. Build the allowed-pairs graph (no self, no skip rules) and search for one valid assignment where everyone gives once and receives once, with a randomized backtracking matcher seeded from `crypto.getRandomValues`. If none exists, return `DRAW_CONSTRAINTS_IMPOSSIBLE` with the member who has no options. That is the "These rules can't all work" screen; nothing is written and nobody is notified.
5. In the same transaction: insert `draws` (version 1, status `complete`, constraint snapshot), insert `private.assignments`, freeze the rules, set the group status to `mystery`, and write an audit row without pairs.
6. After commit, queue one push per member: "Your draw is ready."

`get-my-assignment` returns only the caller's recipient (name, avatar, wishlist-ready flag) and caches nothing on the server side.

**Re-draws.** Allowed only before any recipient has opened their envelope, or by an explicit organizer reset that wipes clues, guesses and threads for that group and bumps `draws.version`. Late joiners after the draw go to `join_requests`; existing pairs never change.

**How anonymity holds for clues, chat and guesses:**

- Every Santa appears to their recipient as the same eye avatar and the label "Your Santa". Functions return `thread_id` and `alias`, never `giver_id`.
- Realtime chat uses a broadcast channel per thread named by a random `thread_id`. Functions publish masked payloads to it; clients never subscribe to raw table changes on `messages`.
- `submit-guess` checks one guess per local day in the group's time zone (unique index on `user_id, group_id, guessed_on`). A wrong guess returns `NOT_THIS_TIME` with no hint. A right guess is stored and returns the same neutral "sealed" state, so a result can't leak early; it is shown at the reveal.
- The organizer gets no backdoor. Support staff need a logged, two-person break-glass procedure to read `private` tables.

**Reveal on exchange day.** At `unlock_at`, a cron job flips `events.status` to `unlocked`. `get-reveal` then returns the caller's gift message, time capsule (signed URL) and Santa's name, and records `santa_revealed_at`.

## Server functions and API

Every high-impact action is an Edge Function called with the user's JWT, validated with a shared Zod schema, and made idempotent with an `Idempotency-Key` header. Errors come back as structured codes the app maps to the blueprint's specific error screens.

| Function | Module | Does | Main error codes |
| --- | --- | --- | --- |
| create-group | Groups | Creates group, organizer membership, invite code | VALIDATION |
| update-group-rules | Groups | Organizer edits before the draw | RULES\_LOCKED, NOT\_ORGANIZER |
| create-invite | Groups | New code, link and QR payload | NOT\_ORGANIZER |
| preview-invite | Groups | Group card for the join preview, no member list | INVITE\_EXPIRED, INVITE\_INVALID |
| join-group | Groups | Adds membership, or a join request after the draw | ALREADY\_DRAWN, GROUP\_FULL |
| remove-member, leave-group | Groups | Membership changes before the draw | RULES\_LOCKED |
| upsert-wishlist-item, reorder-wishlist | Wishlist | Own items, max 10 | LIMIT\_REACHED |
| get-recipient-wishlist | Wishlist | The caller's recipient's items | NOT\_YOUR\_RECIPIENT |
| nudge-recipient | Wishlist | Anonymous "add ideas" push, rate-limited | RATE\_LIMITED |
| run-draw | Exchange | Secure draw (see above) | DRAW\_TOO\_FEW, DRAW\_CONSTRAINTS\_IMPOSSIBLE |
| get-my-assignment | Exchange | The caller's recipient | NOT\_DRAWN |
| send-clue | Mystery | Validates, stores, schedules or delivers now | CLUE\_LIMIT, RATE\_LIMITED |
| get-clues | Mystery | Delivered clues, masked sender | — |
| submit-guess, get-my-guesses | Mystery | Daily guess and history | GUESS\_USED\_TODAY, NOT\_THIS\_TIME |
| get-elf-threads, send-elf-message | Messaging | Both threads, masked; send with moderation check | BLOCKED, RATE\_LIMITED |
| report-content, block-thread | Safety | Report or block without revealing identity | — |
| create-upload-url | Media | Signed upload URL for photos and voice notes | FILE\_TOO\_LARGE |
| save-time-capsule | Event | Links a voice note to the recipient | EVENT\_LOCKED |
| get-reveal, complete-reveal | Event | Gift message, time capsule and Santa after unlock | NOT\_UNLOCKED |
| generate-recap, get-recap | Recap | Wrapped cards from aggregate counts only | NOT\_ENDED |
| duplicate-group | Groups | Copies members, rules and cover into next year | — |
| delete-account, export-my-data | Identity | Lifecycle and data export | — |
| start-game, game-action (later) | Game | Server-authoritative turns, steals and chaos cards | NOT\_YOUR\_TURN, GIFT\_LOCKED |

Simple reads (my groups, group detail, members, my wishlist, notifications) go straight to Postgres through supabase-js under RLS. No function is needed for those.

**Realtime channels:**

- `group:{id}` gets Postgres changes on `memberships`, `groups` and `events`, for the lobby roster, readiness and phase.
- `thread:{thread_id}` gets broadcast-only masked Elf messages and typing state.
- `game:{session_id}` (later) gets broadcast turn state from `game-action`.

**Scheduled jobs** (pg\_cron, every minute unless noted):

| Job | What it does |
| --- | --- |
| deliver-due-clues | Sends clues whose `deliver_at` has passed and pushes "A clue has arrived." |
| unlock-events | Flips events at `unlock_at` and pushes "It's time to open your gift." |
| milestone-reminders (hourly) | Wishlist deadline, a week out, the day before; respects quiet hours |
| expire-invites (hourly) | Marks expired codes |
| generate-recaps (hourly) | Builds Wrapped a set time after the event and pushes "Your Twistmas Wrapped is ready." |
| purge-media (daily) | Applies the retention policy to voice notes and challenge photos |

**Push rules:** sent through Expo Push from a single `notify` helper that reads each user's per-group settings and quiet hours, uses only the blueprint's generic wording, and prunes tokens Expo reports as invalid. Delivery is best-effort; every screen still works with push turned off.

## App structure

One pnpm monorepo holds the app, the backend and the code they share, so a Zod schema or an error code is defined once.

```
twistmas/
  apps/mobile/                 Expo app
    app/                       Expo Router routes
      (onboarding)/welcome.tsx, sign-in.tsx, profile.tsx, notifications.tsx
      (tabs)/index.tsx         Home
      (tabs)/groups.tsx, activity.tsx, past.tsx, profile.tsx
      group/[id]/index.tsx     Group overview
      group/[id]/lobby.tsx, rules.tsx, invite.tsx, draw.tsx
      group/[id]/reveal-recipient.tsx, wishlist.tsx, recipient-wishlist.tsx
      group/[id]/clues/index.tsx, clues/new.tsx, clues/[clueId].tsx
      group/[id]/guess.tsx, countdown.tsx, time-capsule.tsx
      group/[id]/unwrap.tsx, santa.tsx, wrapped.tsx
      group/[id]/game/...      later
      elf/[threadId].tsx
      create/basics.tsx, create/rules.tsx, create/invite.tsx
      join/[code].tsx          deep link: twistmas://join/BRKD-2412
      settings/notifications.tsx, accessibility.tsx, privacy.tsx
    src/
      features/<module>/       api.ts (TanStack Query hooks), components/, screens logic
      ui/                      Button, Pill, Card, Chip, Toggle, Field, TabBar, Sheet
      motifs/                  PeekBand, RibbonTimeline, WrappedTile, Peek (animated)
      assets/svg/              traced tw_*.svg, imported as components
      theme/                   tokens.ts
      lib/                     supabase client, push, haptics, motion, analytics
  packages/shared/             Zod schemas, error codes, types generated from the database
  supabase/
    migrations/                SQL: tables, RLS policies, triggers, cron jobs
    functions/<name>/index.ts  Edge Functions
    functions/_shared/         auth guard, notify helper, draw matcher
    tests/                     pgTAP privacy tests
```

**State:** TanStack Query owns everything from the server, with keys like `['group', id]` and `['clues', groupId]`, persisted to storage for offline reads. Writes queue while offline and replay with their idempotency keys. Zustand owns only local UI state.

**Design tokens** (`theme/tokens.ts`), taken from the locked Design DNA:

| Token | Value |
| --- | --- |
| color.paper / surface / cream / ink / body | #FFF9F1 / #FFFFFF / #FCF0DF / #191919 / #6B6259 |
| color.red / pine / gold | #DD2719 / #1E5A45 / #F2B33D |
| radius | 12 / 20 / 28, pill 999 |
| button.height | 56 |
| type.display | Bricolage Grotesque ExtraBold, tracking −2% |
| type.body | Plus Jakarta Sans 400/500/600, tabular numbers for counts |
| motion | Respect the system reduce-motion setting plus the in-app toggle; every shake or scratch has a tap fallback |

**Asset pipeline:** generate PNGs with the asset-prompt doc, trace each to SVG, then run SVGO and save as `assets/svg/tw_<name>.svg`. react-native-svg-transformer imports them as components. Peek's lid, body, band and eyes stay separate layers so Reanimated can animate the lid pop and blink. The app icon and splash use the original icon PNG through `app.config.ts`.

## Security, testing and releases

Privacy tests block every merge: if any client role can read who drew whom, the build fails.

**Security:**

- RLS is on for every `public` table, with policies written as `is_member(group_id)` and `is_organizer(group_id)` helper functions. The `private` schema has no grants to `anon` or `authenticated`.
- The service-role key lives only in Edge Function secrets, never in the app or the repo. The app ships only the anon key.
- Session tokens are stored in expo-secure-store.
- Rate limits apply per user on clues, messages, nudges, guesses and reports, enforced in functions with a counters table.
- Uploads go through signed URLs to private buckets. Each file is checked for size and type, and served back through short-lived signed URLs.
- Messages and clues are screened for profanity and personal information before they are stored; reports go to a moderation queue.
- Logs, Sentry and PostHog never carry assignment ids, message text or clue text. Sentry's `beforeSend` and PostHog property filters scrub them.
- Account deletion and data export cover the privacy requirements in blueprint section 20.

**Testing:**

| Layer | Tool | Must cover |
| --- | --- | --- |
| Database rules | pgTAP | A participant, an organizer and an outsider each try to read assignments, clues, guesses and messages, and all fail |
| Draw logic | Deno test | Thousands of random groups with rules: no self-draws, every rule respected, impossible rule sets detected |
| Functions | Deno test with a local Supabase | Error codes, idempotency, rate limits, the day boundary in the group's time zone |
| UI | Jest + React Native Testing Library | Each screen's empty, loading, error, offline and success states |
| End to end | Maestro | Create, invite, join, wishlist, draw, reveal, clue, guess, unwrap on both platforms |
| Accessibility | Manual pass + Maestro | Screen reader labels, large text, reduce-motion fallbacks |

**Environments:** `local` (Supabase CLI and Expo Go or a dev build), `staging` (its own Supabase project, an EAS `preview` channel and internal testers) and `production` (separate project, EAS `production` channel). Database changes ship only as migrations.

**Pipeline (GitHub Actions):**

1. On every pull request: typecheck, lint, unit tests, pgTAP and function tests against a throwaway local Supabase.
2. On merge to `main`: apply migrations and deploy functions to staging, then publish an EAS Update to the preview channel.
3. On a release tag: apply migrations to production, deploy functions, run EAS Build, then EAS Submit to TestFlight and Play internal testing.
4. JS-only fixes go out as EAS Updates. Native changes need a new store build.

## Build order

Build in the blueprint's phase order. Each phase ends at a check you can demo on a real phone; Phases 0 to 5 are the MVP.

1. **Phase 0 · Foundation.** Monorepo, Expo app with Expo Router, tokens and fonts, the UI kit (Button, Pill, Card, Chip, Toggle, Sheet, TabBar), Supabase project with auth, profiles, CI, Sentry and PostHog with scrubbing.
   - Done when: you can sign in with Apple, Google or email, set a name and avatar, and land on the empty Home on both platforms.
2. **Phase 1 · Exchange core.** Groups, memberships, invitations, deep links and QR, lobby with Realtime roster, rules, wishlist with photos.
   - Done when: 3 test accounts can create, join by code and link, and fill wishlists, and RLS tests pass.
3. **Phase 2 · Fair draw.** Pairing rules, `run-draw` with the matcher, `get-my-assignment`, sealed-envelope reveal, recipient wishlist, draw push.
   - Done when: the 10,000-run draw test passes, impossible rules show the paused screen, and pgTAP proves no one can read the assignment table.
4. **Phase 3 · Mystery.** Clues with scheduling, clue trail, daily guesses, Elf chat over broadcast channels, reports and blocks, rate limits.
   - Done when: a full week of clues and guesses runs on staging with time zones tested, and no payload contains a giver id.
5. **Phase 4 · Celebration.** Countdown, notification settings and quiet hours, unlock job, shake and tap to open, scratch and tap Santa reveal, time capsule (text first, voice if time allows).
   - Done when: a staged group unlocks on server time and every motion step has a working tap fallback.
6. **Phase 5 · Memories.** Recap generation, Wrapped stories, share images with consent toggles, archive, duplicate for next year, account deletion and export.
   - Done when: MVP release candidate goes to TestFlight and Play internal testing.
7. **Phase 6 · Party mode (post-MVP).** Steal or Swap turn engine, chaos cards, live game channel.
8. **Phase 7 · Challenges (post-MVP).** Photo and trivia challenges, moderation, opt-in leaderboard.

**Start today:**

- [x] Create the GitHub repo and pnpm workspace with `apps/mobile`, `packages/shared` and `supabase/`
- [ ] Create Supabase projects for staging and production, and enable Apple, Google and email sign-in
- [ ] Create the Expo app and EAS project, then set the bundle IDs and the `twistmas://` scheme
- [ ] Add the fonts, `tokens.ts` and the first traced SVGs (Peek, avatars)
- [ ] Write the first migration (profiles, groups, memberships) with RLS and a pgTAP test

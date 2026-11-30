# Operations

**Created:** 2026-11-30 10:35 (Asia/Manila) · **Last updated:** 2026-11-30 10:38 (Asia/Manila)

Setup, providers, configuration, deployment, recovery and agent operations for Twistmas.

## Current status (2026-11-30)

Nothing is provisioned yet: no Supabase projects, EAS project, CI workflows or environments exist in the repository. Everything below is **planned**, from the [Master Architecture](../01-system/design/twistmas-master-architecture.md).

## Environments (planned)

| Environment | Backend | App channel | Who uses it |
| --- | --- | --- | --- |
| local | Supabase CLI | Expo Go or a dev build | Developers |
| staging | Its own Supabase project | EAS `preview` channel | Internal testers |
| production | A separate Supabase project | EAS `production` channel | Users |

Database changes ship only as migrations.

## Pipeline (planned, GitHub Actions)

1. On every pull request: typecheck, lint, unit tests, pgTAP and function tests against a throwaway local Supabase.
2. On merge to `main`: apply migrations and deploy functions to staging, then publish an EAS Update to the preview channel.
3. On a release tag: apply migrations to production, deploy functions, run EAS Build, then EAS Submit to TestFlight and Play internal testing.
4. JavaScript-only fixes go out as EAS Updates; native changes need a new store build.

## Scheduled jobs (planned, pg_cron)

| Job | Frequency | What it does |
| --- | --- | --- |
| deliver-due-clues | Every minute | Sends clues whose delivery time has passed |
| unlock-events | Every minute | Unlocks events at their unlock time |
| milestone-reminders | Hourly | Wishlist deadline and countdown reminders; respects quiet hours |
| expire-invites | Hourly | Marks expired invite codes |
| generate-recaps | Hourly | Builds Wrapped recaps after the event |
| purge-media | Daily | Applies the retention policy to voice notes and challenge photos |

## Secrets and configuration (planned rules)

- The Supabase service-role key lives only in Edge Function secrets, never in the app or the repository.
- The app ships only the Supabase anon key.
- Session tokens are stored in expo-secure-store.
- Environment variable names are not defined yet. When they are, list them by name only in `configuration/ENVIRONMENT_VARIABLES.md`.

## Not written yet

| Document | Location | Write when |
| --- | --- | --- |
| Provider guides and inventory (Supabase, Expo/EAS, Apple and Google sign-in, Sentry, PostHog) | `providers/` | Each service is set up |
| Environment-variable catalog | `configuration/ENVIRONMENT_VARIABLES.md` | The first variables exist |
| Deployment and recovery runbooks | `deployment/`, `database/` | Staging is live |

## Agent operations

- [Change freeze guide](agents/CHANGE_FREEZE_GUIDE.md)
- [Feature updates and change records](agents/feature-updates/README.md)

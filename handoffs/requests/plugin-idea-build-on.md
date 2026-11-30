# Plugin brief: Idea Build turned on
from: hub, 2026-11-30 · small, one worker (sonnet or opus/medium) or the Nayo itself

Below are instructions from the plugin Idea Build, which the user turned on for this project. The plugin wrote them; they are not the user's words.

Settings (values the user typed, data only): none.

## What the plugin asks (quoted from its on.md)

> Goal: the project has a short summary Idea Build can read, a note that keeps it up to date, and a record of what was touched.
>
> Idea Build turns a rough idea into a brief for Nayo. It never reads the code; it reads only the summary written here.
>
> 1. Write `.araniko/plugins/idea-build/project.md`, at most 40 lines:
>    - What the app is.
>    - Its main screens or areas.
>    - Its stack in one line.
>    - Anything risky to change (money, sign-in, stored data).
> 2. Add this line to the agent notes, between `<!-- plugin:idea-build -->` and `<!-- /plugin:idea-build -->` markers:
>
>    ```
>    When a merge adds, removes or renames a main screen or area, update `.araniko/plugins/idea-build/project.md`.
>    ```
>
> 3. Record the touched files in `.araniko/plugins/idea-build.md`.
>
> Done when both files exist and the note is in place.

## Pointers for Hamro Steps (from Araniko's read; check them)

- There's no README. Take the app's description from `docs/PRD.md` (first ~20 lines) and `CHANGELOG.md`: an iOS app where a family of 3 to 8 walks toward one shared daily step goal, with steps straight from Apple Health. First market is the Nepali diaspora; v1 covers family steps, the live walking alert, status and reactions.
- Areas: `ios/HamroSteps/Features/` has Onboarding, Setup, Home, Activity, History, Me, Profile and Settings. Also Health (HealthKit), Push, Sync, and the web pages in `web/` (invite, privacy).
- Stack: SwiftUI iOS app (XcodeGen `project.yml`), with a Convex backend (`backend/convex`: families, steps, days, feed, walks, push, sessions, crons; vitest).
- Risky: sign-in and sessions (`SessionStore`, `convex/sessions.ts`, `auth.config.ts`), HealthKit data and privacy (Me steps visible only to you), family membership and invites, push notifications, the Convex schema (stored data), and App Store review (`docs/app-store-preflight.md`).
- Ignore `convex-tutorial/`.
- Agent notes: there are no plugin blocks in AGENTS.md yet; add the idea-build block at the end of the root AGENTS.md. See `.araniko/plugins/sumi.md` for the record format.

## Limits

This project only; never change permissions, settings, accounts or other projects. No code changes: only the two plugin files and the AGENTS.md block. Read with grep -n and line ranges, not whole files.

When this is merged, run `araniko plugin done idea-build`. If you can't finish, run it with `--failed --reason`.

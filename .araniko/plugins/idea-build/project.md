# Hamro Steps — project summary for Idea Build

## What it is
An iOS app where a family of 3 to 8 people walks toward one shared daily step
goal (say 50,000 steps). Steps come straight from Apple Health; nobody logs by
hand. First market: the Nepali diaspora in Australia and the US and their
families in Nepal. v1 is family steps only: one shared goal, a live "I'm
walking" alert, status and reactions. Habit tracking is out of scope.

## Main screens and areas
- Onboarding: welcome and Sign in with Apple, Apple Health permission.
- Setup: create a family (get an invite code) or join one with a code.
- Home: today's family progress toward the goal, members, walking alert, status.
- Activity: the family feed, "I'm walking" button, status picker, reactions,
  notification settings.
- History: family daily steps vs goal over 7/30/90 days; "Me" view of your own steps.
- Me: your account, profile details, Apple Health connection status, sign out.
- Profile: photo, city, birthday; tap a member to see theirs with local time.
- Settings (family): goal, invite code, members, remove a member, leave.
  Only the organiser changes goal and members.
- Background: Health (HealthKit step source), Sync (step upload), Push (device
  token, routing of notification taps).
- Web (`web/`): invite landing page and privacy policy.
- Backend (Convex): users, sessions, families and memberships, daily steps,
  family days, walks, statuses, feed and reactions, devices, notification prefs, crons.

## Stack
SwiftUI iOS app (XcodeGen) + Convex backend (TypeScript, convex-test/vitest) + static web pages.

## Risky to change
- Sign-in and sessions: Sign in with Apple, session and refresh tokens, Apple
  token revocation (`SessionStore`, `convex/sessions.ts`, `auth.config.ts`).
- Health data and privacy: what steps leave the phone, and who can see them.
- Family membership and invites: who can join, see or leave a family.
- Push notifications: who gets alerted and how often.
- Stored data: the Convex schema; a change needs a migration and a version bump.
- App Store review rules (`docs/app-store-preflight.md`).
- No money or payments in v1.
